# 🔎 Job Posting Collector

> 사람인·인크루트·잡코리아의 채용공고를 한곳에서 수집하고 관리하는 Vue 3 기반 Chrome Extension

![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)

## 프로젝트 소개

여러 구직사이트를 반복해서 확인해야 하는 불편함을 줄이기 위해 제작한 채용공고 수집기입니다.

각 사이트의 채용공고를 수집해 하나의 화면에서 검색·필터링·정렬하고, 관심 공고와 무시할 공고를 분리하여 관리할 수 있습니다. 수집한 데이터는 Chrome 로컬 저장소에 보관되며, 같은 공고를 다시 수집해도 기존 관심·무시 상태가 유지됩니다.

## 지원 사이트

| 사이트 | 수집 | 사이트별 필터 | 페이지 지정 수집 |
| --- | :---: | :---: | :---: |
| 사람인 | ✅ | ✅ | ✅ |
| 인크루트 | ✅ | ✅ | ✅ |
| 잡코리아 | ✅ | ✅ | ✅ |

## 주요 기능

- 사람인·인크루트·잡코리아 채용공고 수집
- 사이트별 저장 공고 수 표시 및 필터링
- 원하는 페이지 번호를 지정하여 공고 수집
- 회사명·공고명·지역·경력·고용 형태·우대사항 통합 검색
- 관심 공고 등록 및 관심 공고만 보기
- 무시 공고 등록 및 무시 공고만 보기
- 회사명·공고명·마감일 기준 정렬
- 오름차순·내림차순 전환
- 동일 공고 중복 저장 방지
- 재수집 시 관심·무시 상태 유지
- Chrome 로컬 저장소를 통한 데이터 보존

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | Vue 3, Composition API, JavaScript |
| Build | Vite |
| Browser API | Chrome Tabs, Messaging, Storage API |
| Data | `chrome.storage.local` |
| UI 구조 | 컴포넌트 기반 상태·이벤트 관리 |

## 동작 구조

```mermaid
flowchart LR
    A["채용사이트<br>사람인 · 인크루트 · 잡코리아"] --> B["Content Script<br>DOM에서 공고 정보 추출"]
    B --> C["Chrome Messaging<br>수집 결과 전달"]
    C --> D["Vue Popup<br>검색 · 필터 · 정렬"]
    D --> E["Storage Utility<br>사이트별 병합 및 중복 제거"]
    E --> F["chrome.storage.local<br>공고와 사용자 상태 저장"]
```

## 데이터 처리 방식

1. 현재 탭 URL을 분석해 지원 사이트를 판별합니다.
2. 지정한 페이지로 이동한 뒤 페이지 로딩을 기다립니다.
3. Content Script에 공고 수집 메시지를 전송합니다.
4. 수집한 공고를 사이트별 저장 데이터와 병합합니다.
5. 공고 ID를 기준으로 중복을 제거합니다.
6. 기존 공고의 관심·무시 상태를 유지합니다.
7. 검색·필터·정렬 조건을 적용해 화면에 표시합니다.

## 프로젝트 구조

```text
src/
├─ App.vue
├─ main.js
├─ components/
│  ├─ ActionBar.vue
│  ├─ JobFilter.vue
│  ├─ JobList.vue
│  └─ JobItem.vue
└─ utils/
   ├─ chromeMessage.js
   └─ storage.js
```

- `App.vue`: 전체 상태와 검색·필터·정렬 로직 관리
- `ActionBar.vue`: 사이트 선택, 페이지 지정, 수집·삭제 기능
- `JobFilter.vue`: 검색, 관심·무시 필터, 정렬 조건
- `JobList.vue`, `JobItem.vue`: 공고 목록과 개별 공고 표시
- `chromeMessage.js`: 탭 이동, 사이트 판별, Content Script 통신
- `storage.js`: 사이트별 저장, 병합, 중복 제거, 상태 보존

## 실행 방법

### 요구 환경

- Node.js `20.19+` 또는 `22.12+`
- npm
- Chromium 기반 브라우저

### 설치

```bash
git clone https://github.com/jeon950523/job-posting-collector.git
cd job-posting-collector
npm install
```

### 개발 실행

```bash
npm run dev
```

### 프로덕션 빌드

```bash
npm run build
```

## 구현하며 고민한 부분

### 사이트마다 다른 URL과 페이지 이동 방식

사이트별로 페이지 번호가 URL의 쿼리 또는 해시에 다르게 표현됩니다. 현재 탭의 사이트를 판별한 뒤 사이트별 URL 생성 로직을 분리하여 원하는 페이지로 이동하도록 구현했습니다.

### 재수집 시 사용자 상태 보존

새로 수집한 공고가 기존 데이터에 덮어씌워질 때 관심·무시 상태가 사라지는 문제가 있었습니다. 공고 ID를 기준으로 기존 데이터와 병합하고, 사용자가 지정한 상태를 우선 유지하도록 처리했습니다.

### 마감일 정렬

마감일이 `D-3`, `오늘`, 날짜, 상시채용 등 서로 다른 형식으로 제공됩니다. 정렬 가능한 값만 타임스탬프로 변환하고, 변환할 수 없는 값은 목록 뒤에 배치했습니다.

## 한계 및 개선 계획

- 채용사이트의 DOM 구조 변경 시 수집 선택자 수정 필요
- 사이트별 수집 실패 상황에 대한 오류 메시지 세분화
- 공고 데이터 내보내기 기능 추가
- 서버 및 데이터베이스 연동
- 테스트 코드와 자동화된 수집 검증 추가
- 실제 사용 화면 GIF 및 스크린샷 추가

## 회고

단순한 DOM 수집 기능에서 시작해 Vue 3 컴포넌트 구조로 마이그레이션했습니다. 사이트별 데이터 분리, 중복 제거, 사용자 상태 보존, 검색·필터·정렬을 구현하며 브라우저 확장 프로그램의 메시지 통신과 상태 관리 방식을 학습했습니다.

---

개인 학습 및 포트폴리오 목적으로 제작한 프로젝트입니다.
