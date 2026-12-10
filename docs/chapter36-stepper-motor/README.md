# บทที่ 36: Stepper Motor กับ ESP32-S3

## บทนำและหลักการทำงาน

Stepper Motor หมุนทีละขั้น (Step) ควบคุมตำแหน่งได้แม่นยำ ไม่ต้องใช้ Encoder ใช้กับ 3D Printer, CNC, Robot Arm, Camera Slider

Driver ที่นิยม:

| Driver | กระแสสูงสุด | Microstepping | หมายเหตุ |
|--------|------------|---------------|----------|
| A4988 | 2A | 1/16 | ราคาถูก |
| DRV8825 | 2.5A | 1/32 | ดีกว่า A4988 |
| TMC2208/TMC2209 | 2A | 1/256 | เงียบ (StealthChop) |
| BTS7960 | 43A | N/A | DC Motor Driver (ไม่ใช่ Stepper) |

## การเชื่อมต่อ (A4988/DRV8825)

| Driver Pin | ESP32-S3 |
|------------|----------|
| STEP | GPIO 18 |
| DIR | GPIO 19 |
| EN | GPIO 5 (Active LOW) |
| MS1, MS2, MS3 | GPIO 13, 14, 27 (Microstepping) |
| VDD | 3.3V |
| GND | GND |
| VMOT | 12-24V (Motor Power) |
| GND (Motor) | GND (Common) |

## Library

- **AccelStepper** by Mike McCauley (แนะนำ)
- หรือใช้ ESP32 Stepper library built-in

## โค้ดตัวอย่าง: AccelStepper

```cpp
#include <AccelStepper.h>

#define STEP_PIN 18
#define DIR_PIN 19
#define EN_PIN 5

// Interface type 1 = STEP/DIR
AccelStepper stepper(AccelStepper::DRIVER, 18, 19);

void setup() {
  pinMode(EN_PIN, OUTPUT);
  digitalWrite(EN_PIN, LOW);  // Enable (Active LOW)
  
  stepper.setMaxSpeed(1000);      // Steps/sec
  stepper.setAcceleration(500);   // Steps/sec^2
  stepper.setSpeed(500);
}

void loop() {
  // หมุนไป 1 รอบ (200 steps * 16 microsteps = 3200)
  stepper.moveTo(3200);
  stepper.runToPosition();
  delay(1000);
  
  // กลับมาตำแหน่งเดิม
  stepper.moveTo(0);
  stepper.runToPosition();
  delay(1000);
}
```

## ควบคุมหลาย Motor

```cpp
#include <AccelStepper.h>

AccelStepper stepper1(AccelStepper::DRIVER, 18, 19);  // Motor 1
AccelStepper stepper2(AccelStepper::DRIVER, 19, 21);  // Motor 2 (แก้ pin)

void setup() {
  stepper1.setMaxSpeed(1000);
  stepper1.setAcceleration(500);
  stepper2.setMaxSpeed(800);
  stepper2.setAcceleration(400);
}

void loop() {
  // ควบคุมพร้อมกัน
  if (stepper1.distanceToGo() == 0) {
    stepper1.moveTo(stepper1.currentPosition() + 3200);
  }
  if (stepper2.distanceToGo() == 0) {
    stepper2.moveTo(stepper2.currentPosition() - 1600);
  }
  
  stepper1.run();
  stepper2.run();
}
```

## Microstepping Settings (A4988/DRV8825)

| MS1 | MS2 | MS3 | Microstepping |
|-----|-----|-----|---------------|
| LOW | LOW | LOW | Full Step |
| HIGH | LOW | LOW | Half Step |
| LOW | HIGH | LOW | 1/4 Step |
| HIGH | HIGH | LOW | 1/8 Step |
| HIGH | HIGH | HIGH | 1/16 Step (A4988) / 1/32 (DRV8825) |

## Workshop

1. ควบคุม Stepper หนึ่งตัว หมุนไป-กลับ
2. ควบคุม 2 Motor พร้อมกัน (AccelStepper run())
3. ทดสอบ Microstepping ต่างๆ ดูความเรียบ
4. สร้าง Camera Slider ควบคุมด้วย Joystick
4. Homing: ใช้ Limit Switch หา Home Position

## อ้างอิง
- [AccelStepper Library](https://www.airspayce.com/mikem/arduino/AccelStepper/)
- [Newbiely Stepper Motor](https://newbiely.com/tutorials/esp32-s3/esp32-s3-stepper-motor-a4988-driver)
