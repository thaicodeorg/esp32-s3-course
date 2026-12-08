# บทที่ 10: platformio.ini ขั้นสูง และสรุป PlatformIO

## บทนำและหลักการทำงาน

`platformio.ini` เป็นไฟล์ config ที่ทรงพลังมากกว่าที่คิด สามารถกำหนดได้ตั้งแต่ build flags, compiler options, custom scripts, pre/post actions และการจัดการ environment หลายตัวในโปรเจคเดียว บทนี้รวบรวมเทคนิคขั้นสูงที่มักใช้กับ ESP32-S3 N16R8

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 (N16R8)
- VS Code + PlatformIO Extension

---

## 1. Environment หลายตัวในโปรเจคเดียว

```ini
[platformio]
default_envs = esp32-s3-n16r8-dev    ; env เริ่มต้น

; ====== Development Environment ======
[env:esp32-s3-n16r8-dev]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

; Debug flags + verbose
build_type = debug
build_flags =
    -D CORE_DEBUG_LEVEL=5
    -D ARDUINO_USB_CDC_ON_BOOT=0

monitor_speed = 115200
lib_deps =
    bblanchon/ArduinoJson @ ^6.21.0

; ====== Production Environment ======
[env:esp32-s3-n16r8-prod]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

; Optimize for size, disable debug
build_type = release
build_flags =
    -D CORE_DEBUG_LEVEL=0
    -D ARDUINO_USB_CDC_ON_BOOT=1
    -Os                          ; Optimize size

; Flash & PSRAM
board_build.arduino.memory_type = qio_opi
board_build.partitions = default_16MB.csv
board_upload.flash_size = 16MB

lib_deps =
    bblanchon/ArduinoJson @ ^6.21.0

monitor_speed = 115200
```

**สลับ environment:**
- VS Code: คลิกที่ชื่อ env ด้านล่าง VS Code → เลือก Build target
- CLI: `pio run -e esp32-s3-n16r8-prod`

---

## 2. Custom Build Flags สำหรับ ESP32-S3

```ini
build_flags =
    ; USB CDC
    -D ARDUINO_USB_CDC_ON_BOOT=1
    
    ; Debug level
    -D CORE_DEBUG_LEVEL=5          ; 0=None, 1=Error, 2=Warn, 3=Info, 4=Debug, 5=Verbose
    
    ; ปิด Wi-Fi/BLE หากไม่ใช้ (ประหยัดพลังงาน)
    -D CONFIG_DISABLE_HAL_LOCKS=1
    
    ; PSRAM Enable
    -D BOARD_HAS_PSRAM
    
    ; Custom macro
    -D MY_DEVICE_NAME=\"MyESP32S3\"
    -D SENSOR_PIN=25
    
    ; Compiler flags
    -Wall                          ; Show all warnings
    -Wextra                        ; Extra warnings
```

---

## 3. Pre/Post Actions (Scripts ก่อน/หลัง Build)

```ini
extra_scripts = pre:pre_build.py, post:post_build.py
```

ไฟล์ `pre_build.py`:
```python
Import("env")

# รันก่อน build
env.Execute("echo 'Starting build...'")

# ตั้งค่า build flags แบบ dynamic
env.Append(CPPDEFINES=[("BUILD_TIMESTAMP", env.subst("$UNIX_TIME"))])
```

ไฟล์ `post_build.py`:
```python
Import("env")

# รันหลัง build สำเร็จ
env.AddPostAction("$BUILD_DIR/${PROGNAME}.elf",
    env.VerboseAction("size $BUILD_DIR/${PROGNAME}.elf", "Calculating firmware size..."))
```

---

## 4. ตั้งค่า Partitions แบบ Custom

หากต้องการ partition table ที่กำหนดเอง สร้างไฟล์ `custom_partitions.csv` ใน root โปรเจค:

```csv
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x6000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 0xF00000,   ; 15 MB app
storage,  data, spiffs,  0x1000000, 0x600000, ; 6 MB filesystem
```

ใน `platformio.ini`:
```ini
board_build.partitions = custom_partitions.csv
```

---

## 5. ตัวอย่าง platformio.ini ที่สมบูรณ์สำหรับ ESP32-S3 N16R8

```ini
; ============================================================
; ESP32-S3 N16R8 PlatformIO Configuration
; Complete reference for development & production
; ============================================================

[platformio]
default_envs = dev

; ===== COMMON SETTINGS (ใช้ร่วมกันทุก env) =====
[common]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
lib_deps =
    bblanchon/ArduinoJson @ ^6.21.0
    adafruit/Adafruit NeoPixel @ ^1.11.0

; ===== DEVELOPMENT =====
[env:dev]
extends = common

build_type = debug
build_flags =
    -D CORE_DEBUG_LEVEL=5
    -D ARDUINO_USB_CDC_ON_BOOT=0

upload_speed = 921600
monitor_filters = esp32_exception_decoder

; ===== PRODUCTION (N16R8 Full Specs) =====
[env:production]
extends = common

build_type = release
build_flags =
    -D CORE_DEBUG_LEVEL=0
    -D ARDUINO_USB_CDC_ON_BOOT=0
    -D BOARD_HAS_PSRAM
    -Os

; Flash & PSRAM
board_build.arduino.memory_type = qio_opi
board_build.partitions = default_16MB.csv
board_upload.flash_size = 16MB

; Upload via Native USB
upload_protocol = esp-builtin
upload_speed = 921600

; Debug
[env:debug]
extends = common

build_type = debug
debug_tool = esp-builtin
debug_init_break = tbreak setup

build_flags =
    -D CORE_DEBUG_LEVEL=5
    -D ARDUINO_USB_CDC_ON_BOOT=1

upload_protocol = esp-builtin
```

---

## สรุป: คำสั่ง PlatformIO CLI ที่ใช้บ่อย

```bash
# สร้างโปรเจค
pio project init --board esp32-s3-devkitc-1

# Build
pio run
pio run -e production           ; build เฉพาะ env

# Upload
pio run --target upload

# Upload + Monitor
pio run --target upload && pio device monitor

# Clean
pio run --target clean
pio run --target fullclean        ; ลบ build + libdeps

# Monitor
pio device monitor --baud 115200

# Library
pio lib search "dht22"
pio lib install "bblanchon/ArduinoJson"
pio lib update

# Debug
pio debug

# Platform update
pio platform update espressif32
```

---

## Workshop สรุป
1. สร้างโปรเจคที่มี `platformio.ini` แบบหลาย environment (dev, production, debug)
2. สลับ build ระหว่าง dev และ production แล้วเปรียบเทียบ firmware size
3. ตั้งค่า Custom partition table แล้ว upload ทดสอบ
4. เขียน `pre_build.py` ที่ print timestamp ก่อน build
5. ใช้ CLI รันคำสั่ง `pio run -e production --target upload && pio device monitor`

## อ้างอิง
- [GitHub: esp32-platformio.ini-configs](https://github.com/kylefmohr/esp32-platformio.ini-configs)
- [PlatformIO Project Configuration](https://docs.platformio.org/en/latest/projectconf.html)
