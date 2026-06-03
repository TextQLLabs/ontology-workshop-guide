# Metric Specification — Pharmacy Adherence & Cost

> **SYNTHETIC — workshop use only.** All names, values, and benchmarks are illustrative and contain no real PII or credentials. Data through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Director, Pharmacy Clinical Analytics & Stars Strategy |
| **Version** | 2.0 |
| **Effective Date** | 2018-10-01 |
| **Review Cycle** | Semi-annual (next review 2019-04-01) |
| **Classification** | Restricted-PHI |
| **Doc ID** | MET-PH-001 |

## Purpose & Scope

This document governs the adherence, utilization, and cost metrics derived from the pharmacy claims and eligibility data marts. These metrics feed CMS Star adherence measures (see companion spec MET-QM-001), care-management outreach targeting, and finance reporting. Each definition is specified to be reproducible identically across the ontology semantic layer, the Stars engine, and analyst queries.

**System of record.** Fill-level facts originate in `pharmacy_claims.pharmacy_claim`. Enrollment and exposure come from `pharmacy_claims.eligibility` and `pharmacy_claims.member_months`. Demographics and plan attributes come from `member_profile.member`. Care-management activity comes from `member_profile.outreach`.

**Join keys.** Pharmacy and clinical data join on `person_id`. Contact-center activity links to pharmacy via `calls.member_id → member.member_id → person_id`.

**Default grain.** Member (`person_id`) × measurement year, aggregated to plan, contract, and Star measure class. Adherence measurement years follow the CMS calendar-year window.

**Standard population filters (applied unless noted):**
- Enrolled members with `eligibility.days_enrolled > 0` in the measurement period.
- Drug claims with a valid `ndc`, positive `days_supply`, and a `fill_date` within the period.
- Reversed/voided claims (negative `quantity` or `gross_cost`) netted out before metric calculation.

---

## 1. PDC — Proportion of Days Covered

| Attribute | Specification |
|---|---|
| **Business definition** | The share of days in the measurement period during which a member had medication on hand for a given therapeutic class. The CMS-endorsed adherence basis. |
| **Formula** | `PDC = (covered days in period) / (days in period)` per member per drug class, where covered days are derived from non-overlapping `days_supply` spans from the first fill of the class to period end. |
| **Grain** | Member (`person_id`) × Star drug class × measurement year. |
| **Inclusions** | Members with ≥ 2 fills of the class on ≥ 2 distinct dates (CMS two-fill rule). Days-supply capped at period end. |
| **Exclusions** | Members in hospice; members with < 2 fills; supply beyond `enrollment_end` truncated. |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim.person_id`, `.ndc`, `.drug_name`, `.fill_date`, `.days_supply`; `pharmacy_claims.eligibility.days_enrolled`, `.enrollment_start_date`, `.enrollment_end_date` |
| **Edge cases** | Overlapping fills (early refills) shift coverage forward, not additive beyond period end. Switching drugs within a class continues the same PDC numerator. Denominator = days from first fill (or enrollment start, per CMS class spec) to period/enrollment end. |
| **Target / benchmark** | Member adherent at `PDC >= 0.80`; class-level adherent rates targeted ≥ 88% for 4-Star. |
| **Owner** | Pharmacy Clinical Analytics |
| **Known issues / ambiguities** | Denominator start convention (first-fill vs enrollment-start) differs by CMS measure; the Stars engine governs per-class. Mail-order 90-day supply can mask gaps at period boundaries. |

---

## 2. Adherent %

| Attribute | Specification |
|---|---|
| **Business definition** | The proportion of eligible members who achieved adherence (`PDC >= 0.80`) within a Star drug class. The member-level rollup that maps directly to Star measure scoring. |
| **Formula** | `Adherent % = COUNT(members WHERE PDC >= 0.80) / COUNT(eligible members in class)` |
| **Grain** | Plan/contract × Star class × measurement year. |
| **Inclusions** | Members meeting the class denominator criteria (two-fill rule, minimum enrollment). |
| **Exclusions** | Members excluded from the PDC denominator (hospice, < 2 fills, ESRD where applicable). |
| **Source tables/columns** | Derived from PDC (§1); denominator from `pharmacy_claims.eligibility`; class assignment via `pharmacy_claim.ndc` → class crosswalk. |
| **Edge cases** | A member can be adherent in one class and not another; report by class, never blended into a single adherence number. |
| **Target / benchmark** | Diabetes / RASA / Statins each ≥ 88% for 4-Star (triple-weighted measures). |
| **Owner** | Stars Strategy |
| **Known issues / ambiguities** | Eligible-member denominator must match the CMS measure exactly; using the full enrolled population overstates the denominator and understates Adherent %. |

---

## 3. GDR — Generic Dispensing Rate

| Attribute | Specification |
|---|---|
| **Business definition** | The share of fills dispensed as generic rather than brand. A primary cost-efficiency and formulary-management indicator. |
| **Formula** | `GDR = COUNT(fills WHERE is_generic = 1) / COUNT(total fills)` |
| **Grain** | Plan × month; therapeutic class × month. |
| **Inclusions** | Adjudicated, non-reversed fills with a valid `ndc`. |
| **Exclusions** | Reversed claims; compounds and items with no generic equivalent (single-source brands) excluded from any GDR *opportunity* view but retained in the simple rate. |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim.is_generic`, `.ndc`, `.formulary_tier`, `.fill_date` |
| **Edge cases** | Multi-source brands (brand dispensed when generic available) are the actionable gap; pair GDR with a generic-substitution-opportunity view. 90-day fills count as one fill, not three. |
| **Target / benchmark** | ≥ 88% enterprise GDR. |
| **Owner** | Pharmacy Trend Management |
| **Known issues / ambiguities** | `is_generic` reflects the dispensed product, not therapeutic substitutability; a low GDR may be formulary-driven rather than behavioral. |

---

## 4. Cost PMPM — Net Drug Cost Per Member Per Month

| Attribute | Specification |
|---|---|
| **Business definition** | Net pharmacy cost normalized to a per-member-per-month basis, enabling comparison across populations and periods of differing size and enrollment duration. The headline pharmacy trend metric. |
| **Formula (governed)** | `Cost PMPM = SUM(net_cost) / (prorated member-months)` where `net_cost = gross_cost − rebate_amount` and member-months are **prorated by actual days enrolled** (`eligibility.days_enrolled / days_in_month`), summed across `pharmacy_claims.member_months`. |
| **Grain** | Plan/contract × month; therapeutic class × month. |
| **Inclusions** | Net cost of adjudicated claims; member-months for all enrolled members in the period (whether or not they filled). |
| **Exclusions** | Reversed claims netted out; members with zero enrolled days in the month contribute no member-month. |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim.net_cost`, `.gross_cost`, `.rebate_amount`, `.fill_date`; `pharmacy_claims.member_months.person_id`, `.month`, `.plan_id`; `pharmacy_claims.eligibility.days_enrolled` |
| **Edge cases** | Mid-month enrollment/disenrollment: a member enrolled 15 of 30 days contributes 0.5 member-months under the governed (prorated) basis. High-cost catastrophic-phase claims (`coverage_phase = 'CATASTROPHIC'`) can dominate small populations — report median alongside mean for small cells. |
| **Target / benchmark** | Trend target ≤ +6% YoY net PMPM. |
| **Owner** | Pharmacy Finance / Trend |
| **⚠ Known issues / definitional ambiguities — RECONCILIATION POINT** | **Two member-month bases are in active use.** The **governed** basis uses **prorated member-months** (fractional credit by `days_enrolled`), so a member enrolled half a month counts as 0.5. The **full-month-count variant** (used historically by some finance extracts) credits a whole member-month to anyone enrolled for any part of the month. The full-month basis inflates the denominator and therefore **understates** Cost PMPM, with the gap widening in months of high enrollment churn (open-enrollment and Jan/Dec boundaries). Reports MUST state which basis is in force; the ontology governs the **prorated** basis. The full-month figure, where used, must be labeled `Cost_PMPM_fullmonth` and never substituted silently. |

---

## 5. Refill Rate

| Attribute | Specification |
|---|---|
| **Business definition** | The rate at which members complete an expected next refill within an on-time window, a leading behavioral indicator that anticipates PDC erosion before the measurement year closes. |
| **Formula** | `Refill Rate = COUNT(on-time refills) / COUNT(expected refills due)` where an expected refill is due at `prior fill_date + days_supply` and "on-time" is within a grace window (default ±7 days). |
| **Grain** | Member × class × month; care-management cohort × month. |
| **Inclusions** | Members with an established fill history (≥ 1 prior fill) in the class. |
| **Exclusions** | First-ever fills (no expected-refill anchor); discontinued therapies (prescriber-directed stop). |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim.fill_date`, `.days_supply`, `.ndc`, `.person_id`; care-management linkage via `member_profile.outreach.campaign = 'adherence'` |
| **Edge cases** | Early refills (stockpiling) count as on-time but should be monitored. A missed expected refill triggers an `adherence` outreach (`outreach.nba`). |
| **Target / benchmark** | ≥ 90% on-time for actively managed adherence cohorts. |
| **Owner** | Care Management Analytics |
| **Known issues / ambiguities** | Grace window (±7 days) is a tunable convention; align with the PDC gap definition to avoid contradictory adherence signals. |

---

## 6. 90-Day Conversion %

| Attribute | Specification |
|---|---|
| **Business definition** | The share of eligible chronic-therapy members converted from 30-day to 90-day (extended-supply / mail-order) fills. Extended supply is associated with higher PDC and lower per-fill cost. |
| **Formula** | `90-Day Conversion % = COUNT(members with a 90-day fill in class) / COUNT(eligible chronic-therapy members in class)`. Operationally, conversions are recorded against `disposition_code = 'REFILL-90'` events and confirmed by `days_supply >= 90` claims. |
| **Grain** | Plan × class × month; outreach campaign × month. |
| **Inclusions** | Members on maintenance medications in Star classes; conversions confirmed by a subsequent `days_supply >= 90` fill. |
| **Exclusions** | Acute/short-course therapies; members already on 90-day supply at period start (count as already-converted in stock, not in flow). |
| **Source tables/columns** | `pharmacy_claims.pharmacy_claim.days_supply`, `.ndc`, `.person_id`; `member_profile.outreach.outcome = 'converted'`, `.campaign`; `contact_center.calls.disposition_code = 'REFILL-90'` |
| **Edge cases** | A scheduled `REFILL-90` disposition without a confirming 90-day claim is a *pending* conversion, not a realized one — report intent vs realized separately. |
| **Target / benchmark** | ≥ 60% of eligible chronic members on 90-day supply. |
| **Owner** | Care Management / Mail-Order Strategy |
| **Known issues / ambiguities** | Conversion can be measured as a stock (% currently on 90-day) or a flow (% newly converted in period); label which is reported. |

---

## Cross-Metric Governance Notes

- **Class crosswalk:** Star-class assignment (Diabetes, RASA, Statins) is driven by an `ndc`-to-class crosswalk governed by the Stars engine; PDC, Adherent %, and conversion metrics all consume the same crosswalk to stay consistent.
- **Net vs gross:** all cost metrics use `net_cost = gross_cost − rebate_amount` unless a gross view is explicitly requested.
- **PHI handling:** `pharmacy_claim`, `member`, and `outreach` are Restricted-PHI; the `analyst` role sees de-identified aggregates only.
- **Two standing reconciliation points** are tracked at the program level: **Cost PMPM member-month basis (prorated governed vs full-month count)** in §4, and **FCR window (24h governed vs 7-day variant)** in the companion contact-center spec (MET-CC-001 §2).

---

## Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1 | 2018-07-18 | Pharmacy Analytics | Initial shorthand metric list. |
| 1.0 | 2018-08-30 | Pharmacy Clinical Analytics | First governed draft; PDC and Adherent % aligned to CMS specs. |
| 1.5 | 2018-09-22 | Pharmacy Finance | Added Cost PMPM; flagged member-month basis divergence. |
| 2.0 | 2018-10-01 | Director, Pharmacy Clinical Analytics & Stars Strategy | Full enterprise spec: per-metric structure, edge cases, benchmarks, Cost PMPM reconciliation point formalized. |
