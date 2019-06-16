> page 요약 : 크롬 익스텐션 개발을 위해 `react + boilerplate` 를 이용하는 방법을 살펴본다.

> [크롬 익스텐션 개발 + 리액트 적용하기](https://www.letmecompile.com/chrome-extension-with-react/)

> [react boilerplate official](https://www.reactboilerplate.com/)

# 크롬 익스텐션 개발에 앞서서 따라해볼 강좌
* [웹페이지에서 공부한 단어의 수를 세기 (크롬 확장 기능 만들기) - 생활코딩](https://opentutorials.org/module/2503/14051)

### 1. 내가 필요한 간단한 프로그램을 만들어 보자
### 2. [글자수 counting](https://youtu.be/dXYn6EFfXe4)
* 강의 보며 똑같은 프로그램 따라 만들어 보자
* `document.querySelector('body').remove();`
    * body tag 제거!!
    * console 창 켜서 수행 해보자
* body tag 에 있는 모든 text 를 가져와서, 그 결과를 bodyText 라는 변수에 담는다.
    * `var bodyText = document.querySelector('body').innerText;`
* 쪼갬
    * `bodyText.split(' ')`
* 쪼갠 뒤, 단어 갯수 counting
    * `bodyText.split(' ').length;`
* 쪼갠 뒤, 단어 갯수 counting 후, bodyNum 이라는 변수에 담는다.
    * `var bodyNum = bodyText.split(' ').length;`
* bodyText 에 `the` 가 몇 개 있는지 확인
    * `bodyText.match('the');` 라고 하면... 안된다고
    * `bodyText.match(new RegExp('\\bthe\\b', 'gi'));`
        * g : bodyText 전체에서 the 를 뒤져봄
        * i : 대소문자 구분 x

### 3. 프로그램 vs. 경제성
* 프로그램 기능 추가 시, 기존 프로그램이 복잡해진다면..?
    * 기존 프로그램 사용 시간 vs. 프로그래밍 개선 후 사용하는데 소요되는 시간
    * `시간` vs. `경제성`
### 4. [크롬 확장 프로그램 작성](https://youtu.be/my0OYwpscZY)
> ***생코 유튭 영상은 옛날 거(2016년?)라서, 아래 링크를 따라 해보는게 더 좋을 듯 하다.***

### 5. [크롬 확장 시작해보기](https://developer.chrome.com/extensions/getstarted)
> 검색창에 `google chrome extension getting started` 를 검색

1. 작업 폴더 생성
    * `$ mkdir sms-chrome-extension-sample`
    * `$ cd sms-chrome-extension-sample`
2. manifest.json 파일 작성
    * `$ touch manifest.json`   
    * 위 [크롬 확장 시작해보기](https://developer.chrome.com/extensions/getstarted) 에서 manifest 설정 긁어와서 `manifest.json` 에 복사
<pre><code>
  {
    "name": "Getting Started Example",
    "version": "1.0",
    "description": "Build an Extension!",
    "manifest_version": 2
  }
</code></pre>

3. `구글 크롬 상단의 ... 클릭 -> 도구 더보기 -> 확장 프로그램`
    * `압축해제된 확장 프로그램을 로드합니다.` 라는 버튼 클릭
    * `sms-chrome-extension-sample` 폴더 선택
4. 


* [thenounproject](https://thenounproject.com/)
    * icon 제공 사이트


# 크롬 익스텐션 개발 = `리액트 + 보일러플레이트` 활용
### 1. chrome extension?
* 크롬 익스텐션은 모두 자스로 되어 있다.
* 개발이 어렵진 않지만, 구글에서 익스텐션을 통한 보안 이슈 생기는 것 막기 위해 익스텐션의 자스가 실행되는 컨텍스트(context)를 세분화 시켜두었다. 
    * 때문에, 세분화된 컨텍스트가 각각 어떤 작업을 수행하는지 좀 잘 알아야 할 듯하다. 
        * ex) 스크립트 컨텍스트 간 통신 방법

### 2. boiler plate? : Quick setup for new performance oriented, offline–first React.js applications

### react boiler plate 시작
* [샘플 프로젝트 github - Webpack3, React 15, page context에 script inject 불가](https://github.com/jhen0409/react-chrome-extension-boilerplate)
* [샘플 프로젝트 github - Webpack4, React 16 으로 업데이트 됨, page context에 script inject 지원토록 개발환경 변경된 버전](https://github.com/yjiq150/react-chrome-extension-boilerplate)

* 각 스크립트들이 잘 동작토록 미리 설정된 보일러 플레이트 프로젝트 사용할 예정
    * 크롬 익스텐션에서 사용하는 세부 API 및 manifest 는 `구글 문서` 나 기타 `sample project` 참고 해야 함.



# 스크립트의 컨텍스트
* 크롬 익스텐션과 그와 관련된 스크립트가 실행되는 컨텍스트에 따라서 page, background, content, injected script 4가지로 구분을 할 수 있다.
### 1. `Page script`
* 크롬 익스텐션 문서에서 사용하는 정식 명칭은 아니지만 아래 설명할 다른 script들의 구분을 위해 현재 열려있는 페이지에서 실행되고 있는 일반적인 스크립트를 page script라고 지칭
* page script는 `현재 open된 페이지 자체의 script`이고, 크롬 익스텐션에 포함되는 script가 아니다.
* 크롬 익스텐션에 포함된 script를 이용해서 page script와 상호작용 (page script 내부의 변수를 액세스하거나, 메서드를 호출하는 등) 을 하려면 익스텐션에 포함된 script를 page context로 inject해서 사용해야 한다 (아래쪽에 설명된 injected script 참고)

### 2. [`Background script`](https://developer.chrome.com/extensions/background_pages)
* 크롬 어플리케이션의 background에서 실행되는 스크립트
* 페이지이동, 탭 열기/닫기, 북마크 추가/삭제 등 의 이벤트를 모니터링 할 수 있음
* `chrome.*` 모든 API에 접근 가능
* 크롬에서 제공하는 어플리케이션 레벨 API에 접근 할 수 있는 권한이 가장 막강
    * 반대로 유저가 보고있는 페이지 레벨에 대해서는 직접적으로 접근이 제한되어있다
        * 때문에 다른 영역의 script들과 통신하기 위해서는 Message passing 방식을 사용하여 간접적으로 접근하는 것만 가능하다.
            * Message passing 방식을 사용시 모든 메시지 포트가 닫힐 때 까지는 unload되지 않는다.
* Debugging 방법
    * [chrome://extensions](chrome://extensions) 를 열어서 load된 개발중인 익스텐션을 보면 “Inspect views background.html” 이라는 메뉴가 있다.
        * persistent: false 로 manifest에 설정된 경우 idle 상태로 빠지게되면 더이상 디버깅이 불가능해지므로 개발중에는 persistent: true로 설정 해 두는 것이 편리하다.

### 3. [`Content Script`](https://developer.chrome.com/extensions/content_scripts)
* 현재 사용자가 보고있는 페이지의 컨텍스트에서 실행되는 스크립트
    * 현재 페이지의 DOM을 읽어와서 조작이 가능
        * 하지만 현재 페이지의 DOM만을 공유할 뿐 실제 page script와는 완전히 isolated된 상태로 실행된다.
            * 즉, `page script`에서 로드된 된 라이브러리, 변수, 함수 등에 접근하는것이 불가능하다.
* `chrome.runtime.*` API에 접근 가능
* 앞서 설명했듯이, 다른 컨텍스트의 script들과는 직접적인 접근이 막혀있기때문에 메시지 패싱 방식을 통해 통신을 해야한다.
    * 케이스별로 조금씩 API가 다르지만 원리는 동일하다.
        * `background script`와 정보 교환
            * `chrome.runtime.onMessage`
            * `chrome.runtime.sendMessage`
        * `page script`와 정보 교환
            * `window.postMessage`
            * `var port = chrome.runtime.connect(); port.postMessage`
* 익스텐션 내부의 파일을 로드할 경우 다음 API 를 통해서 액세스 가능
    * `chrome.runtime.getURL(path)`




