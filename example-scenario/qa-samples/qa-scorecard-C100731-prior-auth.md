# Call QA Scorecard — C100731 (Coverage / Prior Authorization)

> **SYNTHETIC — workshop use only.** No real PII/PHI. Scored per `QA-FORM-001`. Pairs with `call-transcripts/transcript-prior-auth-coverage.md`.

| Field | Value |
|---|---|
| call_id | C100731 |
| call date | 2018-09-26 |
| queue | Coverage (Q-COV-02) |
| agent | A-3107 · Devon Pierce · Tier 1 |
| reason_code | RX-PA (secondary COV-DENIED) |
| disposition_code | PA-SUBMIT → ESC-T2 · fcr_flag = 0 · case CS-44021 |
| reviewer | QA-Okafor |
| review date | 2018-09-28 |
| **TOTAL** | **95 / 100 — PASS** |

## Category scores

| Category | Score | Notes |
|---|---|---|
| Compliance | **30 / 30** | Identity verified before disclosure. Proactively explained appeal/G&A rights and warned against paying cash pre-decision — strong compliance instinct. |
| Accuracy | **25 / 25** | Correct reframe: distinguished "not covered" from **"PA required"** (on formulary, tier 3); corrected the member's misunderstanding accurately. |
| Documentation | **15 / 15** | Case `CS-44021` opened (coverage, High); prescriber flagged for PA with criteria; expedited-eligible note attached; escalation/disposition coding correct. |
| Communication | **20 / 20** | Set scope boundary (no authority to waive PA) without sounding dismissive; managed an anxious member well; warm-transfer brief so member didn't repeat. |
| Process | **5 / 10** | Correct routing + warm transfer to Tier-2. **−5:** total hold 138s on the high side and the agent did not set a clear time expectation before the second hold. *(Wait 64s exceeded the 30s SL target — queue staffing, noted but not scored against the agent.)* |

## Auto-fail check
None. PA correctly routed to clinical review (no improper waiver); FCR correctly **not** claimed (Tier-2 ownership required).

## Coaching note
Set an explicit "this will take about X" before longer holds; otherwise an exemplar handling of a coverage/PA escalation.
