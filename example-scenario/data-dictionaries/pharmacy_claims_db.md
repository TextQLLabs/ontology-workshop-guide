# Data Dictionary — `pharmacy_claims`

> **SYNTHETIC — workshop use only.** All data, identifiers, and metrics below are
> fabricated for the an illustrative pharmacy member-services workshop. Contains
> **no** real PII/PHI. Data window: through 2018-12-31. Aligns to the **Tuva**
> data model via `person_id`.

| Field | Value |
|---|---|
| **Document Owner** | Pharmacy Analytics — Claims Data Engineering |
| **Version** | 2.0 |
| **Effective Date** | 2018-11-15 |
| **Review Cycle** | Quarterly |
| **Classification** | Restricted-PHI |
| **Doc ID** | DD-PC-001 |

---

## 1. Schema Overview

| Attribute | Detail |
|---|---|
| **Schema name** | `pharmacy_claims` |
| **Purpose** | Adjudicated pharmacy claim transactions with cost components and coverage phase, plus the eligibility and member-month exposure tables that serve as PMPM and adherence (PDC) denominators. Conformed to the Tuva pharmacy claim model so clinical/Star measures join cleanly on `person_id`. |
| **Business owner** | VP, Pharmacy & Clinical Analytics |
| **Technical owner** | Claims Data Engineering |
| **Source system** | PBM adjudication platform (paid-claim feed) + enrollment/eligibility system; transformed through the Tuva-aligned conformance layer. |
| **Refresh cadence** | `pharmacy_claim` daily 04:00 ET (paid-claim batch); `eligibility` and `member_months` monthly on the 5th (prior-month close), with mid-month restatements. |
| **Retention** | 84 months online; full history in archive. |
| **Classification** | Restricted-PHI (`pharmacy_claim` is member-linked via `person_id`; NDC + dates are PHI). |
| **Primary join keys** | `person_id` (→ `member_profile.member`, Tuva), `plan_id`, NPIs (`pharmacy_npi`, `prescriber_npi`). |

---

## 2. Tables

### 2.1 `pharmacy_claim`
- **Purpose:** One row per adjudicated (paid) pharmacy claim line, with full cost decomposition and Part-D coverage phase. The fact table for cost (PMPM, GDR) and adherence (PDC) analytics.
- **Grain:** One row per paid claim line (`claim_id`). Reversals/adjustments appear as separate offsetting lines.
- **Approx. row count:** ~58M (84 months).
- **Primary key:** `claim_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| claim_id | VARCHAR(22) | No | PK | Unique claim-line identifier. | `RX-2018-000451239871` | Reversals = new offsetting `claim_id`. |
| person_id | VARCHAR(18) | No | FK | Enterprise person key; joins to `member_profile.member` / Tuva. | `PSN-44820193` | Always populated. |
| ndc | VARCHAR(11) | No | | National Drug Code (11-digit). | `00071015523` | **VARCHAR with leading zeros** — never cast to numeric. **PHI** in combination. |
| drug_name | VARCHAR(120) | Yes | | Dispensed product label name. | `ATORVASTATIN 20MG TAB` | Free-text; brand/generic spelling drift. |
| fill_date | DATE | No | | Date prescription was filled. | `2018-07-09` | Adherence anchor; reversals may share date. |
| days_supply | INTEGER | Yes | | Days of therapy dispensed. | `30` | NULL/0 on reversals; PDC numerator input. |
| quantity | DECIMAL(12,3) | Yes | | Quantity dispensed (metric units). | `30.000` | Negative on reversals. |
| is_generic | SMALLINT | Yes | | Generic indicator (1/0). | `1` | GDR numerator; NULL for unclassified compounds. |
| formulary_tier | SMALLINT | Yes | | Formulary tier 1–5. | `1` | NULL for non-formulary/excluded. |
| ingredient_cost | DECIMAL(12,2) | Yes | | Drug ingredient cost. | `42.50` | Component of gross. |
| dispensing_fee | DECIMAL(10,2) | Yes | | Pharmacy dispensing fee. | `1.25` | Component of gross. |
| gross_cost | DECIMAL(12,2) | Yes | | Gross plan + member cost before rebate. | `43.75` | ≈ `ingredient_cost + dispensing_fee`; **may be VARCHAR in raw feed — cast** (see gotchas). |
| rebate_amount | DECIMAL(12,2) | Yes | | Manufacturer rebate attributed to the claim. | `5.10` | **Late-arriving** — NULL/0 until rebate cycle posts (60–120 days). |
| net_cost | DECIMAL(12,2) | Yes | | Net cost after rebate = `gross_cost − rebate_amount`. | `38.65` | Restated when rebates land; provisional before. |
| coverage_phase | VARCHAR(12) | Yes | | Part-D phase. Domain: `DEDUCTIBLE`, `INITIAL`, `GAP`, `CATASTROPHIC`. | `INITIAL` | NULL for non-Part-D/secondary. |
| pharmacy_npi | VARCHAR(10) | Yes | | Dispensing pharmacy NPI. | `1396749584` | **VARCHAR**; NULL for mail/specialty edge cases. |
| prescriber_npi | VARCHAR(10) | Yes | | Prescriber NPI. | `1023456789` | **VARCHAR**; some legacy placeholder `0000000000`. |

### 2.2 `eligibility`
- **Purpose:** Enrollment spans per person/plan used to qualify members for analytics cohorts and to derive enrolled-day exposure.
- **Grain:** One row per person/plan enrollment span.
- **Approx. row count:** ~3.1M spans.
- **Primary key:** Composite (`person_id`, `plan_id`, `enrollment_start_date`).

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| person_id | VARCHAR(18) | No | PK/FK | Person key; joins to `member_profile.member`. | `PSN-44820193` | — |
| plan_id | VARCHAR(12) | No | PK/FK | Plan (PBP) identifier. | `PDP-0345` | Aligns to `member.plan_id`. |
| enrollment_start_date | DATE | No | PK | Span start. | `2018-01-01` | Composite-key component. |
| enrollment_end_date | DATE | Yes | | Span end. | `2018-12-31` | NULL = currently enrolled. |
| days_enrolled | INTEGER | Yes | | Enrolled days within span. | `365` | Pre-computed; recheck against dates after restatement. |

### 2.3 `member_months`
- **Purpose:** One row per person per enrolled calendar month — the governed PMPM denominator and adherence period basis.
- **Grain:** One row per (`person_id`, `month`).
- **Approx. row count:** ~28M.
- **Primary key:** Composite (`person_id`, `month`).

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| person_id | VARCHAR(18) | No | PK/FK | Person key; joins to `member_profile.member`. | `PSN-44820193` | — |
| month | DATE | No | PK | First day of the enrolled month. | `2018-07-01` | Always month-start; one row per enrolled month only. |
| plan_id | VARCHAR(12) | Yes | FK | Plan in force that month. | `PDP-0345` | Can change month-to-month (plan switch). |

---

## 3. Relationships & Join Strategies

| From | To | Key | Cardinality | Notes |
|---|---|---|---|---|
| `pharmacy_claim.person_id` | `member_profile.member.person_id` | `person_id` | many:1 | Bridge to demographics / contact center. |
| `eligibility.person_id` | `member_profile.member.person_id` | `person_id` | many:1 | Cohort qualification. |
| `member_months.person_id` | `member_profile.member.person_id` | `person_id` | many:1 | PMPM denominator. |
| `pharmacy_claim.person_id` | `member_months.person_id` | `person_id` | many:1 | Numerator (cost/fills) ÷ denominator (member-months). |
| `eligibility.plan_id` / `member_months.plan_id` | `member_profile.member.plan_id` | `plan_id` | many:1 | Plan-level rollups. |
| `*.person_id` | Tuva pharmacy model | `person_id` | — | Conformed Tuva grain; clinical/Star measures join here. |

**Governed metric formulas** (apply on this schema):
`Net cost = gross_cost − rebate_amount` ·
`Cost PMPM = net_cost / member_months` (prorated member-months) ·
`GDR = generic fills / total fills` ·
`PDC = covered days / days in period` (per member-class); `Adherent = PDC >= 0.80` ·
`Adherent % = adherent members / eligible members`, by Star class.
**Star classes:** Diabetes, RASA (hypertension), Statins — PDC>=0.80, triple-weighted.

---

## 4. Lineage & Source Notes

- **`pharmacy_claim`** lands from the PBM paid-claim feed and is reshaped through the **Tuva-aligned conformance layer** so `person_id`, NDC, and cost fields match the Tuva pharmacy model. Reversals/adjustments are appended as offsetting lines, never deletes.
- **`rebate_amount`** is sourced from a separate manufacturer-rebate settlement cycle (60–120 day lag) and back-applied; `net_cost` is therefore restated retroactively.
- **`eligibility`** and **`member_months`** derive from the enrollment system at month-close, with mid-month restatements for retroactive enrollment/disenrollment.
- NDC, drug, and cost fields are validated against the formulary reference each load.

---

## 5. Known Gotchas

1. **VARCHAR-stored numerics & codes.** `ndc`, `pharmacy_npi`, `prescriber_npi` are VARCHAR with significant leading zeros — **never** cast to INTEGER. In the raw feed, `gross_cost` (and occasionally other cost fields) arrive as VARCHAR with embedded `$`/commas; cast/clean before arithmetic.
2. **Late-arriving rebates.** `rebate_amount` posts 60–120 days after fill; `net_cost` is provisional and gets restated. Lock a rebate cut-off date for reproducible cost reporting.
3. **Reversals & negatives.** Reversal/adjustment lines carry negative `quantity` and offsetting costs; net them in, do not filter blindly, or fills/cost will be overstated.
4. **PDC denominator.** Use `member_months` (prorated) for the period basis; do **not** assume a full 12 months — partial enrollment is common.
5. **Plan switching.** `member_months.plan_id` can change within a year; attribute cost to the plan in force that month, not the member's current `member.plan_id`.
6. **`coverage_phase` NULLs** occur for non-Part-D/secondary claims; exclude or bucket explicitly in phase analyses.
7. **`days_supply` 0/NULL on reversals** — exclude from PDC covered-day calculations.
8. **PHI columns.** `person_id`, `ndc`, `drug_name`, `fill_date`, and NPIs are PHI in combination. Restrict to `care_management`, `compliance`; analysts receive de-identified aggregates only; `regional` is row-level scoped by plan/contract.
9. **`eligibility.days_enrolled` can drift** from the start/end dates after restatement — recompute when precision matters.

---

## 6. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | Claims Data Eng | Initial light dictionary (3 tables, summary grain). |
| 1.5 | 2018-09-10 | Claims Data Eng | Added cost decomposition, `coverage_phase`, `formulary_tier`, NPIs. |
| 2.0 | 2018-11-15 | Claims Data Eng | Full enterprise expansion: doc-control header, per-column tables, Tuva lineage, join/gotchas, governed metrics. |
