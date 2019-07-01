# 20190630 새벽
- [ ] chrome extension 상에, 인터넷 속도 긁어와서 띄워 보려고 하는데...
    - [ ] [front-end web crawler 찾기](https://zero-gravity.tistory.com/219)
    - [ ] javascript window 객체
    - [ ] javascript document 객체

# 20190630 오후
- [ ] [chrome extension] guide(https://developer.chrome.com/extensions)
### 확장기능(extensions) 이란?
> Extensions are small software programs that customize the browsing experience. They enable users to tailor Chrome functionality and behavior to individual needs or preferences. They are built on web technologies such as HTML, JavaScript, and CSS.

* 확장기능(extension)은 Chrome browser 를 customize 하는 small software 이다.
* 확장기능은 개인의 필요나 선호에 맞춰 Chrome 기능 및 행동을 재단?(tailor) 하는 것을 가능토록 한다.
* 확장기능은 웹 기술(HTML, JavaScript 및 CSS)로 만들어 진다.

> An extension must fulfill a [single purpose](https://developer.chrome.com/extensions/single_purpose) that is narrowly defined and easy to understand. A single extension can include multiple components and a range of functionality, as long as everything contributes towards a common purpose.

* 확장기능은 간단 명료한? 단일 목적(single purpose)을 충족 시켜야만 한다.
* 단일 확장기능은 목적(common purpose)에 맞는 한, 여러 컴포넌트 및 다양한? 기능을 포함할 수 있다.

> User interfaces should be minimal and have intent. They can range from a simple icon, such as the Google Mail Checker extension shown on the right, to overriding an entire page.
> <img src="https://developer.chrome.com/static/images/index/gmail-small.png"/>

* UI 는 minimal 하며 의도(intent) 가 있어야 한다.
* ...

> Extension files are zipped into a single .crx package that the user downloads and installs. This means extensions do not depend on content from the web, unlike ordinary web apps.

* Extension file 은 사용자가 다운로드 하고 설치 할 수 있는, 1개의 .crx 패키지로 압축된다.
* 이는 확장기능이 웹이나 기존 웹앱에 의존되지 않음을 의미한다.

> Extensions are distributed through the Chrome Developer Dashboard and published to the Chrome Web Store. For more information, see the [store developer documentation](http://code.google.com/chrome/webstore).

* 확장기능은 크롬 개발자 데쉬보드 에 배포되고, 크롬 웹 스토어에 출시 된다.
* 더 많은 정보는 store developer documentation 를 참고.

### Hello Extensions
> Take a small step into extensions with this quick Hello Extensions example. Start by creating a new directory to store the extension's files, or download them from the sample page.

* 확장기능 파일을 저장하기 위한 새로운 디렉토리를 생성하고, sample page 를 다운받자.

> Next, add a file called manifest.json and include the following code:

* 아래와 같은 manifest.json 파일을 추가해야 한다.

<pre><code>
  {
    "name": "Hello Extensions",
    "description" : "Base Level Extension",
    "version": "1.0",
    "manifest_version": 2
  }
</code></pre>

> Every extension requires a manifest, though most extensions will not do much with just the manifest. For this quick start, the extension has a popup file and icon declared under the [browser_action](https://developer.chrome.com/browserAction)
 field:

* 모든 확장기능은 manifest 가 필요하다. (대부분의 확장기능은 딸랑 manifest 정도만 있으면 됨)
* 빨리 시작해보기 위해, popup 파일이랑 icon 정도만 `browser_action` 필드에 적어주자

<pre><code>  
  {
    "name": "Hello Extensions",
    "description" : "Base Level Extension",
    "version": "1.0",
    "manifest_version": 2,
    <b>"browser_action": {
      "default_popup": "hello.html",
      "default_icon": "hello_extensions.png"
    }</b>
  }
</code></pre>

> Download [hello_extensions.png](https://developer.chrome.com/static/images/index/hello_extensions.png) here and then create a file titled `hello.html`:

* ...

<pre><code>
  &lt;html>
    &lt;body>
      &lt;h1>Hello Extensions&lt;/h1>
    &lt;/body>
  &lt;/html>
</code></pre>

> The extension now displays `hello.html` when the icon is clicked. The next step is to include a command in the manifest.json that enables a keyboard shortcut. This step is fun, but not necessary:

* 이후에, 확장기능 만든 다음에, icon 클릭하면 `hello.html` 이 뜰 것임.
* 아래는 `단축키` 추가 하는 것 설명 임.

<pre><code>
  {
    "name": "Hello Extensions",
    "description" : "Base Level Extension",
    "version": "1.0",
    "manifest_version": 2,
    "browser_action": {
      "default_popup": "hello.html",
      "default_icon": "hello_extensions.png"
    },
    <b>"commands": {
      "_execute_browser_action": {
        "suggested_key": {
          "default": "Ctrl+Shift+F",
          "mac": "MacCtrl+Shift+F"
        },
        "description": "Opens hello.html"
      }
    }</b>
  
  }
</code></pre>

> The last step is to install the extension on your local machine.

* 마지막 단계, local 에 크롬 확장기능 설치하기.

> Navigate to `chrome://extensions` in your browser. You can also access this page by clicking on the Chrome menu on the top right side of the Omnibox, hovering over ***More Tools*** and selecting ***Extensions***.
Check the box next to Developer Mode.
Click Load Unpacked Extension and select the directory for your "Hello Extensions" extension.
Congratulations! You can now use your popup-based extension by clicking the hello_world.png icon or by pressing Ctrl+Shift+F on your keyboard.

* 검색창에 `chrome://extensions` 입력. 
* 그런 다음 우측 상단, 계발자 모드 활성화 시키고, `압축해제된 활성 프로그램을 로드합니다.` 클릭.
* 위에서 추가한 디렉터리를 선택 하고, 불러온다.
* 그러면 우측 상단에 icon 이 추가 될 것임.


### -크롬 확장기능 써보기 끝-

# 20190702(화)

### [Add Instruction](https://developer.chrome.com/extensions/getstarted)

> Although the extension has been installed, it has no instruction. Introduce a [background script](https://developer.chrome.com/background_pages.html) by creating a file titled `background.js`, or downloading it [here](https://developer.chrome.com/extensions/examples/tutorials/get_started/background.js), and placing it inside the extension directory.

* 확장기능은 설치 됐지만, instruction 이 없다.
    * instruction ?
* background.js 를 다운받아서, 확장기능 디렉토리에 넣자.

> Background scripts, and many other important components, must be registered in the manifest. Registering a background script in the manifest tells the extension which file to reference, and how that file should behave.

* Background scripts 등과 같은 중요 컴포넌트는, manifest 에 추가되어야 한다.
* 쉽게 말해서, manifest 에 컴포넌트 등록해야 확장기능이 어떤 파일을 참조할지 인지한다.

<pre><code>
  {
    "name": "Getting Started Example",
    "version": "1.0",
    "description": "Build an Extension!",
    <b>"background": {
      "scripts": ["background.js"],
      "persistent": false
    },</b>
    "manifest_version": 2
  }
</code></pre>

> The extension is now aware that it includes a non-persistent background script and will scan the registered file for important events it needs to listen for.

* 이제 확장기능은 non-persistent background script를 인지하고, listen 이 필요한 중요 이벤트를 위해 등록된 파일을 스캔할 수 있다.
    * 뭔말?

> This extension will need information from a persistent variable as soon as its installed. Start by including a listening event for [runtime.onInstalled](https://developer.chrome.com/runtime#event-onInstalled) in the background script. Inside the onInstalled listener, the extension will set a value using the [storage](https://developer.chrome.com/storage) API. This will allow multiple extension components to access that value and update it.

* 이 확장기능은 설치?되자마자 persistent variable 정보를 필요로 하게 된다.
* 이를 위해, background script 내의 `runtime.onInstalled` 를 위한 listening event를 포함하며 시작한다.
* `onInstalled` 리스너 내에, 확장기능이 storage API 를 이용해 값을 설정할 것이다.
* 이것은, multiple 확장기능 컴포넌트가 값 접근 및 값 갱신 하는 것을 허용할 수 있다.

<pre><code>
  chrome.runtime.onInstalled.addListener(function() {
    chrome.storage.sync.set({color: '#3aa757'}, function() {
      console.log("The color is green.");
    });
  });
</code></pre>

> Most APIs, including the [storage](https://developer.chrome.com/storage) API, must be registered under the `"permissions"` field in the manifest for the extension to use them.

<pre><code>
  {
    "name": "Getting Started Example",
    "version": "1.0",
    "description": "Build an Extension!",
    <b>"permissions": ["storage"],</b>
    "background": {
      "scripts": ["background.js"],
      "persistent": false
    },
    "manifest_version": 2
  }
</code></pre>

* `storage` API 를 포함하는 대부분의 API는 사용되기 위해서 반드시 확장기능 manifest 내의 `permissions` 필드에 등록되야 한다.


