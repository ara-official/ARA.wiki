### front-end logic 설계 (3주 차에 해서 back-end logic 설계할 수 있도록)
    * 산출물 : detail flow chart (작성 예정)

### REST API 사용하는 case 요약 // REST API를 몰라서 우선 서술함
1. front-end -> back-end 요청 (request)
    * 3 가지 변수(`CMD`, `목적지` 및 `특정 시간`)를 server(back-end)에 전달
2. back-end -> front-end 응답 (response)
    * 위 3가지 변수에 대한 처리 후, 처리 결과를 list 형태로 front-end에 전달
> front-end와 back-end가 연결되는 통로?는 한 곳이면 된다.

### front-end 와 back-end 간 data 전달 예시
> front-end 와 back-end 간의 의존성을 없애기 위한 설계 필요
1. (front-end) 목적지 입력
2. (front-end) 버튼 클릭 : `CMD` + `목적지` + `특정 시간` **두 가지 데이터**를 server(back-end) 로 전송. // (REST API 이용)
    * `CMD` 어떻게 정의할 것인지 협의 필요 -> 사용자가 data을 서버에 전송시 서버입장에서는 data를 이용해서 글 갱신, 글 등록, 글 삭제 등의 작업 중에서 어떤 것을 해야하는지 알 수 없기 때문에 `CMD`로 구분 필요.
3. (back-end) 처리 사항
    1. 데이터 파싱 조건 : front.목적지 == DB.목적지 && front.특정_시간 <= DB.동행_글_약속_시간
    1. 전송 할 데이터 : 파싱 된 모든 데이터.
    1. 데이터 전송 순서 : Order By 시간 순.
### 예시 : DB에서 사용할 쿼리문
<pre><code>
select * </br>
where front.목적지 == DB.목적지 and front.특정_시간 <= DB.동행_글_약속_시간 </br>
from 동행_등록글_table </br>
order by 동행_글_약속_시간; </br>
</code></pre>

4. (back-end) 처리된 data를 front-end로 전달 // (REST API 이용)
5. (front-end) back-end 로 부터 data를 front-end 자체 list로 관리.



* REST API
    * 산출물 : 요구명세서(REST API 이용, front-end에서 back-end로 던져줄 command 정의)

