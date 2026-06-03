# Walkthrough

A prompt-by-prompt walkthrough you can run with Ana. There are two ways to build an ontology — **from a connected database** (Track A) and **from a pile of documents** (Track B). Do either on its own, or both. Each step lists the **goal**, the **prompt** to give Ana, and **what you'll see**.

The example prompts target this guide's example data (see `DATASETS.md`) and the `example-scenario/` documents. Swap in your own data sources and documents to run it for real.

---

## A before/after baseline (optional, recommended)

Before you build anything, ask Ana a hard question with **no ontology attached** — just a raw connection. Note the answer, how long it took, and which definition it assumed. At the end, ask the **same question** in a fresh session **with your ontology attached** and compare: the warm answer routes through your governed definition, is consistent, and shows the exact, audited SQL. It's the clearest way to see what the ontology buys you.

---

## Track A — Build from a connected database

### A0 · Discover the schema
**Goal:** start from what's actually there.
**Prompt:**
> Connect to the data source and pull the information schema first. List the tables and key columns, and map how the core entities relate (the join keys). Don't run heavy scans yet.

**You'll see:** Ana return a schema map — tables, keys, relationships — without guessing.

### A1 · Draft the documentation *from* the data
**Goal:** you don't need a glossary to start — Ana drafts one.
**Prompt:**
> Profile a couple of the core tables (sampled — no full scans) and draft a data dictionary, a short business glossary, and a list of candidate metrics worth governing. For each metric, flag any definitional ambiguity a human should resolve.

**You'll see:** drafted docs and a candidate-metric list — often surfacing a definition that needs a decision (a setup for A5).

### A2 · Draft the ontology + a first metric
**Prompt:**
> Using the schema and the docs we just drafted, propose the ontology: the core entities, the metrics to govern, and the dimensions. Draft the first query-surface `.tql`, give every metric a stable alias, and render the SQL before executing.

**You'll see:** generated `.tql` and the exact, inspectable SQL. Run it to get the answer.

### A3 · Save it to the ontology
**Goal:** make it durable and reusable.
**Prompt:**
> Save the docs, the metric definitions, and the `.tql` surfaces into the ontology so they persist and are reusable across sessions.

**You'll see:** the ontology files written to the repo — the basis for everything below.

### A4 · Explore what you built
**Goal:** see the model, not just the answer.
**Do:** open the **ontology graph** and browse the file tree and a `notes/*.md`. Walk entities → metrics → lineage. This is your living model — readable files plus a graph, versioned and reviewable.

### A5 · Reconcile a conflicting metric
**Goal:** turn "defined three ways" into one governed definition.
**Prompt:**
> Two teams define this metric differently (for example, a stricter vs. broader window, or a prorated vs. full-count denominator). Inspect the data, recommend one governed definition, author it as a `.tql` surface, and record the decision — and the rejected alternative — in a notes file. Keep the alternative available under a separate, clearly-named metric.

**You'll see:** Ana identify the discrepancy, propose one definition, and produce a reviewable change.

### A6 · Update the ontology
**Goal:** prove it's cheap to evolve and still governed.
**Prompt:**
> Update the ontology: add a new variant of an existing metric and break a metric out by a new dimension. Then handle a schema change (a renamed column). Show me the diff before applying, and open the changes for review.

**You'll see:** small, targeted edits and a clean diff — not a rebuild.

*Then re-ask your baseline question with the ontology attached and compare to the cold answer.*

---

## Track B — Build from a pile of documents

This is how most organizations actually start: not from a clean database, but from a stack of mixed documents. The `example-scenario/` folder is a complete illustrative set.

### B1 · Gather the pile
**Goal:** show the real, heterogeneous input.
**Do:** look at the input set — business docs, a metrics document, data dictionaries, process-flow diagrams, call transcripts, golden datasets, validation sets, and access policies. (See `DOCUMENT-SOURCES.md` for how to get your own documents to Ana.)

### B2 · Build the ontology from it
**Prompt:**
> Read these documents — SOPs, a metrics document, data dictionaries, process-flow diagrams, and call transcripts. Propose an ontology: the core entities, the metrics worth governing, and the dimensions. Explain where each input lands — which became an entity, a metric, a note, or an access rule — then draft the files.

**You'll see:** Ana fuse the mixed inputs into **one** coherent model, narrating where each piece went.

### B3 · Validate with golden datasets
**Prompt:**
> Use these golden datasets and validation cases to check the metrics. Where a metric is ambiguous, reconcile it to the governed definition and add a golden-query test that pins the expected value.

**You'll see:** accuracy checked against known-correct outputs — not asserted.

### B4 · Govern with access policies
**Prompt:**
> Apply these access policies to the ontology: restrict sensitive surfaces to the right roles (fail closed), apply row-level filters by scope, and limit restricted data to authorized roles. Show the access logic in the `.tql`.

**You'll see:** governance expressed *in the model* — fail-closed access rules, reviewable like any other file. (See `03_ROLE_BASED_ACCESS.md`.)

### B5 · Add the next document
**Goal:** answer the question every team asks — "we built from N documents; what happens when one more arrives?"
**Prompt:**
> Here's one new document. Figure out where it fits in the existing ontology, make a targeted edit to the right metric/entity/notes — not a rebuild — and open a focused change describing exactly what changed and why. Don't touch unrelated files.

**You'll see:** the new document slot in via a small, reviewable change.

### B6 · Consume & maintain
**Prompt:**
> Expose these metrics as a stable surface callable from BI or via API/MCP, and describe an agent that watches for new documents or schema changes and proposes an ontology update automatically.

**You'll see:** the ontology become a reusable, self-maintaining layer other tools can build on.
