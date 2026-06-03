# Data Dictionary — `member_profile`

> **SYNTHETIC — workshop use only.** All data, identifiers, and metrics below are
> fabricated for the an illustrative pharmacy member-services workshop. Contains
> **no** real PII/PHI. Data window: through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Member Experience Data Domain — Member Profile Stewardship |
| **Version** | 2.0 |
| **Effective Date** | 2018-11-15 |
| **Review Cycle** | Quarterly |
| **Classification** | Restricted-PHI |
| **Doc ID** | DD-MP-001 |

---

## 1. Schema Overview

| Attribute | Detail |
|---|---|
| **Schema name** | `member_profile` |
| **Purpose** | Authoritative member dimension plus the case-management and proactive-outreach activity attached to each member. Bridges the contact center (`member_id`) to clinical/pharmacy analytics (`person_id`), and supplies demographic, plan, and risk attributes for segmentation and Star-measure cohorts. |
| **Business owner** | VP, Member Experience |
| **Technical owner** | Member Profile Data Stewardship |
| **Source system** | Enterprise MDM (member golden record) + Case Management platform + Population Health outreach engine. |
| **Refresh cadence** | `member` daily 02:00 ET (MDM batch); `case` near-real-time CDC every 30 min; `outreach` hourly from the outreach engine. |
| **Retention** | Member record retained for life of relationship + 10 years; activity 84 months online. |
| **Classification** | Restricted-PHI (all three tables carry member-level identifiers). |
| **Primary join keys** | `member_id` (PK / contact-center linkage), `person_id` (→ `pharmacy_claims`, Tuva model), `owner_agent_id` (→ `contact_center.agents`). |

---

## 2. Tables

### 2.1 `member`
- **Purpose:** Golden-record member dimension: demographics, plan/contract enrollment, low-income-subsidy / dual status, and risk score. The hub that links contact-center activity to pharmacy claims.
- **Grain:** One row per member (`member_id`). Re-enrollment after a gap creates a new enrollment span but reuses `member_id`.
- **Approx. row count:** ~2.4M members.
- **Primary key:** `member_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| member_id | VARCHAR(12) | No | PK | Enterprise member identifier. | `M00839271` | Stable; reused across enrollment spans. |
| person_id | VARCHAR(18) | No | FK | Cross-domain person key; joins to `pharmacy_claims` / Tuva. | `PSN-44820193` | 1:1 with member in synthetic data; production may be many `member_id`→1 `person_id`. |
| dob | DATE | Yes | | Date of birth. **PHI.** | `1951-04-02` | NULL ~0.4%; a few placeholder `1900-01-01`. |
| gender | VARCHAR(10) | Yes | | Administrative gender. | `F` | Domain `M`/`F`/`U`; legacy blanks. |
| state | VARCHAR(2) | Yes | | State of residence. | `PA` | Two-letter; NULL for incomplete addresses. |
| county_code | VARCHAR(5) | Yes | | FIPS county code. | `42101` | **Stored as VARCHAR** with leading zeros — do not cast to INT. |
| plan_id | VARCHAR(12) | Yes | | Current plan (PBP) identifier. | `PDP-0345` | Aligns to `pharmacy_claims.eligibility.plan_id`. |
| contract_id | VARCHAR(8) | Yes | | CMS contract identifier. | `S5678` | Used for Star/regional row-level scoping. |
| lis_flag | SMALLINT | No | | Low-Income Subsidy indicator (1/0). | `1` | Drives cost-share / Star LIS cohorts. |
| dual_flag | SMALLINT | No | | Dual-eligible (Medicare+Medicaid) indicator (1/0). | `0` | — |
| enrollment_start | DATE | Yes | | Current enrollment start. | `2018-01-01` | Span-level; gaps mean disenrollment. |
| enrollment_end | DATE | Yes | | Current enrollment end. | `2018-12-31` | NULL = currently active. |
| language | VARCHAR(20) | Yes | | Preferred language. | `English` | Free-text drift; reconcile vs `calls.language`. |
| risk_score | DECIMAL(6,3) | Yes | | Risk/acuity score (RAF-style). | `1.245` | NULL for <6-month-tenure members; not all back-filled. |

### 2.2 `case`
- **Purpose:** Case-management work items raised on behalf of a member — refills, coverage, cost, complaints, and clinical follow-up — with ownership, priority, and escalation tier.
- **Grain:** One row per case (`case_id`).
- **Approx. row count:** ~6.8M.
- **Primary key:** `case_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| case_id | VARCHAR(16) | No | PK | Unique case identifier. | `CASE-2018-774120` | — |
| member_id | VARCHAR(12) | No | FK | Member the case concerns; joins to `member`. | `M00839271` | Always populated. |
| type | VARCHAR(12) | No | | Case type. Domain: `refill`, `coverage`, `cost`, `complaint`, `clinical`. | `coverage` | Lowercase canonical. |
| status | VARCHAR(10) | No | | Lifecycle status. Domain: `open`, `pending`, `closed`. | `closed` | — |
| priority | VARCHAR(10) | Yes | | Priority. | `High` | `Low`/`Medium`/`High`/`Urgent`; NULL for legacy. |
| opened_ts | TIMESTAMP | No | | Case open time (ET). | `2018-07-14 09:45:00` | — |
| closed_ts | TIMESTAMP | Yes | | Case close time (ET). | `2018-07-18 16:20:00` | NULL while `open`/`pending`. |
| escalation_tier | VARCHAR(20) | Yes | | Highest escalation reached. | `Tier2` | `Tier1`→`Tier2`→`Supervisor`→`G&A`. |
| owner_agent_id | VARCHAR(10) | Yes | | Owning agent; joins to `contact_center.agents`. | `AGT-20471` | NULL for auto-opened/system cases. |
| ctm_flag | SMALLINT | No | | CMS Complaint Tracking Module indicator (1/0). | `0` | Feeds Complaint Rate / grievance reporting. |

### 2.3 `outreach`
- **Purpose:** Proactive member outreach attempts from population-health campaigns (adherence, gap-closure, MTM), including the recommended next-best-action and contact outcome.
- **Grain:** One row per outreach attempt (`outreach_id`); a member/campaign may have multiple attempts.
- **Approx. row count:** ~9.5M.
- **Primary key:** `outreach_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| outreach_id | VARCHAR(18) | No | PK | Unique outreach-attempt identifier. | `OUT-2018-3391042` | — |
| member_id | VARCHAR(12) | No | FK | Targeted member; joins to `member`. | `M00839271` | Always populated. |
| campaign | VARCHAR(12) | No | | Campaign type. Domain: `adherence`, `gap`, `MTM`. | `adherence` | Mixed case in source (`MTM` upper). |
| nba | VARCHAR(120) | Yes | | Recommended next-best-action text. | `Recommend 90-day refill sync` | Free-text from decisioning engine. |
| attempt_no | SMALLINT | No | | Sequential attempt number for member/campaign. | `2` | Starts at 1; resets per campaign cycle. |
| channel | VARCHAR(8) | Yes | | Outreach channel. | `phone` | `phone`/`chat`/`email`/`mail`; NULL legacy. |
| outcome | VARCHAR(12) | Yes | | Attempt result. Domain: `reached`, `voicemail`, `refused`, `converted`. | `converted` | NULL = pending/no-disposition. |
| outreach_ts | TIMESTAMP | No | | Attempt time (ET). | `2018-07-10 13:05:00` | — |

---

## 3. Relationships & Join Strategies

| From | To | Key | Cardinality | Notes |
|---|---|---|---|---|
| `case.member_id` | `member.member_id` | `member_id` | many:1 | Always inner-joinable. |
| `outreach.member_id` | `member.member_id` | `member_id` | many:1 | Always inner-joinable. |
| `case.owner_agent_id` | `contact_center.agents.agent_id` | `agent_id` | many:1 | Cross-schema; NULL for system cases (left-join). |
| `member.member_id` | `contact_center.calls.member_id` | `member_id` | 1:many | Member → all interactions. |
| `member.person_id` | `pharmacy_claims.pharmacy_claim.person_id` | `person_id` | 1:many | Bridge to claims/adherence/cost & Tuva model. |
| `member.person_id` | `pharmacy_claims.member_months.person_id` | `person_id` | 1:many | PMPM denominator linkage. |

**Recommended bridge:** to relate a contact-center interaction to pharmacy outcomes, prefer `calls.member_id → member.member_id → member.person_id → pharmacy_claim.person_id` rather than the denormalized `calls.person_id`.

---

## 4. Lineage & Source Notes

- **`member`** is the MDM golden record, daily SCD-Type-1 overwrite. `risk_score` is sourced from the risk-adjustment engine on a monthly lag and is not back-filled for short-tenure members.
- **`case`** streams from the Case Management platform via CDC; `escalation_tier` reflects the *maximum* tier touched, not the current owner's tier.
- **`outreach`** is produced by the population-health decisioning/outreach engine; `nba` and `campaign` assignment can change between cycles, so attempt history is append-only.
- `person_id` is assigned by the enterprise identity-resolution service shared with `pharmacy_claims` and the Tuva clinical model.

---

## 5. Known Gotchas

1. **`county_code` is VARCHAR with leading zeros.** Casting to INTEGER drops leading zeros and corrupts FIPS joins.
2. **Partial / gapped enrollment.** `enrollment_start`/`enrollment_end` define spans; a member can have disenrollment gaps within a year. Always intersect with `pharmacy_claims.member_months` for accurate exposure / PMPM.
3. **`enrollment_end IS NULL` means active**, not unknown — handle in date-range filters.
4. **`risk_score` sparsity.** NULL for members <6 months tenure; do not treat NULL as zero risk.
5. **`escalation_tier` semantics.** It is the high-water mark, not current state; do not infer current ownership from it.
6. **Placeholder DOBs.** A small number of `1900-01-01` values exist; exclude when computing age cohorts.
7. **PHI columns.** `dob`, `gender`, `state`, `county_code`, and all member identifiers are PHI. Restrict to `member_services`, `care_management`, `compliance`, `grievance_appeals`. `regional` role is row-level scoped by `contract_id`. Analysts receive de-identified aggregates only.
8. **`member_id` reuse across spans.** Re-enrollment reuses the key; if span-level grain is required, also key on `enrollment_start`.

---

## 6. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | Member Profile Stewardship | Initial light dictionary (3 tables, summary grain). |
| 1.5 | 2018-09-10 | Member Profile Stewardship | Added `dual_flag`, `risk_score`, `contract_id`, case `priority`/`ctm_flag`. |
| 2.0 | 2018-11-15 | Member Profile Stewardship | Full enterprise expansion: doc-control header, per-column tables, join/lineage/gotchas. |
