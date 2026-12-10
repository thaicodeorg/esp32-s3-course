# บทที่ 29: RS485 Communication กับ ESP32-S3

## บทนำและหลักการทำงาน

**RS485** เป็นมาตรฐานการสื่อสารแบบอนุกรม (Serial) แบบ Differential Signaling ที่เหมาะสำหรับ:
- การส่งข้อมูลระยะไกล (ได้ถึง 1.2 km)
- สภาพแวดล้อมที่มีสัญญาณรบกวน (Noise immunity ดี)
- ระบบควบคุมอุตสาหกรรม (Industrial automation)
- Modbus RTU protocol

ESP32-S3 มี UART hardware หลายช่อง (UART0, UART1, UART2) ที่สามารถต่อกับ **TTL-to-RS485 module** (เช่น MAX3485, MAX13487, SP3485) ได้โดยตรง

## อุปกรณ์ที่ใช้

| อุปกรณ์ | จำนวน | หมายเหตุ |
|---------|--------|---------|
| ESP32-S3-DevKitC-1 | 1 | ใช้ UART1 หรือ UART2 |
| TTL to RS485 Module (MAX3485/MAX13487) | 1 | หรือ 2 ตัวสำหรับทดสอบ 2 จุด |
| สายไฟ Jumper | 若干 | ![Jumper Wires](../assets/components/jumper-wires.png) |
| Terminal Block / สายเคเบิล | 1 | สำหรับสาย RS485 (A, B) |
| USB-RS485 Adapter (Optional) | 1 | สำหรับทดสอบกับ PC |

## การเชื่อมต่อ (Wiring)

### ESP32-S3 ↔ TTL-to-RS485 Module (MAX3485)

| ESP32-S3 Pin | RS485 Module Pin | สีสายแนะนำ |
|-------------|-----------------|------------|
| **3.3V** | VCC | แดง |
| **GND** | GND | ดำ |
| **GPIO 17 (TX2)** | DI / TXD | สีเขียว |
| **GPIO 16 (RX2)** | RO / RXD | สีน้ำเงิน |
| **GPIO 4** | DE / RE | สีเหลือง |

> **หมายเหตุ**: ใช้ UART2 (GPIO 16/17) เพื่อไม่ชนกับ USB-UART (UART0) และ Flash (UART1)

### RS485 Bus (สาย A, B)

| Module Pin | เชื่อมต่อ |
|-----------|-----------|
| **A** | สาย A ของเคเบิล RS485 |
| **B** | สาย B ของเคเบิล RS485 |
| **GND** | Common ground (สำคัญ!) |

> **สำคัญ**: ต้องต่อ GND ร่วมกันระหว่างอุปกรณ์ทุกตัวบน RS485 bus

## โค้ดตัวอย่าง: RS485 Master (ส่งคำสั่ง)

```cpp
#include <Arduino.h>

#define RS485_TX_PIN    17  // GPIO 17 (TX2)
#define RS485_RX_PIN    16  // GPIO 16 (RX2)
#define RS485_DE_RE_PIN 4   // GPIO 4 (DE/RE)

HardwareSerial RS485Serial(2);  // ใช้ UART2

void setup() {
  Serial.begin(115200);
  
  pinMode(RS485_DE_RE_PIN, OUTPUT);
  digitalWrite(RS485_DE_RE_PIN, LOW);  // เริ่มต้นในโหมดรับ (Receive)
  
  RS485Serial.begin(9600, SERIAL_8N1, RS485_RX_PIN, RS485_TX_PIN);
  
  Serial.println("RS485 Master Ready");
}

void sendCommand(const char* cmd) {
  // เปิดโหมดส่ง (Transmit)
  digitalWrite(RS485_DE_RE_PIN, HIGH);
  delay(1);  // รอ driver พร้อม
  
  RS485Serial.write(cmd);
  RS485Serial.flush();  // รอส่งครบ
  
  // ปิดโหมดส่ง กลับเป็นรับ
  digitalWrite(RS485_DE_RE_PIN, LOW);
}

void loop() {
  // ส่งคำสั่งทุก 2 วินาที
  sendCommand("Hello Slave!\n");
  Serial.println("Sent: Hello Slave!");
  
  // รอรับข้อมูลตอบกลับ
  unsigned long start = millis();
  while (millis() - start < 1000) {
    if (RS485Serial.available()) {
      String response = RS485Serial.readStringUntil('\n');
      Serial.print("Received: ");
      Serial.println(response);
      break;
    }
  }
  
  delay(2000);
}
```

## โค้ดตัวอย่าง: RS485 Slave (รับและตอบกลับ)

```cpp
#include <Arduino.h>

#define RS485_TX_PIN    17
#define RS485_RX_PIN    16
#define RS485_DE_RE_PIN 4

HardwareSerial RS485Serial(2);

void setup() {
  Serial.begin(115200);
  
  pinMode(RS485_DE_RE_PIN, OUTPUT);
  digitalWrite(RS485_DE_RE_PIN, LOW);
  
  RS485Serial.begin(9600, SERIAL_8N1, RS485_RX_PIN, RS485_TX_PIN);
  
  Serial.println("RS485 Slave Ready");
}

void loop() {
  if (RS485Serial.available()) {
    String cmd = RS485Serial.readStringUntil('\n');
    cmd.trim();
    
    Serial.print("Received: ");
    Serial.println(cmd);
    
    // ตอบกลับ
    digitalWrite(RS485_DE_RE_PIN, HIGH);
    delay(1);
    
    if (cmd == "Hello Slave!") {
      RS485Serial.println("ACK from Slave");
    } else if (cmd.startsWith("GET:")) {
      RS485Serial.println("DATA:123,456,789");
    } else {
      RS485Serial.println("UNKNOWN CMD");
    }
    
    RS485Serial.flush();
    digitalWrite(RS485_DE_RE_PIN, LOW);
  }
}
```

## โครงสร้างข้อมูล Modbus RTU (ตัวอย่าง)

```cpp
#include <ModbusMaster.h>

#define RS485_DE_RE_PIN 4

ModbusMaster node;

void preTransmission() {
  digitalWrite(RS485_DE_RE_PIN, HIGH);
}

void postTransmission() {
  digitalWrite(RS485_DE_RE_PIN, LOW);
}

void setup() {
  Serial.begin(115200);
  Serial2.begin(9600, SERIAL_8N1, 16, 17);
  
  pinMode(RS485_DE_RE_PIN, OUTPUT);
  digitalWrite(RS485_DE_RE_PIN, LOW);
  
  node.begin(1, Serial2);  // Slave ID = 1
  node.preTransmission(preTransmission);
  node.postTransmission(postTransmission);
}

void loop() {
  uint8_t result = node.readHoldingRegisters(0x0000, 2);  // อ่าน 2 registers เริ่มที่ 0
  
  if (result == node.ku8MBSuccess) {
    uint16_t reg1 = node.getResponseBuffer(0);
    uint16_t reg2 = node.getResponseBuffer(1);
    Serial.print("Reg 0: "); Serial.print(reg1);
    Serial.print(" | Reg 1: "); Serial.println(reg2);
  } else {
    Serial.println("Modbus Error");
  }
  
  delay(1000);
}
```

> **Library**: ใช้ `ModbusMaster` โดย 4-20mA (ติดตั้งผ่าน Library Manager)

## การแก้ไขปัญหา (Troubleshooting)

| อาการ | สาเหตุ | วิธีแก้ |
|--------|--------|---------|
| ไม่มีข้อมูลส่ง/รับ | DE/RE ควบคุมผิด | เช็ค DE/RE pin, timing delay |
| ข้อมูลผิด/หาย | Baud rate ไม่ตรง | ตั้ง baud rate ให้ตรงกันทุกตัว |
| Noise/Error | สายยาว/ไม่มี termination | เพิ่ม resistor 120Ω ที่ปลายสาย A-B |
| Slave ไม่ตอบ | Slave ID ผิด | เช็ค Slave ID ในโค้ดและอุปกรณ์ |
| CRC Error | สัญญาณรบกวน | ใช้สาย twisted pair, เพิ่ม ground wire |

## Termination Resistor

สำหรับระยะไกล (>100m) หรือ baud rate สูง (>19200):
- ต่อ **Resistor 120Ω** ระหว่าง **A** กับ **B** ที่ปลายสายทั้งสองข้าง
- ไม่ต้องต่อทุกตัว แค่ปลายสาย (2 จุด)

## Workshop

1. **ทดสอบพื้นฐาน**: ต่อ 2 ESP32-S3 ผ่าน RS485 ส่งข้อความ "Hello" ไปมา
2. **Modbus RTU**: ใช้ ModbusMaster อ่านค่าจากเซ็นเซอร์ Modbus (เช่น PZEM-004T, SDM120)
3. **Multi-drop**: ต่อ 3-4 Slave บนบัสเดียวกัน ใช้ Slave ID แยกกัน
4. **ระยะไกล**: ทดสอบสายยาว 100m+ พร้อม termination resistor

## อ้างอิง

- [Newbiely ESP32-S3 RS485 Tutorial](https://newbiely.com/tutorials/esp32-s3/esp32-s3-rs485)
- [MAX3485 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX3485.pdf)
- [Modbus Protocol Spec](https://modbus.org/docs/Modbus_over_serial_line_V1_02.pdf)
- [ESP32 UART API](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/uart.html)
