# CareBalance 수요검증 계획 (코딩 전)

**작성일**: 2026-05-31
**대상 아이디어**: CareBalance — 노부모 돌봄 형제 분담 앱 (비용 정산 + 기여도 시각화)
**상태**: 시장분석 종합점수 6.5 / 조건부 GO. **개발 착수 전 수요검증 단계.**
**핵심 원칙**: 가장 위험한 가정부터 / 코딩 0줄 / 2주 안에 / 비용 거의 0 / 정량 Go-Kill 게이트

> 이 단계의 목적은 "앱을 만드는 것"이 아니라 **"만들 가치가 있는지 가장 싸게 확인하는 것"**이다.
> 16개 후보를 검증하며 얻은 메타 결론: 책상 리서치로는 한계가 있고, 실제 사용자 신호만이 답이다. 이 계획이 그 신호를 받는 절차다.

---

## 1. 검증할 핵심 가설 (위험도 순)

CareBalance가 죽는다면 아래 순서로 죽는다. 위험한 것부터 싸게 친다.

### H1 — 제품 컨셉 리스크 (가장 위험) 🔴
**가설**: "형제별 기여도 시각화"가 가족에게 **안도감/공정성**을 주지, **갈등의 무기**가 되지 않는다.
- 시장분석이 지적한 crowding-out effect(금전 환산이 내재 동기를 약화) + "이미 갈등 있는 가족이 주 사용자라 점수가 공격 도구화"가 현실이면, **제품의 핵심 기능 자체가 독**이다.
- 이게 틀리면 비용 정산만 남고, 그건 Splitwise로 충분 → 아이디어 붕괴.
- **가장 먼저, 가장 확실히 검증해야 한다.**

### H2 — 지불의사 리스크 🟠
**가설**: 무료 대체재(카톡 + Splitwise)가 있음에도, **갈등이 표면화된 가족**은 가족 단위 $8.99/월을 낼 의향이 있다.
- 돌봄 앱 시장은 무료가 다수. "충분히 아픈가 + 돈으로 풀 의향이 있나".

### H3 — 멀티유저 채택 리스크 🟠
**가설**: 형제 중 1명이 도입하면 **최소 1명 이상**이 실제로 함께 쓴다(읽기 전용 포함).
- 형제 1명만 쓰면 일기장이 되고 죽는다. "게스트 읽기 링크"가 이 리스크를 얼마나 낮추는지 확인.

> H1을 통과하지 못하면 H2·H3은 볼 필요도 없다. 게이트는 순차적이다.

---

## 2. 3트랙 검증 방법 (싸고 빠른 순서)

| 트랙 | 검증 대상 | 비용 | 기간 | 산출 신호 |
|------|----------|------|------|----------|
| **A. 커뮤니티 정성 신호** | H1, H2 | $0 | 2~3일 | 댓글/추천수/"나도 이거 필요" 반응 |
| **B. 1:1 인터뷰** | H1(핵심), H3 | $0 | 1주 | 기여도 대시보드 목업 첫 반응(안도 vs 거부) |
| **C. 랜딩페이지 + 결제의향(fake door)** | H2, H3 | ~$0 (Vercel 무료 + Tally/Carrd) | 1~2주 | 이메일 등록률 + "지금 결제" 클릭률 |

세 트랙을 병렬이 아니라 **A → B → C 순차**로. A에서 신호가 죽으면 B·C에 시간 쓰지 않는다.

---

## 3. 실행 자료 (그대로 복붙해서 쓸 수 있게)

### 3-A. 커뮤니티 포스팅 초안

**대상 서브레딧**: r/AgingParents (~10만), r/CaregiverSupport, r/dementia
**주의**: 이 커뮤니티는 노골적 홍보에 매우 민감. **앱 링크/제품명 없이**, 진짜 고통을 묻는 질문 형태로. 자기 경험을 가장한 거짓말 금지 — "이런 도구를 고민 중인 사람"으로 정직하게.

> **제목**: How do you and your siblings keep track of who's paying for and doing what for your parents?
>
> **본문**:
> My siblings and I are split across different cities caring for our aging parent. One of us does most of the in-person visits, another covers more of the medical bills, and honestly it's getting hard to keep it all straight — and harder to not feel quietly resentful.
>
> Right now it's a messy mix of a group chat and a shared spreadsheet. Splitwise handles some of the money but nothing captures "who actually showed up" or makes the whole picture feel fair.
>
> For those further along in this:
> 1. How do you track shared care costs *and* the non-money contributions (visits, calls, errands)?
> 2. Has seeing it laid out ever helped — or did putting numbers on it make things worse between you?
> 3. Would you ever pay for a tool that did this well, or is this a "keep it in the family, no apps" thing?
>
> Trying to learn from people ahead of me. Thank you.

**무엇을 읽을 것인가**:
- H1 신호: 질문 2번 답변에서 "보니까 오해가 풀렸다"(안도) vs "숫자로 보니 더 싸웠다"(무기화) 비율
- H2 신호: 질문 3번에서 "돈 낼 수도"vs"가족 일에 앱은 거부감" 비율
- 정량: upvote + "나도 이게 필요하다" 류 댓글 수

### 3-B. 인터뷰 스크립트 (5~10명, 형제가 있고 부모 돌봄 중/경험자)

**섭외**: 위 레딧 댓글 단 사람에게 DM, 지인 네트워크, r/AgingParents DM. 30분, 보상 없음(있으면 신호 왜곡).

**핵심: 기여도 대시보드 종이/Figma 목업 1장**을 보여주고 *첫 표정/첫 마디*를 기록. 이게 H1의 진짜 답이다.

1. (아이스브레이킹) 지금 부모님 돌봄을 형제끼리 어떻게 나누고 있나요? 도구는 뭘 쓰나요?
2. 비용 정산은 어떻게 하나요? 불편한 점은?
3. "내가 더 많이 한다"는 느낌을 받은 적 있나요? 그때 어떻게 했나요?
4. **(목업 제시 — 형제별 비용/방문/할일 비교 대시보드)** 이 화면 보고 든 첫 느낌이 뭔가요? *(침묵하고 표정 관찰)*
5. 이걸 형제들에게 보여준다고 상상하면 — 도움이 될 것 같나요, 아니면 긁어 부스럼일까요?
6. 형제들이 실제로 같이 입력에 참여할까요? 누가 안 할 것 같나요?
7. 이런 게 월 $8.99(가족 전체)면 낼 의향이 있나요? 왜/왜 아닌가요?

**기록 양식**: 각 인터뷰마다 H1(안도/중립/거부), H3(다같이/1명만/안씀), H2(낸다/망설임/안냄) 3개 태그.

### 3-C. 랜딩페이지 (fake door 테스트)

**툴**: Carrd 또는 Tally + Vercel(무료). 코딩 거의 없음. 영문.

**구조**:
- **Hero**: "Caring for a parent with your siblings? Keep it fair — and keep the peace."
- **Subhead**: "Track shared costs and who's actually showing up — visits, calls, bills — all in one place. No more silent resentment."
- **3 benefit blocks**: ① Fair cost settlement (의료비/보험/반복비 특화) ② See everyone's contribution (돈 + 시간) ③ Works even if only you start (게스트 읽기 링크 — H3 완화책을 전면에)
- **CTA 1 (H2 측정)**: "Get early access — $8.99/mo family plan" 버튼 → 클릭 시 이메일 입력. **가격을 일부러 먼저 노출**해 진짜 의향만 거른다.
- **CTA 2 (대조군)**: 일부 트래픽엔 가격 없는 "Join waitlist" 버전 → 가격 노출 전후 등록률 차이 = 가격 민감도.

**트래픽 소스**: 레딧 댓글에서 관심 표한 사람 + 작은 Reddit/Facebook 그룹 공유 + (선택) $50 이하 소액 Reddit 광고.

---

## 4. Go / Kill 게이트 (정량 기준)

각 게이트를 통과해야 다음으로. **하나라도 명백히 죽으면 중단하고 BariFuel(5.7)로 전환.**

| 게이트 | 통과(Go) | 경고(재설계) | 중단(Kill) |
|--------|---------|-------------|-----------|
| **G1 (H1, 트랙 A+B)** | 인터뷰 5명 중 3명+ 가 목업에 "안도/도움" 반응 & 레딧에서 "필요하다" 우세 | 반반 → 기여도 비교 기본 OFF·"가족 전체 합산" 우선으로 재설계 후 재검증 | 다수가 "갈등 무기/거부감" → **컨셉 폐기** |
| **G2 (H2, 트랙 A+C)** | 가격 노출 랜딩 이메일 등록률 ≥ 5% & 인터뷰 3명+ 지불의향 | 2~5% → 가격/패키징 재실험 | < 2% & 인터뷰 대부분 "무료로 충분" |
| **G3 (H3, 트랙 B+C)** | 인터뷰 다수가 "최소 1명은 같이 쓸 것" & 게스트링크 반응 긍정 | "혼자 쓸 듯"이 다수 → 단독 사용 가치(개인 기록)부터 설계 | 전원 "형제 협조 불가" |

**최종 Go 조건**: G1 통과(필수) + G2·G3 중 최소 하나 Go, 다른 하나 최소 경고 이상.
→ 충족 시 6~8주 MVP 착수. 미충족 시 재설계 1회 or BariFuel 전환.

---

## 5. 2주 타임라인

| 일자 | 작업 | 산출물 |
|------|------|--------|
| Day 1 | 기여도 대시보드 목업 1장 제작(Figma/손그림), 레딧 포스트 게시 | 목업, 포스트 |
| Day 2~4 | 레딧 반응 수집, 인터뷰 대상 5~10명 섭외(DM) | 정성 신호 1차, 인터뷰 일정 |
| Day 5~9 | 인터뷰 진행(하루 1~2명), H1/H2/H3 태깅 | 인터뷰 기록 |
| Day 6~8 | 랜딩페이지 제작(Carrd/Tally) + 배포 | 랜딩 URL |
| Day 9~13 | 랜딩 트래픽 유입(레딧 관심자 + 소액 광고), 등록률/CTA 클릭 측정 | 전환 데이터 |
| Day 14 | **G1·G2·G3 게이트 판정 → Go/재설계/Kill 결정** | 의사결정 메모 |

**총비용**: 도구 무료(Carrd 무료 티어/Tally/Vercel) + 선택적 광고 $0~50. 시간 외 현금 거의 0.

---

## 6. 이 단계에서 절대 하지 말 것

- ❌ 게이트 미통과인데 "그래도 만들면 되겠지"로 개발 착수 (16개 검증의 교훈을 배신하는 것)
- ❌ 레딧에서 제품 홍보/거짓 경험담 (커뮤니티 신뢰 파괴 + 신호 왜곡)
- ❌ 인터뷰에서 유도 질문("이거 좋지 않나요?") — 첫 반응을 관찰해야지 끌어내면 안 됨
- ❌ 지인에게만 물어보고 Go 판정 (호의 편향)

---

## 7. 검증 통과 시 다음 문서

G게이트 통과 시 `docs/plans/2026-05-31-carebalance-mvp-plan.md`로 6~8주 MVP 설계 진행.
설계 시 시장분석 권고 반영 필수:
- 기여도 비교 **기본 OFF**, "가족 전체 기여 합산" 뷰 우선
- **게스트 읽기 링크**(앱 미설치 형제용) 최우선 구현 — 멀티유저 병목 1차 방어
- 채팅 기능 배제(카톡에 양보), RLS 멀티유저 격리 우선 테스트
- 점수 대신 "이번 주 가족이 함께 한 것" 요약 톤

---

*근거 문서: docs/2026-05-31-round4-report.md (CareBalance 상세), docs/2026-05-31-meta-conclusion.md (16개 종합)*
