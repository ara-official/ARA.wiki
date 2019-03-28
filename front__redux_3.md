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

## counter 컴포넌트 작성 : `components/counter.js`
* counter.js component 에서는 숫자값 number와 값 증가/감소 함수 onIncrement 와 onDecrement를 props로 받아온다.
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


## counter 모듈 작성 : `src/store/modules/counter.js`
<pre><code>
////////////////////////////////////////////////////////
// 액션
// 액션 타입을 정의해줍니다.
const INCREMENT = 'counter/INCREMENT';
const DECREMENT = 'counter/DECREMENT';

// 액션 생성 함수를 만듭니다.
// 이 함수들은 나중에 다른 파일에서 불러와야 하므로 내보내줍니다.
export const increment = () =&gt; ({ type: INCREMENT });
export const decrement = () =&gt; ({ type: DECREMENT });

// 모듈의 초기 상태를 정의합니다.
const initialState = {
  number: 0
};

////////////////////////////////////////////////////////
// 리듀서
// 리듀서를 만들어서 내보내줍니다.
export default function reducer(state = initialState, action) {
  // 리듀서 함수에서는 액션의 타입에 따라 변화된 상태를 정의하여 반환합니다.
  // state = initialState 이렇게 하면 initialState 가 기본 값으로 사용됩니다.
  switch(action.type) {
    case INCREMENT:
      return { number: state.number + 1 };
    case DECREMENT:
      return { number: state.number - 1 };
    default:
      return state; // 아무 일도 일어나지 않으면 현재 상태를 그대로 반환합니다.
  }
}
</code></pre>

* Redux 매뉴얼에서는 action과 reducer를 다른 파일에 작성하여 관리하는 것을 알려주는데.. -> 이렇게 하면 새 action을 추가할 때마다 두 개의 파일을 만들어야 한다는 불편함이 있다
* 한 파일에 action과 reducer를 작성!! -> **Ducks 구조**라고 부른다.
    * 이 구조에서, Redux 관련 코드를 기능별로 하나의 파일에 나눠서 작성함
    * 액션이름을 만들 때에는 const 를 사용하여 레퍼런스에 문자열을 담는다
    * 참고로, 액션 이름이 INCREMENT로 동일하더라도, 앞에 도메인을 추가하는 방식 (another/INCREMENT) 으로 다른 모듈에서 동일한 액션 이름 가질 수 있다.

## **redux-actions**의 createAction과 handleActions 사용하기
앞의 counter 모듈 `src/store/modules/counter.js`의
<pre><code>
export const increment = () =&gt; ({ type: INCREMENT });
export const decrement = () =&gt; ({ type: DECREMENT });
</code></pre>
를 **redux-actions**의 createAction 이라는 함수 사용해서
<pre><code>
export const increment = createAction(INCREMENT);
export const decrement = createAction(DECREMENT);
</code></pre>
로 바꿔준다.

* 그리고, counter 모듈 `src/store/modules/counter.js` 에서 리듀서 부분에는 switch 구문을 사용했었다.
    * 이 때, switch 문은 block 을 나뉘어져 있는게 아니라 액션 타입에 따른 작업을 하지 못한다.
    * 그 이유는, const 및 let의 스코프는 블록`{}` 으로 제한되어 있기 때문이다. (모든 case는 하나의 블록 안에 있음) -> 아래와 같은 const a 중복 선언 불가
<pre><code>
switch(value) {
  case 0: 
    const a = 1;
    break;
  case 1:
    const a = 2; // ERROR!
    break;
  default:
}
</code></pre>


* handleActions를 사용하여 아래와 같은 리듀서 코드를 ...
<pre><code>
export default function reducer(state = initialState, action) {
  // 리듀서 함수에서는 액션의 타입에 따라 변화된 상태를 정의하여 반환합니다.
  // state = initialState 이렇게 하면 initialState 가 기본 값으로 사용됩니다.
  switch(action.type) {
    case INCREMENT:
      return { number: state.number + 1 };
    case DECREMENT:
      return { number: state.number - 1 };
    default:
      return state; // 아무 일도 일어나지 않으면 현재 상태를 그대로 반환합니다.
  }
}
</code></pre>
조금 더 깔끔한 모습인..
<pre><code>
// handleActions 의 첫번째 파라미터는 액션을 처리하는 함수들로 이뤄진 객체이고
// 두번째 파라미터는 초기 상태입니다.
export default handleActions({
  [INCREMENT]: (state, action) => {
    return { number: state.number + 1 };
  },
  // action 객체를 참조하지 않으니까 이렇게 생략을 할 수도 있겠죠?
  // state 부분에서 비구조화 할당도 해주어서 코드를 더욱 간소화시켰습니다.
  [DECREMENT]: ({ number }) => ({ number: number - 1 })
}, initialState);
</code></pre>
위와 같은 모습으로 바꿔 줄 수 있다.

## combineReducers로 리듀서 합치기 : `src/store/modules/index.js`
* 여러 리듀서가 있을 때, redux의 함수 combineReducers를 이용하여 하나의 리듀서로 합쳐주 수 있다. -> 합쳐진 리듀서를 **루트 리듀서**라고 부른다.
<pre><code>
import { combineReducers } from 'redux';
import counter from './counter';

export default combineReducers({
  counter // 리듀서나 늘어나면, 여기 부분에 추가하면 된다.
});
</code></pre>


## 'store 만드는 함수' 만들기 : `src/store/configure.js`
* store를 만드는 함수 configure를 만들어서 내보내주면 된다.
<pre><code>
import { createStore } from 'redux';
import modules from './modules';

const configure = () =&gt; {
  // const store = createStore(modules);

  // 크롬 개발도구 사용하기 위해서 아래 처럼 해주면 된다.
  const devTools = window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
  const store = createStore(modules, devTools);
  return store;
}

export default configure;
</code></pre>

> 개발 편의 위해 redux-devtools라는 크롬 익스텐션 설치해보자~

## 'store 만드는 함수' 만들기 : `src/store/index.js`
* configure 함수를 사용하여 스토어를 만들고, 내보내 준다.
<pre><code>
import configure from './configure';
export default configure();
</code></pre>

## React 앱에 Redux 적용하기 : `src/Root.js`
* React 어플리케이션에 Redux를 적용할 때 -> react-redux에 들어있는 **Provider**를 사용한다.
* 프로젝트 최상위 컴포넌트인 Root 컴포넌트에 Provider와 위에서 만든 store 적용.
<pre><code>
import React from 'react';
import { Provider } from 'react-redux';
import store from './store';

import App from './components/App';

const Root = () =&gt; {
  return (
    &lt;Provider store={store}&gt;
      &lt;App /&gt;
    &lt;/Provider&gt;
  );
};

export default Root;
</code></pre>
 

## CounterContainer 컴포넌트 만들기 : `src/containers/CounterContainer.js`
* Redux와 연동된 컴포넌트인 CounterContainer 컴포넌트
* 컴포넌트를 만든 뒤 Counter를 불러온 뒤 렌더링

<pre><code>
import React, { Component } from 'react';
import Counter from 'components/Counter';
import { connect } from 'react-redux';
import * as counterActions from 'store/modules/counter';

class CounterContainer extends Component {
  handleIncrement = () => {
    this.props.increment();
  }

  handleDecrement = () => {
    this.props.decrement();
  }
  
  render() {
    const { handleIncrement, handleDecrement } = this;
    const { number } = this.props;

    return (
      &lt;Counter 
        onIncrement={handleIncrement}
        onDecrement={handleDecrement}
        number={number}
      /&gt;
    );
  }
}

// props 값으로 넣어 줄 상태를 정의해줍니다.
const mapStateToProps = (state) =&gt; ({
  number: state.counter.number
});

// props 값으로 넣어 줄 액션 함수들을 정의해줍니다
const mapDispatchToProps = (dispatch) =&gt; ({
  increment: () =&gt; dispatch(counterActions.increment()),
  decrement: () =&gt; dispatch(counterActions.decrement())
})

// 컴포넌트를 리덕스와 연동 할 떄에는 connect 를 사용합니다.
// connect() 의 결과는, 컴포넌트에 props 를 넣어주는 함수를 반환합니다.
// 반환된 함수에 우리가 만든 컴포넌트를 넣어주면 됩니다.
export default connect(mapStateToProps, mapDispatchToProps)(CounterContainer);
</code></pre>
    * 설명
        > mapStateToProps : store의 상태를 파라미터로 받아오는 함수. 컴포넌트에 상태로 넣어줄 props를 반환.
        > mapDispatchToProps : dispatch를 파라미터로 받아오는 함수. 컴포넌트에 넣어줄 액션 함수들을 반환

* mapStateToProps 함수와 mapDispathToProps 함수를 그냥 connect 내부에서 정의해도 된다.
<pre><code>
export default connect(
  (state) =&gt; ({
    number: state.counter.number
  }), 
  (dispatch) =&gt; ({
    increment: () =&gt; dispatch(counterActions.increment()),
    decrement: () =&gt; dispatch(counterActions.decrement())
  })
)(CounterContainer);
</code></pre>

* 위의 `dispatch(actionCreator())` 형식을 좀 더 간단하게 할 수도 있다.
    * redux의 bindActionCreator 함수를 사용 -> bindActionCreators의 결과물을 CounterActions라는 props로 넣어줬다.
    * 그에 따라 메소드 들도 조금씩 바꿔줘야 한다.
<pre><code>
...

class CounterContainer extends Component {
  handleIncrement = () =&gt; {
    const { CounterActions } = this.props;
    CounterActions.increment();
  }
  handleDecrement = () =&gt; {
    const { CounterActions } = this.props;
    CounterActions.decrement();
  }

...

export default connect(
  (state) =&gt; ({
    number: state.counter.number
  }), 
  (dispatch) =&gt; bindActionCreators(counterActions, dispatch)
)(CounterContainer);
</code></pre>


* 위 CounterContainer 컴포넌트를 App에서 불러와서 기존의 Counter를 대체
<pre><code>
import React, { Component } from 'react';
import CounterContainer from 'containers/CounterContainer';
import AppTemplate from './AppTemplate';
import Todos from './Todos';

class App extends Component {
  render() {
    return (
      &lt;AppTemplate
        counter={&lt;CounterContainer /&gt;}
        todos={&lt;Todos /&gt;}
      /&gt;
    );
  }
}

export default App;
</code></pre>


