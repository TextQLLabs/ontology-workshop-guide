# Call QA Scorecard — Standard Evaluation Form (Template)

> **SYNTHETIC — workshop use only.** No real PII/PHI; all identifiers fabricated. Aligned to 2018.

| Field | Value |
|---|---|
| **Document Owner** | Member Services Quality Assurance |
| **Version** | 4.1 |
| **Effective Date** | 2018-08-01 |
| **Review Cycle** | Annual |
| **Classification** | Restricted-PHI |
| **Doc ID** | QA-FORM-001 |

---

## 1. Purpose

Standard instrument QA evaluators use to score a sampled member-services call. Operationalizes the QA & Escalation Policy (`QA-POL-002`). One scorecard per sampled call; calls are scored 0–100 across five weighted categories. Calibrated monthly (`QA-CAL-2018-11`).

## 2. Scoring categories (weights sum to 100)

| Category | Weight | What's evaluated |
|---|---|---|
| **Compliance** | 30 | Two-identifier verification *before* any PHI; required opening disclosures + recording notice; minimum-necessary PHI handling; `ctm_flag` set on CMS-reportable complaints; accurate `disposition_code`/`reason_code` for regulatory tracking. |
| **Accuracy** | 25 | Correct root-cause diagnosis; correct plan/clinical info (coverage_phase, PA, formulary_tier); no member misinformation. |
| **Documentation** | 15 | `member_profile.case` opened where required; factual notes; correct disposition/reason coding; `fcr_flag=1` **only** when truly resolved with no repeat expected within 24h (governed FCR). |
| **Communication** | 20 | Empathy/tone; plain-language explanation; expectation-setting; active listening; de-escalation. |
| **Process** | 10 | Correct routing/escalation (Tier1→Tier2→Supervisor→G&A); warm transfer vs blind hand-off; hold/time management; appropriate Next-Best-Action. |
| **Total** | **100** | |

## 3. Auto-fail conditions (flagged regardless of point total)

- PHI disclosed **before** identity verification → auto-fail (Compliance).
- A CMS-reportable complaint **not** logged in CTM (`ctm_flag` missing) → major compliance defect.
- Materially incorrect coverage/clinical information given to the member.
- `fcr_flag=1` recorded when the issue is unresolved or a repeat contact is expected within 24h.

## 4. Result thresholds

| Result | Score | Action |
|---|---|---|
| **Pass** | ≥ 90 | No action; positive calls may be flagged for the calibration library. |
| **Coaching** | 80–89 | Documented coaching note to the agent. |
| **Corrective Action** | < 80 | Formal CA plan; re-monitor. |

## 5. Blank scorecard

```
call_id:            __________      agent (id / name / tier): __________
queue:              __________      reason_code / disposition_code: __________
reviewer:           __________      review date: __________

Compliance      (/30): ___    notes: ______________________________
Accuracy        (/25): ___    notes: ______________________________
Documentation   (/15): ___    notes: ______________________________
Communication   (/20): ___    notes: ______________________________
Process         (/10): ___    notes: ______________________________
TOTAL          (/100): ___    auto-fail? Y/N: ___   result: ____________
```

## 6. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 4.0 | 2017-05-01 | MS Quality Assurance | Reweighted categories; added auto-fail conditions. |
| 4.1 | 2018-08-01 | MS Quality Assurance | Added governed-FCR documentation criterion; CTM-flag compliance check. |
