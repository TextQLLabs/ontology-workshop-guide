# Quality Assurance & Escalation Policy

> **SYNTHETIC — workshop use only.** All names, IDs, and data are fictitious. Never enter real PHI/PII or credentials. Data reference period through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Manager, Quality Assurance & Compliance |
| **Version** | 4.1 |
| **Effective Date** | 2018-08-01 |
| **Review Cycle** | Annual (next review 2019-08-01) |
| **Classification** | Restricted-PHI |
| **Doc ID** | QA-POL-002 |

---

## 1. Purpose

This policy defines how member-services contacts are monitored for quality, how complaints and grievances are captured and resolved, how CMS-reportable complaints (CTM) are handled within required timelines, and how issues are escalated through the contact center. It establishes the QA scorecard, calibration process, and corrective-action path to protect members and ensure regulatory compliance.

## 2. Scope

- **In scope:** QA monitoring of phone/chat/IVR contacts across the **Pharmacy**, **Coverage**, **Billing**, and **CareMgmt** queues; complaint and grievance handling; escalation governance; CTM reporting.
- **Out of scope:** Formal appeals adjudication methodology (owned by Grievance & Appeals), workforce scheduling, and clinical protocols.
- **Audience:** QA analysts, agents (Tier 1/2), supervisors, Care Management, Grievance & Appeals, and Compliance.

## 3. Definitions / Glossary

| Term | Definition |
|---|---|
| **QA Score** | Weighted 0–100 evaluation of a sampled contact (see §5 scorecard). |
| **Complaint** | Any member-expressed dissatisfaction; sets `contact_center.calls.complaint_flag = 1` and opens a `case type = complaint`. |
| **Grievance** | A formal complaint requiring tracked resolution; `disposition_code = ESC-GA`. |
| **CTM** | Complaint Tracking Module — CMS-reportable complaints; `case.ctm_flag = 1`, `disposition_code = CMPLT-CTM`. |
| **Escalation Tier** | Tier 1 → Tier 2 → Supervisor → Grievance & Appeals (G&A); recorded in `case.escalation_tier`. |
| **Auto-fail** | A critical error that sets the QA score to 0 regardless of category points. |
| **Calibration** | Periodic cross-scorer alignment session to ensure consistent QA grading. |
| **Complaint Rate** | `CTM complaints / 1,000 members`. |
| **Grievance Resolution** | Median days to resolve grievances. |

### Code references
- Disposition: `ESC-T2`, `ESC-SUP`, `ESC-GA`, `CMPLT-CTM` (escalation/complaint outcomes).
- Reason: `CMPLT` (complaint), `COV-DENIED` (drives appeal rights).
- FCR governed = no repeat contact within 24h; CSAT = % surveys with `csat_score >= 4`; NPS = %promoters − %detractors (`contact_center.surveys`).

## 4. Roles & Responsibilities

| Role | Responsibility |
|---|---|
| **QA Analyst** | Sample and score contacts, document findings, run calibration. |
| **Agent (Tier 1/2)** | Capture complaints accurately, acknowledge QA feedback, complete coaching. |
| **Supervisor** | Own escalations, coaching, corrective action, exception approvals. |
| **Grievance & Appeals (G&A)** | Adjudicate grievances/appeals, manage CTM resolution. |
| **Compliance** | Ensure CMS/HIPAA adherence, own CTM submission and audit. |

### RACI

| Activity | QA Analyst | Agent | Supervisor | G&A | Compliance |
|---|---|---|---|---|---|
| Contact sampling & scoring | R/A | I | C | I | I |
| Complaint capture | C | R | A | C | I |
| CTM filing | C | R | C | A | R |
| Grievance resolution | I | I | C | R/A | C |
| Calibration | R/A | I | C | C | C |
| Corrective action | C | R | R/A | I | C |

## 5. QA Scorecard

Each sampled contact is scored across five weighted categories summing to **100**. A category may itself contain pass/fail line items.

| # | Category | Weight | Representative criteria |
|---|---|---:|---|
| 1 | **Compliance & Privacy** | 30 | Two-identifier verification before PHI; minimum-necessary disclosure; accurate disclaimers; consent handling. |
| 2 | **Accuracy & Resolution** | 25 | Correct intent (`reason_code`), correct information, correct `disposition_code`, FCR where achievable. |
| 3 | **Documentation** | 15 | Complete `contact_center.calls` fields; clear case note; correct `case` linkage and `fcr_flag`/`complaint_flag`. |
| 4 | **Communication & Empathy** | 20 | Active listening, tone, plain-language explanation, appropriate hold/transfer etiquette. |
| 5 | **Process Adherence** | 10 | Correct queue handling, escalation rules followed, callback scheduling, survey offer. |
| | **Total** | **100** | |

### Auto-fail conditions (score = 0)
- Sharing PHI without completed identity verification.
- Failing to capture a complaint / discouraging a member from filing.
- Misrepresenting benefits, appeal rights, or coverage determinations.
- Falsifying documentation.

### Scoring cadence & thresholds
- Sample **≥ 4 contacts per agent per month** (additional for new hires and outliers).
- **Pass ≥ 90**, Coaching 80–89, Corrective action < 80 or any auto-fail.
- Trends feed individual scorecards and team calibration.

## 6. Complaint & Grievance Handling

1. **Identify:** Any dissatisfaction → set `complaint_flag = 1`, `reason_code = CMPLT`, open `case type = complaint` with `priority`.
2. **Resolve at first contact** where possible (`RES-FCR`); otherwise set `RES-FU`/`CALLBK` with an owner (`case.owner_agent_id`).
3. **Grievance:** If formal/written or unresolved dissatisfaction, escalate to G&A (`disposition_code = ESC-GA`, increment `case.escalation_tier`).
4. **Appeal rights:** For `COV-DENIED`, inform the member of appeal rights and route to G&A.
5. **Never** discourage filing; never alter or backdate complaint records.

## 7. CTM (CMS-Reportable Complaint) Timelines

| Severity | Definition | Acknowledge | Resolve |
|---|---|---|---|
| **Immediate Need** | Member at risk without medication / urgent access | ≤ same day | **≤ 2 calendar days** |
| **Standard** | Non-urgent CMS-reportable complaint | ≤ 24h | **≤ 7 calendar days** |

- CTM complaints set `case.ctm_flag = 1`, `disposition_code = CMPLT-CTM`, and are **logged within 24 hours** of identification.
- Compliance owns submission to the CMS Complaint Tracking Module and monitors timeliness.
- Monitor **Complaint Rate** (CTM complaints / 1,000 members) and **Grievance Resolution** (median days) monthly.

## 8. Escalation Matrix

| From → To | Trigger Criteria | Disposition | SLA |
|---|---|---|---|
| **Tier 1 → Tier 2** | Beyond Tier 1 scope; second contact same issue | `ESC-T2`, `transferred_flag=1` | Warm transfer < 60s; resolve ≤ 1 business day |
| **Tier 2 → Supervisor** | Repeat dissatisfaction, policy exception, disenrollment threat | `ESC-SUP` | Engage same shift; callback ≤ 4 business hours |
| **Supervisor → G&A** | Formal grievance, appeal request, coverage-denial dispute | `ESC-GA` | Acknowledge ≤ 24h; per CMS timelines |
| **Any → CTM** | CMS-reportable complaint | `CMPLT-CTM`, `ctm_flag=1` | Logged ≤ 24h; resolve per §7 |

## 9. Calibration

1. **Cadence:** Monthly calibration session with all QA analysts, a supervisor, and a Compliance representative.
2. **Method:** All participants independently score the same recorded contacts, then reconcile variances.
3. **Target:** Inter-rater variance **≤ 5 points** on total score; document and re-score outliers.
4. **Output:** Updated grading guidance, scorecard clarifications, and agent coaching themes.

## 10. Exceptions & Edge Cases

- **System outage:** QA pauses scoring of affected contacts; complaint timelines still apply via downtime worksheet.
- **Disputed score:** Agent may request re-review; supervisor + second QA analyst adjudicate within 5 business days.
- **Abandoned contacts (`ABANDON`):** Excluded from QA scoring; tracked for Abandonment/Service Level only.
- **Repeated auto-fails:** Trigger formal corrective action and mandatory retraining.
- **Suspected fraud/privacy breach:** Immediate Compliance referral; preserve records.

## 11. Compliance & References

- **HIPAA Privacy & Security Rules** — minimum-necessary; PHI tables (`calls`, `surveys`, `member`, `case`, `outreach`, `pharmacy_claim`) are Restricted-PHI.
- **CMS Part D** — Chapter 18 complaints/CTM, coverage determinations, grievances, and appeals.
- **Internal:** Member-Services SOP (MS-SOP-001), Care-Management Outreach Playbook (CM-PB-003), Data Access & RBAC Standard.
- **RBAC:** QA under `compliance`/QA role; grievances under `grievance_appeals`; de-identified QA aggregates available to `analyst`.

## 12. Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 1.0 | 2018-01-30 | QA & Compliance | Initial QA scoring framework. |
| 2.0 | 2018-04-12 | QA & Compliance | Added complaint/grievance handling and tiers. |
| 3.0 | 2018-06-05 | QA & Compliance | Introduced weighted scorecard and auto-fails. |
| 4.0 | 2018-07-20 | QA & Compliance | Added CTM timelines and calibration. |
| 4.1 | 2018-08-01 | Manager, QA & Compliance | Aligned codes to governed sets; added RACI and escalation SLAs. |
