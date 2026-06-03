# Standard Operating Procedure — Member-Services Call Handling

> **SYNTHETIC — workshop use only.** All names, IDs, and data are fictitious. Never enter real PHI/PII or credentials. Data reference period through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Director, Member Services Operations |
| **Version** | 3.2 |
| **Effective Date** | 2018-07-01 |
| **Review Cycle** | Annual (next review 2019-07-01) |
| **Classification** | Restricted-PHI |
| **Doc ID** | MS-SOP-001 |

---

## 1. Purpose

This Standard Operating Procedure (SOP) defines the end-to-end process for handling inbound and outbound member-services contacts in the pharmacy contact center. It standardizes identity verification, system lookups, intent resolution, documentation, and escalation so that every member receives a consistent, compliant, and resolution-focused experience. It also defines the data captured on every contact so downstream reporting (AHT, FCR, Service Level, CSAT) and the member ontology remain accurate.

## 2. Scope

- **In scope:** All phone, chat, and IVR-deflected contacts routed to the **Pharmacy**, **Coverage**, **Billing**, and **CareMgmt** queues handled by Tier 1 and Tier 2 agents.
- **Channels:** phone, chat, ivr (per `contact_center.calls.channel`).
- **Out of scope:** Clinical decision-making reserved for licensed pharmacists/clinicians, formal appeals adjudication (owned by Grievance & Appeals), and benefit design.
- **Audience:** Member-services agents (Tier 1/2), team leads, supervisors, QA, and Care Management coordinators.

## 3. Definitions / Glossary

| Term | Definition |
|---|---|
| **Member** | A covered individual identified by `member_profile.member.member_id`, linked to clinical/pharmacy data via `person_id`. |
| **Contact / Call** | A single interaction recorded in `contact_center.calls` (`call_id`), across any `channel`. |
| **Disposition** | The end-state outcome of a contact, stored in `disposition_code` and defined in `contact_center.dispositions`. |
| **Reason Code** | The member's primary intent, stored in `reason_code` and defined in `contact_center.reason_codes`. |
| **FCR (First-Contact Resolution)** | `fcr_flag = 1`; governed definition = no repeat contact within 24h (a 7-day variant exists for trend analysis). |
| **Case** | A unit of work tracked in `member_profile.case` (`type` ∈ refill, coverage, cost, complaint, clinical). |
| **PA** | Prior Authorization (`reason_code = RX-PA`, `disposition_code = PA-SUBMIT`). |
| **CTM** | Complaint Tracking Module — CMS-reportable complaints; `case.ctm_flag = 1`, `disposition_code = CMPLT-CTM`. |
| **LIS / Dual** | Low-Income Subsidy / dual-eligible status (`member.lis_flag`, `member.dual_flag`). |
| **AHT** | Average Handle Time = `(talk_sec + hold_sec + acw_sec) / calls_handled`. |

### Disposition codes (`contact_center.dispositions`)
`RES-FCR` (resolved first contact) · `RES-FU` (resolved after follow-up) · `ESC-T2` (escalate Tier 2) · `ESC-SUP` (escalate supervisor) · `ESC-GA` (Grievance & Appeals) · `CMPLT-CTM` (CMS-reportable complaint) · `PA-SUBMIT` (prior auth submitted) · `REFILL-90` (90-day conversion) · `CALLBK` (callback scheduled) · `ABANDON` (abandoned in queue).

### Reason codes (`contact_center.reason_codes`)
`RX-REFILL` · `RX-PA` · `COV-DENIED` · `COST-GAP` · `BILL-DISPUTE` · `CMPLT` · `CLIN-ADHERENCE` · `CLIN-MTM`.

## 4. Roles & Responsibilities

| Role | Responsibility |
|---|---|
| **Tier 1 Agent** | Verify identity, resolve routine intents, document disposition/reason, schedule callbacks. |
| **Tier 2 Senior Agent** | Handle escalated coverage/PA/billing issues, complex cost-share questions, warm transfers. |
| **Team Lead / Supervisor** | Real-time queue oversight, supervisor escalations, exception approvals. |
| **Care Management Coordinator** | Receive `CLIN-ADHERENCE`/`CLIN-MTM` referrals; own outreach cases. |
| **Grievance & Appeals (G&A)** | Adjudicate `ESC-GA` cases and formal CTM complaints. |
| **QA Analyst** | Score sampled contacts, run calibration, flag compliance gaps. |
| **Compliance** | Own HIPAA/CMS policy interpretation and audit. |

### RACI

| Activity | Tier 1 | Tier 2 | Supervisor | Care Mgmt | G&A | Compliance |
|---|---|---|---|---|---|---|
| Identity verification | R/A | R | I | I | I | C |
| Intent resolution (routine) | R/A | C | I | I | — | I |
| PA submission | R | A | C | I | — | I |
| Complaint capture (CTM) | R | R | A | I | C | C |
| Escalation to G&A | C | R | A | I | R | C |
| Adherence/MTM referral | R | C | I | A | — | I |
| Contact documentation | R/A | R/A | C | C | C | I |

## 5. Procedure

### 5.1 Greeting & Channel Capture
1. Answer within the queue service-level target (`contact_center.queues.service_level_target_sec`; Pharmacy target = 30s, 80/30 standard). Provide the approved greeting and identify yourself by agent first name and ID.
2. The platform opens a `contact_center.calls` record (`call_id`) and stamps `start_ts`, `queue_id`, `channel`, `agent_id`, and `language`.

### 5.2 Identity Verification (required before any PHI)
3. Collect **two identifiers** matching `member_profile.member`: `member_id` plus one of `dob`, full name + `state`, or address on file. For dependents, verify the primary subscriber relationship.
4. If verification fails after two attempts, do **not** disclose PHI. Offer to mail information to the address on file. Document with `disposition_code = CALLBK` or `RES-FU` as appropriate and note the failure in case comments.
5. Honor authorized-representative and POA flags. For minors and protected diagnoses, follow Restricted-PHI handling.

### 5.3 Member Lookup & Context
6. Retrieve the member context:
   - **Plan/eligibility:** `member.plan_id`, `contract_id`, `enrollment_start/end`, `lis_flag`, `dual_flag`, `risk_score`; cross-check `pharmacy_claims.eligibility` (`days_enrolled`).
   - **Recent claims:** `pharmacy_claims.pharmacy_claim` by `person_id` — `drug_name`, `ndc`, `fill_date`, `days_supply`, `formulary_tier`, `coverage_phase`, `net_cost`.
   - **Open cases:** `member_profile.case` where `status` ∈ (open, pending).
7. Note any active Care Management outreach (`member_profile.outreach`) so messaging is consistent.

### 5.4 Intent Resolution
8. Classify intent and set `reason_code`. Resolve per the matching path:

   - **Refill (`RX-REFILL`):** Confirm pharmacy, `days_supply`, remaining fills. Offer 90-day conversion when eligible → `disposition_code = REFILL-90`. Resolve same-contact where possible (`RES-FCR`, `fcr_flag = 1`).
   - **Prior Authorization (`RX-PA`):** Confirm prescriber, drug, and formulary status (`formulary_tier`). Initiate PA → `disposition_code = PA-SUBMIT`; open a `case` of `type = coverage`. Set member expectation on turnaround.
   - **Coverage denial (`COV-DENIED`):** Explain denial reason and formulary alternatives. If member disputes, advise of appeal rights and route to G&A → `ESC-GA`.
   - **Cost / coverage-gap (`COST-GAP`):** Explain `coverage_phase` (DEDUCTIBLE/INITIAL/GAP/CATASTROPHIC) and cost-share. Surface LIS/dual assistance where flagged.
   - **Billing dispute (`BILL-DISPUTE`):** Verify charges against claim `gross_cost`/`net_cost`; open `case type = cost` if not resolvable on contact.
   - **Complaint (`CMPLT`):** See §5.6.
   - **Adherence / MTM (`CLIN-ADHERENCE` / `CLIN-MTM`):** Refer to Care Management; open `case type = clinical`; do not provide clinical advice beyond approved scripts.

### 5.5 Documentation (required on every contact)
9. Before wrap, complete the `contact_center.calls` record:
   - `disposition_code`, `reason_code`, `fcr_flag`, `transferred_flag`, `escalated_flag`, `complaint_flag`.
   - System stamps `end_ts`, `talk_sec`, `hold_sec`, `acw_sec`, `wait_sec` (drives AHT/Service Level).
10. Write a concise, factual case note (who/what/resolution/next step). Link any opened `case_id`. Do not record full payment-card or non-essential PHI in free text.
11. For unresolved items, set `disposition_code = RES-FU` or `CALLBK` and schedule the follow-up with owner (`case.owner_agent_id`).

### 5.6 Complaint Capture
12. Any member-expressed dissatisfaction sets `complaint_flag = 1` and opens a `case type = complaint`.
13. If CMS-reportable, set `case.ctm_flag = 1`, `disposition_code = CMPLT-CTM`, and follow the CTM timelines in QA-POL-002. Never discourage a member from filing.

### 5.7 Close
14. Recap resolution, confirm member understanding, offer the post-contact survey (`contact_center.surveys`: `csat_score`, `nps`, `verbatim`), and close per the approved script.

## 6. Escalation Matrix

| From → To | Trigger Criteria | Disposition | SLA |
|---|---|---|---|
| **Tier 1 → Tier 2** | Complex PA/coverage/billing beyond Tier 1 scope; second contact on same issue | `ESC-T2`, `transferred_flag=1` | Warm transfer < 60s; resolve ≤ 1 business day |
| **Tier 2 → Supervisor** | Repeat dissatisfaction, policy exception, threat to disenroll | `ESC-SUP` | Engage same shift; callback ≤ 4 business hours |
| **Supervisor → G&A** | Formal appeal request, coverage-denial dispute, CTM-eligible complaint | `ESC-GA` | Acknowledge ≤ 24h; route per CMS timelines |
| **Any → CTM filing** | CMS-reportable complaint | `CMPLT-CTM`, `ctm_flag=1` | Logged ≤ 24h |

## 7. Exceptions & Edge Cases

- **Identity verification failure:** PHI withheld; mail-to-address only (§5.2).
- **Authorized representative / POA:** Disclose only after verifying authorization on file.
- **Language access:** Engage interpreter line; record `language`; never use a minor as interpreter.
- **System outage:** Use downtime worksheet; backfill `contact_center.calls` within 24h.
- **Abandoned contacts:** System sets `disposition_code = ABANDON`; counts toward Abandonment, excluded from AHT/FCR.
- **Suspected fraud/abuse:** Do not confront; document factually and refer to Compliance/SIU.
- **Imminent member safety/clinical risk:** Warm-transfer to a licensed pharmacist immediately; open `case type = clinical`.

## 8. Compliance & References

- **HIPAA Privacy & Security Rules** — minimum-necessary disclosure; PHI tables (`calls`, `surveys`, `member`, `case`, `outreach`, `pharmacy_claim`) are Restricted-PHI.
- **CMS Part D** — Chapter 18 (complaints/CTM), coverage determinations, and appeals timelines.
- **Internal:** QA & Escalation Policy (QA-POL-002), Care-Management Outreach Playbook (CM-PB-003), Data Access & RBAC Standard.
- **RBAC:** Agents operate under `member_services`; clinical referrals visible to `care_management`; G&A under `grievance_appeals`.

## 9. Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 1.0 | 2018-01-15 | Member Services Ops | Initial SOP. |
| 2.0 | 2018-04-02 | Member Services Ops | Added chat channel, expanded PA path. |
| 3.0 | 2018-06-10 | Member Services Ops | Aligned disposition/reason codes to governed code sets. |
| 3.2 | 2018-07-01 | Director, MS Operations | Added RACI, escalation SLAs, CTM capture steps. |
