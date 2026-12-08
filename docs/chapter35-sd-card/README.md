# บทที่ 35: SD Card กับ ESP32-S3

## บทนำและหลักการทำงาน

ESP32-S3 รองรับ SD Card ผ่าน SDMMC Host Controller (4-bit mode) หรือ SPI Mode ใช้เก็บข้อมูล Log, รูปภาพ, ไฟล์ Config, Web Files ได้

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- MicroSD Card Module (SPI หรือ SDMMC)
- MicroSD Card (Class 10, UHS-I แนะนำ)

## การเชื่อมต่อ

### SPI Mode (ง่ายกว่า)

| SD Card Pin | ESP32-S3 |
|------------|----------|
| CS | GPIO 5 |
| MOSI | GPIO 11 |
| MISO | GPIO 13 |
| SCK | GPIO 12 |
| VCC | 3.3V |
| GND | GND |

### SDMMC Mode (4-bit, เร็วกว่า) - ต้องใช้ GPIO เฉพาะ

| SD Card Pin | ESP32-S3 |
|------------|----------|
| CLK | GPIO 39 |
| CMD | GPIO 38 |
| D0 | GPIO 40 |
| D1 | GPIO 41 |
| D2 | GPIO 42 |
| D3 | GPIO 43 |

## Library

Arduino built-in: `SD.h` (SPI), `SD_MMC.h` (SDMMC)

## โค้ดตัวอย่าง: SPI Mode

```cpp
#include <SD.h>
#include <SPI.h>

#define SD_CS 5

void setup() {
  Serial.begin(115200);
  
  if (!SD.begin(SD_CS)) {
    Serial.println("SD Card Mount Failed");
    return;
  }
  
  uint8_t cardType = SD.cardType();
  if (cardType == CARD_NONE) {
    Serial.println("No SD Card");
    return;
  }
  
  Serial.print("SD Card Type: ");
  if (cardType == CARD_MMC) Serial.println("MMC");
  else if (cardType == CARD_SD) Serial.println("SDSC");
  else if (cardType == CARD_SDHC) Serial.println("SDHC");
  
  uint64_t cardSize = SD.cardSize() / (1024 * 1024);
  Serial.printf("SD Card Size: %llu MB\n", cardSize);
  
  // เขียนไฟล์
  File file = SD.open("/test.txt", FILE_WRITE);
  if (file) {
    file.println("Hello ESP32-S3 SD Card!");
    file.close();
    Serial.println("File written");
  }
  
  // อ่านไฟล์
  file = SD.open("/test.txt", FILE_READ);
  if (file) {
    Serial.println("File content:");
    while (file.available()) Serial.write(file.read());
    file.close();
  }
  
  // แสดงรายการไฟล์
  File root = SD.open("/");
  while (File file = root.openNextFile()) {
    Serial.printf("FILE: %s  SIZE: %d\n", file.name(), file.size());
    file.close();
  }
}

void loop() {}
```

## โค้ดตัวอย่าง: Data Logger

```cpp
#include <SD.h>
#include <SPI.h>
#include <time.h>

#define SD_CS 5
const char* LOG_FILE = "/datalog.csv";

void setup() {
  Serial.begin(115200);
  if (!SD.begin(5)) {
    Serial.println("SD init failed!");
    while(1);
  }
  
  // สร้าง header ถ้ายังไม่มีไฟล์
  if (!SD.exists(LOG_FILE)) {
    File file = SD.open(LOG_FILE, FILE_WRITE);
    file.println("timestamp,temperature,humidity,pressure");
    file.close();
  }
  
  configTime(0, 0, "pool.ntp.org");  // sync time
}

void logData(float temp, float hum, float press) {
  File file = SD.open(LOG_FILE, FILE_APPEND);
  if (file) {
    time_t now = time(nullptr);
    struct tm* tm = localtime(&now);
    char timestamp[32];
    strftime(timestamp, sizeof(timestamp), "%Y-%m-%d %H:%M:%S", tm);
    
    file.printf("%s,%.2f,%.2f,%.2f\n", timestamp, temp, hum, press);
    file.close();
  }
}

void loop() {
  // จำลองอ่านเซ็นเซอร์
  float t = random(200, 350) / 10.0;
  float h = random(400, 800) / 10.0;
  float p = random(9900, 10200) / 10.0;
  
  logData(t, h, p);
  Serial.println("Logged");
  delay(10000);
}
```

## Workshop

1. ทดสอบ Mount SD Card อ่าน/เขียนไฟล์
2. สร้าง CSV Data Logger บันทึกข้อมูลเซ็นเซอร์
3. เก็บรูปภาพจาก Camera ลง SD Card
4. Host Web Files จาก SD Card (Web Server on SD)
4. Over-the-Air (OTA) Update จากไฟล์บน SD Card

## อ้างอิง
- [ESP32 SD Card](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/storage/sdmmc.html)
- [Newbiely SD Card](https://newbiely.com/tutorials/esp32-s3/esp32-s3-sd-card)
