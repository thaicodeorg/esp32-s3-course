# บทที่ 37: HTTP/HTTPS Request กับ ESP32-S3

## บทนำและหลักการทำงาน

ESP32-S3 สามารถส่ง HTTP/HTTPS Request ได้ผ่าน Library `HTTPClient` (built-in) หรือ `WiFiClientSecure` สำหรับ HTTPS

## Library

- `HTTPClient.h` (built-in Arduino ESP32)
- `WiFiClientSecure.h` (HTTPS)
- `ArduinoJson.h` (JSON parsing)

## โค้ดตัวอย่าง: HTTP GET

```cpp
#include <WiFi.h>
#include <HTTPClient.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.println("WiFi connected");
  
  HTTPClient http;
  http.begin("http://httpbin.org/get");  // HTTP
  int httpCode = http.GET();
  
  if (httpCode > 0) {
    String payload = http.getString();
    Serial.println(payload);
  } else {
    Serial.printf("Error: %s\n", http.errorToString(httpCode).c_str());
  }
  http.end();
}

void loop() {}
```

## HTTP POST (JSON)

```cpp
#include <ArduinoJson.h>

void postData() {
  HTTPClient http;
  http.begin("http://httpbin.org/post");
  http.addHeader("Content-Type", "application/json");
  
  StaticJsonDocument<256> doc;
  doc["device"] = "ESP32-S3";
  doc["temperature"] = 25.6;
  doc["humidity"] = 60;
  doc["timestamp"] = millis();
  
  String jsonString;
  serializeJson(doc, jsonString);
  
  int httpCode = http.POST(jsonString);
  if (httpCode > 0) {
    String response = http.getString();
    Serial.println(response);
  }
  http.end();
}
```

## HTTPS (SSL/TLS)

```cpp
#include <WiFiClientSecure.h>

void httpsRequest() {
  WiFiClientSecure client;
  HTTPClient http;
  
  // Option 1: Skip certificate verification (ไม่ปลอดภัย แต่ง่าย)
  client.setInsecure();
  
  // Option 2: ใช้ Root CA Certificate (ปลอดภัย)
  // const char* root_ca = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----";
  // client.setCACert(root_ca);
  
  http.begin(client, "https://httpbin.org/get");
  int httpCode = http.GET();
  
  if (httpCode > 0) {
    String payload = http.getString();
    Serial.println(payload);
  }
  http.end();
}
```

## POST to API (JSON) with HTTPS

```cpp
void sendSensorData(float temp, float hum) {
  WiFiClientSecure client;
  client.setInsecure();  // สำหรับทดสอบ
  
  HTTPClient http;
  http.begin(client, "https://api.example.com/sensor");
  http.addHeader("Content-Type", "application/json");
  http.addHeader("Authorization", "Bearer YOUR_API_TOKEN");
  
  StaticJsonDocument<256> doc;
  doc["device_id"] = "ESP32S3-001";
  doc["temperature"] = temp;
  doc["humidity"] = hum;
  doc["timestamp"] = time(nullptr);
  
  String jsonString;
  serializeJson(doc, jsonString);
  
  int httpCode = http.POST(jsonString);
  
  if (httpCode == 200 || httpCode == 201) {
    Serial.println("Data sent successfully");
  } else {
    Serial.printf("Error: %d %s\n", httpCode, http.errorToString(httpCode).c_str());
  }
  http.end();
}
```

## Timeout และ Error Handling

```cpp
http.setTimeout(10000);  // 10 วินาที timeout
http.setConnectTimeout(5000);
http.setReuse(true);  // Keep-alive

int httpCode = http.GET();
if (httpCode == HTTP_CODE_OK) {
  // Success
} else if (httpCode == HTTP_CODE_NOT_FOUND) {
  // 404
} else if (httpCode == HTTP_CODE_UNAUTHORIZED) {
  // 401
} else {
  Serial.printf("HTTP Error: %d - %s\n", httpCode, http.errorToString(httpCode).c_str());
}
```

## Workshop

1. ทดสอบ GET/POST ไป httpbin.org
2. ส่งข้อมูลเซ็นเซอร์ไป REST API ทุก 30 วินาที
3. ใช้ HTTPS กับ API จริง (ต้องมี Root CA)
4. Implement Retry Logic เมื่อส่งไม่สำเร็จ
4. Token Authentication (Bearer Token / API Key)

## อ้างอิง
- [ESP32 HTTPClient](https://github.com/espressif/arduino-esp32/tree/master/libraries/HTTPClient)
- [ArduinoJson](https://arduinojson.org/)
- [Newbiely HTTP Request](https://newbiely.com/tutorials/esp32-s3/esp32-s3-http-request)
