# idea-finder

**목적**: 실제 사람들의 불편을 찾아 수익성 있는 앱 아이디어를 발굴하는 프로젝트

## 사용자 프로필

- 1인 개발자 (개발 경험 적음, 클로드코드 활용)
- 수익 창출이 목표
- 기술 스택: Next.js, Supabase, Vercel (PWA 우선)

## 아이디어 발굴 파이프라인

3단계 파이프라인으로 아이디어를 발굴합니다:

```
Phase 1: 문제 수집 (problem-finder)
    ↓
Phase 2: 솔루션 설계 (solution-designer)
    ↓
Phase 3: 시장 분석 (market-analyst)
    ↓
최종 보고서 (report-writer)
```

## 에이전트 팀 구성

`.claude/agents/` 에 4개 에이전트가 정의되어 있습니다:

| 에이전트 | 역할 | 호출 방법 |
|---------|------|----------|
| `problem-finder` | 카테고리별 문제/불편 수집 | `Task(subagent_type="problem-finder")` |
| `solution-designer` | 문제 → 앱 솔루션 설계 | `Task(subagent_type="solution-designer")` |
| `market-analyst` | 경쟁/시장성 분석 | `Task(subagent_type="market-analyst")` |
| `report-writer` | 최종 종합 보고서 작성 | `Task(subagent_type="report-writer")` |

## 실행 방법

### 전체 파이프라인 실행
"아이디어 발굴해줘" 또는 "새로운 앱 아이디어 찾아줘"라고 요청하면 됩니다.

### 특정 주제 집중 탐색
"시니어/고령층 대상 앱 아이디어 찾아줘"처럼 카테고리를 지정할 수 있습니다.

### 기존 보고서 업데이트
"이전 보고서에서 빠진 분야 추가로 조사해줘"처럼 요청하면 됩니다.

## 결과물 구조

```
docs/
  idea-finder-report.md          # 첫 번째 최종 보고서 (2026-02-20)
  YYYY-MM-DD-idea-report.md      # 이후 보고서 (날짜별)
  plans/                         # 선정된 아이디어의 상세 설계
```

## 이미 선정된 아이디어 (중복 방지)

새로운 발굴 시 아래 아이디어는 제외합니다:

- [x] 구독 관리자 (Sub Manager) - 개발 진행 중
- [ ] 약 알리미 플러스
- [ ] 한 줄 가계부
- [ ] 안부 리마인더
- [ ] 육아 일기 AI
- [ ] 잡잡 (JobDash) - N잡 소득 통합 대시보드
- [ ] 펫케어 (PetCare) - 반려동물 병원비 예측/보험 비교
- [ ] 북카드 (BookCard) - 독서 핵심 기억 관리
- [ ] 세모 (TaxMo) - 프리랜서 세금 신고 자동화
- [ ] 지원금레이더 (SubsidyRadar) - 소상공인 정부 지원금 탐색
