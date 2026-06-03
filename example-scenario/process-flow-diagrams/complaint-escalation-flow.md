# Process Flow: Complaint & Escalation

> **SYNTHETIC — workshop use only.** All names, codes, and values are fabricated for the Northwind Health ontology workshop. Never use real PII or credentials. Dates align to 2018.

| Field | Value |
|---|---|
| Document Owner | Grievance & Appeals / Compliance |
| Version | 2.0 |
| Effective Date | 2018-09-01 |
| Review Cycle | Annual |
| Classification | Restricted-PHI |
| Doc ID | PF-CC-003 |

## Purpose
Define how member dissatisfaction is captured, triaged for CMS reportability, escalated through tiers, and resolved, so that complaints are dispositioned with governed `disposition_code`/`reason_code` values, CTM timeliness is met, and the path feeds Complaint Rate and Grievance Resolution metrics.

## Scope
Applies to any contact in which a member expresses dissatisfaction (`reason_code = CMPLT`) across all queues and channels. Covers complaint logging, CMS-reportable (CTM) determination, the Tier1 → Tier2 → Supervisor → Grievance & Appeals (G&A) escalation ladder, resolution, and QA review. Out of scope: clinical coverage appeals originating from a denial (see PA workflow), though those may feed in at the G&A stage.

## Process Flow

```mermaid
flowchart TD
  subgraph Member
    A[Member expresses dissatisfaction]
    J[Member notified of resolution]
  end

  subgraph Tier1[Tier1 Agent]
    B[Log complaint case · CMPLT · complaint_flag=1]
    C{CMS-reportable?}
    E[Attempt internal resolution]
  end

  subgraph Tier2[Tier2 / Specialist]
    F{Resolved at Tier2?}
  end

  subgraph Supervisor
    G[Supervisor review · ESC-SUP]
    H{Resolved by Supervisor?}
  end

  subgraph GA[Grievance & Appeals]
    D[CTM entry within 24h · CMPLT-CTM · ctm_flag=1]
    K[G&A grievance handling · ESC-GA]
  end

  subgraph QA[Quality Assurance]
    I[Close + QA review]
  end

  A --> B --> C
  C -- yes --> D --> F
  C -- no --> E --> F
  F -- yes --> I
  F -- no --> G --> H
  H -- yes --> I
  H -- no --> K --> I
  I --> J
  I --> Z[Close · RES-FU]
```

## Step-by-Step Narrative
1. **Expression of dissatisfaction.** A member voices a complaint on any channel; the agent sets `complaint_flag=1` and `reason_code = CMPLT`.
2. **Log complaint case.** A `member_profile.case` with `type = complaint` is opened (`disposition_code = CMPLT` on the originating call), assigning `owner_agent_id` and `priority`.
3. **CMS-reportability triage.** Agent (with Supervisor guidance as needed) determines whether the complaint is CMS-reportable.
4. **CTM entry.** If reportable, create the CTM entry within 24h (`disposition_code = CMPLT-CTM`, `ctm_flag=1`) and route through G&A intake.
5. **Internal resolution.** If not reportable, Tier1 attempts internal resolution before any escalation.
6. **Tier2 resolution test.** The case is worked at Tier2; if resolved, proceed to QA review and close.
7. **Supervisor escalation.** Unresolved cases escalate to Supervisor (`disposition_code = ESC-SUP`, `escalated_tier = supervisor`, `escalated_flag=1`).
8. **G&A grievance handling.** If the Supervisor cannot resolve, the case routes to Grievance & Appeals (`disposition_code = ESC-GA`) for formal grievance handling under CMS timelines.
9. **Close + QA review.** All resolved complaints pass through a QA review before close; stamp `closed_ts`, finalize `status = closed`, and set the call `disposition_code = RES-FU`.
10. **Member notification.** Member is notified of the resolution; CSAT/NPS survey is triggered on the originating contact.

## SLAs & Handoffs
| Step | Owner | SLA / Target | Handoff Artifact |
|---|---|---|---|
| Complaint logged | Tier1 | Within contact | `case` (`type=complaint`), `complaint_flag=1` |
| Reportability triage | Tier1 / Supervisor | < 4 business hours | reportability decision |
| CTM entry | G&A intake | Within 24h | `CMPLT-CTM`, `ctm_flag=1` |
| Tier2 resolution | Tier2 | 2 business days | `RES-FU` or escalate |
| Supervisor review | Supervisor | Same business day | `ESC-SUP` |
| Grievance resolution | G&A | CMS standard (30 days; expedited 24h) | `ESC-GA` outcome |
| QA review | QA | Before close | QA pass record |

## Entities & Relationships Implied
- **complaint case** (`member_profile.case`, `type = complaint`) — central entity; one member → many complaint cases; carries `escalation_tier`, `ctm_flag`, `priority`.
- **CTM entry** — CMS-reportable subtype of complaint, flagged by `ctm_flag=1` and disposition `CMPLT-CTM`.
- **grievance** — complaint that reaches G&A (`ESC-GA`); a case may relate to one grievance record.
- **escalation_tier** — the ladder Tier1 → Tier2 → Supervisor → G&A, modeled via agent `tier` and case `escalation_tier`.
- **QA_review** — review artifact gating closure; relates one-to-one with a closed complaint case.
- Relationships: `member —files→ complaint`; `complaint —may_be→ CTM entry`; `complaint —escalates_through→ escalation_tier`; `complaint —resolved_by→ G&A`; `complaint —reviewed_by→ QA_review`; `call —originates→ complaint`.

## Metrics This Process Feeds
| Step | Metric | Formula (canon) |
|---|---|---|
| Steps 2–4 | Complaint Rate | CTM complaints / 1,000 members |
| Steps 8–9 | Grievance Resolution | median days to resolve (`closed_ts − opened_ts`) |
| Step 7 | Escalation / Transfer Rate | `escalated_flag` / `transferred_flag` per `calls_handled` |
| Step 9 (close) | FCR (inverse) | complaints reduce `fcr_flag=1` share |
| Step 10 | CSAT / NPS | % `csat_score ≥ 4`; %promoters − %detractors |

## Revision History
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | Grievance & Appeals / Compliance | Initial light flow diagram |
| 2.0 | 2018-09-01 | Grievance & Appeals / Compliance | Added swimlanes, CTM/G&A SLAs, canon code mapping, metrics linkage |
