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

### ESP32와 LED를 연결
![-](https://user-images.githubusercontent.com/119030832/227506177-205310b9-57d4-409d-ac89-2931c82261c7.jpg)

### IDE에 코드입력 후 Upload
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

### 저항의 크기에 따른 비교
![4-1](https://user-images.githubusercontent.com/119030832/233359552-b9a50fc6-1e2c-4bea-a64b-5e8de0bd3603.jpg)


![4-2](https://user-images.githubusercontent.com/119030832/233359595-1de429f5-65f4-41cc-96ea-8e9b6920a4ae.jpg)

* 차례대로 4밴드, 5밴드 저항 계산기이다. 
* 우리가 사용한 4밴드는 색깔순서대로 십의자리, 일의자리, 배율, 허용오차 순이다.
* 십의자리: 주황색3, 일의자리: 주황색3, 배율: 갈색 x10Ω, 허용오차: 은색+-10% / 33x10=330Ω
* 십의자리: 갈색1, 일의자리: 빨간색2, 배율: 갈색 x10Ω, 허용오차: 은색+-10% / 12x10=120Ω 

옴의 법칙 V(전압) = I(전류)R(저항)에 의해 330Ω에서 120Ω 저항으로 바꾸면 저항은 작아지고 전압은 5V로 일정하여 전류의 세기가 강해져 120Ω을 사용한 
LED가 더 밝게 빛나는 것을 확인할 수 있다.


