> 참고 : [https://velopert.com/3533](https://velopert.com/3533)

** 해보고 있는 중**

# todo list 구현
* counter와 달리 액션 수가 더 많고, state의 구조도 조금 더 복잡
* 필요한 action 들
    * CHANGE_INPUT : 인풋 수정
    * INSERT : 새 항목 추가
    * TOGGLE : 삭제선 켜고 끄기
    * REMOVE : 제거하기
* 상태 구조
<pre><code>
{
  input: '',
  todos: [
    {
      id: 0,
      text: '걷기',
      checked: false
    },
    {
      id: 1,
      text: '코딩하기',
      checked: true
    }
  ]
}
</code></pre>

* state 를 업데이트 할 때, 기존의 객체는 건드리지 않고 새 객체를 만들어야 한다. -> 불변성 유지
* 예제
<pre><code>
let nextState = null;
// input 값을 바꾼 새 객체를 만들기
nextState = {
  ...state,
  input: '새로운 값'
};
// todos 에 항목 추가하기
nextState = {
  ...state,
  todos: state.todos.concat({
    id: 2,
    text: '새로운거',
    checked: false
  })
};
// 0번째 항목 checked 값 반전하기
const nextTodos = [...state.todos];
nextTodos[0] = {
  ...nextTodos[0],
  checked: !nextTodos.checked
};
nextState = {
  ...state,
  todos: nextTodos
}
</code></pre>

* 잘은 모르것지만, 불변성?을 유지해 가면서 state를 업데이트 하는 code 라고 하네.. -> 이런 식으로 하면 좀 귀찮음, 그리고 조금 더 많은 코드 작성해야 함 -> Immutable.js 사용하면 아래와 같이 코드가 간단해진다.

<pre><code>
let nextState = null;
// input 값을 바꾼 새 객체를 만들기
nextState = state.set('input', '새로운 값');
// todos 에 항목 추가하기
nextState = state.update('todos', todos => todos.push(Map({ id:2, text: '새로운거', checked: false })));
// 0번째 항목 checked 값 반전하기
nextState = state.updateIn(['todos', 0, 'checked'], checked => !checked);
</code></pre>

* Immutable 익숙하지 않다면 -> [Immutable](https://github.com/ara-official/ARA/wiki/front__react_immutable)

## todo.js 모듈 작성 `src/store/modules/todo.js`
<pre><code>
import { createAction } from 'redux-actions';

const CHANGE_INPUT = 'todo/CHANGE_INPUT';
const INSERT = 'todo/INSERT';
const TOGGLE = 'todo/TOGGLE';
const REMOVE = 'todo/REMOVE';

export const changeInput = createAction(CHANGE_INPUT);
export const insert = createAction(INSERT);
export const toggle = createAction(TOGGLE);
export const remove = createAction(REMOVE);
</code></pre>
* action 함수들은 참조해야 할 값들이 필요하다.
    * changeInput : 어떤 값으로 바뀌어야 할지를 알려주는 값
    * insert : 추가 할 내용이 필요
    * toggle, remove : 어떤 id를 수정해야 할지 알려줘야 함

* createAction 을 통해 만든 action 생성 함수에 파라미터를 넣어서 호출하면, 아래 처럼 자동으로 `payload`라는 이름으로 통일되어 설정된다.
<pre><code>
changeInput('새로운 값');
// { type: 'todo/CHANGE_INPUT', payload: '새로운 값' }
</code></pre>
* 여러 종류의 값을 전달해야 할 때는, 아래 처럼 객체를 넣어주면 된다.
<pre><code>
const multi = createAction('MULTI');
multi({ foo: 1, bar: 2 });
// { type: 'MULTI', payload: { foo: 1, bar: 2 } }
</code></pre>

* 코드 상에서 해당 action 함수들이 어떤 파라미터를 받는지 명시하고 싶은 경우에는? -> createAction 함수는 세 가지 파라미터를 받는다 -> 액션 이름, payloadCreator, metaCreator
* payloadCreator와 metaCreator는 payload와 meta 값을 지정해주는 함수이다. 아래를 참고~
<pre><code>
const sample = createAction('SAMPLE', (value) => value + 1, (value) => value - 1);
sample(1);
// { type: 'SAMPLE', payload: 2, meta: 0 }
</code></pre>
* payloadCreator가 생략되어 있을 때 -> action 생성함수의 파라미터가 그대로 payload 값으로 설정됨
* metaCreator가 생략되어 있을 때 -> meta 값을 따로 생성하지 않음

* 위 `src/store/modules/todo.js` 코드를 아래처럼 수정 할 수 있다.
<pre><code>
import { createAction } from 'redux-actions';

const CHANGE_INPUT = 'todo/CHANGE_INPUT';
const INSERT = 'todo/INSERT';
const TOGGLE = 'todo/TOGGLE';
const REMOVE = 'todo/REMOVE';

export const changeInput = createAction(CHANGE_INPUT, value => value);
export const insert = createAction(INSERT, text =&gt; text);
export const toggle = createAction(TOGGLE, id =&gt; id);
export const remove = createAction(REMOVE, id =&gt; id);
</code></pre>
* 위 처럼 action 생성함수를 사용하면, 어떤 값을 파라미터로 알 수 있는지 알 수 있다.
* 위의 action 생성 함수에 이어서, 아래 쪽에 리듀서를 작성해보면 아래와 같이 된다.
<pre><code>
import { createAction, handleActions } from 'redux-actions';
import { Map, List } from 'immutable';

const CHANGE_INPUT = 'todo/CHANGE_INPUT';
const INSERT = 'todo/INSERT';
const TOGGLE = 'todo/TOGGLE';
const REMOVE = 'todo/REMOVE';

export const changeInput = createAction(CHANGE_INPUT, value => value);
export const insert = createAction(INSERT, text => text);
export const toggle = createAction(TOGGLE, id => id);
export const remove = createAction(REMOVE, id => id);

let id = 0; // todo 아이템에 들어갈 고유 값 입니다

const initialState = Map({
  input: '',
  todos: List()
});

export default handleActions({
  // 한줄짜리 코드로 반환 할 수 있는 경우엔 다음과 같이 블록 { } 를 생략 할 수 있습니다.
  [CHANGE_INPUT]: (state, action) =&gt; state.set('input', action.payload),
  [INSERT]: (state, { payload: text }) =&gt; {
    // 위 코드는 action 객체를 비구조화 할당하고, payload 값을 text 라고 부르겠다는 의미입니다.
    const item = Map({ id: id++, checked: false, text }); // 하나 추가 할 때마다 id 값을 증가시킵니다.
    return state.update('todos', todos =&gt; todos.push(item));
  },
  [TOGGLE]: (state, { payload: id }) =&gt; {
    // id 값을 가진 index 를 찾아서 checked 값을 반전시킵니다
    const index = state.get('todos').findIndex(item => item.get('id') === id);
    return state.updateIn(['todos', index, 'checked'], checked => !checked);
  },
  [REMOVE]: (state, { payload: id }) =&gt; {
    // id 값을 가진 index 를 찾아서 지웁니다.
    const index = state.get('todos').findIndex(item => item.get('id') === id);
    return state.deleteIn(['todos', index]);
  }
}, initialState);
</code></pre>

* 
