> 출처 : [리덕스(Redux)를 왜 쓸까? 그리고 리덕스를 편하게 사용하기 위한 발악 (ii)](https://velopert.com/3533)

# 리덕스의 3가지 규칙
### 1. 하나의 앱 안에는 하나의 스토어가 있다.
* 개발 도구 활용하려면 하나의 앱 안에는 하나의 스토어만..

### 2. state는 read only
* React에서.. 
    * state 업데이트 할 때, setState를 사용한다.
    * 배열을 업데이트 할 때, 배열 자체에 push를 직접 하지 않고, concat 같은 함수 사용하여 기존의 배열은 수정하지 않고 새로운 배열을 만들어서 교체하는 방식으로 업데이트 한다.
    * 엄청 깊은 구조로 되어있는 객체를 업데이트 할 때도 마찬가지로, 기존의 객체는 건들지 않고 <code>Object.assign</code> 을 사용하거나 spread 연산자 <code>(...)</code>를 사용하여 업데이트 한다.
* Redux에서도 마찬가지로, 기존의 state는 건들지 않고 새로운 state를 생성하여 업데이트 하는 방식을 사용하면, 나중에 개발자 도구를 통해서 뒤로 돌릴 수도 있고 다시 앞으로 돌릴 수도 있다.
* Redux에서 불변성을 유지해야하는 이유는 내부적으로 데이터가 변경되는 것을 감지하기 위하여 shallow equality 검사를 하기 때문이다.
> shallow equality 검사
* 이를 통해, 객체의 변화를 감지할 때 객체의 깊숙한 안쪽까지 비교하는 것이 아니라 겉핥기 식으로 비교를 하여 좋은 성능을 유지할 수 있다.
* 이 튜토리얼에서 Immutable.js를 사용하여 불변성을 유지하며 state를 관리한다.
> Immutable.js가 익숙하지 않다면.. [React의 불변함, 그리고 component에서 Immutable.js 사용하기](https://velopert.com/3486) 를 참고

### 3. 변화를 일으키는 함수, 리듀서는 순수한 함수여야 한다.
* 순수한 함수
    * 리듀서 함수는 이전 state와 action 객체를 파라미터로 받는다
    * 이전의 state는 절대로 건드리지 않고, 변화를 일으킨 새로운 state 객체를 만들어 반환한다.
    * 똑같은 파라미터로 호출된 리듀서 함수는 언제나 똑같은 결과값을 반환해야만 한다.
* 동일한 input이라면 언제나 동일한 output이 나와야 한다.
    * 그런데 일부 로직들 중에서는 실행 할 때마다 다른 결과값이 나타날 수도 있다.(ex. new Date()를 사용한다던지, 랜덤 숫자를 생성한다던지, 네트워크에 요청을 한다던지 -> 이런 작업은 순수하지 않은 작업이므로, 리듀서 함수의 바깥에서 처리해줘야 한다. 이런 것을 처리하기 위해서, [리덕스 미들웨어](https://velopert.com/3401)를 사용하곤 한다.)

# React에서 Redux 사용하기
> 편하게 사용하기 위한 방법.. 배워본다
### 프로젝트 클론
* 실습용 Redux 템플릿 프로젝트 사용..
<pre><code>$ git clone https://github.com/vlpt-playground/begin-redux.git</code></pre>

* 패키지 설치
<pre><code>$ yarn # 혹은 npm install</code></pre>

* 실행
<pre><code>$ yarn start</code></pre>

* 프로젝트로 앞으로 구현해 볼 두 가지 프로그램
    * 숫자 올리고 내리는 Count
    * TODO List

### 현재 state 살펴보기
> 아래와 같은 작업이 이뤄진 후..
1. 나는 절대 경로... 말고 상대 경로로 수정해서 사용할 예정..
    * 나중에, 수정해야지~
2. 패키지 설치
    * redux
    * react-redux
    * redux-actions
    * immutable
3. 불필요한 파일 제거
4. 주요 component 생성 및 root component 생성
    * components/
        * App.js
        * AppTemplate.js
        * Counter.js
        * Todos.js
    * Containers/
        * CounterContainer.js
        * TodosContainer.js
    * Root.js
> AppTemplate : 두 가지 화면을 한 화면에 레이아웃 해주는 역할<br/>
> Counter와 Todos : view<br/>
> Root : 프로젝트 최상위 component

* 설명
    * CounterContainer와 TodosContainer는 현재 비어있는 component 들이고 이것들은 나중에 Redux와 연동 해 줄 component
    * Redux와 연동되는 component를 **container component**라고 부른다.
    * View 만 보여주기 위해 만들어진 component는 **presentational component**라고 부른다.

5. Redux 관련 코드를 작성할 파일 생성
    * store
        * modules
            * counter.js
            * todo.js
            * index.js
        * configure.js
        * index.js
        * actionCreators.js
> 위 파일들은 현재 비어있고, 앞으로 채워나갈 것 임

* 설명 (설명이 뭔가 많이 있는데, 코드를 좀 따라 가봐야 이해 갈 듯..;;)
    * 액션과 리듀서를 기능별로 분류해, 하나의 파일에 작성하게 되는데 -> 이를 module 이라고 부른다. (ex. 카운터 관련 코드는 counter.js에 작성하고, 투두 리스트에 관련된건 todo.js에 작성하게 된다)
    * configure.js : Redux 스토어를 생성하는 함수를 모듈화하여 내보낸다. 따로 모듈화 하는 이유는, 하나의 앱에서는 하나의 스토어밖에 없긴 하지만, 예외의 케이스가 있기 때문임.(서버사이드 렌더링과 관련, 서버쪽에서도 각 요청이 처리 될 때마다 스토어를 생성해주어야 하는데, 이런 작업을 하게 될 때 스토어를 생성하는 함수를 이렇게 모듈화 하곤 한다.)
    * store/index.js : 스토어를 생성한다음에 내보내준다. 이렇게 모듈화된 스토어는 브라우저 쪽에서만 사용되는 스토어..
    * ctionCreators.js : 스토어를 불러오고, 각 모듈들에서 선언했던 액션 생성함수들을 불러와서 store의 dispatch와 미리 바인딩 작업을 해준다.(추후 다룬단다..)

# 카운터 구현하기
* 아직 안읽음!!
### counter 모듈 작성
* <code>src/store/modules/counter.js</code>
* // code
* Redux 매뉴얼에서는 action과 reducer를 다른 파일에 작성하여 관리하는 것을 알려주는데.. -> 이렇게 하면 새 action을 추가할 때마다 두 개의 파일을 만들어야 한다는 불편함이 있다
* 한 파일에 action과 reducer를 작성!! -> Ducks 구조라고 부른다.

### redux-actions의 createAction과 handleActions 사용하기
* <code>src/store/moduels/counter.js</code>

### combineReducers로 리듀서 합치기

### 'store 만드는 함수' 만들기
* store를 만드는 함수 configure를 만들어서 내보내주겠..
* <code>src/store/configure.js</code>
> 개발 편의 위해 redux-devtools라는 크롬 익스텐션 설치해보자~

### React 앱에 Redux 적용하기

 


