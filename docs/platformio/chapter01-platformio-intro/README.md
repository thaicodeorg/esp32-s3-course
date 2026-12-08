# บทที่ 1: รู้จัก PlatformIO

## บทนำและหลักการทำงาน

**PlatformIO** เป็นแพลตฟอร์มการพัฒนา IoT แบบ cross-platform ที่รองรับบอร์ดมากกว่า 1,500 รุ่น ผ่าน IDE ที่คุ้นเคยอย่าง **Visual Studio Code (VS Code)** โดยไม่ต้องติดตั้ง Arduino IDE แยกต่างหาก

### PlatformIO vs Arduino IDE

| ฟีเจอร์ | Arduino IDE | PlatformIO |
|---------|------------|------------|
| Auto-completion | จำกัด | IntelliSense ครบถ้วน |
| Library Management | Library Manager แบบ manual | `platformio.ini` + Registry |
| Board Config | เลือกจาก menu | `platformio.ini` บันทึก config |
| Version Control | ยาก | ง่าย (ทุกอย่างอยู่ในไฟล์) |
| Multi-project | เปิดทีละ sketch | Workspace หลายโปรเจค |
| Debugging | ไม่มี | GDB / JTAG Built-in |
| Framework | Arduino only | Arduino, ESP-IDF, FreeRTOS และอื่นๆ |

## องค์ประกอบของ PlatformIO

1. **PlatformIO Core (CLI)** — เครื่องมือ command-line จัดการ build, upload, test
2. **PlatformIO IDE (VS Code Extension)** — GUI ครอบจักรวาฬบน VS Code
3. **platformio.ini** — ไฟล์ config หัวใจของทุกโปรเจค
4. **Platform Registry** — คลัง library และ platform ออนไลน์

## อุปกรณ์ที่ใช้
- คอมพิวเตอร์ (Windows / macOS / Linux)
- Visual Studio Code

## Workshop
1. ติดตั้ง VS Code จาก [code.visualstudio.com](https://code.visualstudio.com)
2. ติดตั้ง PlatformIO IDE Extension จาก VS Code Marketplace
3. รอให้ PlatformIO Core ติดตั้งเสร็จ (อาจใช้เวลา 5–10 นาทีครั้งแรก)
4. เปิด PIO Home (รูปบ้านด้านล่าง VS Code) ยืนยันวะติดตั้งสำเร็จ

## อ้างอิง
- [PlatformIO Tutorials](https://docs.platformio.org/en/latest/tutorials/index.html)
