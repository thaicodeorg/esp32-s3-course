# บทที่ 16: Rotary Encoder กับ ESP32-S3

## บทนำและหลักการทำงาน

Rotary Encoder เป็นอุปกรณ์อินพุตแบบหมุนที่ส่งสัญญาณ digital 2 ช่องสัญญาณ (A และ B) เพื่อบอกทิศทางการหมุนและจำนวน step วิธีทำงาน:
- เมื่อหมุน clockwise (CW) สัญญาณ A จะนำหน้า B
- เมื่อหมุน counter-clockwise (CCW) สัญญาณ B จะนำหน้า A
- การอ่านทั้งสองขาพร้อมกันทำให้รู้ทิศทาง

ส่วนมากมีปุ่มกด (push button switch) ในตัว เมื่อกดลง

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Rotary Encoder Module (KY-040) × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Encoder Pin | ESP32-S3 |
|------------|----------|
| CLK (A) | GPIO 21 |
| DT (B) | GPIO 22 |
| SW (Button) | GPIO 23 (INPUT_PULLUP) |
| VCC | 3.3V |
| GND | GND |

## โค้ดตัวอย่าง

```cpp
#define CLK_PIN 21
#define DT_PIN  22
#define SW_PIN  23

int counter = 0;
int lastStateCLK;
unsigned long lastButtonPress = 0;

void setup() {
  Serial.begin(115200);
  pinMode(CLK_PIN, INPUT_PULLUP);
  pinMode(DT_PIN, INPUT_PULLUP);
  pinMode(SW_PIN, INPUT_PULLUP);
  lastStateCLK = digitalRead(CLK_PIN);
  Serial.println("Rotary Encoder Ready");
}

void loop() {
  int currentStateCLK = digitalRead(CLK_PIN);

  if (currentStateCLK != lastStateCLK && currentStateCLK == LOW) {
    if (digitalRead(DT_PIN) != currentStateCLK) {
      counter++;
      Serial.println("Clockwise");
    } else {
      counter--;
      Serial.println("Counter-Clockwise");
    }
    Serial.print("Counter: ");
    Serial.println(counter);
  }
  lastStateCLK = currentStateCLK;

  // ตรวจจับปุ่มกด (debounce)
  if (digitalRead(SW_PIN) == LOW && millis() - lastButtonPress > 200) {
    Serial.println("Button pressed!");
    lastButtonPress = millis();
  }
}
```

## Workshop
1. ต่อ encoder แล้วหมุนซ้าย/ขวา ตรวจสอบว่าตัวนับเปลี่ยนถูกทิศทางหรือไม่
2. แก้โค้ดให้หมุนหนึ่งครั้งแล้วเปลี่ยนค่า brightness ของ LED (PWM) ที่ GPIO 2
3. สร้าง menu scroll บน Serial Monitor: หมุนเลื่อน, กดปุ่มเลือก option
4. ต่อ OLED (บท 17) แล้วใช้ encoder เป็น volume knob ที่แสดงค่าบนจอ

## อ้างอิง
- [OceanLabz ESP32-S3 Rotary Encoder](https://www.oceanlabz.in/esp32-s3-rotary-encoder-with-arduino-ide/)
