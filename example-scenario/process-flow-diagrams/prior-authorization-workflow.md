# Process Flow: Prior Authorization (PA)

> **SYNTHETIC — workshop use only.** All names, codes, and values are fabricated for the Northwind Health ontology workshop. Never use real PII or credentials. Dates align to 2018.

| Field | Value |
|---|---|
| Document Owner | Clinical Coverage & Utilization Management |
| Version | 2.0 |
| Effective Date | 2018-09-01 |
| Review Cycle | Annual |
| Classification | Restricted-PHI |
| Doc ID | PF-CC-002 |

## Purpose
Define how a prior-authorization or step-therapy request moves from initiation through clinical decision, dispense, or appeal, so that coverage outcomes are dispositioned with governed `disposition_code`/`reason_code` values and the path feeds coverage-denial, gap-cost, and grievance metrics.

## Scope
Covers PA, step-therapy, and non-formulary exception requests originating from a member, prescriber, or contact-center agent in the `Coverage` queue (`reason_code = RX-PA` or `COV-DENIED`). Includes formulary check, clinical-criteria review, decision notification, and the appeal path through Grievance & Appeals (G&A). Out of scope: routine non-PA refills (see Call Resolution flow; `REFILL-90`).

## Process Flow

```mermaid
flowchart TD
  subgraph Member[Member / Prescriber]
    A[Drug request]
    K[Member notified of decision]
  end

  subgraph Agent[Tier1 Agent · Coverage queue]
    B{On formulary?}
    B1[Non-formulary exception path]
    C{PA / step therapy required?}
  end

  subgraph Clinical[Clinical UM / Tier2]
    E[Submit PA · PA-SUBMIT]
    F{Clinical criteria met?}
    G[Approve]
    H[Deny · COV-DENIED]
  end

  subgraph Pharmacy[Pharmacy Fulfillment]
    D[Dispense · RES-FCR]
  end

  subgraph GA[Grievance & Appeals]
    I{Member appeals?}
    J[G&A review · ESC-GA]
  end

  A --> B
  B -- no --> B1 --> C
  B -- yes --> C
  C -- no --> D
  C -- yes --> E --> F
  F -- yes --> G --> D
  F -- no --> H --> K
  H --> I
  I -- yes --> J --> F
  I -- no --> K
  D --> Z[Close · RES-FU if follow-up]
```

## Step-by-Step Narrative
1. **Request initiation.** A member or prescriber requests a drug; a contact-center agent in the `Coverage` queue logs the contact with `reason_code = RX-PA`.
2. **Formulary check.** Agent checks the drug (`ndc` / `drug_name`) against the plan formulary (`pharmacy_claims.pharmacy_claim.formulary_tier`). Non-formulary drugs enter the exception path but still require a PA/step-therapy evaluation.
3. **PA / step-therapy determination.** If no PA or step therapy is required, the claim proceeds straight to dispense and the contact may close as `RES-FCR`.
4. **PA submission.** If required, the agent submits the PA (`disposition_code = PA-SUBMIT`) and opens a `member_profile.case` with `type = coverage`, routed to Clinical UM / Tier2.
5. **Clinical review.** Clinical UM evaluates against criteria within the 72-hour standard SLA (24 hours expedited).
6. **Approve.** If criteria are met, approve and release for dispense; the resulting claim records `coverage_phase` and `net_cost`.
7. **Deny.** If criteria are not met, log `COV-DENIED`, notify the member with appeal rights, and set the case `status = pending`.
8. **Appeal decision.** Member may appeal. No appeal → notify and close. Appeal → route to G&A (`ESC-GA`) which re-evaluates against clinical criteria.
9. **Notification & close.** Member is notified of the final decision; on dispense the contact closes (`RES-FU` if it followed a callback). `escalated_flag=1` whenever the case reaches G&A.

## SLAs & Handoffs
| Step | Owner | SLA / Target | Handoff Artifact |
|---|---|---|---|
| Request logged | Tier1 (Coverage) | Within contact | `calls` row, `RX-PA` |
| Formulary check | Tier1 | < 5 min | formulary tier lookup |
| PA submission | Tier1 → Clinical | Same day | `PA-SUBMIT`, `case_id` |
| Standard clinical decision | Clinical UM | 72 hours | Approve / `COV-DENIED` |
| Expedited clinical decision | Clinical UM | 24 hours | Approve / `COV-DENIED` |
| Member notification | Clinical / Agent | Within 24h of decision | denial letter w/ appeal rights |
| Appeal review | G&A | CMS appeal timelines | `ESC-GA` outcome |

## Entities & Relationships Implied
- **pharmacy_claim** (`pharmacy_claims.pharmacy_claim`) — the dispense event; keyed by `claim_id`, joined to member on `person_id`; carries `formulary_tier`, `coverage_phase`, `net_cost`.
- **case** (`member_profile.case`, `type = coverage`) — the PA workflow container; one member → many coverage cases.
- **formulary tier** — attribute of the drug-on-plan relationship driving the PA requirement.
- **decision** — approve/deny outcome modeled via `disposition_code` (`PA-SUBMIT`, `COV-DENIED`) and case `status`.
- **appeal / grievance** — escalation to G&A (`ESC-GA`); a denial may relate to zero or more appeals.
- Relationships: `member —requests→ drug`; `drug —has→ formulary_tier`; `request —becomes→ case`; `case —decided_by→ Clinical UM`; `denial —appealed_to→ G&A`; `approval —results_in→ pharmacy_claim`.

## Metrics This Process Feeds
| Step | Metric | Formula (canon) |
|---|---|---|
| Step 7 | Coverage denial rate | `COV-DENIED` cases / coverage requests |
| Steps 6–8 | Grievance Resolution | median days to resolve G&A cases |
| Step 6 (dispense) | Cost PMPM | `net_cost / member_months` (prorated) |
| Step 2–3 | GDR | generic fills / total fills |
| Step 6 (gap phase) | Gap cost exposure | claims where `coverage_phase = GAP` (`COST-GAP`) |
| Whole flow | Complaint Rate | CTM complaints / 1,000 members (denials that escalate) |

## Revision History
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | Clinical Coverage & UM | Initial light flow diagram |
| 2.0 | 2018-09-01 | Clinical Coverage & UM | Added swimlanes, clinical SLAs, canon code mapping, metrics linkage |
