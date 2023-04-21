## Node-red 실습

* Node-red 설치하고 슬라이더와 차트 사용

### Node-red란?
*  Node-Red는 흐름 기반 프로그래밍 도구이다.
*  미리 준비 된 입출력을 연결하여 Data를 전달한다.
* 텍스트 기반 프로그래밍 보다 전반적인 흐름을 보기 편리하다.

###  Node-RED 장점
*  웹브라우저로 접근 용이하고 가벼운 프로그래밍이여서 초심자가 이해하기 쉽다.
* 자바스크립트로 텍스트 코딩 가능하다.
* 특정 기능 노드 라이브러리 제작이나 배포 가능하다.


### 1.Node-red 설치하기
![8](https://user-images.githubusercontent.com/119030832/233607607-f58f355b-049b-4e78-afc5-d10e21c8022d.png)

http://nodejs.org/en에서 "18.16.0 version"을 다운로드 

### 2.cmd를 실행하고 아래의 명령어를 순서대로 입력하여 Node-Red를 설치
* npm install -g --unsafe-perm node-red
* npm install -g --unsafe-perm node-red-admin

![8-1](https://user-images.githubusercontent.com/119030832/233623129-35d45a75-9de6-4793-92f6-532e33d73e9b.png)

### 3. 설치가 완료되었다면 node-red 명령어를 입력하여 실행 확인 후 종료
### 4.이제 node-red 의 비밀번호를 설정한다.
* cmd 에서 node-red-admin hash-pw를 입력하고 비밀번호를 입력
* 비밀번호 입력 후 나오는 Hash를 복사
* C:\Users(사용자 이름).node-red\settings.js파일을 실행

### 5.adminAuth 부분을 주석 제거
![8-2](https://user-images.githubusercontent.com/119030832/233624027-65c6bed0-6563-4f94-bc10-adfb51eb78ee.png)
* password에 들어있는 hash를 아까 복사한 hash로 바꾼다.

### 6.다시 cmd를 실행하고 node-red를 입력하여 실행

![8-3](https://user-images.githubusercontent.com/119030832/233624389-f62cfef4-f294-4b34-bad2-863f9527a520.png)

위 사진과 같이 [info] Server now running at [http://127](http://127.0.0.0~/)과 같은 주소가 나오는데 이 주소를 실행

### 7. 접속하고 id에 admin, pw에 아까 설정한 password를 넣고 실행

![8-4](https://user-images.githubusercontent.com/119030832/233625169-e3a87ce1-fd0c-439e-80a7-024100b16079.png)

### 8. 왼쪽 사이드 바에서 inject와 debug를 가져와 연결

![8-5](https://user-images.githubusercontent.com/119030832/233625561-a111b4f3-bb54-4797-94bc-0325d279abe0.png)

* 타임스템프(inject)를 클릭하여 timestamp를 string으로 변경
*  Hello World!를 입력한 뒤 우측 상단 배포 버튼을 클릭
* 배포가 완료되면 Helloworld 옆에 있는 버튼을 눌러 debug에서 "Hello World!"가 잘 출력 되는지 확인

### 9.간단한 차트와 슬라이더 제작해보기

![8-6](https://user-images.githubusercontent.com/119030832/233626084-bdc3c46d-5fa0-42d2-9f80-52481dae50b2.png)

* 우측상단 메뉴 -> 팔렛트 관리 클릭 후 검색창에 dash라고 입력한 뒤 표시 된 dashboard를 다운로드

![8-7](https://user-images.githubusercontent.com/119030832/233626236-2c4b9d9b-45ea-4d92-8a70-26cb22b0e8f2.png)

### 10. 좌측에서 slider와 gauge를 가져와 연결하고 기본 설정으로 완료한 뒤 배포
![8-8](https://user-images.githubusercontent.com/119030832/233626438-c6fc00b8-1a4b-43a6-96b0-01a01256b283.png)


