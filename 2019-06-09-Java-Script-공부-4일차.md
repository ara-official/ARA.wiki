**웹의 요소**<br>
HTML - 동적 페이지<br>
CSS - 페이지 꾸미는 용도<br>
JAVA SCRIPT - 동적 페이지<br>
PHP - 다양한 페이들의 연동 및 확장성을 높여 줌 PHP 말고도 JSP, 장고, 루비 등이 있다.<br>
MY SQL – DB(암호화, 웹 페이지 필요한 데이터 저장 역할)<br>
<br><br>
**웹브라우저, php, DB 동작 프로세스**<br>
웹브라우저가 웹서버에 a.php라는 파일을 요청하면 웹서버의 입장에서는 html 파일이 아니라 php의 확장자를 가지고 있으므로 php로 인식하고 <?php  ?>를 확인하여 해당 부분을 해석하여 데이터 베이스에서 내용을 확인해서 데이터를 받아 웹서버는 웹브라우저로 전송한다.<br>

<br><br>
**JavaScript VS PHP**<br>
Php는 html 파일과 형식이 같지만 <?php  ?> 구문에서 php에 대하여 해석 후 html로 변경 하여준다. <br>
Ex) <?php  echo 10+10; ?>을 하였지만 실제 웹페이지 코드에서는 20으로 뜬다.<br>
Javascript의 경우에는 <script></script> 로 표현을 한다. 하지만 javascript는 php와 달리 php를 해석 후 html로 변경 하진 않는다.<br>
Ex) <script> document.write(10+10); </script>을 하면 실제 웹페이지 코드에서도 <script> document.write(10+10); </script> 로 동일하게 뜬다.<br><br>
**이유???** <br>
php는 serverside언어(서버에서 실행) 로써 서버에서 결과가 만들어 웹브라우저로 전송. <br>
하지만 javascript의 경우에는 웹브라우저에서 해석하므로 script 그대로 html 코드로 전송<br>
<br><br>
**데이터 타입과 연산자**<br>
Php js 둘다“10”의 경우 문자 10으로 해석 10은 숫자 10으로 해석<br>
<br><br>
**UI API**<br>
UI – User Interface<br>
API – Application Programming Interface<br>
UI는 웹 브라우저 상에서 유저에게 보여주는 화면이라 볼 수 있고, API라하면 Application에서 사용되는 기능들을 쓰기 위한 기능을 볼 수 있다. 즉 메시지 창을 띄워 주기위해서는 API를 써야 되고 API를 통해 띄어진 메시지 창은 UI라 볼 수 있다.<br>
**웹어플리케이션의 구조(각 단계상에서도 API를 쓴다고 볼 수 있다.)**<br>
웹어플리케이션 -> 웹 브라우저 -> 운영체제 -> C언어 -> 어셈블리어 -> 기계어(2진법) -> 전자공학(하드웨어 : CPU, RAM) -> 전기공학(말그대로 전기..) -> 물리학<br>
<br><br>
**라이브러리**<br>
중복해서 사용되는 로직을 재사용 할 수 있도록 부품 화(모듈 화) 한 것.<br>


