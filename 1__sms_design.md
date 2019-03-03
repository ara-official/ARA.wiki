> ARA 웹 어플리케이션 디자인

# technical stack
### front-end
* react (https://github.com/MinSikSon/ARA/wiki/1_2__react_기본)
* redux (https://velopert.com/3528)
* react-router (https://github.com/MinSikSon/ARA/wiki/2_1__react_router)
* google map API

### back-end
* django (https://tutorial.djangogirls.org/ko/django/)
* nodejs
> nodejs 를 사용할 경우, end-to-end(front 부터 back 까지) 모두 javascript 로 구현할 수 있다는 장점이 있다.

### 웹 앱 구성 예시 (출처 : http://webframeworks.kr/tutorials/react/react-django-full-stack-spa/)
> <img src="http://webframeworks.kr/tutorials/react/imgs/20160823_react_django/SnippodStarterDemoAppArchitecture.png" width="100%"/>

* 위 img 를 살펴보면, 초기 view를 구성할 때는 nodejs 기반으로 정보를 loading 하고, 이후 user 발생하는 interaction은 django? 기반?으로 처리한다.
> 예시 그림에서는 nodejs 서버 이외에 django 사용해서, REST API 서버를 이용한 서비스 제공할 수 있도록 했음.

# Target
### more than 2 people who want to meet together in the same place.

# Flow : User Level (High Level Design)
### Type.1 : guest 
> {start web application} -> {login sequence} -> {typing the location} -> {click search button}
-> {select a chat room from the list} -> {wait for people} -> {completed}

### Type.2 : host 
> {start web application} -> {login sequence} -> {click create button} -> {typing the location...}
-> {click complete button} -> {wait for people} -> {completed}

# High Level Design(Lv1)
* {start page} : loading
* {SNS login page} : input box, login button, join button
* {chat list page} : create button, search bar, map, list
* {chat page} : # of participants, chat system, completed button(END)
* {create page} : input box, create button

> START <br>
> -----↓----- <br>
> {start page} <br>
> -----↓----- <br>
> {SNS login page} <br>
> -----↓----- <br>
> {chat list page} <br>
> -----↓-----↘ <br>
> {chat page} or {create page} <br>
> -----↓-----↙ <br>
> Completed
> -----↓----- <br>
> END <br>

# Low Level Design(Lv2)
### {start page}
* (init)
    1. progress bar. // [css, react]
    2. loading initial web application view // from [css, react, nodejs, django] 

### {SNS login page}
* (init)
    1. loading {SNS login page} view // [css, react, nodejs, SNS Login]
* (action)
    1. input login information in text box. // [css, react]
    2. click login button. // send login information [css, react, SNS Login] 
* reference : 1__SNS_login_적용_가이드 (https://github.com/ara-official/ARA/wiki/1__SNS_login_적용_가이드)

### {chat list page}
* (init)
    1. loading initial web view // [css, react, nodejs]
    2. get chat list data // [css, react, django]
    3. display google map // [google API]
* (action)
    1. input text in search bar // [css, react]
    2. get data and spray data to the list // [react, django]
    3. display google map // [google API]

### {chat page}
* (join & init)
    1. loading initial web view // [css, react, nodejs]
    2. get status of chat room // [react, django]
    3. get # of participants // [react, django]
* (completed)
    1. set status of chat room // [react, django]

### {create page}
* (init)
    1. loading initial web page // [css, react, nodejs]
* (action)
    1. set status of chat room // [react]
    2. click create button // [react, django]
* (completed)
    1. set status of chat room // [react, django]
    2. move to chat page // [css, react, nodejs]