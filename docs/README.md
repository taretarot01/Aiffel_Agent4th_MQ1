# 작업 문서 목록 & 인덱스

## 프로젝트 개요

**클래스 신청 앱 MVP** — 타로&웰니스 수익화 클래스 신청 웹 앱

- 스택: Supabase (DB) + Vanilla HTML/JS (Frontend) + GitHub Pages (배포)
- 목표: 클래스 목록 조회 + 이름으로 신청 + 정원 초과 방지

---

## 문서 목록

| 파일 | 용도 |
|---|---|
| [1_PRD.md](1_PRD.md) | 제품 요구사항 — 무엇을 만드는가, 범위, 사용자 흐름 |
| [2_TECH_SPEC.md](2_TECH_SPEC.md) | 기술명세 — 스택, DB 스키마, RLS, 원자 함수, 파일 구조 |
| [3_WORK_UNITS.md](3_WORK_UNITS.md) | 단위 작업 — W01~W09, 순서, 예상 시간, 완료 조건 |
| [4_FINAL_CHECKLIST.md](4_FINAL_CHECKLIST.md) | 최종 체크리스트 — MVP 완성 판단 기준 |

---

## 작업 인덱스 (진행 상황)

| 작업 | 담당 세션 | 상태 |
|---|---|---|
| W00 계획 문서 작성 | 세션 1 | ✅ 완료 |
| W01 DB 테이블 생성 | 세션 2 | ⬜ 대기 |
| W02 PostgreSQL 함수 | 세션 2 | ⬜ 대기 |
| W03 프론트 기본 구조 | 세션 2 | ⬜ 대기 |
| W04 Supabase 연동 | 세션 2 | ⬜ 대기 |
| W05 카드 UI | 세션 2 | ⬜ 대기 |
| W06 신청 로직 | 세션 2 | ⬜ 대기 |
| W07 테스트 | 세션 2 | ⬜ 대기 |
| W08 배포 | 세션 2 | ⬜ 대기 |
| W09 최종 점검 | 세션 2 | ⬜ 대기 |

> 세션 시작 시 이 표를 업데이트하고 `CLAUDE.md`에 명시된 문서를 먼저 읽을 것.

---

## 핵심 결정 사항

| 항목 | 결정 |
|---|---|
| 정원 제어 | PostgreSQL 원자 UPDATE (`enrolled < capacity`) |
| 인증 | MVP에서 제외 |
| 비밀값 관리 | anon key만 사용 (공개 가능), service key 코드 금지 |
| 배포 | GitHub Pages (무료) |
