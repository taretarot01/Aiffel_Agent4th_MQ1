# 최종 프로젝트 체크리스트 — 클래스 신청 앱 (MVP)

> 모든 항목을 ✅로 채워야 MVP 완성으로 인정.  
> 각 세션이 끝날 때마다 완료된 항목에 체크.

---

## 로컬 환경

- [ ] Node.js LTS (v20+) 설치 확인 (`node -v`)
- [ ] PostgreSQL 설치 확인 (`psql -V`)
- [ ] `npm install` 완료 (node_modules 존재)
- [ ] `.env` 파일 존재 (로컬 DB 연결 정보)
- [ ] `.env`가 `.gitignore`에 포함됨
- [ ] `node_modules/`가 `.gitignore`에 포함됨

---

## DB (로컬 PostgreSQL)

- [ ] `class_signup` 데이터베이스 생성
- [ ] `class_app` 전용 role 생성 (슈퍼유저 아님)
- [ ] `class_app`에 최소 권한만 부여 (SELECT, INSERT, UPDATE)
- [ ] `classes` 테이블 생성
- [ ] `registrations` 테이블 생성 (UNIQUE 제약 포함)
- [ ] 샘플 클래스 3건 (A/B/C) INSERT 완료
- [ ] 직접 `psql`로 데이터 확인

---

## 백엔드 (Express)

- [ ] `server.js` 실행 → `GET /health` 200 응답
- [ ] `pool.js` PostgreSQL 연결 성공
- [ ] `helmet` 미들웨어 적용 (HTTP 보안 헤더)
- [ ] `cors` 미들웨어 적용 (CORS_ORIGIN 환경변수 사용)
- [ ] `express-rate-limit` 적용 (IP당 15분/20회)
- [ ] 에러 핸들러 미들웨어 존재 (500 처리)

---

## API — GET /api/classes

- [ ] 클래스 목록 반환 (is_active = true 만)
- [ ] `remaining` 필드 포함 (`capacity - enrolled`)
- [ ] 날짜 오름차순 정렬

---

## API — POST /api/register

- [ ] `class_id` UUID 형식 검증
- [ ] `name` 길이·형식 검증 (1~50자)
- [ ] 원자적 트랜잭션 (BEGIN / UPDATE / INSERT / COMMIT)
- [ ] 마감 시 409 `{"error": "full"}` 반환
- [ ] 중복 신청 시 409 `{"error": "duplicate"}` 반환
- [ ] 검증 실패 시 400 반환
- [ ] 모든 쿼리 파라미터화 (`$1, $2`) — SQL 인젝션 방지

---

## 프론트엔드

- [ ] `index.html` 존재, 브라우저에서 열림
- [ ] 클래스 카드에 레벨·제목·일시·장소·남은 자리 표시
- [ ] 온라인 클래스: 지역 없음 / 오프라인: 지역 표시
- [ ] 로딩 중 스피너 표시
- [ ] 이름 미입력 시 신청 차단
- [ ] 신청 버튼 클릭 → POST /api/register 호출
- [ ] 신청 성공 → 남은 자리 갱신 + 완료 메시지
- [ ] 신청 중 버튼 비활성 (중복 클릭 방지)
- [ ] 남은 자리 0 → '마감' 표시 + 버튼 disabled
- [ ] 마감 메시지 · 중복 메시지 각각 표시
- [ ] 모바일 반응형 (375px 기준)

---

## 로컬 통합 테스트

- [ ] 정상 신청 → 남은 자리 감소 확인
- [ ] 새로고침 후 신청 데이터 유지
- [ ] 중복 신청 → '이미 신청하셨습니다'
- [ ] 정원 초과 → '마감'
- [ ] 탭 2개로 마지막 자리 동시 클릭 → 1명만 성공

---

## Supabase 이식

- [ ] Supabase에 `schema.sql` 적용 완료
- [ ] Supabase에 `seed.sql` 적용 완료
- [ ] 로컬 `.env` Supabase 연결 정보로 교체 후 API 테스트 통과

---

## Render 배포

- [ ] Render Web Service 생성 + GitHub repo 연결
- [ ] Build Command: `npm install`
- [ ] Start Command: `node server.js`
- [ ] 환경변수 Render 대시보드에서 설정 (코드에 없음)
- [ ] `GET /health` 200 응답 (배포 URL)
- [ ] `CORS_ORIGIN` Render 앱 URL로 설정

---

## 프로덕션 테스트

- [ ] 클래스 목록 조회 (배포 URL)
- [ ] 신청 성공 (배포 URL)
- [ ] 새로고침 후 데이터 유지 (배포 URL)
- [ ] 마감 처리 (배포 URL)
- [ ] 모바일 레이아웃 확인

---

## 보안 최종 확인

- [ ] 코드에 DB 비밀번호 하드코딩 없음
- [ ] 코드에 Supabase 비밀 키 하드코딩 없음
- [ ] `.env` GitHub에 푸시되지 않음 (`git log` 확인)
- [ ] Rate limit 동작 확인 (20회 초과 시 429 응답)

---

## 문서

- [ ] `docs/1_PRD.md` 완성
- [ ] `docs/2_TECH_SPEC.md` 완성
- [ ] `docs/3_WORK_UNITS.md` 완성
- [ ] `docs/4_FINAL_CHECKLIST.md` 완성
- [ ] `docs/README.md` 작업 인덱스 ✅ 업데이트
- [ ] `CLAUDE.md` 현재 상태 업데이트

---

## MVP 완성 선언 조건

위 모든 항목 ✅ + 아래 최종 확인:

> **"배포된 URL에서 클래스 카드를 보고, 이름을 입력해 신청하면 남은 자리가 줄고,  
> 새로고침해도 그 상태가 유지되며, 정원이 차면 마감을 보여준다."**

이 문장이 사실이면 MVP 완성.
