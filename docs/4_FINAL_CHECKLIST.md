# 최종 프로젝트 체크리스트 — 클래스 신청 앱 (MVP)

> 모든 항목을 ✅로 채워야 MVP 완성으로 인정.  
> 각 세션이 끝날 때마다 완료된 항목에 체크.

---

## DB / Supabase

- [ ] `classes` 테이블 생성 완료
- [ ] `registrations` 테이블 생성 완료
- [ ] `classes` RLS 활성화 + public SELECT 정책 적용
- [ ] `registrations` RLS 활성화 (직접 INSERT 차단)
- [ ] `register_for_class` PostgreSQL 함수 생성 완료
- [ ] 함수 테스트: 정상 신청 → `{"success": true}` 반환
- [ ] 함수 테스트: 정원 초과 → `{"success": false, "error": "full"}` 반환
- [ ] 샘플 클래스 3건 (A/B/C 각 1개) 등록 완료
- [ ] anon key로 `registrations` 직접 INSERT 불가 확인

---

## 프론트엔드 — 기본

- [ ] `index.html` 존재, 브라우저에서 열림
- [ ] `style.css` 모바일 반응형 (375px 기준)
- [ ] `config.js` gitignore 처리 (Supabase 키 미노출)
- [ ] `.env.example` 작성 완료

---

## 프론트엔드 — 클래스 목록

- [ ] 페이지 로드 시 Supabase에서 클래스 조회
- [ ] 클래스 카드에 레벨·제목·일시·장소·남은 자리 표시
- [ ] 온라인 클래스: 지역 표시 없음
- [ ] 오프라인 클래스: 지역 표시
- [ ] 로딩 중 스피너 표시
- [ ] 네트워크 오류 시 에러 메시지 표시

---

## 프론트엔드 — 신청 기능

- [ ] 각 카드에 이름 입력 필드 존재
- [ ] 이름 미입력 시 신청 불가 (유효성 검사)
- [ ] 신청 버튼 클릭 → `register_for_class` rpc 호출
- [ ] 신청 성공 → 남은 자리 즉시 감소 (UI 갱신)
- [ ] 신청 성공 → 완료 메시지 표시
- [ ] 신청 중 버튼 로딩 상태 + 중복 클릭 차단

---

## 프론트엔드 — 마감 처리

- [ ] 남은 자리 0 → '마감' 표시
- [ ] 마감 시 신청 버튼 `disabled`
- [ ] 마감 신청 시도 → '마감되었습니다' 메시지
- [ ] 새로고침 후 마감 상태 유지

---

## 동시성 테스트

- [ ] 새로고침 후 신청 데이터 유지 확인
- [ ] 정원 1 클래스에 신청 2회 → 1회만 성공, 나머지 마감 처리 확인
- [ ] DB `registrations` 행 수 = DB `classes.enrolled` 값 일치 확인

---

## 보안

- [ ] 코드에 Supabase 비밀 service role key 없음 (anon key만)
- [ ] `config.js` 또는 키 파일이 `.gitignore`에 포함됨
- [ ] GitHub에 푸시된 코드에 실제 키 없음 (git log 확인)

---

## 배포

- [ ] GitHub Pages 활성화 완료
- [ ] 배포 URL 접속 확인
- [ ] 모바일(실기기 또는 DevTools) 레이아웃 확인
- [ ] 배포 환경에서 클래스 조회 동작 확인
- [ ] 배포 환경에서 신청 동작 확인

---

## 문서

- [ ] `docs/1_PRD.md` 완성
- [ ] `docs/2_TECH_SPEC.md` 완성
- [ ] `docs/3_WORK_UNITS.md` 완성
- [ ] `docs/4_FINAL_CHECKLIST.md` 완성
- [ ] `docs/README.md` 완성
- [ ] `CLAUDE.md` 루트에 존재

---

## MVP 완성 선언 조건

위 모든 항목 ✅ + 아래 최종 확인:

> **"배포된 URL에서 클래스 카드를 보고, 이름을 입력해 신청하면 남은 자리가 줄고,  
> 새로고침해도 그 상태가 유지되며, 정원이 차면 마감을 보여준다."**

이 문장이 사실이면 MVP 완성.
