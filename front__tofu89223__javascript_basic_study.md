> 학습 순서 : [***자바스크립트 기본***](https://opentutorials.org/course/743/6582) -> [웹브라우저 자바스크립트](https://opentutorials.org/course/1375)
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


# 배열
* 배열 생성
    * 대괄호([])는 배열을 만드는 기호다. 대괄호 안에 데이터를 콤마(,)로 구분해서 나열하면 배열이 된다.
    * 각각의 데이터를 원소(Element)이라고 부른다
    * 배열에 담겨있는 값을 가져올 때는 대괄호 안에 숫자를 넣는다. 이 숫자를 색인(index)라고 부르고 0부터 시작한다. 즉 첫번째 원소(egoing)를 가져오려면 대괄호 안에 0을 넣어주어야 한다는 것이다. 두번째는 1, 세번째는 2를 입력한다. 이 값을 이용해서 배열에 저정된 값을 가져올 수 있다.

<pre><code>
var member = ['egoing', 'k8805', 'sorialgi']
alert(member[0]);
alert(member[1]);
alert(member[2]);
</pre></code>

* 배열의 진가는 반복문과 결합했을 때 나타난다. 반복문으로 리스트에 담긴 정보를 하나씩 꺼내서 처리 할 수 있기 때문이다. 다음 예제를 보자

<pre><code>
function get_members(){
    return ['egoing', 'k8805', 'sorialgi'];
}
var members = get_members();
// members.length는 배열에 담긴 값의 숫자를 알려준다. 
for(var i = 0; i < members.length; i++){
    // members[i].toUpperCase()는 members[i]에 담긴 문자를 대문자로 변환해준다.
    document.write(members[i].toUpperCase());   
    document.write('<br />');
}
</pre></code>

### 배열의 조작
* 추가
<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li.push('f');
alert(li);
</pre></code>

* 복수개의 원소를 배열에 추가
<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li = li.concat(['f', 'g']);
alert(li);
</pre></code>

* 배열의 시작점에 원소 추가
<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li.unshift('z');
alert(li);
</code></pre>

* 특정 인덱스에 원소 추가
    * 만약 두번째 인덱스 뒤에 대문자 B를 넣고 싶다면 아래와 같이한다. splice는 첫번째 인자에 해당하는 원소부터 두번째 인자에 해당하는 원소의 숫자만큼의 값을 배열로부터 제거한 후에 리턴한다. 그리고 세번째 인자부터 전달된 인자들을 첫번째 인자의 원소 뒤에 추가한다.

<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li.splice(2, 0, 'B');
alert(li);
</code></pre>

* 첫 번째 원소 제거
<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li.shift();
alert(li);
</code></pre>

* 마지막 원소 제거
<pre><code>
var li = ['a', 'b', 'c', 'd', 'e'];
li.pop();
alert(li);
</code></pre>

* 정렬
<pre><code>
var li = ['c', 'e', 'a', 'b', 'd'];
li.sort();
alert(li);
</code></pre>

<pre><code>
var li = ['c', 'e', 'a', 'b', 'd'];
li.reverse();
alert(li);
</code></pre>


# 객체
* 만약 인덱스로 문자를 사용하고 싶다면 객체(dictionary)를 사용해야 한다
* 다른 언어에서는 연관배열(associative array) 또는 맵( map), 딕셔너리(Dictionary)라는 데이터 타입이 객체에 해당

* 객체 생성
<pre><code>
var grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};
</code></pre>

* 객체 만드는 방법 몇 가지
    * 아래 처럼, 객체 만들어서 안에 함수 만들어서 가져다 쓸 수도 있네.
<pre><code>
var grades = {
    'list': {'egoing': 10, 'k8805': 6, 'sorialgi': 80},
    'show' : function(){
        for(var name in this.list){
            document.write(name+':'+this.list[name]+"<br />");
        }
    }
};
grades.show();
</code></pre>


# 모듈
* 프로그램은 작고 단순한 것에서 크고 복잡한 것으로 진화한다. 그 과정에서 코드의 재활용성을 높이고, 유지보수를 쉽게 할 수 있는 다양한 기법들이 사용된다. 그 중의 하나가 ***코드를 여러개의 파일로 분리하는 것***이다. 이를 통해서 얻을 수 있는 효과는 아래와 같다.
    * 자주 사용되는 코드를 별도의 파일로 만들어서 필요할 때마다 ***재활용***할 수 있다.
    * 코드를 개선하면 이를 사용하고 있는 모든 애플리케이션의 동작이 개선된다.
    * 코드 수정 시에 필요한 로직을 빠르게 찾을 수 있다.
    * 필요한 로직만을 로드해서 메모리의 낭비를 줄일 수 있다.
    * 한번 다운로드된 모듈은 웹브라우저에 의해서 저장되기 때문에 동일한 로직을 로드 할 때 시간과 네트워크 트래픽을 절약 할 수 있다. (브라우저에서만 해당)

* 모듈 무엇?
    * 순수한 자바스크립트에서는 모듈(module)이라는 개념이 분명하게 존재하지는 않는다. 하지만 자바스크립트가 구동되는 ***호스트 환경에 따라서 서로 다른 모듈화 방법이 제공***되고 있다. 이 수업에서는 자바스크립트의 대표적인 호스트 환경인 웹브라우저에서 로직을 모듈화하는 방법에 대해서 알아볼 것이다.

* 호스트 환경이란?
    * 호스트 환경이란 ***자바스크립트가 구동되는 환경***을 의미한다. 
    * 자바스크립트는 브라우저를 위한 언어로 시작했지만, 더 이상 브라우저만을 위한 언어가 아니다. ***예를들어 node.js는 서버 측에서 실행되는 자바스크립트***다. 이 언어는 자바스크립트의 문법을 따르지만 이 언어가 구동되는 환경은 브라우저가 아니라 서버측 환경이다. 
    * 또 구글의 제품 위에서 돌아가는 Google Apps Script 역시 자바스크립트이지만 google apps script가 동작하는 환경은 구글 스프레드쉬트와 같은 구글의 제품 위이다. 
    * ... 여러분은 자바스크립트의 문법을 이용해서 PHP와 같은 서버 시스템을 제어(node.js)하거나 구글의 제품(Google Apps Script)을 제어 할 수 있다. 지금 당장은 어렵겠지만, 언어와 그 언어가 구동되는 환경에 대해서 구분해서 사고 할 수 있어야 한다. 이를 위해서는 다양한 언어를 접해봐야 한다.

* 모듈 쪽은, 그냥 [모듈](https://opentutorials.org/course/743/4750) 을 읽어보자.

# 라이브러리
* 라이브러리는 모듈과 비슷한 개념이다. 모듈이 프로그램을 구성하는 작은 부품으로서의 로직을 의미한다면 라이브러리는 자주 사용되는 로직을 재사용하기 편리하도록 잘 정리한 일련의 코드들의 집합을 의미
    * ex) jQuery


# UI와 API 그리고 문서보는 법
* Interface 란?
<pre><code>
+-------------------------------------+
| User
+--User Interface---------------------+
| Developer
+--Application Programming Interface--+
| blowser
| OS
| C, C++, Java
| Assembly
| 0, 1
+-------------------------------------+
| 전자공학
+-------------------------------------+
| 전기공학
+-------------------------------------+
| 물리학
+-------------------------------------+
</code></pre>

* Reference & Tutorial
    * Reference? : 프로그래밍 언어를 위한 ***사전***
        * ex) 자스 자체의 API
        * ex) 각 브라우저에서 제공하는 자체 API
    * Tutorial : 안내서
        * ex) 생활 코딩 자스 강의


# 정규표현식 (Regular Expression)
> 자세한건 그냥 [생코 정규표현식](https://opentutorials.org/course/743/6580) 참고
* 정규표현식(regular expression)은 문자열에서 특정한 문자를 찾아내는 도구
    * 이 도구를 이용하면 수십줄이 필요한 작업을 한줄로 끝낼 수 있다. 
    * 정규표현식은 하나의 언어라고 할 수 있다.
* 정규표현식 생성 : 정규표현식은 두가지 단계로 이루어진다. 
    * 하나는 컴파일(compile) 
    * 다른 하나는 실행(execution)이다.
* 컴파일 : 검출하고자 하는 패턴을 만드는 일이다.
    * 객체를 만드는 방법은 두가지가 있다. a라는 텍스트를 찾아내는 정규표현식을 만들어보자.
        * 정규표현식 리터럴 : <pre><code>var pattern = /a/</code></pre>
        * 정규표현식 객체 생성자 : <pre><code>var pattern = new RegExp('a');</code></pre>
    * RegExp.exec()
        * <pre><code>console.log(pattern.exec('abcdef')); // ["a"]</code></pre>
            * 실행결과는 문자열 a를 값으로 하는 배열을 리턴
        * <pre><code>console.log(pattern.exec('bcdefg')); // null</code></pre>
            * 인자 'bcdef'에는 a가 없기 때문에 null을 리턴
    * RegExp.test()
        * test는 인자 안에 패턴에 해당되는 문자열이 있으면 true, 없으면 false를 리턴
        * <pre><code>console.log(pattern.test('abcdef')); // true/code></pre>
        * <pre><code>console.log(pattern.test('bcdefg')); // false/code></pre>