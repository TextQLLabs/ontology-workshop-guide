# Process Flow: Call Resolution

> **SYNTHETIC — workshop use only.** All names, codes, and values are fabricated for the Northwind Health ontology workshop. Never use real PII or credentials. Dates align to 2018.

| Field | Value |
|---|---|
| Document Owner | Member Services Operations |
| Version | 2.0 |
| Effective Date | 2018-09-01 |
| Review Cycle | Annual |
| Classification | Restricted-PHI |
| Doc ID | PF-CC-001 |

## Purpose
Define the end-to-end path a member contact follows from inbound arrival through final disposition, so that every call resolves at the lowest appropriate tier, is dispositioned with a governed `disposition_code`/`reason_code`, and feeds clean operational metrics (FCR, AHT, Transfer Rate).

## Scope
Applies to all inbound contacts across the `Pharmacy`, `Coverage`, `Billing`, and `CareMgmt` queues over the `phone`, `chat`, and `ivr` channels. Covers identity verification, intent capture, first-contact resolution, case creation, follow-up scheduling, and escalation through Tier1 → Tier2 → Supervisor → Grievance & Appeals (G&A). Out of scope: outbound adherence/MTM campaigns (see outreach process).

## Process Flow

```mermaid
flowchart TD
  subgraph Member
    A[Inbound contact phone/chat/ivr]
  end

  subgraph Tier1[Tier1 Agent]
    B{Identity verified?}
    B1[Verify member_id + DOB]
    C[Capture intent -> reason_code]
    Q{Route to queue}
    D{Resolved on first contact?}
    E[Log RES-FCR · fcr_flag=1]
    F[Open member_profile.case]
    G{Escalate?}
    H[Schedule follow-up · CALLBK]
  end

  subgraph Tier2[Tier2 / Specialist]
    I[Work case · SLA 4 business hrs]
    J{Complaint raised?}
    K[Log RES-FU · fcr_flag=0]
  end

  subgraph Supervisor
    L[Supervisor review · ESC-SUP]
    M{CMS-reportable?}
  end

  subgraph GA[Grievance & Appeals]
    N[CTM intake CMPLT-CTM within 24h]
    O[Route to ESC-GA]
  end

  A --> B
  B -- no --> B1 --> B
  B -- yes --> C --> Q --> D
  D -- yes --> E --> Z[Close call · survey trigger]
  D -- no --> F --> G
  G -- no --> H --> Z
  G -- yes --> I --> J
  J -- no --> K --> Z
  J -- yes --> L --> M
  M -- yes --> N --> O --> Z
  M -- no --> O
```

## Step-by-Step Narrative
1. **Arrival.** Contact enters via `phone`, `chat`, or `ivr`; a `calls` row is created with `start_ts`, `queue_id`, `channel`, and `wait_sec` accruing while queued.
2. **Identity verification.** Tier1 agent confirms `member_id` + DOB against `member_profile.member`. Failed verification loops until satisfied or the call abandons (`disposition_code = ABANDON`).
3. **Intent capture.** Agent classifies the contact into a governed `reason_code` (e.g., `RX-REFILL`, `RX-PA`, `COV-DENIED`, `COST-GAP`, `BILL-DISPUTE`, `CMPLT`, `CLIN-ADHERENCE`, `CLIN-MTM`).
4. **Queue routing.** Contact is confirmed in or transferred to the correct queue (`Pharmacy`, `Coverage`, `Billing`, `CareMgmt`); a transfer sets `transferred_flag=1`.
5. **First-contact resolution test.** If the agent resolves within the contact, log `RES-FCR`, set `fcr_flag=1`, and proceed to close. Governed FCR requires no repeat contact within 24h.
6. **Case creation.** If unresolved, open a `member_profile.case` (`type` mapped from `reason_code`), assign `owner_agent_id`, and set `status=open`.
7. **Escalation decision.** Agent determines whether the case exceeds Tier1 scope. No → schedule follow-up (`CALLBK`) and close the contact with the case left open. Yes → hand to Tier2.
8. **Tier2 work.** Specialist works the case within the 4-business-hour SLA. On resolution without complaint, log `RES-FU` (`fcr_flag=0`) and close.
9. **Complaint branch.** If the member raises dissatisfaction, escalate to Supervisor (`ESC-SUP`) for the CMS-reportable determination.
10. **CTM / G&A.** CMS-reportable complaints are entered to CTM (`CMPLT-CTM`) within 24h and routed to G&A (`ESC-GA`); non-reportable items still route to G&A queue for grievance handling. Set `complaint_flag=1` and `escalated_flag=1`.
11. **Close.** On close, stamp `end_ts`, finalize `acw_sec`, and trigger the CSAT/NPS survey (`contact_center.surveys`).

## SLAs & Handoffs
| Step | Owner | SLA / Target | Handoff Artifact |
|---|---|---|---|
| Queue answer | Tier1 | Service Level 80/30 (`queues.service_level_target_sec`) | `calls` row |
| Identity verification | Tier1 | < 60 sec | verified `member_id` |
| First-contact resolution | Tier1 | FCR target ≥ 75% | `RES-FCR` disposition |
| Case work (Tier2) | Tier2 | 4 business hours | `case_id`, `RES-FU` |
| Supervisor review | Supervisor | Same business day | `ESC-SUP` |
| CTM entry | G&A | Within 24h of complaint | `CMPLT-CTM`, `ctm_flag=1` |
| Survey dispatch | System | At `end_ts` | `survey_id` |

## Entities & Relationships Implied
- **call** (`contact_center.calls`) — one per contact; relates to **member** (via `member_id` → `person_id`), **agent**, **queue**, **disposition**, **reason_code**, and **survey**.
- **case** (`member_profile.case`) — opened when not resolved first contact; one member has many cases; a case has an `owner_agent_id` and an `escalation_tier`.
- **disposition** (`contact_center.dispositions`) — terminal outcome code with `resolved_yn`.
- **reason_code** (`contact_center.reason_codes`) — intent classification driving routing.
- **agent** (`contact_center.agents`) — `tier` defines escalation eligibility (1 → 2 → supervisor → G&A).
- Relationships: `call —dispositioned_by→ disposition`; `call —classified_by→ reason_code`; `call —may_open→ case`; `case —escalates_to→ escalation_tier`; `call —surveyed_by→ survey`.

## Metrics This Process Feeds
| Step | Metric | Formula (canon) |
|---|---|---|
| Steps 1–4 | Service Level / Abandonment | % answered within target; `abandoned_in_queue / offered` |
| Whole contact | AHT | `(talk_sec + hold_sec + acw_sec) / calls_handled` |
| Step 5 | FCR | `fcr_flag=1 / calls_handled` (no repeat within 24h) |
| Step 4 | Transfer Rate | `transferred_flag / calls_handled` |
| Steps 8–10 | Complaint Rate | CTM complaints / 1,000 members |
| Step 11 | CSAT / NPS | % `csat_score ≥ 4`; %promoters − %detractors |

## Revision History
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | Member Services Ops | Initial light flow diagram |
| 2.0 | 2018-09-01 | Member Services Ops | Expanded to swimlanes, SLA annotations, canon code mapping, metrics linkage |
