## Node-Red % MQTT
### 1. Node-red에 플로우 구성하기
![13-1](https://github.com/jjy6335/smart-device--Training/assets/119030832/c08f9808-da8e-4db5-b213-bcf31316d18b)

#### mqtt in의 세부 내용 수정
![13-6](https://github.com/jjy6335/smart-device--Training/assets/119030832/e51ab537-0a13-4f07-9d26-3ee3679b98e4)

![13-5](https://github.com/jjy6335/smart-device--Training/assets/119030832/a717afa1-b79d-45b7-9ac1-59f123930102)

### 2. 아두이노에 코드 입력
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

> 지난 주 실습 코드와 동일

### 결과
![13-0](https://github.com/jjy6335/smart-device--Training/assets/119030832/2b60369f-6dc0-4ceb-a326-fa359c8aa92a)

#### mqtt<<방식으로 온습도 넘어가는 것 확인
![13-4](https://github.com/jjy6335/smart-device--Training/assets/119030832/08b74e35-79f6-4ed1-82f5-b2ec6616689f)

### MQTT 접속 여부 및 디버그에서 온습도 확인
![13-3](https://github.com/jjy6335/smart-device--Training/assets/119030832/ec9e259f-a1db-4288-8fa0-79a62edb9775)

