# Care-Management Proactive-Outreach Playbook

> **SYNTHETIC — workshop use only.** All names, IDs, and data are fictitious. Never enter real PHI/PII or credentials. Data reference period through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Manager, Clinical Care Management |
| **Version** | 2.4 |
| **Effective Date** | 2018-07-15 |
| **Review Cycle** | Annual (next review 2019-07-15) |
| **Classification** | Restricted-PHI |
| **Doc ID** | CM-PB-003 |

---

## 1. Purpose

This playbook governs proactive, member-centered outreach to improve medication adherence, close gaps in care, and connect eligible members to Medication Therapy Management (MTM). It defines target cohorts, outreach cadence and attempt limits, the Next Best Action (NBA) catalog, and outcome logging to `member_profile.outreach` so that interventions are measurable against Star adherence measures.

## 2. Scope

- **In scope:** Outbound multi-channel outreach (phone, IVR, chat/secure message) for adherence, gap-in-care, and MTM campaigns routed through the **CareMgmt** queue.
- **Out of scope:** Inbound member-services handling (see MS-SOP-001), formal appeals (G&A), and prescribing decisions (clinician-owned).
- **Audience:** Care Management coordinators, clinical pharmacists, outreach analysts, and supervisors.

## 3. Definitions / Glossary

| Term | Definition |
|---|---|
| **PDC (Proportion of Days Covered)** | `covered days / days in period` per member-class; **Adherent = PDC ≥ 0.80**. |
| **Star adherence classes** | Diabetes, RASA (hypertension/RAS antagonists), Statins — each PDC-based and **triple-weighted**. |
| **Adherent %** | `adherent members / eligible members`, by Star class. |
| **NBA (Next Best Action)** | The recommended intervention recorded in `member_profile.outreach.nba`. |
| **MTM** | Medication Therapy Management; eligibility-driven comprehensive medication review. |
| **GDR** | Generic Dispensing Rate = `generic fills / total fills`. |
| **Gap in care** | A lapse between expected and actual refill (derived from `pharmacy_claim.fill_date` + `days_supply`). |
| **Outreach attempt** | A single contact try logged with `attempt_no` and `outcome`. |
| **Conversion** | Member completes the NBA (e.g., refills, switches generic, enrolls in MTM): `outcome = converted`. |

## 4. Roles & Responsibilities

| Role | Responsibility |
|---|---|
| **Outreach Analyst** | Build cohorts, assign NBA, monitor campaign performance. |
| **Care Management Coordinator** | Execute outreach attempts, log outcomes, schedule callbacks. |
| **Clinical Pharmacist** | Conduct MTM/CMR, advise on adherence barriers and generic/90-day switches. |
| **CM Supervisor** | Approve exceptions, manage workload, review escalations. |
| **Compliance** | Ensure HIPAA/CMS/TCPA-aligned outreach consent and scripting. |

### RACI

| Activity | Outreach Analyst | CM Coordinator | Clinical Pharmacist | CM Supervisor | Compliance |
|---|---|---|---|---|---|
| Cohort definition | R/A | C | C | I | I |
| NBA assignment | R/A | C | C | I | I |
| Outreach execution | I | R/A | C | C | I |
| MTM / CMR delivery | I | C | R/A | I | I |
| Outcome logging | I | R/A | C | C | I |
| Consent / script compliance | C | C | C | C | R/A |

## 5. Cohort Definitions

Cohorts are refreshed monthly from `pharmacy_claims` joined on `person_id` and member attributes on `member_id`.

| Cohort | Logic | Priority |
|---|---|---|
| **Diabetes non-adherent** | PDC < 0.80 in the Diabetes Star class; ≥ 2 fills in period | High (triple-weighted) |
| **RASA non-adherent** | PDC < 0.80 in the RASA (hypertension) class | High (triple-weighted) |
| **Statins non-adherent** | PDC < 0.80 in the Statins class | High (triple-weighted) |
| **At-risk / borderline** | PDC 0.80–0.85 in any Star class (trending down) | Medium |
| **Gap-in-care** | Expected refill date passed by > 7 days, no new claim | Medium |
| **MTM-eligible** | Meets plan MTM criteria (multiple chronic conditions / spend threshold) | High |
| **High-risk** | `member.risk_score` in top decile, or LIS/dual with adherence gap | High |

Members in multiple cohorts are de-duplicated; the highest-priority Star class drives the primary NBA.

## 6. Outreach Cadence & Attempts

1. **Trigger:** Cohort eligibility detected → first outbound attempt within **5 business days** of the adherence/gap flag.
2. **Attempt limit:** Up to **3 attempts** per campaign cycle, each logged with incrementing `attempt_no`.
3. **Channel sequencing:** Attempt 1 phone → Attempt 2 phone (alternate time-of-day) → Attempt 3 IVR/secure message. Honor channel and contact-time preferences and quiet hours.
4. **Spacing:** Minimum 48 hours between attempts; no contact during quiet hours per TCPA-aligned policy.
5. **Stop conditions:** `outcome = reached/converted/refused`, or 3 unsuccessful attempts (close cycle as `voicemail` on final no-answer).
6. **Re-entry:** Members not reached re-enter the next monthly cohort refresh unless opted out.

## 7. Next Best Action (NBA) Catalog

| NBA | When to use | Target outcome | Campaign |
|---|---|---|---|
| **Refill reminder** | Gap-in-care or upcoming run-out | Refill placed | adherence / gap |
| **Generic switch** | Brand fill with generic available (raises GDR) | Switch to generic | adherence |
| **90-day conversion** | Stable chronic therapy on 30-day fills | Convert to 90-day (`REFILL-90`) | adherence |
| **Adherence barrier counseling** | Repeated low PDC, side-effect/cost concern | Barrier resolved | adherence |
| **MTM referral / CMR** | MTM-eligible cohort | CMR scheduled/completed | MTM |
| **Cost-assistance navigation** | COST-GAP, LIS/dual eligible | Assistance enrolled | adherence |
| **Prescriber coordination** | Therapy change needs prescriber action | Outreach to prescriber | gap |

Campaign values map to `member_profile.outreach.campaign` ∈ {`adherence`, `gap`, `MTM`}.

## 8. Outcome Logging

Every attempt writes a row to `member_profile.outreach`:

| Column | Value |
|---|---|
| `outreach_id` | System-generated PK |
| `member_id` | Target member |
| `campaign` | `adherence` \| `gap` \| `MTM` |
| `nba` | NBA from §7 catalog |
| `attempt_no` | 1, 2, or 3 |
| `channel` | phone \| ivr \| chat |
| `outcome` | `reached` \| `voicemail` \| `refused` \| `converted` |
| `outreach_ts` | Timestamp of the attempt |

- Clinical follow-ups open a `member_profile.case` with `type = clinical`; MTM referrals from inbound contacts arrive with `reason_code = CLIN-MTM` / `CLIN-ADHERENCE`.
- Conversions (`converted`) are the primary success metric and feed Adherent % and GDR reporting.

## 9. Escalation Matrix

| From → To | Trigger Criteria | SLA |
|---|---|---|
| **Coordinator → Clinical Pharmacist** | Clinical question, adverse effect, complex regimen | Same day |
| **Coordinator → CM Supervisor** | Member refusal with high risk, repeated barriers, exception request | ≤ 1 business day |
| **CM → Grievance & Appeals (G&A)** | Member voices a complaint/appeal during outreach (`complaint_flag=1`) | Acknowledge ≤ 24h; route `ESC-GA` |
| **CM → Compliance** | Consent/opt-out or TCPA concern | ≤ 24h |
| **Imminent safety risk** | Suspected harm, suicidal ideation, severe reaction | Immediate warm transfer to clinician/crisis line |

## 10. Exceptions & Edge Cases

- **Opt-out / Do-Not-Call:** Suppress from all campaigns; record and honor permanently.
- **Deceased / disenrolled:** Remove from cohort; verify `enrollment_end`.
- **Unreachable after 3 attempts:** Close cycle (`voicemail`), consider alternate channel next refresh.
- **LIS/dual members:** Prioritize cost-assistance NBA before generic-switch pressure.
- **Active complaint:** Pause non-essential outreach until the complaint/appeal resolves.
- **Member declines clinically indicated action:** Document `refused`, notify pharmacist, do not coerce.

## 11. Compliance & References

- **HIPAA** — minimum-necessary; `outreach`, `member`, `case`, `pharmacy_claim` are Restricted-PHI.
- **CMS Part D** — MTM program requirements; Star Ratings adherence measures (Diabetes, RASA, Statins, triple-weighted).
- **TCPA-aligned** outreach consent, quiet-hours, and channel-preference rules.
- **Internal:** Member-Services SOP (MS-SOP-001), QA & Escalation Policy (QA-POL-002), Data Access & RBAC Standard.
- **RBAC:** Care Management operates under `care_management`; de-identified campaign aggregates available to `analyst`.

## 12. Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 1.0 | 2018-02-20 | Clinical Care Management | Initial adherence playbook (Diabetes only). |
| 2.0 | 2018-05-05 | Clinical Care Management | Added RASA/Statins, gap-in-care cohort. |
| 2.2 | 2018-06-18 | Clinical Care Management | Added NBA catalog and 3-attempt cadence. |
| 2.4 | 2018-07-15 | Manager, Clinical Care Mgmt | Standardized `member_profile.outreach` logging; added MTM cohort and RACI. |
