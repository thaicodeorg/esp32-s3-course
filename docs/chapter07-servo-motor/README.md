# บทที่ 7: Servo Motor กับ ESP32-S3

## บทนำและหลักการทำงาน

Servo Motor เป็นมอเตอร์ที่สามารถหมุนไปยังมุมที่กำหนดได้อย่างแม่นยำ โดยทั่วไปจะมีมุมทำงาน 0° ถึง 180° การควบคุมทำผ่านสัญญาณ **PWM (Pulse Width Modulation)** ที่มีความถี่คงที่ 50Hz (period 20ms) โดยความกว้างของ pulse จะกำหนดมุม:

- **0.5 ms** (2.5% duty) → 0°
- **1.5 ms** (7.5% duty) → 90°
- **2.5 ms** (12.5% duty) → 180°

 servo ทั่วไป เช่น SG90 ต้องการแรงดัน 4.8V–6V แต่สัญญาณ control รับได้ที่ 3.3V ดังนั้นขา signal สามารถต่อตรงกับ ESP32-S3 ที่ 3.3V ได้

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- SG90 Servo Motor × 1 ![Servo SG90](../assets/components/servo.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)
- แหล่งจ่ายไฟ 5V แยก (แนะนำเสมอถ้า servo มากกว่า 1 ตัว)

## การเชื่อมต่อ (Pin Connection)

| Servo Wire | สี | เชื่อมต่อ |
|-----------|-----|----------|
| Signal | สีส้ม/เหลือง | GPIO 18 |
| VCC (+) | สีแดง | 5V หรือ 3.3V (ขึ้นกับโหลด) |
| GND (-) | สีน้ำตาล/ดำ | GND |

> หมายเหตุ: หาก servo มีอาการกระตุกหรือทำงานไม่เสถียร ให้ใช้แหล่งจ่าย 5V แยก (common GND กับ ESP32)

## โค้ดตัวอย่าง

```cpp
#include <Servo.h>

Servo myServo;
const int SERVO_PIN = 18;  // GPIO 18 เชื่อมต่อ signal

void setup() {
  myServo.attach(SERVO_PIN);
  Serial.begin(115200);
  Serial.println("Servo Test Started");
}

void loop() {
  // Sweep จาก 0 -> 180 -> 0
  for (int pos = 0; pos <= 180; pos++) {
    myServo.write(pos);
    delay(15);
  }
  for (int pos = 180; pos >= 0; pos--) {
    myServo.write(pos);
    delay(15);
  }
}
```

## การควบคุมผ่าน Serial

```cpp
#include <Servo.h>
Servo myServo;
const int SERVO_PIN = 18;

void setup() {
  myServo.attach(SERVO_PIN);
  Serial.begin(115200);
  Serial.println("Enter angle (0-180):");
}

void loop() {
  if (Serial.available()) {
    int angle = Serial.parseInt();
    if (angle >= 0 && angle <= 180) {
      myServo.write(angle);
      Serial.print("Servo moved to ");
      Serial.println(angle);
    }
  }
}
```

## ข้อควรระวัง

- **แหล่งจ่ายไฟ**: ESP32-S3 จ่ายไฟ 3.3V ผ่าน onboard regulator ได้จำกัด (~500mA) Servo อาจดึงกระแสเกินได้ตอน start/stall ควรใช้ external 5V supply
- **สาย signal**: ความถี่ 50Hz ใช้ PWM channel ใดก็ได้ของ ESP32-S3
- **กระแสรั่ว**: หาก servo สะดุด ตรวจสอบว่า GND ระหว่าง servo supply และ ESP32 ต่อ common กัน

## Workshop
1. ต่อ servo แล้วอัปโหลดสเก็ตช์ sweep สังเกตการหมุนเรียบหรือไม่
2. ใช้ Serial Monitor สั่งให้ servo ไปที่ 45°, 90°, 135°
3. ต่อ potentiometer ที่ ADC (GPIO 1) แล้字 map ค่า ADC เป็น 0-180° ควบคุม servo ตามมุมมือหมุน
4. เขียนโปรแกรมให้ servo หมุนไปมุมหนึ่ง รอ 2 วินาที แล้วกลับ — จำลองการเปิด/ปิดประตู

## อ้างอิง
- [OceanLabz ESP32-S3 Servo Motor](https://www.oceanlabz.in/esp32-s3-servo-motor-with-arduino-ide/)
- [SG90 Datasheet](http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf)
