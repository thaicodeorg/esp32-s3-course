# ESP32-S3 Curriculum Design Doc

## Intent and Why
สร้างหลักสูตรเรียนรู้ ESP32-S3 แบบ cookbook/reference style เป็นภาษาไทย แยกเป็น 28 บท บทละ 1 sensor/module โดยอิงจากแหล่งอ้างอิงที่คัดเลือกมาแล้ว แต่ละบทมีโค้ดตัวอย่างสำหรับ Arduino IDE และ Workshop ท้ายบทให้ฝึกปฏิบัติ

## Goals
- ผู้เรียนสามารถ copy-paste โค้ดตัวอย่างและปรับใช้กับโปรเจคตนเองได้
- แต่ละบทมีรูปประกอบจาก source URL ที่โหลดเก็บใน `assets/`
- เนื้อหาเป็นภาษาไทย มี code block ภาษาอังกฤษตาม Arduino C++
- สามารถ build เป็น static site หรืออ่านบน GitHub ได้

## Non-Goals
- ไม่สอนการเขียน schematic หรือ PCB design
- ไม่ลงลึก FreeRTOS / ESP-IDF (ใช้ Arduino Framework)
- ไม่สอน networking (Wi-Fi/BLE) เพราะไม่อยู่ใน URLs ที่ให้มา

## Anti-Goals
- ไม่ copy-paste เนื้อหาทั้งหมดจาก source โดยตรง (paraphrase เป็นภาษาไทย)
- ไม่ทิ้งบทที่ไม่มี workshop

## Constraints
- File paths ตามที่ผู้ใช้กำหนด: `docs/chapter{x}/assets/`
- รูปต้องโหลดมาเก็บ local ไม่ใช่ hotlink
- ใช้ Markdown เท่านั้น ไม่มี frontend framework

## Approaches
- **A (เลือกแล้ว):** 1 URL = 1 Chapter (28 บท) — reference/cookbook style

## How It Gets Built
- แต่ละบทมี README.md ใน `docs/chapter{NN}-{topic}/README.md`
- รูปภาพอยู่ใน `docs/chapter{NN}-{topic}/assets/`
- สร้าง `docs/README.md` เป็น Table of Contents

## Structure Per Chapter
```
# บทที่ {N}: {ชื่อภาษาไทย}
## บทนำและหลักการทำงาน
## อุปกรณ์ที่ใช้
## การเชื่อมต่อ (Pin Connection)
## โค้ดตัวอย่าง
## Workshop
## อ้างอิง
```

## Chapter Mapping

1. **chapter01-esp32-s3-intro** — robotics.org.za/ESP32-S3-N16R8 (รู้จักบอร์ด)
2. **chapter02-pinout-reference** — oceanlabz.in/pinout-reference (ซ้ำกับ #3 เลือกฉบับไม่มี query string)
3. **chapter03-getting-started** — oceanlabz.in/getting-started-n16r8 (ติดตั้ง Arduino IDE + เขียน Blink)
4. *(skip: duplicate pinout)*
5. **chapter05-30832-2** — 30832-2 (ต้องดูว่าเป็นอะไร)
6. **chapter06-button-controlled-led** — button-controlled-led (ปุ่มควบคุม LED)
7. **chapter07-servo-motor** — servo-motor
8. **chapter08-rfid** — rfid
9. **chapter09-rgb-led** — rgb (LED 3 สีธรรมดา)
10. **chapter10-ir-sensor** — ir-sensor
11. **chapter11-ldr-sensor** — ldr (แสง)
12. **chapter12-joystick** — joystick
13. **chapter13-ultrasonic** — ultrasonic-sensor
14. **chapter14-mq2-sensor** — mq2 (แก๊ส/ควัน)
15. **chapter15-4x4-keypad** — 4x4-keypad
16. **chapter16-rotary-encoder** — rotary-encoder
17. **chapter17-oled-display** — oled-display
18. **chapter18-buzzer** — buzzer
19. **chapter19-rgb-led-module** — rgb-led-module (โมดูล RGB)
20. **chapter20-led-matrix** — matrix-display
21. **chapter21-7segment-1digit** — 7-segment-1-digit
22. **chapter22-pir-motion** — pir-motion
23. **chapter23-rain-drop** — rain-drop
24. **chapter24-heart-rate** — heart-rate
25. **chapter25-momentary-button** — momentary-push-button
26. **chapter26-ws2812-rgb** — ws2812-rgb-led (NeoPixel style)
27. **chapter27-sound-detection** — sound-detection-sensor
28. **chapter28-soil-sensor** — soil-sensor
