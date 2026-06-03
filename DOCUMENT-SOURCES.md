# Bringing Your Documents Into Ana

An ontology is built from more than tables — it absorbs the documents your teams already have. There are a few ways to get those documents to Ana; pick what fits your environment and security posture.

## Options

| Method | How it works | Best for |
|---|---|---|
| **Upload to a session** | Add files directly to a working session (PDF, DOCX, PPTX, XLSX, CSV, Markdown). | A handful of documents, or adding "one more" to an existing ontology. |
| **Cloud document store** | Connect a shared drive (e.g., Google Drive) and point Ana at a folder. | Teams whose documents already live in a managed drive. |
| **Enterprise document systems** | Connect SharePoint / OneDrive, Confluence, or internal object storage (S3 / Azure Blob / GCS). | Larger or regulated organizations that keep documents in sanctioned, in-boundary systems. |
| **Git repository** | Keep the distilled ontology (Markdown + `.tql`) in your own git repo. | The governed ontology itself — versioned, reviewed, and owned by you. |

## A note for regulated organizations

Keep documents and data **inside your own boundary**. With a single-tenant / in-VPC deployment, sensitive content never leaves your environment, and Ana ingests from your **sanctioned** stores (SharePoint, internal object storage, your enterprise git) rather than a consumer drive. A common pattern is a **watched location** — a designated folder or bucket Ana monitors, so a newly dropped document is distilled into the ontology as a reviewable change.

## The flow

Raw documents are **inputs**; the ontology is the **governed output** they become.

```
  Messy inputs (mixed formats)         Governed ontology
  PDF · DOCX · PPTX · XLSX · CSV  ──►   Markdown + .tql, in your git repo
  diagrams · transcripts               (reviewed, versioned, access-controlled)
```

You don't upload raw binaries *into* the ontology repo — you feed them to Ana, and she distills them into the governed Markdown/`.tql` that lives there.
