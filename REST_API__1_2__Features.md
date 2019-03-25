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
* REST의 큰 특징 중 하나 -> HTTP라는 기존의 웹 표준 그대로 사용 -> 웹에서 사용하는 기존의 infra를 그대로 활용 가능
    * 예 : HTTP protocol 기반의 로드 밸런서, SSL, caching
* 일반적인 서비스 시스템에서 60% ~ 80% 가량의 transaction이 select와 같은 **조회성** transaction인 것을 감안하면, HTTP의 리소스들을 **웹 캐쉬 서버** 등에 caching 하는 것은 용량/성능 면에서 많은 장점을 가지고 올 수 있다.
* 구현은 HTTP protocl 표준에서 사용하는 Tag를 이용하면 caching을 구현할 수 있다.
    * Last-Modified Tag
    * E-Tag
* caching 사용 예
> <img src="https://t1.daumcdn.net/cfile/tistory/267E914554241E6512"/>
* caching 사용 장점
    * 응답시간 : 네트워크 response time 좋음 
    * 서버자원 : REST component 위치한 server에 transaction 발생시키지 않음

### self-descriptiveness
* REST의 가장 큰 특징 -> REST API 자체가 매우 쉬움 -> API 메시지 자체만 보고도 API를 이해할 수 있는 self-descriptiveness 구조를 갖는다.
* 리소스와 메서드를 이용해서 어떤 메서드에 무슨 행위를 하는지 알 수 있다.
* 메시지 포맷 역시 json을 이용해서, 직관적으로 이해가 가능한 구조

### client-server architecture
* REST server : API를 제공 -> 제공된 API를 이용해서 비즈니스 로직 처리 및 저장을 책임 진다.
* REST client : 사용자 인증, 컨택스트(Session, Login 정보) 등을 직접 관리하고 책임 진다.
> 역할이 각각 확실하게 구분되면서, 개발 관점에서 client와 server에서 개발해야 할 내용들이 명확하게 된다 -> 서로 개발에 있어서 의존성 줄어들게 된다.

### layered system
* client 입장에서는 REST API 서버만 호출
* server는 다중 계층으로 구성될 수 있다.
    * 순수 비즈니스 로직을 수행하는 API 서버
    * 사용자 인증(authentication), 암호화(SSL), 로드 밸런싱 등을 하는 계층
> ????? 마이크로 서비스 아키텍쳐의 api gateway, HA proxy, apache reverse proxy

# REST 안티 패턴
### GET/POST를 이용한 터널링


### Self-descriptiveness 속성을 사용하지 않음

### HTTP Response code를 사용하지 않음