> 출처 : [리액트의 불변함, 그리고 컴포넌트에서 Immutable.js 사용하기](https://velopert.com/3486)

* React에서는 불변함(Immutability)을 지키며 state 관리를 편하게 할 수 있는 Immutable.js 라는 라이브러리가 있다.

# 서론
* React 컴포넌트의 state를 변경하려면 무조건 setState를 통해서 업데이트 해야한다.
* 업데이트 하는 과정에서 기존의 객체 값을 직접적으로 수정하면 절대 안된다!!.

> 아직 안읽음 추후 읽고 작성