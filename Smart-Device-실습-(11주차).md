## HTTP 통신 방식으로 NodeRed 온습도 출력하기

### 1. DHT11 작동 확인


    #include  // 온습도 실습코드
    
    #define DHTPIN 13          // DHT11 센서 연결 핀
    #define DHTTYPE DHT11     // DHT11 센서 사용
    
    DHT dht(DHTPIN, DHTTYPE); // DHT11 객체 생성
    
    void setup() {
      Serial.begin(115200);    // 시리얼 통신 시작
      dht.begin();           // DHT11 초기화
    }
    
    void loop() {
      delay(2000);           // 2초 간격으로 측정
    
      float temp = dht.readTemperature(); // 온도 측정
      float hum = dht.readHumidity();     // 습도 측정
    
      // 시리얼 모니터 출력
      Serial.print("Temperature: ");
      Serial.print(temp);
      Serial.print(" °C, Humidity: ");
      Serial.print(hum);
      Serial.println(" %");
    
      // 시각화 툴 출력
      Serial.print("T:");
      Serial.print(temp);
      Serial.print(",H:");
      Serial.println(hum);
    }

**5주차 실습코드**로 DHT11을 사용해 온습도가 제대로 출력되는지 확인

### 2. Node-Red 플로우 구성
![11-0](https://github.com/jjy6335/smart-device--Training/assets/119030832/efcb2790-68d8-40b7-b45f-dcfb3cef3d38)
** function** 부분 변수 명은 디버그 변수 명과 동일

### 3. 아두이노 코드

    #include <WiFi.h>
    #include <HTTPClient.h>
    #include <DHT.h>
    
    #define DHTPIN 13
    #define DHTTYPE DHT11
    
    DHT dht(DHTPIN, DHTTYPE);
    
    float tem = 0;
    float hum = 0;
    
    const char* ssid = "WIFIname"; //와이파이 이름
    const char* password = "WIFIpassword"; //와이파이 비밀번호
    String serverName = "http://ip/https-severname";
    
    unsigned long lastTime = 0;
    unsigned long timerDelay = 5000;
    
    void setup() {
    
    delay(500);
    Serial.begin(9600);
    
    WiFi.begin(ssid, password);
    Serial.println("Connecting");
    
    while(WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    }
    
    Serial.println("");
    Serial.print("Connected to WiFi network with IP Address: ");
    Serial.println(WiFi.localIP());
    Serial.println("Timer set to 5 seconds (timerDelay variable), it will take 5 seconds before publishing the first reading.");
    }
    void loop() {
    
    tem = dht.readTemperature();
    hum = dht.readHumidity();
    
    Serial.print("Temperature :");
    Serial.print(tem);
    
    Serial.print("Humidity :");
    Serial.print(hum);
    
    if ((millis() - lastTime) > timerDelay) {
    
    if(WiFi.status()== WL_CONNECTED){
    HTTPClient http;
    String serverPath = serverName + "?Temperature=" + String(tem) + "&" + "Humidity=" + String(hum);
    
    http.begin(serverPath.c_str());           
    int httpResponseCode = http.GET();
    
    if (httpResponseCode>0) {
    Serial.print("HTTP Response code: ");
    Serial.println(httpResponseCode);
    String payload = http.getString();
    Serial.println(payload);
    }
    else {
    Serial.print("Error code: ");
    Serial.println(httpResponseCode);
    }
    
    http.end();
    }
    else {
    Serial.println("WiFi Disconnected");
    } 
    lastTime = millis();
    }
    }
    
### 4. 디버그 창에서 결과 확인

![11-2](https://github.com/jjy6335/smart-device--Training/assets/119030832/eeaf0141-7a62-45e1-acc4-75df12b31c36)

### 5. UI 확인
![11-1](https://github.com/jjy6335/smart-device--Training/assets/119030832/114184b4-9599-4b17-a362-ad2e020c2f26)

