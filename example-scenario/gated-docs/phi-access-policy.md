# GATED: PHI Data-Access Policy

> **SYNTHETIC — workshop use only.** All data, identifiers, and scenarios are fabricated for
> the TextQL ontology workshop. Never use real PII, PHI, or production credentials.

| Field | Value |
|---|---|
| Document Owner | Privacy & Data Governance Office |
| Version | 2.0 |
| Effective Date | 2018-07-01 |
| Review Cycle | Annual (next review 2019-07-01) |
| Classification | **Restricted — PHI** |
| Doc ID | GOV-PHI-001 |

---

## 1. Purpose

This policy governs row-level and column-level access to Protected Health Information (PHI)
exposed through the pharmacy member-services ontology. It defines which canon tables and columns
constitute PHI, which RBAC roles may access identified versus de-identified data, and how the
ontology enforces those decisions fail-closed at query time. The objective is to operationalize
the HIPAA **Minimum Necessary** standard inside the semantic layer so that no surface returns
member-identified data to a role that lacks an explicit grant.

## 2. Regulatory Basis

- **HIPAA Privacy Rule** (45 CFR §164.502, §164.514) — permitted uses/disclosures, Minimum
  Necessary, and the de-identification safe-harbor standard.
- **HIPAA Security Rule** (45 CFR §164.308, §164.312) — access control, audit controls, and
  authentication for electronic PHI (ePHI).
- **HITECH Act** — breach notification obligations and strengthened enforcement.
- **CMS Medicare Part D / Medicare Managed Care Manual** — member confidentiality requirements
  applicable to Part D sponsors and their contact-center operations.
- **Minimum Necessary Standard** — every role receives the least PHI required for its function;
  analysts receive de-identified aggregates only.

## 3. Data Classification

Per the workshop canon, the following tables contain PHI and are treated as Restricted. All other
tables (e.g., `contact_center.agents`, `contact_center.queues`, `contact_center.dispositions`,
`contact_center.reason_codes`) are Internal.

| Table | Classification | PHI / Restricted columns | Notes |
|---|---|---|---|
| `contact_center.calls` | PHI | `member_id`, `person_id`, `language`, plus any join to member rows | Operational metrics (AHT, wait_sec, talk_sec) are Internal once de-identified. |
| `contact_center.surveys` | PHI | `verbatim`, `call_id`→member linkage | Free-text `verbatim` may contain self-disclosed health info. |
| `member_profile.member` | PHI | `member_id`, `person_id`, `dob`, `gender`, `state`, `county_code`, `risk_score`, `lis_flag`, `dual_flag` | Direct identifiers + demographics. |
| `member_profile.case` | PHI | `case_id`, `member_id`, `type`, `ctm_flag`, `owner_agent_id` | Clinical/complaint case context. |
| `member_profile.outreach` | PHI | `member_id`, `campaign`, `nba`, `outcome` | Adherence/MTM outreach reveals condition. |
| `pharmacy_claims.pharmacy_claim` | PHI | `person_id`, `ndc`, `drug_name`, `formulary_tier`, `coverage_phase`, `prescriber_npi`, cost fields | Drug-level data is highly identifying of condition. |

**De-identified aggregate** = grouped output with no direct identifiers (`member_id`, `person_id`,
`dob`, `county_code`, `verbatim`, `ndc`, `drug_name`) and a minimum cell size of **11** members
per group (safe-harbor small-cell suppression).

## 4. Access Matrix (Role × Data Domain × Allowed Action)

Actions: **none** (no access) · **aggregate** (de-identified, ≥11 cell size) · **identified**
(member-level rows permitted).

| Role | Calls / Surveys | Member Profile | Case | Outreach | Pharmacy Claims |
|---|---|---|---|---|---|
| `member_services` | identified | identified | identified | identified | aggregate |
| `care_management` | identified | identified | identified | identified | identified |
| `compliance` | identified | identified | identified | aggregate | aggregate |
| `grievance_appeals` | identified | identified | identified | aggregate | aggregate |
| `analyst` | aggregate | aggregate | aggregate | aggregate | aggregate |
| `regional` | aggregate (within `contract_scope`) | aggregate (within scope) | aggregate (within scope) | aggregate (within scope) | aggregate (within scope) |

Notes:
- `analyst` is **de-identified aggregates only** across every domain; identified access is never
  granted regardless of query shape.
- `regional` access is additionally row-filtered by `contract_scope` (see GOV-RLS-001).
- `member_services` may not retrieve identified drug-level claims; clinical drug detail is reserved
  for `care_management`.

## 5. Enforcement Rules (Ontology `_tql` Fail-Closed)

1. **Role gate on PHI surfaces.** Any surface that resolves to a PHI table requires an explicit
   roleset assertion. Absent the role, the query errors — it does **not** silently downgrade or
   emit unscoped SQL.

   ```
   require _tql.roleset_by_rolename["member_services"]
        or _tql.roleset_by_rolename["care_management"]
   ```

2. **Aggregate-only coercion for analysts.** When `_tql.roleset_by_rolename["analyst"]` is the
   only granted role, the planner forces a `GROUP BY` projection, strips direct identifiers, and
   applies `HAVING COUNT(DISTINCT member_id) >= 11`. Any request for identified columns fails closed.

3. **Verbatim suppression.** `contact_center.surveys.verbatim` is never exposed under the `analyst`
   or `regional` roles; it is masked to `NULL` and the query annotated as redacted.

4. **Default deny.** If no roleset matches the surface's required grant, the access decision is
   `DENY`. Fail-closed is the default state; grants are additive and explicit.

## 6. Fail-Closed Examples

**Allowed** — `care_management` requests identified claims for a member follow-up:
```
role = care_management
SELECT person_id, drug_name, formulary_tier, coverage_phase
FROM pharmacy_claims.pharmacy_claim WHERE person_id = :pid
-> require _tql.roleset_by_rolename["care_management"]  => PASS, identified rows returned
```

**Denied** — `analyst` requests member-identified call rows:
```
role = analyst
SELECT member_id, language, talk_sec FROM contact_center.calls
-> identified projection on PHI surface; analyst lacks identified grant
=> DENY (fail-closed). Suggested rewrite: GROUP BY language with COUNT(DISTINCT member_id) >= 11.
```

**Denied** — unauthenticated / roleless session touches `member_profile.member`:
```
role = (none)
-> require _tql.roleset_by_rolename[...] unmatched => DENY, error surfaced, no SQL executed.
```

## 7. Audit & Logging Requirements

- Every access decision (PASS/DENY) is logged with: timestamp, principal, resolved role(s),
  target table(s)/column(s), the matched or unmatched `_tql.roleset_by_rolename` assertion, row
  count returned, and a redaction flag.
- PHI-identified reads are retained for a minimum of **6 years** per HIPAA documentation retention.
- DENY events and analyst small-cell-suppression triggers are forwarded to the Privacy Office daily.
- Audit logs are themselves Restricted and access-controlled to `compliance`.

## 8. Breach & Exception Handling

- Suspected impermissible disclosure of PHI must be reported to the Privacy Office within
  **24 hours**; HITECH breach assessment begins immediately.
- Temporary access exceptions (e.g., a `compliance` reviewer needing identified outreach data)
  require written approval, a documented expiry, and are logged as time-boxed grants.
- Exceptions are reviewed at each Review Cycle; lapsed exceptions are auto-revoked fail-closed.

## 9. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-03-15 | Privacy & Data Governance Office | Initial light policy. |
| 2.0 | 2018-07-01 | Privacy & Data Governance Office | Enterprise expansion: data classification, access matrix, `_tql` enforcement, fail-closed examples, audit/breach sections. |
