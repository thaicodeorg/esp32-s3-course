# บทที่ 19: RGB LED Module (KY-016) กับ ESP32-S3

## บทนำและหลักการทำงาน

RGB LED Module หรือ KY-016 เป็นโมดูลที่ประกอบด้วย RGB LED พร้อมตัวต้านทานจำกัดกระแสในตัวแล้ว ทำให้ต่อตรงกับ GPIO ของ ESP32-S3 ได้ทันทีโดยไม่ต้องต่อ resistor เพิ่ม

โมดูลนี้แตกต่างจากการต่อ RGB LED แบบมือต่อ (บทที่ 9) ตรงที่:
- มี built-in resistors
- มี header pin สะดวกต่อ Jumper
- มักเป็น Common Cathode

การควบคุมทำผ่าน PWM เช่นเดียวกับ RGB LED ทั่วไป

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- KY-016 RGB LED Module × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| KY-016 Pin | ESP32-S3 |
|-----------|----------|
| R (Red) | GPIO 15 |
| G (Green) | GPIO 16 |
| B (Blue) | GPIO 17 |
| GND (-) | GND |

## โค้ดตัวอย่าง

```cpp
const int R_PIN = 15;
const int G_PIN = 16;
const int B_PIN = 17;

void setup() {
  Serial.begin(115200);
  ledcAttach(R_PIN, 5000, 8);
  ledcAttach(G_PIN, 5000, 8);
  ledcAttach(B_PIN, 5000, 8);
}

void setColor(uint8_t r, uint8_t g, uint8_t b) {
  ledcWrite(R_PIN, r);
  ledcWrite(G_PIN, g);
  ledcWrite(B_PIN, b);
}

void loop() {
  setColor(255, 0, 0);   delay(500);  // Red
  setColor(0, 255, 0);   delay(500);  // Green
  setColor(0, 0, 255);   delay(500);  // Blue
  setColor(255, 255, 0); delay(500);  // Yellow
  setColor(0, 255, 255); delay(500);  // Cyan
  setColor(255, 0, 255); delay(500);  // Magenta
  setColor(255, 255, 255); delay(500); // White
}
```

## การควบคุมผ่าน Serial

```cpp
void loop() {
  if (Serial.available()) {
    String cmd = Serial.readStringUntil('\n');
    cmd.trim();
    // รูปแบบ: R,G,B เช่น "128,0,255"
    int r = cmd.substring(0, cmd.indexOf(',')).toInt();
    int c1 = cmd.indexOf(',');
    int g = cmd.substring(c1 + 1, cmd.indexOf(',', c1 + 1)).toInt();
    int c2 = cmd.indexOf(',', c1 + 1);
    int b = cmd.substring(c2 + 1).toInt();
    setColor(r, g, b);
  }
}
```

## Workshop
1. ต่อ KY-016 แล้วทดสอบไล่สีตามตัวอย่าง
2. สร้าง "Mood Lamp" ที่เปลี่ยนสีช้าๆ โดยใช้การ interpolate ระหว่างสี
3. รับค่าจาก LDR (บท 11) แล้วปรับความสว่างของ RGB ให้สว่างขึ้นในที่มืด มืดลงในที่สว่าง
4. ใช้ rotary encoder (บท 16) เลือก preset สี (Red, Warm White, Blue, etc.) แล้วกดเลือก

## อ้างอิง
- [OceanLabz ESP32-S3 RGB LED Module](https://www.oceanlabz.in/esp32-s3-rgb-led-module-with-arduino-ide/)
