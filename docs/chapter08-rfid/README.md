# บทที่ 8: RFID RC522 กับ ESP32-S3

## บทนำและหลักการทำงาน

RFID (Radio Frequency Identification) เป็นเทคโนโลยีระบุตัวตนด้วยคลื่นวิทยุ โมดูลที่นิยมใช้งานมากที่สุดคือ **RC522** ซึ่งทำงานที่ความถี่ 13.56 MHz และรองรับบัตร/Tag แบบ MIFARE

โมดูล RC522 สื่อสารกับไมโครคอนโทรลเลอร์ผ่าน **SPI** โดยมีขาควบคุมดังนี้:
- SDA (CS) – Chip Select
- SCK – Serial Clock
- MOSI – Master Out Slave In
- MISO – Master In Slave Out
- IRQ – Interrupt (ไม่จำเป็นต้องใช้)
- GND – Ground
- RST – Reset
- 3.3V – Power

ESP32-S3 มี SPI controller หลายช่อง โดยเราสามารถใช้ **VSPI** (SPI3) หรือ **HSPI** (SPI2) ได้

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- RFID-RC522 Module × 1 ![RFID RC522](../assets/components/rfid-rc522.jpg)
- RFID Card / Key Fob × 1–2 ชิ้น ![RFID Tag](../assets/components/rfid-tag.jpg)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ (SPI)

| RC522 Pin | ESP32-S3 Pin | สีสายแนะนำ |
|-----------|-------------|------------|
| VCC (3.3V) | 3V3 | สีแดง |
| GND | GND | สีดำ |
| RST | GPIO 22 | สีม่วง |
| SDA (CS) | GPIO 5 | สีขาว |
| MOSI | GPIO 11 | สีฟ้า |
| MISO | GPIO 13 | สีเขียว |
| SCK | GPIO 12 | สีส้ม |

> หมายเหตุ: Arduino Core 3.x บางเวอร์ชันอาจเปลี่ยน default SPI pins ให้ตรวจสอบ silkscreen บนบอร์ดว่า SPI ใช้ขาใด

## Library ที่ต้องการ

ติดตั้งผ่าน Library Manager ใน Arduino IDE:
- **MFRC522** by GithubCommunity (หรือ MFRC522 by Miguel Balboa)

## โค้ดตัวอย่าง: อ่าน UID

```cpp
#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN  22
#define SS_PIN   5

MFRC522 rfid(SS_PIN, RST_PIN);

void setup() {
  Serial.begin(115200);
  SPI.begin();
  rfid.PCD_Init();
  Serial.println("RFID RC522 Ready. Scan your card...");
}

void loop() {
  // ตรวจสอบว่ามีบัตรเข้ามาหรือไม่
  if (!rfid.PICC_IsNewCardPresent()) return;
  // อ่านข้อมูลบัตร
  if (!rfid.PICC_ReadCardSerial()) return;

  Serial.print("Card UID: ");
  for (byte i = 0; i < rfid.uid.size; i++) {
    Serial.print(rfid.uid.uidByte[i] < 0x10 ? " 0" : " ");
    Serial.print(rfid.uid.uidByte[i], HEX);
  }
  Serial.println();

  // แสดงประเภทบัตร
  Serial.print("Card type: ");
  MFRC522::PICC_Type piccType = rfid.PICC_GetType(rfid.uid.sak);
  Serial.println(rfid.PICC_GetTypeName(piccType));

  // หยุดการสื่อสารกับบัตรนี้
  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
}
```

## Workshop
1. อัปโหลดโค้ดแล้วนำบัตร RFID หรือ Key Fob มาแตะที่ RC522 บันทึก UID ที่ได้
2. แก้โค้ดให้ตรวจสอบ UID เฉพาะบัตรที่กำหนดไว้ ถ้าตรงกันให้พิมพ์ "Access Granted" ถ้าไม่ตรงให้พิมพ์ "Access Denied"
3. ต่อ LED เขียว (GPIO 8) และ LED แดง (GPIO 9) ให้ LED เขียวติดเมื่อบัตรถูกต้อง และ LED แดงติดเมื่อบัตรผิด
4. (ขั้นสูง) ลองเขียนข้อมูลลง sector trailer ของบัตร MIFARE ด้วย key A/B (ระวัง: หากเขียนผิด sector trailer บัตรอาจใช้งานไม่ได้)

## อ้างอิง
- [OceanLabz ESP32-S3 RFID](https://www.oceanlabz.in/esp32-s3-rfid-with-arduino-ide/)
- [MFRC522 Datasheet](https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf)
