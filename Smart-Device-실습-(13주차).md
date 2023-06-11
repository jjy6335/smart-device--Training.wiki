## WebServer
![image](https://github.com/jjy6335/smart-device--Training/assets/119030832/44eecdcb-be9d-41ce-8085-1302bfe1842a)

* 웹 서버는 웹 클라이언트에 대한 웹 페이지의 유지, 가져오기 및 제공을 담당하는 하드웨어와 소프트웨어의 조합 
* 웹 페이지의 정보는 HTML 문서, 이미지, 비디오, 응용 프로그램 등의 형식의 텍스트와 같은 모든 형식
* 웹 클라이언트는 노트북과 휴대폰의 웹 브라우저는 가장 간단한 유형의 웹 클라이언트 중 하나
* 웹 서버와 웹 클라이언트 간의 통신은 종종 클라이언트-서버 통신 모델

![image](https://github.com/jjy6335/smart-device--Training/assets/119030832/a034afda-9815-4db0-bfbd-0609a9e2d1ee)

### 동기식 처리
**먼저 시작된 작업이 끝날 때까지 다른 작업을 시작하지 않고 대기 후 작업이 완료되면 새로운 작업을 시작하는 처리방식**
* 단순성 - 비동기식 처리 구조에 비해 간단한 작성 및 작업의 순서를 직관적으로 파악가능
* 예측가능성 - 순차적으로 진행되면서 예측이 가능하므로 디버깅과 코드 유지보수 용의
* 오버헤드의 최소화 - 비동기식 처리의 경우 오버헤드를 가질 수 있지만 동기식은 해당 없음
* 호환성 - 일부 라이브러리는 비동기 처리를 지원하지 않지만 동기식으로 처리가 가능

### 비동기식 처리
**먼저 실행된 작업이 끝나는 것을 기다리지 않고 다음 작업을 수행하면서 한 번에 여러 작업을 진행하는 처리방식**
응답 대기 시간 최소화 - 네트워크 요청에 따른 파일 로딩 등의 작업 시간 최소화
차단되는 작업 회피
외부 자원활용에 용의 - 서버에서 데이터 요청 혹은 파일 로딩 작업과 같은 외부 작업을 백그라운드에서 처리 가능
병렬 처리 - 작업 분산으로 인한 전체적 성능 향상
비동기 이벤트 처리 - 예상할 수 없는 시점에 발생하는 이벤트 처리에 용의



### 1. esp32에 코드 업로드
    #include <Wire.h>
    #include <WiFi.h>
    #include "DHT.h"
    
    #define DHTTYPE DHT11
    int Pin = 13;
    DHT dht(Pin, DHTTYPE);
    
    const char* ssid = "YourSSID";
    const char* password = "YourPassword";
    
    WiFiServer server(80);
    
    float temp;
    float humid;
    
    void setup() {
        Serial.begin(115200);
        dht.begin();

        Serial.print("Connecting to Wifi Network");
        Serial.println(ssid);
        WiFi.begin(ssid, password); // 와이파이 준비.
    
        while (WiFi.status() != WL_CONNECTED) { // 와이파이가 연결될 때까지 진행.
            delay(500);
            Serial.print(".");
        }
    
        Serial.println("");
        Serial.println("Successfully connected to WiFi.");
        Serial.print("IP address of ESP32 is : ");
        Serial.println(WiFi.localIP()); // 사용중인 와이파이가 지급하는 IP 출력.
        server.begin();
        Serial.println("Server started \n");
        Serial.print("http://"); Serial.println(WiFi.localIP());
      }
    
      void loop() {
        temp = dht.readTemperature();
        humid  = dht.readHumidity();
        WiFiClient client = server.available();
    
        if(client) {
            Serial.println("Web Client connected ");
            String request = client.readStringUntil('\r');
    
            client.println("http://192.168.219.107 OK");
            client.println("Content-type:text/html");
            client.println("Connection : close");
            client.println("");
    
            // HTML 웹 사이트 제작한 것
            client.println("<html>");

            client.println("<head>");
            client.println("<title> DHT11 </title>");
            client.println("<style type=\"text/css\">");
            client.println(".title {text-align: center; font-size: 60px;}"); // HTML의 CSS에서 클래스 작성 모습임.
            client.println("th, td {font-size: xx-large;}"); // HTML의 태그를 작성 시, 모든 해당 태그에 CSS 적용.
            client.println("sup {font-size: 18px;}");
            client.println("</style>");
            client.println("</head>");
    
            client.println("<META HTTP-EQUIV=\"Content-Type\" CONTENT=\"text/html;CHARSET=UTF-8\" name=\"SmartDevice\" >"); // 서버에 나오는 한글이 깨져 나와서 사용함.
            client.println("<META HTTP-EQUIV=\"refresh\" CONTENT=\"10\">");
    
            client.println("<body>");
            client.println("<H1 class=\"title\"> ESP32 DHT11 Web Server </H1>");
    
            client.println("<table width=\"400\" height=\"200\" align=\"center\">");
            client.println("<tr> <th> MEASUREMENT </th> <th> VALUE </th> </tr>");
    
            client.println("<tr align=\"center\"> <td>");
            client.println("<sub><svg xmlns=\"http://www.w3.org/2000/svg\" height=\"1.5em\" viewBox=\"0 0 320 512\"><style>svg{fill:#ff2e2e}</style><path d=\"M160 64c-26.5 0-48 21.5-48 48V276.5c0 17.3-7.1 31.9-15.3 42.5C86.2 332.6 80 349.5 80 368c0 44.2 35.8 80 80 80s80-35.8 80-80c0-18.5-6.2-35.4-16.7-48.9c-8.2-10.6-15.3-25.2-15.3-42.5V112c0-26.5-21.5-48-48-48zM48 112C48 50.2 98.1 0 160 0s112 50.1 112 112V276.5c0 .1 .1 .3 .2 .6c.2 .6 .8 1.6 1.7 2.8c18.9 24.4 30.1 55 30.1 88.1c0 79.5-64.5 144-144 144S16 447.5 16 368c0-33.2 11.2-63.8 30.1-88.1c.9-1.2 1.5-2.2 1.7-2.8c.1-.3 .2-.5 .2-.6V112zM208 368c0 26.5-21.5 48-48 48s-48-21.5-48-48c0-20.9 13.4-38.7 32-45.3V144c0-8.8 7.2-16 16-16s16 7.2 16 16V322.7c18.6 6.6 32 24.4 32 45.3z\"/></svg></sub>");
            client.println("Temperature </td> ");
            client.println("<td>");
            client.print(temp);
            client.println("<sup>*C</sup> </td> </tr>");
    
            client.println("<tr align=\"center\"> <td>");
            client.println("<sub><svg xmlns=\"http://www.w3.org/2000/svg\" height=\"1.5em\" viewBox=\"0 0 384 512\"><style>svg{fill:#3881ff}</style><path     d=\"M192 512C86 512 0 426 0 320C0 228.8 130.2 57.7 166.6 11.7C172.6 4.2 181.5 0 191.1 0h1.8c9.6 0 18.5 4.2 24.5 11.7C253.8 57.7 384 228.8 384 320c0 106-86 192-192 192zM96 336c0-8.8-7.2-16-16-16s-16 7.2-16 16c0 61.9 50.1 112 112 112c8.8 0 16-7.2 16-16s-7.2-16-16-16c-44.2 0-80-35.8-80-80z\"/></svg></sub>");
            client.println("Humidity </td>");
            client.println("<td>");
            client.print(humid);
            client.println("<sup>%</sup> </td> </tr>");
    
            client.println("</table>");
            client.println("</body>");
            client.println("</html>");
          }
        }

### 2. 시리얼 모니터에서 ip주소 확인
![14-0](https://github.com/jjy6335/smart-device--Training/assets/119030832/46c28652-ea6e-4516-902f-ef7bf32311c8)

### 3. 웹 브라우저에서 ip 입력 후 UI 확인

![14-1](https://github.com/jjy6335/smart-device--Training/assets/119030832/90a36dde-63e2-4cb5-a095-4f3c2173db5c)

### 4. 디자인 변경
html에서 style과 body 수정하기
### 디자인 변경 코드
    #include "WiFi.h"
    #include <ESPAsyncWebServer.h>
    #include <Adafruit_Sensor.h>
    #include <DHT.h>
    
    // Replace with your network credentials
    const char* ssid = "YourSSID";
    const char* password = "YourPassword";
    
    #define DHTPIN 13     // Digital pin connected to the DHT sensor
    #define DHTTYPE DHT11 // DHT sensor type
    
    DHT dht(DHTPIN, DHTTYPE);
    
    AsyncWebServer server(80);
    
    String readDHTTemperature() {
      float t = dht.readTemperature();
      if (isnan(t)) {
        Serial.println("Failed to read from DHT sensor!");
        return "--";
      } else {
        Serial.println(t);
        return String(t);
      }
    }
    
    String readDHTHumidity() {
      float h = dht.readHumidity();
      if (isnan(h)) {
        Serial.println("Failed to read from DHT sensor!");
        return "--";
      } else {
        Serial.println(h);
        return String(h);
      }
    }
    
    const char index_html[] PROGMEM = R"rawliteral(
    <!DOCTYPE HTML>
    <html>
    <head>
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-                fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
      <style>
        html {
          font-family: Arial;
          display: inline-block;
          margin: 0px auto;
          text-align: center;
        }
        h2 {
          font-size: 3.0rem;
        }
        p {
      font-size: 3.0rem;
    }
    .units {
      font-size: 1.2rem;
    }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
      </style>
    </head>
    <body>
      <h2>ESP32 DHT Server</h2>
      <p>
        <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
        <span class="dht-labels">Temperature</span>
        <span id="temperature">%TEMPERATURE%</span>
        <sup class="units">&deg;C</sup>
      </p>
      <p>
        <i class="fas fa-tint" style="color:#00add6;"></i>
        <span class="dht-labels">Humidity</span>
        <span id="humidity">%HUMIDITY%</span>
        <sup class="units">&percnt;</sup>
      </p>
      <script>
        setInterval(function () {
          var xhttp = new XMLHttpRequest();
          xhttp.onreadystatechange = function () {
            if (this.readyState == 4 && this.status == 200) {
              document.getElementById("temperature").innerHTML = this.responseText;
            }
          };
          xhttp.open("GET", "/temperature", true);
          xhttp.send();
        }, 10000);
    
        setInterval(function () {
          var xhttp = new XMLHttpRequest();
          xhttp.onreadystatechange = function () {
            if (this.readyState == 4 && this.status == 200) {
              document.getElementById("humidity").innerHTML = this.responseText;
            }
          };
          xhttp.open("GET", "/humidity", true);
          xhttp.send();
        }, 10000);
      </script>
    </body>
    </html>
    )rawliteral";
    
    void setup() {
      Serial.begin(115200);
    
      // Connect to Wi-Fi
      WiFi.begin(ssid, password);
      while (WiFi.status() != WL_CONNECTED) {
        delay(1000);
        Serial.println("Connecting to WiFi...");
      }
    
      Serial.println(WiFi.localIP());
    
      // Route for root / web page
      server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send_P(200, "text/html", index_html);
      });
    
      server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send_P(200, "text/plain", readDHTTemperature().c_str());
      });
    
      server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send_P(200, "text/plain", readDHTHumidity().c_str());
      });
    
      // Start server
      server.begin();
    }
    
    void loop() {
      // Nothing to do here
    }

![14-2](https://github.com/jjy6335/smart-device--Training/assets/119030832/93a2dc08-4879-4b47-a0aa-0d3f16b7d63f)

