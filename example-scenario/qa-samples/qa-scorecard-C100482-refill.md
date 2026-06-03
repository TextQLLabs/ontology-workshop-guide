# Call QA Scorecard — C100482 (Refill / Adherence)

> **SYNTHETIC — workshop use only.** No real PII/PHI. Scored per `QA-FORM-001`. Pairs with `call-transcripts/transcript-refill-adherence.md`.

| Field | Value |
|---|---|
| call_id | C100482 |
| call date | 2018-08-14 |
| queue | Pharmacy (Q-PHARM-01) |
| agent | A-2241 · Marisol Tan · Tier 1 |
| reason_code | RX-REFILL (also CLIN-ADHERENCE) |
| disposition_code | REFILL-90 (RES-FCR path) · fcr_flag = 1 |
| reviewer | QA-Lopez |
| review date | 2018-08-16 |
| **TOTAL** | **98 / 100 — PASS** |

## Category scores

| Category | Score | Notes |
|---|---|---|
| Compliance | **30 / 30** | Two-identifier verification completed before account access. No PHI/minimum-necessary issues. Disposition/reason coding accurate. |
| Accuracy | **25 / 25** | Correctly diagnosed root cause as an ~8-day **adherence gap** (last fill 2018-07-07, 30 DS) vs. a true refill-too-soon reject — rather than blindly re-pushing the fill. |
| Documentation | **13 / 15** | Outreach `O-55120` logged (NBA = 90-day conversion, outcome = converted); no case needed (FCR). **−2:** did not offer to review the member's full medication list for other gaps while in the account. |
| Communication | **20 / 20** | Plain-language, non-judgmental adherence/Star messaging; member explicitly noted the ease vs. a prior call. |
| Process | **10 / 10** | Strong NBA (90-day + auto-refill) directly addressing the disclosed recurring-gap risk; appropriate first-contact resolution. |

## Auto-fail check
None. Identity verified before disclosure; FCR correctly applied (resolved, no repeat expected).

## Coaching note
Offer a full med-list gap check when already in the account — opportunity to close adjacent gaps in one contact. Coaching only; not a defect.
