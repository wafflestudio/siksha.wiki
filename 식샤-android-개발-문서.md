## android sdk version
* min sdk : api 14(android ics, 4.0)
* target sdk : api 23(android marshmallow, 6.0)


## 프로젝트 디렉토리(com/wafflestudio/siksha)
* dialog : 간단한 안내(다운로드 실패 or 완료, 식샤 위젯을 아시나요? 등)와 확인/취소(다시 다운로드를 하시겠습니까?) 등을 할 수 있는 dialog들을 모아놓은 디렉토리입니다. 
* form : 서버로부터 내려 받은 json을 Gson으로 deserialize할 때 필요한 json 구조에 대한 클래스들을 모아놓은 디렉토리입니다. google gson의 documentation을 참고하시고, 서버에서 내려받는 실제 json과 클래스 내용을 비교하시면 구조 파악이 쉬울거에요.
* page : 즐겨찾기, 식단, 설정 탭의 각 페이지와 즐겨찾기 & 식단 탭의 세부 페이지인 아침, 점심, 저녁 페이지에 관련된 component(fragment, recyclerview, recyclerview adapter 등)들을 모아놓은 디렉토리입니다.
* service : alarm(예정된 시간에 식단 자동 다운로드), boot(기기 부팅 시 식단 다운로드 알람 재 등록), download(식단, 식당 정보, 버전 정보 등의 다운로드를 위한 서버와의 통신)를 위한 클래스들을 모아놓은 디렉토리입니다. 
* util : animation, date, network, shared preferences, unit converting(ex : dp to px), android local file loading 등 각종 유틸리티 기능을 하는 클래스들을 모아놓은 디렉토리입니다.
* widget : 식샤 위젯에 관련된 코드만을 모아놓은 디렉토리입니다. 위젯 개발은 http://android-kr.tistory.com/46을 참고하시면 많은 도움이 됩니다.
* 이 밖에도 여러 activity, google analytics를 위한 코드 등이 있습니다.


## 프로젝트 액티비티 구성
### MainActivity
* 식샤의 거의 모든 활동은 이 activity에서 이루어지며, 프로젝트 내에서 가장 규모가 큰 activity입니다.
* 상단의 tab bar와 하단의 viewpager로 구성되며, tab 하나당 viewpager의 한 페이지가 배정되는 방식입니다. 또한, 이 viewpager는 나중에 설명드릴 viewpager 중첩 때문에 좌우 슬라이드가 disable 되어있습니다. 상단의 tab 클릭을 통해서만 viewpager의 paging이 가능합니다.
* viewpager의 각 페이지는 fragment 기반이며, BookmarkFragment(즐겨찾기), MenuFragment(식단), SettingsFramgent(설정)의 세 fragment가 있습니다.
* BookmarkFragment는 하나의 fragment 내부에 아침, 점심, 저녁 식단의 세 페이지를 또 표현하기 위해 viewpager을 두었으며, 아침 & 점심 & 저녁 식단의 세 페이지도 각각 fragment 기반입니다.
* 아침, 점심, 저녁 식단의 viewpager는 좌우 슬라이드가 가능하며, 이 좌우 슬라이드를 가능하게 하기 위해 각 tab들의 viewpager의 좌우 슬라이드를 disable한 것입니다. (disable 하지 않으면, viewpager끼리 좌우 슬라이드 이벤트가 충돌날 수 있으니까요.)
* MenuFragment도 BookmarkFragment와 구조가 같습니다. 결론적으로 즐겨찾기와 식단 탭은 중첩된 fragment 구조를 갖게 됩니다.
* 식당들은 recyclerview로 보여지고, 식당의 식단들도 recyclerview로 보여집니다. 따라서, 식단들을 표현하는 데에도 중첩된 recyclerview 구조를 가집니다. (recyclerview의 한 item(식당) 안에 recyclerview(식단 목록)가 들어있는 구조)
* NestedLinearLayoutManager.java라는 코드가 있을텐데, 이는 중첩된 recyclerview에서 생기는 android recyclerview의 미완점을 보완하기 위한 코드입니다. 'android nested recycler view wrap_content'라는 키워드로 검색해보시면 이와 비슷한 코드를 발견하실 수 있습니다.
* SettingsFragment는 viewpager는 없고, 설정 옵션들의 목록을 보여주기 위해 recyclerview를 이용했습니다.

### AppVersionActivity
* 설정 탭에서 버전 정보를 클릭했을 때 나오는 activity입니다.
* 현재 앱 버전을 보여주고, 최신 버전이 아니면 구글 플레이 스토어로 곧장 접속할 수 있는 링크를 제공합니다. 간단한 LinearLayout & RelativeLayout만으로 구성되는 activity입니다.

### DeveloperActivity
* 설정 탭에서 만든 사람들을 클릭했을 때 나오는 activity입니다.
* 현재는 와플스튜디오 로고만 박혀있는데, 추후에 와플스튜디오 홈페이지가 다시 열리면 로고에 홈페이지로 갈 수 있는 링크를 삽입했으면 좋겠습니다. 

### LicenseActivity
* 식샤 안드로이드 버전에서 사용하고 있는 오픈소스 라이브러리에 대한 license 전문들을 적어놓은 activity입니다.
* license 목록들은 recyclerview를 이용했고, 각 licenses는 cardview로 깔끔하게 출력될 수 있도록 했습니다.

### SequenceActivity
* 설정 탭에서 식당 순서 변경을 눌렀을 때 나오는 activity입니다.
* 식당 목록의 출력을 위한 recyclerview와 저장/확인 버튼인 floating action button으로 구성되었습니다.
  

## res(리소스 디렉토리)
### layout
* 현재 layout, layout-sw320dp, layout-sw360dp, layout-sw360dp-v21, layout-sw480dp로 나뉘어져 있습니다.
* layout은 sw(smallest width)에 따라 분리했습니다.
* 각 레이아웃 폴더는 android developer guide의 디렉토리 명명법에 따른 이름을 갖습니다.
* layout-sw320dp는 800px * 480px, hdpi의 해상도를 갖는 기기에 최적화하기 위한 레이아웃 폴더입니다. 대표적으로는 갤럭시 S2가 이에 해당합니다.
* layout-sw360dp는 1280px * 720px, xhdpi의 해상도를 갖는 기기와 1920px * 1080px, xxhdpi의 해상도를 갖는 기기에 최적화하기 위한 레이아웃 폴더입니다. 대표적으로는 갤럭시 S3(xhdpi), 갤럭시 노트2(xhdpi), 갤럭시 S4 ~ S5(xxhdpi), 갤럭시 노트3(xxhdpi)가 이에 해당됩니다. 
* layout-sw360dp-v21은 layout-sw360dp와 화면 픽셀 수, 해상도는 동일하나 안드로이드 버전이 api 21(롤리팝) 이상인 경우를 분리해내어 최적화하기 위한 레이아웃 폴더입니다. 개발 초기부터 이 레이아웃 폴더를 따로 분리한 것은 아니고, 개발 중에 안드로이드 버전이 롤리팝 이상이면 sw360dp의 레이아웃을 이용하지 않는 현상을 발견하고나서 분리했습니다.
* layout-sw480dp는 2560px * 1440px, xxhdpi의 해상도를 갖는 기기에 최적화하기 위한 레이아웃 폴더입니다. 대표적으로는 갤럭시 노트4가 이에 해당됩니다.
* 일반 layout 폴더는 따로 화면 픽셀 수, 해상도에 따라 레이아웃을 구분할 필요가 없는 레이아웃들을 모아놓은 폴더입니다.

### drawable
* 현재 drawable과 drawable-xhdpi로 나뉘어져 있습니다.
* layout에 비해 기기별 분리가 덜 되어있는데, 앞으로는 layout처럼 화면 픽셀 수, 해상도에 따라 drawable들을 분리해서 적용했으면 좋겠습니다.
* 또한, 이미 이용하고 있는 drawable들의 사이즈가 적당한지 다시 확인해서 이용했으면 좋겠습니다.


## 서버 통신
* primary 서버는 와플스튜디오 linode 서버입니다. 서버 계정 정보가 기재된 파일은 와플스튜디오 드랍박스 공유 폴더에 저장해 둘 예정이니, 참고해주세요.
* primary 서버에 문제가 생길 것을 대비해 secondary 서버를 두었습니다. 앱은 primary 서버에 먼저 요청을 넣은 뒤, 서버의 응답이 올바르지 않으면 secondary 서버에 요청을 넣습니다.
* secondary 서버는 현재 이전 개발자의 개인 서버를 이용하고 있습니다. 이후에 맡을 개발팀이 새로운 secondary 서버를 찾아 이용했으면 좋겠습니다. 개인 서버 마련이 힘들다면, 와플 dev 서버를 이용해도 괜찮을 것 같습니다.
* 서버 운영에 대한 정보는 [https://github.com/wafflestudio/siksha-server/wiki](https://github.com/wafflestudio/siksha-server/wiki)에 기재되어 있습니다.


## Google Analytics 계정
현재는 이전 개발자의 개인 계정에 연결되어 있습니다. 이후에 맡을 개발팀이 식샤 공식 GA 계정을 생성해서 새롭게 계정을 새로 붙히시는 것을 추천합니다.


## 카카오 api 계정
식샤 안드로이드 버전에는 식단을 카카오톡으로 전송하는 기능이 있습니다. 이 기능을 쓰려면 카카오 api에 앱을 등록해야합니다.
이것도 마찬가지로 현재는 이전 개발자의 개인 계정에 연결되어 있습니다. 이후에 맡을 개발팀이 식샤 카카오 developer 계정을 만들어서 새롭게 앱을 등록하고, 앱 내에 새로운 카카오 api key를 삽입하면 좋겠습니다.


## keystore for release
와플스튜디오 드랍박스의 안드로이드 Sign key 폴더에 있는 .jks 파일을 이용하셔서 release용 apk를 생성하면 됩니다.
 

## 앞으로 해야할 일
* 외국인 학생들을 위한 영문 제공 기능
* 새로운 secondary 서버를 마련하여, 그 서버의 식단 api 주소를 앱 내에 삽입
* Google Analytics 계정, 카카오 api 계정 새로 만들고 앱 내에 api 이용 정보 갱신
* 새로운 개발팀은 와플스튜디오 임원진에 문의하여, 와플스튜디오 구글 play 개발자 계정 접근 권한 얻기


## 식샤 안드로이드 v1.0.0 ~ v2.0.1 개발팀
* [Gyu Kang](https://github.com/kanggyu94)
* [Gyeong In Yu](https://github.com/gyeongin)
* [Seong Man Hwang](https://github.com/tjdaks0525) 