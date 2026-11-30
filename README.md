<div align="center">

<img src="docs/store/icon-512.png" width="96" alt="ClassPick 아이콘" />

# ClassPick — 수강신청 연습 시뮬레이터

**대학교 수강신청 매번 너무 어렵죠? 이제 ClassPick으로 충분히 연습하고 도전해보세요!**

[![배포](https://img.shields.io/badge/배포-Netlify-00C7B7?logo=netlify&logoColor=white)](https://classpick.netlify.app)
![Users](https://img.shields.io/badge/누적_사용자-4%2C500명%2B-ff8a00)
![Version](https://img.shields.io/badge/버전-1.7.28-blue)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black)

이미 **4,500명 이상**이 먼저 연습했어요. **지금 바로 사용해보세요** → <https://classpick.netlify.app>

<img src="docs/store/feature-graphic.png" width="760" alt="ClassPick 대표 이미지" />

</div>

---

## 목차

- [왜 만들었나요?](#왜-만들었나요)
- [스크린샷](#스크린샷)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [로컬 실행 방법](#로컬-실행-방법)
- [프로젝트 구조](#프로젝트-구조)
- [스토어용 그래픽](#스토어용-그래픽)
- [문의 및 피드백](#문의-및-피드백)

---

## 왜 만들었나요?

수강신청, 한 번쯤 망쳐본 적 있으시죠?

짧은 시간 안에 정확하게 클릭해야 하는데, 처음 수강신청을 앞둔 신입생은 실제 화면을 한 번도
본 적 없이 당일을 맞이하게 돼요. 긴장되는 건 당연한 일이에요.

**ClassPick**은 실제 수강신청 흐름인 **로그인 대기 → 화면 접속 → 캡차 인증 → 과목 신청 → 마감**을
그대로 재현해서, 실전처럼 연습할 수 있는 환경을 제공해요.
미리 충분히 손에 익혀두면, 당일에 훨씬 여유롭게 신청할 수 있어요!

지금까지 **누적 사용자 4,500명 이상**이 ClassPick으로 수강신청을 미리 연습했어요.

---

## 스크린샷

### 홈 화면

세 가지 모드(자유 연습 · 체험 · 랭킹 도전) 중 하나를 골라 시작하고, 오른쪽에서 연습할 과목을 직접 설정해요.

<img src="docs/images/home.png" width="800" alt="홈 화면" />

### 수강신청 한눈에 보기

홈 화면에 처음 들어오면 신청·추가·삭제 순서를 한 장으로 정리한 안내 팝업이 떠요. "설명서" 버튼으로 언제든 다시 볼 수 있어요.

<img src="docs/images/welcome-guide.png" width="800" alt="수강신청 안내 팝업" />

### 로그인 대기 화면

오전 9시 59분 50초부터 시계가 흘러가고, 10시 정각이 되어야 로그인할 수 있어요.

<img src="docs/images/login-waiting.png" width="800" alt="로그인 대기 화면" />

### 수강신청 화면

실제 대학교 수강신청 사이트처럼 상단 메뉴, 표, 버튼 크기·색상까지 맞춰 디자인했어요. 신청할 때마다 보안코드(캡차)를 입력해야 해요.

<img src="docs/images/register.png" width="800" alt="수강신청 화면" />

### 결과 화면

총 소요 시간과 과목별 신청 시간을 확인할 수 있어요.

<img src="docs/images/result.png" width="800" alt="결과 화면" />

### 랭킹 도전 · 랭킹 조회

모든 사용자가 같은 과목 세트로 경쟁하고, 명예의 전당과 전체 순위에서 기록을 비교할 수 있어요.

<table>
  <tr>
    <td><img src="docs/images/challenge.png" alt="랭킹 도전 화면" /></td>
    <td><img src="docs/images/ranking.png" alt="랭킹 조회 화면" /></td>
  </tr>
  <tr>
    <td align="center">랭킹 도전 참가</td>
    <td align="center">전체 랭킹</td>
  </tr>
</table>

---

## 주요 기능

### 1. 지금 바로 체험하기

별도의 과목 설정 없이 지금 바로 수강신청을 체험할 수 있어요!

- '지금 바로 체험하기' 버튼 하나로 임의 과목 6개가 담긴 상태로 즉시 시작해요.
- 마감 없이 전 과목 신청 시 자동으로 완료돼요.
- 결과는 일회용이며 랭킹에 기록되지 않아요.
- 체험 종료 후 기존 설정이 자동으로 복원돼요.

### 2. 자유 연습 모드

원하는 과목을 직접 설정하고 수강신청 화면을 자유롭게 체험해볼 수 있어요.

- **수강꾸러미**: 화면에 목록으로 표시되는 과목이에요. [신청] 버튼을 클릭해서 신청해요.
- **이미 신청된 과목**: 연습 시작 시점에 이미 신청 완료 상태로 설정할 수 있어요.
- **코드 입력 과목**: 화면에 보이지 않아 강좌번호를 직접 타이핑해야 신청되는 과목이에요.

### 3. 캡차 인증

신청·추가·삭제할 때마다 화면에 표시된 숫자를 입력해야 해요.
숫자마다 색과 기울기가 다르고, 새 보안코드가 살짝 늦게 뜨는 것까지 실제 수강신청의 보안코드 입력 과정을 재현했어요.

### 4. 실전 모드

진짜 수강신청 당일 상황을 재현해드려요!

- 오전 10시 대기 화면 → 입장 직후 흰 화면(서버 부하 상황) → 과목 마감 순서로 진행돼요.
- 각 과목은 설정된 난이도에 따라 랜덤 시간에 자동으로 마감돼요.
- **쉬움 / 보통 / 어려움** 세 가지 난이도 중에서 선택할 수 있어요.

### 5. 랭킹 도전 모드

모든 사용자가 **동일한 과목 세트**로 경쟁하는 모드예요!

- 닉네임을 입력하고 도전하면 소요 시간이 서버(Firebase Server Timestamp)에 기록돼요.
- **전 과목 신청 성공** 시에만 랭킹에 등록돼요. 하나라도 마감되면 기록되지 않아요.
- 기록 비교가 공정하도록 캡차 표시 지연은 모든 사람에게 과목당 2초로 고정돼요.
- 사용자(uid)별로 최고 기록만 유지되고, 재도전 횟수 제한은 없어요.
- 도전 과목 구성이나 캡차 지연처럼 소요 시간에 영향을 주는 변경이 생기면 **챌린지 버전(challengeId)** 을 올려요.
  버전이 다른 기록끼리는 서로 비교되지 않아, 항상 공정한 순위를 볼 수 있어요.

### 6. 명예의 전당

홈 화면과 랭킹 도전·조회 화면에서 현재 버전 상위 3명의 기록을 바로 확인할 수 있어요.

- 1·2·3위를 시상대(또는 목록) 형태로 보여줘요.
- 지금까지 이 버전에 도전한 누적 참여자 수도 함께 표시돼요.

### 7. 랭킹 조회

- 닉네임으로 검색하거나, 소요 시간순/최신순으로 정렬할 수 있어요.
- 100명씩 무한 스크롤로 편하게 탐색할 수 있어요.
- 챌린지 버전별로 순위표가 구분되고, 본인 기록의 닉네임 수정·삭제도 할 수 있어요.

### 8. 손풀기 반응속도 미니게임

수강신청을 시작하기 전, 홈 화면에서 가볍게 반응속도를 테스트해볼 수 있어요.
초록불이 켜지는 순간 클릭하면 반응 속도(ms)를 측정해요. 기록은 어디에도 저장되지 않아요.

### 9. 수강신청 가이드 · 소개 페이지

수강신청을 준비하는 데 도움이 되는 글을 정적 페이지로 제공해요.

| 페이지 | 내용 |
| --- | --- |
| [`/about`](https://classpick.netlify.app/about) | ClassPick 소개 |
| [`/guide`](https://classpick.netlify.app/guide) | 수강신청 가이드 목록 |
| `/guide/preparation` | 수강신청 전날까지 끝내야 할 준비 체크리스트 |
| `/guide/course-basket` | 수강꾸러미·예비수강신청 제도 정리 |
| `/guide/fast-clicking` | 광클, 어떻게 연습해야 효과 있을까 |
| `/guide/registration-failed` | 수강신청에 실패했을 때 대처법 |
| `/guide/macro-risk` | 매크로·자동 프로그램이 위험한 이유 |

### 10. 피드백 보내기

하단 푸터의 "메시지로 간편하게 보내기" 버튼으로 로그인 없이 익명으로 의견을 보낼 수 있어요.
부적절한 내용은 관리자가 확인 후 삭제할 수 있어요.

### 11. 편의 기능

- **프리셋 저장/불러오기**: 자주 쓰는 과목 세트를 최대 3개까지 저장해두세요.
- **과목 이동**: 수강꾸러미 ↔ 이미 신청된 과목 ↔ 코드 입력 과목 간에 자유롭게 이동할 수 있어요.
- **업데이트 내역 확인**: 화면 최상단 헤더에서 현재 버전을 확인하고, "업데이트 내역"을 눌러 변경 사항을 볼 수 있어요.
- **졸업생의 실전 꿀팁**: 홈 화면에서 접었다 펼 수 있는 꿀팁 카드를 볼 수 있어요.

---

## 기술 스택

| 분류 | 기술 | 선택 이유 |
| --- | --- | --- |
| UI 프레임워크 | **React 19** | 컴포넌트 기반 구조로 수강신청 UI를 재사용 가능하게 분리 |
| 빌드 도구 | **Vite 7** | 빠른 개발 서버와 번들링, 빌드 시점 버전 주입(`__APP_VERSION__`) |
| 라우팅 | **React Router v7** | SPA에서 설정/로그인/수강신청/결과 화면 간 이동 관리 |
| 백엔드 | **Firebase Firestore** | 별도 서버 없이 랭킹·피드백 데이터를 저장·조회 |
| 인증 | **Firebase Anonymous Auth** | 회원가입 없이 익명으로 랭킹 도전 가능 |
| 시간 측정 | **Firebase Server Timestamp** | 클라이언트 조작이 불가능한 공정한 서버 기준 시간 기록 |
| 분석 | **Firebase Analytics** | 페이지 조회·버튼 클릭 등 주요 사용자 액션 추적 |
| 광고 | **카카오 애드핏 · Google AdSense** | 서비스 운영비 충당 (수강신청 화면에는 노출하지 않음) |
| 배포 | **Netlify** | GitHub 연동 자동 배포, SPA·정적 페이지 리다이렉트 지원 |
| 상태 저장 | **localStorage** | 과목 설정·프리셋을 브라우저에 영구 보존 |

---

## 로컬 실행 방법

### 사전 요구사항

- Node.js 20 이상 (Vite 7 요구사항)
- Firebase 프로젝트 (Firestore + Anonymous Auth 활성화)

### 설치 및 실행

```bash
# 1. 저장소 클론
git clone https://github.com/ganglike248/classPick.git
cd classPick

# 2. 의존성 설치
npm install

# 3. 환경 변수 설정
cp .env.example .env
# .env 파일에 Firebase 설정값 입력

# 4. 개발 서버 실행
npm run dev
```

### 환경 변수 (.env)

```sh
# Firebase (필수)
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_FIREBASE_MEASUREMENT_ID=...

# 광고 (선택 — 비워두면 광고가 표시되지 않음)
VITE_ADFIT_UNIT_ID_ANCHOR=
VITE_ADFIT_UNIT_ID_CONTENT=
VITE_ADFIT_UNIT_ID_RANKING=
VITE_ADSENSE_CLIENT_ID=
```

### 빌드

```bash
npm run build     # dist/ 에 결과물 생성
npm run preview   # 빌드 결과 미리보기
```

> `/about`, `/guide/*` 같은 정적 페이지 경로는 Netlify의 `public/_redirects` 규칙으로 동작해요.
> 로컬 dev/preview 서버에서도 같은 매핑이 되도록 `vite.config.js`에 미들웨어를 넣어두었어요.

---

## 프로젝트 구조

```text
classPick/
├── public/
│   ├── about.html            # 서비스 소개 (정적 페이지)
│   ├── guide/                # 수강신청 가이드 글 (정적 페이지)
│   ├── content.css           # 정적 페이지 공통 스타일
│   ├── _redirects            # Netlify SPA·정적 페이지 리다이렉트 규칙
│   ├── ads.txt · robots.txt · sitemap.xml
├── docs/
│   ├── images/               # README 스크린샷
│   └── store/                # 스토어용 그래픽 (아이콘, 대표 이미지, 홍보 스크린샷)
├── firestore.rules           # 랭킹·피드백 컬렉션 서버 측 권한 규칙
└── src/
    ├── main.jsx              # React 앱 마운트 진입점
    ├── App.jsx               # 라우팅 설정, 하단 고정 광고 바
    ├── firebase.js           # Firebase 초기화
    ├── assets/Frame.png      # "수강신청 한눈에 보기" 안내 이미지
    ├── components/
    │   ├── common/
    │   │   ├── Modal.jsx
    │   │   ├── WelcomeGuideModal.jsx # 홈 진입 시 세션당 1회 뜨는 수강신청 안내 팝업
    │   │   ├── FeedbackModal.jsx     # 피드백 전송 모달
    │   │   ├── HallOfFame.jsx        # 명예의 전당 (상위 3위 + 누적 참여자 수)
    │   │   ├── ReactionGame.jsx      # 손풀기 반응속도 미니게임
    │   │   ├── FlowEntryNotice.jsx   # 흐름 밖에서 /register·/result로 직접 들어왔을 때 안내 화면
    │   │   ├── LoadingScreen.jsx     # 로딩 중에도 빈 화면이 되지 않도록 하는 안내 화면
    │   │   ├── AdFitBanner.jsx       # 카카오 애드핏 배너 (unitId 없으면 렌더링 안 함)
    │   │   └── ErrorBoundary.jsx     # 예상 못한 오류 시 안내 화면
    │   ├── layout/           # TopBand(버전/업데이트 내역), Footer(피드백), MainNav
    │   ├── setup/            # 설정 화면 전용 (CourseTable, CourseAddForm, PresetManager, PracticeModeSetup)
    │   └── register/         # 수강신청 화면 전용 (Captcha, CartCourses, CodeInput, PracticeTimer, RegisteredCourses, StudentInfo)
    ├── constants/site.js     # 사이트 전역 상수 (피드백 관리자 이메일 등)
    ├── data/
    │   ├── challengeData.js  # 랭킹 도전 과목 세트·챌린지 버전(challengeId)
    │   └── updateLog.js      # "업데이트 내역" 모달에 표시되는 사용자용 변경 이력
    ├── hooks/
    │   ├── useClock.js       # 실시간 시계 훅
    │   └── useCaptcha.js     # 보안코드 생성 및 검증 훅
    ├── pages/
    │   ├── SetupPage.jsx         # 홈 · 과목 설정 화면
    │   ├── PracticeLoginPage.jsx # 로그인 대기 화면
    │   ├── RegisterPage.jsx      # 수강신청 연습 화면
    │   ├── ResultPage.jsx        # 결과 화면
    │   ├── ChallengePage.jsx     # 랭킹 도전 참가 화면
    │   ├── RankingPage.jsx       # 랭킹 조회 화면
    │   ├── PrivacyPage.jsx       # 개인정보처리방침
    │   ├── TermsPage.jsx         # 이용약관
    │   └── FeedbackAdminPage.jsx # 피드백 관리자 전용 화면 (/feedback)
    ├── utils/
    │   ├── storage.js        # localStorage 상태 관리
    │   ├── courseUtils.js    # 과목 관련 유틸 함수
    │   ├── practiceUtils.js  # 실전 모드 타이밍·난이도 로직
    │   ├── rankingUtils.js   # Firebase 랭킹 CRUD, 버전별 캐시(1분 TTL)
    │   ├── versionUtils.js   # 챌린지 버전 메타데이터 조회
    │   ├── feedbackUtils.js  # Firebase 피드백 CRUD
    │   ├── analytics.js      # Firebase Analytics 이벤트 트래킹
    │   └── throttle.js       # 클라이언트 측 연속 요청 완화
    └── styles/global.css     # 전체 공통 스타일
```

> `firestore.rules`는 Firebase Console의 Rules 탭에 그대로 붙여넣어 배포해야 실제로 적용돼요.

---

## 스토어용 그래픽

앱 소개·스토어 등록에 쓸 수 있는 그래픽을 [`docs/store/`](docs/store/)에 모아두었어요.

| 파일 | 크기 | 용도 |
| --- | --- | --- |
| `icon-512.png` | 512 × 512 | 앱 아이콘 |
| `feature-graphic.png` | 1024 × 500 | 대표 이미지 (Google Play 그래픽 이미지 규격) |
| `screenshot-1-register.png` ~ `screenshot-5-home.png` | 1280 × 800 | 홍보용 스크린샷 5장 (Chrome 웹 스토어 규격) |

<table>
  <tr>
    <td><img src="docs/store/screenshot-1-register.png" alt="홍보 스크린샷 1 — 실전 같은 화면" /></td>
    <td><img src="docs/store/screenshot-2-login.png" alt="홍보 스크린샷 2 — 실전 모드" /></td>
  </tr>
  <tr>
    <td><img src="docs/store/screenshot-3-ranking.png" alt="홍보 스크린샷 3 — 랭킹 도전" /></td>
    <td><img src="docs/store/screenshot-4-result.png" alt="홍보 스크린샷 4 — 결과 확인" /></td>
  </tr>
  <tr>
    <td><img src="docs/store/screenshot-5-home.png" alt="홍보 스크린샷 5 — 자유 연습" /></td>
    <td></td>
  </tr>
</table>

> 그래픽 제작에 [Pretendard](https://github.com/orioncactus/pretendard) 폰트(SIL OFL 1.1)와
> [devices.css](https://github.com/picturepan2/devices.css) 노트북 목업(MIT)을 사용했어요.

---

## 문의 및 피드백

문의와 피드백은 언제나 환영해요!
사용하다가 불편한 점이나 개선됐으면 하는 부분이 있다면 사이트 하단의 "메시지로 간편하게 보내기"나 아래 메일로 편하게 보내주세요.

**📬 [business9498@gmail.com](mailto:business9498@gmail.com)**

---

## 라이선스

본 프로젝트는 교육 목적의 개인 포트폴리오예요.
실제 대학교 수강신청 시스템과는 무관합니다.
