# บทที่ 12: Joystick Module กับ ESP32-S3

## บทนำและหลักการทำงาน

Analog Joystick Module เป็นอุปกรณ์อินพุตที่มี 2 แกน (X และ Y) แบบ analog พร้อมปุ่มกด (SW) แบบ digital ภายในประกอบด้วย 2 ตัวต้านทานแบบ potentiometer ที่เชื่อมต่อกับคันโยก เมื่อโยกไปทางใดทางหนึ่งค่าความต้านทานจะเปลี่ยน ทำให้แรงดันไฟฟ้าออกที่ขา X/Y เปลี่ยนตาม

ในขณะที่ไม่ได้โยก ค่าจะอยู่ที่ประมาณครึ่งหนึ่งของ VCC (~1.65V ที่ 3.3V)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Analog Joystick Module (KY-023) × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Joystick Pin | ESP32-S3 |
|-------------|----------|
| VCC | 3.3V |
| GND | GND |
| VRx (X-axis) | GPIO 2 (ADC1_CH1) |
| VRy (Y-axis) | GPIO 3 (ADC1_CH2) |
| SW (Button) | GPIO 4 (INPUT_PULLUP) |

## โค้ดตัวอย่าง

```cpp
const int PIN_X = 2;
const int PIN_Y = 3;
const int PIN_SW = 4;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  pinMode(PIN_SW, INPUT_PULLUP);
}

void loop() {
  int xVal = analogRead(PIN_X);
  int yVal = analogRead(PIN_Y);
  int swState = digitalRead(PIN_SW); // LOW = กด

  Serial.print("X: "); Serial.print(xVal);
  Serial.print(" | Y: "); Serial.print(yVal);
  Serial.print(" | SW: "); Serial.println(swState == LOW ? "PRESSED" : "RELEASED");

  delay(200);
}
```

## การแปลงเป็นทิศทาง

```cpp
String getDirection(int x, int y) {
  int mid = 2048;
  int deadzone = 300;

  if (y < mid - deadzone) return "UP";
  if (y > mid + deadzone) return "DOWN";
  if (x < mid - deadzone) return "LEFT";
  if (x > mid + deadzone) return "RIGHT";
  return "CENTER";
}
```

## Workshop
1. เชื่อมต่อ joystick แล้วอ่านค่า X/Y ในขณะโยกไปทุกทิศทาง บันทึกค่า min/max
2. สร้าง menu บน Serial Monitor โดยใช้ joystick เลื่อนขึ้น/ลงแล้วกด SW เพื่อเลือก
3. ควบคุม servo (จากบทที่ 7) ด้วย joystick แกน X ควบคุุมมุม servo 0-180°
4. สร้างเกม Pong แบบง่ายบน Serial Plotter โดยใช้ joystick เป็น paddle ซ้าย/ขวา

## อ้างอิง
- [OceanLabz ESP32-S3 Joystick](https://www.oceanlabz.in/esp32-s3-joystick-with-arduino-ide/)
