# บทที่ 5: ควบคุม LED บนบอร์ด ESP32-S3 (Blink & PWM)

## บทนำและหลักการทำงาน

บอร์ด ESP32-S3-DevKitC-1 มี LED ติดตั้งบนบอร์ด (Onboard LED) อยู่ที่ขา **GPIO 2** ซึ่งเชื่อมต่อผ่านตัวต้านทานจำกัดกระแสแล้ว เราสามารถระบายกระแสออกจาก GPIO เพื่อเปิด/ปิด LED ได้ทันทีโดยไม่ต้องต่อวงจรภายนอก

นอกจากการเปิด/ปิดธรรมดาแล้ว ESP32-S3 ยังรองรับ **PWM (Pulse Width Modulation)** ผ่านขา GPIO เกือบทุกขา ทำให้เราสามารถปรับความสว่าง (Dimming) ของ LED ได้แบบละเอียดอ่อน

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 (มี onboard LED ที่ GPIO 2)
- สาย USB-C

## โค้ดตัวอย่างที่ 1: Blink แบบง่าย (Digital ON/OFF)

```cpp
const int LED_PIN = 2;  // Onboard LED ของ ESP32-S3-DevKitC

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  digitalWrite(LED_PIN, LOW);
  delay(500);
}
```

## โค้ดตัวอย่างที่ 2: ปรับความสว่างด้วย PWM (Fade)

```cpp
const int LED_PIN = 2;
const int PWM_CHANNEL = 0;   // LEDC channel 0
const int PWM_FREQ = 5000;   // ความถี่ 5 kHz
const int PWM_RESOLUTION = 8; // 8-bit (0-255)

void setup() {
  // กำหนดค่า PWM สำหรับ ESP32 (Arduino Core 2.x style)
  // หมายเหตุ: Arduino Core 3.x ใช้ ledcAttach() แทน
  ledcSetup(PWM_CHANNEL, PWM_FREQ, PWM_RESOLUTION);
  ledcAttachPin(LED_PIN, PWM_CHANNEL);
}

void loop() {
  // Fade in
  for (int duty = 0; duty <= 255; duty++) {
    ledcWrite(PWM_CHANNEL, duty);
    delay(5);
  }
  // Fade out
  for (int duty = 255; duty >= 0; duty--) {
    ledcWrite(PWM_CHANNEL, duty);
    delay(5);
  }
}
```

### หมายเหตุสำคัญเกี่ยวกับ ESP32 Arduino Core 3.x
ใน Arduino Core 3.0 ขึ้นไป API ของ PWM มีการเปลี่ยนแปลง:
```cpp
// Arduino Core 3.x ใช้แบบนี้
void setup() {
  ledcAttach(LED_PIN, 5000, 8); // pin, freq, resolution
}
void loop() {
  for (int d = 0; d <= 255; d++) { ledcWrite(LED_PIN, d); delay(5); }
  for (int d = 255; d >= 0; d--) { ledcWrite(LED_PIN, d); delay(5); }
}
```

## ตารางเชื่อมต่อ

| อุปกรณ์ | ESP32-S3 | หมายเหตุ |
|---------|----------|----------|
| Onboard LED | GPIO 2 | มีอยู่แล้วบนบอร์ด |

## Workshop
1. อัปโหลดสเก็ตช์ Blink แล้วเปลี่ยนค่า delay ให้ไฟกระพริบเร็วขึ้นเป็น 100 ms ช้าลงเป็น 2000 ms
2. ปรับใช้ PWM fade แล้วสังเกตว่าความสว่างเปลี่ยนอย่างไร
3. เปลี่ยนจาก GPIO 2 เป็น GPIO 5 แล้วต่อ LED ภายนอกพร้อม resistor 330Ω แล้วทดสอบ Fade

## อ้างอิง
- [ESP32-S3 DevKitC-1 Schematic](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/schematic-devkitc-1.html)
- [OceanLabz 30832-2 - ESP32-S3 Blink LED](https://www.oceanlabz.in/30832-2/)
