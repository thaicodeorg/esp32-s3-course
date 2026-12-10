# บทที่ 41: FreeRTOS บน ESP32-S3

## บทนำและหลักการทำงาน

FreeRTOS เป็น Real-Time Operating System (RTOS) แบบ Open Source ที่ ESP32-S3 รองรับในตัว (built-in) ให้ใช้งานได้ทันทีผ่าน Arduino Framework หรือ ESP-IDF

**คุณสมบัติหลัก:**
- **Preemptive Multitasking**: จัดสรร CPU ให้ Task ต่างๆ ตาม Priority
- **Task Management**: สร้าง/ลบ/สuspend/resume Task ได้
- **Synchronization**: Semaphore, Mutex, Queue, Event Groups
- **Timing**: Software Timers, Tickless Idle
- **Memory Management**: Static/Dynamic allocation

**ESP32-S3 Specific:**
- Dual-core Xtensa LX7 → รองรับ **SMP (Symmetric Multiprocessing)**
- Task สามารถรันบน Core 0 หรือ Core 1 ได้ (Core Affinity)
- รองรับ 14 Capacitive Touch, 14 ADC channels ใน ISR context

### 📊 FreeRTOS Task States

```mermaid
stateDiagram-v2
    [*] --> Created: xTaskCreate()
    Created --> Ready: vTaskStartScheduler()
    Ready --> Running: Scheduler Dispatch
    Running --> Ready: Preemption / Time Slice
    Running --> Blocked: vTaskDelay() / Queue/Semaphore Wait
    Running --> Suspended: vTaskSuspend()
    Blocked --> Ready: Timeout / Event Occurred
    Suspended --> Ready: vTaskResume()
    Running --> Deleted: vTaskDelete()
    Deleted --> [*]
```

### 🔧 ESP32-S3 Dual-Core Architecture

```mermaid
graph TB
    subgraph "Core 0 (Protocol CPU)"
        WIFI[WiFi Stack]
        BT[Bluetooth Stack]
        TASK0[App Tasks]
    end
    
    subgraph "Core 1 (Application CPU)"
        TASK1[App Tasks]
        TASK2[App Tasks]
        MONITOR[Monitor Task]
    end
    
    IPC[IPC Communication] --> TASK0
    IPC --> TASK1
    IPC --> TASK2
```

---

## Workshop 1: Task Creation & Core Affinity

### วัตถุประสงค์
- สร้าง Task หลายตัว รันพร้อมกัน
- ควบคุมให้ Task รันบน Core ที่ต้องการ (Core 0 หรือ Core 1)
- เรียนรู้ `xTaskCreatePinnedToCore()`

### อุปกรณ์
- ESP32-S3-DevKitC-1
- LED 2 ดวง + Resistor 330Ω
- สายไฟ Jumper

### การเชื่อมต่อ
| อุปกรณ์ | GPIO |
|---------|------|
| LED 1 | GPIO 2 (Built-in) |
| LED 2 | GPIO 4 |

### โค้ด Workshop 1

```cpp
#include <Arduino.h>

// Task Handles
TaskHandle_t task1Handle = NULL;
TaskHandle_t task2Handle = NULL;

// Task 1: กระพริบ LED บน Core 0
void task1Blink(void *parameter) {
  const int ledPin = 2;
  pinMode(ledPin, OUTPUT);
  
  Serial.printf("Task1 running on Core %d\n", xPortGetCoreID());
  
  for (;;) {
    digitalWrite(ledPin, HIGH);
    vTaskDelay(pdMS_TO_TICKS(500));
    digitalWrite(ledPin, LOW);
    vTaskDelay(pdMS_TO_TICKS(500));
  }
}

// Task 2: กระพริบ LED บน Core 1 (ช้ากว่า)
void task2Blink(void *parameter) {
  const int ledPin = 4;
  pinMode(ledPin, OUTPUT);
  
  Serial.printf("Task2 running on Core %d\n", xPortGetCoreID());
  
  for (;;) {
    digitalWrite(ledPin, HIGH);
    vTaskDelay(pdMS_TO_TICKS(1000));
    digitalWrite(ledPin, LOW);
    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

// Task 3: Monitor Stack & CPU (รันบน Core 1)
void taskMonitor(void *parameter) {
  Serial.printf("Monitor running on Core %d\n", xPortGetCoreID());
  
  for (;;) {
    UBaseType_t stack1 = uxTaskGetStackHighWaterMark(task1Handle);
    UBaseType_t stack2 = uxTaskGetStackHighWaterMark(task2Handle);
    
    Serial.printf("[Monitor] Task1 Stack: %d | Task2 Stack: %d | Free Heap: %d\n",
                  stack1, stack2, ESP.getFreeHeap());
    
    vTaskDelay(pdMS_TO_TICKS(5000));
  }
}

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  // สร้าง Task 1 บน Core 0
  xTaskCreatePinnedToCore(
    task1Blink,           // Function
    "Task1_Blink",        // Name
    2048,                 // Stack size (bytes)
    NULL,                 // Parameter
    1,                    // Priority (1 = low)
    &task1Handle,         // Handle
    0                     // Core 0
  );
  
  // สร้าง Task 2 บน Core 1
  xTaskCreatePinnedToCore(
    task2Blink,
    "Task2_Blink",
    2048,
    NULL,
    1,
    &task2Handle,
    1                     // Core 1
  );
  
  // Task 3: Monitor บน Core 1
  xTaskCreatePinnedToCore(
    taskMonitor,
    "Task_Monitor",
    4096,
    NULL,
    2,                    // Priority สูงกว่า
    NULL,
    1
  );
  
  Serial.println("FreeRTOS Dual-Core Demo Started");
  Serial.printf("Setup running on Core %d\n", xPortGetCoreID());
}

void loop() {
  // Loop ว่าง - ทำงานทั้งหมดอยู่ใน Tasks
  vTaskDelete(NULL);  // ลบ loop task ออก
}
```

### ผลลัพธ์ที่คาดหวัง
```
Task1 running on Core 0
Task2 running on Core 1
Monitor running on Core 1
[Monitor] Task1 Stack: 1892 | Task2 Stack: 1900 | Free Heap: 287432
```

### ทดลองเพิ่มเติม
1. เปลี่ยน Priority ของ Task 1 เป็น 3, Task 2 เป็น 1 → สังเกตความแตกต่าง
2. เพิ่ม `vTaskDelayUntil()` แทน `vTaskDelay()` สำหรับ Timing แบบ Periodic
3. ใช้ `uxTaskGetSystemState()` ดู Task ทั้งหมดในระบบ

---

## Workshop 2: Queue & Inter-Task Communication

### 📦 FreeRTOS Queue Mechanism

```mermaid
sequenceDiagram
    participant Producer
    participant Queue
    participant Consumer
    
    Producer->>Queue: xQueueSend(data, timeout)
    alt Queue Full
        Queue-->>Producer: pdFAIL (timeout)
    else Queue Has Space
        Queue->>Queue: Store Data
        Queue-->>Producer: pdPASS
    end
    
    Consumer->>Queue: xQueueReceive(&data, timeout)
    alt Queue Empty
        Queue-->>Consumer: Wait (Blocked)
    else Data Available
        Queue->>Consumer: Return Data
        Queue-->>Consumer: pdPASS
    end
```

### 🔄 Producer-Consumer Pattern

```mermaid
graph LR
    subgraph "Producer Task (Core 0)"
        P1[Read ADC] --> P2[Create SensorData]
        P2 --> P3[xQueueSend]
        P3 -->|Full?| P4[Drop/Wait]
        P3 -->|Success| Q[(Queue Buffer)]
    end
    
    Q -->|xQueueReceive| C1[Consumer Task (Core 1)]
    C1 --> C2[Process Data]
    C2 --> C3[Control LED / Log]
```

### วัตถุประสงค์
- ใช้ **Queue** ส่งข้อมูลระหว่าง Task
- เรียนรู้ `xQueueCreate()`, `xQueueSend()`, `xQueueReceive()`
- แยก Task: **Producer** (อ่าน Sensor) และ **Consumer** (ประมวลผล/แสดงผล)

### อุปกรณ์
- ESP32-S3-DevKitC-1
- Potentiometer (หรือ LDR) ที่ GPIO 1 (ADC1_CH0)
- LED ที่ GPIO 2

### โค้ด Workshop 2

```cpp
#include <Arduino.h>

QueueHandle_t sensorQueue;
TaskHandle_t producerHandle, consumerHandle;

#define QUEUE_SIZE 10

// Struct สำหรับข้อมูล Sensor
struct SensorData {
  uint32_t timestamp;
  int rawValue;
  float voltage;
};

// Producer: อ่าน ADC ส่งเข้า Queue
void producerTask(void *parameter) {
  const int adcPin = 1;  // GPIO 1 = ADC1_CH0
  analogReadResolution(12);
  
  SensorData data;
  TickType_t lastWake = xTaskGetTickCount();
  
  for (;;) {
    data.timestamp = millis();
    data.rawValue = analogRead(1);
    data.voltage = data.rawValue * (3.3 / 4095.0);
    
    // ส่งเข้า Queue (รอสูงสุด 100ms)
    if (xQueueSend(sensorQueue, &data, pdMS_TO_TICKS(100)) != pdPASS) {
      Serial.println("[Producer] Queue Full! Data dropped");
    }
    
    // Periodic delay 100ms
    vTaskDelayUntil(&lastWake, pdMS_TO_TICKS(100));
  }
}

// Consumer: รับจาก Queue ประมวลผล
void consumerTask(void *parameter) {
  SensorData received;
  float avgVoltage = 0;
  int count = 0;
  
  for (;;) {
    if (xQueueReceive(sensorQueue, &received, portMAX_DELAY) == pdPASS) {
      avgVoltage = (avgVoltage * count + received.voltage) / (count + 1);
      count++;
      
      Serial.printf("[Consumer] Raw: %d | Volt: %.3fV | Avg: %.3fV | Count: %d\n",
                    received.rawValue, received.voltage, avgVoltage, count);
      
      // ควบคุม LED ตาม Voltage
      if (received.voltage > 2.0) {
        digitalWrite(2, HIGH);
      } else {
        digitalWrite(2, LOW);
      }
    }
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
  
  // สร้าง Queue
  sensorQueue = xQueueCreate(QUEUE_SIZE, sizeof(SensorData));
  if (sensorQueue == NULL) {
    Serial.println("Failed to create queue!");
    while(1);
  }
  
  // สร้าง Tasks
  xTaskCreatePinnedToCore(
    producerTask, "Producer", 4096, NULL, 2, &producerHandle, 0
  );
  
  xTaskCreatePinnedToCore(
    consumerTask, "Consumer", 4096, NULL, 2, &consumerHandle, 1
  );
  
  Serial.println("Queue Communication Demo Started");
}

void loop() {
  vTaskDelete(NULL);
}
```

### ผลลัพธ์ที่คาดหวัง
```
[Consumer] Raw: 2048 | Volt: 1.65V | Avg: 1.65V | Count: 1
[Consumer] Raw: 2050 | Volt: 1.65V | Avg: 1.65V | Count: 2
...
```

### ทดลองเพิ่มเติม
1. เพิ่ม **Multiple Producers** (2 sensors) ส่งเข้า Queue เดียว
2. ใช้ `xQueueSendToFront()` / `xQueueSendToBack()` จัดลำดับความสำคัญ
3. ใช้ `xQueuePeek()` อ่านค่าโดยไม่ลบออกจาก Queue
4. ใช้ `uxQueueMessagesWaiting()` เช็คจำนวนข้อมูลใน Queue

---

## Workshop 3: Semaphore, Mutex & Event Groups

### 🔐 FreeRTOS Synchronization Primitives

```mermaid
graph TB
    subgraph "Synchronization Primitives"
        SEM[Binary Semaphore<br/>Signaling / ISR → Task]
        MUTEX[Mutex<br/>Mutual Exclusion<br/>Shared Resource]
        EVENT[Event Groups<br/>Multi-bit Flags<br/>Multi-event Sync]
        QUEUE[Queue<br/>Data Transfer
        Producer/Consumer]
    end

    SEM -->|ISR → Task| TASK1[Task Handler]
    MUTEX -->|Protect| RES[Shared Resource
Serial / Global Var]
    EVENT -->|Multi-bit| TASK2[Event Handler]
    QUEUE -->|Data| TASK3[Consumer]
```

### 🔄 Semaphore (ISR → Task Signaling)

```mermaid
sequenceDiagram
    participant ISR
    participant Semaphore
    participant Task
    
    ISR->>Semaphore: xSemaphoreGiveFromISR()
    Semaphore-->>Task: Unblock (pdTRUE)
    Task->>Task: Handle Event
    Task->>Semaphore: xSemaphoreTake()
```

### 🔒 Mutex (Shared Resource Protection)

```mermaid
sequenceDiagram
    participant Task1
    participant Mutex
    participant SharedResource
    participant Task2
    
    Task1->>Mutex: xSemaphoreTake()
    Mutex-->>Task1: pdTRUE (Locked)
    Task1->>SharedResource: Access Safely
    Task1->>Mutex: xSemaphoreGive()
    Mutex-->>Task1: Released
    
    Task2->>Mutex: xSemaphoreTake()
    Mutex-->>Task2: pdTRUE (Locked)
    Task2->>SharedResource: Access Safely
    Task2->>Mutex: xSemaphoreGive()
```

### 🎯 Event Groups (Multi-event Sync)

```mermaid
stateDiagram-v2
    [*] --> Waiting: xEventGroupWaitBits()
    Waiting --> Bit0_Set: Button 1 Pressed
    Waiting --> Bit1_Set: Button 2 Pressed
    Bit0_Set --> Handler: Handle Event
    Bit1_Set --> Handler: Handle Event
    Handler --> Waiting: Clear Bits / Wait Again
```

### ⚡ ISR to Task Flow (ESP32-S3)

```mermaid
sequenceDiagram
    participant Button
    participant ISR
    participant Semaphore
    participant EventGroup
    participant Task
    
    Button->>ISR: Press (Falling Edge)
    ISR->>Semaphore: xSemaphoreGiveFromISR()
    ISR->>EventGroup: xEventGroupSetBitsFromISR()
    ISR->>Task: portYIELD_FROM_ISR()
    Task->>Semaphore: xSemaphoreTake()
    Task->>EventGroup: xEventGroupWaitBits()
    Task->>Task: Handle Event
```

### วัตถุประสงค์
- ใช้ **Binary Semaphore** สำหรับ ISR → Task Signaling
- ใช้ **Mutex** ป้องกัน Race Condition (Shared Resource)
- ใช้ **Event Groups** รอหลาย Event พร้อมกัน

### อุปกรณ์
- ESP32-S3-DevKitC-1
- Push Button 2 ปุ่ม (GPIO 4, GPIO 5)
- LED 2 ดวง (GPIO 2, GPIO 4)

### โค้ด Workshop 3

```cpp
#include <Arduino.h>

// Sync Objects
SemaphoreHandle_t btnSemaphore;
SemaphoreHandle_t serialMutex;
EventGroupHandle_t eventGroup;

#define EVENT_BTN1_BIT    (1 << 0)
#define EVENT_BTN2_BIT    (1 << 1)
#define EVENT_BOTH_BIT    (EVENT_BTN1_BIT | EVENT_BTN2_BIT)

// ISR: กดปุ่ม 1
void IRAM_ATTR btn1ISR() {
  BaseType_t xHigherPriorityTaskWoken = pdFALSE;
  xSemaphoreGiveFromISR(btnSemaphore, &xHigherPriorityTaskWoken);
  xEventGroupSetBitsFromISR(eventGroup, EVENT_BTN1_BIT, &xHigherPriorityTaskWoken);
  if (xHigherPriorityTaskWoken) portYIELD_FROM_ISR();
}

// ISR: กดปุ่ม 2
void IRAM_ATTR btn2ISR() {
  BaseType_t xHigherPriorityTaskWoken = pdFALSE;
  xSemaphoreGiveFromISR(btnSemaphore, &xHigherPriorityTaskWoken);
  xEventGroupSetBitsFromISR(eventGroup, EVENT_BTN2_BIT, &xHigherPriorityTaskWoken);
  if (xHigherPriorityTaskWoken) portYIELD_FROM_ISR();
}

// Task: จัดการ Button Events
void buttonHandlerTask(void *parameter) {
  EventBits_t bits;
  
  for (;;) {
    // รอ Event ใด Event หนึ่ง (Bit 0 หรือ Bit 1)
    bits = xEventGroupWaitBits(
      eventGroup,
      EVENT_BOTH_BIT,
      pdTRUE,   // Clear bits on exit
      pdFALSE,  // Wait for ANY bit (not all)
      portMAX_DELAY
    );
    
    if (bits & EVENT_BTN1_BIT) {
      xSemaphoreTake(serialMutex, portMAX_DELAY);
      Serial.println("[Event] Button 1 Pressed!");
      xSemaphoreGive(serialMutex);
      digitalWrite(2, HIGH);
      vTaskDelay(pdMS_TO_TICKS(500));
      digitalWrite(2, LOW);
    }
    
    if (bits & EVENT_BTN2_BIT) {
      xSemaphoreTake(serialMutex, portMAX_DELAY);
      Serial.println("[Event] Button 2 Pressed!");
      xSemaphoreGive(serialMutex);
      digitalWrite(4, HIGH);
      vTaskDelay(pdMS_TO_TICKS(500));
      digitalWrite(4, LOW);
    }
  }
}

// Task: Shared Resource Protection (Mutex Demo)
void sharedResourceTask(void *parameter) {
  int taskId = (int)parameter;
  
  for (int i = 0; i < 5; i++) {
    // Lock Mutex
    if (xSemaphoreTake(serialMutex, pdMS_TO_TICKS(1000)) == pdTRUE) {
      Serial.printf("[Task %d] Accessing shared resource... Step %d\n", taskId, i);
      xSemaphoreGive(serialMutex);
    }
    vTaskDelay(pdMS_TO_TICKS(random(100, 500)));
  }
  vTaskDelete(NULL);
}

SemaphoreHandle_t btnSemaphore;
SemaphoreHandle_t serialMutex;
EventGroupHandle_t eventGroup;

void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(4, INPUT_PULLUP);  // Button 1
  pinMode(5, INPUT_PULLUP);  // Button 2
  
  // สร้าง Sync Objects
  btnSemaphore = xSemaphoreCreateBinary();
  serialMutex = xSemaphoreCreateMutex();
  eventGroup = xEventGroupCreate();
  
  // Attach Interrupts
  attachInterrupt(digitalPinToInterrupt(4), btn1ISR, FALLING);
  attachInterrupt(digitalPinToInterrupt(5), btn2ISR, FALLING);
  
  // Task: Button Handler
  xTaskCreatePinnedToCore(buttonHandlerTask, "BtnHandler", 4096, NULL, 3, NULL, 1);
  
  // Tasks: Mutex Demo (รันพร้อมกัน 2 Task)
  xTaskCreatePinnedToCore(sharedResourceTask, "Shared1", 2048, (void*)1, 1, NULL, 0);
  xTaskCreatePinnedToCore(sharedResourceTask, "Shared2", 2048, (void*)2, 1, NULL, 0);
  
  Serial.println("FreeRTOS Sync Demo Started");
}

void loop() {
  vTaskDelete(NULL);
}
```

### ผลลัพธ์ที่คาดหวัง
```
[Event] Button 1 Pressed!
[Task 1] Accessing shared resource... Step 0
[Task 2] Accessing shared resource... Step 0
[Task 1] Accessing shared resource... Step 1
...
```

### ทดลองเพิ่มเติม
1. เปลี่ยน `xEventGroupWaitBits()` ใช้ `pdTRUE` สำหรับ `xClearOnExit` และ `pdTRUE` สำหรับ `xWaitForAllBits` → รอให้กดปุ่มทั้ง 2 ปุ่ม
2. ใช้ `xSemaphoreTakeRecursive()` สำหรับ Recursive Mutex
3. ใช้ `xEventGroupSync()` สำหรับ Synchronization ระหว่าง Tasks หลายตัว

---

## สรุป FreeRTOS API ที่ใช้บ่อย

| Category | API | คำอธิบาย |
|----------|-----|---------|
| **Task** | `xTaskCreatePinnedToCore()` | สร้าง Task ผูก Core |
| | `vTaskDelay()` / `vTaskDelayUntil()` | Delay แบบ Tick |
| | `uxTaskGetStackHighWaterMark()` | เช็ค Stack 剩余 |
| | `vTaskDelete()` | ลบ Task |
| **Queue** | `xQueueCreate()` | สร้าง Queue |
| | `xQueueSend()` / `xQueueReceive()` | ส่ง/รับข้อมูล |
| | `uxQueueMessagesWaiting()` | เช็คข้อมูลใน Queue |
| **Semaphore** | `xSemaphoreCreateBinary()` | Binary Semaphore |
| | `xSemaphoreCreateMutex()` | Mutex |
| | `xSemaphoreTake()` / `xSemaphoreGive()` | Lock/Unlock |
| **Mutex** | `xSemaphoreCreateMutex()` | สร้าง Mutex |
| | `xSemaphoreTakeRecursive()` | Recursive Mutex |
| **Event Group** | `xEventGroupCreate()` | สร้าง Event Group |
| | `xEventGroupSetBits()` | Set Event Bit |
| | `xEventGroupWaitBits()` | รอ Event Bit |

---

## Best Practices สำหรับ ESP32-S3 FreeRTOS

| เรื่อง | คำแนะนำ |
|--------|---------|
| **Stack Size** | เริ่ม 2048-4096 bytes, เช็คด้วย `uxTaskGetStackHighWaterMark()` |
| **Priority** | 0-24 (configMAX_PRIORITIES-1), ใช้ 1-5 สำหรับ App |
| **Core Affinity** | Core 0: WiFi/Bluetooth stack, Core 1: App Tasks (แนะนำ) |
| **ISR** | ใช้ `FromISR()` functions, ให้สั้นที่สุด, ใช้ `portYIELD_FROM_ISR()` |
| **Shared Data** | ใช้ Mutex สำหรับ Global Variables, Queue สำหรับ Data Transfer |
| **Watchdog** | Enable Task Watchdog (`CONFIG_ESP_TASK_WDT`) |

---

## อ้างอิง
- [FreeRTOS Reference](https://www.freertos.org/Documentation/RTOS_book.html)
- [ESP-IDF FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/freertos.html)
- [ESP32-S3 FreeRTOS SMP](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/freertos_smp.html)
- [Newbiely FreeRTOS](https://newbiely.com/tutorials/esp32-s3/esp32-s3-freertos)
