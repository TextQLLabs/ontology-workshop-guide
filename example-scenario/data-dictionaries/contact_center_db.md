# Data Dictionary — `contact_center`

> **SYNTHETIC — workshop use only.** All data, identifiers, and metrics below are
> fabricated for the an illustrative pharmacy member-services workshop. Contains
> **no** real PII/PHI. Data window: through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Member Services Analytics — Contact Center Data Engineering |
| **Version** | 2.0 |
| **Effective Date** | 2018-11-15 |
| **Review Cycle** | Quarterly |
| **Classification** | Restricted-PHI |
| **Doc ID** | DD-CC-001 |

---

## 1. Schema Overview

| Attribute | Detail |
|---|---|
| **Schema name** | `contact_center` |
| **Purpose** | Operational system-of-record for member-services telephony, chat, and IVR interactions, the agents who handle them, the queues they route through, and post-call survey outcomes. Feeds AHT/FCR/Service-Level/CSAT governed metrics. |
| **Business owner** | VP, Member Services Operations |
| **Technical owner** | Contact Center Data Engineering |
| **Source system** | ACD/CTI platform (Genesys-style) + IVR + post-call survey vendor, landed via nightly batch and near-real-time CDC. |
| **Refresh cadence** | Interaction tables (`calls`, `surveys`) micro-batch every 15 min; dimension tables (`agents`, `queues`, `dispositions`, `reason_codes`) daily at 03:00 ET. |
| **Retention** | 84 months online, then cold archive. |
| **Classification** | Restricted-PHI (`calls`, `surveys` carry member linkage + verbatims). |
| **Primary join keys** | `member_id` (→ `member_profile.member`), `person_id` (→ `pharmacy_claims`), `agent_id`, `queue_id`. |

---

## 2. Tables

### 2.1 `calls`
- **Purpose:** One row per inbound/outbound member interaction across phone, chat, and IVR channels. The atomic fact table for all contact-center operational metrics.
- **Grain:** One row per interaction (`call_id`).
- **Approx. row count:** ~14.2M (rolling 84 months); ~46K/day.
- **Primary key:** `call_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| call_id | VARCHAR(20) | No | PK | Unique interaction identifier from the ACD. | `CL-2018-0098234511` | Globally unique; never reused. |
| member_id | VARCHAR(12) | Yes | FK | Member who contacted us; joins to `member_profile.member`. | `M00839271` | NULL for unauthenticated IVR abandons (~3%). |
| person_id | VARCHAR(18) | Yes | FK | Enterprise person key; joins to `pharmacy_claims`. | `PSN-44820193` | Resolved from `member_id`; NULL when member unauthenticated. |
| agent_id | VARCHAR(10) | Yes | FK | Handling agent; joins to `agents`. | `AGT-20471` | NULL for fully-contained IVR and in-queue abandons. |
| queue_id | VARCHAR(8) | No | FK | Routing queue; joins to `queues`. | `Q-PHARM` | Always populated. |
| channel | VARCHAR(8) | No | | Interaction channel. Domain: `phone`, `chat`, `ivr`. | `phone` | Lowercase enforced downstream; source mixes case. |
| start_ts | TIMESTAMP | No | | Interaction start (ET). | `2018-07-14 09:32:11` | Stored ET; no TZ offset persisted. |
| end_ts | TIMESTAMP | Yes | | Interaction end (ET). | `2018-07-14 09:41:55` | NULL for in-progress at extract / abandoned-pre-answer. |
| wait_sec | INTEGER | Yes | | Seconds in queue before answer. | `27` | NULL when not queued (direct IVR). |
| talk_sec | INTEGER | Yes | | Active talk/chat seconds. | `382` | 0 for abandons; component of AHT. |
| hold_sec | INTEGER | Yes | | Total hold seconds. | `45` | Component of AHT. |
| acw_sec | INTEGER | Yes | | After-call work seconds. | `60` | Component of AHT; agent-keyed. |
| disposition_code | VARCHAR(12) | Yes | FK | Outcome code; joins to `dispositions`. | `RES-FCR` | NULL for abandons; see code set. |
| reason_code | VARCHAR(16) | Yes | FK | Contact driver; joins to `reason_codes`. | `RX-REFILL` | NULL when IVR self-served. |
| fcr_flag | SMALLINT | Yes | | First-contact-resolution indicator (1/0). | `1` | Governed = no repeat contact within 24h; 7-day variant exists (see gotchas). |
| transferred_flag | SMALLINT | No | | Interaction transferred (1/0). | `0` | Default 0. |
| escalated_flag | SMALLINT | No | | Escalated to higher tier (1/0). | `0` | Default 0. |
| complaint_flag | SMALLINT | No | | Logged complaint/CTM (1/0). | `0` | Drives Complaint Rate metric. |
| language | VARCHAR(20) | Yes | | Member's interaction language. | `English` | NULL ~6%; free-text inconsistencies (`Spanish`/`SPA`). |

### 2.2 `agents`
- **Purpose:** Dimension of contact-center agents, their org placement, tier, and skill profile.
- **Grain:** One row per agent (`agent_id`).
- **Approx. row count:** ~2,300 active + historical.
- **Primary key:** `agent_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| agent_id | VARCHAR(10) | No | PK | Unique agent identifier. | `AGT-20471` | Stable across role changes. |
| agent_name | VARCHAR(80) | Yes | | Agent display name. | `Dana Whitfield` | Synthetic; NULL for decommissioned bot/IVR pseudo-agents. |
| team | VARCHAR(40) | Yes | | Operational team. | `Pharmacy-East-3` | Free-text; reorg drift over time. |
| site | VARCHAR(40) | Yes | | Physical/virtual site. | `Remote-US` | Includes `Remote-US`, named sites. |
| tier | VARCHAR(12) | No | | Agent tier. Domain: `1`, `2`, `supervisor`. | `1` | Stored as string; `supervisor` lowercase. |
| hire_date | DATE | Yes | | Hire date. | `2016-03-21` | NULL for legacy records pre-2015. |
| skills | VARCHAR(200) | Yes | | Pipe-delimited skill tags. | `Pharmacy|Coverage|Spanish` | Multi-value string; parse before joining. |

### 2.3 `queues`
- **Purpose:** Dimension of routing queues and their service-level targets.
- **Grain:** One row per queue (`queue_id`).
- **Approx. row count:** ~24.
- **Primary key:** `queue_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| queue_id | VARCHAR(8) | No | PK | Unique queue identifier. | `Q-PHARM` | — |
| queue_name | VARCHAR(20) | No | | Business queue name. Domain: `Pharmacy`, `Coverage`, `Billing`, `CareMgmt`. | `Pharmacy` | Canonical 4 values. |
| service_level_target_sec | INTEGER | No | | SL answer-threshold seconds. | `30` | e.g., 80/30 target = 80% in 30s. |

### 2.4 `dispositions`
- **Purpose:** Reference set decoding `calls.disposition_code` into resolution status and category.
- **Grain:** One row per disposition code.
- **Approx. row count:** ~10.
- **Primary key:** `disposition_code`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| disposition_code | VARCHAR(12) | No | PK | Outcome code. | `RES-FCR` | Canonical set below. |
| description | VARCHAR(120) | No | | Human-readable description. | `Resolved first contact` | — |
| resolved_yn | SMALLINT | No | | Resolved indicator (1/0). | `1` | `RES-*` = 1; `ESC-*`,`ABANDON`,`CALLBK` = 0. |
| category | VARCHAR(30) | No | | Grouping. | `Resolution` | `Resolution`,`Escalation`,`Pending`,`Abandon`. |

**Code set:** `RES-FCR` (resolved first contact), `RES-FU` (resolved after follow-up), `ESC-T2`, `ESC-SUP`, `ESC-GA` (grievance & appeals), `CMPLT-CTM`, `PA-SUBMIT`, `REFILL-90`, `CALLBK`, `ABANDON`.

### 2.5 `reason_codes`
- **Purpose:** Reference set decoding `calls.reason_code` into the contact driver and category.
- **Grain:** One row per reason code.
- **Approx. row count:** ~8.
- **Primary key:** `reason_code`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| reason_code | VARCHAR(16) | No | PK | Contact-driver code. | `RX-REFILL` | Canonical set below. |
| description | VARCHAR(120) | No | | Human-readable description. | `Prescription refill request` | — |
| category | VARCHAR(30) | No | | Driver grouping. | `Pharmacy` | `Pharmacy`,`Coverage`,`Billing`,`Complaint`,`Clinical`. |

**Code set:** `RX-REFILL`, `RX-PA`, `COV-DENIED`, `COST-GAP`, `BILL-DISPUTE`, `CMPLT`, `CLIN-ADHERENCE`, `CLIN-MTM`.

### 2.6 `surveys`
- **Purpose:** Post-interaction member experience survey responses tied to a specific call.
- **Grain:** One row per completed survey (`survey_id`); subset of `calls`.
- **Approx. row count:** ~1.9M (~13% of calls).
- **Primary key:** `survey_id`

| Column | Type | Nullable | Key | Description | Example value | Data-quality notes |
|---|---|---|---|---|---|---|
| survey_id | VARCHAR(20) | No | PK | Unique survey identifier. | `SV-2018-0011872` | — |
| call_id | VARCHAR(20) | No | FK | Surveyed interaction; joins to `calls`. | `CL-2018-0098234511` | 1:1 with `calls`; non-response = no row. |
| csat_score | SMALLINT | Yes | | Satisfaction 1–5. | `5` | NULL if survey partial; CSAT = % >= 4. |
| nps | SMALLINT | Yes | | Net Promoter 0–10. | `9` | NULL if skipped. |
| survey_ts | TIMESTAMP | Yes | | Survey completion time (ET). | `2018-07-14 10:05:00` | Lags `calls.end_ts` by minutes–days. |
| verbatim | VARCHAR(2000) | Yes | | Free-text comment. | `Agent was very helpful.` | **PHI risk** — may contain member names/health details. |

---

## 3. Relationships & Join Strategies

| From | To | Key | Cardinality | Notes |
|---|---|---|---|---|
| `calls.agent_id` | `agents.agent_id` | `agent_id` | many:1 | NULL agent_id = IVR/abandon; outer-join for full call volume. |
| `calls.queue_id` | `queues.queue_id` | `queue_id` | many:1 | Always present. |
| `calls.disposition_code` | `dispositions.disposition_code` | `disposition_code` | many:1 | NULL for abandons. |
| `calls.reason_code` | `reason_codes.reason_code` | `reason_code` | many:1 | NULL for IVR self-serve. |
| `surveys.call_id` | `calls.call_id` | `call_id` | 1:1 | Inner-join when measuring CSAT on handled calls only. |
| `calls.member_id` | `member_profile.member.member_id` | `member_id` | many:1 | Cross-schema; primary member linkage. |
| `calls.person_id` | `pharmacy_claims.*` | `person_id` | many:1 | Cross-schema; for adherence/cost correlation. Prefer `member_id`→`member.person_id` over the denormalized `calls.person_id` when accuracy matters. |

**Governed metric formulas** (apply on this schema):
`AHT = (talk_sec + hold_sec + acw_sec) / calls_handled` ·
`FCR = fcr_flag=1 / calls_handled` (24h governed; 7-day variant) ·
`Abandonment = abandoned_in_queue / offered` ·
`ServiceLevel = % answered within queues.service_level_target_sec` ·
`Transfer Rate = transferred_flag / calls_handled` ·
`CSAT = % csat_score >= 4` · `NPS = %promoters − %detractors` ·
`Complaint Rate = CTM complaints / 1,000 members`.

---

## 4. Lineage & Source Notes

- **`calls`** lands from the ACD/CTI interaction log (15-min micro-batch) merged with IVR self-service events; `acw_sec` is agent-keyed and can arrive late (see gotchas).
- **`surveys`** originate with the post-call survey vendor; loaded as responses arrive, so same-day metrics undercount.
- **`agents`/`queues`** are SCD-Type-1 overwrites sourced from WFM/routing config; historical team/site reorg is **not** versioned.
- **`dispositions`/`reason_codes`** are governance-managed reference sets; changes flow through the metadata catalog.
- `person_id` on `calls` is a denormalized convenience populated by the identity-resolution service downstream of landing.

---

## 5. Known Gotchas

1. **Abandons have NULL agent/disposition/talk.** Filter on `disposition_code IS NOT NULL` (or `talk_sec > 0`) for "handled" metrics; use `ABANDON` rows for abandonment rate.
2. **FCR definition drift.** Governed FCR = no repeat contact within **24h**; a legacy **7-day** variant circulates in old dashboards. Always state the window.
3. **Late-arriving ACW.** `acw_sec` can post hours after `end_ts`; same-day AHT is provisional until the next-day reconciliation batch.
4. **Timestamps are ET, no offset.** No DST/TZ metadata persisted; cross-region comparisons must assume ET.
5. **Multi-value `skills`.** Pipe-delimited; split before joining/filtering.
6. **Language free-text.** Mixed casing/abbreviations (`Spanish`/`SPA`); normalize before grouping.
7. **PHI columns.** `surveys.verbatim` may contain unredacted member identifiers/health details; `calls.member_id`/`person_id` are member-linked. Restrict to `member_services`, `compliance`, `grievance_appeals`. Analysts receive de-identified aggregates only.
8. **`tier` is a string.** `'1'`/`'2'`/`'supervisor'` — cast/compare as text, not numeric.

---

## 6. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-06-01 | CC Data Eng | Initial light dictionary (5 tables, summary grain). |
| 1.5 | 2018-09-10 | CC Data Eng | Added `reason_codes`, escalation/complaint flags. |
| 2.0 | 2018-11-15 | CC Data Eng | Full enterprise expansion: doc-control header, per-column tables, join/lineage/gotchas, governed metrics. |
