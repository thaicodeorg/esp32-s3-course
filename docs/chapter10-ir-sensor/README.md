# บทที่ 10: IR Sensor (Infrared Obstacle Avoidance) กับ ESP32-S3

## บทนำและหลักการทำงาน

IR Sensor แบบ Obstacle Avoidance ใช้คลื่นอินฟราเรดที่มองไม่เห็นด้วยตา เพื่อตรวจจับวัตถุที่อยู่ด้านหน้า โมดูลประกอบด้วย:
- **IR Transmitter (LED)** ส่งแสง IR ออกไป
- **IR Receiver (Photodiode)** รับแสง IR ที่สะท้อนกลับจากวัตถุ

เมื่อมีวัตถุอยู่ในระยะที่กำหนด แสง IR จะสะท้อนกลับมาที่ receiver ทำให้ขา output เปลี่ยนสถานะ โมดูลส่วนใหญ่มี potentiometer สำหรับปรับระยะ detection (โดยทั่วไป 2–30 cm)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- IR Obstacle Avoidance Sensor Module × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Sensor Pin | ESP32-S3 |
|------------|----------|
| VCC | 3.3V หรือ 5V |
| GND | GND |
| OUT (Digital) | GPIO 19 |

> หมายเหตุ: หากใช้ขา 19–20 ที่เป็น USB OTG อาจมีผล ควรใช้ GPIO อื่นเช่น GPIO 21 หรือ GPIO 47

## โค้ดตัวอย่าง

```cpp
const int IR_PIN = 21;  // ขา Digital output ของ IR sensor
const int LED_PIN = 2;  // Onboard LED แสดงสถานะ

void setup() {
  pinMode(IR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  Serial.println("IR Sensor Test Started");
}

void loop() {
  int obstacle = digitalRead(IR_PIN);

  // โมดูลส่วนใหญ่: LOW = มีวัตถุ, HIGH = ไม่มีวัตถุ
  // (ตรวจสอบ silkscreen บนโมดูลของคุณอีกครั้ง)
  if (obstacle == LOW) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Obstacle detected!");
  } else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("Clear");
  }

  delay(200);
}
```

## การปรับระยะตรวจจับ

ก่อนใช้งาน ให้หมุน potentiometer บนโมดูล (สีฟ้า) ด้วยไขควงเล็ก:
- หมุนตามเข็มนาฬิกา → เพิ่มระยะ (ไกลขึ้น)
- หมุนทวนเข็มนาฬิกา → ลดระยะ (ใกล้ขึ้น)

เสียบสายแล้วเปิด Serial Monitor เพื่อดูค่าในขณะหมุน potentiometer

## Workshop
1. ต่อ IR sensor แล้วทดสอบว่าตรวจจับวัตถุในระยะที่ปรับได้หรือไม่
2. ต่อ Buzzer (GPIO 8) เพื่อส่งเสียงเตือนเมื่อมีวัตถุเข้าใกล้ระยะ 10 cm
3. ใช้ 2–3 IR sensors เพื่อสร้างระบบตรวจจับทิศทางการเคลื่อนไหว (Left / Center / Right)
4. บันทึกค่า Digital ในแต่ละระยะแล้วสร้างตารางเปรียบเทียบความเที่ยงตรองของ sensor

## อ้างอิง
- [OceanLabz ESP32-S3 IR Sensor](https://www.oceanlabz.in/esp32-s3-ir-sensor-with-arduino-ide/)
