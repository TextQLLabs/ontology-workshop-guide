# Call QA Scorecard — C100955 (Billing Complaint / Escalation) · EXEMPLAR

> **SYNTHETIC — workshop use only.** No real PII/PHI. Scored per `QA-FORM-001`. Pairs with `call-transcripts/transcript-billing-complaint.md`. **Flagged for the calibration library.**

| Field | Value |
|---|---|
| call_id | C100955 |
| call date | 2018-11-07 |
| queue | Billing (Q-BILL-03) |
| agent | A-1885 · Priya Raman · Tier 1 |
| reason_code | COST-GAP (secondary BILL-DISPUTE, CMPLT) |
| disposition_code | CMPLT-CTM → ESC-SUP · fcr_flag = 0 · complaint_flag = 1 · case CS-45110 (ctm_flag = Y) |
| supervisor | S-0420 · Naomi Welsh (conferenced, not blind transfer) |
| reviewer | QA-Brennan |
| review date | 2018-11-09 |
| **TOTAL** | **100 / 100 — PASS (exemplar)** |

## Category scores

| Category | Score | Notes |
|---|---|---|
| Compliance | **30 / 30** | Identity verified before any claim disclosure. Recognized the **CMS-reportable** category and logged a formal CTM complaint (`ctm_flag=Y`) rather than an informal note — textbook. |
| Accuracy | **25 / 25** | Correctly diagnosed coverage-gap (donut-hole) cost-share vs. a billing error; explained the phase change in plain language; confirmed the charge was correct per benefit design. |
| Documentation | **15 / 15** | Case `CS-45110` (complaint, High, ctm_flag=Y) created; complaint nature captured precisely as the **notification** concern; disposition/complaint/escalation coding fully accurate. |
| Communication | **20 / 20** | Held empathy through a hot open; **separated** the (correct, non-disputable) cost-share from the (legitimate) notification complaint without conflating them; member de-escalated. |
| Process | **10 / 10** | Live **supervisor conference** rather than blind hand-off; supervisor set honest expectations (no reversal) while offering a forward path (care-team outreach re: lower-cost options). |

## Auto-fail check
None — and the opposite: this call is the positive model for CMS-reportable complaint handling.

## Calibration note
Use as the reference call for: (1) cost-share-vs-billing-error diagnosis, (2) CTM/CMS-reportable identification, (3) supervisor live-conference escalation. Distribute to evaluators (per `QA-CAL-2018-11` action items).
