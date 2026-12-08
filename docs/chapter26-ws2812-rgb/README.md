# บทที่ 26: WS2812 RGB LED Strip (Addressable LED) กับ ESP32-S3

## บทนำและหลักการทำงาน

WS2812 (หรือที่รู้จักในชื่อ NeoPixel) เป็น RGB LED แบบ addressable ที่แต่ละหลอดมี controller IC ในตัว ทำให้สามารถควบคุมสีและความสว่างของแต่ละหลอดได้อย่างอิสระผ่านสาย data เพียง 1 เส้น

โปรโตคอลการสื่อสารใช้ระบบ timing ที่ละเอียดอ่อน (1-wire protocol) ดังนั้นควรใช้ library ที่รองรับ ESP32 เช่น **Adafruit NeoPixel** หรือ **FastLED**

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- WS2812B LED Strip / Ring / Module × 1 (8–16 ดวง)
- Resistor 330Ω ต่อที่ขา Data (แนะนำ)
- Capacitor 100–1000µF ต่อที่ power supply (แนะนำ)
- สายไฟ Jumper

## การเชื่อมต่อ

| WS2812 | ESP32-S3 |
|--------|----------|
| VCC / 5V | 5V external (แนะนำ) หรือ 3.3V ถ้า LED จำนวนน้อย |
| GND | GND |
| DIN / Data | GPIO 25 (ผ่าน R 330Ω) |

> หมายเหตุ: หากใช้ strip ยาว (มากกว่า 10 ดวง) ควรใช้แหล่งจ่าย 5V แยกที่มีกระแสเพียงพอ (60mA × จำนวน LED)

## Library ที่ต้องการ

- **Adafruit NeoPixel** by Adafruit

## โค้ดตัวอย่าง

```cpp
#include <Adafruit_NeoPixel.h>

#define LED_PIN    25
#define NUM_LEDS   8

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  strip.begin();
  strip.setBrightness(50); // 0-255
  strip.show();
}

void loop() {
  // Rainbow chase
  for (int j = 0; j < 256; j++) {
    for (int i = 0; i < NUM_LEDS; i++) {
      strip.setPixelColor(i, Wheel((i * 256 / NUM_LEDS + j) & 255));
    }
    strip.show();
    delay(20);
  }
}

// ฟังก์ชันสร้างสีรุ้ง
uint32_t Wheel(byte wheelPos) {
  wheelPos = 255 - wheelPos;
  if (wheelPos < 85) {
    return strip.Color(255 - wheelPos * 3, 0, wheelPos * 3);
  }
  if (wheelPos < 170) {
    wheelPos -= 85;
    return strip.Color(0, wheelPos * 3, 255 - wheelPos * 3);
  }
  wheelPos -= 170;
  return strip.Color(wheelPos * 3, 255 - wheelPos * 3, 0);
}
```

## การ Set สีต่อหลอด

```cpp
strip.setPixelColor(0, strip.Color(255, 0, 0));   // LED แรก: แดง
strip.setPixelColor(1, strip.Color(0, 255, 0));   // LED ที่สอง: เขียว
strip.show(); // ต้องเรียก show() ถึงจะอัปเดตจริง
```

## Workshop
1. ต่อ WS2812 8 ดวง แล้วแสดง rainbow chase ตามตัวอย่าง
2. สร้าง " vu meter" โดยอ่านค่า ADC จาก sound detection sensor (บท 27) แล้วแสดงระดับในรูปแบบ LED bar บน WS2812
3. สร้าง "Breathing Light" โดย fade ทุก LED เป็นสีขาวอุ่นพร้อมกัน
4. ต่อ 2 strips (หรือใช้จำนวนมากขึ้น) แล้วสร้าง effect meteor rain ที่เคลื่อนที่ไปตาม strip

## อ้างอิง
- [OceanLabz ESP32-S3 WS2812](https://www.oceanlabz.in/esp32-s3-ws2812-rgb-led-with-arduino-ide/)
- [Adafruit NeoPixel Überguide](https://learn.adafruit.com/adafruit-neopixel-uberguide)
