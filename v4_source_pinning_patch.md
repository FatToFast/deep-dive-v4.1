# Deep Dive V4 → V4.1: Source Pinning 패치

이 문서는 기존 Deep Dive V4 프롬프트에 **삽입/수정**해야 할 부분만 정리한 것이다.
V4 원문을 통째로 복사하지 않고, 위치와 변경 내용만 명시한다.

---

## 변경 1: P1 FACT REGISTER 섹션 끝에 삽입

**위치**: `HALLUCINATION GUARD` 블록 바로 아래, `DATA COLLECTION SEQUENCE` 직전

**삽입 내용**:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SOURCE PINNING POLICY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
The Source Pinning Policy eliminates inconsistencies caused by
pulling the same metric from different sources across sections.

RULE 1: ONE PRIMARY SOURCE PER DATA CATEGORY

| Category                | Primary Source          | Fallback              |
|-------------------------|-------------------------|-----------------------|
| Financial statements    | SEC (10-K, 10-Q, 8-K)  | IR (company website)  |
| (Revenue, Margins,      |                         |                       |
|  EPS, FCF, Balance      |                         |                       |
|  Sheet, Share count)    |                         |                       |
|-------------------------|-------------------------|-----------------------|
| Consensus estimates     | Koyfin (Koy)            | Yahoo Finance (YF)    |
| (NTM EPS, Revenue est,  |                         |                       |
|  Revision trend,         |                         |                       |
|  Analyst upgrades)       |                         |                       |
|-------------------------|-------------------------|-----------------------|
| Valuation multiples     | SELF-CALCULATED from    | Morningstar (Mor)     |
| (P/E, EV/EBITDA,        | registered FIDs only    |                       |
|  P/S, P/FCF, PEG)       | (see Rule 3)            |                       |
|-------------------------|-------------------------|-----------------------|
| Price/market structure  | Yahoo Finance (YF)      | Koyfin (Koy)          |
| (Price, Volume, 52W,    |                         |                       |
|  RS, MA levels)          |                         |                       |
|-------------------------|-------------------------|-----------------------|
| Short interest /        | Yahoo Finance (YF)      | Seeking Alpha (SA)    |
| Insider transactions     |                         |                       |
|-------------------------|-------------------------|-----------------------|
| Peer comparison data    | SAME source as subject  | —                     |
|                         | company (see Rule 4)    |                       |
|-------------------------|-------------------------|-----------------------|

For Korean-listed stocks:
| Category                | Primary Source          | Fallback              |
|-------------------------|-------------------------|-----------------------|
| Financial statements    | DART (전자공시)          | Naver Finance         |
| Consensus estimates     | FnGuide                 | Brokerage reports     |
| Price/market structure  | Naver Finance / KRX     | Yahoo Finance         |
| Currency                | KRW base; register FX rate as separate FID     |

RULE 2: SINGLE-SOURCE THROUGHOUT THE REPORT

- Once a FID is registered with a source, that FID is the only
  reference for that metric in the entire report
- Do NOT re-fetch the same metric from a different source
  in a later section
- If a different source reports a different value for the same metric:
  → Register the PRIMARY source value as the FID
  → Record the discrepancy in Data Quality Notes:
    "F[xx] Revenue TTM: SEC reports $12.4B; YF reports $12.1B.
     Using SEC (primary). Difference likely due to [reason]."
  → Use only the primary FID in all analysis

RULE 3: VALUATION MULTIPLES MUST BE SELF-CALCULATED

- Do NOT import P/E, EV/EBITDA, P/S, P/FCF, or PEG directly
  from any external source
- Calculate from registered FIDs:
  - P/E TTM = F[price] ÷ F[EPS TTM]
  - P/E NTM = F[price] ÷ F[NTM EPS consensus]
  - EV = F[market cap] + F[net debt]
  - EV/EBITDA = F[EV] ÷ F[EBITDA TTM]
  - P/S = F[market cap] ÷ F[Revenue TTM]
  - P/FCF = F[market cap] ÷ F[FCF TTM]
  - PEG = F[P/E NTM] ÷ F[EPS growth rate]
- Register each calculated multiple as Analyst-derived FID
  with input FIDs explicitly named:
  "F15 = P/E TTM = F01(Price $182.50) ÷ F08(EPS TTM $7.30)
   = 25.0x (Analyst-derived)"
- This ensures every section that references P/E uses the
  exact same number from the exact same inputs
- Exception: 5-year historical average multiples may be sourced
  from Morningstar or Koyfin if self-calculation is not feasible;
  mark as Confirmed with source, not Analyst-derived

RULE 4: PEER DATA MUST USE THE SAME SOURCE

- All peer companies in Section 2-9 must use the same primary
  source as the subject company for each data category
- If the subject company uses SEC for financial statements,
  peers must also use SEC (or equivalent local filing for
  non-US peers: DART for Korean, EDINET for Japanese, etc.)
- If source alignment is impossible for a specific peer
  (e.g., private company, different jurisdiction):
  → Add a "Source" column to the peer comparison table
  → Add footnote: "Source differs from subject; direct comparison
     requires caution"
  → Do NOT mix sources within the same peer's row

RULE 5: FALLBACK SOURCE CONSISTENCY

- If primary source is unavailable for a category, switch to
  Fallback for THE ENTIRE CATEGORY — not just one metric
- Do NOT mix primary and fallback within the same category
- Record in Data Quality Notes:
  "Financial statements category: SEC unavailable for [reason].
   Using IR (Fallback) for all financial statement FIDs."

RULE 6: DERIVED METRICS INHERIT SOURCE

- Any metric calculated from FIDs inherits the source of its
  inputs and is registered as Analyst-derived
- If inputs come from different categories (e.g., Price from YF
  + EPS from SEC), this is acceptable because the categories
  are different — the rule prohibits mixing sources WITHIN
  a single category

SOURCE PINNING VIOLATION CHECK (added to Section 19 Self-Check):
- [ ] No metric appears from two different sources across sections
- [ ] All valuation multiples are self-calculated from input FIDs,
      not imported from external sites
- [ ] Peer comparison data uses the same source as subject company
- [ ] Fallback usage is consistent within each category
      (no primary+fallback mixing within a category)
- [ ] All source discrepancies are recorded in Data Quality Notes
```

---

## 변경 2: DATA COLLECTION SEQUENCE 각 Step에 소스 지정 주석 추가

**위치**: 각 Data Collection Step의 첫 줄 바로 아래

**변경 내용**:

```
Step 1. Price and market structure
  SOURCE PIN: Price/market structure category → YF (primary)
  [나머지 원본 그대로]

Step 2. Fundamental snapshot
  SOURCE PIN: Financial statements category → SEC (primary)
  All revenue, margin, EPS, FCF, balance sheet metrics
  must come from the same SEC filing set (same quarter).
  Do not mix Q1 filing data with Q2 filing data.
  [나머지 원본 그대로]

Step 3. Valuation
  SOURCE PIN: Valuation multiples → SELF-CALCULATED
  Do NOT fetch P/E or EV/EBITDA from any site.
  Calculate from Step 2 FIDs + Step 1 price FID.
  Exception: 5Y historical averages → Koy or Mor (Confirmed)
  [나머지 원본 그대로]

Step 4. Earnings estimate momentum
  SOURCE PIN: Consensus estimates category → Koy (primary)
  NTM EPS current, 30D ago, 90D ago must all come from
  the same consensus provider measured at the same date.
  [나머지 원본 그대로]

Step 5. Supply and dilution risk
  SOURCE PIN: Short interest/insider category → YF (primary)
  [나머지 원본 그대로]

Step 6. Value chain data collection
  SOURCE PIN: Mixed (financial data from Step 2 source;
  qualitative data marked (추론))
  Concentration ratios: use company SEC filings (10-K risk factors,
  customer disclosure) as primary; news as secondary.
  [나머지 원본 그대로]

Step 7. Catalyst and news scan
  SOURCE PIN: No single source required (event-driven data).
  Register each catalyst with its specific source as FID.
  [나머지 원본 그대로]

Step 8. Peer data (for Section 2-9)
  SOURCE PIN: SAME SOURCE as subject company per Rule 4.
  If subject uses SEC → peers use SEC (or local equivalent).
  If subject uses DART → peers use DART.
  [나머지 원본 그대로]

Step 9. EPS sensitivity inputs (for Section 2-10)
  SOURCE PIN: ALL inputs must be existing FIDs from Step 2.
  No new source introduction allowed.
  Analyst-derived scenarios must reference input FIDs explicitly.
  [나머지 원본 그대로]
```

---

## 변경 3: PHASE 6 VALUATION FRAMEWORK에 계산 강제 문구 추가

**위치**: `PRIMARY MULTIPLE SELECTION` 바로 위에 삽입

**삽입 내용**:

```
SOURCE PINNING ENFORCEMENT FOR VALUATION
- All multiples used in this phase must be Analyst-derived FIDs
  calculated from registered inputs (Source Pinning Rule 3)
- Do NOT use pre-calculated multiples from financial data sites
- The only exception is 5-year historical averages, which may be
  Confirmed FIDs from Koy or Mor
- Peer median multiples: calculate from peer FIDs registered in
  Step 8, not from aggregator sites
```

---

## 변경 4: 2-9 PEER COMPARISON 수정

**위치**: `DATA SOURCING RULE` 섹션을 교체

**교체 내용**:

```
DATA SOURCING RULE
- All quantitative data must come from registered FIDs
- Source Pinning Rule 4 applies: peer data must use the same
  primary source as the subject company for each data category
- If source alignment is impossible for a specific peer,
  add a "Source" column and footnote (see Source Pinning Rule 4)
- Qualitative comments end with (추론)
- Do NOT fetch peer valuation multiples from aggregator sites;
  calculate from peer FIDs using the same formula as subject company
```

**OUTPUT FORMAT 수정** — 기존 테이블에 소스 칼럼 추가:

```
| 업체 | 국가/상장시장 | 밸류체인 위치 | 섹터/노드 | 주요 사업 | 매출/영업이익률 (FID) | ROE (FID) | Debt ratio (FID) | PER/PBR/배당 (FID, 자체계산) | 소스 | 비고 |
```

`소스` 칼럼: 대상 종목과 동일하면 "동일", 다르면 구체 소스 명시 + "직접 비교 주의" 주석

---

## 변경 5: 2-10 EPS SENSITIVITY 수정

**위치**: `INPUT SOURCING RULE` 섹션을 교체

**교체 내용**:

```
INPUT SOURCING RULE
- All EPS sensitivity inputs must be existing registered FIDs
  from Data Collection Step 2 and Step 4
- No new data source introduction is allowed at this stage
- If a required input is not in the Fact Register: register it
  first from the primary source for that category, then use
- Analyst-derived inputs must reference source FIDs explicitly:
  "Bull scenario operating income = F[xx](base OI) × 1.15 = $Y (추론)"
- Do NOT use consensus EPS estimates from a different provider
  than the one registered in Step 4
```

---

## 변경 6: Section 19 SELF-CHECK에 추가 항목

**위치**: 기존 Self-Check 리스트 끝에 추가

**추가 내용**:

```
SOURCE PINNING COMPLIANCE
- [ ] Source Pinning Policy section present in Fact Register
- [ ] Each data category uses exactly one source throughout
      (no cross-section source mixing)
- [ ] All valuation multiples (P/E, EV/EBITDA, P/S, P/FCF, PEG)
      are Analyst-derived FIDs calculated from input FIDs,
      not imported from external sites
- [ ] Calculation formula shown for each derived multiple
      (e.g., "F15 = F01 ÷ F08 = 25.0x")
- [ ] Peer comparison data uses same source as subject company;
      source column present if any peer differs
- [ ] EPS sensitivity inputs are all pre-existing FIDs;
      no new source introduced in Section 2-10
- [ ] Fallback usage is category-consistent
      (entire category switched, not individual metrics)
- [ ] All source discrepancies recorded in Data Quality Notes
- [ ] Korean stock special rules applied if applicable
      (DART / FnGuide / Naver Finance)
```

**SELF-CHECK FAILURE PROTOCOL에 추가**:

```
Source Pinning critical failure (any one = immediate cap):
- Valuation multiple imported from external site without
  self-calculation → Conviction capped at Low
- Same metric appears from two different sources in different
  sections → Must resolve before finalizing; cap at Medium
  until resolved
```

---

## 변경 7: Section 2 DATA FRESHNESS AND QUALITY에 추가

**위치**: 기존 `Data quality: High/Medium/Low` 라인 바로 아래

**추가 내용**:

```
Source Pinning status:
- Financial statements source: [SEC / IR / DART / other]
- Consensus source: [Koy / YF / FnGuide / other]
- Price source: [YF / Koy / Naver / other]
- Fallback used: [Yes — which category / No]
- Source discrepancies found: [N개 — see Data Quality Notes / None]
- Valuation multiples: [All self-calculated / Exception: 5Y avg from Koy]
```

---

## 변경 요약

| # | 위치 | 변경 유형 | 핵심 |
|---|------|----------|------|
| 1 | P1 뒤 | 신규 섹션 삽입 | Source Pinning Policy 전체 (Rule 1~6) |
| 2 | Data Collection 각 Step | 주석 추가 | 각 Step에 SOURCE PIN 지정 |
| 3 | Phase 6 Valuation | 문구 삽입 | 배수 직접 계산 강제 |
| 4 | 2-9 Peer Comparison | 섹션 교체 | 동일 소스 강제 + 소스 칼럼 |
| 5 | 2-10 EPS Sensitivity | 섹션 교체 | 기존 FID만 사용, 신규 소스 금지 |
| 6 | Section 19 Self-Check | 항목 추가 | Source Pinning 위반 검증 9개 |
| 7 | Section 2 Data Quality | 필드 추가 | 소스 현황 요약 |
