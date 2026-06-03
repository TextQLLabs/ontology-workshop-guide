# Metric Specification — Quality & CMS Star Measures

> **SYNTHETIC — workshop use only.** All names, values, and benchmarks are illustrative and contain no real PII or credentials. Data through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | VP, Quality & Stars (Medicare Advantage / Part D) |
| **Version** | 2.0 |
| **Effective Date** | 2018-10-01 |
| **Review Cycle** | Semi-annual (next review 2019-04-01) |
| **Classification** | Restricted-PHI |
| **Doc ID** | MET-QM-001 |

## Purpose & Scope

This document governs the quality and CMS Star Rating measures that tie pharmacy adherence and contact-center operations to plan-level outcomes. It is a **cross-domain** spec: its measures consume pharmacy adherence facts (MET-PH-001) and contact-center complaint/grievance facts (MET-CC-001) and roll them up to the contract level for Star scoring. Definitions are specified to be reproducible across the Stars engine, the ontology semantic layer, and compliance reporting.

**System of record.** Adherence inputs from `pharmacy_claims.pharmacy_claim` and `pharmacy_claims.eligibility`; complaint and grievance inputs from `contact_center.calls` and `member_profile.case`; survey/experience inputs from `contact_center.surveys`; member denominators from `member_profile.member`.

**Default grain.** Contract (`member.contract_id`) × measurement year × Star measure. Member-experience composites report at contract × survey wave.

**Standard population filters (applied unless noted):**
- Members enrolled in the contract during the CMS measurement window (`member.enrollment_start`, `.enrollment_end`).
- Star adherence measures inherit the PDC denominator rules from MET-PH-001 §1–2.
- Test/synthetic members excluded.

---

## 1. Star Adherence Measures — Diabetes, RASA, Statins

| Attribute | Specification |
|---|---|
| **Business definition** | The three triple-weighted Part D adherence measures: medication adherence for diabetes (oral hypoglycemics), for hypertension (RAS antagonists — RASA), and for cholesterol (statins). Each is the share of eligible members adherent (`PDC >= 0.80`) in the class. |
| **Formula** | `Star Adherent % (class) = COUNT(members WHERE PDC >= 0.80) / COUNT(eligible members in class)` per the CMS class spec; PDC computed per MET-PH-001 §1. |
| **Grain** | Contract × Star class × measurement year. |
| **Inclusions** | Members meeting the CMS class denominator (two-fill rule, minimum enrollment, age criteria where applicable). |
| **Exclusions** | Hospice; ESRD where the CMS spec excludes; members below the two-fill threshold; class-specific medical exclusions (e.g., end-stage conditions). |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim` (`person_id`, `ndc`, `fill_date`, `days_supply`), `pharmacy_claims.eligibility`; `member_profile.member.contract_id`, `.dob` |
| **Edge cases** | A member may qualify for multiple adherence measures simultaneously; each scored independently. Mid-year enrollment changes follow CMS continuous-enrollment rules. |
| **Target / benchmark** | 4-Star cut points ≈ 88% per class (illustrative, 2018 era); triple-weighted in the Part D summary. |
| **Owner** | Stars Strategy |
| **Known issues / ambiguities** | Cut points are CMS-published and shift annually; the Stars engine governs current-year cut points. PDC denominator start convention (per MET-PH-001 §1 known issues) carries through to these measures. |

---

## 2. Complaint Rate (CTM)

| Attribute | Specification |
|---|---|
| **Business definition** | The rate of complaints registered through the CMS Complaints Tracking Module (CTM), normalized per 1,000 members. A directly Star-weighted member-protection measure. |
| **Formula** | `Complaint Rate = (CTM complaints) / (members) × 1,000` |
| **Grain** | Contract × month, rolled to measurement year. |
| **Inclusions** | Complaints flagged as CTM: `contact_center.calls.complaint_flag = 1` with `disposition_code = 'CMPLT-CTM'`, and/or `member_profile.case.type = 'complaint'` with `case.ctm_flag = 1`. |
| **Exclusions** | Internal/non-CTM grievances that do not reach the CMS module; duplicate complaints about the same issue collapsed to one. |
| **Source tables/columns** | `contact_center.calls.complaint_flag`, `.disposition_code`, `.reason_code = 'CMPLT'`; `member_profile.case.type`, `.ctm_flag`; `member_profile.member` (denominator) |
| **Edge cases** | A single member with multiple distinct complaints counts each; the same complaint logged in both `calls` and `case` must be de-duplicated on `member_id` + issue. Lower is better (inverted measure). |
| **Target / benchmark** | ≤ 0.20 CTM complaints per 1,000 members per month (4-Star illustrative). |
| **Owner** | Compliance / Grievance & Appeals |
| **Known issues / ambiguities** | CTM categorization (which contacts count as a CMS complaint) is governed by compliance; the `complaint_flag` is a contact-center proxy and must be reconciled against the official CTM register monthly. |

---

## 3. Grievance Resolution Time

| Attribute | Specification |
|---|---|
| **Business definition** | The central tendency (median) of calendar days to fully resolve a member grievance, from receipt to closure. A timeliness and member-protection compliance measure. |
| **Formula** | `Grievance Resolution Time = MEDIAN(closed_ts − opened_ts)` in calendar days, over grievance cases closed in the period. |
| **Grain** | Contract × month; escalation tier × month. |
| **Inclusions** | Cases with `member_profile.case.type = 'complaint'` routed to Grievance & Appeals (`escalation_tier` reaching G&A) and `status = 'closed'`. |
| **Exclusions** | Open/pending grievances (no `closed_ts`); appeals (distinct CMS process, reported separately); cases reopened are measured to final closure. |
| **Source tables/columns** | `member_profile.case.opened_ts`, `.closed_ts`, `.type`, `.status`, `.escalation_tier`; linkage to `contact_center.calls.disposition_code = 'ESC-GA'` |
| **Edge cases** | Standard vs expedited grievances carry different CMS timeliness clocks (e.g., 30-day vs 24-hour); report median by track. Median is governed (not mean) to dampen long-tail outliers. |
| **Target / benchmark** | Median ≤ 7 calendar days for standard grievances; 100% within the 30-day CMS limit. |
| **Owner** | Grievance & Appeals |
| **Known issues / ambiguities** | Clock-start convention (date of receipt vs date logged in system) can differ by intake channel; govern to date of receipt to match CMS timeliness rules. |

---

## 4. Member-Experience Composites (CAHPS-style)

| Attribute | Specification |
|---|---|
| **Business definition** | Survey-based composites approximating CAHPS domains — getting needed prescriptions, customer service, and overall plan rating — that feed the member-experience portion of the Star Ratings. |
| **Formula** | Composite = mean of top-box rates across the constituent survey items in a domain; reported per domain and as an overall member-experience index. CSAT and NPS (MET-CC-001 §7–8) are operational proxies, distinct from the CAHPS composites. |
| **Grain** | Contract × survey wave. |
| **Inclusions** | Completed survey responses mapped to a domain via `contact_center.surveys` items and verbatim. |
| **Exclusions** | Incomplete surveys; non-sampled members; items outside the governed CAHPS crosswalk. |
| **Source tables/columns** | `contact_center.surveys.csat_score`, `.nps`, `.verbatim`, `.survey_ts`, `.call_id`; member linkage via `calls.member_id` |
| **Edge cases** | Survey sampling and case-mix adjustment follow CMS methodology; raw top-box rates are directional only until adjusted. Low cell sizes (< 30) suppressed. |
| **Target / benchmark** | Domain top-box ≥ 85% for 4-Star (illustrative). |
| **Owner** | Member Experience / Quality |
| **Known issues / ambiguities** | The internal post-call survey is **not** the official CAHPS instrument; treat composites as a leading proxy, not the scored CMS measure. Attribution governed to the call's period (per MET-CC-001 §7). |

---

## Cross-Domain Linkage

These measures are the bridge between operations, pharmacy, and Star outcomes:

| Star outcome | Upstream operational/pharmacy driver | Linking key |
|---|---|---|
| Adherence measures (§1) | Refill rate, 90-day conversion, adherence outreach (MET-PH-001 §5–6) | `person_id`, `outreach.campaign='adherence'` |
| Complaint Rate (§2) | Contact-center complaint handling, FCR (MET-CC-001 §2) | `member_id → person_id`, `complaint_flag` |
| Grievance Resolution (§3) | Escalation path Tier1 → Tier2 → Supervisor → G&A | `case.escalation_tier`, `disposition_code='ESC-GA'` |
| Member-Experience (§4) | CSAT/NPS, AHT, Service Level (MET-CC-001) | `surveys.call_id → calls` |

**Two standing reconciliation points** affect cross-domain rollups: the **FCR window (24h governed vs 7-day variant)** in MET-CC-001 §2 — which changes the operational complaint/repeat-contact picture feeding member experience — and the **Cost PMPM member-month basis (prorated governed vs full-month count)** in MET-PH-001 §4. Quality reporting consumes the governed definitions of both.

---

## Governance Notes

- **PHI handling:** `surveys`, `calls`, `case`, `member`, and `pharmacy_claim` are Restricted-PHI. The `compliance` and `grievance_appeals` roles have full access to grievance detail; `analyst` sees de-identified aggregates only; `regional` is row-level scoped by `contract_scope`.
- **Inverted measures:** Complaint Rate and Grievance Resolution Time are "lower is better"; dashboards must orient color/threshold logic accordingly.
- **Cut points:** all Star cut points are CMS-published and year-specific; the Stars engine is the authority, not this document.

---

## Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1 | 2018-07-20 | Stars Strategy | Initial shorthand measure list. |
| 1.0 | 2018-08-31 | Quality & Stars | First governed draft; adherence measures aligned to CMS classes. |
| 1.5 | 2018-09-24 | Compliance / G&A | Added complaint and grievance specs; cross-domain linkage table. |
| 2.0 | 2018-10-01 | VP, Quality & Stars | Full enterprise spec: per-measure structure, edge cases, benchmarks, cross-domain reconciliation points referenced. |
