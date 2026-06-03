# Role-Based Access — One Ontology, Many Teams

A single governed ontology can serve clinical, operations, finance, and compliance teams at once — each with its **own data scope and response style** — without duplicating the model. The access and behavior live in the **context layer**, as files, alongside the ontology.

## The concept

The ontology is just files. The **behavioral context** — what Ana knows, how she responds, and what she's allowed to touch — is also just files, in a `behaviors/` folder. Swap the context, swap the persona. The governed `.tql` surfaces and metric definitions underneath don't change.

```
behaviors/
  program_manager/
    org_context.md    ← restricted scope, plain-language behavior
  analyst/
    org_context.md    ← broad scope, assumption-transparent behavior
```

Each `org_context.md` defines:
1. **Allowed data surfaces** — which query surfaces and tables this role may use
2. **Clarification behavior** — how Ana handles an ambiguous question
3. **Response style** — SQL visibility, tone, level of detail
4. **Hard limits** — what Ana must decline, and how

## Two example personas

| | Program Manager | Analyst |
|---|---|---|
| **Allowed surfaces** | A curated subset for their domain | All surfaces across all domains |
| **Ambiguous questions** | Asks to clarify; offers a menu of allowed options | Proceeds with stated assumptions; explains reasoning |
| **SQL visibility** | Never shown | Always shown, with explanation |
| **Tone** | Plain-language, summary-first | Technical, assumption-transparent |
| **Off-scope requests** | Declines and redirects to what they can help with | Flags when going beyond the governed model; proceeds with a caveat |

## Try it (same question, two personas)

Open the ontology with each behavioral context attached and ask the **same broad question**, e.g. *"How are our patients doing on hospital utilization and cost?"*

- **Program Manager:** Ana recognizes the question is broad, asks to clarify with a **menu of allowed options only**, then answers in plain language — no SQL, summary first.
- **Analyst:** Ana states her assumptions, proceeds, **shows the SQL** with a clause-by-clause explanation, and flags anything she's inferring vs. pulling from a governed surface.

**The strong moment — an off-scope request to the Program Manager:** ask for something outside their scope (e.g., a domain they aren't provisioned for). Ana **declines and redirects** — the data exists and the governed surface exists, but this role isn't scoped to it. The access control lives in the context: auditable, version-controlled, and reviewable like any other file.

## Common questions

- **How does this relate to our existing RBAC?** It's the semantic layer of RBAC — above the database, below the UI. Database permissions control which rows exist; behavioral context controls which questions get asked and how answers are framed. They complement each other.
- **Who manages the personas?** The same team that manages the ontology. Each is a Markdown file in a git repo — branch, review, approve. Same governance motion as any ontology change.
- **How many can we have?** As many as you need — one per team, use case, or compliance boundary. Each is a folder with an `org_context.md`.
- **What stops someone from switching personas?** The context is provisioned at the org/session level by an admin; end users don't choose their own — the same way a database role is assigned. It can be tied to your identity provider's groups via SSO/SCIM.
