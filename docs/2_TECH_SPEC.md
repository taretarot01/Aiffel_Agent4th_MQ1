# 기술명세서 — 클래스 신청 앱 (MVP)

## 1. 스택

| 계층 | 선택 | 버전/플랜 | 이유 |
|---|---|---|---|
| DB / API | Supabase | Free tier | 무료, PostgreSQL, RLS, JS SDK |
| Frontend | Vanilla HTML/CSS/JS | ES2020+ | 빌드 불필요, GitHub Pages 직배포 |
| 배포 | GitHub Pages | 무료 | repo 이미 연결됨 |

## 2. 파일 구조

```
09-class-signup/
├── CLAUDE.md              ← 세션 필수 선행 독서 안내
├── docs/
│   ├── README.md
│   ├── 1_PRD.md
│   ├── 2_TECH_SPEC.md
│   ├── 3_WORK_UNITS.md
│   └── 4_FINAL_CHECKLIST.md
├── src/
│   ├── index.html         ← 진입점
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── supabase.js    ← Supabase 클라이언트 초기화
│       ├── classes.js     ← 클래스 목록 로드·렌더
│       └── register.js    ← 신청 처리 로직
├── .env.example           ← 환경변수 예시 (실제값 없음)
├── README.md
└── .gitignore
```

> **배포**: `src/` 폴더를 GitHub Pages root로 설정하거나, 루트에 index.html을 두고 배포.  
> GitHub Pages 무료 플랜은 단일 폴더 서빙이므로 최종 배포 시 `src/` 내용을 루트로 올림.

## 3. 환경변수

| 변수 | 용도 |
|---|---|
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_ANON_KEY` | Supabase public anon key (공개 가능, RLS로 보호) |

> anon key는 클라이언트 JS에 포함돼도 안전함. RLS 정책이 접근 범위를 제한함.  
> 코드에 직접 하드코딩 대신 `config.js` (gitignore 처리)에 분리.

## 4. DB 스키마

### 4-1. `classes` 테이블

```sql
CREATE TABLE classes (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  level         text NOT NULL CHECK (level IN ('A', 'B', 'C')),
  title         text NOT NULL,
  description   text,
  datetime      timestamptz NOT NULL,
  capacity      int NOT NULL CHECK (capacity > 0),
  enrolled      int NOT NULL DEFAULT 0 CHECK (enrolled >= 0),
  location_type text NOT NULL CHECK (location_type IN ('online', 'offline')),
  region        text,                        -- offline만 사용
  is_active     boolean NOT NULL DEFAULT true,
  created_at    timestamptz DEFAULT now()
);
```

### 4-2. `registrations` 테이블

```sql
CREATE TABLE registrations (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  class_id        uuid NOT NULL REFERENCES classes(id),
  applicant_name  text NOT NULL,
  created_at      timestamptz DEFAULT now()
);
```

## 5. RLS 정책

```sql
-- classes: 누구나 읽기 가능
ALTER TABLE classes ENABLE ROW LEVEL SECURITY;
CREATE POLICY "public read classes"
  ON classes FOR SELECT USING (true);

-- registrations: 직접 INSERT 불가 (함수를 통해서만)
ALTER TABLE registrations ENABLE ROW LEVEL SECURITY;
-- 정책 없음 → anon은 접근 불가, SECURITY DEFINER 함수만 접근
```

## 6. 정원 제어 — 원자적 PostgreSQL 함수

```sql
CREATE OR REPLACE FUNCTION register_for_class(
  p_class_id uuid,
  p_name     text
)
RETURNS json
LANGUAGE plpgsql
SECURITY DEFINER   -- RLS 우회, 함수 소유자 권한으로 실행
AS $$
DECLARE
  v_rows_updated int;
  v_reg_id       uuid;
BEGIN
  -- 1. 원자적 업데이트: enrolled < capacity 조건이 경쟁 방지 핵심
  UPDATE classes
  SET    enrolled = enrolled + 1
  WHERE  id = p_class_id
    AND  enrolled < capacity
    AND  is_active = true;

  GET DIAGNOSTICS v_rows_updated = ROW_COUNT;

  -- 2. 업데이트된 행 없음 → 마감
  IF v_rows_updated = 0 THEN
    RETURN json_build_object('success', false, 'error', 'full');
  END IF;

  -- 3. 신청 기록 저장
  INSERT INTO registrations (class_id, applicant_name)
  VALUES (p_class_id, p_name)
  RETURNING id INTO v_reg_id;

  RETURN json_build_object('success', true, 'registration_id', v_reg_id);

EXCEPTION WHEN OTHERS THEN
  RETURN json_build_object('success', false, 'error', SQLERRM);
END;
$$;
```

**왜 안전한가**: PostgreSQL의 UPDATE는 행 단위 잠금을 사용. `enrolled < capacity` 조건이 같은 행에 동시 접근하는 모든 트랜잭션 중 하나만 성공하게 함. Edge Function 없이 DB 단에서 완전히 해결.

## 7. 프론트엔드 — Supabase 호출 패턴

```javascript
// 클래스 목록 조회
const { data: classes } = await supabase
  .from('classes')
  .select('*')
  .eq('is_active', true)
  .order('datetime', { ascending: true });

// 신청 (원자 함수 호출)
const { data, error } = await supabase.rpc('register_for_class', {
  p_class_id: classId,
  p_name: applicantName
});

if (!data.success) {
  // data.error === 'full' → '마감' 처리
}
```

## 8. 보안 체크리스트

- [ ] `config.js` → `.gitignore`에 추가
- [ ] RLS 활성화 확인 (classes, registrations 모두)
- [ ] `register_for_class` 함수의 `SECURITY DEFINER` 소유자 확인
- [ ] anon key로 `registrations` 직접 INSERT 불가 확인
