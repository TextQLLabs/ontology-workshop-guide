# Decision: One Governed 30-Day Readmission Rate

**Status:** Adopted · **Owner:** Clinical Quality + Finance/Actuarial · **Surface:** `queries/readmission_rate.tql`

## Context
"30-day readmission rate" was computed two ways:
- **Quality team:** **all-cause**, any inpatient readmission within 30 days; no planned-readmission exclusion; broad index set.
- **Finance/Actuarial:** **same-condition, unplanned**, excludes transfers/same-day rebills; CMS-HRRP-style.

All-cause (Quality) reports a **higher** rate than the CMS-style (Finance) measure for the same population → the two numbers diverged by several points and leadership wants one.

## Decision
Adopt the **CMS-style** measure as the governed `readmission_rate_30d` (`definition = "cms"`): unplanned inpatient readmission within 30 days of an index discharge, excluding transfers. Rationale: aligns with external/quality reporting and is the defensible regulatory definition.

## Rejected alternative (kept, renamed)
The **all-cause** rate is still useful for operations/outreach targeting. It is exposed via the same surface under `definition = "all_cause"` so it can never be silently substituted for the governed quality metric.

## Guardrails
- Index = `encounter_type = 'acute inpatient'` discharge; join the next acute-inpatient admit for the **same `person_id`**.
- Readmission window is **strictly >0 and <=30 days** after discharge (`DATE_DIFF(...DAY) <= 30`).
- ⚠️ Confirm `encounter_type` values and the encounter date columns on the dry run (tuva_core_v2 uses `'acute inpatient'`). Planned-readmission exclusion needs a planned/elective flag or DRG mapping — note as a follow-up if not directly available.
- Dialect: BigQuery (`DATE_DIFF`, `SAFE_DIVIDE`). On Redshift `dev.tuva`, swap to `DATEDIFF('day', d1, d2)` / `NULLIF`.

## Validation
Golden-query test: pin `readmission_rate_30d` for CY2018 once verified; alert on drift after schema changes.
