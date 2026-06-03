# Validation Case — Adherence % (PDC ≥ 0.80) by Star Class

> **SYNTHETIC — workshop use only.** No real PII/PHI.

| Field | Value |
|---|---|
| **Document Owner** | Ontology & Data Governance |
| **Version** | 2.0 · **Effective Date** 2018-12-15 · **Review Cycle** Quarterly |
| **Classification** | Internal |
| **Doc ID** | CCS-VAL-ADH-001 |
| **Pins against** | `golden-datasets/golden_adherent_pct_by_class.csv` |

---

## Cases

| # | Question (to Ana) | Expected | Source row (golden_adherent_pct_by_class) |
|---|---|---|---|
| ADH-1 | What % of **Diabetes** members were adherent (PDC ≥ 0.80) in **Dec 2018**? | **0.810** | Diabetes, 2018-12 |
| ADH-2 | Adherence % for **RASA** (hypertension) members in **Dec 2018**? | **0.840** | RASA, 2018-12 |
| ADH-3 | Adherence % for **Statins** members in **Dec 2018**? | **0.790** | Statins, 2018-12 |
| ADH-4 | **Diabetes** adherence **trend** Sep→Dec 2018? | **0.783 → 0.786 → 0.791 → 0.810** (rising) | Diabetes, all months |
| ADH-5 | In Dec 2018, how many **Diabetes** members were **eligible** and how many **adherent**? | eligible **43,020**; adherent **34,846** | Diabetes, 2018-12 |
| ADH-6 | Which **Star class** had the highest adherence in Dec 2018? | **RASA** (0.840) | all classes, 2018-12 |

## Tolerance

- Adherence %: **± 0.01 absolute** (per golden-datasets §5).
- `eligible_members`, `adherent_members`: **exact** — no tolerance.

## Definition checks

- **Governed definition (MUST use):** `PDC = covered days / days in period` per member, **capped at
  1.0**, with **overlapping fills counted once** (no double-counting of days supply). A member is
  **adherent** when `PDC ≥ 0.80`. `Adherent % = adherent_members / eligible_members`, computed within
  each **Star class** (Diabetes, RASA, Statins — triple-weighted Part D measures), at member grain
  then aggregated. Pharmacy/clinical data joins on **`person_id`**.
- **Trap variant (MUST NOT use):**
  1. **Uncapped PDC** (`> 1.0` from overlapping/early refills) — overstates adherence and can push
     members over the 0.80 threshold who would not qualify under the capped definition.
  2. **Counting overlapping days twice** — same defect, inflates the covered-days numerator.
  3. **MPR (Medication Possession Ratio)** substituted for PDC — MPR sums days supply over the
     interval and is structurally more lenient; the governed measure is **PDC**.
  4. **Claim-row count** as the denominator instead of **distinct eligible members** — mixes fill
     volume into a member-level rate.
  5. Joining pharmacy to member on `member_id` instead of `person_id` — wrong key, drops/duplicates
     members.

## Source of truth

Governed PDC/adherence definitions in canon §"Metric formulas"; pinned values in
`golden-datasets/golden_adherent_pct_by_class.csv` (pharmacy-claims + eligibility, member grain
rolled to Star class × month).

## Pass / Fail criteria

- **PASS:** each case within ± 0.01 of Expected **and** returned member counts match the golden row
  exactly; ADH-6 names RASA.
- **FAIL:** rate drift > 0.01, count mismatch, or evidence of a trap variant (e.g., Diabetes Dec 2018
  returning materially above 0.81 from uncapped PDC or MPR, or a denominator that is claim rows rather
  than eligible members).

## Notes

- The cap at 1.0 is the most common silent failure: an uncapped numerator quietly lifts borderline
  members above 0.80 and the whole class drifts up by a point or two — within nothing, but above
  tolerance against the golden file.
- Star classes are triple-weighted; a small adherence error is materially amplified in Stars scoring,
  so the exact-count checks (ADH-5) matter as much as the rate.
