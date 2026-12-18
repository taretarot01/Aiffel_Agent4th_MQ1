# 기술명세서 — 클래스 신청 앱 (MVP)

## 1. 스택

| 계층 | 로컬 | 프로덕션 |
|---|---|---|
| Frontend | Vanilla HTML/CSS/JS | 동일 (Express가 정적 파일 서빙) |
| Backend | Node.js LTS + Express | Render Free Web Service |
| DB | PostgreSQL (직설치) | Supabase (PostgreSQL 호환) |
| 보안 미들웨어 | helmet · cors · express-rate-limit · express-validator | 동일 |

> **이식 원칙**: DB 연결 정보만 `.env`에서 바꾸면 코드 변경 없이 로컬 → 클라우드 전환.

## 2. 파일 구조

```
09-class-signup/
├── CLAUDE.md
├── docs/
│   ├── README.md
│   ├── 1_PRD.md
│   ├── 2_TECH_SPEC.md
│   ├── 3_WORK_UNITS.md
│   └── 4_FINAL_CHECKLIST.md
├── db/
│   ├── schema.sql          ← 테이블·인덱스 정의
│   └── seed.sql            ← 샘플 클래스 3건
├── middleware/
│   └── security.js         ← helmet, cors, rate-limit, validator
├── routes/
│   └── classes.js          ← /api/classes, /api/register
├── public/                 ← 정적 프론트엔드 (Express가 서빙)
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── pool.js                 ← PostgreSQL 연결 풀
├── server.js               ← Express 진입점
├── .env                    ← 실제 비밀값 (gitignore)
├── .env.example            ← 키 목록만 (값 없음)
├── .gitignore
└── package.json
```

## 3. 환경변수 (.env)

```
# 로컬 개발
DB_HOST=localhost
DB_PORT=5432
DB_NAME=class_signup
DB_USER=class_app          # 슈퍼유저 아닌 전용 role
DB_PASSWORD=...
PORT=3000
CORS_ORIGIN=http://localhost:3000

# 프로덕션 (Render + Supabase)
# DB_HOST=db.xxxx.supabase.co
# DB_PORT=5432
# DB_NAME=postgres
# DB_USER=postgres
# DB_PASSWORD=...
# CORS_ORIGIN=https://your-render-app.onrender.com
```

## 4. DB 스키마

### 4-1. `classes` 테이블

```sql
CREATE TABLE classes (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  level         TEXT NOT NULL CHECK (level IN ('A', 'B', 'C')),
  title         TEXT NOT NULL,
  description   TEXT,
  datetime      TIMESTAMPTZ NOT NULL,
  capacity      INT NOT NULL CHECK (capacity > 0),
  enrolled      INT NOT NULL DEFAULT 0 CHECK (enrolled >= 0),
  location_type TEXT NOT NULL CHECK (location_type IN ('online', 'offline')),
  region        TEXT,
  is_active     BOOLEAN NOT NULL DEFAULT TRUE,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### 4-2. `registrations` 테이블

```sql
CREATE TABLE registrations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  class_id        UUID NOT NULL REFERENCES classes(id),
  applicant_name  TEXT NOT NULL,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (class_id, applicant_name)   -- 중복 신청 방지
);
```

### 4-3. 인덱스

```sql
CREATE INDEX idx_registrations_class_id ON registrations(class_id);
```

## 5. API 명세

### GET /api/classes

클래스 목록 반환 (is_active = true 만).

**Response 200**
```json
[
  {
    "id": "uuid",
    "level": "A",
    "title": "직접반 1기",
    "description": "...",
    "datetime": "2027-02-01T01:00:00.000Z",
    "capacity": 10,
    "enrolled": 3,
    "remaining": 7,
    "location_type": "offline",
    "region": "서울"
  }
]
```

### POST /api/register

신청 처리 (원자적).

**Request Body**
```json
{ "class_id": "uuid", "name": "홍길동" }
```

**Response 200 — 성공**
```json
{ "success": true }
```

**Response 409 — 정원 마감 또는 중복 신청**
```json
{ "success": false, "error": "full" }
{ "success": false, "error": "duplicate" }
```

**Response 400 — 입력값 오류**
```json
{ "success": false, "error": "validation", "detail": "..." }
```

## 6. 정원 제어 — 원자적 트랜잭션

```javascript
// routes/classes.js — POST /api/register 핵심 로직
const client = await pool.connect();
try {
  await client.query('BEGIN');

  // 1. 원자적 업데이트: enrolled < capacity 조건이 경쟁 방지 핵심
  const result = await client.query(`
    UPDATE classes
    SET    enrolled = enrolled + 1
    WHERE  id = $1
      AND  enrolled < capacity
      AND  is_active = true
  `, [classId]);

  if (result.rowCount === 0) {
    await client.query('ROLLBACK');
    return res.status(409).json({ success: false, error: 'full' });
  }

  // 2. 신청 기록 저장 (중복이면 unique constraint가 에러 발생)
  await client.query(
    'INSERT INTO registrations (class_id, applicant_name) VALUES ($1, $2)',
    [classId, name]
  );

  await client.query('COMMIT');
  res.json({ success: true });

} catch (err) {
  await client.query('ROLLBACK');
  if (err.code === '23505') {  // unique violation
    return res.status(409).json({ success: false, error: 'duplicate' });
  }
  throw err;
} finally {
  client.release();
}
```

**왜 안전한가**: PostgreSQL 트랜잭션 + 행 단위 잠금. `enrolled < capacity` 조건이 같은 행의 동시 트랜잭션 중 하나만 성공하게 함.  
모든 쿼리는 `$1, $2` 파라미터화 → SQL 인젝션 불가.

## 7. 보안 미들웨어 (middleware/security.js)

```javascript
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';

export const securityMiddleware = [
  helmet(),                          // HTTP 보안 헤더 (XSS, clickjacking 등)
  cors({ origin: process.env.CORS_ORIGIN }),  // 허용 도메인만
  rateLimit({
    windowMs: 15 * 60 * 1000,       // 15분
    max: 20,                         // IP당 최대 20회
    message: { error: 'too_many_requests' }
  })
];
```

**입력값 검증** (express-validator):
- `name`: 1~50자, 문자·공백만 허용
- `class_id`: UUID 형식 확인

## 8. 로컬 PostgreSQL 설정

```sql
-- psql -U postgres 로 접속 후 실행
CREATE DATABASE class_signup;
CREATE USER class_app WITH PASSWORD '안전한비밀번호';
GRANT CONNECT ON DATABASE class_signup TO class_app;
\c class_signup
GRANT USAGE ON SCHEMA public TO class_app;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO class_app;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO class_app;
```

슈퍼유저(`postgres`)는 앱에서 직접 사용하지 않음 → 최소 권한 원칙.

## 9. Render 배포 설정

- **Build Command**: `npm install`
- **Start Command**: `node server.js`
- **Environment Variables**: Render 대시보드에서 직접 입력 (코드에 없음)
- **Health Check**: `GET /health` 엔드포인트 추가 (서버 살아있음 확인용)

## 10. Supabase 이식 시 주의사항

- Supabase는 PostgreSQL 15+ → 스키마 그대로 호환
- Supabase에서는 **direct connection** (port 5432) 사용 (Supabase Pooler도 가능)
- RLS: 앱이 DB에 직접 접속하므로 RLS 불필요 (서버사이드에서 접근 제어)
- Supabase 대시보드 → Settings → Database → Connection string 복사하여 `.env` 적용
