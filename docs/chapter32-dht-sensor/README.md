# บทที่ 32: DHT Temperature/Humidity Sensor กับ ESP32-S3

## บทนำและหลักการทำงาน

DHT11 และ DHT22 เป็นเซ็นเซอร์วัดอุณหภูมิและความชื้นสัมพัทธ์ที่นิยมใช้ ใช้โปรโตคอล One-wire แบบ proprietary ส่งข้อมูล 40 bits (5 bytes): humidity high, humidity low, temperature high, temperature low, checksum

| คุณสมบัติ | DHT11 | DHT22 (AM2302) |
|-----------|-------|----------------|
| อุณหภูมิ | 0-50°C (±2°C) | -40 ถึง 80°C (±0.5°C) |
| ความชื้น | 20-80% (±5%) | 0-100% (±2-5%) |
| Sampling rate | 1 Hz | 0.5 Hz |
| ราคา | ถูกกว่า | แพงกว่า |

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- DHT11 หรือ DHT22 Module
- Resistor 10kΩ (pull-up) ถ้าใช้ sensor แบบไม่มีบนบอร์ด
- สายไฟ Jumper

## การเชื่อมต่อ

| DHT Pin | ESP32-S3 |
|---------|----------|
| VCC | 3.3V (หรือ 5V) |
| Data | GPIO 15 |
| GND | GND |

> **หมายเหตุ**: ต้องต่อ Resistor 10kΩ ระหว่าง VCC กับ Data pin (pull-up) ถ้า module ไม่มี built-in

## Library ที่ต้องการ

ติดตั้งผ่าน Library Manager:
- **DHT sensor library** by Adafruit
- **Adafruit Unified Sensor** (dependency)

## โค้ดตัวอย่าง

```cpp
#include <DHT.h>

#define DHTPIN 15
#define DHTTYPE DHT22   // DHT11 หรือ DHT22

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
  Serial.println("DHT Test Started");
}

void loop() {
  delay(2000);  // DHT22 ต้อง delay อย่างน้อย 2 วินาที
  
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  float f = dht.readTemperature(true);  // Fahrenheit
  
  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }
  
  float hic = dht.computeHeatIndex(t, h, false);
  float hif = dht.computeHeatIndex(f, h);
  
  Serial.print("Humidity: "); Serial.print(h); Serial.print("%  ");
  Serial.print("Temp: "); Serial.print(t); Serial.print("°C ");
  Serial.print(f); Serial.print("°F  ");
  Serial.print("Heat Index: "); Serial.print(hic); Serial.print("°C ");
  Serial.println(hif); Serial.println("°F");
}
```

## การอ่านค่าแบบ Non-blocking (Advanced)

```cpp
#include <DHT.h>

#define DHTPIN 15
#define DHTTYPE DHT22

DHT dht(DHTPIN, DHTTYPE);

unsigned long lastRead = 0;
const unsigned long READ_INTERVAL = 30000;  // 30 วินาที

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  if (millis() - lastRead >= READ_INTERVAL) {
    lastRead = millis();
    
    float h = dht.readHumidity();
    float t = dht.readTemperature();
    
    if (!isnan(h) && !isnan(t)) {
      Serial.printf("Temp: %.1f°C, Humidity: %.1f%%\n", t, h);
      // ส่งไป MQTT/HTTP ที่นี่
    }
  }
  
  // ทำงานอื่นๆ ต่อได้ (non-blocking)
}
```

## Workshop

1. ต่อ DHT22 ทดสอบอ่านค่าอุณหภูมิ/ความชื้น
2. เปรียบเทียบค่ากับเครื่องมือวัดมาตรฐาน
3. สร้าง Data Logger บันทึกค่าทุก 30 วินาทีลง SD Card
4. ส่งข้อมูลขึ้น MQTT/HTTP ไป Server
5. สร้าง Alert เมื่ออุณหภูมิเกิน threshold

## อ้างอิง
- [Newbiely DHT11/DHT22](https://newbiely.com/tutorials/esp32-s3/esp32-s3-dht11)
- [Adafruit DHT Library](https://github.com/adafruit/DHT-sensor-library)
