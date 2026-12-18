# 단위 작업 명세서 — 클래스 신청 앱 (MVP)

> 총 가용 시간: 6시간 (계획 문서 포함)  
> 계획 문서 작성: ~1시간 → 구현 가용: ~5시간

## 작업 순서 개요

```
[1단계 — 로컬 구현]
W01 로컬 환경 확인 (Node.js + PostgreSQL)
  ↓
W02 DB 스키마 생성 + 샘플 데이터
  ↓
W03 Express 서버 기본 구조 + 보안 미들웨어
  ↓
W04 API 엔드포인트 (GET /api/classes, POST /api/register)
  ↓
W05 프론트엔드 (HTML/CSS/JS → API 호출)
  ↓
W06 로컬 통합 테스트

[2단계 — 클라우드 이식]
W07 Supabase DB 세팅 + 스키마·데이터 이식
  ↓
W08 Render 배포 (환경변수 설정)
  ↓
W09 프로덕션 테스트 + 최종 점검
```

---

## W01 — 로컬 환경 확인

**예상 시간**: 15분  
**완료 조건**: `node -v`, `psql -V` 모두 출력됨

### 작업 내용
1. Node.js LTS 설치 확인 (`node -v` ≥ 20)
   - 없으면: https://nodejs.org → LTS 다운로드·설치
2. PostgreSQL 설치 확인 (`psql -V`)
   - 없으면: https://www.postgresql.org/download/windows/ → 설치 (pgAdmin 포함)
3. `package.json` 초기화 + 패키지 설치
   ```
   npm init -y
   npm install express pg dotenv helmet cors express-rate-limit express-validator
   ```
4. `.env` 작성 (로컬 DB 정보)
5. `.env.example` 작성 (값 없는 키 목록)
6. `.gitignore`에 `.env`, `node_modules/` 추가 확인

---

## W02 — DB 스키마 생성 + 샘플 데이터

**예상 시간**: 20분  
**완료 조건**: `psql -U class_app -d class_signup -c "\dt"` → 테이블 2개 출력

### 작업 내용
1. 전용 DB role 생성 (`2_TECH_SPEC.md` §8 SQL 실행)
2. `db/schema.sql` 실행 → `classes`, `registrations` 테이블 생성
3. `db/seed.sql` 실행 → 샘플 클래스 3건 (A/B/C 각 1건) INSERT
4. 데이터 확인: `SELECT * FROM classes;`

```sql
-- db/seed.sql 샘플
INSERT INTO classes (level, title, description, datetime, capacity, location_type, region) VALUES
('A', '직접반 1기 — 나만의 타로 브랜드 만들기', '콘텐츠 제작부터 SNS 운영까지 직접 하는 반', '2027-02-01 10:00:00+09', 10, 'offline', '서울'),
('B', '제작위탁반 1기 — 운영에만 집중하기',   '콘텐츠·홍보 위탁, 커뮤니티 운영만 직접',   '2027-02-08 10:00:00+09',  8, 'online',  NULL),
('C', '올인원 컨설팅반 1기 — 전부 맡기기',    '기획부터 운영까지 전 과정 컨설팅',         '2027-02-15 10:00:00+09',  5, 'online',  NULL);
```

---

## W03 — Express 서버 기본 구조 + 보안 미들웨어

**예상 시간**: 30분  
**완료 조건**: `node server.js` 실행 → `GET /health` 200 응답

### 작업 내용
1. `pool.js` — PostgreSQL 연결 풀 (`pg.Pool`)
2. `middleware/security.js` — helmet, cors, rate-limit 적용
3. `server.js` — Express 앱, 미들웨어 연결, 정적 파일 서빙 (`public/`)
4. `GET /health` 엔드포인트 (서버 상태 확인용)
5. 에러 핸들러 미들웨어 (500 에러 처리)

---

## W04 — API 엔드포인트

**예상 시간**: 40분  
**완료 조건**: curl/Postman으로 두 엔드포인트 모두 정상 응답 확인

### GET /api/classes
- DB에서 `is_active = true` 클래스 조회
- `remaining = capacity - enrolled` 계산 후 응답에 포함
- 날짜 오름차순 정렬

### POST /api/register
- 입력 검증: `class_id` (UUID), `name` (1~50자)
- 원자적 트랜잭션 (`2_TECH_SPEC.md` §6 로직 그대로)
- 에러 케이스: 마감(409), 중복(409), 검증 실패(400), 서버 에러(500)

```bash
# 테스트 예시
curl http://localhost:3000/api/classes
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{"class_id":"...", "name":"홍길동"}'
```

---

## W05 — 프론트엔드

**예상 시간**: 60분  
**완료 조건**: 브라우저에서 클래스 카드 보임 + 신청 성공·실패 흐름 동작

### 작업 내용
1. `public/index.html` — 기본 레이아웃 (헤더, 카드 그리드)
2. `public/css/style.css` — 모바일 우선 반응형, 최소한의 깔끔한 디자인
3. `public/js/app.js`:
   - `loadClasses()` → `GET /api/classes` → 카드 렌더
   - 남은 자리 표시, 0이면 '마감' + 버튼 비활성
   - `register(classId, name)` → `POST /api/register`
   - 성공: 남은 자리 갱신 + 완료 메시지
   - 실패(full/duplicate): 메시지 표시
   - 중복 클릭 방지 (로딩 중 버튼 비활성)

### UI 카드 구성 요소
```
[레벨 뱃지] A / B / C
[제목]
[일시] 2027.02.01 (토) 10:00
[장소] 오프라인 · 서울   /   온라인
[정원] 10명 중 7명 남음
[이름 입력] ________________
[신청하기] 버튼  or  [마감] 뱃지
```

---

## W06 — 로컬 통합 테스트

**예상 시간**: 20분  
**완료 조건**: 아래 시나리오 모두 통과

| 시나리오 | 기대 결과 |
|---|---|
| 정상 신청 | 남은 자리 -1, 완료 메시지 |
| 새로고침 | 신청 데이터 유지 |
| 이름 미입력 신청 | 차단 (버튼 비활성 or 경고) |
| 중복 신청 (같은 이름·클래스) | '이미 신청하셨습니다' |
| 정원 꽉 찬 클래스 신청 | '마감' 표시, 버튼 비활성 |
| 탭 2개로 마지막 자리 동시 클릭 | 1명만 성공, 1명은 마감 메시지 |

---

## W07 — Supabase DB 세팅 + 이식

**예상 시간**: 20분  
**완료 조건**: Supabase에서 `SELECT * FROM classes` 정상 출력

### 작업 내용
1. Supabase 대시보드 → SQL Editor → `db/schema.sql` 실행
2. `db/seed.sql` 실행
3. `.env`의 DB 연결 정보를 Supabase 값으로 교체 후 로컬에서 테스트

> Supabase: Settings → Database → Connection String (URI) 복사

---

## W08 — Render 배포

**예상 시간**: 20분  
**완료 조건**: `https://xxx.onrender.com/health` 200 응답

### 작업 내용
1. Render 대시보드 → New Web Service → GitHub repo 연결
2. 설정:
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Environment**: 환경변수 입력 (Supabase DB 정보, CORS_ORIGIN)
3. 첫 배포 완료 후 `/health` 접속 확인
4. `CORS_ORIGIN`을 Render 앱 URL로 업데이트

---

## W09 — 프로덕션 테스트 + 최종 점검

**예상 시간**: 20분  
**완료 조건**: `4_FINAL_CHECKLIST.md` 모든 항목 ✅

### 작업 내용
1. 배포 URL에서 W06과 동일한 시나리오 테스트
2. 모바일(DevTools 또는 실기기) 레이아웃 확인
3. `docs/README.md` 작업 인덱스 ✅ 업데이트
4. `CLAUDE.md` 현재 상태 업데이트

---

## 시간 요약

| 작업 | 시간 |
|---|---|
| W01 환경 확인 | 15분 |
| W02 DB 스키마 | 20분 |
| W03 Express 기본 구조 | 30분 |
| W04 API 엔드포인트 | 40분 |
| W05 프론트엔드 | 60분 |
| W06 로컬 테스트 | 20분 |
| W07 Supabase 이식 | 20분 |
| W08 Render 배포 | 20분 |
| W09 최종 점검 | 20분 |
| **합계** | **~4시간 05분** |

> 계획 문서 포함 총 ~5시간 → 6시간 내 충분히 완료 가능
