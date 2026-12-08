# บทที่ 22: PIR Motion Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

PIR (Passive Infrared) Motion Sensor ใช้ตรวจจับการเคลื่อนไหวของวัตถุที่มีอุณหภูมิต่างจากสภาพแวดล้อม (เช่น คน หรือสัตว์) โดยจับความเปลี่ยนแปลงของรังสีอินฟราเรดที่ปล่อยออกมาจากร่างกาย

โมดูล PIR ส่วนใหญ่ใช้ชิป **HC-SR501** หรือรุ่นคล้ายกัน มีฟีเจอร์:
- **Time delay**: ปรับเวลาที่ output ค้างไว้หลังตรวจจับได้ (0.3 วินาที – 5 นาที)
- **Sensitivity**: ปรับระยะการตรวจจับ (3–7 เมตร)
- **Trigger mode**: L (single) / H (repeatable)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- HC-SR501 PIR Motion Sensor × 1
- LED หรือ Buzzer (optional)
- สายไฟ Jumper

## การเชื่อมต่อ

| PIR Pin | ESP32-S3 |
|---------|----------|
| VCC | 5V (หรือ 3.3V บางรุ่น) |
| GND | GND |
| OUT | GPIO 20 |

## โค้ดตัวอย่าง

```cpp
const int PIR_PIN = 20;
const int LED_PIN = 2;

void setup() {
  Serial.begin(115200);
  pinMode(PIR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.println("PIR Motion Sensor Ready...");
  delay(5000); // ให้ PIR warm-up 5 วินาที
}

void loop() {
  int motion = digitalRead(PIR_PIN);

  if (motion == HIGH) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Motion detected!");
  } else {
    digitalWrite(LED_PIN, LOW);
  }

  delay(200);
}
```

## ข้อควรระวัง

- **Warm-up time**: PIR ต้องการเวลา 10–60 วินาทีเพื่อ calibrate ตัวเองเมื่อเปิดไฟ ในช่วงแรกอาจ detect ผิดพลาดได้
- **False trigger**: ความร้อนจากเครื่องใช้ไฟฟ้า แสงแดดส่องผ่านหน้าต่าง หรือลมแรงอาจทำให้ trigger
- **Range**: ปรับ potentiometer สีส้ม (sensitivity) และสีเหลือง (time delay)

## Workshop
1. ต่อ PIR แล้วเดินผ่านหน้า sensor ตรวจสอบว่า detect ถูกต้องหรือไม่
2. ปรับ sensitivity และ time delay แล้วทดสอบอีกครั้ง
3. ต่อ Buzzer (GPIO 8) ให้ส่งเสียงเตือนเมื่อ detect motion และหยุดหลังจาก time delay
4. สร้าง "Security Logger" บันทึกเวลาที่ detect motion ทุกครั้งลง Serial Monitor พร้อม timestamp จาก millis()

## อ้างอิง
- [OceanLabz ESP32-S3 PIR Motion](https://www.oceanlabz.in/esp32-s3-pir-motion-with-arduino-ide-2/)
