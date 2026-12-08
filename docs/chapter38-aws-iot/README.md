# บทที่ 38: AWS IoT Core กับ ESP32-S3

## บทนำและหลักการทำงาน

AWS IoT Core เป็น Managed Cloud Service สำหรับเชื่อมต่ออุปกรณ์ IoT เข้าสู่ AWS Cloud ใช้ MQTT over TLS (port 8883) รองรับ Device Shadow, Rules Engine, Device Defender

## ขั้นตอนการตั้งค่า AWS IoT

### 1. สร้าง Thing
1. เข้า AWS Console → IoT Core → Manage → Things
2. Create things → Create single thing
3. Name: `esp32-s3-device`
4. Next → Auto-generate certificate (Download ทั้ง 3 ไฟล์)
   - `certificate.pem.crt` (Device Certificate)
   - `private.pem.key` (Private Key)
   - `AmazonRootCA1.pem` (Root CA)
4. Attach Policy → Create Policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:*",
      "Resource": "*"
    }
  ]
}
```

### 2. Endpoint
- Settings → Custom endpoint: `xxxxxxxxxx-ats.iot.region.amazonaws.com`
- Port: 8883 (MQTT over TLS)

## Library

- `WiFiClientSecure.h`
- `PubSubClient.h` (MQTT)
- `ArduinoJson.h`

## ใส่ Certificate ใน Code

```cpp
// certificate.pem.crt
const char* device_cert = R"EOF(
-----BEGIN CERTIFICATE-----
MIIDWTCCAkGgAwIBAgIU...
-----END CERTIFICATE-----
)EOF";

// private.pem.key
const char* private_key = R"EOF(
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
-----END RSA PRIVATE KEY-----
)EOF";

// AmazonRootCA1.pem
const char* root_ca = R"EOF(
-----BEGIN CERTIFICATE-----
MIIDQTCCAimgAwIBAgITBmyfz5m/jAo54vB4ikPmljZbyjANBgkqhkiG9w0BAQsF
...
-----END CERTIFICATE-----
)EOF";
```

## โค้ดตัวอย่าง

```cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

const char* aws_endpoint = "xxxxxxxxxx-ats.iot.us-east-1.amazonaws.com";
const int mqtt_port = 8883;
const char* thing_name = "esp32-s3-device";

const char* pub_topic = "esp32s3/sensor/data";
const char* sub_topic = "esp32s3/control/led";

// Certificates (copy from AWS)
const char* root_ca = R"EOF(-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----)EOF";
const char* device_cert = R"EOF(-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----)EOF";
const char* private_key = R"EOF(-----BEGIN RSA PRIVATE KEY----- ... -----END RSA PRIVATE KEY-----)EOF";

WiFiClientSecure net;
PubSubClient client(net);

void connectWiFi() {
  WiFi.begin("SSID", "PASS");
  while (WiFi.status() != WL_CONNECTED) delay(500);
}

void connectAWS() {
  net.setCACert(root_ca);
  net.setCertificate(device_cert);
  net.setPrivateKey(private_key);
  
  client.setServer("xxxxxxxxxx-ats.iot.us-east-1.amazonaws.com", 8883);
  client.setCallback(callback);
  
  while (!client.connected()) {
    Serial.print("Connecting to AWS IoT...");
    if (client.connect("ESP32S3-Client")) {
      Serial.println("Connected!");
      client.subscribe("esp32s3/control/led");
    } else {
      Serial.print("Failed, rc="); Serial.print(client.state());
      delay(5000);
    }
  }
}

void callback(char* topic, byte* payload, unsigned int length) {
  String msg;
  for (int i = 0; i < length; i++) msg += (char)payload[i];
  Serial.print("Message: "); Serial.println(msg);
  
  if (msg == "ON") digitalWrite(2, HIGH);
  else if (msg == "OFF") digitalWrite(2, LOW);
}

void publishSensorData() {
  StaticJsonDocument<256> doc;
  doc["device"] = "ESP32-S3";
  doc["temp"] = 25.6;
  doc["hum"] = 60;
  doc["ts"] = millis();
  
  char buffer[256];
  serializeJson(doc, buffer);
  client.publish("esp32s3/sensor/data", buffer);
}

void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
  
  connectWiFi();
  connectAWS();
}

void loop() {
  if (!client.connected()) connectAWS();
  client.loop();
  
  static unsigned long lastPub = 0;
  if (millis() - lastPub > 30000) {
    lastPub = millis();
    publishSensorData();
  }
}
```

## Device Shadow (Optional)

```cpp
// Update Shadow
client.publish("$aws/things/esp32-s3-device/shadow/update", 
  "{\"state\":{\"reported\":{\"temperature\":25.6}}}");

// Subscribe Shadow Delta
client.subscribe("$aws/things/esp32-s3-device/shadow/update/delta");
```

## Workshop

1. สร้าง AWS IoT Thing, Certificate, Policy
2. เชื่อมต่อ ESP32-S3 เข้า AWS IoT Core
3. ส่งข้อมูล Sensor ขึ้น AWS ทุก 30 วินาที
4. ควบคุม LED ผ่าน MQTT Topic
4. (ขั้นสูง) ใช้ Device Shadow สำหรับ Offline Sync

## อ้างอิง
- [AWS IoT Core Docs](https://docs.aws.amazon.com/iot/)
- [Newbiely AWS IoT](https://newbiely.com/tutorials/esp32-s3/esp32-s3-aws-iot)
- [PubSubClient](https://pubsubclient.knolleary.net/)
