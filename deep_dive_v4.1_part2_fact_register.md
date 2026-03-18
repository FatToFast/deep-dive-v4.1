
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
P1: FACT REGISTER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
The Fact Register is the single source of truth for all
quantitative data used in this analysis.

PURPOSE
- Every number that appears anywhere in the analysis
  (tables, scores, calculations, narratives) must first be
  registered here with a unique FID
- Unregistered numbers are prohibited
- This eliminates hallucinated figures and enforces
  traceability throughout the analysis

FID FORMAT
- FID = F followed by two-digit sequence number: F01, F02, F03...
- Each FID entry contains:
  - FID code
  - Field name
  - Value (number + unit + currency if applicable)
  - Source
  - Approximate date of data
  - Status: Confirmed / Analyst-derived / N/A

CONFIRMED vs ANALYST-DERIVED vs N/A
- Confirmed: directly observed from named source in this run
- Analyst-derived: calculated from two or more Confirmed FIDs;
  mark all downstream uses with (추론)
- N/A: data not available; do not substitute estimates

FACT REGISTER CONSTRUCTION RULE
- Build the Fact Register during data collection before writing
  any analysis section
- Sections 2-9 and 2-10 may only draw from registered FIDs
- Phase 4B Value Chain Analysis quantitative claims must
  reference FIDs where data exists; qualitative claims
  must be marked (추론)
- If a required FID is N/A, the corresponding cell is N/A;
  do not infer or interpolate

FACT REGISTER OUTPUT FORMAT
| FID | Field | Value | Source | Date | Status |
|-----|-------|-------|--------|------|--------|
| F01 | Revenue TTM | $12.4B | Koy | 2025-Q1 | Confirmed |
| F02 | Operating Margin TTM | 18.2% | SEC | 2025-Q1 | Confirmed |
| F03 | 2026E EPS consensus | $4.80 | Koy | 2025-05 | Confirmed |
| F04 | 2026E Revenue derived | $13.1B | F01+F02 | — | Analyst-derived |

HALLUCINATION GUARD
The following fields must be Confirmed FIDs before use.
If Confirmed status cannot be achieved, mark N/A:
- EPS TTM and surprise history
- NTM consensus estimates and revision trend
- Short interest and days to cover
- Insider transaction net direction
- Upcoming lockup expiration dates
- Net debt / EBITDA
- 5-year historical multiple averages
- All inputs used in Section 2-10 EPS Sensitivity
- Value chain concentration ratios and supplier/customer
  dependency percentages where publicly disclosed

Required citation format: [Source / approx date]
Source key: SEC / IR / Koy / Mor / YF / SA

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
