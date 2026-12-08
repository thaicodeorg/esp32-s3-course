# บทที่ 9: RGB LED (มือต่อ) กับ ESP32-S3

## บทนำและหลักการทำงาน

RGB LED เป็น LED ที่รวมหลอดสีแดง (Red), เขียว (Green), และน้ำเงิน (Blue) ไว้ในตัวเดียวกัน โดยมีขา cathode หรือ anode ร่วมกัน เราสามารถผสมสีได้โดยการปรับความสว่างของแต่ละสีผ่าน PWM

มี 2 ประเภท:
- **Common Cathode (CC)**: ขา cathode รวมต่อ GND แล้วป้อนไฟบวกที่แต่ละสี -> HIGH คือติด
- **Common Anode (CA)**: ขา anode รวมต่อ VCC แล้วดึงกระแสที่แต่ละสี -> LOW คือติด

ในตัวอย่างนี้จะใช้ Common Cathode (ขายาวสุด = GND)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- 5mm RGB LED (Common Cathode) × 1
- Resistor 220Ω × 3 (จำกัดกระแสแต่ละสี)
- สายไฟ Jumper

## การเชื่อมต่อ (Common Cathode)

| RGB LED ขา | สีขา | เชื่อมต่อ ESP32-S3 |
|------------|------|-------------------|
| Red | สั้นหนึ่งข้าง | GPIO 15 (ผ่าน R 220Ω) |
| Cathode (-) | ขายาว (กลาง) | GND |
| Green | สั้นอีกข้าง | GPIO 16 (ผ่าน R 220Ω) |
| Blue | สั้นสุดท้าย | GPIO 17 (ผ่าน R 220Ω) |

> หมายเหตุ: หากเป็น Common Anode ให้ต่อขายาวไป VCC (3.3V) แทน และ inverse logic (LOW = ติด)

## โค้ดตัวอย่าง: ปรับสีด้วย PWM

```cpp
const int RED_PIN   = 15;
const int GREEN_PIN = 16;
const int BLUE_PIN  = 17;

// ใช้ ledcAttach สำหรับ Arduino Core 3.x
void setup() {
  Serial.begin(115200);
  ledcAttach(RED_PIN, 5000, 8);
  ledcAttach(GREEN_PIN, 5000, 8);
  ledcAttach(BLUE_PIN, 5000, 8);

  // เริ่มต้นด้วยสีแดง
  setColor(255, 0, 0);
  delay(1000);
}

void setColor(uint8_t r, uint8_t g, uint8_t b) {
  ledcWrite(RED_PIN, r);
  ledcWrite(GREEN_PIN, g);
  ledcWrite(BLUE_PIN, b);
}

void loop() {
  // ไล่สีรุ้งอย่างง่าย (cycle through RGB)
  // Red -> Yellow -> Green -> Cyan -> Blue -> Magenta -> Red
  setColor(255, 0, 0);   delay(500); // Red
  setColor(255, 127, 0); delay(500); // Orange
  setColor(255, 255, 0); delay(500); // Yellow
  setColor(0, 255, 0);   delay(500); // Green
  setColor(0, 255, 255); delay(500); // Cyan
  setColor(0, 0, 255);   delay(500); // Blue
  setColor(255, 0, 255); delay(500); // Magenta
}
```

## การ Fade ระหว่างสี

```cpp
void fadeColor(uint8_t r1, uint8_t g1, uint8_t b1,
               uint8_t r2, uint8_t g2, uint8_t b2, int steps, int delayMs) {
  for (int i = 0; i <= steps; i++) {
    setColor(
      r1 + (r2 - r1) * i / steps,
      g1 + (g2 - g1) * i / steps,
      b1 + (b2 - b1) * i / steps
    );
    delay(delayMs);
  }
}

// ใน loop:
// fadeColor(255,0,0, 0,255,0, 100, 20); // Red -> Green
```

## Workshop
1. ต่อ RGB LED แล้วทดสอบไล่สีรุ้งตามตัวอย่าง
2. ปรับโค้ดให้รับค่าสีผ่าน Serial Monitor รูปแบบ `R,G,B` เช่น `128,0,255`
3. สร้างฟังก์ชัน `setColorHSV(hue, sat, val)` ที่แปลง HSV -> RGB แล้วแสดงสีตาม hue ที่หมุนวน
4. ต่อ Push Button (GPIO 4) ให้กดแล้วเปลี่ยนสีไปยังสีถัดไปใน array ที่กำหนดไว้ (Pink, White, Warm White, etc.)

## อ้างอิง
- [OceanLabz ESP32-S3 RGB LED](https://www.oceanlabz.in/esp32-s3-rgb/)
