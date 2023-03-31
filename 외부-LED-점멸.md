

## 외부 LED 점멸 
외부 led는 긴 쪽이 (+), 짧은 쪽이 (-) 이다.

![esp32 핀맵](https://user-images.githubusercontent.com/119030832/229001677-105b849e-07ea-4f3e-a667-231b5d8e67f7.jpg)


(https://user-images.githubusercontent.com/119030832/225858548-57b64591-2c80-4320-b029-119bd756dc30.jpg)



https://user-images.githubusercontent.com/119030832/225856961-b028164e-2aa5-4ae7-9785-25735cb6180f.mp4

### 해당 코드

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