 
### 기초설명
* ESP32개요: ESP8266에 비해 속도가 2배 정도 빨라졌고, GPIO가 17개에서 36개로 두 배 이상으로 늘어 났으며 Touch센서, 온도센서 기능들이 추가됨

![2-1](https://user-images.githubusercontent.com/119030832/233339617-046e5371-c13e-454f-b633-d5ccd965a3ee.jpg)
1. 마이크로 USB 잭 :  USB 케이블을 통해 ESP32를 컴퓨터에 연결하는 데 사용됨. ESP 모듈 프로그래밍에 사용되며 시리얼 통신을 지원하므로 시리얼 디버깅에도 사용할 수 있음.

2. EN 버튼 :ESP 모듈의 재설정 버튼. 이 버튼을 누르면 ESP 모듈에서 실행중인 코드가 재설정됨.

3. 부팅 버튼 : Arduino에서 ESP 모듈로 프로그램을 업로드하는 데 사용됨. Arduino IDE에서 업로드 아이콘을 클릭 한 후 눌러야함. EN 버튼과 함께 Boot 버튼을 누르면 ESP는 펌웨어 업로드 모드로 들어감.

4. I/O 핀 : 주요 개발이 이루어진 곳. ESP8266과 달리 ESP32에서는 브레이크 아웃 핀을 통해 모듈의 모든 I/O 핀에 액세스 할 수 있다.디지털 읽기/쓰기, 아날로그 읽기/쓰기, PWM, IIC, SPI, DAC 등을 수행 할 수 있음.

5. ESP-WROOM-32 : ESP32 모듈의 핵심. Espressif 시스템에서 개발 한 32비트 마이크로 프로세서이다.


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





