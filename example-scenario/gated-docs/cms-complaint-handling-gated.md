# GATED: CMS Complaint (CTM) Handling & Access Policy

> **SYNTHETIC — workshop use only.** All data, identifiers, and scenarios are fabricated for
> the TextQL ontology workshop. Never use real PII, PHI, or production credentials.

| Field | Value |
|---|---|
| Document Owner | Compliance & Regulatory Affairs (Part D Oversight) |
| Version | 2.0 |
| Effective Date | 2018-07-01 |
| Review Cycle | Annual (next review 2019-07-01) |
| Classification | **Restricted — PHI** |
| Doc ID | GOV-CTM-001 |

---

## 1. Purpose

This policy governs the handling, classification, and access control of CMS Complaint Tracking
Module (CTM) complaints and the related grievance/appeals workflow within the pharmacy
member-services ontology. CTM complaints are CMS-reportable and time-sensitive. This policy ensures
that complaint-level (member-identified) data is reserved for the `compliance` and
`grievance_appeals` roles, that operational roles see only counts and rates, and that the ontology
enforces these boundaries fail-closed. It composes with GOV-PHI-001 (PHI) and GOV-RLS-001 (RLS).

## 2. Regulatory Basis

- **CMS Medicare Part D / Medicare Managed Care Manual, Chapter on Grievances, Coverage
  Determinations & Appeals** — CTM complaint intake, routing, and resolution timeframes.
- **CMS Complaints Tracking Module (CTM)** — sponsor obligation to research, resolve, and report
  beneficiary complaints, including immediate-need and urgent categories.
- **HIPAA Privacy/Security Rule** — complaint records contain PHI; Minimum Necessary and access
  control apply.
- **HITECH** — breach notification for impermissible disclosure of complaint PHI.

## 3. CTM Data Scope

Complaints are identified in the canon by:

- `member_profile.case.ctm_flag = 1` and `member_profile.case.type = 'complaint'`.
- `contact_center.calls.complaint_flag = 1` with `reason_code = 'CMPLT'`.
- Disposition `CMPLT-CTM` (logged CTM complaint) and escalation disposition `ESC-GA`
  (routed to Grievance & Appeals).

The grievance/appeals escalation path follows the canon ladder:
`Tier1 → Tier2 → Supervisor → Grievance & Appeals (G&A)`.

## 4. Data Classification

| Element | Classification | Notes |
|---|---|---|
| `member_profile.case` (where `ctm_flag=1`) | PHI — Complaint-level | Member-identified complaint records. |
| `contact_center.calls.complaint_flag` + `reason_code='CMPLT'` | PHI when member-joined | Identified complaint calls. |
| `contact_center.surveys.verbatim` (complaint calls) | PHI — Restricted | Free-text may contain complaint detail. |
| Complaint **counts / rates** (e.g., Complaint Rate = CTM complaints / 1,000 members) | Internal — Aggregate | Exposed to ops roles at ≥11 cell size. |
| Grievance Resolution (median days to resolve) | Internal — Aggregate | Derived metric, no member detail. |

Governed metrics (from canon): **Complaint Rate = CTM complaints / 1,000 members**;
**Grievance Resolution = median days to resolve** (`closed_ts − opened_ts` on complaint cases).

## 5. Access Matrix (Role × Data Domain × Allowed Action)

Actions: **none** · **aggregate** (counts/rates only, ≥11 cell size) · **identified**
(complaint-level member rows).

| Role | CTM Complaint Records (`case` ctm_flag=1) | Complaint Calls + Verbatim | Complaint Counts / Rates |
|---|---|---|---|
| `compliance` | identified | identified | aggregate |
| `grievance_appeals` | identified | identified | aggregate |
| `care_management` | none | none | aggregate |
| `member_services` | none | none | aggregate |
| `analyst` | none | none | aggregate (de-identified) |
| `regional` | none | none | aggregate within `contract_scope` |

Only `compliance` and `grievance_appeals` may open complaint-level rows. All other roles are
limited to counts and rates; complaint verbatim and member-identified complaint detail are denied.

## 6. Enforcement Rules (Ontology `_tql` Fail-Closed)

1. **Complaint-level role gate.** Any surface resolving to identified CTM complaint rows requires:

   ```
   require _tql.roleset_by_rolename["compliance"]
        or _tql.roleset_by_rolename["grievance_appeals"]
   ```

   Absent the role, the request fails closed — no identified complaint rows, no verbatim.

2. **Aggregate-only for ops roles.** For `member_services`, `care_management`, `analyst`, and
   `regional`, complaint surfaces are coerced to count/rate projections (e.g., Complaint Rate,
   Grievance Resolution) with direct identifiers stripped and `HAVING COUNT(DISTINCT member_id)
   >= 11`. Any request for complaint-level rows fails closed.

3. **Verbatim lockdown.** `surveys.verbatim` on complaint-flagged calls is exposed only to
   `compliance` / `grievance_appeals`; for all other roles it is masked to `NULL`.

4. **Composition.** GOV-PHI-001 (column/role) and GOV-RLS-001 (`contract_scope` row filter) both
   apply; a complaint query must pass all gates. Failure of any gate yields DENY.

## 7. Fail-Closed Examples

**Allowed** — `grievance_appeals` opens a CTM complaint case for resolution:
```
role = grievance_appeals
SELECT case_id, member_id, type, opened_ts, escalation_tier
FROM member_profile.case WHERE ctm_flag = 1 AND status = 'open'
-> require _tql.roleset_by_rolename["grievance_appeals"] => PASS, identified rows returned
```

**Allowed** — `member_services` views complaint rate (aggregate):
```
role = member_services
SELECT plan_id, (count_ctm * 1000.0 / members) AS complaint_rate FROM ... GROUP BY plan_id
-> aggregate projection, cell size >= 11 => PASS, counts/rates only
```

**Denied** — `member_services` requests complaint-level member detail:
```
role = member_services
SELECT member_id, type FROM member_profile.case WHERE ctm_flag = 1
-> identified complaint surface; role not in {compliance, grievance_appeals}
=> DENY (fail-closed). Suggested rewrite: aggregate complaint rate by plan_id.
```

**Denied** — `analyst` requests complaint verbatim:
```
role = analyst
SELECT s.verbatim FROM contact_center.surveys s JOIN contact_center.calls c
  ON s.call_id = c.call_id WHERE c.complaint_flag = 1
-> verbatim on complaint surface masked; identified complaint access denied => DENY.
```

## 8. Audit & Logging Requirements

- Every access to identified CTM complaint data logs: timestamp, principal, role, `case_id` /
  `call_id`, action, the matched `_tql.roleset_by_rolename` assertion, and disposition
  (`CMPLT-CTM`, `ESC-GA`).
- CTM access logs are retained for a minimum of **10 years** to align with CMS recordkeeping for
  complaint and appeal documentation.
- DENY events on complaint surfaces are reported to Compliance daily; identified-access reads are
  reviewed monthly for Minimum Necessary adherence.

## 9. Breach & Exception Handling

- Impermissible disclosure of complaint PHI triggers HITECH breach assessment and Privacy Office
  notification within **24 hours**; CMS notification obligations are evaluated per the Part D manual.
- CTM timeliness: immediate-need/urgent complaints follow CMS expedited timeframes; tracking of
  resolution clocks (Grievance Resolution metric) is mandatory and audited.
- Temporary identified-access grants for non-default roles (e.g., a `care_management` reviewer
  supporting a clinical complaint) require written Compliance approval, a documented expiry, and are
  logged as time-boxed; they auto-revoke fail-closed at expiry.

## 10. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-03-15 | Compliance & Regulatory Affairs | Initial light CTM handling note. |
| 2.0 | 2018-07-01 | Compliance & Regulatory Affairs | Enterprise expansion: CTM data scope, classification, access matrix, `_tql` enforcement, fail-closed examples, audit/breach sections. |
