# บทที่ 3: สร้างโปรเจคใหม่กับ ESP32-S3

## บทนำและหลักการทำงาน

การสร้างโปรเจค PlatformIO สำหรับ ESP32-S3 ทำได้ 2 วิธี: ผ่าน PIO Home GUI หรือผ่าน Command Line (CLI) ทั้งสองวิธีจะสร้างโครงสร้างโปรเจคพร้อม `platformio.ini` ที่ตั้งค่าบอร์ดและ framework ให้พร้อมใช้

## อุปกรณ์ที่ใช้
- VS Code + PlatformIO Extension
- ESP32-S3-DevKitC-1 (N16R8)
- สาย USB-C

## วิธีที่ 1: สร้างผ่าน PIO Home (GUI)

1. เปิด **PlatformIO Home** (รูปบ้าน)
2. กด **"New Project"**
3. กรอกรายละเอียด:
   - **Name:** `my-esp32s3-project`
   - **Board:** ค้นหา `ESP32-S3-DevKitC-1` หรือ `esp32-s3-devkitc-1`
   - **Framework:** เลือก `Arduino`
   - **Location:** เลือกโฟลเดอร์ที่ต้องการ
4. กด **Finish** แล้วรอสร้างโปรเจค (PlatformIO จะ download toolchain ในครั้งแรก)

## วิธีที่ 2: สร้างผ่าน Command Line

เปิด PlatformIO Terminal (ใน VS Code) แล้วรัน:

```bash
pio project init --board esp32-s3-devkitc-1 --project-option "framework=arduino"
```

หรือสร้างในโฟลเดอร์ที่กำหนด:

```bash
mkdir my-esp32s3-project && cd my-esp32s3-project
pio project init --board esp32-s3-devkitc-1
```

## โค้ดตัวอย่าง: Blink

ไฟล์ `src/main.cpp`:

```cpp
#include <Arduino.h>

const int LED_PIN = 2;  // Onboard LED บน ESP32-S3-DevKitC-1

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  Serial.println("ESP32-S3 on PlatformIO!");
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  Serial.println("LED ON");
  delay(500);
  digitalWrite(LED_PIN, LOW);
  Serial.println("LED OFF");
  delay(500);
}
```

## การ Build โปรเจค

กดปุ่ม **Build** (รูปเครื่องหมายถูกด้านล่าง VS Code) หรือใช้ Shortcut:
- `Ctrl+Alt+B` หรือ `Cmd+Alt+B`

หรือผ่าน CLI:
```bash
pio run
```

## การอัปโหลด (Upload)

1. เสียบ ESP32-S3 ผ่าน USB-C
2. เลือก Port ใน `platformio.ini` (ถ้าจำเป็น):
   ```ini
   upload_port = COM5  ; Windows
   upload_port = /dev/ttyUSB0  ; Linux
   ```
3. กด **Upload** (รูปลูกศรขึ้น) หรือ `Ctrl+Alt+U`

หรือผ่าน CLI:
```bash
pio run --target upload
```

## การเปิด Serial Monitor

กด **Serial Monitor** (รูปปลั๊ก) หรือ:
```bash
pio device monitor --baud 115200
```

ตั้งค่า Baud rate ใน `platformio.ini`:
```ini
monitor_speed = 115200
```

## Workshop
1. สร้างโปรเจค PIO ใหม่ชื่อ `esp32s3-first-project`
2. ใส่โค้ด Blink แล้ว Build (ต้องผ่าน 0 error)
3. Upload ลง ESP32-S3 และตรวจสอบว่า LED กระพริบ
4. เปิด Serial Monitor แล้วดูข้อความ "LED ON / LED OFF"
5. ลองเปลี่ยน delay เป็น 100 ms แล้ว Build + Upload อีกครั้ง

## อ้างอิง
- [PlatformIO ESP32-S3 Board](https://docs.platformio.org/en/latest/boards/espressif32/esp32-s3-devkitc-1.html)
- [DFRobot Romeo ESP32-S3](https://docs.platformio.org/en/latest/boards/espressif32/dfrobot_romeo_esp32s3.html)
