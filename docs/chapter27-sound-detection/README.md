# บทที่ 27: Sound Detection Sensor (KY-037) กับ ESP32-S3

## บทนำและหลักการทำงาน

Sound Detection Sensor (KY-037 หรือรุ่นคล้าย) ใช้ไมโครโฟนอิเล็กโตรเรต (electret microphone) ตรวจจับเสียงแวดล้อม โมดูลมี amplifier และ comparator ในตัว ให้ output 2 แบบ:
- **AO (Analog)**: แรงดันที่แปรผันตามความดังของเสียง
- **DO (Digital)**: HIGH/LOW เมื่อเสียงเกิน threshold ที่ปรับด้วย potentiometer

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Sound Detection Sensor Module (KY-037) × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Sensor Pin | ESP32-S3 |
|-----------|----------|
| VCC | 3.3V |
| GND | GND |
| AO | GPIO 6 (ADC1) |
| DO | GPIO 7 |

## โค้ดตัวอย่าง

```cpp
const int AO_PIN = 6;
const int DO_PIN = 7;
const int LED_PIN = 2;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  pinMode(DO_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  int soundLevel = analogRead(AO_PIN);
  int soundTriggered = digitalRead(DO_PIN); // LOW = เสียงดังเกิน threshold

  Serial.print("Sound ADC: "); Serial.print(soundLevel);
  Serial.print(" | Trigger: "); Serial.println(soundTriggered == LOW ? "YES" : "NO");

  if (soundTriggered == LOW) {
    digitalWrite(LED_PIN, HIGH);
    delay(200); // แสดง visual feedback
    digitalWrite(LED_PIN, LOW);
  }

  delay(50);
}
```

## การ Calibrate Threshold

1. เปิด Serial Plotter
2. หมุน potentiometer สีฟ้าเพื่อให้ DO อยู่ที่ HIGH ในขณะที่เงียบ
3. เมื่อตบมือหรือพูดดัง DO ควรตกเป็น LOW

## Workshop
1. ต่อ sensor แล้วใช้ Serial Plotter ดู waveform ขณะตบมือ พูด เสียงแมว
2. สร้าง "Clap Switch": ตบมือ 2 ครั้งเร็วๆ ให้ toggle LED เปิด/ปิด
3. ต่อ WS2812 (บท 26) แล้วแสดงความดังของเสียงในรูปแบบ LED bar (VU meter)
4. บันทึกค่า peak เสียงในแต่ละนาทีเพื่อสร้าง noise log

## อ้างอิง
- [OceanLabz ESP32-S3 Sound Detection](https://www.oceanlabz.in/esp32-s3-sound-detection-sensor-with-arduino-ide-2/)
