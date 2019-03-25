# URL 디자인 방법!!
* REST URI는 심플하고 직관적으로 만들어야 한다.
* 복수 명사 위주로 쓴다.
* GET POST를 사용한다.<br>
ex)<br>
HTTP Get : /dogs<br>
HTTP Post : /dogs/{puppy}/owner/{terry}<br>

## 리소스간의 관계를 표현하는 방법
###  1. 서브리소스 표현 
	- HAS관계를 표현 하기 좋다.
	- ex) Get : /users/{userid}/devices
###  2. 서브리소스 관계 표현
	- 추상적인 관계에서 구체적인 표현으로 관계하기 좋다.
	- ex) Get : /users/{userid}/likes/devices

## 에러처리 대한 CODE 및 Message
TIP) 몇가지 response code만 사용하면 좋다.<br>
에러 코드 관련 참고 가능 URL : http://en.wikipedia.org/wiki/Http_error_codes

### ex)
* 200 성공
* 400 Bad Request - field validation 실패시
* 401 Unauthorized - API 인증,인가 실패
* 404 Not found ? 해당 리소스가 없음
* 500 Internal Server Error - 서버 에러

에러 코드에 대한 디테일 내용을 http body에 정의한다면 **디버깅**에 용이하다.
### ex)
HTTP Status Code : 401 <br>
{“status”:”401”,”message”:”Authenticate”,”code”:200003,”more info”:”`http://www.twillo.com/docs/errors/20003`"}<br>
와 같이 Error Dictionary 링크 사용 용이.

## API 버전 관리
하위 호환성을 보장 하면서 서비스 제공 해야함.<br>
추천 : {servicename}/{version}/{REST URL}
### ex) 
account.v1.0.war, account.v2.0.war

##  큰 사이즈의 리스트 형태의 응답을 처리하기
### 큰사이즈의 리스트 처리를 위해서는 페이징 처리와**partial** 그리고 **response** 필요.

### 페이징
전체 페이지가 아닌, 가저올 페이지 영역을 정의한다.
### ex) 
`/record?offset=100&limit=25` 	//100번째 레코드에서부터 25개의 레코드를 출력한다.

### Partial Response 처리
필요한 필드만 포함하여 응답의 양을 줄인다.
### ex ) 
`/terry/friends?fields=id,name`	//테리 친구의 이름과 아이디만 get

## 검색(query)
쿼리의 형태에 대한 정보를 URL에 담는다.
### ex)
`/users?name=cho&region=seoul`   //조라는 사람 중 서울에 사는 사람 검색
### ex) 검색 + 페이징 을 적용한 예시
`/user?q=name%3Dcho,region%3Dseoul&offset=20&limit=10` // **&의 역할은 검색과 페이징 구분**

## 링크처리
**HATEOS**를 이용한 링크 처리 - 즉 **하이퍼링크**의 정보도 포함한 링크처리<br>
ex)
<pre><code>
{  
   [  
      {  
         "id":"user1",
         "name":"terry"
      },
   ]
   "links":[  
      {  
         "rel":"pre_page",
         "href":"http://xxx/users?offset=6&limit=5"
      },
      {  
         "rel":"next_page",
         "href":"http://xxx/users?offset=11&limit=5"
      }
   ]
}
</pre></code>



> 참조 URL : https://bcho.tistory.com/954?category=252770