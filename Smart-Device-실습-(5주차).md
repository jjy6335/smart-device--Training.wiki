##  DHT11을 읽어 LCD에 온습도 출력하기

![5](https://user-images.githubusercontent.com/119030832/233523625-b3cb10c1-1e84-480b-9017-294bb383e841.jpg)
* DHT11 센서는 습도와 온도 측정값을 디지털 신호로 출력한다.
* DHT11은 3핀 구성으로, VCC, 데이터, GND핀이 있다.
* VCC 핀: 전원 공급 핀, 5V 핀에 연결
* 데이터 핀: 데이터(센서에서 출력되는 신호) 핀, 디지털 입력 핀(13번)에 연결
* GND 핀: 접지 핀, GND 핀에 연결


![5-1](https://user-images.githubusercontent.com/119030832/233523832-bff46e2c-2e87-447a-a0d9-15accb656fbc.jpg)
* LCD는 Liquid Crystal Display의 약자로 액정 표시장치를 의미한다. 
* 뒷면에 빛을 내는 백라이트를 배치하고 앞면에 액정을 두어 전기신호에 따라 빛을 통과시켜 문자나 숫자등을 표시한다.





## 실습 1) DHT11을 읽어 온습도를 시리얼 모니터에 출력하기

###  esp32 LED 연결
아래와 같이 esp32와 DHT11을 연결

![KakaoTalk_20230406_172441726](https://user-images.githubusercontent.com/119030832/230324795-95db0813-f9d9-45d5-bad7-352d43daed27.jpg)

![KakaoTalk_20230406_172440698](https://user-images.githubusercontent.com/119030832/230324913-a90ac415-b5e2-42ff-8491-63938e487a6c.jpg)
###  라이브러리 설치
라이브러리에서 DHT sensor library by Adafruit 설치

![라이브러리1](https://user-images.githubusercontent.com/119030832/230326055-556c43ea-7fa3-4ed4-a027-f463074e0fc0.png)

###  코드 입력 후 Upload
![실습코드1](https://user-images.githubusercontent.com/119030832/230327334-2ef8dd4f-0249-423e-a291-8e2c6a4410d4.png)

###  DHT 시리얼 모니터 및 시리얼 플로터 확인
![KakaoTalk_20230406_175857064](https://user-images.githubusercontent.com/119030832/230328494-37523a57-8126-436b-97f6-ee9e06881840.jpg)
####  시리얼 플로터 hum

![hum](https://user-images.githubusercontent.com/119030832/230329746-3ff9e522-9259-42f3-b297-1f77e17fbcc9.png)

![hum2](https://user-images.githubusercontent.com/119030832/230331066-6754d193-7390-414b-924f-b5053b54f116.jpg)

####  시리얼 플로터 tem
![tem](https://user-images.githubusercontent.com/119030832/230332146-b1e5f4d2-fba7-4f77-af63-7cc2db9b89f2.png)

![tem22](https://user-images.githubusercontent.com/119030832/230332261-795c8de0-65b2-441c-a914-8efc62d1db20.jpg)

## 실습 2) LCD에 "Hello,Word!" 출력

### esp32 LED 연결

![KakaoTalk_20230406_195714431](https://user-images.githubusercontent.com/119030832/230357724-0c454b54-01c3-4771-976f-c663d47d56cf.jpg)

### 라이브러리 설치

![라이브러리22](https://user-images.githubusercontent.com/119030832/230358029-8a454d1d-66ce-402f-b0e4-d3585e76c892.png)

### 코드 입력 후 Upload
![KakaoTalk_20230406_200228070](https://user-images.githubusercontent.com/119030832/230358935-03674f48-e43b-409e-b4b3-25ca0f418db7.jpg)

### 결과
![KakaoTalk_20230406_200843730](https://user-images.githubusercontent.com/119030832/230360231-1e60c618-add2-40af-aba8-331fdbe7d738.jpg)
![KakaoTalk_20230406_200843224](https://user-images.githubusercontent.com/119030832/230360236-10072ca9-4b4a-4391-88e4-6160ac93e70d.jpg)

### 실습 3) LCD에 온습도 출력
아래와 같이 코드 입력 후 Upload

![33](https://user-images.githubusercontent.com/119030832/230360985-93f8c11b-f98a-452e-bbc6-c2550a9006be.png)

### 결과
![KakaoTalk_20230406_201530860](https://user-images.githubusercontent.com/119030832/230361712-2a0b6aa2-971f-49e9-bf68-e8e839d95b52.jpg)


