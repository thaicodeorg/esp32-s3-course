# บทที่ 4: การตั้งค่า Board และ platformio.ini

## บทนำและหลักการทำงาน

ไฟล์ `platformio.ini` คือไฟล์ config หัวใจของโปรเจค PlatformIO ที่ใช้กำหนดทุกอย่าง: บอร์ด, framework, upload port, monitor speed, build flags และอื่นๆ เมื่อคุณ push code ไป GitHub เพื่อนร่วมทีมแค่ clone และ build ได้ทันทีโดยไม่ต้องตั้งค่า IDE ใหม่

## อุปกรณ์ที่ใช้
- VS Code + PlatformIO Extension
- ESP32-S3-DevKitC-1 (N16R8)

## โครงสร้าง platformio.ini พื้นฐาน

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
```

## ตัวอย่าง platformio.ini ที่สมบูรณ์

```ini
; PlatformIO Project Configuration File
; https://docs.platformio.org/en/latest/projectconf.html

[env:esp32-s3-devkitc-1]
platform = espressif32        ; Platform สำหรับ ESP32 series
board = esp32-s3-devkitc-1    ; Board ที่ใช้
framework = arduino           ; Framework: Arduino

; --- Serial Monitor ---
monitor_speed = 115200
monitor_port = COM5           ; ระบุ COM port (Windows) หรือ /dev/ttyUSB0 (Linux)

; --- Upload ---
upload_port = COM5
upload_speed = 921600         ; ความเร็ว upload (optional)

; --- Build Options ---
build_flags =
    -D ARDUINO_USB_CDC_ON_BOOT=0  ; ใช้ UART port สำหรับ Serial
    ; -D ARDUINO_USB_CDC_ON_BOOT=1  ; ใช้ Native USB port สำหรับ Serial

; --- Library ---
lib_deps =
    ; เพิ่ม library ที่จำเป็น เช่น:
    ; bblanchon/ArduinoJson @ ^6.21.0
    ; adafruit/Adafruit SSD1306 @ ^2.5.7

; --- Debug (JTAG) ---
; debug_tool = esp-builtin
; debug_init_break = tbreak setup
```

## ความแตกต่างของ Board IDs

| Board Name | Board ID (platformio.ini) | หมายเหตุ |
|-----------|---------------------------|----------|
| ESP32-S3-DevKitC-1 | `esp32-s3-devkitc-1` | Board มาตรฐาน ใช้ในหลักสูตรนี้ |
| DFRobot Romeo ESP32-S3 | `dfrobot_romeo_esp32s3` | Board สำหรับหุ่นยนต์ |
| Espressif ESP32-S3-DevKitC-1-N8 | `esp32-s3-devkitc-1-n8` | Variation Flash 8MB |

### วิธีหา Board ID ที่ถูกต้อง

1. ไปที่ [PlatformIO Board Explorer](https://docs.platformio.org/en/latest/boards/index.html)
2. ค้นหา "ESP32-S3"
3. คลิกบอร์ดที่ตรงกับบอร์ดของคุณ
4. ดูชื่อในส่วน "Configuration" (ค่า `board`)

หรือค้นผ่าน CLI:
```bash
pio boards "esp32-s3"
```

## การสร้าง Environment หลายตัว

```ini
[env:esp32-s3-uart]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
build_flags = -D ARDUINO_USB_CDC_ON_BOOT=0

[env:esp32-s3-native-usb]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
build_flags = -D ARDUINO_USB_CDC_ON_BOOT=1

; สลับ environment:
; คลิกที่ชื่อ env ด้านล่าง VS Code → เลือก Build
```

## Workshop
1. สร้างโปรเจคใหม่ แล้วเปิดดู `platformio.ini` ที่สร้างอัตโนมัติ
2. เพิ่ม `monitor_speed = 115200` และ `upload_speed = 921600`
3. สร้าง Environment 2 ตัว: หนึ่งตัวใช้ UART (CDC=0) และอีกตัวใช้ Native USB (CDC=1)
4. ลองเปลี่ยน board เป็น `dfrobot_romeo_esp32s3` แล้ว build ดูว่าต่างกันหรือไม่

## อ้างอิง
- [PlatformIO Project Configuration](https://docs.platformio.org/en/latest/projectconf.html)
- [ESP32-S3 Board Config](https://docs.platformio.org/en/latest/boards/espressif32/esp32-s3-devkitc-1.html)
