 
### ESP32개요
* ESP8266에 비해 속도가 2배 정도 빨라졌고, GPIO가 17개에서 36개로 두 배 이상으로 늘어 났으며 Touch센서, 온도센서 기능들이 추가됨

### 1. 아두이노 IDE 설치 
(https://www.arduino.cc/en/software)
![](https://user-images.githubusercontent.com/119030832/224668037-9b7d7f30-3360-45af-863c-8b4176a6c5a7.png)

### 2. ESP32 연결
(https://user-images.githubusercontent.com/119030832/224671378-dc518855-7729-494a-b205-2e99e66e4cf2.png)

파일-> 환경설정-> 추가 보드관리자 URL

![](https://user-images.githubusercontent.com/119030832/224671497-bad9c71e-76dc-4588-a46b-f7a60199979e.png)

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

URL넣고 확인 


### 3. 보드매니저에서 ESP32 다운 ##
![보드매니저에서 ESP32 검색 후 다운](https://user-images.githubusercontent.com/119030832/224673803-e4d3117a-5117-4b5e-884c-8d5a6ad5f368.png)

**3-2**
툴->보드->ESP32->ESP32 Dev Module
![](https://user-images.githubusercontent.com/119030832/224676024-9cd28beb-d540-4565-bfce-f68900c75eb1.png)



### 4. LED점멸 

    const int ledPin = 2;  // 내부 LED에 해당하는 핀 번호
    
    void setup() {
    
      pinMode(ledPin, OUTPUT);  // LED 핀을 출력 모드로 설정
    
    }

    void loop() {
    
      digitalWrite(ledPin, HIGH);  // LED 켜기
    
      delay(1000);                 // 1초 대기
    
      digitalWrite(ledPin, LOW);   // LED 끄기
        const int ledPin = 2;  // 내부 LED에 해당하는 핀 번호
    
    void setup() {
    
      pinMode(ledPin, OUTPUT);  // LED 핀을 출력 모드로 설정
    
    }

    void loop() {
    
      digitalWrite(ledPin, HIGH);  // LED 켜기
    
      delay(1000);                 // 1초 대기
    
      digitalWrite(ledPin, LOW);   // LED 끄기
    
      delay(1000);                 // 1초 대기
    
    }
 

**코드를 친 다음  -> 버튼을 클릭**



https://user-images.githubusercontent.com/119030832/233301957-071cbb6e-5952-4c24-9c5c-9069bb51bf91.mp4





