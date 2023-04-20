

## 외부 LED 점멸 
외부 led는 긴 쪽이 (+) , 짧은 쪽이 (-) 이다.

## ESP32 핀맵
![esp32 핀맵](https://user-images.githubusercontent.com/119030832/229001677-105b849e-07ea-4f3e-a667-231b5d8e67f7.jpg)
* ESP32는 다목적 마이크로컨트롤러로 GPIO 핀, 병렬입출력 인터페이스, 기능 핀으로 분류된다. 
* GPIO 핀은 일반적인 입력과 출력용 핀, 병렬입출력 인터페이스는 외부 장치 제어용 핀, 기능 핀은 Wi-Fi, Bluetooth, I2C, SPI, UART, ADC 등의 기능을 수행하는 핀이다.
*  ESP32는 아두이노 IDE에서 프로그래밍할 수 있으며, 각 핀의 기능과 역할을 이해하면 제대로 활용할 수 있다.

### 1.ESP32 LED 연결
![day2-2](https://user-images.githubusercontent.com/119030832/229001897-d9438163-9f03-474a-adf3-c2f833cbe588.jpg)

### LED에 저항을 직렬로 다는 이유
* LED 동작 시에 출력 전압이 5V이므로 저항이 낮은 LED가 많은 양의 전류로 손상될 수 있기 때문이다.
* 전압을 낮추기 위해 직렬로 연결한다 


### 2. IDE에 코드입력 후 Upload

    const int ledPin = 22; 
     //  LED에 해당하는 핀 번호
    
    void setup() {
      pinMode(ledPin, OUTPUT); 
     // LED 핀을 출력 모드로 설정
     
    }
    
    void loop() {
      digitalWrite(ledPin, HIGH); 
     // LED 켜기
    
      delay(1000);                
     // 1초 대기
    
      digitalWrite(ledPin, LOW);  
     // LED 끄기
    
      delay(1000);               
      // 1초 대기
    
    }


### 3. 점멸 확인
https://user-images.githubusercontent.com/119030832/225856961-b028164e-2aa5-4ae7-9785-25735cb6180f.mp4




