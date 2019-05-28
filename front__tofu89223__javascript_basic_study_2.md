> 학습 순서 : [자바스크립트 기본](https://opentutorials.org/course/743/6582) -> [***웹브라우저 자바스크립트***](https://opentutorials.org/course/1375)
>> 강의 수준 : 프로그래밍을 처음 시작하는 분들의 눈높이에 맞게 만들어진 강의입니다. 이미 프로그래밍에 익숙한 분의 입장에서는 설명이 조금 장황할 수 있습니다.

# 수업소개
* 본 모듈은 웹브라우저를 자바스크립트로 제어하는 방법에 대한 수업
* 그래서 본 수업에서는 순수한 자바스크립트로 웹브라우저를 제어하는 방법에 대한 수업을 선행하고, 동시에 라이브러리를 이용하는 방법을 병행하고 있습니다. 이를 위해서 선택한 라이브러리는 현시점에서 가장 많이 사용되고 있는 jQuery입니다.

# 웹브라우저와 JavaScript
* HTML : 정보를 표현
* CSS : 정보를 꾸밈
* 자스 : HTML을 프로그래밍적으로 제어

# Object Model
* BOM & DOM
![BOM DOM](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2229.png)

* JavaScript Core : 자스 언어 자체에 정의되어 있는 객체들.
* BOM : Browser Object Model. ***웹 페이지의 내용을 제외한 브라우저의 각종 요소들을 객체화 시킨 것.***
* DOM : Document Object Model. ***웹페이지의 내용을 제어***
> DOM 설명은 그냥 [여기](https://opentutorials.org/course/1375/6622)를 보는게 좋겠다.

# BOM(Browser Object Model)이란 웹브라우저의 창이나 프래임을 추상화해서 프로그래밍적으로 제어할 수 있도록 제공하는 수단
* BOM은 전역객체인 Window의 프로퍼티와 메소드들을 통해서 제어할 수 있다. 
* 따라서 BOM에 대한 수업은 Window 객체의 프로퍼티와 메소드의 사용법을 배우는 것이라고 해도 과언이 아닐 것이다. 
* 본 토픽의 하위 수업에서는 Window 객체의 사용법을 알아볼 것이다

## 전역 객체 Window
* Window 객체는 모든 객체가 소속된 객체
* 전역객체이면서, 창이나 프레임을 의미
    * 전역객체 : Window 객체는 식별자 window를 통해서 얻을 수 있다. 또한 생략 가능하다. 
* Window 객체의 메소드인 alert을 호출하는 방법은 아래와 같다.

<pre><code>
&lt;!DOCTYPE html>
&lt;html>
&lt;script>
    alert('Hello world');
    window.alert('Hello world');
&lt;/script>
&lt;body>
 
&lt;/body>
&lt;/html>
</code></pre>

* 아래는 전역변수 a에 접근하는 방법
<pre><code>
&lt;!DOCTYPE html>
&lt;html>
&lt;script>
    var a = 1;
    alert(a);
    alert(window.a);
&lt;/script>
&lt;body>
 
&lt;/body>
&lt;/html>
</code></pre>




