> 정리글 (출처: https://www.inflearn.com/course/리액트-네이티브/what-is-react-native/)

### 3. javascript 기본
* 설치할 sw
    * nodejs (https://nodejs.org/en/)
    * npm

### 4. what is RN
* RN 용 UI library
* RN 은 html, css 를 생성하지 않는다
* 아파치 코르도바, 아이오닉 같은? 걸 생성한다
* 코드 작성은 JSX, javascript 로 하는데, 빌드? 를 하면..
    * iPhone 앱 -> objective-c 코드로 실행
    * android 앱 -> java 코드로 실행
> js <-> objective-c <br>
> js <-> java

* React.js 때의 코드와 유사
* RN 의 장점
    * js 사용
    * 커뮤니티가 크다
    * 많은 회사가 RN 사용 ex) insta, airbnb, fb
> who's using RN : http://facebook.github.io/react-native/showcase.html

* layout ... flex box???

## 5. what is Expo (장점)
* xcode 및 android studio 사용할 필요 없이 RN로 앱 만들 수 있게 도와줌
* Expo 이용해서 iPhone/Android 전용 **네이티브 앱**을 만들 수 있다.
* 앱 테스트 빠르다!
* 그리고, 앱 업데이트를 그냥 서버에서만 하기 때문에 앱스토어나 안드로이드마켓의 (귀찮은) 업데이트 프로세스 무시할 수 있다.

### 6. Expo 설치 및 new project 생성
> 강의 내용과는 다르게, IDE 이 없어지고 그 대신 웹 앱(https://snack.expo.io/) 및 어플로 코드 작성 및 관리 가능해졌다. <br>
> <img src="https://github.com/ara-official/ARA/blob/master/front-end/img/expo_1.png" width="70%"/>
1. Expo 설치 (https://expo.io/learn)
    * 위 링크 들어가면 설치 가이드 있엉~ <br>

2. 프로젝트 생성
    * 터미널에서 CLI 로 프로젝트 생성 등을 하면 된다고 설명 되어 있었음

<code>
$ expo init my-new-project // 프로젝트 생성 
</code>
<br>
<img src="https://github.com/ara-official/ARA/blob/master/front-end/img/expo_2.png" width="70%"/> <br>

> blank는 빈 프로젝트, tabs는 말 그대로 탭이 있는 프로젝트 생성 <br>

<code> $ cd my-new-project </code> <br>
<code> $ yarn start // yarn 설치되어 있으면 yarn start 하면... 웹 창 뜬다. </code> <br>

3. 프로젝트 생성 후
    * 사용 가이드 : https://docs.expo.io/versions/latest/workflow/up-and-running/

    * expo 어플 실행
         * $ yarn start 하고나면 아래 처럼 웹 앱이 실행되는데, 나는 send link with email/SMS 을 통해서 스마트폰에
> <img src="https://github.com/ara-official/ARA/blob/master/front-end/img/expo_3.png" width="70%"/> <br>


