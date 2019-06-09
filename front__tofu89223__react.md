> [생활코딩 - react](https://www.opentutorials.org/module/4058)

***수업 도중 모르는 부분이 있으면 별개로 학습하고 넘어가자***
* 재학습 List
1. ...
1. ...

### What is React?
* JS UI Library by FB

### What is Component?
* ***User Define `Tag`***
* pros
    * readability
    * re-usable
    * maintanance

### 3 Simple Step Study
    * CODING -> RUN -> DEPLOY

* CODING
    * sandbox - `https://codesandbox.io/s/new`
    * tool chain - `create-react-app`

* Directory (Create-React-App Toolchain 활용한 경우)
    * index.html -> src/index.js -> document.getElementById -> App

* DEPLOY
    * Chrome 주소창 좌측에 새로고침 버튼 우클릭 하면 여러 새로 고침 종류 보임
        * Chrome 에서 F12 키 누른 뒤 Network 탭에 들어가면, 웹 프로그램 실행 용량 확인 가능
    * `$ npm run build`
        * build 디렉토리 생성 됨
        * 이미 가지고 있는 inde.html 의 공백 처럼, 불필요하게 용량을 차지하는 정보 없애줌
        * src 에서 작업한 여러 작업들도, create-react-app 이 알아서 용량을 줄인다던지, 보안적으로 좋지 않은 부분을 없애 준다.
        * 실제 서비스 할 때는, build 안에 있는 파일을 쓰면 된다.
        * web server 최상위(root)에는 build 폴더를 위치시키면 된다.
    * `npm install -g serve`
        * serve : npm 으로 설치할 수 있는 간단한 웹서버
        * `npx serve` : 한 번만 웹 서버 실행
        * `npx serve -s build` : build 디렉토리를 root 로 하여 웹 서버 실행

### [react 의 기능? 역할?을 한 마디로 정의한다면..?](https://youtu.be/QG4RxNHz-bc)
* code 를 Component(TAG) 단위로 묶어 표현을 함으로써, 기존 code 의 가독성을 높인다.


### [HTML code 를 React 로 만들어보기](https://youtu.be/wzii1e_QWgc)
* JavaScript 최신 Spec을 보면, class 내의 함수는 앞에 붙는 function을 생략한다.
* React code 는 `유사 Javascript` 이다.
    * JavaScript 와 거의 유사
    * 기존 JavaScript 에서는 TAG 문법? 이 귀찮&까다롭기 때문에 FB 에서 JSX 라는 문법을 만들었다. -> JSX를 JavaScript로 Converting 해줌.


### [Component 조금 더 다양하게 활용토록 해주는.. - props](https://youtu.be/pPCC2JWbPgk)
* 단순한 Component는 동일한 결과만 보여준다.
    * 속성을 받아서 좀 더 다양한 결과를 보여줘 보자. -> props!!
    * JavaScript 의 Attribute 가 React 의 Props 와 동일함 (JavaScript 와의 충돌을 피하기 위해 이름이 다른 듯)

### [React 컴포넌트 쉽게 탐색할 수 있도록 돕는 도구](https://youtu.be/FWVnIe_9-1w)
* 작성 예정

