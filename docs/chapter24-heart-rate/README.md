# บทที่ 24: Heart Rate Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

Heart Rate Sensor ที่นิยมใช้กับ Arduino/ESP32 คือ **Pulse Sensor** (หรือโมดูล MAX30100/MAX30102) ในบทนี้จะอ้างอิงการใช้งาน pulse sensor แบบ analog ซึ่งมี photodiode และ LED สีเขียวในตัว เมื่อวางนิ้วบน sensor LED จะส่องผ่านเนื้อเยื่อและ photodiode จับความเปลี่ยนแปลงของแสงที่ถูกดูดกลืนโดยเลือด (photoplethysmography - PPG)

ข้อจำกัด: ค่าที่ได้เป็นเชิงสัมพัทธ์ ไม่ใช่ BPM ที่แม่นยำเหมือนเครื่องมือทางการแพทย์

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- Pulse Sensor / Heart Rate Module × 1
- สายไฟ Jumper

## การเชื่อมต่อ

| Sensor Pin | ESP32-S3 |
|-----------|----------|
| VCC | 3.3V |
| GND | GND |
| Signal (AO) | GPIO 1 (ADC1_CH0) |

## โค้ดตัวอย่าง: อ่านค่าและหา Peak

```cpp
const int PULSE_PIN = 1;
const int LED_PIN = 2;

int threshold = 2500; // ปรับตาม sensor และสภาพแสง
unsigned long lastBeatTime = 0;
int beatCount = 0;
unsigned long startMillis = 0;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  pinMode(LED_PIN, OUTPUT);
  Serial.println("Place your finger on the sensor...");
}

void loop() {
  int signal = analogRead(PULSE_PIN);
  Serial.println(signal);

  if (signal > threshold) {
    unsigned long now = millis();
    if (now - lastBeatTime > 300) { // กันซ้ำ (debounce)
      lastBeatTime = now;
      digitalWrite(LED_PIN, HIGH);
      beatCount++;
    }
  } else {
    digitalWrite(LED_PIN, LOW);
  }

  // คำนวณ BPM ทุก 15 วินาที
  if (millis() - startMillis >= 15000) {
    int bpm = beatCount * 4; // beat ใน 15s * 4 = BPM
    if (bpm > 40 && bpm < 200) {
      Serial.print("Estimated BPM: ");
      Serial.println(bpm);
    }
    beatCount = 0;
    startMillis = millis();
  }

  delay(10);
}
```

## ข้อควรระวัง

- ต้องวางนิ้วให้นิ่งและไม่กดแรงเกินไป
- แสง ambient อาจรบกวนการอ่านค่า ควรใช้ในที่ร่ม
- ค่า BPM ที่คำนวณเป็นการประมาณการเบื้องต้น

## Workshop
1. ต่อ sensor แล้ววางนิ้วสบายๆ ดูค่า ADC ใน Serial Plotter ของ Arduino IDE
2. ปรับ threshold ให้เหมาะสมกับค่า peak ที่ได้
3. แสดง BPM โดยประมาณทุก 15 วินาทีบน Serial Monitor
4. (ขั้นสูง) ใช้ library `PulseSensorPlayground` เพื่อคำนวณ BPM ที่แม่นยำขึ้น

## อ้างอิง
- [OceanLabz ESP32-S3 Heart Rate](https://www.oceanlabz.in/esp32-s3-monitor-heart-rate-with-arduino-ide/)
- [PulseSensor.com](https://pulsesensor.com/)
