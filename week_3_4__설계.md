> 3~4주 차에 해볼 것 정의.

### front-end
* front-end logic 설계 (3주 차에 해서 back-end logic 설계할 수 있도록)
    * 산출물 : detail flow chart
    * example : <img src="https://github.com/ara-official/ARA/blob/master/front-end/img/%5Bfront-end%5Dlogical%20flow%20chart%20example.png?raw=true"/>
* REST API
    * POST
        * 동행 만들기
            * http POST http://ARA.com/meetings
            * json으로 글 내용 전달
    * GET
        * 동행 목록 가져오기
            * http GET http://ARA.com/meetings/where/order-by/count
            * where, order by, count는 &로 여러 가지 조건을 입력 가능
            * where 조건은 column?value로 표현
            * &사이에 |로 or 조건 설정 가능
            * ex) ~/meetings/location?seoul&time?20190322/time/100
    * PUT
        * 동행 글 수정
            * http GET http://ARA.com/meetings/id
    * DELETE
        * 동행 삭제
            * http DELETE http://ARA.com/meetings/id
    * 산출물 : 요구명세서(REST API 이용, front-end에서 back-end로 던져줄 command 정의)
* (작성 완료) ARA Project 목적 정리  
    * 담당 : **최재훈**

### back-end
* back-end logic 설계
    * 요구명세 작성
* DB 설계
    * 명세서
    * 명세서 예시
> <img src="https://wcs.smartdraw.com/entity-relationship-diagram/img/erd.jpg?bn=1510011143"/> <br/>
> <img src="https://docs.microsoft.com/ko-kr/sql/ssms/visual-db-tools/media/dv3w7c1.gif?view=sql-server-2017"/>