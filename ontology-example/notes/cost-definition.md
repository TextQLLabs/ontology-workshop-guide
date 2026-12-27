# Definition: Cost PMPM (per member per month)

**Surface:** `tuva/cost_pmpm.tql` · **Owner:** Analytics CoE + Finance

## Metric
```
cost_pmpm = SUM(medical_claim.charge_amount) / member_months
```

## Decisions
- **Numerator = `charge_amount`.** In `tuva_core_v2`, `paid_amount` / `allowed_amount` are **sparsely populated** — use `charge_amount` for cost analysis (documented gotcha). Revisit if a payer-paid field is populated in the org's connector.
- **Denominator = member months** from the authoritative enrollment grain:
  - **`member_months`** table = one row per person per enrolled month → the **full-month** count.
  - **`eligibility`** spans (enrollment_start/end) → **prorated** member-months: enrolled days / 30.44 (average days per month). Spans with no end date run to the last date in the data.
  - The **full-month vs prorated** split is the planted PMPM conflict (`reference-materials/metric-definitions.md`). Governed default = **prorated** (actuarial); full-month exposed via `basis = "fullmonth"`.
- Join everything on **`person_id`**.

## Guardrails
- Never derive member-months from claims — use `member_months` / `eligibility`.
- Confirm `eligibility` column names (`enrollment_start_date` / `enrollment_end_date`) on the dry run.
- BigQuery dialect (`DATE_DIFF`, `SAFE_DIVIDE`). On Redshift `dev.tuva`, swap to `DATEDIFF`/`NULLIF`.

## Validation
Golden-query test once denominator basis is fixed: pin `cost_pmpm` for a known month; alert on drift.
