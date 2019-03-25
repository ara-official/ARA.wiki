> 출처 : [REST API의 이해와 설계-#1 개념 소개](https://bcho.tistory.com/953)

## REST (REpresentational Safe Transfer)
* 웹의 장점을 최대한 활용할 수 있는 네트워크 기반의 아키텍쳐
* 리소스 지향 아키텍쳐 스타일

# REST 기본
* 3가지 요소 : 리소스, 메서드, 메세지
* 예 : 이름이 Terry인 사용자를 생성한다. <br>
    * 리소스 : 사용자
    * 메서드 : 생성한다
    * 메시지 : 이름이 Terry인 사용자
<pre><code>
HTTP POST , http://myweb/users/
{  
   "users":{  
      "name":"terry"
   }
}
</code></pre>
* 위를 code에서는..
    * 리소스 : `http://myweb/users/` 라는 URI 로 표현
    * 메서드 : HTTP Post
    * 메시지 : 디테일 한 내용, json 문서 이용해서 표현

## HTTP 메서드
* REST 에서는 4 가지 HTTP 메서드를 사용한다.
    * POST == create
    * GET == select
    * PUT == update
    * DELETE == delete
> CRUD
* POST -> idempotent X
* GET, PUT, DELETE -> idempotent O
> idempotent : 여러 번 수행해도 결과가 같은 경우를 의미. REST API 호출 실패 시, idempotent한 메서드라면 그냥 다시 메서드를 수행해주면 된다. 아닐 경우, state를 원복해줘야 한다.

## REST의 리소스
* 모든 것을 리소스, 즉, 명사로 표현한다.
* 각 세부 리소스에는 id를 붙인다.
    * 예시 : 사용자라는 리소스 타입을 `http://myweb/users` 라고 정의했으면, terry라는 id를 갖는 리소스는 `http://myweb/users/terry` 라는 형태로 정의한다.
* REST API 의 리소스 -> 명사의 형태 -> 명령(operation)성의 API를 정의하는 것에서 혼돈이 올 수 있다.
    * 예시 : `Push 메시지를 보낸다` -> 기존의 RPC(Remote Procedure Call)나 함수성 접근에서는 `/myweb/sendpush` 형태로 **잘못 정의** 될 수 있다
    * 동사형을 명사형으로 바꿔보자 -> `Push 메시지 요청을 생성한다` -> `POST /myweb/push` 와 같은 명사형으로 정의 가능
> 물론 모든 형태의 명령이 명사형으로 정의 가능하지는 않다고 한다. -> 되도록이면 명사형으로 정의하는게 **REST 형태의 디자인**임.

* REST API 예제
    * `http://myweb/users` 라는 리소스를, 이름은 terry, 주소는 seoul 이라는 내용(메시지)로 HTTP Post를 이용해서 생성하는 정의
<pre><code>
HTTP Post, http://myweb/users
{
    "name":"terry",
    "address":"seoul"
}
</code></pre>

### 조회
* `http://myweb/users` 라는 사용자 리소스 중에서, id가 "terry"인 사용자 정보를 조회해오는 방식
<pre><code>
HTTP Get, http://myweb/users/terry
</code></pre>

* `http://myweb/users` 라는 사용자 리소스 중에서, id가 
"terry"인 사용자 정보에 대해서, 주소를 "suwon"으로 수정하는 방식
<pre><code>
HTTP Put, http://myweb/users/terry
{
    "name":"terry",
    "address":"suwon"
}
</code></pre>

### 삭제
* `http://myweb/users` 라는 사용자 리소스 중에서, id가 
"terry"인 사용자 정보를 삭제
<pre><code>
HTTP DELETE, http://myweb/users/terry
</code></pre>

## 정리
> API 정의를 보면 상당히 간단하다 -> 단순하게 리소스를 URI로 정해준 다음, 거기에 HTTP 메서드를 시용해서 CRUD를 구현 -> 메시지를 json으로 표현 -> http body에 실어 보냄

