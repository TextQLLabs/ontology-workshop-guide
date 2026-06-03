# Datasets

The walkthrough uses two **public/demo** datasets so you can follow along before pointing Ana at your own systems. Connect data sources from the **Connectors** area of the app; set the connectors you want at the start of a session.

## Example datasets used in this guide

| Dataset | What it is | Used for |
|---|---|---|
| **Clinical + claims (Tuva model)** | A synthetic, patient-level Medicare claims + clinical dataset (the open [Tuva](https://thetuvaproject.com/) data model): patients, encounters, conditions, procedures, claims, eligibility, member-months. | Track A — *build from a connected database*. Rich entities for metrics like readmission rate and cost per member per month. |
| **Medicare Part D + demographics** | Public CMS Part D landscape data — plans, formulary, costs, prescribers — plus county-level socioeconomic reference data. | Cross-source analysis and the role-based-access examples. |

> These are demo datasets. Numbers and dates are illustrative. For your own build, connect **your** data sources and run the same steps.

## Connecting your own data

- TextQL connects to common warehouses and engines (Snowflake, Databricks, Redshift, BigQuery, Postgres, and more) plus BI sources.
- Set connectors at the **start of a session** (you can save defaults).
- For documents (PDFs, decks, spreadsheets, Markdown), see **`DOCUMENT-SOURCES.md`**.
- Credentials are managed in the app's connector settings — never stored in the ontology repo.

## The example scenario

The `example-scenario/` folder is a **document-driven** example (a member-services contact center) — it shows building an ontology from a pile of documents even when there isn't a single database behind it. It's synthetic and illustrative; see `example-scenario/README.md`.
