# บทที่ 6: Upload, Monitor และแก้ไขปัญหาเบื้องต้น

## บทนำและหลักการทำงาน

PlatformIO ให้ความยืดหยุ่นในการอัปโหลดและตรวจสอบผลลัพธ์มากกว่า Arduino IDE เราสามารถเลือกพอร์ต upload/monitor แยกกันได้ และมีระบบ error message ที่ละเอียดกว่า

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- VS Code + PlatformIO Extension

## การอัปโหลด (Upload)

### อัปโหลดผ่าน UART Port (ค่าเริ่มต้น)

เสียบสาย USB-C ที่พอร์ต **UART** (ที่มีชิป bridge CH343/CP2102) แล้วกด Upload:

```ini
[env:uart-upload]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

upload_protocol = esptool      ; ใช้ esptool (ค่าเริ่มต้น)
upload_port = COM5             ; หรือ /dev/ttyUSB0
upload_speed = 921600          ; ความเร็ว upload
```

### อัปโหลดผ่าน Native USB (USB-OTG)

เสียบสาย USB-C ที่พอร์ต **USB** (ตรงเข้า GPIO 19/20) แล้วตั้งค่า:

```ini
[env:usb-upload]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

upload_protocol = dfu          ; Device Firmware Update
; หรือ
upload_protocol = esp-builtin  ; JTAG built-in (ใช้กับ Native USB)

build_flags = -D ARDUINO_USB_CDC_ON_BOOT=1
```

> หมายเหตุ: อัปโหลดผ่าน Native USB อาจต้องกด **BOOT** → **RST** เพื่อเข้า Download mode

## การตรวจสอบผลลัพธ์ (Serial Monitor)

### เปิด Serial Monitor

- กดปุ่ม **Serial Monitor** ใน VS Code (รูปปลั๊ก)
- หรือใช้ Shortcut: `Ctrl+Shift+P` → "PlatformIO: Serial Monitor"
- หรือ CLI:

```bash
pio device monitor --baud 115200
```

### ตั้งค่า Serial Monitor

```ini
monitor_speed = 115200
monitor_port = COM5
monitor_filters = esp32_exception_decoder  ; แกะรหัส Exception
monitor_raw = no
```

### ตัวอย่างการใช้ CLI Commands

```bash
# Build โปรเจค
pio run

# Build เฉพาะ environment
pio run -e esp32-s3-n16r8

# Upload
pio run --target upload

# Upload เฉพาะ environment
pio run -e esp32-s3-n16r8 --target upload

# Upload แล้วเปิด monitor ต่อ
pio run --target upload && pio device monitor

# Clean build files
pio run --target clean
```

## การแก้ไขปัญหา Upload (Troubleshooting)

| อาการ | สาเหตุ | วิธีแก้ |
|--------|--------|---------|
| `Failed to connect to ESP32-S3: ...` | ไม่เข้า Download mode | กด BOOT ค้าง → กด RST → ปล่อย BOOT |
| `Permission denied: /dev/ttyUSB0` | Linux: user ไม่มีสิทธิ์ | `sudo usermod -aG dialout $USER` แล้ว logout/login |
| `COM port not found` | Driver ไม่ครบ | ติดตั้ง CH343 / CP210x driver |
| Upload ช้ามาก | Baud rate ต่ำ | เพิ่ม `upload_speed = 921600` |
| Upload ผ่านสำเร็จแต่ LED ไม่ติด | framework/board ผิด | ตรวจสอบ `board` และ `framework` |

### การใช้ Auto-Reset (ไม่ต้องกดปุ่ม)

บางบอร์ดสนับสนุน auto-reset ผ่าน DTR/RTS signal:

```ini
upload_protocol = esptool
upload_resetmethod = rst
```

> หมายเหตุ: ESP32-S3-DevKitC-1 บางรุ่นรองรับ auto-reset ผ่าน UART Bridge แต่บางรุ่นต้องกดปุ่ม BOOT/RST เอง

## Workshop
1. สร้างโปรเจค Blink แล้วลอง upload ผ่าน UART port
2. เปลี่ยนเป็น Native USB port แล้ว upload โดยกด BOOT→RST
3. เปิด Serial Monitor ด้วย filters = esp32_exception_decoder
4. ลองใช้ CLI รันคำสั่ง `pio run --target upload && pio device monitor`

## อ้างอิง
- [PlatformIO Upload & Monitor](https://docs.platformio.org/en/latest/platforms/espressif32.html)
- [ESP32-S3 Uploading and Monitoring](https://community.platformio.org/t/esp32-s3-uploading-and-monitoring/42813)
