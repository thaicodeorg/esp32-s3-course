# บทที่ 30: ESP32-S3 Web Server

## บทนำและหลักการทำงาน

ESP32-S3 มี Wi-Fi built-in ทำให้สามารถทำหน้าที่เป็น **Web Server** ได้อย่างง่ายดาย สามารถควบคุมอุปกรณ์ผ่าน Browser ได้จากอุปกรณ์ใดก็ได้ในเครือข่ายเดียวกัน

## อุปกรณ์ที่ใช้
- ESP32-S3-DevKitC-1
- LED + Resistor 330Ω (สำหรับทดสอบ) ![LED](../assets/components/led.png) ![Resistor](../assets/components/resistor.png)

## โค้ดตัวอย่าง: Web Server พื้นฐาน

```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WebServer server(80);

const int LED_PIN = 2;
bool ledState = false;

void handleRoot() {
  String html = "<!DOCTYPE html><html><head><meta charset='UTF-8'>";
  html += "<title>ESP32-S3 Web Server</title>";
  html += "<style>body{font-family:Arial;text-align:center;padding:50px;}";
  html += "button{padding:15px 30px;font-size:18px;margin:10px;}";
  html += ".on{background:#4CAF50;color:white;}.off{background:#f44336;color:white;}</style>";
  html += "</head><body>";
  html += "<h1>ESP32-S3 Web Server</h1>";
  html += "<p>LED Status: <strong>" + String(ledState ? "ON" : "OFF") + "</strong></p>";
  html += "<a href='/toggle'><button class='" + String(ledState ? "off" : "on") + "'>";
  html += ledState ? "Turn OFF" : "Turn ON";
  html += "</button></a>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

void handleToggle() {
  ledState = !ledState;
  digitalWrite(LED_PIN, ledState);
  server.sendHeader("Location", "/");
  server.send(303);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  
  WiFi.begin("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD");
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConnected! IP: " + WiFi.localIP().toString());
  
  server.on("/", handleRoot);
  server.on("/toggle", handleToggle);
  server.begin();
  Serial.println("HTTP server started");
}

void loop() {
  server.handleClient();
}
```

## Web Server หลายหน้า (Multiple Pages)

```cpp
void handlePage1() { server.send(200, "text/html", "<h1>Page 1</h1><a href='/page2'>Go to Page 2</a>"); }
void handlePage2() { server.send(200, "text/html", "<h1>Page 2</h1><a href='/'>Back to Home</a>"); }

// ใน setup():
server.on("/page1", handlePage1);
server.on("/page2", handlePage2);
```

## Web Server บน SD Card

```cpp
#include <SD.h>
#include <SPI.h>

void handleFileRead(String path) {
  if (path.endsWith("/")) path += "index.html";
  String contentType = "text/html";
  if (path.endsWith(".css")) contentType = "text/css";
  if (path.endsWith(".js")) contentType = "application/javascript";
  
  if (SD.exists(path)) {
    File file = SD.open(path);
    server.streamFile(file, contentType);
    file.close();
    return true;
  }
  return false;
}

void handleNotFound() {
  if (!handleFileRead(server.uri())) {
    server.send(404, "text/plain", "File Not Found");
  }
}
```

## Workshop

1. **Basic Control**: ควบคุม LED ผ่าน Web Browser
2. **Multi-page**: สร้างเว็บหลายหน้ามี Navigation
3. **Sensor Dashboard**: แสดงค่า DHT22 / Ultrasonic บน Web (AJAX)
4. **SD Card Web**: ให้บริการไฟล์ HTML/CSS/JS จาก SD Card

## อ้างอิง
- [Newbiely ESP32-S3 Web Server](https://newbiely.com/tutorials/esp32-s3/esp32-s3-web-server)
- [ESP32 WebServer Library](https://github.com/espressif/arduino-esp32/tree/master/libraries/WebServer)
