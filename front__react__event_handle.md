> 출처 : [이벤트 제어하기 - React](https://reactjs-kr.firebaseapp.com/docs/handling-events.html)

### e.preventDefault();
* event handler 시작 부분에 꼭 넣어줘야 한다.
* 안그러면........ 시작 화면 만 보이게 되는 악몽이..

### <button onClick={(e) => this.deleteRow(id, e)}>Delete Row</button>

### 이벤트 핸들러에 인수 전달하기 예제
> 작성할 예정