# 점심 쿨다운 (Lunch Cooldown) — 상세 설계

> 작성일: 2026-05-10
> 한 줄 정의: **GPS로 주변 식당을 가져와, 최근에 먹은 곳은 자동으로 빼고 룰렛을 돌리는 점심 메뉴 결정 PWA**

---

## 1. 왜 이걸 만드는가 (Why this)

### 기존 점심 룰렛의 공통 결함
- 매번 같은 결과가 나와도 모름 → 사용자가 "또 김밥?" 하고 다시 돌림 (피로)
- 식당 등록을 직접 해야 함 (lunchroulette.co.kr은 GPS 있지만 쿨다운 없음)
- "어제 먹었는데 또 추천됨"이 가장 흔한 짜증 포인트

### 핵심 차별점
한 줄로: **"먹었음" 버튼 한 번 누르면, 그 식당은 N일 동안 룰렛에서 자동 제외**

이걸 하는 앱이 시장에 (확인 가능한 범위에서) 없음.

---

## 2. 타겟 사용자

- **주 페르소나**: 같은 사무실 권역에서 매일 점심 먹는 직장인 (도보 5~10분 반경)
- **부 페르소나**: 자취생/대학생, 이사 직후 동네 탐색 중인 사람

특징: 식당 풀이 한정적(10~30개) → 반복 회피가 진짜 가치

---

## 3. V1 핵심 기능 (MVP)

| # | 기능 | 1탭 완결? |
|---|---|---|
| 1 | GPS 자동 감지 → 주변 음식점 자동 로드 | ✅ |
| 2 | 룰렛 돌리기 → 1개 식당 추첨 (쿨다운 자동 적용) | ✅ |
| 3 | "여기 갈래" 버튼 → 오늘 날짜로 기록 | ✅ |
| 4 | "다시 돌리기" → 추첨한 곳 제외하고 다시 | ✅ |
| 5 | 쿨다운 기간 슬라이더 (3·5·7·14일) | 설정 화면 |

**V1에서 빼는 것** (의식적으로):
- 회원가입 / 로그인
- 팀 공유 / 멀티유저
- 가격·메뉴·리뷰 표시 (카카오 API 응답에 없음)
- 카테고리 필터링 (한식/중식/...)
- 알레르기 필터

→ 다 V2 후보. V1은 **"먹은 곳 빼고 랜덤"** 한 가지에만 집중.

---

## 4. 화면 구성 (3개)

### 화면 ①: 메인 (룰렛)
```
┌─────────────────────────┐
│  📍 강남역 (자동)        │
│                         │
│   [   룰렛 휠 GIF   ]    │
│                         │
│   "오늘 점심은..."         │
│      🍜 일미옥           │
│      도보 4분 / 한식     │
│                         │
│  [여기 갈래]  [다시]      │
└─────────────────────────┘
[하단탭] 룰렛 / 기록 / 설정
```

### 화면 ②: 기록
- 최근 30일 동안 먹은 곳 시간순 리스트
- 각 행에 "이거 안 먹었음 ↩" 버튼 (실수로 누른 거 되돌리기)

### 화면 ③: 설정
- 쿨다운 기간 슬라이더 (3·5·7·14일, 기본 7일)
- 검색 반경 (300·500·1000m, 기본 500m)
- "기록 전체 초기화" 버튼

---

## 5. 데이터 모델 (LocalStorage)

```typescript
// localStorage key: "lc:meals"
type MealRecord = {
  placeId: string;     // 카카오 place id (중복 키)
  name: string;
  category: string;    // 카카오 category_name
  lat: number;
  lng: number;
  eatenAt: string;     // ISO date "2026-05-10"
};

// localStorage key: "lc:settings"
type Settings = {
  cooldownDays: number;   // default 7
  radiusMeters: 300 | 500 | 1000;  // default 500
};
```

**서버 없음. 데이터베이스 없음. 인증 없음.** 전부 디바이스 로컬.

---

## 6. 기술 스택

| 영역 | 선택 | 비용 |
|---|---|---|
| 프레임워크 | Next.js 14 App Router | 무료 |
| 스타일 | Tailwind CSS | 무료 |
| 호스팅 | Vercel Free tier | 무료 |
| 식당 데이터 | **카카오 로컬 API** (`category_group_code=FD6`) | 무료, 일 30만 쿼리 |
| 위치 | 브라우저 Geolocation API | 무료 |
| 룰렛 애니메이션 | CSS keyframe + `transform: rotate` | 무료 |
| PWA | `next-pwa` 플러그인 | 무료 |
| 분석 | Vercel Analytics 또는 Plausible | 무료 ~ |

**카카오 API 키 1개만 발급받으면 끝.** [Kakao Developers](https://developers.kakao.com/) 가입 → 앱 등록 → REST API 키 환경변수.

⚠️ 클라이언트에서 직접 카카오 API 호출하면 키 노출됨 → **Next.js Route Handler(`/api/places`)로 프록시** 필수.

---

## 7. 핵심 알고리즘 (의사코드)

```typescript
async function spinRoulette(): Promise<Restaurant | null> {
  const { lat, lng } = await getGPS();
  const settings = loadSettings();

  // 1. 카카오 API로 주변 음식점 (최대 45개, 3페이지)
  const candidates = await fetchNearbyRestaurants(lat, lng, settings.radiusMeters);

  // 2. 쿨다운 적용
  const meals = loadMeals();
  const cutoff = daysAgo(settings.cooldownDays);
  const recentlyEatenIds = new Set(
    meals.filter(m => m.eatenAt >= cutoff).map(m => m.placeId)
  );

  const available = candidates.filter(c => !recentlyEatenIds.has(c.id));

  // 3. 모두 쿨다운이면 안내 (사용자가 자주 가는 식당이 적은 경우)
  if (available.length === 0) {
    return null; // UI에서 "쿨다운 줄이거나 반경 넓혀보세요" 안내
  }

  // 4. 랜덤 추첨 (Fisher-Yates 1회)
  return available[Math.floor(Math.random() * available.length)];
}
```

**"다시 돌리기"** 클릭 시: 직전 추첨 결과를 세션 메모리에 임시 추가하고 재추첨 (영구 기록 X).

---

## 8. 예상 일정 (AI 페어 코딩 기준)

### Day 1 (토요일, 7~8시간)
- [ ] Next.js 프로젝트 init + Tailwind 설정 (30분)
- [ ] 카카오 개발자 가입 + API 키 발급 (30분)
- [ ] `/api/places` Route Handler 작성 + 테스트 (1.5시간)
- [ ] Geolocation 훅 + GPS 권한 처리 UI (1시간)
- [ ] 룰렛 화면 정적 UI (Tailwind) (1.5시간)
- [ ] 룰렛 애니메이션 (CSS rotate + 결과 표시) (1.5시간)
- [ ] 추첨 알고리즘 + LocalStorage 기록 (1시간)

### Day 2 (일요일 오전, 3~4시간)
- [ ] 기록 화면 + 되돌리기 버튼 (1시간)
- [ ] 설정 화면 (쿨다운 슬라이더) (45분)
- [ ] PWA 매니페스트 + 아이콘 (45분)
- [ ] Vercel 배포 + 도메인 연결 (30분)
- [ ] iOS/Android 실기기 테스트 (1시간)

**총 11~12시간 → 일요일 점심 전 출시 가능**

---

## 9. 첫 100명 확보 전략

### 채널별 우선순위
| # | 채널 | 액션 | 예상 |
|---|---|---|---|
| 1 | **블라인드 (직장인 라운지)** | "주말에 만들었어요. 점심 결정 못 하시는 분?" 한 글 | 50~200명 |
| 2 | **인스타 릴스** | 룰렛 도는 화면 7초 + 결과 캡처 | 변동 큼 |
| 3 | **클리앙 모바일/소프트웨어 게시판** | 출시 후기 | 30~50명 |
| 4 | **X (트위터)** | 출시 트윗 + 짧은 GIF | 변동 큼 |
| 5 | **검색 SEO** | 도메인은 한국어 키워드 (안먹은집, 점심쿨다운 등) | 1~3개월 후 |

### 핵심 카피 메시지
> "어제 먹은 그 김밥집, 또 추천돼서 짜증나신 적 있죠?
> 이 앱은 7일 동안 쿨다운 걸어서 그 집을 안 보여줍니다."

---

## 10. 위험 요소 & 대응

| 위험 | 가능성 | 대응 |
|---|---|---|
| 카카오 API 일일 쿼터 초과 | 낮음 (30만/일) | 쿼터 임박 시 캐싱 추가 |
| 카카오 음식점 데이터가 부실/오래됨 (폐업한 곳 추천) | 중간 | "여기 폐업했어요" 신고 버튼 V2에 |
| 사용자 기록 데이터 디바이스 변경 시 소실 | 중간 | V2: Supabase로 옵션 백업 |
| iOS Safari Geolocation 권한 거부 | 중간 | 거부 시 수동 검색 fallback |
| 너무 niche → MAU 적음 | 높음 | 광고 수익 미미 → V2에서 "팀 모드"로 확장 |

---

## 11. 수익화 (단계별)

### V1 (출시 ~ 첫 1,000 사용자)
**완전 무료. 광고 없음.** 후기·입소문 우선.

### V2 (1,000 사용자 돌파 후 검토)
- **AdMob 배너 1개** (룰렛 결과 화면 하단) — ARPU 매우 낮지만 비용 0
- **프리미엄 일회성 결제 ₩2,900**:
  - 카테고리 필터 (한식/일식/...)
  - 가격대 필터
  - 즐겨찾기 식당 무한 추가
  - 광고 제거

### V3 (이후)
- **팀 모드** (Supabase 도입): 4명 동료가 하나의 룰렛 공유, 각자 알레르기/싫어하는 음식 등록 → 교집합

---

## 12. 이름 후보

| 후보 | 톤 | 도메인 가능성 |
|---|---|---|
| **점심쿨다운** | 직관, 게이머 친화 | lunchcooldown.com 확인 필요 |
| **안먹은집** | 한국어 자연 | anmukeun.kr 등 |
| **NoRepeat** | 영문 깔끔 | norepeat.app 등 |
| **다시는** | 짧고 강함 | dasineun.com |

**1순위 추천**: `점심쿨다운` (LunchCooldown) — 컨셉이 이름에 그대로 박힘

---

## 13. V1 출시 체크리스트

- [ ] 카카오 개발자 계정 + REST API 키
- [ ] Next.js 프로젝트 init (`npx create-next-app@latest`)
- [ ] Vercel 프로젝트 연결
- [ ] 도메인 구입 (선택, 처음엔 vercel.app 서브도메인이어도 OK)
- [ ] PWA 아이콘 4종 (192·384·512·maskable)
- [ ] 개인정보처리방침 페이지 (위치 정보 수집 고지 — 한국 법령 의무)
- [ ] iOS Safari 실기기 테스트
- [ ] Android Chrome 실기기 테스트
- [ ] 출시 글 초안 (블라인드용 1개, 클리앙용 1개)

---

## 14. 다음 액션 (지금 당장)

1. 이 문서 한 번 더 읽고 수정 요청
2. 컨펌되면 → Next.js 프로젝트 init + 카카오 API 키 발급부터 시작
3. 첫 한 시간 안에 "GPS 좌표 → 음식점 리스트 JSON" 받아오는 것까지 검증
