# บทที่ 1: รู้จัก ESP32-S3 N16R8

## บทนำและหลักการทำงาน

ESP32-S3 เป็นไมโครคอนโทรลเลอร์รุ่นล่าสุดจาก Espressif ที่พัฒนาต่อยอดมาจาก ESP32 แบบดั้งเดิม โดยมีจุดเด่นคือใช้ CPU dual-core **Xtensa LX7** ความเร็วสูงสุด **240 MHz** พร้อมรองรับ **Wi-Fi 802.11 b/g/n** และ **Bluetooth 5 (LE)** แบบ built-in

รุ่น **N16R8** ที่ใช้ในบทเรียนนี้หมายถึง:
- **N16** = Flash Memory 16 MB (262144 Kbit)
- **R8** = PSRAM (Pseudo Static RAM) 8 MB

นั่นหมายความว่าบอร์ดตัวนี้มีหน่วยความจำสำหรับเก็บโปรแกรมและข้อมูลมากกว่า ESP32 รุ่นธรรมดาหลายเท่า เหมาะสำหรับโปรเจคที่ต้องประมวลผลภาพ เสียง หรือใช้งาน AI ขั้นพื้นฐานบน edge device

## คุณสมบัติเด่น

| คุณสมบัติ | รายละเอียด |
|-----------|------------|
| CPU | Dual-core Xtensa LX7 @ 240 MHz |
| Flash | 16 MB (Quad SPI) |
| PSRAM | 8 MB (Octal SPI, สูงสุด 120 MB/s) |
| Wi-Fi | 802.11 b/g/n, 2.4 GHz |
| Bluetooth | BLE 5 + BLE Mesh |
| ADC | 2 ช่อง (ADC1: 7 ขา, ADC2: 10 ขา) |
| DAC | ขาดเฉพาะ ESP32-S3 (ไม่มี DAC แบบ ESP32) |
| USB | On-chip USB OTG + USB Serial/JTAG Controller |
| Security | Secure boot, digital signature, HMAC, World Controller |

## รูปแบบบอร์ดที่ใช้ในหลักสูตร

บอร์ดที่ใช้คือ **ESP32-S3-DevKitC-1** หรือ **ESP32-S3-DevKitM-1** ซึ่งเป็นบอร์ดพัฒนาที่มีขาต่อ GPIO ทั้งหมดออกมาเป็น pin header แบบ 0.1 นิ้ว ติดตั้ง USB-to-UART bridge, regulator 3.3V, ปุ่ม BOOT และ RESET พร้อม LED บนบอร์ดต่อที่ GPIO 2

## อุปกรณ์ที่ใช้ในบทนี้
- ESP32-S3-DevKitC-1 (N16R8) ![ESP32-S3 DevKitC-1](../assets/components/esp32-s3-devkitc-1.png)
- สาย USB-C
- คอมพิวเตอร์ที่ติดตั้ง Arduino IDE

## Workshop
เพียงแค่ตรวจสอบว่าบอร์ดของคุณต่อ USB แล้วเปิดไฟ LED สีฟ้าบนบอร์ดติด (บางบอร์ดอาจติดไฟ power LED) และพร้อมเขียนโปรแกรมในบทถัดไป

## อ้างอิง
- [ESP32-S3 Datasheet – Espressif](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [ESP32-S3-DevKitC-1 User Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html)
