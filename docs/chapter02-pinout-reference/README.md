# บทที่ 2: ESP32-S3 Pinout Reference

## บทนำและหลักการทำงาน

การรู้จักขา (Pin) ของ ESP32-S3 เป็นพื้นฐานสำคัญในการต่อวงจรกับเซ็นเซอร์และอุปกรณ์ต่างๆ บอร์ด ESP32-S3-DevKitC-1 มี GPIO pin ทั้งหมด 45 ขา (รวมทั้งบอร์ด) โดยส่วนใหญ่เป็นมัลติฟังก์ชัน (Multifunction I/O)

## ข้อควรระวังเกี่ยวกับขา GPIO

- **GPIO 19–20**: เป็นขา USB OTG ใช้สำหรับ USB Serial/JTAG Controller
- **GPIO 26–32**: เชื่อมต่อกับ Flash/PSRAM ภายใน ห้ามใช้งานทั่วไป
- **GPIO 33–37**: เชื่อมต่อกับ Octal SPI PSRAM ห้ามใช้งานทั่วไป
- **GPIO 38–39**: ใช้สำหรับ SPI0/Flash เท่านั้น
- **ADC1** ใช้ขา GPIO 1–10 ได้ (ยกเว้น GPIO 6–7 ที่เป็นขา USB OTG)
- **ADC2** ใช้ขา GPIO11–14 ได้ แต่หากใช้ Wi-Fi อาจมีผลต่อความแม่นยำ

## ตาราง Pinout หลัก

| GPIO | ชื่อขา | ฟังก์ชันหลัก | หมายเหตุ |
|------|--------|-------------|----------|
| **3V3** | 3.3V Power | จ่ายไฟ 3.3V ให้วงจรภายนอก | ขา power out (จ่ายออกสูงสุด ~500 mA) |
| **EN** | Reset | รีเซ็ตชิป | Active LOW (ต่อกับ push button) |
| **GPIO 0** | Boot | Strapping pin | ใช้สำหรับ download mode (กดค้าง + RESET) |
| **GPIO 1–10** | ADC1_CHx | Analog Input | อ่านค่าแอนะล็อก 12-bit |
| **GPIO 11–14** | ADC2_CHx | Analog Input | อ่านค่าแอนะล็อก 12-bit |
| **GPIO 15–18** | SPI / GPIO | ใช้งานทั่วไปได้ | ไม่มีข้อจำกัดพิเศษ |
| **GPIO 19–20** | USB_D-/USB_D+ | USB OTG | ห้ามใช้เป็น GPIO ทั่วไป |
| **GPIO 21–25** | I2C/UART/GPIO | ใช้งานทั่วไปได้ | ปลอดภัยที่สุดสำหรับมือใหม่ |
| **GPIO 26–32** | Flash/PSRAM | ภายในใช้ | **ห้าม**ต่อภายนอก |
| **GPIO 33–48** | Octal PSRAM | ภายในใช้ | **ห้าม**ต่อภายนอก |
| **5V / VBUS** | 5V Input | รับไฟจาก USB-C | หรือจ่ายออกได้จำกัด (ขึ้นกับ USB port) |
| **GND** | Ground | กราวน์ | มีหลายขา (ควรใช้ขาที่ใกล้ signal ที่สุด) |

## ขาไฟที่ต้องเข้าใจก่อน

### 3V3
- เป็นแรงดัน output 3.3V จาก regulator บนบอร์ด
- เหมาะสำหรับให้พลังงานกับ sensor และ module ที่ใช้ 3.3V logic
- อย่าดึงกระแสเกิน ~500 mA รวมทั้งบอร์ด ESP32 และวงจรภายนอก

### 5V / VBUS
- VBUS คือแรงดัน 5V ที่มาจากสาย USB-C โดยตรง
- บางบอร์ดมีขา 5V แยกจาก VBUS ให้ตรวจสอบ silkscreen
- เหมาะสำหรับให้พลังงานกับ servo, relay module, หรืออุปกรณ์ที่ใช้ 5V

### GND
- มีขา GND หลายขา (บางบอร์ดมี 5–8 ขา)
- ควรเลือกขา GND ที่อยู่ใกล้กับ signal pin ที่ใช้งานเพื่อลด noise

## Strapping Pins คืออะไร และทำไมต้องรู้

Strapping Pins เป็นขาที่ ESP32-S3 อ่านค่าตอน boot เพื่อกำหนดโหมดการทำงาน ถ้าสถานะของขาเหล่านี้ผิดพลาดตอน boot อาจทำให้บอร์ดเข้าไปยังโหมดที่ไม่ต้องการได้:

| Strapping Pin | หน้าที่ |
|---------------|---------|
| **GPIO 0** | Boot mode: LOW = Download mode, HIGH = Normal boot |
| **GPIO 3** | ROM log print (ใช้ในการ debug ระดับต่ำ) |
| **GPIO 45** | กำหนดสัญญาณนาฬิกาภายใน (VDD_SPI) |
| **GPIO 46** | กำหนด ROM debug logging |

> **ข้อควรระวัง:** หลีกเลี่งใช้ GPIO 0, 3, 45, 46 ถ้าเป็นไปได้ โดยเฉพาะ GPIO 0 ที่เป็นปุ่ม BOOT อยู่แล้วบนบอร์ด

## Onboard RGB LED

บอร์ด ESP32-S3-DevKitC-1 บางรุ่นมี RGB LED 3 สีติดตั้งบนบอร์ด (GPIO 48) แต่บางบอร์ดดั้งเดิมมีเพียง LED สีฟ้า/เขียว 1 ดวง (GPIO 2) ให้ตรวจสอบ:

| รุ่นบอร์ด | Onboard LED | GPIO |
|-----------|-------------|------|
| ESP32-S3-DevKitC-1 (early) | LED สีฟ้า/เขียว | GPIO 2 |
| ESP32-S3-DevKitC-1 (v1.1+) | RGB LED (NeoPixel style) | GPIO 48 |
| ESP32-S3-DevKitM-1 | LED สีฟ้า | GPIO 2 |

หากบอร์ดของคุณมี RGB LED ที่ GPIO 48 ต้องใช้ library **Adafruit_NeoPixel** แทน digitalWrite เพื่อควบคุมสี

## ขาคอมมูนิเคชันมาตรฐาน

| โปรโตคอล | Default Pins | หมายเหตุ |
|----------|-------------|----------|
| I2C (SDA) | GPIO 8 | เปลี่ยนได้ |
| I2C (SCL) | GPIO 9 | เปลี่ยนได้ |
| SPI (MOSI) | GPIO 11 | เปลี่ยนได้ |
| SPI (MISO) | GPIO 13 | เปลี่ยนได้ |
| SPI (SCK) | GPIO 12 | เปลี่ยนได้ |
| SPI (CS) | GPIO 10 | เปลี่ยนได้ |
| UART0 (TX) | GPIO 43 | USB Serial |
| UART0 (RX) | GPIO 44 | USB Serial |

> หมายเหตุ: สำหรับ ESP32-S3 บางบอร์ด I2C default อยู่ที่ GPIO 8/9 แต่บางบอร์ดอาจใช้ GPIO 17/18 สำหรับ DevKitC-1 ให้ตรวจสอบ silkscreen บนบอร์ดของคุณ

## รูป Pinout อ้างอิง

ดูรูปภาพประกอบในโฟลเดอร์ `assets/` ของบทนี้

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- สายไฟ Jumper (optional สำหรับทดสอบ)

## Workshop
1. จับบอร์ด ESP32-S3 ของคุณแล้วระบุตำแหน่งขา 3V3, GND, GPIO 0, GPIO 2 และ GPIO 8/9 (หรือ 17/18)
2. เปิดเว็บไซต์ผู้ผลิตบอร์ดของคุณอีกครั้งแล้วเปรียบเทียบ pinout ว่าตรงกับตารางนี้หรือไม่
3. จดลงกระดาษว่าคุณจะใช้ GPIO ใดในโปรเจคของคุณ

## อ้างอิง
- [ESP32-S3 Technical Reference Manual](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [OceanLabz ESP32-S3 Pinout](https://www.oceanlabz.in/esp32-s3-devkit-pinout-reference/)
