# บทที่ 18: Buzzer กับ ESP32-S3

## บทนำและหลักการทำงาน

Buzzer แบ่งเป็น 2 ประเภทหลัก:
- **Active Buzzer**: มีวงจร oscillator ในตัว เมื่อจ่ายไฟ DC (HIGH) ก็จะส่งเสียงทันที ไม่ต้องใช้ PWM
- **Passive Buzzer**: ไม่มี oscillator ในตัว ต้องส่งสัญญาณ PWM (square wave) เพื่อให้เกิดความถี่เสียงต่างๆ

ESP32-S3 สามารถใช้ `tone()` กับ passive buzzer ได้เหมือน Arduino Uno โดยtone() จะสร้าง PWM ที่ความถี่ที่กำหนดบนขาที่ระบุ

> หมายเหตุ: Arduino Core 3.x บางเวอร์ชัน tone() อาจใช้งานได้ตรงออกจากกล่อง หรืออาจต้องใช้ library `ESP32Tone`

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Active Buzzer หรือ Passive Buzzer × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Buzzer Pin | ESP32-S3 |
|-----------|----------|
| VCC / (+) | GPIO 25 |
| GND / (-) | GND |

> หากใช้ active buzzer: ต่อขา (+) ผ่าน transistor/mosfet หากกระแสสูง หรือต่อตรงถ้าเป็น buzzer module ที่มี driver ในตัว

## โค้ดตัวอย่างที่ 1: Active Buzzer

```cpp
const int BUZZER_PIN = 25;

void setup() {
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  digitalWrite(BUZZER_PIN, HIGH);
  delay(1000);
  digitalWrite(BUZZER_PIN, LOW);
  delay(1000);
}
```

## โค้ดตัวอย่างที่ 2: Passive Buzzer + tone()

```cpp
const int BUZZER_PIN = 25;

// โน้ตเสียง: C4, D4, E4, F4, G4, A4, B4, C5
int notes[] = {262, 294, 330, 349, 392, 440, 494, 523};
int duration = 500;

void setup() {
  Serial.begin(115200);
}

void loop() {
  for (int i = 0; i < 8; i++) {
    tone(BUZZER_PIN, notes[i], duration);
    delay(duration + 50);
  }
  noTone(BUZZER_PIN);
  delay(2000);
}
```

## Workshop
1. ต่อ active buzzer แล้วทดสอบเปิด/ปิดตามโค้ดตัวอย่าง
2. หากมี passive buzzer ให้เล่นเพลง "Twinkle Twinkle Little Star" หรือเพลงอื่นที่คุณชอบ
3. ต่อ ultrasonic sensor (บท 13) + buzzer สร้าง parking sensor ที่ระยะใกล้ = เสียงถี่ขึ้น
4. สร้างระบบ Morse code translator: รับตัวอักษรผ่าน Serial Monitor แล้วแปลงเป็นสัญญาณเสียง dot/dash

## อ้างอิง
- [OceanLabz ESP32-S3 Buzzer](https://www.oceanlabz.in/esp32-s3-buzzer-with-arduino-ide-2/)
