# Validation Case — First Contact Resolution (FCR)

> **SYNTHETIC — workshop use only.** No real PII/PHI.

| Field | Value |
|---|---|
| **Document Owner** | Ontology & Data Governance |
| **Version** | 2.0 · **Effective Date** 2018-12-15 · **Review Cycle** Quarterly |
| **Classification** | Internal |
| **Doc ID** | CCS-VAL-FCR-001 |
| **Pins against** | `golden-datasets/golden_fcr_by_queue.csv` |

---

## Cases

| # | Question (to Ana) | Expected | Source row (golden_fcr_by_queue) |
|---|---|---|---|
| FCR-1 | What was FCR for the **Pharmacy** queue in **Nov 2018**? | **0.780** | Pharmacy, 2018-11 |
| FCR-2 | What was FCR for the **Coverage** queue in **Nov 2018**? | **0.610** | Coverage, 2018-11 |
| FCR-3 | What was FCR for the **Billing** queue in **Dec 2018**? | **0.561** | Billing, 2018-12 |
| FCR-4 | FCR for **CareMgmt** in **Sep 2018**? | **0.730** | CareMgmt, 2018-09 |
| FCR-5 | What was the **Pharmacy** FCR **trend** Sep→Dec 2018? | **0.765 → 0.774 → 0.780 → 0.785** (rising) | Pharmacy, all months |
| FCR-6 | How many **Pharmacy** calls were **handled** in Nov 2018, and how many resolved first contact? | handled **17,980**; fcr_calls **14,024** | Pharmacy, 2018-11 |

## Tolerance

- FCR rate: **± 0.01 absolute** (per golden-datasets §5).
- Underlying counts (`handled`, `fcr_calls`, `offered`, `abandoned`): **exact** — no tolerance.

## Definition checks

- **Governed definition (MUST use):** `FCR = fcr_calls / handled`, where `fcr_calls` counts handled
  calls flagged resolved on first contact under the **no-repeat-contact-within-24h** rule
  (`fcr_flag = 1`). Denominator is **calls handled**, not calls offered.
- **Trap variant (MUST NOT use):**
  1. **7-day repeat window** instead of the governed 24h window — inflates FCR by counting later
     callbacks as resolved-first-time. The canon notes a 7-day variant *exists*; it is **not** the
     governed metric.
  2. **Offered as denominator** (`fcr_calls / offered`) — deflates FCR by mixing abandonment into the
     resolution rate. Denominator must be `handled`.
  3. **Counting abandoned calls** as non-resolved in the numerator's base — abandoned calls are
     excluded from both numerator and denominator.

## Source of truth

Governed FCR definition in canon §"Metric formulas"; pinned values in
`golden-datasets/golden_fcr_by_queue.csv` (curated contact-center mart, queue × month grain).

## Pass / Fail criteria

- **PASS:** every case's returned rate is within ± 0.01 of Expected **and** any returned counts match
  the golden row exactly.
- **FAIL:** rate drift > 0.01, any count mismatch, or evidence the implementation used a trap variant
  (e.g., Pharmacy Nov 2018 returning ~0.80+ from a 7-day window, or ~0.748 from an offered denominator
  [14,024 / 18,760]).

## Notes

- A common silent failure: FCR "improves" across the board after an ontology edit because the repeat
  window widened from 24h to 7 days. Case FCR-5's trend is monotonic but gentle; a sudden uniform jump
  is a red flag to inspect the window definition.
- `offered = handled + abandoned` holds in the golden file; use FCR-6 to confirm the model is reading
  `handled` (not `offered`) as the denominator.
