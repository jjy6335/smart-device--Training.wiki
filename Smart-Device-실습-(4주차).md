## 외부 LED 2개 점멸

### 브래드보드 사용법
* 빨간색(+)
* 파란색(-)
* 초록색(세로로 5칸씩 있는 부분을 IC영역이라고 함)

![4](https://user-images.githubusercontent.com/119030832/233292888-e0e8d6de-bc60-4d81-a104-ab33bd8bc53f.jpg)

### LED
* LED는 발광다이오드-Light Emitting Diode의 약자이다.
* 극성을 가지고 있다.

### LED에 저항을 직렬로 다는 이유
* LED 동작 시에 출력 전압이 5V이므로 저항이 낮은 LED가 많은 양의 전류로 손상될 수 있기 때문이다.
* 전압을 낮추기 위해 직렬로 연결한다 

### 1.ESP32와 LED를 연결
![-](https://user-images.githubusercontent.com/119030832/227506177-205310b9-57d4-409d-ac89-2931c82261c7.jpg)

### 코드
    const int led1 = 22;
    const int led2 = 23;

    void setup() {
      pinMode(led1, OUTPUT);
      pinMode(led2, OUTPUT);
    }
    
    void loop() {
      digitalWrite(led1, HIGH);
      digitalWrite(led2, LOW);
      delay(1000);
      digitalWrite(led1, LOW);
      digitalWrite(led2, HIGH);
      delay(1000);
    }

### 결과화면
https://user-images.githubusercontent.com/119030832/227506578-8b6dc8b0-53ab-41ee-95b7-e0871dd1e8bd.mp4

