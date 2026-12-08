# บทที่ 28: Soil Moisture Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

Soil Moisture Sensor มี 2 ประเภทหลัก:
1. **Resistive ( conductive )**: วัดความต้านทานระหว่างขาสัมผัส 2 ขา ที่ปักลงดิน ยิ่งดินเปียกค่าความต้านทานยิ่งต่ำ
2. **Capacitive**: วัดค่า dielectric constant ของดิน ไม่มีส่วนโลหะสัมผัสดินโดยตรง ทนทานต่อการกัดกร่อนมากกว่า

โมดูลทั่วไปมี AO (Analog) และ DO (Digital) เช่นเดียวกับ rain drop sensor

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Soil Moisture Sensor Module ( capacitive แนะนำ ) × 1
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
const int SOIL_PIN = 6;
const int LED_PIN = 2;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  int soilValue = analogRead(SOIL_PIN);
  int moisturePercent = map(soilValue, 4095, 1500, 0, 100); // ปรับตาม sensor
  moisturePercent = constrain(moisturePercent, 0, 100);

  Serial.print("Raw: "); Serial.print(soilValue);
  Serial.print(" | Moisture: "); Serial.print(moisturePercent);
  Serial.println("%");

  if (moisturePercent < 30) {
    digitalWrite(LED_PIN, HIGH); // แห้ง -> เปิดไฟเตือน
    Serial.println("WARNING: Dry soil!");
  } else {
    digitalWrite(LED_PIN, LOW);
  }

  delay(1000);
}
```

## การ Calibration

ค่า ADC จะเปลี่ยนตาม sensor และดินแต่ละชนิด ให้ทำดังนี้:
1. อ่านค่าในขณะที่ sensor อยู่ในอากาศ (dry) → บันทึกเป็น `dryValue`
2. อ่านค่าในขณะที่ sensor จุ่มในน้ำ (wet) → บันทึกเป็น `wetValue`
3. ใช้ `map(raw, dryValue, wetValue, 0, 100)` เพื่อแปลงเป็นเปอร์เซ็นต์

## ข้อควรระวัง

- **Resistive sensors** จะเกิด oxidation บนขาสัมผัสเมื่อใช้งานนาน ควรเปลี่ยนมาใช้ capacitive sensor ถ้าใช้งานจริงบ่อยครั้ง
- ควรแช่น้ำหรือดินเป็นระยะเวลาสั้นๆ เพื่อลดการกัดกร่อน
- ห่างจากต้นไม้เป็นระยะ 10–15 cm เพื่อวัดความชื้นบริเวณรากได้แม่นยำขึ้น

## Workshop
1. ต่อ sensor แล้วปักลงดินแห้ง vs ดินเปียก บันทึกค่า ADC สองสภาวะนี้
2. สร้าง "Plant Monitor" ที่แสดงสถานะ "Dry / Moist / Wet" ตามช่วงค่า ADC
3. ต่อ Buzzer (GPIO 8) เพื่อให้เสียงเตือนเมื่อดินแห้งเกิน 20%
4. บันทึกค่าความชื้นทุกชั่วโมงเป็นเวลา 24 ชั่วโมงเพื่อดู pattern การระเหยของน้ำในดิน

## อ้างอิง
- [OceanLabz ESP32-S3 Soil Sensor](https://www.oceanlabz.in/esp32-s3-soil-sensor-with-arduino-ide/)
- [Capacitive Soil Moisture Sensor Datasheet](https://wiki.dfrobot.com/Capacitive_Soil_Moisture_Sensor_SKU_SEN0193)
