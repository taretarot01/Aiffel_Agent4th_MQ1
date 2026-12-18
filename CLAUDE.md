# CLAUDE.md — 클래스 신청 앱

이 파일은 모든 Claude Code 세션이 작업 시작 전 반드시 읽어야 할 안내서다.

---

## 필수 선행 독서 (작업 전 반드시 확인)

세션 시작 시 아래 순서로 읽고 현재 상태를 파악한 뒤 작업을 시작한다.

1. [`docs/README.md`](docs/README.md) — 작업 인덱스, 현재 진행 상황
2. [`docs/1_PRD.md`](docs/1_PRD.md) — 제품 요구사항 (무엇을 만드는가)
3. [`docs/2_TECH_SPEC.md`](docs/2_TECH_SPEC.md) — 기술 스택, DB 스키마, 원자 함수
4. [`docs/3_WORK_UNITS.md`](docs/3_WORK_UNITS.md) — 단위 작업과 순서
5. [`docs/4_FINAL_CHECKLIST.md`](docs/4_FINAL_CHECKLIST.md) — MVP 완성 기준

세션이 끝나면 `docs/README.md`의 작업 인덱스 상태를 업데이트한다.

---

## 프로젝트 핵심 규칙

### 절대 금지
- 코드에 Supabase service role key, 비밀 토큰 하드코딩 ❌
- `config.js` 또는 키 파일을 git에 커밋 ❌
- 유료 서비스 도입 ❌

### MVP 범위 외 (이번에 만들지 않음)
- 컨디션 레벨 테스트 (STEP01~04)
- 로그인 / 회원 인증
- 결제
- 후기·리뷰

### 정원 제어 원칙
- 반드시 PostgreSQL 원자 함수 `register_for_class`를 통해 신청 처리
- 클라이언트에서 `classes.enrolled`를 직접 UPDATE하지 않음
- 클라이언트에서 `registrations`를 직접 INSERT하지 않음

---

## 스택 요약

| 계층 | 선택 |
|---|---|
| DB / API | Supabase (free tier) |
| Frontend | Vanilla HTML/CSS/JS |
| 배포 | GitHub Pages |

---

## 환경변수

| 변수 | 용도 |
|---|---|
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_ANON_KEY` | public anon key (RLS로 보호, 공개 가능) |

> `src/js/config.js`에 저장, `.gitignore`에 포함됨.  
> `.env.example` 참고.

---

## 현재 프로젝트 상태

> 이 항목은 각 세션이 완료될 때마다 업데이트한다.

- [x] 계획 문서 작성 완료
- [ ] DB 구축 (W01, W02)
- [ ] 프론트엔드 개발 (W03~W06)
- [ ] 테스트 (W07)
- [ ] 배포 (W08, W09)
