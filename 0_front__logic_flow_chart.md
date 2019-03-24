> 작성 예정

> 3~4주 차에 해볼 것 정의.

* front-end logic 설계 (3주 차에 해서 back-end logic 설계할 수 있도록)
    * 산출물 : detail flow chart (작성 예정)

### front-end 와 back-end 간의 의존성을 없애기 위한 설계 필요
1. 목적 입력
1. 버튼 클릭
1. 목적지" + "현재 시간 2 가지를 back-end 쪽으로 전송 (REST API 이용)
1. (back-end) 처리 사항
    1. 데이터 파싱 조건 : front.목적지 == DB.목적지 && front.시스템 시간 <= DB.약속시간
    1. 데이터 전송 순서 : where 목적지 Order By 시간 순.



* REST API
    * 산출물 : 요구명세서(REST API 이용, front-end에서 back-end로 던져줄 command 정의)

