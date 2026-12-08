# บทที่ 25: Momentary Push Button กับ ESP32-S3

## บทนำและหลักการทำงาน

Momentary Push Button เป็นปุ่มกดแบบตรรกะ (logic) ที่ส่งสัญญาณเฉพาะขณะกดเท่านั้น (normally open) แตกต่างจาก switch toggle ที่สถานะคงที่จนกว่าจะสั่งให้เปลี่ยน

ในบทนี้จะเน้นที่การใช้งาน momentary button เพื่อ trigger event เช่น กดครั้งหนึ่งแล้ว toggle สถานะ หรือกดถือค้างแล้วทำงานต่อเนื่อง

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Tactile Push Button × 1
- LED + Resistor 330Ω × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Button | ESP32-S3 |
|--------|----------|
| ขาหนึ่ง | GPIO 4 (INPUT_PULLUP) |
| ขาอีกด้าน | GND |

| LED | ESP32-S3 |
|-----|----------|
| Anode (+) | GPIO 5 (ผ่าน R 330Ω) |
| Cathode (-) | GND |

## โค้ดตัวอย่าง: Toggle LED ด้วย One-Shot Button

```cpp
const int BTN_PIN = 4;
const int LED_PIN = 5;

bool ledState = false;
bool lastBtnState = HIGH;
unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 50;

void setup() {
  pinMode(BTN_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  bool reading = digitalRead(BTN_PIN);

  if (reading != lastBtnState) {
    lastDebounceTime = millis();
  }

  if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading == LOW && lastBtnState == HIGH) {
      // ตรวจจับ falling edge (กดปุ่ม)
      ledState = !ledState;
      digitalWrite(LED_PIN, ledState);
      Serial.println(ledState ? "LED ON" : "LED OFF");
    }
  }

  lastBtnState = reading;
}
```

## Workshop
1. กดปุ่มครั้งหนึ่ง LED toggle เปิด/ปิด (ไม่ต้องค้าง)
2. นับจำนวนครั้งที่กดปุ่ม แสดงบน Serial Monitor
3. สร้าง double-click detector: กดสองครั้งเร็วๆ ภายใน 500 ms ให้ LED กระพริบ 3 ครั้ง
4. รวมกับ OLED (บท 17) เพื่อสร้าง menu กดปุ่มเพื่อเลื่อน cursor และ long-press เพื่อเลือก

## อ้างอิง
- [OceanLabz ESP32-S3 Momentary Button](https://www.oceanlabz.in/esp32-s3-momentary-push-button-with-arduino-ide/)
