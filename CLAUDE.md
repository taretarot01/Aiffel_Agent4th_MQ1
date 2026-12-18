# CLAUDE.md — 클래스 신청 앱

이 파일은 모든 Claude Code 세션이 작업 시작 전 반드시 읽어야 할 안내서다.

---

## 필수 선행 독서 (작업 전 반드시 확인)

세션 시작 시 아래 순서로 읽고 현재 상태를 파악한 뒤 작업을 시작한다.

1. [`docs/README.md`](docs/README.md) — 작업 인덱스, 현재 진행 상황
2. [`docs/1_PRD.md`](docs/1_PRD.md) — 제품 요구사항 (무엇을 만드는가, MVP 범위)
3. [`docs/2_TECH_SPEC.md`](docs/2_TECH_SPEC.md) — 기술 스택, DB 스키마, API, 보안
4. [`docs/3_WORK_UNITS.md`](docs/3_WORK_UNITS.md) — 단위 작업과 순서
5. [`docs/4_FINAL_CHECKLIST.md`](docs/4_FINAL_CHECKLIST.md) — MVP 완성 기준

세션이 끝나면 `docs/README.md`의 작업 인덱스 상태를 업데이트한다.

---

## 아키텍처 요약

```
[로컬 개발]
브라우저 → Express (localhost:3000) → PostgreSQL (로컬)

[프로덕션]
브라우저 → Render Web Service (Express) → Supabase (PostgreSQL)
```

환경변수 (.env)만 교체하면 코드 변경 없이 로컬 ↔ 클라우드 전환.

---

## 절대 금지 사항

- 코드에 DB 비밀번호·API 키 하드코딩 ❌
- `.env` 파일을 git에 커밋 ❌
- 유료 서비스 도입 ❌
- 클라이언트(브라우저)에서 DB에 직접 접속 ❌ (반드시 Express API 경유)
- `UPDATE classes SET enrolled = ...` 클라이언트에서 직접 호출 ❌

---

## MVP 범위 외 (이번에 만들지 않음)

- 컨디션 레벨 테스트
- 로그인 / 회원 가입 / 인증
- 결제
- 화려한 프론트엔드 디자인

---

## 정원 제어 원칙

```
반드시 트랜잭션으로:
BEGIN
  UPDATE classes SET enrolled = enrolled + 1
  WHERE id = $1 AND enrolled < capacity AND is_active = true
  → rowCount = 0이면 ROLLBACK + 409 full
  INSERT INTO registrations ...
  → 23505 에러면 ROLLBACK + 409 duplicate
COMMIT
```

---

## 보안 체크포인트

- 모든 SQL 쿼리: 파라미터화 (`$1, $2`)
- 입력값: express-validator로 검증 (name: 1~50자, class_id: UUID)
- Rate limit: IP당 15분/20회
- CORS: `CORS_ORIGIN` 환경변수로 허용 도메인 제한
- PostgreSQL: `class_app` 전용 role (슈퍼유저 아님)

---

## 환경변수 목록 (.env.example 참고)

```
DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
PORT
CORS_ORIGIN
```

---

## 현재 프로젝트 상태

> 이 항목은 각 세션이 완료될 때마다 업데이트한다.

- [x] 계획 문서 작성 완료 (W00)
- [ ] 로컬 환경 + DB 구축 (W01, W02)
- [ ] Express 서버 + API (W03, W04)
- [ ] 프론트엔드 (W05)
- [ ] 로컬 통합 테스트 (W06)
- [ ] Supabase 이식 (W07)
- [ ] Render 배포 + 최종 점검 (W08, W09)
