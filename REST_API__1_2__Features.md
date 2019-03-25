> 출처 : [REST API의 이해와 설계-#1 개념 소개](https://bcho.tistory.com/953)

# REST의 특성
### uniform interface
* REST 는 HTTP 표준을 따른다면, 어떠한 기술이라던지 사용 가능한 인터페이스 스타일.. -> 뭔말이지
    * 예 : http + json 으로 REST API를 정의 -> android 플랫폼이건 ios 플랫폼이건 C 나 java 나 python 이나 상관 없이 -> 즉, 특정 언어나 기술에 종속 받지 않고 http와 json을 사용할 수 있는 모든 플랫폼에 사용 가능한 **느슨한 결함(loosely coupling) 형태의 구조**다.
> 흔히들, REST 를 이야기하면 http + json 을 떠올림 -> json은 옵션일 뿐, http + xml 등을 사용해도 됨. (js가 유행하면서 json 많이 사용하게 됐다고 하네~)

### stateless
* state가 있다/없다는 의미 -> 사용자나 클라이언트의 컨택스트를 서버 쪽에 유지하지 않는다는 의미 -> 쉽게 표현하면, HTTP Session과 같은 컨텍스트 저장소에 state 정보를 저장하지 않는 형태를 의미 (이게 더 무슨 말인지 모르겠네...;;)
* state 정보 저장하지 않으면.. -> 각 API 서버는 들어오는 요청만을 들어오는 메시지로만 처리하면 된다 -> Session과 같은 컨텍스트 정보를 신경 쓸 필요가 없음 -> 구현 간단해짐
> HTTP Session 예 : HTTP Session 유지가 된다면 -> 여러 user가 게시판 글 공동으로 편집 가능 -> 예를 들어, 구글 docs. <br>
> HTTP Session 예2 : HTTP Session 유지가 안 된다면 -> 한 번에 한 user만 게시판 글 편집 가능 -> 예를 들어, 현재 이 글 작성 중인 github wiki page.

### cacheable

### self-descriptiveness

### client-server architecture


# REST 안티 패턴
### GET/POST를 이용한 터널링

### Self-descriptiveness 속성을 사용하지 않음

### HTTP Response code를 사용하지 않음