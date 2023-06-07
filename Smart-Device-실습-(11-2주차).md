## MQTT 통신 방식으로 DHT11 온습도 출력하기

### TCP와 UDP

#### TCP (Transmission Control Protocol) : 연결 지향적 프로토콜, 연결을 설정한 후 신뢰성 있는 데이터 전송을 보장하기 위해 사용
* 신뢰성: TCP는 패킷 손실, 순서 변경, 중복 등의 문제를 감지하고 복구하기 위해 확인 응답, 재전송, 흐름 제어, 혼잡 제어 등의 메커니즘을 제공
* 순차적 데이터 전송: 데이터의 순서를 보존하여 수신측에 동일한 순서로 전달
* 혼잡 제어: TCP는 네트워크의 혼잡 상태를 감지하고 전송 속도를 조절하여 네트워크 혼잡을 방지
* 보안성: TCP는 암호화와 데이터 무결성을 보장하는 기능을 제공하지 않으므로, 별도의 보안 계층을 구성해야 함
* 웹 브라우징, 파일 전송, 이메일 등과 같은 신뢰성과 순차성이 중요한 응용 프로그램에 주로 사용

#### UDP (User Datagram Protocol) : 비연결 지향적 프로토콜, 연결 설정을 필요로 하지 않고 단순히 데이터를 전송하기 위해 사용
* 비신뢰성: UDP는 데이터 전송의 신뢰성을 보장하지 않고, 패킷 손실이나 순서 변경 등의 문제를 해결하지 않음
* 데이터 그램 전송: 각각의 UDP 패킷은 독립적으로 처리되며, 순서가 보장되지 않음
* 속도: TCP에 비해 오버헤드가 적으므로 빠른 데이터 전송이 요구되는 실시간 스트리밍, DNS 조회 등에 주로 사용
* 혼잡 제어 및 흐름 제어 기능이 없으며 추가 오버헤드가 없기 때문에 작은 크기의 패킷 전송에 적합

### MQTT(Message Queuing Telemetry Transport)
1.  저전력, 신뢰할 수 없는 네트워크에서 Non-TCP 기반으로 통신하기 위한 프로토콜
2.  메세지 발행 - publishing ,주제 구독 - subscribe을 원칙으로 함
3. 메시지 전송 완료 패킷을 기다리기에 실패 시 재전송 가능
4. QoS를 통해 메시지 전송을 보증 가능
5. 확장성, 신뢰성, 보안, 지원 등 다방면에서 쉽게 사용 가능

***
### 1. EspMQTTClient 라이브러리 설치

![12-1](https://github.com/jjy6335/smart-device--Training/assets/119030832/5d83b150-90e2-4c18-9235-9f13fdbdafc1)

### 2.  Arduino에 코드 입력

    #include <EspMQTTClient.h> // PubSubclient 라이브러리를 포함한 ESP32 MQTT Client 라이브러리
    #include <DHT.h> //DHT11 라이브러리
    #define DHTTYPE DHT11 // DHT 센서 타입 정의
    
    DHT dht(13, DHTTYPE); //DHT 설정 dht( 핀, DHT 종류)
    float temp1,humid1;
    
    char temp[10]; // temp, humid 를 문자열로 합쳐서 전송하기 위한 변수 정의
    char humid[10];
    
    EspMQTTClient client(
    "Wifi", // SSID
    "Password", // PW
    "mqtt-dashboard.com", // MQTT Broker 서버 주소
    "clientId", // 클라이언트 이름
    1883 // MQTT 포트번호
    );
    
    
    void setup()
    {
    Serial.begin(115200); //Initialize serial
    dht.begin();
    client.enableDebuggingMessages();
    client.enableLastWillMessage("TestClient/lastwill", "I am going offline");
    }
    void onConnectionEstablished(){
    }
    void loop() {
    client.loop();
    temp1 = dht.readTemperature(); // 온도를 읽어서 tem에 저장
    humid1 = dht.readHumidity(); // 습도를 읽어서 hum에 저장
    sprintf(temp, "%.2f" ,dht.readTemperature());
    sprintf(humid, "%.2f" ,dht.readHumidity());
    Serial.print(F("Humidity : "));
    Serial.println(humid1);
    Serial.print(F("Temperature : "));
    Serial.println(temp1);
    client.publish("mytopic/temp", temp);
    client.publish("mytopic/humid", humid);
    delay(5000);
    } 
**Arduino에 코드 업로드 하기 전** 사이트 접속

https://www.hivemq.com/demos/websocket-client/

![12-377777](https://github.com/jjy6335/smart-device--Training/assets/119030832/ec79443e-0d41-4d18-9058-ff8af436e9a9)

* 해당 부분의 내용을 코드에 입력
* 이후 connect 버튼을 클릭하면 사진처럼 연결되며 버튼이 disconnect로 바뀜

### 3.코드 수정 후 업로드하고  시리얼 모니터에서 MQTT와 제대로 통신이 진행되는지 확인
![12-444](https://github.com/jjy6335/smart-device--Training/assets/119030832/22419bee-a862-4ab7-bcbd-e7a0980e0502)
### 4. 전송 확인 후 Subscriptions에서 Add New Topic 수정
### 5. 결과 확인
![12-7](https://github.com/jjy6335/smart-device--Training/assets/119030832/6cf19f26-3ccd-485e-8653-5cd77e552330)
