> 학습 순서 : [자바스크립트 기본](https://opentutorials.org/course/743/6582) -> [웹브라우저 자바스크립트](https://opentutorials.org/course/1375)
>> 강의 수준 : 프로그래밍을 처음 시작하는 분들의 눈높이에 맞게 만들어진 강의입니다. 이미 프로그래밍에 익숙한 분의 입장에서는 설명이 조금 장황할 수 있습니다.

# 자스 기본
* 자바스크립트는 원래 웹브라우저에서 HTML, CSS를 동적으로 제어하기 위해서 만들어진 언어
* 하지만 오늘날 자바스크립트가 웹브라우저를 벗어나서 매우 다양한 용도로 사용됨

* 만약 node.js와 같은 기술을 위해서 자바스크립트를 배우려고 한다면 HTML은 전혀 몰라도 된다

* 코드 <script>는 웹브라우저에게 지금부터는 자바스크립트 코드이기 때문에 이 코드를 해석 할 때는 자바스크립트의 문법에 따라서 해석해서 실행하라고 알려주는 구문(태그)다

* JavaScript에서는 세미콜론을 생략할 수 있는데, 이 경우 줄바꿈을 명령의 끝으로 간주하게 된다.

# 숫자와 문자
* 자바스크립트에서는 큰따옴표나 작은따옴표가 붙지 않은 숫자는 숫자로 인식한다.
* 자바스크립트에서는 사칙연산 보다 좀 더 복잡한 연산도 지원한다.

<pre><code>
Math.pow(3,2);       // 9,   3의 2승 
Math.round(10.6);    // 11,  10.6을 반올림
Math.ceil(10.2);     // 11,  10.2를 올림
Math.floor(10.6);    // 10,  10.6을 내림
Math.sqrt(9);        // 3,   3의 제곱근
Math.random();       // 0부터 1.0 사이의 랜덤한 숫자
</code></pre>

* 문자는 "(큰 따옴표) 혹은 '(작은 따옴표) 중의 하나로 감싸야 한다.

# 변수
* 자스에서 변수는 var로 시작
    * react 에서는 const 나 let을 주로 사용

# 비교 연산자
* 연산자 
    * ex. 대입 연산자 =
### 비교 연산자
* `==`
    * 동등 연산자로 좌항과 우항을 비교해서 서로 값이 같다면 true 다르다면 false가 된다. 
    * `=`가 두개인 것을 주의하자. `=`가 하나인 것은 대입 연산자로 우항의 값을 좌항의 변수에 대입할 때 사용하는 것으로 의미가 완전히 다르다.

<pre><code>
alert(1==2)             //false
alert(1==1)             //true
alert("one"=="two")     //false 
alert("one"=="one")     //true
</code></pre>


* `===`
    * 일치 연산자로 === 좌항과 우항이 '정확'하게 같을 때 true 다르면 false가 된다. 여기서 정확하다는 말의 의미에 집중하자. 아래 예를보자.
    * ***===는 서로 같은 수를 표현하고 있더라도 데이터 형이 같은 경우에만 같다고 판단***

<pre><code>
alert(1=='1');              //true
alert(1==='1');             //false
</code></pre>

* 결론부터 말하면 == 연산자 대신 === 연산자를 쓰는 것을 강력하게 권한다. 몇가지 사례를 더 살펴보자.
    * null과 undefined는 값이 없다는 의미의 데이터 형
    * null은 값이 없음을 명시적으로 표시한 것이고, undefined는 그냥 값이 없는 상태라고 생각하자.
    * NaN은 0/0과 같은 연산의 결과로 만들어지는 특수한 데이터 형인데 숫자가 아니라는 뜻

<pre><code>
alert(null == undefined);       //true
alert(null === undefined);      //false
alert(true == 1);               //true
alert(true === 1);              //false
alert(true == '1');             //true
alert(true === '1');            //false
alert(0 === -0);                //true
alert(NaN === NaN);             //false
</code></pre>

* `!=`
    * `!`는 부정을 의미한다.
* `!==`
* `>`
* `>=`


# 조건문
* 조건문이란 주어진 조건에 따라서 에플리케이션을 다르게 동작하도록 하는 것이다.
* if
    * 조건문은 if로 시작한다. if 뒤의 괄호에 조건이 오고, 조건이 될 수 있는 값는 Boolean이다. Boolean의 값이 true라면 조건이 담겨진 괄호 다음의 중괄호 구문이 실행된다.
    * 예시
<pre><code>
&lt;!DOCTYPE html>
&lt;html>
&lt;head>
    &lt;meta charset="utf-8"/>
&lt;/head>
&lt;body>
    &lt;script>
        id = prompt('아이디를 입력해주세요.')
        if(id=='egoing'){
            alert('아이디가 일치 합니다.')
        } else {
            alert('아이디가 일치하지 않습니다.')
        }
    &lt;/script>
&lt;/body>
&lt;/html>
</code></pre>

# 논리 연산자
* &&
* ||

# boolean의 대체제
* 01
    * 조건문에 사용될 수 있는 데이터 형이 꼭 불린만 되는 것은 아니다. 관습적인 이유로 0는 false 0이 아닌 값은 true로 간주된다. 아래의 예제는 2를 출력한다.

<pre><code>
if(0){
    alert(1)
}
if(1){
    alert(2)
}
</code></pre>

* 기타 false로 간주되는 데이터 형
    * 다음은 false와 0 외에 false로 간주되는 데이터형의 리스트다. if문의 조건으로 !(부정) 연산자를 사용했기 때문에 각 조건문의 첫번째 블록이 실행되는 것은 주어진 값이 false이기 때문이다.
    * ***아래 예시는 모두 출력 됨***

<pre><code>
if(!''){
    alert('빈 문자열')
}
if(!undefined){
    alert('undefined');
}
var a;
if(!a){
    alert('값이 할당되지 않은 변수'); 
}
if(!null){
    alert('null');
}
if(!NaN){
    alert('NaN');
}
</code></pre>

# ***반복문***
* 반복문의 문법은 몇가지가 있다. 각각의 구문은 서로 대체 가능하기 때문에 상황과 취향에 따라서 선택해서 사용하면 된다.
* ***그냥, 우리가 아는 반복문이랑 형식 동일함***

* while
<pre><code>
var i = 0;
while(i < 10){
    document.write('coding everybody '+(i*2)+'&lt;br />');
    i++;
}
</code></pre>

* for
<pre><code>
for(var i = 0; i < 10; i++){
    document.write('coding everybody'+i+'&lt;br />');
}
</code></pre>

* break
<pre><code>
for(var i = 0; i < 10; i++){
    if(i === 5) {
        break;
    }
    document.write('coding everybody'+i+'&lt;br />');
}
</code></pre>

* continue
<pre><code>
for(var i = 0; i < 10; i++){
    if(i === 5) {
        continue;
    }
    document.write('coding everybody'+i+'<br />');
}
</code></pre>

# 함수
* 함수(function)란 하나의 로직을 재실행 할 수 있도록 하는 것으로 코드의 재사용성을 높여준다.

* 함수의 형식
<pre><code>
function 함수명( [인자...[,인자]] ){
   코드
   return 반환값
}
</code></pre>

* 인자
<pre><code>
function get_argument(arg){
    return arg;
}
 
alert(get_argument(1));
alert(get_argument(2));
</code></pre>

### 함수를 정의 하는 다른 방법
<pre><code>
var numbering = function (){
    i = 0;
    while(i < 10){
        document.write(i);
        i += 1;
    }   
}
numbering();
</code></pre>

### 아마 javascript + jQuery