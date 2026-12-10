# บทที่ 14: MQ2 Gas Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

MQ2 เป็นเซ็นเซอร์ตรวจจับแก๊สแบบ semiconductor ที่สามารถตรวจจับ:
- มีเทน (Methane, CH₄)
- แอลพีจี / บิวเทน / โพรเพน (LPG/Butane/Propane)
- ควัน (Smoke)
- ไฮโดรเจน (H₂)
- แอลกอฮอล์และอื่นๆ

โมดูลประกอบด้วย:
- **Heater coil** ที่ต้องการให้ร้อนประมาณ 48 ชั่วโมงก่อนใช้งานครั้งแรก (burn-in)
- **Sensing element** ที่ค่าความต้านทานเปลี่ยนเมื่อพบแก๊ส
- **Comparator LM393** สำหรับขา Digital output (DO)
- **Potentiometer** ปรับ threshold สำหรับ Digital output

ขา Analog (AO) ให้ค่าแรงดันที่แปรผันตามความเข้มข้นของแก๊ส ขา Digital (DO) ให้ HIGH/LOW เมื่อเกิน threshold

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- MQ2 Gas Sensor Module × 1 ![MQ2 Gas Sensor](../assets/components/mq2-sensor.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ

| MQ2 Pin | ESP32-S3 |
|---------|----------|
| VCC | 5V |
| GND | GND |
| AO (Analog) | GPIO 6 (ADC1) |
| DO (Digital) | GPIO 7 (optional) |

> หมายเหตุ: MQ2 heater ต้องการกระแส ~150mA ที่ 5V ควรใช้ external power หาก ESP32 supply ไม่เพียงพอ

## โค้ดตัวอย่าง

```cpp
const int AO_PIN = 6;  // Analog output
const int DO_PIN = 7;  // Digital output (optional)

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  pinMode(DO_PIN, INPUT);
  Serial.println("MQ2 Gas Sensor Test");
  Serial.println("Please allow 20-30 seconds for sensor warm-up...");
  delay(30000);
}

void loop() {
  int raw = analogRead(AO_PIN);
  float voltage = raw * (3.3 / 4095.0);
  int alarm = digitalRead(DO_PIN); // LOW = แก๊สเกิน threshold

  Serial.print("ADC: "); Serial.print(raw);
  Serial.print(" | Voltage: "); Serial.print(voltage);
  Serial.print(" V | Digital: ");
  Serial.println(alarm == LOW ? "ALARM" : "NORMAL");

  delay(1000);
}
```

## Calibration เบื้องต้น

MQ2 ต้อง calibrate ในสภาพอากาศสะอาดก่อน:
1. เปิดให้ทำงาน 20–30 วินาที
2. อ่านค่า ADC ในห้องที่ไม่มีแก๊สใดๆ บันทึกเป็น `R0`
3. ค่าที่อ่านได้หลัง calibrate สามารถใช้เปรียบเทียบความเข้มข้นเชิงสัมพัทธ์ได้

## Workshop
1. ต่อ MQ2 แล้วเปิด Serial Monitor อ่านค่าในห้องสะอาดเป็นเวลา 5 นาที บันทึก baseline
2. นำเทียนจุดใกล้ sensor (อย่างระมัดระวัง) แล้วสังเกตว่าค่า ADC เปลี่ยนอย่างไร
3. ต่อ LED แดง (GPIO 8) และ Buzzer (GPIO 9) เพื่อสร้างระบบเตือนเมื่อ Digital output ตกเป็น LOW
4. สร้างระบบบันทึกค่าเฉลี่ยทุกนาทีลง Serial monitor เป็นเวลา 1 ชั่วโมงเพื่อดู drift

## อ้างอิง
- [OceanLabz ESP32-S3 MQ2](https://www.oceanlabz.in/esp32-s3-mq2-sensor-with-arduino-ide/)
- [MQ2 Datasheet (Winsen)](https://www.winsen-sensor.com/d/files/PDF/Semiconductor%20Gas%20Sensor/mq-2.pdf)
