### dom이란??
* DOM은 Document Object Model의 약어로 즉, 객체로 문서 구조를 표현하는 방법으로 XML이나 HTML로 작성
* 웹 브라우저는 DOM을 활용하여 객체에 자바스크립트와 CSS를 적용
* DOM은 트리 형태라서 특정 node를 찾거나 수정하거나 제거하거나 원하는 곳에 삽입 가능

***

### virtualdom필요성??

사실 virtual dom 없이 그냥 dom으로 모든 작업이 가능<br>
하지만!! <br>
virtual dom을 사용하면 dom의 flow를 줄여준다.<br>
dom의 flow 간단히 요약하자면<br>

* DOM Tree 생성 -> Render Tree 생성 -> 스타일 정보를 계산(attach 함수) -> 레이아웃 과정(스크린 좌표 등 ui 표현에 사용) ->  paint() 스크린에 그림


위 작업들을 다하면 복잡한 SPA(싱글 페이지 어플리케이션) 에서는 DOM 조작이 많이 발생 및 연산 증가 전체적인 프로세스를 비효율적 진행.


***

### 위 역할을 virtual dom이 대신함! 
### DOM 에 적용되기전에 가상의 DOM 에 먼저 적용시키고 그 최종적인 결과를 실제 DOM에 전달.


***


참조 : https://velopert.com/3236 <br>
참조 : https://thebook.io/006946/ch01/02/01/01/ <br>