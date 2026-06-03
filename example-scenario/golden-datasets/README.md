# Golden Datasets & Test Harness

> **SYNTHETIC — workshop use only.** All data is fabricated for the Pharmacy Member-Services
> contact-center scenario. Contains no real PII, PHI, credentials, or member identifiers.
> Dates align to the canon data window (through 2018-12-31).

| Field | Value |
|---|---|
| **Document Owner** | Ontology & Data Governance (Analytics Enablement) |
| **Version** | 2.0 |
| **Effective Date** | 2018-12-15 |
| **Review Cycle** | Quarterly, or on any governed-metric definition change |
| **Classification** | Internal |
| **Doc ID** | CCS-GOLD-001 |

---

## 1. Purpose

These files are **known-correct expected outputs** for the contact-center ontology's governed
metrics. They exist so that metric behavior is **validated, not asserted**: each golden file pins
the expected value of one metric at a known grain, and each row becomes a **golden-query regression
test**. When the ontology is changed — a join rewired, a filter added, a definition "improved" — the
golden queries re-run and we **alert on drift** between Ana's computed value and the pinned value.

A golden dataset is therefore the contract between the business definition (see canon §"Metric
formulas") and the implemented semantic layer. If the implementation and the golden file disagree,
exactly one of them is wrong, and the disagreement is caught before it reaches a stakeholder.

## 2. How they are used to validate the ontology

1. **Pin.** Each governed metric is computed once, by hand or from the trusted source, at a fixed
   grain (e.g., FCR by queue by month) and frozen into a golden CSV.
2. **Author the golden query.** The corresponding question is posed to Ana against the ontology
   (e.g., *"FCR for the Pharmacy queue in Nov 2018"*). The query is parameterized to return the same
   grain as the golden file.
3. **Compare.** Ana's result is diffed against the golden row within the metric's tolerance
   (§5). Match → PASS. Drift beyond tolerance → FAIL.
4. **Gate.** Golden queries run on every ontology change (definition edit, model rebuild, source
   refresh). A FAIL blocks promotion of the change until reconciled.
5. **Trace failures.** A FAIL points at one of three causes: (a) the implementation diverged from
   the governed definition, (b) the source data changed legitimately and the golden must be
   re-pinned, or (c) the trap variant (§ validation-sets) silently replaced the governed definition.

The paired **validation-sets/** directory holds the human-readable test cases — each references the
golden file it checks against, states the governed definition, and names the **trap variant** the
metric must *not* use.

## 3. Files in this directory

| Golden file | Metric pinned | Grain | Canon formula |
|---|---|---|---|
| `golden_fcr_by_queue.csv` | First Contact Resolution | queue × month | `FCR = fcr_calls / handled` (governed: no repeat contact within 24h) |
| `golden_aht_by_call_type.csv` | Average Handle Time | reason_code | `AHT = (talk_sec + hold_sec + acw_sec) / calls_handled` |
| `golden_adherent_pct_by_class.csv` | Adherence rate (PDC ≥ 0.80) | star_class × month | `Adherent % = adherent_members / eligible_members` |
| `golden_cost_pmpm_by_plan.csv` | Cost PMPM | plan_id × month | `Cost PMPM = net_cost / member_months` (governed: prorated member-months) |

### Column dictionaries

**`golden_fcr_by_queue.csv`** — `queue` (Pharmacy \| Coverage \| Billing \| CareMgmt), `month`
(YYYY-MM), `offered` (calls offered to queue), `handled` (calls answered/handled), `abandoned`
(abandoned in queue; `offered = handled + abandoned`), `fcr_calls` (handled calls with
`fcr_flag = 1`), `fcr_rate` (`= fcr_calls / handled`, rounded to 3dp). Abandonment is derivable as
`abandoned / offered`.

**`golden_aht_by_call_type.csv`** — `reason_code` (canon reason set), `calls` (calls handled for
that reason), `avg_talk_sec`, `avg_hold_sec`, `avg_acw_sec` (mean component seconds per call),
`aht_sec` (`= avg_talk_sec + avg_hold_sec + avg_acw_sec`).

**`golden_adherent_pct_by_class.csv`** — `star_class` (Diabetes \| RASA \| Statins; triple-weighted
Part D measures), `month` (YYYY-MM), `eligible_members` (denominator: members eligible for the
measure), `adherent_members` (members with PDC ≥ 0.80), `adherent_pct` (`= adherent_members /
eligible_members`, 3dp).

**`golden_cost_pmpm_by_plan.csv`** — `plan_id`, `month` (YYYY-MM), `net_cost` (sum of claim
`net_cost`, post-rebate, in USD), `member_months` (**prorated** member-months from eligibility — may
be fractional to reflect mid-month enrollment/disenrollment), `cost_pmpm` (`= net_cost /
member_months`, 2dp).

## 4. Internal consistency guarantees

Every golden file is self-checking. The following identities hold to the stated rounding and are
asserted by the harness before any golden query is run:

- FCR: `offered = handled + abandoned` and `fcr_rate = round(fcr_calls / handled, 3)`.
- AHT: `aht_sec = avg_talk_sec + avg_hold_sec + avg_acw_sec`.
- Adherence: `adherent_pct = round(adherent_members / eligible_members, 3)` and
  `adherent_members ≤ eligible_members`.
- Cost PMPM: `cost_pmpm = round(net_cost / member_months, 2)`; `member_months` is prorated, not a
  full-month head count.

If a row fails an identity check, the golden file itself is rejected — a bad ruler cannot measure.

## 5. Tolerance conventions

Tolerances absorb rounding and benign floating-point/aggregation-order differences, **not**
definition changes. A definition change must move the golden file, not be hidden under tolerance.

| Metric | Tolerance | Rationale |
|---|---|---|
| FCR (rate) | ± 0.01 absolute | 3dp pinning; rounding at the rate level |
| AHT (seconds) | ± 2 s absolute | integer-second component rounding |
| Adherence % | ± 0.01 absolute | 3dp pinning; member-count integer rounding |
| Cost PMPM | ± 2% relative | prorated denominator + finance reconciliation slack |

Counts (`offered`, `handled`, `calls`, `eligible_members`, `member_months`) are exact — any
deviation is a FAIL, not within tolerance.

## 6. Ownership & refresh

- **Owner:** Ontology & Data Governance. No golden file changes without owner sign-off recorded in
  the Revision History below.
- **Refresh trigger:** re-pin a golden file when (a) the trusted source is legitimately restated, or
  (b) a governed definition changes via the metric-governance process. A re-pin must cite the source
  run and the reason; it must never be done merely to make a failing test pass.
- **Source of truth:** governed metric definitions in the canon; underlying values from the
  curated contact-center / pharmacy-claims marts at the stated grain. For Cost PMPM, the finance
  PMPM ledger is the reconciliation reference.

## 7. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-11-30 | Ontology & Data Governance | Initial three single-row golden files (FCR, AHT, Adherence). |
| 2.0 | 2018-12-15 | Ontology & Data Governance | Expanded to full grain (queues × Sep–Dec; full reason set; all Star classes × Sep–Dec). Added explicit component/denominator columns. Added `golden_cost_pmpm_by_plan.csv`. Documented test harness, consistency checks, tolerance and refresh conventions. |
