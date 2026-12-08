# บทที่ 21: 7-Segment Display 1 Digit กับ ESP32-S3

## บทนำและหลักการทำงาน

7-Segment Display เป็นอุปกรณ์แสดงผลตัวเลขโดยใช้ LED 7 ดวง (หรือ 8 รวมจุดทศนิยม) เรียงเป็นรูปตัวเลขแบบ digital แต่ละขา (segment) ควบคุมการติดของ LED หนึ่งส่วน

การควบคุมโดยตรงต้องใช้ขา GPIO จำนวนมาก (7-8 ขา/หลัก) ดังนั้นในทางปฏิบัติมักใช้ **Shift Register 74HC595** เพื่อลดจำนวนขาที่ต่อกับ ESP32-S3 เหลือ 3 ขา (DATA, LATCH, CLOCK)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- 7-Segment Display (Common Cathode) × 1
- 74HC595 Shift Register × 1 (ถ้าใช้ shift register)
- Resistor 220Ω × 7–8 (ถ้าต่อตรง)
- สายไฟ Jumper

## การเชื่อมต่อ (ต่อตรงกับ GPIO)

| Segment | ชื่อ | ESP32-S3 GPIO |
|---------|------|---------------|
| a | บนบน | GPIO 12 |
| b | บนขวา | GPIO 13 |
| c | ล่างขวา | GPIO 14 |
| d | ล่างล่าง | GPIO 15 |
| e | ล่างซ้าย | GPIO 16 |
| f | บนซ้าย | GPIO 17 |
| g | กลาง | GPIO 18 |
| dp | จุดทศนิยม | GPIO 19 |
| Com | Common | GND (Common Cathode) |

## โค้ดตัวอย่าง: นับ 0–9

```cpp
const int segmentPins[] = {12, 13, 14, 15, 16, 17, 18};
const int dpPin = 19;

// Patterns สำหรับ Common Cathode (HIGH = ติด)
// a,b,c,d,e,f,g
byte numbers[10][7] = {
  {1,1,1,1,1,1,0}, // 0
  {0,1,1,0,0,0,0}, // 1
  {1,1,0,1,1,0,1}, // 2
  {1,1,1,1,0,0,1}, // 3
  {0,1,1,0,0,1,1}, // 4
  {1,0,1,1,0,1,1}, // 5
  {1,0,1,1,1,1,1}, // 6
  {1,1,1,0,0,0,0}, // 7
  {1,1,1,1,1,1,1}, // 8
  {1,1,1,1,0,1,1}  // 9
};

void displayDigit(int digit) {
  for (int i = 0; i < 7; i++) {
    digitalWrite(segmentPins[i], numbers[digit][i]);
  }
}

void setup() {
  for (int i = 0; i < 7; i++) {
    pinMode(segmentPins[i], OUTPUT);
  }
  pinMode(dpPin, OUTPUT);
}

void loop() {
  for (int d = 0; d <= 9; d++) {
    displayDigit(d);
    delay(1000);
  }
}
```

## การใช้ Shift Register 74HC595 (แนะนำ)

```cpp
#define DATA_PIN  12
#define LATCH_PIN 13
#define CLOCK_PIN 14

// Segment map for 74HC595 (Q0-Q7 -> a,b,c,d,e,f,g,dp)
byte segMap[10] = {
  0b00111111, // 0
  0b00000110, // 1
  0b01011011, // 2
  0b01001111, // 3
  0b01100110, // 4
  0b01101101, // 5
  0b01111101, // 6
  0b00000111, // 7
  0b01111111, // 8
  0b01101111  // 9
};

void sendDigit(byte value) {
  digitalWrite(LATCH_PIN, LOW);
  shiftOut(DATA_PIN, CLOCK_PIN, MSBFIRST, value);
  digitalWrite(LATCH_PIN, HIGH);
}
```

## Workshop
1. ต่อ 7-segment แบบตรงแล้วนับ 0–9 วนไปเรื่อยๆ
2. แก้โค้ดให้แสดงเลขฐาน 16 (0–F) โดยเพิ่ม pattern สำหรับ A, b, C, d, E, F
3. ต่อปุ่ม (GPIO 4) ให้กดแล้วเลขเพิ่ม/ลด ทำให้เป็น counter แบบ manual
4. ต่อ shift register เพื่อลดจำนวนขาที่ใช้ แล้วแสดงผลแบบเดียวกัน

## อ้างอิง
- [OceanLabz ESP32-S3 7-Segment](https://www.oceanlabz.in/esp32-s3-7-segment-display-1-digit-with-arduino-ide/)
- [74HC595 Datasheet](https://www.ti.com/lit/ds/symlink/sn74hc595.pdf)
