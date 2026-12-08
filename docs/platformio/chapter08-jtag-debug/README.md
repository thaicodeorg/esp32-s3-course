# บทที่ 8: JTAG Debug บน ESP32-S3

## บทนำและหลักการทำงาน

ESP32-S3 มี **USB Serial/JTAG Controller** ในตัว ทำให้สามารถใช้ JTAG debugging ได้ผ่านพอร์ต USB โดยไม่ต้องตัวดีบักแยกภายนอก (external debugger) เช่น ESP-Prog หรือ Segger J-Link การ debug ผ่าน JTAG ช่วยให้:

- ตั้ง Breakpoint ในโค้ด
- Step through code line-by-line
- ดูค่าตัวแปรแบบ real-time
- ดู Call stack

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1 (มี Built-in JTAG)
- VS Code + PlatformIO Extension
- สาย USB-C

## การตั้งค่า platformio.ini สำหรับ Debug

```ini
[env:esp32-s3-debug]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino

; --- JTAG Debug ---
debug_tool = esp-builtin          ; ใช้ built-in JTAG ของ ESP32-S3
debug_init_break = tbreak setup     ; หยุดที่ setup()

; Build flags สำหรับ debug
build_type = debug                ; หรือ release
build_flags =
    -D CORE_DEBUG_LEVEL=5         ; Verbose logging
    -D ARDUINO_USB_CDC_ON_BOOT=1  ; Serial ผ่าน Native USB

upload_protocol = esp-builtin
monitor_speed = 115200
```

## ขั้นตอนการ Debug

### 1. เสียบสาย USB
เสียบสาย USB-C เข้าที่พอร์ต **ESP32-S3 USB** (Native USB / OTG) — ต่อตรงที่ GPIO 19/20 ไม่ผ่าน bridge

### 2. เริ่ม Debug Session

ใน VS Code:
1. เปิดไฟล์ `src/main.cpp`
2. กด **F5** หรือ click **Run and Debug** (รูปแมลง)
3. PlatformIO จะ build ด้วย debug flags จากนั้น upload และ attach GDB

หรือผ่าน CLI:
```bash
pio debug --interface=gdb -t "pioaddinit" -e esp32-s3-debug
```

### 3. ใช้งาน Debug Controls

เมื่อ debug session เริ่มแล้ว VS Code จะแสดง control bar:

| ปุ่ม | ชื่อ | หน้าที่ |
|------|------|---------|
| ▶️ | Continue (F5) | ทำงานต่อจาก breakpoint |
| ⏸️ | Step Over (F10) | ข้าม function ไปบรรทัดถัดไป |
| ⬇️ | Step Into (F11) | เข้าไปใน function |
| ⬆️ | Step Out (Shift+F11) | ออกจาก function |
| 🔄 | Restart (Ctrl+Shift+F5) | เริ่ม debug ใหม่ |
| ⏹️ | Stop (Shift+F5) | หยุด debug |

### 4. ตั้ง Breakpoint

คลิกด้านซ้ายของบรรทัด code (ในช่องที่แสดงตัวเลขบรรทัด) เพื่อตั้ง breakpoint:

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);   // ← ตั้ง breakpoint ที่นี่
  
  int x = 5;
  int y = 10;
  int z = x + y;              // ← หรือที่นี่
  Serial.println(z);
}
```

เมถ่าถึง breakpoint VS Code จะหยุด และคุณสามารถดูค่า `x`, `y`, `z` ใน **Variables** panel

## การดู Memory / Registers

ใน VS Code Debug panel:
- **Variables:** ดูค่าตัวแปร local/global
- **Watch:** เพิ่ม expression ที่ต้องการ monitor เช่น `digitalRead(2)`
- **Call Stack:** ดูว่าฟังก์ชันใดเรียกฟังก์ชันใดอยู่
- **Debug Console:** รันคำสั่ง GDB เช่น `info registers`

## ข้อจำกัดของ JTAG บน ESP32-S3

- **ใช้ Native USB เท่านั้น** — JTAG ไม่ทำงานผ่าน UART bridge
- **Arduino Framework** — JTAG debug รองรับจำกัดใน Arduino framework แบบ full-featured ใช้ **ESP-IDF** ได้ดีกว่า
- **Watchpoint จำกัด** — ESP32-S3 มี hardware breakpoint/watchpoint จำนวนจำกัด (2 hardware breakpoints)

## Workshop
1. ตั้งค่า `platformio.ini` สำหรับ debug ตามตัวอย่างข้างต้น
2. สร้างโปรเจค Blink ที่มีตัวแปร counter และ if-else
3. ตั้ง breakpoint ที่ line `digitalWrite()`
4. กด F5 (Debug) แล้ว Step Over ผ่านโค้ด ดูค่าตัวแปรเปลี่ยน
5. ดู Call Stack และ Variables panel

## อ้างอิง
- [JTAG Built-in Debugger ESP32-S3](https://community.platformio.org/t/how-to-use-jtag-built-in-debugger-of-the-esp32-s3-in-platformio/36042)
- [PlatformIO Debugging](https://docs.platformio.org/en/latest/plus/debugging.html)
