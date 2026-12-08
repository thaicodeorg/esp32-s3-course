# บทที่ 23: Rain Drop Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

Rain Drop Sensor ใช้ตรวจจับหยดน้ำหรือฝนด้วยแผ่น PCB ที่มีรอยวางตัวต้านทานเปียก (wet track) เมื่อมีหยดน้ำหรือความชื้นสัมผัสแผ่น ค่าความต้านทานจะลดลง ทำให้แรงดันเปลี่ยน

โมดูลส่วนใหญ่มี 2 ขา output:
- **AO (Analog)**: ค่าเปลี่ยนตามปริมาณน้ำ
- **DO (Digital)**: HIGH/LOW ตาม threshold ที่ตั้งด้วย potentiometer

ค่า ADC โดยทั่วไป:
- แห้งสนิท: ~4095 (หรือใกล้ VCC)
- มีน้ำเล็กน้อย: ~2000–3000
- เปียกมาก: ~0–500

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Rain Drop Sensor Module × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Sensor Pin | ESP32-S3 |
|-----------|----------|
| VCC | 3.3V |
| GND | GND |
| AO | GPIO 6 (ADC1) |
| DO | GPIO 7 (optional) |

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
  int rainAnalog = analogRead(AO_PIN);
  int rainDigital = digitalRead(DO_PIN); // LOW = ฝนตก (ถ้าปรับ threshold ถูก)

  Serial.print("Rain ADC: "); Serial.print(rainAnalog);
  Serial.print(" | Digital: "); Serial.println(rainDigital);

  if (rainAnalog < 2500 || rainDigital == LOW) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("RAIN DETECTED");
  } else {
    digitalWrite(LED_PIN, LOW);
  }

  delay(500);
}
```

## Workshop
1. ต่อ sensor แล้วทดลองวางหยดน้ำบนแผ่น sensor สังเกตการเปลี่ยนค่า ADC
2. ปรับ potentiometer ให้ DO trigger ถูกต้องในขณะที่แผ่นเปียกเล็กน้อย
3. สร้าง "Rain Alarm": เมื่อ detect ฝนตกให้ buzzer ดัง และหยุดเมื่อแผ่นแห้ง ณ threshold ที่กำหนด
4. บันทึกค่าฝนเป็นระยะเวลา 1 นาที เพื่อสร้าง rain intensity graph แบบง่าย

## อ้างอิง
- [OceanLabz ESP32-S3 Rain Drop](https://www.oceanlabz.in/esp32-s3-rain-drop-sensor-with-arduino-ide-2/)
