# The Method — How to Build an Ontology

## Principles

- **Just files.** Business definitions, SQL templates, notes, and operating rules live in one versioned file tree — Markdown (human context) + `.tql` (typed semantic layer). Portable, diff-able, and yours.
- **Locality of behavior.** You should understand a metric by reading its file and the few it imports — no black-box compiler. `.tql` renders **inspectable native warehouse SQL**.
- **Governed by default.** Semantic changes are proposed → diffed → reviewed → approved → reverted → audited, like software. Access control (RBAC/RLS/SSO) decides who can view, propose, approve, and query.
- **Ana does the heavy lifting.** She *inspects* a `.tql` file (parameters, types, docs), *renders* SQL from parameters, and *executes* it — preferring a governed surface over ad-hoc SQL.
- **Discovery first.** Build from what's actually there — start by reading the schema and the documents, not from assumptions.

## The repository shape

```
ontology/
  schema.tql            central table backings (rename once, everywhere follows)
  relations/            per-source modules: table source + reusable expressions + metric keys
  dimensions/           grouping expressions, each with the join it needs
  filters/              reusable filter predicates
  queries/              public query surfaces (expose metrics / dimensions / filters)
  notes/                business rationale + decisions, colocated with the code
```

A real organization has more than tables. The same ontology absorbs **many input types**, and each lands somewhere specific:

| Input | Lands as |
|---|---|
| Business documentation (SOPs, policies, glossaries) | `notes/*.md` + term definitions |
| Metrics documentation | governed `.tql` query surfaces + notes |
| Database + data dictionaries | schema backings + relations + table docs |
| Process-flow diagrams | entities + relationships + workflow notes |
| Call transcripts / unstructured text | terminology, intents, entities → glossary + entities |
| Golden datasets | golden-query test fixtures (accuracy) |
| Validation sets | eval cases that verify answers |
| Governed / access-controlled documents | fail-closed access rules + governed notes |

## The steps Ana walks through

1. **Discover.** Read the schema (and/or the documents). Map the entities and how they relate.
2. **Author relations.** One module per source/fact, exporting the table source, reusable expressions, and the metric keys it offers.
3. **Model dimensions.** The attributes you group by, each carrying the join it requires (so a query only pulls what it uses).
4. **Define filters.** Reusable predicates (equals, gte, in, between, like…).
5. **Build query surfaces.** Expose `metrics` / `dimensions` / `filters` parameters; give every metric a stable alias; include joins only when used.
6. **Document & review.** Comment every parameter; record decisions in `notes/`; render the SQL before executing; commit → review → approve.

## Keeping it current

Adding the next document does **not** mean rebuilding. Ana locates where the new information fits, makes a **targeted edit** to the right metric, entity, or note, and opens a focused change for review. The model evolves continuously, and every change is diff-able and auditable.

## How you know it's right

- Every query renders **inspectable SQL** — you can read exactly what ran.
- Lock exact metrics with **golden-query tests**: pin a known-correct value and alert on drift when anything changes.
- Flexibility ↔ accuracy is a per-metric dial: keep a metric exact where it must be, leave it flexible where exploration matters.
