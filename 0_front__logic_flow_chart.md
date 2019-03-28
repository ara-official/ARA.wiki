> 산출물 내기 전에 공부해야 하는 것 : **REST API, Redux,** (optional) sns login

# front-end logic 설계
* 산출물 : detail flow chart (작성 예정) 우선 말로만 적어 놓았다. REST API 학습 후, 그림으로 명확히 작성 예정
    * 사실 산출물은, 어떤 REST API Command 를 보낼지를 정의하는 것이었다.

# REST API Command 예시
* 앞서 작성한 쿼리
<pre><code>
select * 
where front.목적지 == DB.목적지 and front.특정_시간 <= DB.동행_글_약속_시간 
from 동행_등록글_table 
order by 동행_글_약속_시간; 
</code></pre>
<br>
를 아래와 같이 REST API command 로 바꿔보자면 (client -> server 로 보내는 command) 
<br><br>

`GET http:://{server-ip}/location?{location_value}/time?{time_value}`
> `{}` 부분은 변수

* 처럼 된다. 
* 그리고, server 쪽에서는 client로부터 받은 두 가지 데이터(location 과 time)를 이용해서, client에 아래와 같은 json 형식의 response를 보내주면 된다.
<pre><code>
[
    {
        "id":"1",
        "location":{location_value},
        "time":{time_value},
        "date":{date_value},
        "title":{title_value},
        "hashtag":[
            {value1}, {value2} ...
        ],
        "hostname":{hostname_value},
        "purpose":{purpose_value},
        "numofppl":{numofppl_value},
        "etc":[...]
    },
    {
        "id":"2",
        "location":{location_value},
        "time":{time_value},
        "date":{date_value},
        "title":{title_value},
        "hashtag":[
            {value1}, {value2} ...
        ],
        "hostname":{hostname_value},
        "purpose":{purpose_value},
        "numofppl":{numofppl_value},
        "etc":[...]
    },
    ...
]
</code></pre>

# REST API Command
### REST API cmd 보낼 부분?
* 검색 btn 을 눌렸을 때 GET method 요청을 보낸다.
    * 받는 건 어떻게?

# REST API Test
* Postman 활용
    * https://rwd337.tistory.com/173

# REST API 사용되는 시점(CRUD)
### POST
* 글 등록
* 회원가입
### GET
* 검색
* 글 필터링
* 글 갱신(==새로고침)
* 지도 이동
* 지도 클릭
### PUT
* 글 수정
* 회원 정보 수정
* 평가 시스템(ex. 좋아요)
### DELETE
* 글 삭제
* 회원 탈퇴


# front-end 와 back-end 간 data 전달 예시
> [TODO] front-end 와 back-end 간의 의존성을 없애기 위한 설계 필요
1. (front-end) 목적지 입력
2. (front-end) 버튼 클릭 : `CMD` + `목적지` + `특정 시간` **세 가지 데이터**를 server(back-end) 로 전송. // (REST API 이용)
    * `CMD`는 어떻게 정의할 것인지 협의 필요 -> 사용자가 data을 서버에 전송 시 서버 입장에서는 data를 이용해서 글 갱신, 글 등록, 글 삭제 등의 작업 중에서 어떤 것을 해야하는지 알 수 없기 때문에 `CMD`로 구분 필요.
3. (back-end) 처리 사항
    1. 데이터 파싱 조건 : front.목적지 == DB.목적지 && front.특정_시간 <= DB.동행_글_약속_시간
    1. 전송 할 데이터 : 데이터 파싱 조건으로 얻은 모든 데이터.
    1. 데이터 전송 순서 : Order By 시간 순.
# 예시 : DB에서 사용할 쿼리문
<pre><code>
select * </br>
where front.목적지 == DB.목적지 and front.특정_시간 <= DB.동행_글_약속_시간 </br>
from 동행_등록글_table </br>
order by 동행_글_약속_시간; </br>
</code></pre>

4. (back-end) 처리된 data를 front-end로 전달 // (REST API 이용)
5. (front-end) back-end 로 부터 data를 받아 front-end의 자체 list로 관리.

* REST API // REST API 학습 후 작성 예정
    * 산출물 : 요구명세서(REST API 이용, front-end에서 back-end로 던져줄 command 정의)





-끝-