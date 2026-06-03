# Example Scenario — Member-Services Contact Center

A complete, **illustrative** input set showing how a pile of mixed enterprise documents becomes one governed ontology. The domain is a pharmacy **member-services contact center** for a fictional health plan ("Northwind Health"). Everything here is **synthetic** — no real PII/PHI.

Use it as the worked example for **Track B** in `../02_WALKTHROUGH.md`: feed these documents to Ana and watch them fuse into a model. Then point Ana at your own documents and repeat.

## The input types (3 examples each) → where each lands in the ontology
| Input type | Folder | Where it lands |
|---|---|---|
| Business documentation | `business-docs/` | notes + term definitions |
| Metrics documentation | `metrics-docs/` | governed query surfaces + notes |
| Database + data dictionaries | `data-dictionaries/` | schema backings + relations + table docs |
| Process-flow diagrams | `process-flow-diagrams/` (Mermaid) | entities + relationships + workflow notes |
| Call transcripts (unstructured) | `call-transcripts/` | terminology/intents/entities → glossary + entities |
| Golden datasets | `golden-datasets/` | golden-query test fixtures (accuracy) |
| Validation sets | `validation-sets/` | eval cases that verify answers |
| Access-controlled documents | `gated-docs/` | fail-closed access rules + governed notes |
| QA samples | `qa-samples/` | quality records that cross-reference the transcripts |

> The examples here are provided as **Markdown and CSV** so they're easy to read and diff. In a real engagement the same content typically arrives as PDFs, decks, spreadsheets, and exports — Ana ingests those formats too (see `../DOCUMENT-SOURCES.md`). The built-out ontology for this scenario is in `../ontology-example/`.
