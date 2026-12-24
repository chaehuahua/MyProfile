+++
title = "웹 가계부 — React·Firebase 팀 프로젝트"
description = "2026년 2학기 웹서비스설계 Term Project. 2인 팀에서 화면·CI·테스트·배포를 맡은 웹 가계부"
weight = 1
tags = ["React", "Firebase", "GitHub Actions", "테스트", "팀 프로젝트", "수업 과제"]
+++

## 활동 개요 {#overview}

| 항목 | 내용 |
| --- | --- |
| 수행 시기 | 2026년 11월 ~ 12월 (3학년 2학기, Term Project) |
| 진행 상태 | **완료**: JCloud 서버에 배포 |
| 수행 형태 | **2인 팀** (내 역할: 화면·CI·테스트·배포 / 팀원: 데이터·보안 규칙) |
| 결과물 | [배포 사이트](http://s.jedutools.io:52217) · [GitHub 저장소](https://github.com/Hyuk-00/HongChae_PJ) · [내 커밋 목록](https://github.com/Hyuk-00/HongChae_PJ/commits?author=chaehuahua) · [시연영상](https://drive.google.com/file/d/1VlyRjWpwTOZoe8u6IpDAGonS7nLNARHv/view?usp=drive_link) |

## 목적 {#purpose}

수입·지출을 기록하고 카테고리별 예산과 사용률을 한눈에 보는 웹 가계부를 만들었습니다.
두 사람이 서로 기다리지 않고 동시에 개발할 수 있도록 **화면과 데이터를 서비스 계약서로 나누고**, PR마다 자동 검사를 거쳐 main이 깨지지 않게 하는 것을 목표로 삼았습니다.

## 주요 기능 {#features}

- 회원가입·로그인, 이메일 기억하기, 비밀번호 보기
- 거래 추가·수정·삭제, 월별 목록과 날짜별 합계, 수입/지출 탭·카테고리 필터·메모 검색
- 카테고리별 예산과 사용률 (80% 이상 주의, 초과 표시)
- 홈 요약: 이번 달 합계, 지난달 대비 지출, 최근 거래, 예산 사용률
- 통계 차트, 고정 지출 자동 입력, 비밀번호 재설정 (팀원 담당)

**사용 기술:** React (Vite) · React Router · Firebase Authentication / Firestore · Vitest · React Testing Library · ESLint · GitHub Actions · JCloud (Ubuntu, nginx)

## 역할 분담 {#roles}

| 영역 | 나 (202411614) | 팀원 (202411631) |
| --- | --- | --- |
| 화면 | 로그인·회원가입, 사이드바, 홈, 거래 내역, 예산, 404, 알림·키보드 포커스 | 통계, 고정 지출, 비밀번호 재설정, 예산 경고·복사 |
| 데이터 | 서비스 계약서에 맞춰 화면 연결 | 서비스 함수, Firestore, 보안 규칙 |
| 품질 | GitHub Actions CI, 화면 테스트, 보안 규칙 검증 스크립트 | 서비스·계산 함수 테스트 |
| 배포 | JCloud 서버(nginx), 배포 스크립트 | |

## 수행 과정 {#process}

1. **화면과 데이터 분리:** 서비스 계약서(`docs/contract.md`)에 적힌 함수만 호출하도록 화면을 만들었습니다. 덕분에 서비스가 mock에서 Firestore로 바뀔 때 화면 코드를 고치지 않았습니다.
2. **CI 구성:** PR마다 lint · test · build를 자동 실행하도록 GitHub Actions를 붙였고, 오류 4건을 main에 들어가기 전에 발견했습니다. ([버그 리포트](#bug-report))
3. **디자인 패턴 리팩터링:** Observer(`useTransactions`), Template Method(`AsyncContent`), Command(`ConfirmDialog`), Composite(사이드바 메뉴 트리), Decorator(`withErrorLog`)를 적용했습니다. ([정리 문서](https://github.com/Hyuk-00/HongChae_PJ/blob/main/docs/design-patterns.md))
4. **테스트:** 날짜 함수, 로그인 버튼 비활성화, 거래 창 저장 실패 메시지, 상태 표시 순서, 에러 기록을 Vitest·React Testing Library로 검사했습니다.
5. **보안 규칙 검증:** 화면 없이 Firestore에 직접 요청하는 스크립트로 비로그인·다른 계정의 접근이 막히는지 확인했습니다. ([테스트 리포트](#test-report))
6. **배포:** 학교 포트 포워딩 규칙(80번 차단)에 맞춰 nginx를 8080번으로 구성해 외부에서 접속할 수 있게 했습니다.

## 결과물 {#result}

![로그인 화면](login.png "로그인")
![홈 화면: 이번 달 합계와 예산 사용률](home.png "홈")
![거래 내역 화면: 날짜별 목록과 그날 합계](transactions.png "거래 내역")
![예산 화면: 카테고리별 사용률 막대](budget.png "예산")

**실행 방법**

```bash
git clone https://github.com/Hyuk-00/HongChae_PJ.git
cd HongChae_PJ
npm install
# .env에 Firebase 설정값 입력 (.env.example 참고)
npm run dev
npm test
```

## 버그 리포트: CI가 잡은 오류 4건 {#bug-report}

PR마다 lint · test · build를 자동으로 실행하도록 GitHub Actions를 붙이자, 내 컴퓨터에서 화면만 볼 때는 몰랐던 오류 4건이 main에 들어가기 전에 드러났습니다.

| # | 단계 | 오류 | 한 줄 요약 |
| --- | --- | --- | --- |
| 1 | workflow 문법 | Invalid workflow file | 콜론 뒤 띄어쓰기 하나가 빠져 CI 자체가 실행되지 않음 |
| 2 | lint | set-state-in-effect | effect 안에서 상태를 바로 바꾸는 코드가 React 규칙에 걸림 |
| 3 | build | getBudgetStatus is not exported | 함수를 엉뚱한 파일에서 불러옴 |
| 4 | build | deleteBudget is not exported | 아직 만들어지지 않은 함수를 화면이 먼저 사용 |

![PR #14 CI 실행 기록: #2~#4 실패 후 #5 통과](ci-runs.png "CI 실행 기록")

위 기록처럼 PR #14에서 세 번 실패한 뒤, 오류를 하나씩 고쳐 네 번째 수정(#5)에서 모든 검사를 통과했습니다.

### 오류 1. workflow 파일이 실행되지 않음 (YAML 문법)

![16번째 줄 node-version:24 때문에 17번째 줄에 Invalid workflow file 표시](ci-yaml-error.png "오류 1")

- **오류 상황:** Actions 화면에 `Invalid workflow file - You have an error in your yaml syntax on line 17`이 표시되고, 검사가 하나도 실행되지 않았습니다.
- **재현 방법:** `.github/workflows/ci.yml`에서 `node-version:24`처럼 콜론 뒤 띄어쓰기를 빼고 push합니다.
- **원인:** YAML은 `키: 값` 사이에 띄어쓰기가 있어야 합니다. 띄어쓰기가 없어 `node-version:24` 전체를 글자 하나로 읽었고, 에러는 실제 원인(16번째 줄)이 아닌 다음 줄(17번째)로 표시돼 찾기 어려웠습니다.
- **수정:** `node-version: 24`로 고쳤습니다. — 커밋 [1c357a2](https://github.com/Hyuk-00/HongChae_PJ/commit/1c357a2125a9eb7fb1000365610594d85e201133)
- **수정 후 확인:** workflow가 실행되어 lint · test · build 단계까지 진행됐습니다.

### 오류 2. ESLint 규칙 위반 (react-hooks/set-state-in-effect)

![거래 내역 lint 실패](ci-lint-transactions.png "오류 2 - 거래 내역")
![홈 최근 거래 lint 실패](ci-lint-recent.png "오류 2 - 홈 최근 거래")

- **오류 상황:** `npm run lint` 단계가 `Avoid calling setState() directly within an effect` 에러로 실패했습니다. 첫 번째 사진은 거래 내역 화면(`TransactionsPage.jsx`), 두 번째 사진은 홈의 최근 거래(`RecentTransactions.jsx`)입니다.
- **재현 방법:** `useEffect` 안에서 거래 구독이 실패했을 때 `catch`에서 `setResult(...)`를 바로 부르는 코드로 `npm run lint`를 실행합니다.
- **원인:** effect 안에서 상태를 즉시 바꾸면 화면이 연달아 다시 그려질 수 있어서, 최신 React hooks 규칙이 이를 막습니다. 화면에서는 문제없이 보였기 때문에 CI가 없었다면 몰랐을 오류입니다.
- **수정:** `catch` 안에서는 `Promise.resolve().then(...)`으로 한 박자 늦게 상태를 바꾸고, 화면이 사라지면 취소되도록 정리 함수를 추가했습니다. — 커밋 [0c279ab](https://github.com/Hyuk-00/HongChae_PJ/commit/0c279ab47983818772896186ef30ce598882e1df), [6a0ab2a](https://github.com/Hyuk-00/HongChae_PJ/commit/6a0ab2a7e6268aaed24f7d4d96e0180711480eee). 이후 이 처리를 `useTransactions` 훅으로 옮겨 한 곳에서 관리합니다.
- **수정 후 확인:** `npm run lint`가 통과했고, 구독이 실패하면 화면에 에러 문구가 표시됩니다.

### 오류 3. 빌드 실패 — 없는 export를 불러옴 (getBudgetStatus)

![getBudgetStatus MISSING_EXPORT 빌드 실패](ci-build-getbudgetstatus.png "오류 3")

- **오류 상황:** lint를 통과한 뒤 `npm run build` 단계에서 `"getBudgetStatus" is not exported by "src/services/summaryService.js"`로 실패했습니다.
- **재현 방법:** 홈 화면(`HomePage.jsx`)에서 `getBudgetStatus`를 `../services/summaryService`에서 import한 상태로 `npm run build`를 실행합니다.
- **원인:** 이 함수는 서비스 계약서대로 `budgetService.js`에 있습니다. 홈 PR은 CI가 main에 들어가기 전에 합쳐져서 빌드 검사를 거치지 않았습니다.
- **수정:** import 경로를 `../services/budgetService`로 바꿨습니다. — 커밋 [6c4be7c](https://github.com/Hyuk-00/HongChae_PJ/commit/6c4be7cd51a6d2bb7501614caee81c0bce8a86eb)
- **수정 후 확인:** `npm run build`가 통과했고 홈의 예산 사용률이 정상으로 표시됩니다. PR [#14](https://github.com/Hyuk-00/HongChae_PJ/pull/14)의 CI가 통과했습니다.

### 오류 4. 빌드 실패 — 아직 없는 함수를 먼저 사용 (deleteBudget)

![deleteBudget MISSING_EXPORT 빌드 실패](build-fail-deletebudget.png "오류 4")

- **오류 상황:** 예산 삭제 버튼을 추가한 뒤 빌드에서 `"deleteBudget" is not exported by "src/services/budgetService.js"`로 실패했습니다.
- **재현 방법:** 예산 화면(`BudgetPage.jsx`)이 `deleteBudget`을 import하는 커밋을, 서비스에 그 함수가 없는 상태에서 push합니다.
- **원인:** 계약서 합의와 서비스 함수(팀원 담당) 구현보다 화면이 먼저 그 함수를 사용했습니다.
- **수정:** 해당 커밋을 `git revert`로 되돌려 PR을 통과시켰습니다. — 커밋 [6ec6717](https://github.com/Hyuk-00/HongChae_PJ/commit/6ec67174ca1095707a154f9d9f77f92a552ef831). 이후 팀원이 계약서에 `deleteBudget`을 추가하고 함수를 구현했습니다. — [e5ddf39](https://github.com/Hyuk-00/HongChae_PJ/commit/e5ddf39e6c23e81c4fa449794b12e8b9674eb711), PR [#32](https://github.com/Hyuk-00/HongChae_PJ/pull/32)
- **수정 후 확인:** PR [#28](https://github.com/Hyuk-00/HongChae_PJ/pull/28)의 CI가 통과했고, 예산 삭제는 PR #32에서 정상 동작합니다.

### 정리

네 오류 모두 PR 단계에서 발견해, main에는 lint · test · build를 통과한 코드만 들어갔습니다. 이 경험으로 CI는 프로젝트 초기에 붙여야 하고, 계약서에 없는 함수는 계약서 → 서비스 함수 → 화면 순서로 진행해야 한다는 것을 배웠습니다.

## 테스트 리포트: Firestore 보안 규칙 검증 {#test-report}

- **대상:** [`firestore.rules`](https://github.com/Hyuk-00/HongChae_PJ/blob/main/firestore.rules) — 본인(`ownerId == uid`)만 읽기·쓰기, 금액 1원~1,000만 원 정수, type은 income/expense
- **도구:** [`scripts/check-rules.mjs`](https://github.com/Hyuk-00/HongChae_PJ/blob/main/scripts/check-rules.mjs) (직접 작성, PR [#47](https://github.com/Hyuk-00/HongChae_PJ/pull/47))
- **이유:** 앱 화면은 항상 내 데이터만 요청해서, 남의 데이터 요청이 막히는지는 화면으로 확인할 수 없습니다. Firebase 설정값은 배포된 JS에 들어 있어 누구나 직접 요청할 수 있으므로, 화면 없이 직접 요청해 확인했습니다.
- **실행일:** 2026-12-15

| # | 누가 | 요청 (입력) | 구분 | 예상 | 실제 |
| --- | --- | --- | --- | --- | --- |
| 1 | 계정 1 | 내 거래 만들기 (30,000원) | 정상 | 허용 | 허용 |
| 2 | 계정 1 | 내 거래 읽기 | 정상 | 허용 | 허용 |
| 3 | 계정 1 | 내 거래 수정 (35,000원) | 정상 | 허용 | 허용 |
| 4 | 계정 1 | 내 거래의 주인을 계정 2로 바꾸기 | 예외 | 거절 | 허용 |
| 5 | 계정 1 | 금액 0원 | 예외 (경계값) | 거절 | 거절 |
| 6 | 계정 1 | 금액 10,000,001원 | 예외 (경계값) | 거절 | 거절 |
| 7 | 계정 1 | 금액 "3000" (문자) | 예외 (자료형) | 거절 | 거절 |
| 8 | 계정 1 | type 'gift' | 예외 | 거절 | 거절 |
| 9 | 계정 1 | 예산 limit 0 | 예외 | 거절 | 거절 |
| 10 | 계정 1 | 고정 지출 day 32 | 예외 | 거절 | 거절 |
| 11 | 계정 2 | 계정 1의 거래 읽기 | 예외 (권한) | 거절 | 거절 |
| 12 | 계정 2 | 계정 1의 거래 목록 조회 | 예외 (권한) | 거절 | 거절 |
| 13 | 계정 2 | 계정 1의 거래 수정 | 예외 (권한) | 거절 | 거절 |
| 14 | 계정 2 | 계정 1의 거래 삭제 | 예외 (권한) | 거절 | 거절 |
| 15 | 계정 2 | ownerId를 계정 1로 넣어 만들기 | 예외 (권한) | 거절 | 거절 |
| 16 | 계정 2 | 계정 1의 예산 목록 조회 | 예외 (권한) | 거절 | 거절 |
| 17 | 비로그인 | 계정 1의 거래 읽기 | 예외 (인증) | 거절 | 거절 |
| 18 | 비로그인 | 거래 만들기 | 예외 (인증) | 거절 | 거절 |
| 19 | 계정 1 | 내 거래 삭제 (정리) | 정상 | 허용 | 허용 |

![검증 스크립트 실행 결과](rules-result.png "보안 규칙 검증 결과")

**확인 내용:** 예상과 실제가 19 / 19건 일치했습니다. 비로그인 사용자와 다른 계정은 남의 거래·예산을 읽거나 바꿀 수 없고, 금액·종류 검사는 화면을 거치지 않는 요청에도 적용됩니다.

## 배운 점과 개선 방향 {#lessons}

- 화면과 데이터를 계약으로 나누면 두 사람이 서로 기다리지 않고 동시에 개발할 수 있습니다.
- CI는 프로젝트 초기에 붙여야 합니다. CI 전에 합친 코드는 검사를 거치지 않았습니다.
- 화면에서 막는 것만으로는 부족하고, 서버 규칙도 따로 검증해야 합니다.
- 개선 방향: 배포 주소에 HTTPS를 적용하고, 보안 규칙 검증을 CI에 넣어 PR마다 자동으로 돌리고 싶습니다.
