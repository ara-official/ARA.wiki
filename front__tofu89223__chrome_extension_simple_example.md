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

# 그냥 code 를 보는게 좋겠다.
> `private/sms/simple-chrome-extension` 를 참고