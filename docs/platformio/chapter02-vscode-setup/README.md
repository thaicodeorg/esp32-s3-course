# บทที่ 2: ติดตั้ง VS Code และ PlatformIO Extension

## บทนำและหลักการทำงาน

PlatformIO ทำงานผ่าน Visual Studio Code (VS Code) ซึ่งเป็น code editor ที่เบา แต่ทรงพลัง มีระบบ extensions ที่ช่วยให้ PlatformIO IDE ทำงานได้เต็มประสิทธิภาพ

## อุปกรณ์ที่ใช้
- Windows 10/11, macOS 12+, หรือ Ubuntu 22.04+
- เน็ตความเร็วสูง (ติดตั้ง Python, PlatformIO Core)
- VS Code

## ขั้นตอนการติดตั้ง

### 1. ดาวน์โหลด VS Code
ไปที่ [code.visualstudio.com](https://code.visualstudio.com) แล้วติดตั้งตามระบบปฏิบัติการของคุณ

### 2. ติดตั้ง PlatformIO Extension
1. เปิด VS Code
2. ไปที่ **Extensions** (แท็บซ้าย หรือกด `Ctrl+Shift+X`)
3. พิมพ์ค้นหา "PlatformIO IDE"
4. กด **Install**
5. รอให้ Extension ติดตั้ง **PlatformIO Core** (Python based) เสร็จ

> หมายเหตุ: การติดตั้งครั้งแรกอาจใช้เวลา 5–10 นาที เพราะต้อง download Python virtual environment และ dependencies

### 3. ตรวจสอบการติดตั้ง
เปิด **Command Palette** (`Ctrl+Shift+P`) พิมพ์ `PlatformIO:` ควรเห็นเมนู PlatformIO ทั้งหมด

หรือคลิกไอคอน **PlatformIO Home** (รูปบ้านด้านล่างซ้าย)

## โครงสร้างโปรเจค PlatformIO ที่ควรรู้จัก

```
my-project/
├── platformio.ini      ← ไฟล์ config หลัก
├── src/                ← โค้ดต้นฉบับ
│   └── main.cpp
├── lib/                ← Library ที่คุณเพิ่มเอง (optional)
├── include/            ← Header files (optional)
└── .pio/               ← Build artifacts (สร้างอัตโนมัติ)
    └── build/
```

## Workshop
1. ติดตั้ง VS Code และ PlatformIO Extension ให้เรียบร้อย
2. เปิด PIO Home แล้วดูส่วนประกอบ: New Project, Device, Libraries, Platforms
3. ตรวจสอบเวอร์ชัน PlatformIO Core ผ่าน Terminal:
   ```bash
   pio --version
   ```
4. เปลี่ยน Terminal Profile ใน VS Code เป็น "PlatformIO CLI" เพื่อใช้ `pio` command ทั่วไป

## อ้างอิง
- [PlatformIO IDE for VS Code](https://docs.platformio.org/en/latest/integration/ide/vscode.html)
