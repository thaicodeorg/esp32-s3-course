# บทที่ 15: 4x4 Keypad กับ ESP32-S3

## บทนำและหลักการทำงาน

4x4 Matrix Keypad ใช้เทคนิคการสแกนแถว (Row) และคอลัมน์ (Column) เพื่อลดจำนวนขาที่ต้องใช้ จากปุ่ม 16 ปุ่ม ใช้ขาเพียง 8 ขา (4 rows + 4 columns) โดย:
- 4 ขาเป็น OUTPUT (Rows) ต่อกับ pull-down/pull-up
- 4 ขาเป็น INPUT (Columns)

เมื่อกดปุ่มหนึ่งปุ่ม จะทำให้ไฟจาก Row หนึ่งไหลไปยัง Column หนึ่ง จากนั้นโปรแกรมจะสแกนหาว่า Row ใด และ Column ใดที่มีสัญญาณ

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- 4x4 Matrix Keypad × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Keypad Pin | เชื่อมต่อ | ESP32-S3 GPIO |
|-----------|-----------|---------------|
| R1 | Row 1 | GPIO 12 |
| R2 | Row 2 | GPIO 13 |
| R3 | Row 3 | GPIO 14 |
| R4 | Row 4 | GPIO 15 |
| C1 | Column 1 | GPIO 16 |
| C2 | Column 2 | GPIO 17 |
| C3 | Column 3 | GPIO 18 |
| C4 | Column 4 | GPIO 19 |

## Library ที่ต้องการ

ติดตั้งผ่าน Arduino Library Manager:
- **Keypad** by Mark Stanley, Alexander Brevig

## โค้ดตัวอย่าง

```cpp
#include <Keypad.h>

const byte ROWS = 4;
const byte COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {12, 13, 14, 15};
byte colPins[COLS] = {16, 17, 18, 19};

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

void setup() {
  Serial.begin(115200);
  Serial.println("4x4 Keypad Test");
}

void loop() {
  char key = keypad.getKey();
  if (key) {
    Serial.print("Key pressed: ");
    Serial.println(key);
  }
}
```

## ระบบ PIN Code

```cpp
String input = "";
const String SECRET_PIN = "1234";

void loop() {
  char key = keypad.getKey();
  if (key) {
    if (key == '#') { // ยืนยัน
      if (input == SECRET_PIN) {
        Serial.println("UNLOCKED");
      } else {
        Serial.println("WRONG PIN");
      }
      input = "";
    } else if (key == '*') { // ลบ
      input = "";
      Serial.println("CLEARED");
    } else {
      input += key;
      Serial.print("*");
    }
  }
}
```

## Workshop
1. ต่อ keypad แล้วทดสอบกดทุกปุ่ม ตรวจสอบว่าอ่านค่าถูกต้องหรือไม่
2. สร้างระบบใส่ PIN 4 หลัก ถ้าถูกต้องให้พิมพ์ "Access Granted" ถ้าผิดให้ "Access Denied"
3. เพิ่มการนับจำนวนครั้งที่ใส่ผิด หากผิดเกิน 3 ครั้งให้ล็อกระบบ 30 วินาที
4. ต่อ OLED Display (บท 17) เพื่อแสดง * แทนตัวเลขที่กด และแสดงสถานะ lock/unlock

## อ้างอิง
- [OceanLabz ESP32-S3 4x4 Keypad](https://www.oceanlabz.in/esp32-s3-4x4-keypad-with-arduino-ide/)
