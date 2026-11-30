<div align="center">

<img src="docs/store/icon-512.png" width="96" alt="ClassPick 아이콘" />

# ClassPick

**수강신청, 당일에 처음 하지 말고 미리 연습하세요.**<br>
실제 수강신청 흐름을 그대로 재현한 무료 연습 시뮬레이터예요.

[![바로가기](https://img.shields.io/badge/바로가기-classpick.netlify.app-3182f6?logo=netlify&logoColor=white)](https://classpick.netlify.app)
![Users](https://img.shields.io/badge/누적_사용자-4%2C500명%2B-ff8a00)
![Version](https://img.shields.io/badge/버전-1.7.28-blue)

<img src="docs/store/feature-graphic.png" width="760" alt="ClassPick 대표 이미지" />

</div>

<br>

## 소개

처음 수강신청을 앞둔 신입생은 실제 화면을 한 번도 본 적 없이 당일을 맞이해요.
짧은 시간 안에 정확하게 클릭해야 하니 긴장되는 게 당연하죠.

ClassPick은 **로그인 대기 → 접속 직후 흰 화면 → 보안코드 입력 → 과목 신청 → 마감**까지
실제 수강신청 흐름을 그대로 재현해, 손에 익을 때까지 반복해서 연습할 수 있게 도와줘요.
지금까지 **4,500명 이상**이 ClassPick으로 수강신청을 미리 연습했어요.

<br>

## 주요 기능

### 실전 같은 수강신청 화면

<img src="docs/store/screenshot-1-register.png" width="760" alt="실전 같은 수강신청 화면" />

- 실제 대학 수강신청 사이트처럼 상단 메뉴, 표, 버튼 크기·색상까지 맞춰 디자인했어요.
- **수강꾸러미** 과목은 [신청] 버튼으로, **코드 입력** 과목은 강좌번호를 직접 타이핑해서 신청해요.
- 신청·추가·삭제할 때마다 매번 바뀌는 **보안코드(캡차)** 를 입력해야 해요.

### 실전 모드

<img src="docs/store/screenshot-2-login.png" width="760" alt="실전 모드" />

- 언제 시작해도 가상 시계가 **오전 9시 59분 50초**부터 흘러가고, 10시 정각에 로그인할 수 있어요.
- 로그인 직후 1~7초 동안 흰 화면이 떠서 서버가 붐비는 상황까지 재현해요.
- 과목은 난이도(**쉬움 · 보통 · 어려움**)에 따라 랜덤한 시간에 하나씩 마감돼요.

### 랭킹 도전

<img src="docs/store/screenshot-3-ranking.png" width="760" alt="랭킹 도전" />

- 모든 사용자가 **같은 과목 세트, 같은 조건**으로 경쟁해요. 전 과목을 신청해야만 기록돼요.
- 소요 시간은 **Firebase 서버 시간** 기준으로 측정해서 조작할 수 없어요.
- 홈과 랭킹 화면에서 **명예의 전당**(상위 3명)과 누적 참여자 수를 보여줘요.
- 전체 순위는 닉네임 검색, 소요 시간순/최신순 정렬, 무한 스크롤을 지원해요.

### 결과 확인

<img src="docs/store/screenshot-4-result.png" width="760" alt="결과 확인" />

- 총 소요 시간과 신청에 성공한 과목, 과목별로 걸린 시간을 한눈에 확인해요.

### 자유 연습 · 바로 체험

<img src="docs/store/screenshot-5-home.png" width="760" alt="자유 연습" />

- **자유 연습**: 내 시간표대로 과목을 담고, 자주 쓰는 세트는 프리셋(최대 3개)으로 저장해요.
- **바로 체험**: 설정 없이 버튼 하나로 임의 과목 6개를 담고 바로 시작해요. 기존 설정은 그대로 유지돼요.

### 그 밖의 기능

| 기능 | 설명 |
| --- | --- |
| 수강신청 한눈에 보기 | 홈 화면 첫 진입 시 신청·추가·삭제 순서를 한 장으로 정리한 안내 팝업 |
| 손풀기 미니게임 | 시작 전에 가볍게 해보는 반응속도 테스트 |
| [수강신청 가이드](https://classpick.netlify.app/guide) | 준비 체크리스트, 수강꾸러미 제도, 광클 연습법, 실패 대처법 등 |
| 피드백 보내기 | 로그인 없이 화면 하단에서 바로 익명으로 의견 전송 |
| 업데이트 내역 | 상단 헤더에서 버전과 변경 사항 확인 |

<details>
<summary><b>실제 화면 더 보기</b></summary>
<br>

| 홈 화면 | 수강신청 한눈에 보기 |
| --- | --- |
| <img src="docs/images/home.png" alt="홈 화면" /> | <img src="docs/images/welcome-guide.png" alt="수강신청 안내 팝업" /> |

| 로그인 대기 | 수강신청 |
| --- | --- |
| <img src="docs/images/login-waiting.png" alt="로그인 대기 화면" /> | <img src="docs/images/register.png" alt="수강신청 화면" /> |

| 랭킹 도전 | 전체 랭킹 |
| --- | --- |
| <img src="docs/images/challenge.png" alt="랭킹 도전 화면" /> | <img src="docs/images/ranking.png" alt="랭킹 조회 화면" /> |

| 결과 |
| --- |
| <img src="docs/images/result.png" width="49%" alt="결과 화면" /> |

</details>

<br>

## 기술 스택

| 분류 | 기술 |
| --- | --- |
| Frontend | React 19 · React Router v7 · Vite 7 |
| Backend | Firebase Firestore · Anonymous Auth · Server Timestamp |
| 분석 · 광고 | Firebase Analytics · 카카오 애드핏 · Google AdSense |
| 배포 | Netlify |
| 상태 저장 | localStorage (과목 설정 · 프리셋) |

<br>

## 시작하기

Node.js 20 이상과 Firestore · Anonymous Auth를 켠 Firebase 프로젝트가 필요해요.

```bash
git clone https://github.com/ganglike248/classPick.git
cd classPick
npm install
cp .env.example .env   # Firebase 설정값 입력
npm run dev
```

| 명령어 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | `dist/`에 배포용 빌드 생성 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

<details>
<summary><b>환경 변수 (.env)</b></summary>
<br>

```sh
# Firebase (필수)
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=

# 광고 (선택, 비워두면 광고가 표시되지 않음)
VITE_ADFIT_UNIT_ID_ANCHOR=
VITE_ADFIT_UNIT_ID_CONTENT=
VITE_ADFIT_UNIT_ID_RANKING=
VITE_ADSENSE_CLIENT_ID=
```

- `firestore.rules`는 Firebase Console의 Rules 탭에 붙여넣어 배포해야 적용돼요.
- `/about`, `/guide/*` 정적 페이지는 Netlify `public/_redirects` 규칙으로 동작하고,
  로컬에서도 같은 경로로 열리도록 `vite.config.js`에 미들웨어를 넣어두었어요.

</details>

<details>
<summary><b>프로젝트 구조</b></summary>
<br>

```text
classPick/
├── public/
│   ├── about.html · guide/   # 소개 · 수강신청 가이드 (정적 페이지)
│   └── _redirects            # Netlify SPA · 정적 페이지 리다이렉트
├── docs/                     # README 이미지
├── firestore.rules           # 랭킹 · 피드백 컬렉션 권한 규칙
└── src/
    ├── App.jsx               # 라우팅
    ├── firebase.js           # Firebase 초기화
    ├── components/
    │   ├── common/           # 모달, 안내 팝업, 명예의 전당, 미니게임, 광고 배너 등
    │   ├── layout/           # 상단 헤더, 푸터, 내비게이션
    │   ├── setup/            # 홈 · 과목 설정 화면 컴포넌트
    │   └── register/         # 수강신청 화면 컴포넌트 (캡차, 수강꾸러미, 코드 입력 등)
    ├── pages/                # Setup · PracticeLogin · Register · Result · Challenge · Ranking 등
    ├── data/                 # 랭킹 도전 과목 세트(challengeId), 업데이트 내역
    ├── hooks/                # useClock, useCaptcha
    ├── utils/                # localStorage, 실전 모드 로직, 랭킹 · 피드백 CRUD, 분석
    └── styles/global.css
```

</details>

<br>

## 문의

불편한 점이나 바라는 기능이 있다면 사이트 하단 **메시지로 간편하게 보내기**나 메일로 알려주세요.<br>
📬 [business9498@gmail.com](mailto:business9498@gmail.com)

<br>

---

<sub>본 프로젝트는 교육 목적의 개인 포트폴리오이며, 실제 대학교 수강신청 시스템과는 무관합니다.<br>
README 이미지에는 <a href="https://github.com/orioncactus/pretendard">Pretendard</a>(OFL)와 <a href="https://github.com/picturepan2/devices.css">devices.css</a>(MIT)를 사용했어요.</sub>
