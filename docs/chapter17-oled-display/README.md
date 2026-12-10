# บทที่ 17: OLED Display (SSD1306) กับ ESP32-S3

## บทนำและหลักการทำงาน

OLED (Organic Light Emitting Diode) Display ขนาด 0.96" หรือ 1.3" แบบ I2C ใช้ controller **SSD1306** สามารถแสดงข้อความและกราฟิกขาวดำได้ โดยไม่ต้อง backlight (แสงมาจากแต่ละ pixel เอง) ทำให้มุมมองกว้างและประหยัดพลังงาน

การสื่อสารผ่าน **I2C** ใช้เพียง 2 สาย (SDA, SCL) + VCC + GND

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- OLED 0.96" SSD1306 (I2C, 128×64) × 1 ![SSD1306 OLED](../assets/components/ssd1306.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ

| OLED Pin | ESP32-S3 |
|---------|----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 8 (หรือ GPIO 17 ตามบอร์ด) |
| SCL | GPIO 9 (หรือ GPIO 18 ตามบอร์ด) |

> หมายเหตุ: ESP32-S3 DevKitC-1 บางชุด I2C default อยู่ที่ GPIO 17/18 ให้ตรวจสอบ silkscreen

## Library ที่ต้องการ

ติดตั้งผ่าน Arduino Library Manager:
- **Adafruit SSD1306** by Adafruit
- **Adafruit GFX Library** by Adafruit (dependency)

## โค้ดตัวอย่าง

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    -1  // ไม่ใช้ reset pin
#define SCREEN_ADDRESS 0x3C  // ที่อยู่ I2C มาตรฐานของ SSD1306

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(115200);
  if(!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for(;;);
  }
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.println("ESP32-S3 + OLED");
  display.println("Hello World!");
  display.display();
}

void loop() {
  display.clearDisplay();
  display.setCursor(0, 0);
  display.print("Millis: ");
  display.println(millis() / 1000);
  display.display();
  delay(500);
}
```

## การแสดงรูปแบบเพิ่มเติม

```cpp
// วาดเส้น
void drawShapes() {
  display.clearDisplay();
  display.drawRect(0, 0, 128, 64, SSD1306_WHITE);    // กรอบ
  display.fillCircle(64, 32, 10, SSD1306_WHITE);    // วงกลม
  display.drawLine(0, 0, 128, 64, SSD1306_WHITE);    // เส้นทแยงมุม
  display.display();
}
```

## Workshop
1. ต่อ OLED แล้วอัปโหลดโค้ดตัวอย่าง ตรวจสอบว่าข้อความแสดงถูกต้อง
2. สร้างหน้าจอแสดงเวลาที่นับจาก millis() ในรูปแบบ MM:SS
3. ต่อ LDR (บท 11) แล้วแสดงค่า ADC เป็น progress bar บน OLED
4. สร้าง menu 2 option (LED ON / LED OFF) โดยใช้ปุ่มจริงหรือ Serial input เลื่อนและเลือก

## อ้างอิง
- [OceanLabz ESP32-S3 OLED Display](https://www.oceanlabz.in/esp32-s3-oled-display-with-arduino-ide/)
- [Adafruit SSD1306 Library Docs](https://learn.adafruit.com/monochrome-oled-breakouts/arduino-library-and-examples)
