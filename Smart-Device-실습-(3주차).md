

## 외부 LED 점멸 
외부 led는 긴 쪽이 (+) , 짧은 쪽이 (-) 이다.

## ESP32 핀맵
![esp32 핀맵](https://user-images.githubusercontent.com/119030832/229001677-105b849e-07ea-4f3e-a667-231b5d8e67f7.jpg)

### 1.ESP32 LED 연결
![day2-2](https://user-images.githubusercontent.com/119030832/229001897-d9438163-9f03-474a-adf3-c2f833cbe588.jpg)

### 저항을 직렬로 연결하는 이유
* 다이오드는 한 방향으로 전류가 흐르고 정전압을 띠는 특성을 지니고 있어 전합강하를 신경써야하기 때문이다.
 발광 다이오드는 저항처럼 전류에 비례하게 흐르는 것이 아닌 일정한 전압강하가 일어난다.


### 2.해당 코드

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




