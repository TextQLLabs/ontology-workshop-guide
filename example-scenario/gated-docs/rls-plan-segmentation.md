# GATED: Row-Level Security — Plan & Contract Segmentation Policy

> **SYNTHETIC — workshop use only.** All data, identifiers, and scenarios are fabricated for
> the TextQL ontology workshop. Never use real PII, PHI, or production credentials.

| Field | Value |
|---|---|
| Document Owner | Data Governance Office (in partnership with Regional Operations) |
| Version | 2.0 |
| Effective Date | 2018-07-01 |
| Review Cycle | Annual (next review 2019-07-01) |
| Classification | **Restricted — PHI** |
| Doc ID | GOV-RLS-001 |

---

## 1. Purpose

This policy defines row-level security (RLS) for the pharmacy member-services ontology. Regional
teams and any contract-scoped principal may access only the members, calls, cases, outreach, and
claims that belong to the contracts and plans assigned to them. RLS is enforced as a mandatory,
non-bypassable row filter injected by the ontology so that no query can return rows outside the
authenticated principal's `contract_scope`. This policy operates **in addition to** the column- and
role-level controls in GOV-PHI-001; both must pass for data to be returned.

## 2. Regulatory Basis

- **HIPAA Privacy Rule — Minimum Necessary** (45 CFR §164.514(d)) — role-based access limited to
  the population a workforce member legitimately supports.
- **HIPAA Security Rule — Access Control** (45 CFR §164.312(a)) — technical enforcement of
  per-user data partitions.
- **CMS Medicare Part D / Medicare Managed Care Manual** — contract- and plan-level accountability;
  sponsors must segregate member data by contract (`contract_id`) for oversight and reporting.
- **HITECH** — breach exposure scales with population; scoping reduces blast radius.

## 3. Segmentation Model

The segmentation key is the canon column `member_profile.member.contract_id` (and the related
`plan_id`). All PHI tables resolve to a contract via the canon join path:

```
pharmacy_claims.pharmacy_claim.person_id  ─┐
                                           ├─> member_profile.member (person_id, member_id)
contact_center.calls.member_id ────────────┘        │
member_profile.case.member_id ──────────────────────┤  -> contract_id, plan_id
member_profile.outreach.member_id ──────────────────┘
```

A principal's allowed contracts are carried in `_tql.client_attributes_json.contract_scope`, an
array of `contract_id` values (optionally narrowed to specific `plan_id`s) provisioned at login.

## 4. Data Classification

| Domain | RLS key resolution | Classification |
|---|---|---|
| `member_profile.member` | `contract_id` directly on row | PHI |
| `contact_center.calls` / `surveys` | via `member_id` → `member.contract_id` | PHI |
| `member_profile.case` | via `member_id` → `member.contract_id` | PHI |
| `member_profile.outreach` | via `member_id` → `member.contract_id` | PHI |
| `pharmacy_claims.pharmacy_claim` | via `person_id` → `member.contract_id` | PHI |
| `contact_center.agents` / `queues` / reference tables | not member-scoped | Internal |

## 5. Access Matrix (Role × Data Domain × Allowed Action)

Actions: **none** · **aggregate** (de-identified, ≥11 cell size) · **identified** (member-level).
For `regional`, every action is additionally **filtered to `contract_scope`**.

| Role | Member / Calls / Case | Outreach | Pharmacy Claims | Scope filter applied? |
|---|---|---|---|---|
| `member_services` | identified | identified | aggregate | scope if attribute present |
| `care_management` | identified | identified | identified | scope if attribute present |
| `compliance` | identified | aggregate | aggregate | enterprise-wide (oversight) |
| `grievance_appeals` | identified | aggregate | aggregate | enterprise-wide (oversight) |
| `analyst` | aggregate | aggregate | aggregate | scope if attribute present |
| `regional` | aggregate **within scope** | aggregate within scope | aggregate within scope | **mandatory** |

`compliance` and `grievance_appeals` are intentionally enterprise-wide for regulatory oversight;
all other roles are scoped whenever a `contract_scope` attribute is present on the session.

## 6. Enforcement Rules (Ontology `_tql` Fail-Closed)

1. **Mandatory row filter injection.** For any PHI surface, the planner injects:

   ```
   WHERE member.contract_id IN _tql.client_attributes_json.contract_scope
   ```

   resolved through the canon join path above. The filter is appended to the planner-generated
   predicate and cannot be removed or overridden by the requesting query.

2. **Missing scope fails closed.** If `_tql.client_attributes_json.contract_scope` is absent,
   empty, or null for a role that requires scoping (e.g., `regional`), the query is **denied** —
   it never falls back to unscoped results.

   ```
   if role == regional and (contract_scope is null or empty): DENY
   ```

3. **Plan narrowing.** When `contract_scope` entries carry `plan_id`, the injected predicate adds
   `AND member.plan_id IN (...)` so a regional team scoped to one plan within a contract cannot see
   sibling plans.

4. **Composition with PHI policy.** RLS runs after the GOV-PHI-001 role/column gate. A query must
   satisfy both the role gate and the row filter; failing either yields DENY.

## 7. Fail-Closed Examples

**Allowed** — `regional` user scoped to contract `H1234` queries call volume:
```
contract_scope = ["H1234"]
SELECT count(*) FROM contact_center.calls c
JOIN member_profile.member m ON c.member_id = m.member_id
-> injected: WHERE m.contract_id IN ("H1234")  => PASS, only H1234 rows counted
```

**Denied** — `regional` user with no scope attribute:
```
contract_scope = []  (or null)
-> required scope missing for regional role => DENY (fail-closed), no SQL executed.
```

**Denied** — scoped user attempts to read another contract's members:
```
contract_scope = ["H1234"]
SELECT member_id FROM member_profile.member WHERE contract_id = "H9999"
-> injected filter contract_id IN ("H1234") intersected with H9999 => empty + DENY annotation;
   cross-contract enumeration is blocked, not silently returned.
```

## 8. Audit & Logging Requirements

- Each query logs the resolved `contract_scope`, the injected row predicate, the role, target
  tables, and returned row count.
- DENY events for missing or empty scope are flagged and reviewed weekly by the Data Governance
  Office; repeated DENYs may indicate a provisioning error.
- Changes to a principal's `contract_scope` are change-controlled, logged with approver, and
  retained for 6 years.

## 9. Breach & Exception Handling

- Any observed cross-contract data return (RLS bypass) is treated as a reportable security incident
  under the Security Rule and escalated to the Privacy Office within **24 hours**.
- Temporary scope expansions (e.g., a regional lead covering a second region) require written
  approval, an explicit expiry date, and are provisioned as time-boxed additions to `contract_scope`.
- Expired exceptions auto-revoke; the principal returns to fail-closed scoping at expiry.

## 10. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2018-03-15 | Data Governance Office | Initial light RLS note. |
| 2.0 | 2018-07-01 | Data Governance Office | Enterprise expansion: segmentation model, join-path resolution, access matrix, `_tql` row-filter enforcement, fail-closed examples, audit/breach sections. |
