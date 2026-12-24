# TabiMate 프론트엔드

> AI와 대화하며 만드는 일본 여행 일정 서비스 TabiMate의 화면입니다. 서버가 계산한 일정을 지도와 시간표로 보여 주고, 채팅으로 고친 결과를 바로 다시 그립니다.

**포트폴리오 PDF:** [TabiMate 포트폴리오 보기](https://drive.google.com/file/d/1ICQvd5RABT2MeNAZZIbuUAfALq5QmhuA/view?usp=sharing) (백엔드·프론트 전체, 16장)

![플래너 화면](docs/images/planner.jpg)

- 백엔드: [hyeonu8745/tabimate-backend](https://github.com/hyeonu8745/tabimate-backend)
- 개발 기록: [TabiMate 개발기 (블로그)](https://jhuhub.tistory.com/category/%EA%B0%9C%EB%B0%9C%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/TabiMate%20%EA%B0%9C%EB%B0%9C%EA%B8%B0)
- 기간: 2026.9 ～ 12 (학기 프로젝트)

## 화면

| 화면 | 주소 | 내용 |
|---|---|---|
| 홈 | `/` | 서비스 소개 |
| 로그인 | `/auth` | 회원가입·로그인 (접근 토큰 + 갱신 토큰 쿠키) |
| 여행 만들기 | `/trips/new` | 날짜·공항·숙소·예산·속도·관심사 입력 |
| 내 여행 | `/trips` | 만든 여행 목록 |
| 플래너 | `/trips/:tripId/planner` | 취향 대화 → 일정 생성, 날짜별 지도·시간표, 채팅 수정, 버전 되돌리기, 예산·교통비 |
| 포스터 | `/trips/:tripId/poster` | 여행 포스터 만들기와 PDF 저장 |
| 이용 안내 · 데이터 출처 | `/guide`, `/data-sources` | 사용 방법, 데이터 출처 표기 |
| 관리자 | `/admin` | 사용량·설정 관리 |

## 사용 기술

| 구분 | 사용 |
|---|---|
| 화면 | React 19, React Router 7 |
| 빌드 | Vite 8 |
| 지도 | Google Maps JavaScript API (`@vis.gl/react-google-maps`): 방문 순서 핀, 대중교통 경로선 |
| 포스터 PDF | jsPDF, html2canvas |
| 검사 | `node:test` 테스트 73개, ESLint, 빌드 결과 검사 스크립트 |

## 폴더 구조

```
src/
├─ pages/        화면 10개
├─ components/   공통 부품, planner/ 플래너 화면 부품
├─ api/          서버 API 호출 13개 모듈 (client.js 공통: 토큰 갱신·오류 번호)
├─ auth/         로그인 상태
├─ hooks/  utils/  styles/
tests/           화면 계산 함수 테스트
scripts/         빌드 결과 검사
public/assets/   음식·관광지 그림 (WebP)
```

## 실행 (Windows cmd)

```
npm ci
copy .env.production.example .env.development.local
npm run dev
```

`.env.development.local`에 `VITE_API_BASE_URL`(백엔드 주소, 예: `http://localhost:8080`)과 `VITE_GOOGLE_MAPS_API_KEY`(지도용 브라우저 키)를 넣습니다. 키는 저장소에 올리지 않습니다.

검사와 빌드:

```
npm run lint
npm test
npm run build
```

## 서버와 맞춘 방식

- **명세로만 맞추기:** API 응답은 필드를 추가만 합니다. 바뀔 때마다 날짜를 붙인 명세 문서를 받아 화면을 고쳤습니다.
- **함께 배포:** `npm run build` 결과를 백엔드 JAR의 정적 파일로 넣어, 한 주소에서 화면과 API를 함께 엽니다. 직접 연 주소도 `index.html`로 연결합니다.
- **캐시:** `index.html`은 매번 확인하고, 이름에 해시가 붙은 JS·CSS만 1년 캐시합니다.
- **크기:** 음식·관광지 그림을 PNG에서 WebP로 바꿔 빌드 결과물을 546.9MB에서 59.4MB로 줄였습니다. 원본 그림은 저장소에 넣지 않았습니다.

## 만든 방식

화면 코드와 디자인 시안은 대부분 AI(ChatGPT)가 작성했습니다. 저는 화면 흐름과 디자인 방향을 정하고, 직접 여행을 만들어 쓰며 문제를 찾아 고치게 하고, 빌드·배포를 맡았습니다.
