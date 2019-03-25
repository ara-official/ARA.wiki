## 1. JSON+HTTP 를 쓰면 REST가 아니다 정확히 써야 REST이다.
REST에 대한 속성을 제대로 이해하고 디자인해야 제대로된 REST 스타일이다.
REST_API__1_2__Features 참조

## 2. GUIDE 가 없다.
제대로된 REST API 표준 가이드와, API 개발 전후로 API 문서(Spec)을 제대로 만들어서 리뷰하는 프로세스를 갖추는 방법으로 해결하는 방법이 좋다.

## 3. DBMS 사용 힘듬
Primary Key(PK)를 REST에 다 표현하면 **URL 구조가 이상**하다.<br>
해결 법으로는 **Alternative Key (AK)**를 사용하는 방법이 있다. <br>
의미를 가지지 않은 **Unique Value**를 **Key**로 잡아서 DB Table에 AK라는 필드로 잡아서 사용 하는 방법인데. <br>
이미 Google 의 REST도 이러한 AK를 사용하는 아키텍쳐를 채택하고 있다.<br>


> 참조 URL : https://bcho.tistory.com/954?category=252770
