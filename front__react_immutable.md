> 출처 : [리액트의 불변함, 그리고 컴포넌트에서 Immutable.js 사용하기](https://velopert.com/3486)

* React에서는 불변함(Immutability)을 지키며 state 관리를 편하게 할 수 있는 Immutable.js 라는 라이브러리가 있다.

# 서론
* React 컴포넌트의 state를 변경하려면 무조건 setState를 통해서 업데이트 해야한다.
* 업데이트 하는 과정에서 기존의 객체 값을 직접적으로 수정하면 절대 안된다!!.
* setState를 통해 state를 변경하지 않으면 -> 리렌더링 되지 않음

## 새로운 객체를 만들어서 state 를 update
* 아래와 같은 state 가 있다고 했을 때..
<pre><code>
state = {
  users: [
    { 
      id: 1, 
      username: 'velopert', 
      email: 'public.velopert@gmail.com' 
    },
    { 
      id: 2, 
      username: 'lopert', 
      email: 'lopert@gmail.com' 
    }
  ]
}
</code></pre>
* 아래와 같이 state 객체를 새로 만들어서 state를 update 해줘야 한다.
<pre><code>
const { users } = this.state;
const nextUsers = [ ...users ]; // users 배열을 복사하고
nextUsers[1] = {
  ...users[index], // 기존의 객체 내용을 복사하고
  email: 'new_lopert@gmail.com' // 덮어 씌우고
};
// 이렇게 기존의 users 는 건들이지 않고
// 새로운 배열/객체를 만들어 setState
this.setState({
  users: nextUsers
});
</code></pre>

## 불변함(Immutability)을 유지하지 않으면 왜 컴포넌트 최적화가 안되는가?
