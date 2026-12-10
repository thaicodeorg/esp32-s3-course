# บทที่ 11: LDR (Light Dependent Resistor) กับ ESP32-S3

## บทนำและหลักการทำงาน

LDR หรือ Photoresistor เป็นตัวต้านทานที่เปลี่ยนค่าตามความเข้มของแสง ยิ่งแสงมากค่าความต้านทานยิ่งต่ำ (ลดลง) ยิ่งแสงน้อยค่าความต้านทานยิ่งสูง

เนื่องจาก ESP32-S3 ไม่สามารถอ่านค่าความต้านทานโดยตรงได้ เราต้องสร้าง **Voltage Divider Circuit** เพื่อแปลงค่าความต้านทานเป็นค่าแรงดันไฟฟ้า จากนั้นให้ ESP32 อ่านค่าผ่าน ADC (Analog-to-Digital Converter)

วงจร:
```
3.3V --[R 10kΩ]--+--(A0)-> GPIO
                 |
                [LDR]
                 |
                GND
```

เมื่อแสงสว่าง LDR ต่ำ → แรงดันที่ A0 สูง (ใกล้ 3.3V)
เมื่อแสงมืด LDR สูง → แรงดันที่ A0 ต่ำ (ใกล้ 0V)

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- LDR / Photoresistor × 1
- Resistor 10kΩ × 1 ![Resistor](../assets/components/resistor.png)
- สายไฟ Jumper ![Jumper Wires](../assets/components/jumper-wires.png)

## การเชื่อมต่อ

| อุปกรณ์ | ขา 1 | ขา 2 |
|---------|-------|-------|
| Resistor 10kΩ | 3V3 | GPIO 1 (ADC1_CH0) |
| LDR | GPIO 1 (ต่อร่วม) | GND |

> หมายเหตุ: ESP32-S3 ADC เป็น 12-bit (ค่า 0–4095) และ reference เป็น 3.3V

## โค้ดตัวอย่าง

```cpp
const int LDR_PIN = 1;  // ADC1_CH0 ที่ GPIO 1

void setup() {
  Serial.begin(115200);
  analogReadResolution(12); // ตั้งค่า ADC 12-bit (0-4095)
  Serial.println("LDR Sensor Test Started");
}

void loop() {
  int rawValue = analogRead(LDR_PIN);
  float voltage = rawValue * (3.3 / 4095.0);

  Serial.print("Raw ADC: ");
  Serial.print(rawValue);
  Serial.print(" | Voltage: ");
  Serial.print(voltage);
  Serial.println(" V");

  delay(500);
}
```

## การคำนวณ Lux (เบื้องต้น)

หากต้องการแปลงเป็น Lux (หน่วยแสง) ต้องรู้ค่าคงที่ของ LDR รุ่นนั้นๆ แต่สามารถสร้าง lookup table จากการ calibration ด้วย Lux meter หรือแอปบนมือถือได้

## Workshop
1. ต่อวงจร voltage divider แล้วอ่านค่า ADC ในห้องมืด vs ห้องสว่าง vs ฉายไฟฉายลงบน LDR
2. แก้โค้ดให้แสดงข้อความ "Day / Evening / Night" ตามช่วงค่า ADC
3. ต่อ LED (GPIO 5) เพื่อสร้าง Automatic Night Light: เมื่อค่า ADC ต่ำกว่า threshold LED เปิดอัตโนมัติ
4. วัด response time ของ LDR โดยบันทึกเวลาที่ต้องใช้เพื่อเปลี่ยนค่าจากมืดเป็นสว่างหลังจากเปิดไฟ

## อ้างอิง
- [OceanLabz ESP32-S3 LDR](https://www.oceanlabz.in/esp32-s3-ldr-with-arduino-ide/)
