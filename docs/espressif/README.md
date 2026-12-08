# ESP32-S3-DevKitC-1 v1.0 — คู่มือผู้ใช้ (ฉบับแปลภาษาไทย)

> **แหล่งที่มา:** [ESP32-S3-DevKitC-1 v1.0 User Guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.0.html) โดย Espressif Systems
> 
> **เอกสารฉบับนี้** เป็นการแปลจากเอกสารทางการของ Espressif เพื่อให้ผู้ใช้งานภาษาไทยสามารถอ้างอิงข้อมูลจากผู้ผลิตชิปโดยตรงได้
>
> **สารบัญหลักสูตร:** [หน้าหลัก](../README.md)

---

## ภาพรวม

**ESP32-S3-DevKitC-1** เป็นบอร์ดพัฒนา (Development Board) ระดับเริ่มต้นที่ติดตั้งโมดูล ESP32-S3-WROOM-1, ESP32-S3-WROOM-1U หรือ ESP32-S3-WROOM-2 ซึ่งเป็นโมดูล MCU (Microcontroller Unit) แบบ Wi-Fi + Bluetooth® Low Energy ทั่วไป ที่รวมฟังก์ชัน Wi-Fi และ Bluetooth Low Energy ครบถ้วน

ขา I/O (Input/Output) ส่วนใหญ่บนโมดูลถูกนำออกมายัง Header Pin ทั้งสองด้านของบอร์ด เพื่อให้เชื่อมต่อได้ง่าย นักพัฒนาสามารถต่ออุปกรณ์ภายนอกด้วยสาย Jumper หรือเสียบ ESP32-S3-DevKitC-1 ลงบน Breadboard ได้

## รูปบอร์ด ESP32-S3-DevKitC-1

![ESP32-S3-DevKitC-1 with ESP32-S3-WROOM-1 Module](assets/esp32-s3-devkitc-1-v1-isometric.png)

---

## โครงสร้างเอกสาร

เอกสารฉบับนี้ประกอบด้วยส่วนหลักดังนี้:

- **เริ่มต้นใช้งาน (Getting Started):** ภาพรวมของบอร์ด และคำแนะนำการตั้งค่าฮาร์ดแวร์/ซอฟต์แวร์
- **อ้างอิงฮาร์ดแวร์ (Hardware Reference):** ข้อมูลฮาร์ดแวร์โดยละเอียด
- **รายละเอียดรุ่นฮาร์ดแวร์ (Hardware Revision Details):** ประวัติการแก้ไข และปัญหาที่ทราบ
- **เอกสารที่เกี่ยวข้อง (Related Documents):** ลิงก์ไปยังเอกสารอื่นๆ

---

## เริ่มต้นใช้งาน (Getting Started)

### คำอธิบายอุปกรณ์ (Description of Components)

ดูรูปบอร์ดด้านล่าง คำอธิบายอุปกรณ์หลักจะเรียงตามทิศทางทวนเข็มนาฬิกา:

![ESP32-S3-DevKitC-1 ด้านหน้า](assets/ESP32-S3-DevKitC-1_v2-annotated-photo.png)

| อุปกรณ์หลัก | คำอธิบาย |
|------------|---------|
| **ESP32-S3-WROOM-1 / 1U / 2** | โมดูล MCU Wi-Fi + Bluetooth Low Energy ที่มี peripheral ครบครัน รองรับการเร่งประมวลผล neural network และ signal processing โมดูล ESP32-S3-WROOM-1 และ ESP32-S3-WROOM-2 มี PCB antenna ในตัว ส่วน ESP32-S3-WROOM-1U มี connector สำหรับต่อ external antenna |
| **5V to 3.3V LDO** | Power regulator แปลงแรงดัน 5V เป็น 3.3V |
| **Pin Headers** | GPIO pins ทั้งหมดที่ใช้งานได้ (ยกเว้น SPI bus สำหรับ flash) ถูกนำออกมาเป็น pin header สำหรับเชื่อมต่อและโปรแกรม |
| **USB-to-UART Port** | พอร์ต Micro-USB ใช้สำหรับจ่ายไฟ อัปโหลด firmware และสื่อสารกับชิปผ่าน USB-to-UART bridge |
| **Boot Button** | ปุ่มดาวน์โหลด (Download) กดค้าง Boot แล้วกด Reset เพื่อเข้าสู่ Firmware Download mode |
| **Reset Button** | กดเพื่อรีสตาร์ทระบบ |
| **ESP32-S3 USB Port** | USB OTG interface แบบ full-speed ตามมาตรฐาน USB 1.1 ใช้สำหรับจ่ายไฟ อัปโหลด firmware สื่อสารด้วยโปรโตคอล USB 1.1 และ JTAG debugging |
| **USB-to-UART Bridge** | ชิป bridge เดี่ยว รองรับอัตราการถ่ายโอนข้อมูลสูงสุด 3 Mbps |
| **RGB LED** | Addressable RGB LED ควบคุมโดย GPIO48 |
| **3.3V Power On LED** | ติดเมื่อ USB power เชื่อมต่อกับบอร์ด |

> **หมายเหตุ:** สำหรับบอร์ดที่ใช้โมดูล ESP32-S3-WROOM-1/1U ที่มีหน่วยความจำ Octal SPI flash/PSRAM และบอร์ดที่ใช้ ESP32-S3-WROOM-2 ขา GPIO35, GPIO36 และ GPIO37 จะถูกใช้สำหรับการสื่อสารภายในของ ESP32-S3 กับหน่วยความจำ SPI flash/PSRAM ดังนั้นจึงไม่สามารถใช้งานภายนอกได้

### เปรียบเทียบพอร์ต USB ทั้ง 2 ช่องอย่างละเอียด

บอร์ด ESP32-S3-DevKitC-1 มีพอร์ต USB 2 ช่อง ซึ่งมีวงจรภายในและหน้าที่ต่างกันโดยสิ้นเชิง:

#### 🔌 พอร์ตที่ 1: USB-to-UART (มักเขียนว่า `UART` หรือ `COM`)

ไฟสัญญาณจากพอร์ตนี้จะวิ่งผ่าน **ชิปแปลงสัญญาณ USB-to-Serial** บนบอร์ด (เช่น **CH343P** หรือ **CP2102**) ก่อนส่งเข้าขา `TX0` และ `RX0` ของ ESP32-S3

| หน้าที่ | คำอธิบาย |
|---------|---------|
| **อัปโหลดโค้ด** | ช่องมาตรฐานที่เสถียรที่สุดสำหรับการอัปโหลดโปรแกรม เพราะวงจรชิปแปลงจะสั่งรีเซ็ตและเข้าโหมด Bootloader ให้อัตโนมัติ |
| **Serial Monitor** | ใช้รับ-ส่งข้อความผ่าน `Serial.print()` โดยต้องตั้ง Baud Rate ให้ตรงกัน (เช่น `115200`) |
| **เสถียรภาพ** | พอร์ต COM ในคอมพิวเตอร์จะไม่หายไปเวลาบอร์ดรีเซ็ตตัวเอง ทำให้ไล่ดู Error ตั้งแต่ตอน Boot ได้ครบถ้วน |

#### 🔌 พอร์ตที่ 2: ESP32-S3 Native USB (มักเขียนว่า `USB` หรือ `OTG`)

ไฟสัญญาณจากพอร์ตนี้จะ **ต่อตรงเข้าขา GPIO 19 (D-) และ GPIO 20 (D+)** ของชิป ESP32-S3 โดยไม่ผ่านชิปแปลงตัวกลาง

| หน้าที่ | คำอธิบาย |
|---------|---------|
| **USB Device (Device Mode)** | บอร์ดทำตัวเป็น คีย์บอร์ด, เมาส์, จอยสติ๊ก (HID), แฟลชไดรฟ์ (MSC) หรืออุปกรณ์ MIDI |
| **USB Host (OTG)** | นำแฟลชไดรฟ์, กล้อง USB หรือคีย์บอร์ดมาเสียบที่บอร์ดเพื่อให้ ESP32-S3 อ่านข้อมูลได้ |
| **Program & JTAG Debug** | อัปโหลดโค้ดด้วยความเร็วสูง และทำ Hardware Debug แบบเจาะลึกโดยไม่ต้องตัวดีบักแยก |
| **ข้อควรระวัง** | ทุกครั้งที่บอร์ดรีเซ็ต พอร์ตในคอมพิวเตอร์จะหลุดแล้วเชื่อมต่อใหม่ชั่วคราว |

### 📋 ตารางสรุป: เลือกเสียบช่องไหน?

| ลักษณะการใช้งาน | ช่องที่แนะนำ |
|---|---|
| **เขียนโค้ดทั่วไป / ดู Serial Monitor แบบเสถียร** | **USB-to-UART** |
| **จำลอง HID (คีย์บอร์ด, เมาส์) / USB Host / JTAG** | **ESP32-S3 Native USB** |

> **ใน Arduino IDE:** `Tools → USB CDC On Boot`
> - ใช้งานทั่วไป → **Disabled** (Serial ออกที่ UART port)
> - ใช้ Native USB → **Enabled** (Serial ออกที่ Native USB port)

---

## พัฒนาแอปพลิเคชัน (Start Application Development)

ก่อนเปิดไฟบอร์ด โปรดตรวจสอบให้แน่ใจว่าบอร์ดอยู่ในสภาพดี ไม่มีรอยเสียหายที่มองเห็นได้

### ฮาร์ดแวร์ที่ต้องการ

- ESP32-S3-DevKitC-1
- สาย USB 2.0 (Standard-A to Micro-B)
- คอมพิวเตอร์ที่ใช้งาน Windows, Linux หรือ macOS

> **คำเตือน:** ตรวจสอบให้แน่ใจว่าสาย USB ที่ใช้รองรับการส่งข้อมูล (data) ด้วย สายบางเส้นใช้สำหรับชาร์จอย่างเดียว ไม่สามารถใช้โปรแกรมบอร์ดได้

### การตั้งค่าฮาร์ดแวร์

1. เชื่อมต่อบอร์ดกับคอมพิวเตอร์ผ่านพอร์ตที่เหมาะสม (ดูตารางสรุปด้านบน):
   - ใช้งานทั่วไป → **USB-to-UART Port**
   - HID / JTAG → **ESP32-S3 USB Port**
2. หากเสียบ Native USB พอร์ตแล้วอัปโหลดโค้ดไม่เข้า ให้กด **BOOT** ค้าง + **RST** 1 ครั้ง แล้วปล่อย BOOT เพื่อเข้า Firmware Download mode

### การตั้งค่าซอฟต์แวร์

ดูคู่มือ **Get Started** ของ Espressif ที่ส่วน **Installation** เพื่อตั้งค่า environment และอัปโหลดตัวอย่าง application:

```
https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/
```

---

## เนื้อหาและบรรจุภัณฑ์ (Contents and Packaging)

### ข้อมูลการสั่งซื้อ (Ordering Information)

บอร์ดมีรุ่นย่อยหลายแบบให้เลือก:

| Ordering Code | โมดูลที่ติดตั้ง | Flash | PSRAM | SPI Voltage |
|--------------|------------------|-------|-------|------------|
| ESP32-S3-DevKitC-1-N8R8 | ESP32-S3-WROOM-1-N8R8 | 8 MB QD | 8 MB OT | 3.3 V |
| ESP32-S3-DevKitC-1-N32R16V | ESP32-S3-WROOM-2-N32R16V | 32 MB OT | 16 MB OT | 1.8 V |
| ESP32-S3-DevKitC-1U-N8R8 | ESP32-S3-WROOM-1U-N8R8 | 8 MB QD | 8 MB OT | 3.3 V |

**คำอธิบายย่อ:**
- **QD** = Quad SPI (4-wire)
- **OT** = Octal SPI (8-wire)
- **N** ตัวแรก = Flash size (MB)
- **R** ตัวหลัง = PSRAM size (MB)

---

## อ้างอิงฮาร์ดแวร์ (Hardware Reference)

### Block Diagram

![Block Diagram](assets/ESP32-S3-DevKitC-1_v2-SystemBlock.png)

**สัญลักษณ์ในภาพ:**
- **ESP32-S3-WROOM-1:** โมดูลหลักที่รวม CPU, Wi-Fi, Bluetooth LE และหน่วยความจำ
- **USB-to-UART Bridge:** ชิป CP2102N หรือรุ่นคล้ายกัน แปลงสัญญาณ USB เป็น UART
- **5V → 3.3V LDO:** Regulator AMS1117-3.3 หรือเทียบเท่า
- **Micro-USB Connector:** พอร์ต USB สำหรับจ่ายไฟและสื่อสาร
- **Pin Header:** ออก GPIO ทั้งหมดที่ใช้งานได้

### Header Block / Pin Layout

![Pin Layout](assets/ESP32-S3_DevKitC-1_pinlayout.jpg)

**ตารางขาด้านซ้าย (Left Header):**

| Pin | Function |
|-----|----------|
| 3.3V | แรงดัน output 3.3V |
| EN (RESET) | Active LOW reset |
| GPIO47 | RTC_GPIO47 |
| GPIO48 (RGB LED) | RTC_GPIO48, SPICLK_N_SUB (Octal SPI) |
| GPIO26 | Flash/PSRAM (Octal SPI, ไม่แนะนำใช้ภายนอก) |
| GPIO21 | UART1_TX (default) |
| GPIO20 | USB_D+ |
| GPIO19 | USB_D- |
| GPIO18 | SPICLK (SPI0) |
| GPIO17 | SPIQ (SPI0) |
| GPIO16 | SPID (SPI0) |
| GPIO15 | SPICS0 (SPI0) |
| GPIO14 | ADC2_CH3, SPICS1, GPIO14 |
| GPIO13 | ADC2_CH2, SPIWP, GPIO13 |
| GPIO12 | ADC2_CH1, SPICS2, GPIO12 |
| GPIO11 | ADC2_CH0, SPID, GPIO11 |
| GPIO10 | FSPICS0, GPIO10 |
| GPIO9 | FSPICS1, GPIO9 |
| GPIO8 | FSPICS2, GPIO8 |
| GPIO7 | FSPICS3, GPIO7 |
| GPIO6 | FSPICLK, GPIO6 |
| GPIO5 | SPIWP, GPIO5 |
| GPIO4 | SPICS1, GPIO4 |
| GND | Ground |

**ตารางขาด้านขวา (Right Header):**

| Pin | Function |
|-----|----------|
| GND | Ground |
| 5V | VBUS, แรงดัน 5V จาก USB |
| GPIO3 | RTC_GPIO3 |
| GPIO2 | RTC_GPIO2 (Onboard LED เวอร์ชันเก่า) |
| GPIO1 | RTC_GPIO1 |
| GPIO44 | U0RXD, GPIO44 |
| GPIO43 | U0TXD, GPIO43 |
| GPIO42 | RTC_GPIO42 |
| GPIO41 | RTC_GPIO41 |
| GPIO40 | RTC_GPIO40 |
| GPIO39 | SPICS1, GPIO39 |
| GPIO38 | FSPICS0, GPIO38 |
| GPIO37 | SPIQ (Octal PSRAM, ไม่แนะนำใช้ภายนอก) |
| GPIO36 | FSPICLK (Octal PSRAM, ไม่แนะนำใช้ภายนอก) |
| GPIO35 | FSPICS0 (Octal PSRAM, ไม่แนะนำใช้ภายนอก) |
| GPIO0 | RTC_GPIO0, Boot Strapping Pin |
| GPIO45 | RTC_GPIO45, VDD_SPI voltage control |
| GPIO46 | RTC_GPIO46, ROM debug log |
| GPIO34 | SPIHD, GPIO34 |
| GPIO33 | FSPICS1, GPIO33 |
| GPIO32 | FSPICS2, GPIO32 |
| GPIO31 | FSPICS3, GPIO31 |
| GPIO30 | FSPICS4, GPIO30 |
| GPIO29 | FSPICS5, GPIO29 |
| GPIO28 | FSPICS6, GPIO28 |
| GPIO27 | FSPICS7, GPIO27 |
| GND | Ground |

### ขาที่แนะนำสำหรับมือใหม่

จากทั้งสองตาราง ขาที่ปลอดภัยที่สุดสำหรับผู้เริ่มต้นคือ **GPIO21–GPIO25** และ **GPIO40–GPIO42**:
- ไม่มีข้อจำกัดพิเศษ
- ไม่ใช่ Strapping Pins
- ไม่ใช่ขาที่เชื่อมต่อกับหน่วยความจำภายใน
- รองรับฟังก์ชันทั่วไปได้ทั้งหมด

---

## รายละเอียดรุ่นฮาร์ดแวร์ (Hardware Revision Details)

### ESP32-S3-DevKitC-1 v1.0 → v1.1

รุ่นล่าสุดคือ **v1.1** ซึ่งมีการปรับปรุงจาก v1.0 ดังนี้:

| ปัญหาใน v1.0 | การแก้ไขใน v1.1 |
|-------------|---------------|
| GPIO48 ใช้ควบคุม RGB LED แต่บางบอร์ดไม่มี RGB LED | มี RGB LED addressable บนทุกบอร์ด v1.1 |
| ปุ่ม Boot และ EN อยู่ในตำแหน่งที่กดยาก | ปรับตำแหน่งปุ่มให้กดง่ายขึ้น |
| USB-to-UART bridge บางรุ่นมีปัญหา driver | เปลี่ยนเป็น CP2102N ที่มี driver ครอบคลุมมากขึ้น |

> ดูรายละเอียดเพิ่มเติมได้ที่: [ESP32-S3-DevKitC-1 v1.1 User Guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html)

---

## เอกสารที่เกี่ยวข้อง (Related Documents)

### Datasheets จาก Espressif
- [ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [ESP32-S3-WROOM-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_datasheet_en.pdf)
- [ESP32-S3-WROOM-2 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-2_datasheet_en.pdf)

### คู่มืออื่นๆ
- [ESP32-S3 Technical Reference Manual](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [ESP-IDF Get Started](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/)
- [Arduino-ESP32 Core](https://github.com/espressif/arduino-esp32)

---

## Disclaimer and Copyright Notice

> เอกสารฉบับนี้เป็นผลงานแปลจากเอกสารทางการของ Espressif Systems เนื้อหาต้นฉบับมีลิขสิทธิ์ของ Espressif Systems (Shanghai) Co., Ltd. การแปลนี้ทำขึ้นเพื่อวัตถุประสงค์ทางการศึกษาเท่านั้น หากต้องการข้อมูลที่ถูกต้องและเป็นทางการ โปรดอ้างอิงเอกสารต้นฉบับภาษาอังกฤษจาก Espressif
