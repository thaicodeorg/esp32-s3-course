# บทที่ 13: Ultrasonic Sensor (HC-SR04) กับ ESP32-S3

## บทนำและหลักการทำงาน

HC-SR04 เป็นเซ็นเซอร์วัดระยะทางโดยใช้คลื่น ultrasonic (ความถี่ 40 kHz) กระบวนการทำงาน:
1. ส่งสัญญาณ Trigger (pulse HIGH 10 µs)
2. Sensor ส่งคลื่น ultrasonic ออกไป
3. เมื่อคลื่นสะท้อนกลับ Echo pin จะ HIGH เป็นเวลาเท่ากับเวลาที่คลื่นเดินทางไปกลับ
4. คำนวณระยะทาง: **distance = (duration × 0.0343) / 2** (cm) หรือ **distance = duration / 58.2**

ช่วงวัด: 2 cm – 400 cm (precision ~3 mm)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- HC-SR04 Ultrasonic Sensor × 1 ![HC-SR04](../assets/components/hc-sr04.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ

| HC-SR04 Pin | ESP32-S3 |
|-------------|----------|
| VCC | 5V (หรือ 3.3V ก็ได้บางรุ่น) |
| Trig | GPIO 18 |
| Echo | GPIO 19 |
| GND | GND |

> หมายเหตุ: HC-SR04 บางรุ่น Echo output ที่ 5V ซึ่งอาจเกิน 3.3V tolerant ของ ESP32-S3 ถ้าบอร์ดของคุณไม่มี level shifter ให้ใช้ voltage divider (R 1kΩ + 2kΩ) หรือเลือกรุ่น 3.3V logic

## โค้ดตัวอย่าง

```cpp
const int TRIG_PIN = 18;
const int ECHO_PIN = 19;

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

long measureDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000); // timeout 30ms
  if (duration == 0) return -1; // ไม่มี echo กลับมา
  return duration / 58.2; // cm
}

void loop() {
  long dist = measureDistanceCm();
  if (dist >= 0) {
    Serial.print("Distance: ");
    Serial.print(dist);
    Serial.println(" cm");
  } else {
    Serial.println("Out of range");
  }
  delay(200);
}
```

## ข้อจำกัด
- ไม่ควรวัดบนผิวนุ่ม/พรุน เช่น ผ้าม่าน หรือพื้นที่มีความชื้นสูง
- มุม incidence ที่มากเกินไปจะทำให้คลื่นสะท้อนออกนอก sensor
- เสียงรบกวนในย่าน 40 kHz (เช่น จาก pets, ไดรเวอร์มอเตอร์) อาจทำให้ค่าผิดพลาด

## Workshop
1. ต่อ HC-SR04 แล้ววัดระยะห่างจากผนัง บันทึกค่าในแต่ละระยะแล้วเปรียบเทียบกับไม้บรรทัด
2. ต่อ Buzzer (จากบท 18) เพื่อสร้าง parking sensor: ระยะใกล้ = เสียงถี่ ระยะไกล = เสียงเบา/ช้า
3. ติดตั้ง 2 sensors บนฐาน servo แล้วสแกนมุม 0-180° เพื่อสร้าง radar ง่ายบน Serial Plotter
4. สร้างระบบตรวจจับระดับน้ำในถัง โดยวาง sensor ด้านบนและวัด distance ลงพื้นผิวน้ำ

## อ้างอิง
- [OceanLabz ESP32-S3 Ultrasonic](https://www.oceanlabz.in/esp32-s3-ultrasonic-sensor-with-arduino-ide/)
- [HC-SR04 Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)
