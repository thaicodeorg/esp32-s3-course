# บทที่ 40: Touch Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

ESP32-S3 มี **Capacitive Touch Sensor** ในตัว จำนวน 14 ช่อง (Touch0 - Touch13) ตรงกับ GPIO เฉพาะ ทำงานโดยวัดการเปลี่ยนแปลงของ Capacitance เมื่อมีนิ้วสัมผัส

| Touch Channel | GPIO | หมายเหตุ |
|--------------|------|---------|
| Touch 0 | GPIO 4 | |
| Touch 1 | GPIO 5 | |
| Touch 2 | GPIO 6 | |
| Touch 3 | GPIO 7 | |
| Touch 4 | GPIO 8 | |
| Touch 5 | GPIO 9 | |
| Touch 6 | GPIO 10 | |
| Touch 7 | GPIO 11 | |
| Touch 8 | GPIO 12 | |
| Touch 8 | GPIO 13 | |
| Touch 10 | GPIO 14 | |
| Touch 11 | GPIO 14 | |
| Touch 12 | GPIO 15 | |
| Touch 13 | GPIO 16 | |

> **หมายเหตุ**: GPIO บางตัวใช้ร่วมกับ Strapping Pin หรือ Flash ให้ดู datasheet

## โค้ดตัวอย่าง: Basic Touch Read

```cpp
void setup() {
  Serial.begin(115200);
  
  // ตั้งค่า Touch threshold (ค่าต่ำ = สัมผัสง่าย)
  touchAttachInterrupt(T0, NULL, 40);  // Touch0 = GPIO 4, threshold 40
}

void loop() {
  int touchValue = touchRead(T0);  // อ่าน Touch 0
  Serial.printf("Touch0: %d\n", touchValue);
  
  if (touchValue < 40) {
    Serial.println("TOUCHED!");
  }
  delay(100);
}
```

## Interrupt Touch (Non-blocking)

```cpp
volatile bool touchDetected = false;

void touchCallback() {
  touchDetected = true;
}

void setup() {
  Serial.begin(115200);
  
  // ตั้งค่า Interrupt เมื่อ Touch ต่ำกว่า threshold
  touchAttachInterrupt(T0, touchCallback, 40);
  
  // หรือตั้งค่า interrupt แบบกำหนด threshold เอง
  // touchAttachInterrupt(T0, callback, threshold);
}

void loop() {
  if (touchDetected) {
    touchDetected = false;
    Serial.println("Touch Interrupt Triggered!");
    // ทำงานที่ต้องการที่นี่
  }
  
  // ทำงานอื่นๆ ต่อได้
  delay(10);
}
```

## หลาย Touch Pads พร้อมกัน

```cpp
#define NUM_TOUCH 4
int touchPins[NUM_TOUCH] = {T0, T1, T2, T3};  // GPIO 4, 5, 6, 7
int thresholds[NUM_TOUCH] = {40, 40, 40, 40};

void setup() {
  Serial.begin(115200);
  for (int i = 0; i < NUM_TOUCH; i++) {
    touchAttachInterrupt(touchPins[i], NULL, thresholds[i]);
  }
}

void loop() {
  for (int i = 0; i < NUM_TOUCH; i++) {
    int value = touchRead(touchPins[i]);
    if (value < thresholds[i]) {
      Serial.printf("Touch %d (GPIO %d) = %d TOUCHED!\n", i, touchPins[i], value);
    }
  }
  delay(100);
}
```

## Touch กับ Deep Sleep Wake Up

```cpp
#define WAKEUP_TOUCH T3  // GPIO 7

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  esp_sleep_wakeup_cause_t cause = esp_sleep_get_wakeup_cause();
  if (cause == ESP_SLEEP_WAKEUP_TOUCHPAD) {
    Serial.println("Woken by Touch!");
    touch_pad_t pad;
    esp_sleep_get_touchpad_wakeup_status(&pad);
    Serial.printf("Touch Pad: %d\n", pad);
  }
  
  // ตั้งค่า Touch wakeup
  touch_sleep_config_t config = {
    .threshold = 40,
    .slope = 1,
    .debounce = 1
  };
  touch_pad_config(WAKEUP_TOUCH, &config);
  esp_sleep_enable_touchpad_wakeup();
  
  Serial.println("Going to sleep... Touch GPIO 7 to wake");
  esp_deep_sleep_start();
}
```

## การ Calibrate Threshold

```cpp
void calibrateTouch(int touchPin) {
  Serial.printf("Calibrating Touch %d...\n", touchPin);
  int sum = 0;
  const int samples = 100;
  
  for (int i = 0; i < samples; i++) {
    sum += touchRead(touchPin);
    delay(10);
  }
  
  int baseline = sum / samples;
  int threshold = baseline * 0.7;  // 70% ของค่าปกติ
  
  Serial.printf("Baseline: %d, Suggested Threshold: %d\n", baseline, threshold);
}

void setup() {
  Serial.begin(115200);
  calibrateTouch(T0);
  calibrateTouch(T3);
}

void loop() {}
```

## Workshop

1. ทดสอบ Touch Read บน GPIO 4, 5, 6, 7
2. สร้าง Touch Button 4 ปุ่ม ควบคุม LED
3. ใช้ Touch Wake Up จาก Deep Sleep
4. สร้าง Touch Slider (หลาย pads เรียงกัน) อ่านค่า Position
4. Calibrate Threshold ให้เหมาะกับสภาพแวดล้อม

## อ้างอิง
- [ESP32-S3 Touch Sensor](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/touch_sensor.html)
- [Newbiely Touch Sensor](https://newbiely.com/tutorials/esp32-s3/esp32-s3-touch-sensor)
