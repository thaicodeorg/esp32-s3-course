# บทที่ 6: Button ควบคุม LED

## บทนำและหลักการทำงาน

การอ่านสถานะของปุ่มกด (Push Button) เป็นการใช้งาน GPIO ในโหมด **Input** ที่พื้นฐานที่สุด โดยเมื่อกดปุ่มจะทำให้ขาที่เชื่อมต่อมีสถานะเปลี่ยนจาก HIGH เป็น LOW (หรือกลับกัน)

ESP32-S3 มี **Internal Pull-up Resistor** ในตัว ทำให้ไม่จำเป็นต้องต่อตัวต้านทาน Pull-up ภายนอกเสมอไป เมื่อกำหนดขาเป็น `INPUT_PULLUP` ขาจะอยู่ที่ HIGH เมื่อไม่มีอะไรต่อ และตกเป็น LOW เมื่อกดปุ่มเชื่อมต่อกับ GND

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Tactile Push Button (SW) × 1 ![Push Button](../assets/components/push-button.png)
- LED สีใดก็ได้ × 1 ![LED](../assets/components/led.png)
- Resistor 330Ω × 1 (จำกัดกระแส LED) ![Resistor](../assets/components/resistor.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ (Pin Connection)

| อุปกรณ์ | ขา 1 | ขา 2 | ESP32-S3 |
|---------|------|------|----------|
| Push Button | ขาหนึ่ง | GND | GND |
| Push Button | ขาอีกด้าน | — | GPIO 4 |
| LED | Anode (+) | — | GPIO 5 (ผ่าน R 330Ω) |
| LED | Cathode (-) | — | GND |

> หมายเหตุ: ใช้ `INPUT_PULLUP` บน GPIO 4 จึงไม่ต้องต่อ pull-up resistor ภายนอก

## โค้ดตัวอย่าง

```cpp
const int BUTTON_PIN = 4;  // ปุ่มต่อ GND -> GPIO 4 (ใช้ internal pull-up)
const int LED_PIN    = 5;  // LED ต่อ GPIO 5

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  Serial.println("Button + LED Demo Started");
}

void loop() {
  int buttonState = digitalRead(BUTTON_PIN);

  if (buttonState == LOW) {       // กดปุ่ม -> ต่อกับ GND -> LOW
    digitalWrite(LED_PIN, HIGH);  // เปิดไฟ
    Serial.println("Button Pressed - LED ON");
  } else {
    digitalWrite(LED_PIN, LOW);   // ปิดไฟ
    Serial.println("Button Released - LED OFF");
  }

  delay(100); // debounce เบื้องต้น
}
```

## การแก้ปัญหา Bounce (Debouncing)

ปุ่มกดแบบกลไกจะมีการสั่นสะเทือน (bounce) เมื่อกดหรือปล่อย ทำให้อ่านค่าได้หลายครั้งในช่วงเวลาสั้นๆ วิธีแก้:

1. **Software Debounce** (delay หรือเช็คเวลา)
2. **Hardware Debounce** (ต่อ capacitor 0.1µF คู่กับปุ่ม)

### ตัวอย่าง Debounce ด้ว software:
```cpp
unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 50;
int lastButtonState = HIGH;
int ledState = LOW;

void loop() {
  int reading = digitalRead(BUTTON_PIN);
  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }
  if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading == LOW && ledState == LOW) {
      ledState = HIGH;
      digitalWrite(LED_PIN, HIGH);
    } else if (reading == HIGH && ledState == HIGH) {
      ledState = LOW;
      digitalWrite(LED_PIN, LOW);
    }
  }
  lastButtonState = reading;
}
```

## Workshop
1. ต่อวงจรตาม diagram แล้วอัปโหลดโค้ดตัวอย่าง ทดสอบกดปุ่มว่า LED เปิด/ปิดตามที่ต้องการหรือไม่
2. แก้โค้ดให้กดครั้งหนึ่ง LED toggle ON/OFF (ไม่ต้องค้างปุ่ม)
3. เพิ่มปุ่มที่สอง (GPIO 6) เพื่อทำให้ LED กระพริบเร็ว/ช้าได้
4. ทดลองบันทึกจำนวนครั้งที่กดปุ่มแล้วแสดงผลทาง Serial Monitor

## อ้างอิง
- [OceanLabz ESP32-S3 Button Controlled LED](https://www.oceanlabz.in/esp32-s3-button-controlled-led-with-arduino-ide/)
