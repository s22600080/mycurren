# CHANGELOG — MyCurren

## [2026-11-30] Phase A 착수

- **유형**: Added
- **내용**: `C:\ai-projects\mycurren` 생성. `AGENTS.md`, `TODO.md`, `CHANGELOG.md`, `MyCurren.html` 골격.
- **이유**: 사용자가 첨부한 MyCurren 마스터 프롬프트(2.txt)의 규칙을 프로젝트 절대 규칙으로 적용.
- **영향**: 기존 `C:\ai\curriculum-routine\index.html`은 수정·이동하지 않음(참고용 원본 보존).
- **승인**: 사용자 지시 "얘네도 같이 해. 하나도 빠짐없이".

## [2026-11-30] Phase B~H 구현 및 브라우저 검증

- **유형**: Implemented / Verified (일부)
- **내용**: 단일 `MyCurren.html`에 일정·오늘·지식·커리큘럼·조정·재배치·분석·목표·설정·모바일 엔진 구현. 파일 130,295 bytes.
- **검증**: `node --check` 통과. HTTP 로컬 서버에서 실제 브라우저 열기 → 10개 화면 로딩, 직접 지정 시작 시각 보호(`st=570`), 완료 기록(`u=48`), 03:59/04:00 날짜 경계, 자가 점검(`tested=false`), 정리 대기 만료, XSS 이스케이프, 모바일 가로 스크롤 없음 확인.
- **미실행**: AI API 경로, PDF 업로드 실사용, 실제 드래그 앤 드롭, 타이머 장시간 사용.

## [2026-11-30] 운영 지침 우선 적용

- AI 런타임(`claude`)이 없거나 `claude.use()`가 거부되면 오류 없이 비활성화하고 규칙 기반 폴백.
- 시작 시각(`st`, `stDay`) 직접 입력 허용 + `manualTime:true`로 자동 변경 보호.
- 후속 Phase는 기존 파일을 통째로 덮어쓰지 않고 구간 편집, Phase 종료 시 문법 검사·동작 확인.
