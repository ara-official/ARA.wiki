> 출처 : [리덕스(Redux)를 왜 쓸까? 그리고 리덕스를 편하게 사용하기 위한 발악 (ii)](https://velopert.com/3533)

* 위 글의 후반부 정리 글

# React에서 Redux 사용하기
> 편하게 사용하기 위한 방법.. 배워본다
* counter 랑 todo list 만들어 보는 예제임.

## 프로젝트 클론
* 실습용 Redux 템플릿 프로젝트 사용..
<pre><code>$ git clone https://github.com/vlpt-playground/begin-redux.git</code></pre>

* 필요한 패키지 설치
<pre><code>$ yarn # 혹은 npm install</code></pre>

* react 프로젝트 실행
<pre><code>$ yarn start</code></pre>

* 프로젝트로 앞으로 구현해 볼 두 가지 프로그램
    * 숫자 올리고 내리는 Count
    * TODO List

## 현재 프로젝트 설정 살펴보기
> 아래와 같은 작업이 이뤄진 후..
1. 나는 절대 경로... 말고 상대 경로로 수정해서 사용할 예정..
2. 패키지 설치
    * redux
    * react-redux
    * redux-actions
    * immutable
3. 불필요한 파일 제거
    * App.js
    * App.css
    * App.test.js
    * logo.svg
4. **주요 component 생성 및 root component 생성**
    * components/
        * App.js
        * AppTemplate.js &emsp; //두 가지 화면을 한 화면에 레이아웃 해주는 역할
        * Counter.js     &emsp; //view 만 보여주는 component
        * Todos.js       &emsp; //view 만 보여주는 component
            > View 만 보여주기 위해 만들어진 component는 **presentational component**라고 부른다.
    * Containers/
        * CounterContainer.js
        * TodosContainer.js
            > CounterContainer와 TodosContainer는 현재 비어있는 component 들이고 이것들은 나중에 Redux와 연동 해 줄 component <br>
            > Redux와 연동되는 component를 **container component**라고 부른다.
    * Root.js            &emsp; //프로젝트 **최상위** component

5. **Redux 관련 코드를 작성할 파일 생성**
    * store/
        * modules/
            > 액션과 리듀서를 기능별로 분류해, 하나의 파일에 작성하게 되는데 -> 이를 module(액션 + 리듀서 ??) 이라고 부른다. (ex. 카운터 관련 코드는 counter.js에 작성하고, 투두 리스트에 관련된건 todo.js에 작성하게 된다) <br>
            > [액션](https://lunit.gitbook.io/redux-in-korean/basics/actions) : 액션은 애플리케이션에서 스토어로 보내는 데이터 묶음입니다. 이들이 스토어의 유일한 정보원이 됩니다. 여러분은 <code>store.dispatch()</code>를 통해 이들을 보낼 수 있습니다.<br>
            > [리듀서](https://lunit.gitbook.io/redux-in-korean/basics/reducers) : 액션은 무언가 일어난다는 사실을 기술하지만, 그 결과 애플리케이션의 상태가 어떻게 바뀌는지는 특정하지 않습니다. 이것은 리듀서가 할 일이죠.
            * counter.js
            * todo.js
            * index.js
        * configure.js
            > configure.js : Redux 스토어를 생성하는 함수를 모듈화하여 내보낸다. 따로 모듈화 하는 이유는, 하나의 앱에서는 하나의 스토어밖에 없긴 하지만, 예외의 케이스가 있기 때문임.(서버사이드 렌더링과 관련, 서버쪽에서도 각 요청이 처리 될 때마다 스토어를 생성해주어야 하는데, 이런 작업을 하게 될 때 스토어를 생성하는 함수를 이렇게 모듈화 하곤 한다.)
        * index.js
            > store/index.js : 스토어를 생성한다음에 내보내준다. 이렇게 모듈화된 스토어는 브라우저 쪽에서만 사용되는 스토어..
        * actionCreators.js
            > actionCreators.js : 스토어를 불러오고, 각 모듈들에서 선언했던 액션 생성함수들을 불러와서 store의 dispatch와 미리 바인딩 작업을 해준다.(추후 다룬단다..)
> 위 파일들은 현재 비어있고, 앞으로 채워나갈 것 임
   

# 카운터 구현하기
* 다시 읽고 정리~

## counter 모듈 작성 : `src/store/modules/counter.js`
<pre><code>
import React from 'react';

const Counter = ({
  number,
  onIncrement,
  onDecrement
}) => {
  return (
    &lt;div&gt;
      &lt;h1&gt;{number}&lt;/h1&gt;
      &lt;button onClick={onIncrement}&gt;증가 (+)&lt;/button&gt;
      &lt;button onClick={onDecrement}&gt;감소 (-)&lt;/button&gt;
    &lt;/div&gt;
  );
};

Counter.defaultProps = {
  number: 0
}

export default Counter;
</code></pre>

* Redux 매뉴얼에서는 action과 reducer를 다른 파일에 작성하여 관리하는 것을 알려주는데.. -> 이렇게 하면 새 action을 추가할 때마다 두 개의 파일을 만들어야 한다는 불편함이 있다
* 한 파일에 action과 reducer를 작성!! -> Ducks 구조라고 부른다.

## redux-actions의 createAction과 handleActions 사용하기 : `src/store/moduels/counter.js`

## combineReducers로 리듀서 합치기

## 'store 만드는 함수' 만들기 : `src/store/configure.js`
* store를 만드는 함수 configure를 만들어서 내보내주겠..

> 개발 편의 위해 redux-devtools라는 크롬 익스텐션 설치해보자~

## React 앱에 Redux 적용하기

 


