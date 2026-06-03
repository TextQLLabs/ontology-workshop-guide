# Validation Case — Cost PMPM (Per Member Per Month)

> **SYNTHETIC — workshop use only.** No real PII/PHI.

| Field | Value |
|---|---|
| **Document Owner** | Ontology & Data Governance |
| **Version** | 2.0 · **Effective Date** 2018-12-15 · **Review Cycle** Quarterly |
| **Classification** | Internal |
| **Doc ID** | CCS-VAL-PMPM-001 |
| **Pins against** | `golden-datasets/golden_cost_pmpm_by_plan.csv` |

---

## Cases

| # | Question (to Ana) | Expected | Source row (golden_cost_pmpm_by_plan) |
|---|---|---|---|
| PMPM-1 | Net cost **PMPM** for plan **H1234-001** in **Dec 2018**? | **$115.37** | H1234-001, 2018-12 |
| PMPM-2 | Net cost PMPM for plan **H1234-001** in **Sep 2018**? | **$109.80** | H1234-001, 2018-09 |
| PMPM-3 | Net cost PMPM for plan **H1234-002** in **Dec 2018**? | **$127.65** | H1234-002, 2018-12 |
| PMPM-4 | Net cost PMPM for plan **H5678-001** in **Dec 2018**? | **$153.84** | H5678-001, 2018-12 |
| PMPM-5 | **H1234-001** PMPM **trend** Sep→Dec 2018? | **109.80 → 111.42 → 112.69 → 115.37** (rising) | H1234-001, all months |
| PMPM-6 | For H1234-001 Dec 2018, what **net_cost** and **member_months** produced the PMPM? | net_cost **$4,498,200**; member_months **38,990.0** (prorated) | H1234-001, 2018-12 |

## Tolerance

- Cost PMPM: **± 2% relative** (per golden-datasets §5) — absorbs prorated-denominator and finance
  reconciliation slack.
- `net_cost`: within finance rounding; `member_months`: the **prorated** value, not a full-month head
  count.

## Definition checks

- **Governed definition (MUST use):** `Cost PMPM = net_cost / member_months`, where the denominator is
  **prorated member-months** sourced from `pharmacy_claims.eligibility` / `member_months` — i.e.,
  members are credited for the fraction of the month they were enrolled (mid-month enrollment and
  disenrollment produce fractional member-months). Numerator is **`net_cost`** (post-rebate:
  `gross_cost − rebate_amount`), summed at plan × month.
- **Trap variant (MUST NOT use):**
  1. **Full-month head count** as the denominator (count of members active at any point in the month,
     each counted as a whole month) instead of prorated member-months — **understates** PMPM by
     inflating the denominator. This is the headline trap for this metric.
  2. **`gross_cost`** in the numerator instead of `net_cost` — ignores rebates and **overstates** PMPM.
  3. **Distinct member count** (members, not member-months) as the denominator — wrong unit entirely.
  4. Summing per-member PMPM (a ratio of averages vs. an average of ratios) instead of
     `Σ net_cost / Σ member_months`.

## Source of truth

Governed Cost PMPM definition in canon §"Metric formulas" (prorated member-months); pinned values in
`golden-datasets/golden_cost_pmpm_by_plan.csv`. The **finance PMPM ledger** is the external
reconciliation reference; the ± 2% tolerance is the agreed reconciliation band against it.

## Pass / Fail criteria

- **PASS:** each case within ± 2% of Expected **and** PMPM-6 returns the prorated `member_months`
  (38,990.0), not a whole-number head count, with the post-rebate `net_cost`.
- **FAIL:** PMPM drift > 2%, use of `gross_cost`, or a denominator that is a full-month head count /
  distinct member count. A FAIL that returns a *lower* PMPM than golden almost always indicates a
  non-prorated denominator; a *higher* PMPM usually indicates `gross_cost` for `net_cost`.

## Notes

- Proration is the crux: a full-month denominator and a prorated one differ by only the mid-month
  churn fraction, so the error is small in percentage terms but systematic and directional. PMPM-6's
  fractional `member_months` is the explicit tell — an integer denominator there is a definite FAIL.
- Plan IDs follow the canon `plan_id` convention (e.g., `H1234-001`). Reconcile to the finance ledger
  before re-pinning any row.
