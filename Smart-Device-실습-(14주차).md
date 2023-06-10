## AWS to MQTT

### AWS란?
![15](https://github.com/jjy6335/smart-device--Training/assets/119030832/7a5b7867-8c8b-45d5-910c-1a918f128509)
* [Amazon.com](https://www.amazon.com/) 에서 제공하는 클라우드 컴퓨팅 플랫폼을 구성하는 원격 컴퓨팅 서비스
* 전 세계 12개 지리적 지역에서 운영되며 컴퓨팅 성능, 스토리지, 데이터베이스 및 분석과 같은 다양한 서비스를 제공
* AWS 고객은 세계 최대의 클라우드 컴퓨팅 플랫폼이 제공하는 보안, 안정성 및 확장성과 리소스 모니터링 및 관리가능

### AWS의 특징
1. 확장성 - 수천 개의 가상 서버 및 스토리지 데이터베이스를 제공하면서 필요에 따른 비지니스 성장 요구 대응
2. 유연성 - AWS는 다양한 운영체제, 프로그래밍 등 다양한 환경에서 제공
3. 안정성 - 전 세계적인 분산 데이터 센터를 통한 서비스 제공 및 복제 및 백업 기능 제공
4. 요금체계 - 유연한 요금 체계를 통한 사용한 만큼 적용되는 요금으로 초기 투자비용 최소화
5. 보안 - 고객 데이터의 기밀성, 무결성 및 가용성 보장을 위한 네트워크 및 암호화

### 클라우드 컴퓨팅이란?
**인터넷을 통해 IT 리소스를 제공하고 사용할 수 있는 컴퓨팅 모델 필요한 컴퓨팅 리소스를 필요한 만큼 확장하거나 축소가능**

### 클라우드 컴퓨팅의 특징
* 온디맨드 리소스 - 필요한 시점에 필요한 만큼의 컴퓨팅 리소스를 제공으로 사용자가 서버 인프라를 필요한 만큼만 이용
* 공유 리소스 - 다수의 사용자가 동일한 물리적 리소스를 공유하여 사용 가능
* 자동화 관리 - 리소스의 프로비저닝, 구성, 모니터링 및 관리 등을 자동화하여 운영 작업의 효율성을 개선

### 예제 코드
    #include "secrets.h" 
    
    #include <WiFiClientSecure.h>
    
    #include <MQTTClient.h>  
    #include <ArduinoJson.h>
    #include "WiFi.h"
     
     // The MQTT topics that this device should publish/subscribe
    #define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"
    #define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"
    WiFiClientSecure net = WiFiClientSecure();
    MQTTClient client = MQTTClient(256);
    void connectAWS()
    
    {
    
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    Serial.println("Connecting to Wi-Fi");
    while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
    
    }

    // Configure WiFiClientSecure to use the AWS IoT device credentials
    net.setCACert(AWS_CERT_CA);
    net.setCertificate(AWS_CERT_CRT);
    net.setPrivateKey(AWS_CERT_PRIVATE);
    // Connect to the MQTT broker on the AWS endpoint we defined earlier
    client.begin(AWS_IOT_ENDPOINT, 8883, net);
    
    // Create a message handler
    client.onMessage(messageHandler);
    Serial.print("Connecting to AWS IOT");
    while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
    
    }
    
    if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
    
    }
    
    // Subscribe to a topic
    client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);
    Serial.println("AWS IoT Connected!");

    }
    void publishMessage()
    {
    
    StaticJsonDocument<200> doc;
    doc["time"] = millis();
    doc["sensor_a0"] = analogRead(0);
    char jsonBuffer[512];
    serializeJson(doc, jsonBuffer); // print to client
    client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
     
     }
    
    void messageHandler(String &topic, String &payload) {
    Serial.println("incoming: " + topic + " - " + payload);
    
    //  StaticJsonDocument<200> doc;
    //  deserializeJson(doc, payload);
    //  const char* message = doc["message"];
    
    }
    
    void setup() {
    Serial.begin(9600);
    connectAWS();
    }
    
    void loop() {
    publishMessage();
    client.loop();
    delay(1000);
    }

