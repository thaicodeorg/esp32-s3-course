# บทที่ 5: ตั้งค่า Flash และ PSRAM สำหรับ ESP32-S3 N16R8

## บทนำและหลักการทำงาน

ESP32-S3 N16R8 มี Flash 16MB และ PSRAM 8MB ซึ่งมากกว่า ESP32 รุ่นธรรมดาหลายเท่า แต่ค่าเริ่มต้นของ PlatformIO อาจไม่ใช้ทรัพยากรทั้งหมดนี้ เราต้องตั้งค่า `partition_table` และ `board_build.partition` เพื่อให้โปรแกรมใช้ Flash/PSRAM ได้เต็มที่

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 (N16R8)
- VS Code + PlatformIO Extension

## Partition Table

ESP32-S3 แบ่ง Flash เป็นพื้นที่ย่อยๆ (partitions):
- **factory:** เก็บ firmware หลัก
- **ota_0 / ota_1:** เก็บ firmware สำหรับ Over-The-Air update
- **nvs:** เก็บค่า configuration
- **vfs / spiffs:** เก็บไฟล์ระบบ

สำหรับ N16R8 เราสามารถใช้ partition table ที่มีขนาด app ใหญ่กว่าปกติได้

## การตั้งค่าใน platformio.ini

### ตั้งค่าสำหรับ N16R8 (Flash 16MB, PSRAM 8MB)

```ini
[env:esp32-s3-n16r8]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

; --- Flash & PSRAM ---
board_build.arduino.memory_type = qio_opi    ; QIO Flash + OPI PSRAM
board_build.partitions = default_16MB.csv     ; Partition 16MB
board_upload.flash_size = 16MB

; --- PSRAM Enable ---
build_flags =
    -D BOARD_HAS_PSRAM
    -D CONFIG_SPIRAM_USE=1
    -D CONFIG_SPIRAM_TYPE_ESP32S3RAM=1

monitor_speed = 115200
```

### partition_table ที่ PlatformIO รองรับ

| Partition File | Flash Size | App Size | เหมาะสำหรับ |
|---------------|-----------|---------|------------|
| `default.csv` | 4 MB | 1.3 MB | ESP32 ทั่วไป |
| `default_8MB.csv` | 8 MB | 3 MB | N8R8 |
| `default_16MB.csv` | 16 MB | 6.5 MB | N16R8 |
| `huge_app.csv` | 4 MB | 3 MB | App ใหญ่ |
| `min_spiffs.csv` | 4 MB | 1.9 MB | ต้องการ Flash เหลือเยอะ |

## การตรวจสอบ Flash/PSRAM โดยโค้ด

```cpp
#include <Arduino.h>

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.print("Flash Size: ");
  Serial.print(ESP.getFlashChipSize() / 1024 / 1024);
  Serial.println(" MB");

  Serial.print("PSRAM Size: ");
  Serial.print(ESP.getPsramSize() / 1024 / 1024);
  Serial.println(" MB");

  Serial.print("Free PSRAM: ");
  Serial.print(ESP.getFreePsram() / 1024);
  Serial.println(" KB");
}

void loop() { }
```

**ผลลัพธ์ที่คาดหวัง (N16R8):**
```
Flash Size: 16 MB
PSRAM Size: 8 MB
Free PSRAM: 8388 KB
```

## การใช้ PSRAM ในโค้ด

```cpp
// จองหน่วยความจำใน PSRAM
uint8_t* psram_buffer = (uint8_t*)ps_malloc(1024 * 1024);  // 1 MB ใน PSRAM

if (psram_buffer == NULL) {
  Serial.println("PSRAM allocation failed!");
} else {
  Serial.println("Allocated 1MB in PSRAM");
  // ใช้งาน buffer ที่นี่...
  free(psram_buffer);
}
```

> หมายเหตุ: PSRAM มีความเร็วช้ากว่า Internal RAM อย่าใช้สำหรับ buffer ที่ต้องเข้าถึงบ่อย

## Workshop
1. สร้างโปรเจคใหม่ ตั้งค่า `board_build.partitions = default_16MB.csv`
2. อัปโหลดโค้ดตรวจสอบ Flash/PSRAM และตรวจสอบผลลัพธ์ว่าได้ 16MB / 8MB
3. เปรียบเทียบ: ลองเปลี่ยนเป็น `default.csv` แล้ว build upload ดูผลต่าง
4. ลองจองหน่วยความจำใน PSRAM ขนาด 2MB แล้วบันทึกข้อมูลลงไป

## อ้างอิง
- [GitHub: ESP32 PlatformIO Flash & PSRAM Configurations](https://github.com/sivar2311/ESP32-PlatformIO-Flash-and-PSRAM-configurations)
- [PlatformIO Board Build Options](https://docs.platformio.org/en/latest/platforms/espressif32.html#partition-tables)
