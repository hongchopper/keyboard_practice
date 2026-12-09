# 하루한장 성경 필사

https://ttobak-bible.web.app/

성경 66권 1,189장을 한 장씩 따라 치는 타자 연습 사이트입니다.

- 장 전체가 흐리게 깔리고, 치는 글자가 그 위에 덧입혀집니다. 틀린 글자는 빨간색으로 표시되고, 누르면 그 자리만 고칠 수 있습니다(타임 챌린지 제외).
- 위쪽 메뉴로 필사, 챌린지, 책갈피, 내 기록 페이지를 오갑니다. 내 기록에는 매일 쓴 기록(지금 연속, 최고 연속, 한 해의 잔디. 칸에 마우스를 올리면 그날 쓴 말씀이 나옴. 칸 색은 하루에 쓴 절 수로 6단계(1~9, 10~19, 20~29, 30~59, 60~99, 100절 이상). 날마다 쓴 절 수는 verses, 끝까지 쓴 장 수는 days에 저장)과 완료한 챌린지가 나옵니다. 챌린지 페이지에서 하나를 고르면 기간과 범위를 보여 주고, 시작하면 첫날 말씀을 쓰고, 다음부터는 오늘 분량이 펼쳐집니다.
- 본문 위 제목(예: 창세기 1장)을 누르면 다른 권과 장으로 바꿀 수 있습니다.
- 한 줄을 넘길 때마다 쓴 곳이 저장되어, 다음에 열면 이어서 쓸 수 있습니다.
- 타수(두벌식 기준 분당 타수), 정확도를 보여 줍니다.
- 챌린지: '마음이 지칠 때', '예수님을 알고 싶을 때', '신약 1독', '구약 1독', '성경 1독', '성경 시간순 1독'처럼 여러 성경에서 골라 담은 꾸러미 11개 중에 고르거나, 원하는 장을 띄엄띄엄 골라 직접 만듭니다. 필사하면 저절로 완료로 표시됩니다. 안 쓴 날은 저절로 다음 날로 밀립니다. 오늘 쓴 것을 그림으로 공유할 수 있습니다.
- 절기 추천: 챌린지 페이지 맨 위에 대림절, 성탄절, 새해, 주현절, 사순절, 고난주간, 부활절, 가정의 달, 성령강림절, 창조절, 왕국절, 추수감사절, 종교개혁주일에 맞는 오늘의 말씀이 나옵니다. 절기가 끝나면 다음 절기로 바뀌고, 쓰던 절기 챌린지는 일주일 뒤에 화면에서 사라집니다(기록은 남음).
- 책갈피: 본문에서 마우스 오른쪽 버튼(휴대폰은 길게 누르기)이나 절 번호를 눌러 마음에 남는 절을 담습니다. 책갈피 페이지에 말씀 카드로 모이고, 카드 디자인을 고르거나 그림으로 공유할 수 있습니다. 처음에는 네 가지 디자인을 쓸 수 있고, 챌린지를 완주할 때마다 그 챌린지의 카드 디자인이 열립니다.
- 타임 챌린지: 나만의 챌린지를 만들 때 한 장마다 제한 시간을 걸 수 있습니다. 쓰다 만 곳은 그대로 남습니다.
- 설정에서 대표 색(직접 고르기 포함), 내가 쓴 글자 색, 바탕(어두운 밤색 포함), 글씨체, 글자 크기, 줄 간격, 종이 무늬, 커서 모양, 절 번호·타수·정확도 보이기, 가만히 있으면 타수 멈추기, 타자 소리를 바꿀 수 있습니다.
- 설정은 색상·본문·타자·몰컴 탭으로 나뉨. 몰컴 탭에서 필사 화면을 엑셀·워드 문서·메모장·코드 편집기처럼 바꿀 수 있고(Alt+X로 켜고 끔, 브라우저 탭 이름도 바뀜), 크롬·엣지에서는 필사판을 항상 위에 뜨는 작은 창으로 띄울 수 있음. 본문 탭에 글자 진하기
- 다크 모드가 기본이고, 웹과 휴대폰 화면 모두에서 쓸 수 있습니다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 사이트 전체 (화면, 스타일, 동작) |
| `bible.json` | 성경 본문 데이터. 웹 주소로 열 때 사용 |
| `bible.js` | 같은 데이터. `index.html`을 내 컴퓨터에서 더블클릭해 열 때 사용 |
| `bible-web.js` | 영어 성경(World English Bible). 영어를 고를 때만 불러옴 |
| `sounds/` | 키보드 스위치 타건음. 소리마다 파일 하나이고, 고른 것만 불러옴 |
| `cards/` | 말씀 카드 배경. 직접 만든 그림이라 출처 표시가 필요 없음. `s-`는 작은 그림, `w-`는 절기 추천의 넓은 그림 |
| `robots.txt`, `sitemap.xml` | 검색 엔진용 안내 파일 |
| `guide.html`, `llms.txt`, `sitemap.xml` | 검색 엔진과 AI 검색을 위한 안내 페이지, 요약, 주소 목록. 챌린지를 바꾸면 안내 페이지의 표도 고칩니다 |
| `og.png`, `icon.png` | 링크 미리보기 그림과 사이트 아이콘 |
| `firebase.json` | Firebase 호스팅 설정. `npx firebase-tools deploy --only hosting`으로 올립니다 |
| `firestore.rules` | Firebase 보안 규칙. Firebase 콘솔의 Firestore 규칙 탭에 붙여 넣어 씁니다 |

로그인하지 않으면 기록은 각자의 브라우저 저장소(localStorage)에만 저장됩니다.
구글로 로그인하면 기록이 Firebase에 저장되어 다른 기기에서도 이어지고, 챌린지에 초대하거나 참여할 수 있습니다.
방문자 수는 구글 애널리틱스(G-C5N772QN34)로 셉니다. 실제 사이트에서만 켜지고, 이름과 이메일, 쓴 내용은 보내지 않습니다.
같은 챌린지 참여자에게는 이름, 사진, 챌린지 진행률, 마지막으로 참여한 날만 보입니다.

## 성경 본문 출처와 저작권

- 본문: **성경전서 개역한글판 (대한성서공회)**, 1961.
  저작재산권 보호기간이 끝나 퍼블릭 도메인입니다. 본문은 고치지 않고 그대로 사용합니다.
- 데이터: [crizin/bible-db](https://github.com/crizin/bible-db)의 `data/krv/krv_holybible.jsonl`을 변환했습니다.
- 영어: **World English Bible**, 퍼블릭 도메인. [eBible.org](https://ebible.org/find/show.php?id=engwebp)의 본문을 그대로 사용하며, 화면에서는 치기 쉽게 둥근 따옴표와 긴 줄표만 키보드 글자로 보여 줍니다.
- 개역개정판(1998)은 대한성서공회 저작권이 있으므로 이 사이트에 포함하지 않았습니다.

## 타건음과 글씨체 출처

타건음은 모두 [Freesound](https://freesound.org)에 올라온 **CC0(퍼블릭 도메인)** 녹음에서 한 타씩 잘라 만들었습니다. (2026년 12월 8일 확인)

| 파일 | 녹음 |
|---|---|
| `rainy.wav` | [Typing on a rainy 75](https://freesound.org/people/Techrul/sounds/815614/), Techrul |
| `yellow.wav` | [Unidentified Technics keyboard](https://freesound.org/people/zrrion/sounds/665075/) (윤활한 가테론 황축), zrrion |
| `gblack.wav` | [Gateron Black Switches Sound](https://freesound.org/people/el_boss/sounds/643559/), el_boss |
| `violet.wav` | [Keyboard Typing 10 (WhiteFox, Hako Violet)](https://freesound.org/people/grcekh/sounds/546167/), grcekh |
| `red.wav` | [Cherry Red Mechanical](https://freesound.org/people/handygaber/sounds/499773/), handygaber |
| `brown.wav` | [Cherry MX Brown Mechanical Keyboard Sound](https://freesound.org/people/NickTHH/sounds/432432/), NickTHH |
| `blue.wav` | [Typing on a keyboard](https://freesound.org/people/SamsterBirdies/sounds/489424/) (체리 청축), SamsterBirdies |

글씨체는 모두 구글 폰트에서 불러오는 무료 글꼴(SIL Open Font License)입니다: 고운바탕, 고운돋움, 나눔명조, 나눔고딕, 나눔손글씨 펜, 본명조(Noto Serif KR), 함렛, 하이멜로디, 개구쟁이(Gaegu), Noto Sans KR.
