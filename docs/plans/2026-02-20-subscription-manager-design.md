# 구독 관리자 앱 - 설계 문서

**날짜**: 2026-02-20
**버전**: 1.0
**플랫폼**: iOS App Store + Google Play Store

---

## 1. 개요

### 앱 개념
사용자가 구독 중인 서비스(OTT, 앱, 생활 구독 등)를 한 곳에서 관리하고, 결제일 전 푸시 알림을 받을 수 있는 앱.

### 핵심 가치 제안
- 흩어진 구독 서비스를 한눈에 파악
- 결제일 D-3, D-1 알림으로 예상치 못한 청구 방지
- 월간/연간 지출 대시보드로 구독 지출 시각화
- 인기 서비스 프리셋(10-15개)으로 빠른 등록

### 수익 모델
- **무료**: 광고 포함 (Google AdMob)
- **유료**: 4,900원 일회성 결제 → 광고 영구 제거
- **추후**: 제휴 마케팅 수익 (구독 서비스 가입 링크)

---

## 2. 아키텍처

### 전체 구조
```
[Expo 앱] ←→ [Clerk 인증] ←→ [Supabase]
                                  ├── PostgreSQL DB
                                  └── Edge Functions (알림 스케줄러)
[Expo Push Notifications] ←── Edge Functions
[ExchangeRate-API] ←── 앱 실행 시 환율 fetch → MMKV 캐싱
[Google AdMob] ←── 광고 표시 (무료 사용자)
[Formspree] ←── 피드백/서비스 추가 요청 폼
[EAS Build] ←── iOS App Store + Google Play Store 배포
```

### 인증 흐름
1. 앱 실행 → Clerk 세션 확인
2. 미로그인 → 로그인 화면 (Google / Apple / 이메일)
3. 로그인 성공 → Clerk JWT → Supabase RLS 인증
4. 사용자별 데이터 격리 (Row Level Security)

---

## 3. 화면 구성 (4탭)

### 탭 1: 홈 (Home)
- 이번 달 총 구독 금액 (원화 환산)
- 이번 달 결제 예정 구독 목록 (날짜순 정렬)
- D-3, D-1 결제 예정 항목 강조 표시

### 탭 2: 구독 목록 (List)
- 전체 구독 목록 (카테고리별 필터)
- 구독 추가 버튼 → 프리셋 선택 또는 직접 입력
- 스와이프로 삭제/수정
- 구독 상세: 금액, 결제일, 알림 설정

### 탭 3: 통계 (Stats)
- 월간 지출 추이 차트
- 카테고리별 지출 비율 (파이 차트)
- 연간 예상 지출 계산

### 탭 4: 설정 (Settings)
- 프로필 (Clerk)
- 광고 제거 구매 (4,900원)
- 알림 설정 (D-3/D-1 토글)
- 기본 통화 설정
- 피드백 보내기 (Formspree)
- 서비스 추가 요청 (Formspree)

---

## 4. 데이터 모델 (Supabase PostgreSQL)

### preset_services (프리셋 구독 서비스)
```sql
CREATE TABLE preset_services (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          TEXT NOT NULL,           -- "넷플릭스"
  logo_url      TEXT,                    -- 로고 이미지 URL
  category      TEXT NOT NULL,           -- "OTT" | "생활" | "업무"
  default_price NUMERIC(10,2),           -- 기본 가격
  currency      TEXT DEFAULT 'KRW',      -- 통화
  billing_cycle TEXT DEFAULT 'monthly',  -- "monthly" | "yearly"
  cancel_url    TEXT,                    -- 해지 URL
  created_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### subscriptions (사용자 구독)
```sql
CREATE TABLE subscriptions (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id           TEXT NOT NULL,         -- Clerk user ID
  preset_id         UUID REFERENCES preset_services(id),
  name              TEXT NOT NULL,
  logo_url          TEXT,
  amount            NUMERIC(10,2) NOT NULL,
  currency          TEXT DEFAULT 'KRW',
  billing_cycle     TEXT DEFAULT 'monthly',
  next_billing_date DATE NOT NULL,
  category          TEXT,
  notify_d3         BOOLEAN DEFAULT TRUE,
  notify_d1         BOOLEAN DEFAULT TRUE,
  is_active         BOOLEAN DEFAULT TRUE,
  created_at        TIMESTAMPTZ DEFAULT NOW()
);

-- Row Level Security
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_own_subscriptions" ON subscriptions
  FOR ALL USING (user_id = auth.jwt() ->> 'sub');
```

### notification_logs (알림 발송 기록)
```sql
CREATE TABLE notification_logs (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  sent_at         TIMESTAMPTZ DEFAULT NOW(),
  type            TEXT NOT NULL  -- "d3" | "d1"
);
```

---

## 5. 기술 스택

| 영역 | 기술 | 비고 |
|------|------|------|
| 플랫폼 | Expo SDK 52 + TypeScript | iOS + Android 단일 코드베이스 |
| 라우팅 | Expo Router v3 | 파일 기반 라우팅 |
| 스타일링 | NativeWind | Tailwind CSS for RN |
| 인증 | Clerk | Google + Apple + 이메일 |
| DB | Supabase PostgreSQL | RLS 기반 데이터 격리 |
| 백엔드 | Supabase Edge Functions | 알림 스케줄러 (Deno) |
| 서버 상태 | TanStack Query | 캐싱, 동기화 |
| 앱 상태 | Zustand | 전역 상태 관리 |
| 로컬 캐시 | React Native MMKV | 환율 데이터 캐싱 |
| 리스트 | FlashList | 고성능 리스트 |
| 폼 | React Hook Form + Zod | 유효성 검사 |
| 애니메이션 | Reanimated 3 | 스와이프, 전환 |
| 푸시 알림 | Expo Push Notifications | APNs + FCM |
| 환율 | ExchangeRate-API | 앱 실행 시 fetch, MMKV 캐싱 |
| 광고 | Google AdMob | 무료 사용자 대상 |
| 피드백 | Formspree | 이메일 폼 |
| 에러 | Sentry | 크래시 모니터링 |
| 빌드 | EAS Build | App Store + Play Store 배포 |

---

## 6. 프리셋 서비스 목록 (초기 10-15개)

### OTT/미디어 (5개)
- 넷플릭스 (Netflix)
- 유튜브 프리미엄 (YouTube Premium)
- 티빙 (Tving)
- 웨이브 (Wavve)
- 애플 TV+ (Apple TV+)

### 생활 구독 (5개)
- 쿠팡 로켓와우
- 네이버 플러스 멤버십
- 카카오톡 이모티콘 플러스
- 멜론 (음악)
- 스포티파이 (Spotify)

### 업무/생산성 (5개)
- 노션 (Notion)
- 어도비 CC (Adobe Creative Cloud)
- GitHub
- ChatGPT Plus
- 클로드 Pro (Claude Pro)

---

## 7. MVP 범위 (4주)

### Week 1: 기반 설정
- Expo 프로젝트 생성 + Clerk 인증 (Google + Apple + 이메일)
- Supabase DB 설정 + RLS 정책
- 기본 탭 네비게이션

### Week 2: 핵심 기능
- 구독 CRUD (프리셋 + 직접 입력)
- 홈 화면 (이번 달 결제 목록)
- 구독 목록 화면

### Week 3: 부가 기능
- 통계 화면 (차트)
- 푸시 알림 (Supabase Edge Functions)
- 환율 API 연동

### Week 4: 마무리
- Google AdMob 광고 연동
- 광고 제거 인앱구매
- Formspree 피드백 폼
- Sentry 에러 모니터링
- EAS Build + 스토어 제출

---

## 8. 주요 리스크 및 대응

| 리스크 | 대응 |
|--------|------|
| Apple Sign in 심사 거절 | Clerk Apple 로그인 공식 가이드 준수 |
| 광고 AdMob 정책 위반 | 광고 개수/위치 가이드라인 준수 |
| 푸시 알림 미수신 | 알림 발송 후 notification_logs 기록, 재시도 로직 |
| 환율 API 장애 | MMKV 캐시 fallback (마지막 성공 환율 사용) |
| Supabase Edge Function 스케줄링 | pg_cron 또는 외부 cron 서비스 (GitHub Actions) 대안 |
