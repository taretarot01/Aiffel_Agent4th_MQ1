# 단위 작업 명세서 — 클래스 신청 앱 (MVP)

> 총 가용 시간: 6시간 (계획 문서 포함)  
> 계획 문서 작성: ~1시간 → 구현 가용: ~5시간

## 작업 순서 개요

```
W01 DB 테이블 생성
  ↓
W02 PostgreSQL 함수 작성
  ↓
W03 프론트 기본 구조 (HTML/CSS)
  ↓
W04 Supabase 클라이언트 연동 + 클래스 목록 표시
  ↓
W05 클래스 카드 UI (남은 자리 · 마감 표시)
  ↓
W06 신청 폼 + 원자 신청 로직
  ↓
W07 테스트 (동시 신청 시나리오)
  ↓
W08 GitHub Pages 배포
  ↓
W09 최종 점검
```

---

## W01 — DB 테이블 생성

**예상 시간**: 20분  
**완료 조건**: Supabase에서 `classes`, `registrations` 테이블 존재 확인

### 작업 내용
1. Supabase SQL Editor에서 `2_TECH_SPEC.md` §4 스키마 실행
2. RLS 정책 적용 (§5)
3. 샘플 클래스 데이터 3건 INSERT (각 레벨별 1건)

```sql
-- 샘플 데이터
INSERT INTO classes (level, title, description, datetime, capacity, location_type, region) VALUES
('A', '직접반 1기 — 나만의 타로 브랜드 만들기', '콘텐츠 제작부터 SNS 운영까지 직접 하는 반', '2027-02-01 10:00:00+09', 10, 'offline', '서울'),
('B', '제작위탁반 1기 — 운영에만 집중하기', '콘텐츠·홍보 위탁, 커뮤니티 운영만 직접', '2027-02-08 10:00:00+09', 8, 'online', null),
('C', '올인원 컨설팅반 1기 — 전부 맡기기', '기획부터 운영까지 전 과정 컨설팅', '2027-02-15 10:00:00+09', 5, 'online', null);
```

---

## W02 — PostgreSQL 원자 함수 작성

**예상 시간**: 20분  
**완료 조건**: `select register_for_class('클래스id', '테스트')` 실행 시 성공 JSON 반환

### 작업 내용
1. `2_TECH_SPEC.md` §6 함수를 Supabase SQL Editor에서 실행
2. 함수 테스트:
   - 정상 신청 → `{"success": true, ...}` 확인
   - 정원 초과 신청 → `{"success": false, "error": "full"}` 확인

---

## W03 — 프론트 기본 구조

**예상 시간**: 30분  
**완료 조건**: `index.html` 브라우저에서 열리고 기본 레이아웃 보임

### 작업 내용
1. `src/index.html` 생성 (헤더, 클래스 목록 컨테이너, 푸터)
2. `src/css/style.css` 생성 (반응형, 모바일 우선)
3. `src/js/config.js` 생성 (Supabase URL + anon key — gitignore 추가)
4. `.env.example` 작성

### UI 구성 요소
```
[헤더] 로고/타이틀
[클래스 목록] 카드 그리드
  └─ [클래스 카드] 레벨 뱃지 / 제목 / 일시 / 장소 / 남은 자리 / 신청 폼
[푸터]
```

---

## W04 — Supabase 클라이언트 연동 + 클래스 목록 표시

**예상 시간**: 40분  
**완료 조건**: 페이지 로드 시 Supabase에서 클래스 데이터를 가져와 카드로 렌더

### 작업 내용
1. `src/js/supabase.js` — Supabase 클라이언트 초기화
2. `src/js/classes.js` — `loadClasses()` 함수 작성
   - `supabase.from('classes').select('*').eq('is_active', true)` 호출
   - 결과를 DOM 카드로 렌더
3. 로딩 스피너 처리
4. 에러 처리 (네트워크 오류 등)

---

## W05 — 클래스 카드 UI (남은 자리 · 마감 표시)

**예상 시간**: 30분  
**완료 조건**: 남은 자리 수 표시, 0자리면 '마감' 뱃지 + 신청 버튼 비활성화

### 작업 내용
1. 남은 자리 계산: `capacity - enrolled`
2. 조건별 UI:
   - 남은 자리 > 0: "남은 자리: N석" (녹색)
   - 남은 자리 = 0: "마감" 뱃지 (빨간), 신청 버튼 `disabled`
3. 레벨별 카드 색상 구분 (A/B/C)

---

## W06 — 신청 폼 + 원자 신청 로직

**예상 시간**: 40분  
**완료 조건**: 이름 입력 → 신청 클릭 → Supabase rpc 호출 → 성공/실패 메시지 표시

### 작업 내용
1. `src/js/register.js` — `registerForClass(classId, name)` 함수 작성
2. 신청 흐름:
   ```
   버튼 클릭
     → 이름 유효성 검사 (빈 값 차단)
     → 버튼 로딩 상태
     → supabase.rpc('register_for_class', {p_class_id, p_name})
     → 성공: 남은 자리 갱신 + 완료 메시지
     → 실패(full): '마감되었습니다' 표시 + 카드 마감 처리
     → 실패(기타): 에러 메시지
   ```
3. 중복 클릭 방지 (신청 중 버튼 비활성화)

---

## W07 — 테스트

**예상 시간**: 30분  
**완료 조건**: 모든 체크리스트 통과 (`4_FINAL_CHECKLIST.md`)

### 테스트 시나리오
1. 정상 신청 → 남은 자리 감소 확인
2. 정원 초과 신청 → 마감 표시 확인
3. 새로고침 후 신청 데이터 유지 확인
4. 이름 미입력 신청 차단 확인
5. (가능하면) 브라우저 탭 2개로 동시 마지막 자리 클릭 테스트

---

## W08 — GitHub Pages 배포

**예상 시간**: 20분  
**완료 조건**: `https://[username].github.io/Aiffel_Agent4th_MQ1/` 접속 가능

### 작업 내용
1. `src/js/config.js`는 gitignore → Supabase URL/anon key를 `index.html` 인라인 `<script>`로 직접 주입하거나,  
   또는 `config.js`를 별도로 GitHub Pages에 올리는 방식 결정
   > anon key는 공개해도 RLS로 보호되므로 직접 코드에 넣어도 안전함
2. GitHub Pages 설정: Settings → Pages → Source: `/(root)` 또는 `/src`
3. 첫 배포 후 접속 확인

---

## W09 — 최종 점검

**예상 시간**: 20분  
**완료 조건**: `4_FINAL_CHECKLIST.md` 모든 항목 ✅

---

## 시간 요약

| 작업 | 시간 |
|---|---|
| W01 DB 테이블 | 20분 |
| W02 PostgreSQL 함수 | 20분 |
| W03 프론트 기본 구조 | 30분 |
| W04 Supabase 연동 | 40분 |
| W05 카드 UI | 30분 |
| W06 신청 로직 | 40분 |
| W07 테스트 | 30분 |
| W08 배포 | 20분 |
| W09 최종 점검 | 20분 |
| **합계** | **~4시간 50분** |

> 계획 문서 포함 총 ~6시간 → 타이트하지만 달성 가능
