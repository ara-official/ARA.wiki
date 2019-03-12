> 정리 및 학습 글 입니다. (출처 : https://velopert.com/3528)

### Redux 왜 쓸까?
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
