> 정리 및 학습 글 입니다. (출처 : https://velopert.com/3528)

# Redux 왜 쓸까?
* react app 만들 때, 보통 하나의 루트 컴포넌트(App.js)에서 상태를 관리한다.
* react project에서는 대부분의 작업을 할 때 루트 컴포넌트가 중간자 역할을 한다.
> 즉, component 끼리 직접 소통?을 하지 않는다. 그럴 경우 코드가 굉장히 많이 꼬여버린다. <br>
> <img src="https://i.imgur.com/nnYKPBo.png" width="80%"/>

* App 컴포넌트를 거쳐서 건너건너 필요한 값을 업데이트 하고, 리렌더링 하는 방식으로 프로젝트가 개발된다.
* 그러나, 이런 부모 컴포넌트에서 모든걸 관리하고 아래로 내려주는 구조는
    * 매우 직관적이다.
    * 관리하는 것도 꽤 편하다.
* 라는 장점이 있지만, 문제는 앱의 규모가 커졌을 때이다.
    * 보여지는 컴포넌트 개수가 늘어남 -> 다루는 데이터 늘어남 -> 그 데이터를 업데이트하는 함수들도 늘어남 -> 유지보수 힘들어짐
> G component를 수정해야 할 경우 <br>
> <img src="https://i.imgur.com/nWgg01Z.png" width="60%"/>

* 만약, 위와 같은 구조에서 A component 의 변수를 value에서 anotherValue로 고치게 된다면...
* A, E, G component에서 똑같은 수정을 3번 해줘야 한다.

### redux를 쓰면, state 관리는 compoent 밖에서 한다!!!
* state 값을 component에 종속시키지 않고 밖에서 관리할 수 있게 된다.
* B에서 일어나는 변화가 G에 반영된다고 가정

|#|그림|설명|
|:-|:-:|:-|
|1 |스토어 설정<br/><img src="https://i.imgur.com/c6A4cHg.png"/>| 1. Redux를 project에 적용하게되면 **스토어**라는게 생긴다.<br/> 2. **스토어**안에는 project의 state에 관한 데이터들이 담겨있다.|
|2 |컴포넌트의 스토어 구독<br/><img src="https://i.imgur.com/uROrrOc.png"/>| 1. G component는 스토어를 구독한다.<br/> 2. 구독하는 과정에서, 특정 함수가 스토어에게 전달된다.<br/> 3. 나중에 스토어의 state 값이 변경될 경우 전달 받았던 함수를 호출해 준다.|
|3 |스토어에 상태 변경하라고 알려주기<br/><img src="https://i.imgur.com/1e4ltmz.png"/>| 1. B component에 이벤트가 발생해 state를 변화할 일이 생겼다.<br/> 2. dispatch라는 함수를 통해 action을 스토어한테 던져준다.<br/> 3. action은 state에 변화를 일으킬 때 참조할 수 있는 **객체**다.<br/> 4. action 객체는 필수적으로 **type**이라는 값을 가지고 있어야 한다.<br/> 5. 예를 들어 <code>{ type: 'INCREMENT' }</code> 라는 객체를 전달받게 되면, Redux 스토어는 아~상태에 값을 더해야 하는구나~하고 action을 참조하게 된다.<br/> 6. 추가적으로, 상태값에 2를 더해야 한다면, <code>{ type: 'INCREMENT', diff: 2 }</code> 와 같은 객체를 만들게 된다. 그러면, 나중에 이 diff 값을 참고해 기존 값에 2를 더하게 된다.<br/> 7. type 을 제외한 값은 선택적(<code>{optional}</code>) 인 값이다|
|4 |리듀서를 통하여 상태를 변화시키기<br/><img src="https://i.imgur.com/vasxqlQ.png"/>| 1. action 객체를 받으면 전달 받은 action의 type에 따라 어떻게 상태를 업데이트 해야 할지 정의를 해줘야 한다.<br/> 2. 이러한 업데이트 로직을 정의하는 함수를 **리듀서**라고 부른다.<br/> 3. 이 함수는 우리가 나중에 직접 구현하게 된다.<br/> 4. 예를 들어 type이 INCREMENT라는 action이 들어오면 숫자를 더해주고, DECREMENT라는 action이 들어오면 숫자를 감소시키는 그런 작업을 여기서 하면 된다.<br/> 5. 리듀서 함수는 두 가지의 파라미터를 받는다(** 1. state: 현재 상태, 2. action: 액션 객체**)<br/> 6. 그리고, 이 두 가지 파라미터를 참조하여, 새로운 상태 객체를 만들어서 이를 반환한다.|
|5 |상태가 변화가 생기면, 구독하고 있던 컴포넌트에게 알림<br/><img src="https://i.imgur.com/FkqTNhu.png"/>| 1. state에 변화가 생기면, 이전에 component가 스토어한테 구독할 때 전달해줬었던 함수 listener가 호출된다.<br/> 2. 이를 통하여 component는 새로운 state를 받게되고, 이에 따라 component는 rerendering을 하게 된다.|

### 정리
* 기존에는 부모에서 자식의 자식의 자식까지 state가 흘렀었다.
* Redux를 사용하면 스토어를 이용해 state를 component 구조 밖에 두고, 스토어를 중간자로 두고 state를 업데이트 하거나, 새로운 state를 전달 받는다.
* 따라서, 여러 component를 거쳐서 state를 받아올 필요 없이 아무리 깊숙한 component에 있다 하더라도 직속 부모에게서 받아오는 것처럼 원하는 state를 골라서 props를 편리하게 받아올 수 있다.


# React 없이 쓰는 Redux
* 아직 안 읽었다.
