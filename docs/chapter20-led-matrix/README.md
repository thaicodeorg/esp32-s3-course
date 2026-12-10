# บทที่ 20: LED Matrix 8x8 (MAX7219) กับ ESP32-S3

## บทนำและหลักการทำงาน

8x8 LED Matrix ที่ขับโดยชิป **MAX7219** เป็นอุปกรณ์แสดงผลที่มี LED 64 ดวง (8 แถว × 8 คอลัมน์) โดย MAX7219 จัดการการสแกนแถวและคอลัมน์ให้อัตโนมัติ ทำให้เราสามารถควบคุมผ่าน SPI ได้ง่าย

MAX7219 รองรับการ cascade (ต่อหลายตัวต่อกันได้) ผ่านขา DIN/CLK/CS ร่วมกัน

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- MAX7219 8x8 LED Matrix Module × 1 ![MAX7219 Matrix](../assets/components/max7219-matrix.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ

| Matrix Pin | ESP32-S3 |
|-----------|----------|
| VCC | 5V หรือ 3.3V |
| GND | GND |
| DIN | GPIO 11 (MOSI) |
| CS | GPIO 10 |
| CLK | GPIO 12 (SCK) |

## Library ที่ต้องการ

ติดตั้งผ่าน Arduino Library Manager:
- **MD_MAX72XX** by MajicDesigns (แนะนำ)
- หรือ **LedControl** by Eberhard Fahle

ในโค้ดตัวอย่างนี้ใช้ MD_MAX72XX:

```cpp
#include <MD_MAX72xx.h>
#include <SPI.h>

#define HARDWARE_TYPE MD_MAX72XX::FC16_HW
#define MAX_DEVICES  1
#define CS_PIN       10

MD_MAX72XX mx = MD_MAX72XX(HARDWARE_TYPE, CS_PIN, MAX_DEVICES);

byte smiley[8] = {
  B00111100,
  B01000010,
  B10100101,
  B10000001,
  B10100101,
  B10011001,
  B01000010,
  B00111100
};

void setup() {
  mx.begin();
  mx.control(MD_MAX72XX::INTENSITY, 5); // ความสว่าง 0-15
}

void loop() {
  // แสดงรูป smiley
  for (byte i = 0; i < 8; i++) {
    mx.setRow(0, i, smiley[i]);
  }
  delay(2000);

  // ล้างหน้าจอ
  mx.clear();
  delay(500);
}
```

## การเลื่อนข้อความ

```cpp
void scrollText(const char *text) {
  mx.clear();
  while (*text != '\0') {
    mx.print(*text);
    delay(300);
    mx.clear();
    text++;
  }
}
```

## Workshop
1. ต่อ LED Matrix แล้วแสดงรูป smiley หรือหัวใจที่คุณออกแบบเอง (8x8 bitmap)
2. สร้าง scrolling text "HELLO" ไปทางซ้ายหรือขวาบน matrix
3. ต่อ 2 matrix (cascade) เพื่อแสดงข้อความยาวขึ้น แก้ MAX_DEVICES เป็น 2
4. สร้าง animation ง่ายๆ เช่น วงกลมขยาย/หด หรือลูกบอลกระดอน

## อ้างอิง
- [OceanLabz ESP32-S3 LED Matrix](https://www.oceanlabz.in/esp32-matrix-display-with-arduino-ide-2/)
- [MAX7219 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX7219-MAX7221.pdf)
