# 🚀 VONAER - 종합 개발 개요 (한글판 · 심화)

> 범위: Notion 개발팀 전체 문서(77+ 페이지) + 실제 코드베이스(10개 리포지토리, 50K+ LOC) 통합 분석 결과의 심화판  
> 출처: [Development Team Notion](https://www.notion.so/moviation/Development-Team-907c7997c67d4759826252fbbc8fc452) · vonaer-workspace 구조/코드/문서 리뷰

## 목차

1. 요약(Executive Summary)
2. 비즈니스 개요(시장/가치/수익/운영지표)
3. 기술 아키텍처(시스템/통합/데이터 흐름)
4. 리포지토리 구조 & 코드베이스(워크스페이스/레포별 역할/메트릭)
5. 팀 조직 & 전문성(개인별 역할/핵심 성과/전문 분야)
6. 개발 표준 & 워크플로우(코드 스타일/도구/커밋/QA)
7. 비즈니스 프로세스 자동화(Cron 14개 상세 설계/임팩트)
8. API 아키텍처 & 연동(내부 API/외부 API/표준/샘플)
9. 인프라 & 데브옵스(AWS/Docker/GitHub/모니터링/DB)
10. 품질보증 & 모니터링(버그/고도화/헬스/코드 품질)
11. 프로젝트 관리 & 커뮤니케이션(회의/칸반/아이디어/지식)
12. 외부 연동 & 컴플라이언스(SITA/AI/보안/규제/R&D/TI 서비스)
13. 구현 로드맵(분기별/장기 로드맵/KPI)
14. 리스크 분석 & 대응(기술/비즈/운영/프레임워크)
15. 성과지표(KPIs) & 지속적 개선(월간/분기/연간)
16. 문서 운영(접근/유지보수/사용 시나리오/범위)

---

## 1) 요약(Executive Summary)

### 🎯 VONAER 플랫폼 개요
VONAER는 항공 서비스(정기 운항, 관광형 투어, 화물 등)의 예약 및 운영 전체를 하나의 디지털 플랫폼으로 일원화합니다. 예약-결제-좌석/인원-발권-고객알림의 **엔드투엔드 자동화**를 통해 고비용/고오류/저확장성의 기존 업무를 **저비용/저오류/고확장성**으로 전환합니다.

- 핵심 서비스
  - **VON루틴**: 정기 노선 예약/운영(최소 인원/일정 기준 자동 확정·중지)
  - **VON투어**: 투어 상품 특화(복합 일정/다층 요건) 예약 플로우
  - **VON캐리**: 화물/특수 운송(승객과 다른 규정/프로세스) 관리

### 💼 비즈니스 임팩트 & 자동화
- **CronJob 14개**로 운영 핵심(결제/재고/발권/알림/쿠폰/노선 상태)을 **상시 무인 자동화**
- **결제 전 주기 자동화**: Portone 인증→결제→취소→환불까지 단일 파이프라인
- **재고/인원 관리**: 최소 인원/출발일 임계치 충족 여부로 **자동 확정/중지/품절 처리**
- **고객 커뮤니케이션**: 출발 전/미충족/미발권 등 **사전 Push/Slack 안내**
- **운영 효율**: 수작업 제거로 **TAT(Time to Action)** 단축, **오류율 감소**, **규모 확장**

### 🏗️ 기술 우수성
- **10개 리포지토리**, **50K+ LOC** (Python Flask, Vue.js 3, Flutter)
- **멀티 플랫폼**: 고객/운영/관리자 Web + 고객/운영 Mobile
- **API-First 설계**: 관리자/사용자 **권한/도메인 분리** REST API 체계
- **엔터프라이즈 연동**: SITA(항공 표준), Portone, NaverMap, Daum, Slack, Google Chat, S3, SOLAPI
- **클라우드 인프라**: AWS(EC2/S3/보안), Docker, Redis, GitHub Actions

### 👥 팀 효율성
- **3인 개발팀**이 **엔터프라이즈급** 성숙도를 달성(자동화/문서/표준/협업)
- **Notion 77+ 페이지** 문서화(규칙/회의/참고/설정/논의/DB 스키마)
- **품질 표준**: Black/Prettier, 테스트, 커밋 컨벤션, 코드 리뷰
- **투명성**: Slack 시스템 알림/회의록 DB/칸반 보드로 **한눈에 관리**

---

## 2) 비즈니스 개요

### 🎯 포지셔닝 & 가치제안
- **문제**: 항공 예약/운영은 사람이 많은 수작업(결제/인원 확인/발권/안내)이 얽혀 비용↑, 오류↑, 속도↓
- **해결**: 자동화 중심 플랫폼으로 상시 운영, 실시간 의사결정, 선제 안내, 데이터 기반 최적화
- **가치**: 비용 절감, 신뢰성 향상, 고객 만족 증대, 규모 확장 대비 비용 선형 증가 억제

### 🔥 경쟁우위(차별점)
1. **엔드투엔드 자동화**: 예약→결제→재고→발권→안내의 전 구간
2. **권한/도메인 분리 API**: 관리자/사용자 인터페이스 완전 분리로 보안/유지보수성↑
3. **표준 준수/확장성**: SITA 등 산업 표준에 부합, 연동 추가가 용이한 구조
4. **투명 운영**: Slack·칸반·회의록 DB로 의사결정/상태 변경의 추적 가능성↑
5. **작은 팀, 큰 임팩트**: 자동화/문서화/표준화로 인력 비선형 확장 억제

### 💰 수익모델 & 핵심 프로세스
- **수익원**: 예약 수수료, 멤버십 구독(등급 차등 혜택), 부가서비스 과금(우선권/부가 옵션)
- **핵심 프로세스 자동화**:
  - 결제: 인증·결제·취소·환불 자동화(Portone) + 실패/재시도/로그 트래킹
  - 재고: D-7/D-2 임계치, 최소 인원 충족/미충족 판단으로 자동 전환(판매중/중지/완료)
  - 고객: 미발권/미충족/취소 위험 Push → CS 문의 선제 감소
  - 수익성: 일정/인원/요금 정책 기반 자동 판정(비용 대비 효과 극대화)

### 📊 운영 지표(샘플 정의)
- 자동화율(업무 건수 대비 자동 처리 비율), 평균 처리 지연, 오류율(결제/발권/알림), 예약→확정 전환율, 미충족 알림 대비 확정율, 고객 접점 NPS 등

---

## 3) 기술 아키텍처

### 🏛️ 시스템 구조
```
┌─────────────────┬─────────────────┬─────────────────┐
│   Frontend      │   Backend       │  Infrastructure │
├─────────────────┼─────────────────┼─────────────────┤
│ Vue.js Web Apps │ Python Flask    │ AWS Cloud       │
│ Flutter Mobile  │ REST APIs       │ Docker          │
│ Admin Dashboards│ MongoDB         │ Redis Cache     │
│ Customer Portal │ CronJob System  │ GitHub CI/CD    │
└─────────────────┴─────────────────┴─────────────────┘
```
- **Frontend**: 고객/운영/관리자 Web, 반응형 UI, 상태관리(recoil/redux 등), Tiptap 에디터
- **Mobile**: Flutter(iOS/Android 공용 코드베이스), Push/결제/지도 연동
- **Backend**: Flask API, 도메인 분리(관리자/사용자), DTO/에러/응답 규격 표준화
- **Infra**: AWS(EC2, 보안/네트워킹), Docker(컨테이너), Redis(캐시/세션), GitHub Actions(CI/CD)

### 🔌 통합(Integration) 아키텍처
```
VONAER Platform
├─ Payment → Portone (Certification + Payments)
├─ Navigation → NaverMap Driving API
├─ Address → Daum 우편번호 Service
├─ Aviation → SITA System Integration
├─ Communication → Slack API + Google Chat API
├─ Content → Tiptap Rich Text Editor
├─ Storage → Amazon S3
├─ SMS → SOLAPI
└─ AI → KonaI Integration
```
- **특징**: 느슨한 결합(Loose Coupling), 실패 격리, 재시도/대체 경로, 관측가능성(로그/메트릭)

### 📊 데이터 흐름
1) **예약 플로우**: 고객 → API → DB → 결제(Portone) → 확정(상태 전환) → Push/Slack  
2) **재고/인원**: DB → Cron 조건 평가(D-7/D-2/최소인원) → 판매중/중지/완료 전환  
3) **결제 전 주기**: 인증→결제→취소→환불(+감사/로그/리포팅)  
4) **알림/커뮤니케이션**: 시스템 이벤트 → Slack/Push → 운영/사용자 라우팅

---

## 4) 리포지토리 구조 & 코드베이스

### 📁 워크스페이스 구조(최적화)
```
vonaer-workspace/
├─ apps/
│  ├─ backend/
│  │  └─ home-backend/          # Flask API 서버(핵심 Cron/결제/예약 로직)
│  ├─ web/
│  │  ├─ vonaer-front/          # 고객 웹(예약/결제/마이페이지)
│  │  ├─ vonaer-pilot/          # 운영/승무원 웹(일정/인원/운항)
│  │  └─ home-service/          # 홈 서비스 웹(공지/문의/콘텐츠)
│  ├─ admin/
│  │  ├─ vonaer-admin/          # 관리자 대시보드(사용자/권한/감사/모니터링)
│  │  └─ home-admin/            # 홈 서비스 관리자(콘텐츠/설정)
│  └─ mobile/
│     ├─ vonaer-mobile-app/     # 고객 모바일 앱(예약/결제/알림)
│     ├─ vonaer-pilot-mobile/   # 운영/승무원 모바일(스케줄/커뮤니케이션)
│     └─ vonaer-app-template/   # Flutter 템플릿(재사용/아키텍처 표준)
├─ tools/                        # 멀티레포 자동화: remotes/status/pull/health
├─ docs/                         # 문서 허브(구성/가이드)
├─ assets/                       # 공용 리소스(스크린샷/설정)
├─ reports/                      # 코드 리뷰/분석 리포트
└─ README.md
```

### 📊 레포별 역할(발췌)
- **home-backend**: API 서버, Cron 14개, 결제 파이프라인, 예약/발권/쿠폰/알림 연동
- **vonaer-front**: 고객 예약 UX, 결제 연동, 이메일/Push, 약관/정책 표시
- **vonaer-pilot**: 운항/스케줄/인원 대시보드, 운영 알림 처리
- **home-service**: 공지/문의/콘텐츠 관리(예: Tiptap 문서 노출)
- **vonaer-admin**: 사용자/권한/감사, 설정/모니터링, 운영 지표 뷰
- **home-admin**: 홈서비스 전용 관리자 업무
- **mobile 3종**: 고객/운영 모바일 경험, 푸시/결제/지도/채팅 연동

### 📈 메트릭
- 레포: 10(활성) + 템플릿 1 / LOC: 50K+ / 스크립트: 4종(자동화)
- 기술 분포: Flask(백엔드), Vue 3(웹), Flutter(모바일)
- 조직: GitHub private, CI/CD 표준 적용

---

## 5) 팀 조직 & 전문성

### Ho (API 아키텍처)
- **책임**: API_0.1 설계, 통합 규약, 인증/권한, 그룹/권한 체계, 에러/응답 표준
- **핵심 성과**: 사용자·관리자 API 전면 문서화, JWT 세션, 요청/응답 예제·예외처리 샘플
- **전문**: 인증/인가, DTO 설계, 통합 가이드, 서버-클라이언트 계약 정합성 관리

### Rahm (백엔드/DB/모바일)
- **책임**: 개발환경 표준화, DB 스키마/성능/백업, 멤버십/과금, Flutter 앱
- **핵심 성과**: 데이터 파이프라인, 공공 데이터 연동, 모바일 배포 체계화
- **전문**: 서버 아키텍처, 데이터 모델링/튜닝, 모바일-서버 연동

### Terry (풀스택/결제/인프라)
- **책임**: Portone 결제 전 과정, 환불/취소 정책, 3rd-party API, S3/현지화/편집기
- **핵심 성과**: 결제 플로우 차트, Slack/Google Chat 통합, 운영 자동화 고도화
- **전문**: 결제/정산/회계 연동, 클라우드 스토리지, 현지화 자동화, 편집 시스템

### 협업 원칙
- 크로스 도메인 이해/백업, 77+ 문서 기반 의사결정, 포매팅/테스트/리뷰 문화

---

## 6) 개발 표준 & 워크플로우

### 코드 스타일/도구
- Python: Black(4 space), 에러 숨김 금지, 가드클로즈/얕은 중첩 권장
- JS/Vue: Prettier(2 space), 선언적/함수형 지향, 긴 라인 개행
- Dart: 포맷 온 세이브, 80자 컬럼 룰러, 린트 경고 제거 원칙

### VSCode 예시 설정
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {"editor.defaultFormatter": "ms-python.black-formatter", "editor.formatOnSave": true, "editor.tabSize": 4},
  "editor.tabSize": 2,
  "[dart]": {"editor.formatOnSave": true, "editor.formatOnType": true, "editor.rulers": [80], "editor.tabCompletion": "onlySnippets", "editor.wordBasedSuggestions": false}
}
```

### DB/응답 표준
```python
# 모델 네이밍
user_t = db_model.User

# 응답 규격
{"status_code": int, "message": str, "data": dict}
```

### 커밋/리뷰/멀티레포 루틴
- 커밋: 타입/요약/본문/이슈 참조, 작은 단위·원자성 지향
- 리뷰: 모든 주요 변경 PR, 자동 체크(포맷/테스트) 통과 필수
- 루틴
```bash
cd vonaer-workspace
./tools/git-status-all.sh
./tools/pull-all.sh
./tools/health-check.sh
./tools/update-remotes.sh
```

### QA 프로세스
- 버그: 스크린샷 필수, 안드로이드 APK/ iOS 브라우저 테스트, DB 분류/심각도/우선순위/해결 추적
- 고도화: 비즈 임팩트 분석 → 우선순위 → 일정/자원 계획 → 구현/검증/릴리스

---

## 7) 비즈니스 프로세스 자동화(Cron 14 상세)

### 00:00(자정) 시스템 유지/정리
1) **cancel_purchase_credit**: 30일 경과 구매요청 자동 취소  
- 임팩트: 스테일 데이터 제거, 정산 위험↓

2) **stop_for_routine_sale**: D-7, 최소인원 미달 시 판매중→중지  
- 임팩트: 비수익 노선 사전 차단, 예약 고객 존재 시 Slack 알림으로 수동 취소 유도

3) **update_deleted_coupon**: 삭제 쿠폰번호에 `_C` 접미사 부여  
- 임팩트: 번호 충돌 방지, 감사 추적

4) **update_expired_coupon**: 만료/사용 쿠폰 `_X` 부여 및 정리  
- 임팩트: 데이터 정합성/성능 유지

### 00:01(업무 로직)
5) **check_schedule_condition**: D-7, 최소인원 충족 시 결제완료→예약처리(+Slack)  
- 임팩트: 자동 예약 확정, 운영 개입 제거

6) **soldout_for_routine**: D-2, 최소인원 충족 시 판매중→판매완료  
- 임팩트: 오버부킹 방지, 재고 잠금

### 09:00(영업 개시)
7) **issue_vonpass**: 출발 전일 발권대기→발권완료, Push/Slack  
- 임팩트: 전일 자동 발권, 고객 만족/혼선 최소화

8) **pending_vonpass**: D-2 미발권자 Push 리마인드  
- 임팩트: 미발권 최소화

9) **push_for_cancel_routine**: D-8 미충족 노선 취소 가능성 사전 고지  
- 임팩트: 고객 신뢰/투명성↑, CS 선제 대응

### 09:30(아침 알림)
10) **insufficient_passenger**: D-9 인원 미달 Slack 상세 알림(예약/탑승 인원)  
- 임팩트: 운영팀 조기 대응

### X분 주기(보류)
11) **send_push**: 예약 마케팅/안내 자동 발송(보류)  
- 임팩트: 향후 CRM 자동화 채널 확장 포인트

(나머지 보류/준비 Job은 비즈니스 정책 변화에 맞춰 활성화 설계)

---

## 8) API 아키텍처 & 연동

### Home API
- Base: `ec2-15-165-39-70.ap-northeast-2.compute.amazonaws.com:5000`
- Dual: 관리자/사용자 이원화, CRUD 전면 지원, DB 직결 조회 API, 운영/테스트 분리

### API_0.1/DTO/Server API DB
- 카테고리: 사용자/관리자/멤버십/인증/그룹/권한/중복체크/탈퇴/검색/페이징 등
- 샘플(발췌)
```python
# 사용자 가입
POST /vonaer/users/members
{"uid_name":"USER001","password":"...","user_name":"...","phone":"010-...","email":"...","ci":"..."}

# 사용자 로그인
POST /vonaer/user/login
{"uid_name":"USER001","password":"..."}

# 관리자 로그인
POST /vonaer/admin/login
{"uid_name":"ADMIN001","password":"..."}

# 관리자 조회(검색/기간/그룹)
GET /vonaer/users/admins
{"search_type":"ID|NAME|CREATOR","search_kwd":"...","group":"...","from_time":ts,"to_time":ts}
```

### 표준(날짜/필터/페이징)
```python
def pagination(q, page=1, num_per_page=NUM_PER_PAGE):
    total_num = q.count()
    if page is None: page = 1
    if num_per_page is None: num_per_page = NUM_PER_PAGE
    last_page = math.ceil(total_num / num_per_page)
    q = q.offset((page - 1) * num_per_page).limit(num_per_page)
    v_idx = total_num - (page - 1) * num_per_page
    return [q, v_idx, {"total_cnt": total_num, "last_page": last_page}]
```
- 날짜: Datetime 일원화, end_date는 `YYYY.MM.DD 23:59:59`
- 필터: Front `null` ↔ Back `None`(전체)
- 페이징: 통일 유틸 사용으로 API 응답 일관성 확보

### 외부 API
- 결제: Portone(인증/결제), 시각화(Flow Chart)
- 지도/주소: NaverMap, Daum 우편번호
- 커뮤니케이션: Google Chat, Slack Message Parsing
- 콘텐츠/저장소: Tiptap, Amazon S3
- 현지화: xlsx→json 자동 변환

---

## 9) 인프라 & 데브옵스

- **AWS**: EC2(웹/API), S3(정적/파일), 보안그룹/로드밸런서, MongoDB, Redis
- **Docker**: 컨테이너 배포, `/docker/conf/uwsgi.ini`로 Cron 관리, 환경(dev/stage/prod) 분리
- **GitHub**: Private 10레포, Actions로 CI/CD 파이프라인
- **자동화 스크립트**: update-remotes / git-status-all / pull-all / health-check
- **Slack**: Cron 완료/오류/상태 알림, `ti_소통창구` 운영 커뮤니케이션 허브
- **DB**: 백업/DR, 스키마 문서화, 캐시/세션 정책, 인덱스 최적화

---

## 10) 품질보증 & 모니터링

- **버그 관리**: 스크린샷 필수, 안드로이드 APK/ iOS 브라우저 테스트, DB 추적(카테고리/심각도/우선순위/담당/상태)
- **고도화 요청**: 비즈 임팩트 평가 → 우선순위 → 일정/자원 배정 → 구현/검증/릴리즈
- **모니터링**: Cron 14건 Slack 실시간 보고, 실패 즉시 알림, 수동 Override, 실행 이력/성공률 리포트
- **헬스체크/자원/레포 상태**: 멀티레포/시스템 종합 점검 스크립트
- **코드 품질**: 포매팅 100%, 리포 리뷰 리포트, 성능 벤치, 보안 점검, 의존성 갱신 정책

---

## 11) 프로젝트 관리 & 커뮤니케이션

- **회의 관리**: 회의록 DB(유형/일시/주제/참가자), 히스토리 검색/재활용
- **일정/칸반**: 개발 일정 + VON 보드(마일스톤/딜리버러블)
- **아이디어/기능 논의**: 라벨 분류, 코멘트 중심 토의, 결정/근거 기록
- **지식관리**: 개발로그, 레퍼런스 모음, 비교 자료, Settings/Rules 스키마화
- **학습/성장**: 외부 세미나 캘린더, ‘구독하기 좋은 곳’(분야/언어별)

---

## 12) 외부 연동 & 컴플라이언스

- **SITA**: 항공 표준 연동(실시간 항공 데이터), 국제 표준 적합성
- **AI(KonaI)**: 추천/최적화/분류 등 ML 기반 UX 고도화(플로우 무중단 통합)
- **보안/인증**: MFA, RBAC, 감사 추적, Portone PCI, 암호화(전송/저장), 정기 보안 점검
- **규제/위원회(MD21)**: 정기 컴플라이언스 리뷰/감독/문서화 지속
- **R&D**: 정부 과제 로드맵/실행, 장기 기술 진화 전략(플랫폼 고도화)
- **TI 사용 서비스**: 1Password 공유, 과금 유형(자동충전/사용량/정액/인당), 비용/보안/최적화/감사 추적

---

## 13) 구현 로드맵

- **2024 Q1**: 구조/도구/표준/아키텍처 정비(완료)
- **2024 Q2**: Cron 14·결제·알림·재고 자동화(완료)
- **2024 Q3**: QA·모니터링·문서 갱신·협업 고도화(진행)
- **2024 Q4**: SITA·AI·R&D·다국어/지역 규정·성능 튜닝(계획)
- **2025+**: Analytics/IoT/Blockchain/Voice/AR(장기)

- **KPI(예시)**: 자동화율 95%+, 가용성 99.9%, 실시간 확정/결제/알림, 포매팅/테스트 100%, 소규모팀 생산성 유지

---

## 14) 리스크 분석 & 대응

- **기술**: SPOF(문서/크로스/리뷰), 외부의존(에러핸들/대체/헬스/SLA), 자동화 실패(Slack/수동/백업/즉시 알림)
- **비즈**: 규제 변경(위원회/표준/정기점검), 확장성(클라우드/부하/오토스케일), 보안/개인정보(PCI/MFA/암호화/침투)
- **운영**: 인력 한계(자동화/인턴·외주/채용), 온보딩(표준/멘토/영상), 커뮤니케이션(회의/문서/Slack/DB)
- **프레임워크**: 선제(문서/자동화/모니터/중복대응/정기 리뷰), 대응(사고/알림/복구/에스컬/사후)

---

## 15) 성과지표(KPIs) & 지속적 개선

- **기술**: API <200ms, DB <100ms, Cron 100%, 오류 <0.1%
- **인프라**: 10/10 레포 정상, 포매팅 100%, 커버리지 확장, 무중단 배포율↑
- **운영**: 자동화율 95%+, 실시간 확정/결제, 버그 <48h 해결, 기능 딜리버리 안정화
- **고객**: 성공 예약률/결제 즉시성/알림 효과/채널 일관성/자동 CS
- **팀**: 3인 생산성, 학습·문서화, 리뷰 문화, 아이디어→고도화 선순환
- **전략**: 기능/연동/표준 준수, AI·국제화·신기술 수용, 산업 리더십 강화

### 지속적 개선 사이클
- **월간**: 성과·프로세스 최적화·리스크 점검·학습 계획
- **분기**: 전략/기술 로드맵·시장/경쟁·컴플라이언스 재평가·투자 계획
- **연간**: 플랫폼 진화/시장 포지션/팀 확장/혁신 전략/비즈 성장 계획

---

## 16) 문서 운영(운영/사용/범위)

- **커뮤니케이션**: Slack `ti_소통창구` 실시간 공지/장애/문의
- **접근/권한**: Notion/GitHub/시스템 RBAC + MFA
- **유지보수**: Git 변경 추적, 분기별 정확도 점검, 폐기/개편 절차
- **사용 시나리오**: 온보딩/운영/비상/컴플라이언스/최적화/전략/투자/대외 커뮤니케이션
- **범위/커버리지**: Notion 77+ 페이지, 10 레포, Cron 14, 전 아키텍처/프로세스/규정 포함

---

본 심화 문서는 Notion 개발팀 워크스페이스(77+ 페이지)와 실제 `vonaer-workspace`(10개 리포지토리, 50K+ LOC) 분석을 통합하여 작성된, VONAER 플랫폼의 **비즈니스·기술·운영·전략**을 총망라한 한글 단일 레퍼런스입니다.
