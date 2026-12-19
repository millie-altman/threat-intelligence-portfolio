# CTI Pipeline with AI-Assisted Triage

> 📖 **Write-up on Cyber Grad Chronicles:** [CTI Pipeline Engineering Journal](https://cybergradchronicles.com/research/cti-pipeline-engineering-journal)

An ongoing project that ingests threat intelligence from open feeds, normalizes
it into a common schema, and uses an LLM to summarize, classify, and score it;
producing finished intelligence with full source attribution and confidence
tracking, rather than opaque "AI says it's bad" output.

## Why this project exists

I'm an IT Operations Coordinator moving toward AI security engineering and CTI
roles. I built this to prove three things at once:

1. **I can build and operate real infrastructure** — ingestion, storage,
   scheduling, dashboards — not just call an API and call it a day.
2. **I understand how LLMs apply to security work** — triage, summarization,
   IOC extraction — and where their outputs need guardrails, confidence
   scores, and human review rather than blind trust.
3. **This is a living system, not a one-off script.** I add sources, features,
   and detection logic over time, and I document that evolution as I go —
   see `docs/decisions.md` for the reasoning behind specific choices.

## Where this sits in the intelligence cycle

This project covers **collection → processing → analysis → production**. It
deliberately doesn't cover intelligence requirements (see
[`../intelligence-requirements`](../../intelligence-requirements)) — the
pipeline consumes broad open-source feeds rather than answering a specific
Priority Intelligence Requirement. A natural future extension would be scoping
a version of this pipeline around a defined PIR.

## Architecture

```
[Feeds: ThreatFox, OTX, NVD, CISA, BSI]
        │
        ▼
  ingestion/    →  raw pulls, source-specific parsers
        │
        ▼
  processing/   →  normalize to common schema, dedup
        │
        ▼
  storage/      →  SQLite (local) / Postgres (prod), versioned schema
        │
        ▼
  [LLM triage: summarize / classify / score / extract IOCs]
        │
        ▼
  dashboard/    →  Streamlit UI + weekly digest generator
```

## Data model (early draft)

Every indicator/report is normalized to roughly:

| Field | Description |
|---|---|
| `id` | internal UUID |
| `source` | e.g. `threatfox`, `otx`, `nvd`, `cisa` |
| `source_id` | original ID from the feed |
| `type` | `ioc`, `cve`, `advisory`, `report` |
| `value` | the indicator itself (hash, domain, IP, CVE ID, etc.) |
| `first_seen` / `last_seen` | timestamps from source |
| `confidence` | source-reported and/or LLM-estimated confidence (0–100) |
| `tags` | malware family, threat actor, CVE category, etc. |
| `llm_summary` | plain-language summary (Phase 2+) |
| `llm_classification` | threat type/severity (Phase 2+) |
| `raw` | original payload, kept for traceability |

Every enriched field keeps a pointer back to the raw source data. Nothing the
LLM produces is un-auditable — that traceability matters for CTI work, and
it's also the difference between a demo and something a hiring manager would
trust in production.

## Roadmap

- [x] Phase 0 — repo scaffold, data model draft
- [ ] Phase 1 — single source (ThreatFox) ingestion + storage, no AI yet
- [ ] Phase 2 — LLM summarization + classification layer
- [ ] Phase 3 — add OTX + NVD, cross-source dedup
- [ ] Phase 4 — Streamlit dashboard + weekly auto-generated digest
- [ ] Phase 5 — IOC extraction from unstructured text (advisories, blog posts)
- [ ] Phase 6 (stretch) — campaign clustering via embeddings, alerting bot

## Stack

Python, SQLite (local) / Postgres (prod), an LLM API for the triage layer,
Streamlit for the dashboard. Kept intentionally free-tier friendly.

## Status

Early scaffold. See the roadmap above for current phase, and
[`docs/decisions.md`](docs/decisions.md) for notes on why specific choices
were made along the way.
