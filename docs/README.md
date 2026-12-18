# 작업 문서 목록 & 인덱스

## 프로젝트 개요

**클래스 신청 앱 MVP** — 타로&웰니스 수익화 클래스 신청 웹 앱

- 1단계: Node.js + Express + PostgreSQL (로컬)
- 2단계: Render (백엔드) + Supabase (DB) 이식
- 목표: 클래스 목록 조회 + 이름으로 신청 + 정원 초과 방지 + 기본 보안

---

## 문서 목록

| 파일 | 용도 |
|---|---|
| [1_PRD.md](1_PRD.md) | 제품 요구사항 — 무엇을 만드는가, 범위, 사용자 흐름 |
| [2_TECH_SPEC.md](2_TECH_SPEC.md) | 기술명세 — 스택, DB 스키마, API, 원자 트랜잭션, 보안 |
| [3_WORK_UNITS.md](3_WORK_UNITS.md) | 단위 작업 — W01~W09, 순서, 예상 시간, 완료 조건 |
| [4_FINAL_CHECKLIST.md](4_FINAL_CHECKLIST.md) | 최종 체크리스트 — MVP 완성 판단 기준 |

---

## 작업 인덱스 (진행 상황)

| 작업 | 담당 세션 | 상태 |
|---|---|---|
| W00 계획 문서 작성 | 세션 1 | ✅ 완료 |
| W01 로컬 환경 확인 (Node.js + PostgreSQL) | 세션 2 | ⬜ 대기 |
| W02 DB 스키마 + 샘플 데이터 | 세션 2 | ⬜ 대기 |
| W03 Express 서버 기본 구조 + 보안 미들웨어 | 세션 2 | ⬜ 대기 |
| W04 API 엔드포인트 (GET·POST) | 세션 2 | ⬜ 대기 |
| W05 프론트엔드 (HTML/CSS/JS) | 세션 2 | ⬜ 대기 |
| W06 로컬 통합 테스트 | 세션 2 | ⬜ 대기 |
| W07 Supabase DB 이식 | 세션 2 | ⬜ 대기 |
| W08 Render 배포 | 세션 2 | ⬜ 대기 |
| W09 프로덕션 테스트 + 최종 점검 | 세션 2 | ⬜ 대기 |

> 세션 시작 시 이 표를 업데이트하고 `CLAUDE.md`에 명시된 문서를 먼저 읽을 것.

---

## 핵심 결정 사항

| 항목 | 결정 |
|---|---|
| 로컬 백엔드 | Node.js LTS + Express |
| 로컬 DB | PostgreSQL (직설치), 전용 role 사용 |
| 프로덕션 백엔드 | Render Free Web Service |
| 프로덕션 DB | Supabase Free tier |
| 정원 제어 | PostgreSQL 트랜잭션 (BEGIN/UPDATE WHERE enrolled < capacity/INSERT/COMMIT) |
| 중복 방지 | UNIQUE(class_id, applicant_name) + 에러 코드 처리 |
| 보안 패키지 | helmet · cors · express-rate-limit · express-validator |
| 비밀값 관리 | .env (gitignore), Render 환경변수 대시보드 |
| MVP 범위 외 | 컨디션 테스트, 로그인, 결제, 화려한 디자인 |
