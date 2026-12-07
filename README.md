# MyCurren

> **보관용 안내**: 이 저장소는 단일 HTML 구현입니다. 계정 기반의 최신 구현은 [curriculum-routine-v3](https://github.com/s22600080/curriculum-routine-v3)를 보세요.

노트북 없이 브라우저 하나로 쓰는 **개인 학습 운영 단일 HTML 앱** — 오늘 할 일, 일정, 분석, 목표, 지식 지도, 커리큘럼, 자료, 리듬 조정까지 한 파일에.

## 소개

`MyCurren.html` 하나로 동작하는 오프라인 우선(offline-first) 웹앱입니다. 서버·빌드 없이 파일을 열면 바로 실행되고 (PDF 가져오기에만 pdf.js를 CDN에서 불러옵니다), 데이터는 `localStorage`에 저장됩니다. 학습 루틴 운영에 필요한 기능을 Phase A~H로 나눠 점진적으로 만들었습니다.

- 결과물: `MyCurren.html` (단일 파일, 약 130 KB)
- 라이브 사이트: 배포 종료 (Vercel 프로젝트 삭제, 2026-12-05). `MyCurren.html`을 직접 열어 사용합니다.

## 주요 기능

| 영역 | 내용 |
|---|---|
| 📅 오늘 / 🕒 일정 | 고정 일정·타임블록, 시작 시각 정확 입력 + `manualTime` 자동 시간 보정 |
| 📊 분석 | 규칙 기반 링크·자료 통계, 축적 상태(`st`/`stDay`) 정확 가산 |
| 🎯 목표 | 목표 추적·마감 연동 |
| 🧠 지식 지도 | 노드/링크 구조 시각화 |
| 📚 커리큘럼 | `curriculum-routine` 데이터 구조 재사용 |
| 📎 자료 | 자료 저장·링크 |
| 🧭 조정 | 리듬 제안 + 저장 제안, 커리큘럼 자동 조율, 임계치 알림 |
| 🤖 AI | `claude` CLI가 있으면 활용, 없으면 규칙 기반 폴백 (실제 실행 환경 미검증) |

## 기술 스타일

- Vanilla JavaScript + HTML + CSS (단일 파일)
- `localStorage` 영속화, 외부 라이브러리 없음
- `node --check` 구문 검증 + `verify_h.js` (19개 항목 자동 검증)

## 설치

설치 불필요.

```bash
git clone https://github.com/s22600080/mycurren.git
```

## 실행

```bash
# 방법 1) MyCurren.html 더블클릭
# 방법 2) 정적 서버
npx serve .
# 방법 3) 자동 검증
node verify_h.js
```

## 문서

- `TODO.md` — Phase A~H 구현·검증 현황
- `CHANGELOG.md` — 작업 이력
- `VERIFICATION.md` — Phase H 검증 결과 (일부 항목은 미검증으로 명시)
- `AGENTS.md` — 프로젝트 운영 규칙

## 상태 (정직한 표현)

- Phase A~B: `Implemented / Tested`
- Phase C~G: `Implemented / Partially Tested` (부분 검증)
- AI API 연동, PDF 저장, 실시간 동기화는 **미검증**

## 라이선스

MIT

## 관련 저장소 (같은 앱의 다른 구현)

"커리큘럼 루틴"은 아래처럼 여러 방식으로 만들어져 있습니다. 어느 쪽을 이어서 개발할지 정하면 이 표의 상태 칸에 적어 두세요.

| 저장소 | 구현 | 데이터 저장 | 상태 |
|---|---|---|---|
| [curriculum-routine-v3](https://github.com/s22600080/curriculum-routine-v3) | React(단일 HTML) + FastAPI + PostgreSQL, PWA | 서버(계정별, 여러 기기 동기화) | 배포 중 |
| [curriculum-app](https://github.com/s22600080/curriculum-app) | Expo / React Native + Supabase | Supabase(익명 로그인) | 초기 단계 |
| [unified-planner](https://github.com/s22600080/unified-planner) | 순수 JS 단일 HTML | 브라우저 `localStorage` | 배포 중 |
| [mycurren](https://github.com/s22600080/mycurren) | 순수 JS 단일 HTML | 브라우저 `localStorage` | 배포 종료 |
