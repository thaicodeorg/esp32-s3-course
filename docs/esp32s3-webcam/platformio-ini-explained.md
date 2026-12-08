# อธิบาย platformio.ini สำหรับ ESP32-S3

> เอกสารฉบับนี้อธิบายแต่ละบรรทัดใน `platformio.ini` ที่ใช้กับ ESP32-S3 พร้อมเปรียบเทียบตัวอย่าง 3 แบบ

---

## ตัวอย่างที่ 1: สมบูรณ์แบบ (Full USB Feature)

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
board_build.mcu = esp32s3

build_flags = 
    -DARDUINO_USB_MODE=1
    -DARDUINO_USB_CDC_ON_BOOT=1 
    -DARDUINO_USB_MSC_ON_BOOT=0 
    -DARDUINO_USB_DFU_ON_BOOT=0
    -DCORE_DEBUG_LEVEL=1
    
monitor_speed = 9600
upload_port = /dev/ttyACM0
monitor_port = /dev/ttyACM1
board_upload.flash_size = 4MB
board_build.partitions = Partition_Table.csv
lib_deps = 
    https://github.com/bblanchon/ArduinoJson
    ESP Async WebServer
```

### อธิบายบรรทัดต่อบรรทัด

| บรรทัด | ค่า | ความหมาย |
|--------|-----|---------|
| `platform = espressif32` | — | ระบุ platform สำหรับ ESP32 series (รวม ESP32, ESP32-S2, ESP32-S3, ESP32-C3) |
| `board = esp32-s3-devkitc-1` | — | ระบุบอร์ด model ที่ใช้ มี pin mapping, memory config, upload method |
| `framework = arduino` | — | ใช้ Arduino Framework (อีกตัวเลือก: `espidf`) |
| `board_build.mcu = esp32s3` | — | ระบุ MCU target (ซ้ำกับ board config แต่ช่วย confirm) |
| `build_flags` | `ARDUINO_USB_MODE=1` | USB mode 1 = OTG (USB host เชื่อมต่ออุปกรณ์ภายนอก) |
| `build_flags` | `ARDUINO_USB_CDC_ON_BOOT=1` | เปิดใช้ USB Communication Device Class ตั้งแต่ boot → `Serial` ออกที่ Native USB port |
| `build_flags` | `ARDUINO_USB_MSC_ON_BOOT=0` | ปิด Mass Storage Class (ไม่ให้ ESP32 เป็น flash drive) |
| `build_flags` | `ARDUINO_USB_DFU_ON_BOOT=0` | ปิด Device Firmware Update mode (ไม่ให้เป็น DFU device) |
| `build_flags` | `CORE_DEBUG_LEVEL=1` | ระดับ debug log: 0=None, 1=Error, 2=Warn, 3=Info, 4=Debug, 5=Verbose |
| `monitor_speed = 9600` | 9600 baud | ความเร็ว Serial Monitor |
| `upload_port = /dev/ttyACM0` | Linux device | พอร์ตที่ใช้อัปโหลด firmware |
| `monitor_port = /dev/ttyACM1` | Linux device | พอร์ตที่ใช้ Serial Monitor (แยกจาก upload port) |
| `board_upload.flash_size = 4MB` | 4MB | ขนาด Flash ที่ใช้ (ESP32-S3 N16R8 ควรเป็น `16MB`) |
| `board_build.partitions = Partition_Table.csv` | Custom | ใช้ partition table ที่ custom เอง |
| `lib_deps` | GitHub URL | ติดตั้ง ArduinoJson ตรงจาก GitHub (branch main/master) |
| `lib_deps` | Registry name | ติดตั้ง ESP Async WebServer จาก PlatformIO Registry |

### ⚠️ ข้อควรระวัง
- `upload_port` และ `monitor_port` ใช้ `/dev/ttyACM0` กับ `/dev/ttyACM1` — หมายความว่าใช้ **Native USB port** ไม่ใช่ UART bridge
- `ARDUINO_USB_CDC_ON_BOOT=1` → ต้องเสียบสายที่ Native USB port ถ้าต้องการใช้ `Serial.print()`
- `flash_size = 4MB` อาจน้อยเกินไปสำหรับ N16R8 (ควรเป็น `16MB`)

---

## ตัวอย่างที่ 2: เรียบง่าย (Minimal PSRAM)

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
build_flags = 
  -DARDUINO_USB_CDC_ON_BOOT=1
  -DBOARD_HAS_PSRAM
board_upload.flash_size = 4MB
board_build.partitions = huge_app.csv
```

### อธิบาย

| บรรทัด | ความหมาย |
|--------|---------|
| `ARDUINO_USB_CDC_ON_BOOT=1` | Serial ผ่าน Native USB (ไม่ผ่าน UART bridge) |
| `BOARD_HAS_PSRAM` | เปิดใช้ PSRAM (Pseudo Static RAM) → `ps_malloc()` ใช้งานได้ |
| `flash_size = 4MB` | ระบุ Flash 4MB (ถ้า N16R8 ควรใช้ `16MB`) |
| `huge_app.csv` | Partition table ที่ให้ app ใช้พื้นที่มากที่สุด (~3MB) สำหรับ firmware ใหญ่ |

### เหมาะกับอะไร
- โปรเจคที่ต้องใช้ PSRAM เช่น camera buffer (กล้อง OV2640 ต้อง PSRAM สำหรับ large frame buffer)
- App ขนาดใหญ่ที่ไม่ต้องการ OTA partition
- ใช้กับ ESP32-S3-WROOM-1 (4MB Flash) มากกว่า N16R8

---

## ตัวอย่างที่ 3: Native USB uploadด้วย 1200bps touch

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
build_flags = 
  -DARDUINO_USB_MODE=0
  -DARDUINO_USB_CDC_ON_BOOT=1
  -DBOARD_HAS_PSRAM
build_unflags = -DARDUINO_USB_MODE=1
board_upload.flash_size = 4MB
board_build.partitions = huge_app.csv

board_upload.wait_for_upload_port = yes
board_upload.use_1200bps_touch = yes
```

### อธิบาย

| บรรทัด | ความหมาย |
|--------|---------|
| `ARDUINO_USB_MODE=0` | USB mode 0 = USB OTG Controller (บางบอร์ดต้องใช้) |
| `ARDUINO_USB_CDC_ON_BOOT=1` | เปิด CDC Serial บน Native USB |
| `BOARD_HAS_PSRAM` | เปิดใช้ PSRAM |
| `build_unflags = -DARDUINO_USB_MODE=1` | **ลบ** (undefine) USB_MODE=1 ที่ board default ตั้งไว้ บางบอร์ด default = 1 ทำให้ชน |
| `board_upload.wait_for_upload_port = yes` | หลังจากบอร์ด reset แล้วจะรอให้พอร์ต COM ปรากฏก่อน upload |
| `board_upload.use_1200bps_touch = yes` | ส่ง signal 1200 baud ก่อน upload → บังคับบอร์ดเข้า Bootloader โดยไม่ต้องกดปุ่ม |

### ⚠️ สิ่งสำคัญ: 1200bps Touch

`use_1200bps_touch = yes` เป็นเทคนิคที่ PlatformIO ใช้ **แทนการกดปุ่ม BOOT**:

1. เปิด Serial port ที่ 1200 baud
2. ปิด Serial port ทันที
3. ESP32-S3 จะ detect ว่าเป็น "1200 baud touch" → รีเซ็ตตัวเองเข้า Bootloader
4. PlatformIO รอพอร์ตใหม่ (`wait_for_upload_port`)
5. อัปโหลด firmware

**เหมาะกับ:** บอร์ดที่ไม่มีปุ่ม BOOT หรือต้องการ upload โดยไม่กดปุ่ม

---

## ตารางเปรียบเทียบ 3 ตัวอย่าง

| ฟีเจอร์ | ตัวอย่าง 1 | ตัวอย่าง 2 | ตัวอย่าง 3 |
|---------|-----------|-----------|-----------|
| USB CDC | ✅ เปิด | ✅ เปิด | ✅ เปิด |
| Native USB / UART | Native USB | Native USB | Native USB |
| MSC (Flash Drive) | ❌ ปิด | — (default=0) | — |
| DFU | ❌ ปิด | — | — |
| PSRAM | ❌ (ไม่ระบุ) | ✅ เปิด | ✅ เปิด |
| Flash Size | 4MB | 4MB | 4MB |
| Partition | Custom | huge_app | huge_app |
| Debug Level | Level 1 | Default | Default |
| Upload method | Manual port | Manual port | **1200bps touch** (auto) |
| Library | ArduinoJson + AsyncWebServer | — | — |
| Monitor/Upload port | แยก (ACM0/ACM1) | เดียวกัน | แยก implicitly |

---

## Recommended platformio.ini สำหรับ ESP32-S3 N16R8

หากคุณใช้ **ESP32-S3-DevKitC-1 N16R8** (16MB Flash, 8MB PSRAM) แนะนำ config นี้:

```ini
[env:esp32-s3-n16r8]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

; ===== Flash & PSRAM =====
board_build.arduino.memory_type = qio_opi
board_build.partitions = default_16MB.csv
board_upload.flash_size = 16MB

; ===== USB Native Serial =====
build_flags =
    -D ARDUINO_USB_CDC_ON_BOOT=1
    -D BOARD_HAS_PSRAM
    -D CORE_DEBUG_LEVEL=3        ; Info level

; ===== Upload (auto-detect) =====
upload_speed = 921600

; ===== Monitor =====
monitor_speed = 115200
monitor_filters = esp32_exception_decoder

; ===== Library =====
lib_deps =
    ; เพิ่ม library ที่ใช้ เช่น:
    ; bblanchon/ArduinoJson @ ^6.21.0
```

---

## Cheat Sheet: build_flags ที่ใช้บ่อย

| Flag | ค่า | ผลลัพธ์ |
|------|-----|---------|
| `ARDUINO_USB_MODE` | `0` | USB OTG Controller |
| `ARDUINO_USB_MODE` | `1` | USB OTG (สำหรับบอร์ดที่มี PHY แยก) |
| `ARDUINO_USB_CDC_ON_BOOT` | `0` | Serial ผ่าน UART bridge |
| `ARDUINO_USB_CDC_ON_BOOT` | `1` | Serial ผ่าน Native USB |
| `BOARD_HAS_PSRAM` | — | เปิดใช้ PSRAM (`ps_malloc`, `heap_caps_malloc`) |
| `CORE_DEBUG_LEVEL` | `0`-`5` | ระดับ log: None → Verbose |
| `ARDUINO_USB_MSC_ON_BOOT` | `0`/`1` | Mass Storage (Flash drive mode) |
| `ARDUINO_USB_DFU_ON_BOOT` | `0`/`1` | DFU (firmware update mode) |

## Cheat Sheet: Partition Tables สำหรับ ESP32-S3

| File | Flash | App | OTA | Spiffs | เหมาะกับ |
|------|-------|-----|-----|--------|---------|
| `default.csv` | 4MB | 1.3MB | มี | 1.5MB | ทั่วไป |
| `huge_app.csv` | 4MB | 3MB | มี | 1MB | App ใหญ่ |
| `min_spiffs.csv` | 4MB | 1.9MB | มี | 0.9MB | Spiffs น้อย |
| `default_8MB.csv` | 8MB | 3MB | มี | 3.5MB | N8R8 |
| `default_16MB.csv` | 16MB | 6.5MB | มี | 7MB | **N16R8** |
