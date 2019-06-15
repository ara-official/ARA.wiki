> page 요약 : 크롬 익스텐션 개발을 위해 `react + boilerplate` 를 이용하는 방법을 살펴본다.

> [크롬 익스텐션 개발 + 리액트 적용하기](https://www.letmecompile.com/chrome-extension-with-react/)

> [react boilerplate official](https://www.reactboilerplate.com/)

# 크롬 익스텐션 개발 = `리액트 + 보일러플레이트` 활용
### 1. chrome extension?
* 크롬 익스텐션은 모두 자스로 되어 있다.
* 개발이 어렵진 않지만, 구글에서 익스텐션을 통한 보안 이슈 생기는 것 막기 위해 익스텐션의 자스가 실행되는 컨텍스트(context)를 세분화 시켜두었다. 
    * 때문에, 세분화된 컨텍스트가 각각 어떤 작업을 수행하는지 좀 잘 알아야 할 듯하다. 
        * ex) 스크립트 컨텍스트 간 통신 방법

### 2. boiler plate? : Quick setup for new performance oriented, offline–first React.js applications

# 시작
### 1. react boiler plate 시작
* 각 스크립트들이 잘 동작토록 미리 설정된 보일러 플레이트 프로젝트 사용할 예정
    * 크롬 익스텐션에서 사용하는 세부 API 및 manifest 는 `구글 문서` 나 기타 `sample project` 참고 해야 함.

