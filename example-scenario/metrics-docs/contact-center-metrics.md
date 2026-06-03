# Metric Specification — Contact Center Operations

> **SYNTHETIC — workshop use only.** All names, values, and benchmarks are illustrative and contain no real PII or credentials. Data through 2018-12-31.

| Field | Value |
|---|---|
| **Document Owner** | Director, Member-Services Workforce & Reporting (Contact Center COE) |
| **Version** | 2.0 |
| **Effective Date** | 2018-10-01 |
| **Review Cycle** | Semi-annual (next review 2019-04-01) |
| **Classification** | Restricted-PHI |
| **Doc ID** | MET-CC-001 |

## Purpose & Scope

This document is the governed source of truth for operational performance metrics produced by the pharmacy member-services contact center. It defines each metric precisely enough to be implemented identically across the workforce-management (WFM) platform, the ontology semantic layer, and ad-hoc analyst queries. Where a metric carries a known definitional ambiguity, that ambiguity is documented explicitly as a **reconciliation point** so that downstream consumers do not silently diverge.

**System of record.** All call-event facts originate in `contact_center.calls`, enriched by `contact_center.agents`, `contact_center.queues`, `contact_center.dispositions`, `contact_center.reason_codes`, and `contact_center.surveys`. Member linkage flows `calls.member_id → member_profile.member.member_id → person_id` for cross-domain analysis.

**Default grain.** Unless a metric states otherwise, the reporting grain is **per agent × per queue × per day**, rolled up to team, site, queue, channel, and contract as needed. Time attribution uses `start_ts` (the interval in which the call was offered/began), not `end_ts`.

**Standard population filters (applied unless noted):**
- `channel IN ('phone','chat','ivr')` per the metric's applicability (IVR-only deflections excluded from handle-time metrics).
- Test/training agents (flagged in `agents.skills`) excluded from production reporting.
- Calls with `start_ts` outside the reporting period excluded.

---

## 1. AHT — Average Handle Time

| Attribute | Specification |
|---|---|
| **Business definition** | The mean total agent effort per handled contact, comprising conversation, hold, and after-call wrap. The core productivity and staffing-model input. |
| **Formula** | `AHT = SUM(talk_sec + hold_sec + acw_sec) / COUNT(handled calls)` |
| **Grain** | Agent × queue × day (default). |
| **Inclusions** | Contacts the agent actually handled: `disposition_code NOT IN ('ABANDON')` and a non-null `agent_id`. Phone and chat. |
| **Exclusions** | Abandoned calls (`ABANDON`); pure IVR self-service with no agent; calls with null/zero `talk_sec` and null `agent_id` (system artifacts). |
| **Source tables/columns** | `contact_center.calls.talk_sec`, `.hold_sec`, `.acw_sec`, `.disposition_code`, `.agent_id`, `.queue_id`, `.start_ts` |
| **Edge cases** | Transferred calls: each leg accrues its own handle time to the receiving agent; do not double-count the member's total. Very long `acw_sec` (> 1800s) flagged as wrap-not-closed data quality issue. Chat concurrency means an agent's summed handle time may exceed wall-clock; do not derive occupancy from AHT alone. |
| **Target / benchmark** | Pharmacy queue 2018 target ≤ 6:30 (390s); Coverage ≤ 8:00; Billing ≤ 5:30. |
| **Owner** | WFM Analytics |
| **Known issues / ambiguities** | `acw_sec` is sometimes batch-attributed at shift end rather than per-call, inflating last-call wrap. Reconcile against ACW totals at the agent-day level. |

---

## 2. FCR — First Contact Resolution

| Attribute | Specification |
|---|---|
| **Business definition** | The share of handled contacts that fully resolve the member's reason for contacting, requiring no repeat contact for the same issue. A primary member-effort and cost-avoidance indicator. |
| **Formula (governed)** | `FCR = COUNT(calls WHERE fcr_flag = 1) / COUNT(handled calls)` where `fcr_flag = 1` is set when **no repeat contact occurs within 24 hours** for the same `member_id` and `reason_code` family. |
| **Grain** | Agent × queue × day; also reported by `reason_code` category. |
| **Inclusions** | Handled phone/chat contacts with a resolving disposition (`disposition_code = 'RES-FCR'`) and no qualifying repeat. |
| **Exclusions** | Abandoned calls; transfers counted against FCR for the originating agent only when the member re-contacts. Outbound campaign calls (`member_profile.outreach`). |
| **Source tables/columns** | `contact_center.calls.fcr_flag`, `.disposition_code`, `.member_id`, `.reason_code`, `.start_ts`; `contact_center.reason_codes.category` |
| **Edge cases** | A member calling about a *different* reason within the window does not break FCR. Planned callbacks (`disposition_code = 'CALLBK'`, `disposition_code = 'REFILL-90'` scheduling) are not repeat contacts. |
| **Target / benchmark** | Enterprise target ≥ 78%; Pharmacy refill queue ≥ 85%. |
| **Owner** | Contact Center COE / Quality |
| **⚠ Known issues / definitional ambiguities — RECONCILIATION POINT** | **Two definitions of "repeat" are in active use.** The **governed** definition uses a **no-repeat-within-24-hours** window (as `fcr_flag` is populated in the WFM ETL). A **7-day variant** is used by the Quality team's CAHPS-aligned scorecard, which counts any same-reason re-contact within 7 days as an FCR failure. The 7-day variant produces a materially lower FCR (typically 6–11 points). Reports MUST state which window is in force. The ontology governs the 24-hour definition by default; the 7-day figure must be labeled `FCR_7d` and never substituted silently. |

---

## 3. Abandonment Rate

| Attribute | Specification |
|---|---|
| **Business definition** | The share of inbound contacts that disconnect while waiting in queue before reaching an agent. Reflects accessibility and staffing adequacy. |
| **Formula** | `Abandonment = COUNT(abandoned in queue) / COUNT(offered)` where abandoned = `disposition_code = 'ABANDON'`. |
| **Grain** | Queue × interval × day. |
| **Inclusions** | Inbound phone/chat contacts that entered a queue and were offered. |
| **Exclusions** | Short abandons (`wait_sec < 5`, customer misdial) excluded per the 5-second guardrail. IVR self-service completions. |
| **Source tables/columns** | `contact_center.calls.disposition_code`, `.wait_sec`, `.queue_id`, `.start_ts`, `.channel` |
| **Edge cases** | High abandonment co-occurring with long `wait_sec` indicates understaffing; high abandonment with low wait suggests routing/IVR friction. Chat "abandons" require a distinct inactivity threshold (90s) vs. phone. |
| **Target / benchmark** | ≤ 5% enterprise; ≤ 3% Pharmacy. |
| **Owner** | WFM / Telephony Engineering |
| **Known issues / ambiguities** | The short-abandon guardrail (5s) is a convention, not a vendor default; confirm the switch is configured to match before comparing across sites. |

---

## 4. Service Level

| Attribute | Specification |
|---|---|
| **Business definition** | The percentage of offered contacts answered within the queue's target threshold (e.g., 80/30 = 80% answered within 30 seconds). The headline accessibility commitment. |
| **Formula** | `ServiceLevel = COUNT(answered WHERE wait_sec <= queues.service_level_target_sec) / COUNT(offered)` |
| **Grain** | Queue × interval × day. |
| **Inclusions** | Offered inbound contacts per queue. Threshold sourced per queue from `queues.service_level_target_sec`. |
| **Exclusions** | Abandons treatment is configurable — see reconciliation note. Out-of-hours offered contacts. |
| **Source tables/columns** | `contact_center.calls.wait_sec`, `.queue_id`, `.disposition_code`; `contact_center.queues.service_level_target_sec`, `.queue_name` |
| **Edge cases** | Calls answered exactly at the threshold count as "within." Abandons before the threshold are typically excluded from the numerator but remain in the denominator. |
| **Target / benchmark** | Pharmacy 80/30; Coverage 80/45; Billing 70/60 (per `queues.service_level_target_sec`). |
| **Owner** | WFM Analytics |
| **Known issues / ambiguities** | Whether short abandons count against SL varies by vendor formula; the governed calculation excludes abandons < 5s from both numerator and denominator. |

---

## 5. Transfer Rate

| Attribute | Specification |
|---|---|
| **Business definition** | The share of handled contacts the receiving agent transfers to another agent, queue, or tier — a proxy for routing accuracy and skill alignment. |
| **Formula** | `Transfer Rate = COUNT(calls WHERE transferred_flag = 1) / COUNT(handled calls)` |
| **Grain** | Agent × queue × day. |
| **Inclusions** | Warm and cold transfers initiated by an agent. |
| **Exclusions** | IVR-driven routing before agent contact; supervisor-initiated escalations are reported separately under Escalation Rate (`escalated_flag`). |
| **Source tables/columns** | `contact_center.calls.transferred_flag`, `.escalated_flag`, `.agent_id`, `.queue_id` |
| **Edge cases** | A call can be both transferred and escalated; report distinctly. Tier-1 → Tier-2 clinical transfers are expected and benchmarked higher. |
| **Target / benchmark** | ≤ 12% enterprise; CareMgmt naturally higher (clinical hand-offs). |
| **Owner** | Contact Center COE |
| **Known issues / ambiguities** | `transferred_flag` does not capture transfer *destination*; pairing with `queue_id` change events is required for routing root-cause. |

---

## 6. Occupancy

| Attribute | Specification |
|---|---|
| **Business definition** | The proportion of paid, on-the-clock time agents spend in productive contact handling (talk + hold + wrap), versus available/idle time. A utilization and burnout-risk indicator. |
| **Formula** | `Occupancy = SUM(talk_sec + hold_sec + acw_sec) / SUM(paid_time_sec)` |
| **Grain** | Agent × day; team × day. |
| **Inclusions** | Productive handle seconds over scheduled paid on-queue time. |
| **Exclusions** | Breaks, training, meetings, and other off-queue paid states excluded from `paid_time_sec`. |
| **Source tables/columns** | `contact_center.calls.talk_sec`, `.hold_sec`, `.acw_sec`, `.agent_id`; WFM paid-time feed (`paid_time_sec`, external to `calls`). |
| **Edge cases** | Chat concurrency can push raw occupancy > 100%; cap or report concurrency-adjusted occupancy for blended agents. |
| **Target / benchmark** | Sustainable band 80–88%; > 90% sustained is a burnout flag. |
| **Owner** | WFM Analytics |
| **Known issues / ambiguities** | `paid_time_sec` is not in `contact_center.calls`; it joins from the WFM adherence feed and must be aligned to the same agent-day key. |

---

## 7. CSAT — Customer Satisfaction

| Attribute | Specification |
|---|---|
| **Business definition** | The percentage of post-contact surveys scoring in the top-2-box (4 or 5 on a 5-point scale). The primary transactional satisfaction measure. |
| **Formula** | `CSAT = COUNT(surveys WHERE csat_score >= 4) / COUNT(surveys WHERE csat_score IS NOT NULL)` |
| **Grain** | Agent × queue × day; survey respondents only. |
| **Inclusions** | Completed surveys with a non-null `csat_score`, linked to a handled call via `surveys.call_id`. |
| **Exclusions** | Partial/abandoned surveys; surveys without a linked call. |
| **Source tables/columns** | `contact_center.surveys.csat_score`, `.call_id`, `.survey_ts`; joined to `contact_center.calls.agent_id`, `.queue_id` |
| **Edge cases** | Low response rates (< 10%) create non-response bias; report alongside response rate. Verbatim sentiment (`surveys.verbatim`) is supplementary, not part of the CSAT numerator. |
| **Target / benchmark** | ≥ 85% top-2-box. |
| **Owner** | Member Experience / Quality |
| **Known issues / ambiguities** | Survey-to-call attribution lag: `survey_ts` may fall in a later reporting period than the call's `start_ts`. Govern attribution to the **call's** period. |

---

## 8. NPS — Net Promoter Score

| Attribute | Specification |
|---|---|
| **Business definition** | Relational loyalty measure: the percentage of promoters (9–10) minus the percentage of detractors (0–6) on the 0–10 likelihood-to-recommend item. |
| **Formula** | `NPS = %promoters − %detractors`, where promoters = `nps >= 9`, detractors = `nps <= 6`, passives = `nps IN (7,8)`. |
| **Grain** | Queue × month; enterprise × month. |
| **Inclusions** | Completed surveys with non-null `nps`. |
| **Exclusions** | Surveys without `nps`; passives count in the denominator but not the numerator. |
| **Source tables/columns** | `contact_center.surveys.nps`, `.call_id`, `.survey_ts` |
| **Edge cases** | NPS is volatile at low volumes; suppress segments with < 30 responses. Reported as a whole number (e.g., +42), not a percentage. |
| **Target / benchmark** | ≥ +40 enterprise. |
| **Owner** | Member Experience |
| **Known issues / ambiguities** | NPS and CSAT can diverge (transactional vs. relational); do not treat as interchangeable. |

---

## Cross-Metric Governance Notes

- **Time attribution:** every operational metric attributes to `start_ts`, ensuring a call's handle time, FCR outcome, and survey all roll up to the same reporting period as the originating contact.
- **PHI handling:** `calls` and `surveys` are Restricted-PHI. The `analyst` role sees de-identified aggregates only; `regional` sees row-level data scoped by `contract_scope`.
- **Two standing reconciliation points** are tracked at the program level: **FCR window (24h governed vs 7-day variant)** in §2, and **Cost PMPM member-month basis** in the companion pharmacy-adherence spec (MET-PH-001 §4).

---

## Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1 | 2018-07-15 | WFM Analytics | Initial shorthand metric list. |
| 1.0 | 2018-08-30 | Contact Center COE | First governed draft; added grain and source columns. |
| 1.5 | 2018-09-20 | Quality | Added CSAT/NPS specs; flagged FCR window divergence. |
| 2.0 | 2018-10-01 | Director, Member-Services Workforce & Reporting | Full enterprise spec: per-metric structure, edge cases, benchmarks, FCR reconciliation point formalized. |
