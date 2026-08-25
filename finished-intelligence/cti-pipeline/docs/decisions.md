# Decisions

Short, dated notes on choices made during this project and why. Kept
lightweight on purpose — a sentence or two of reasoning is more useful (both
to future-me and to anyone reviewing this repo) than no record at all.

Format: **Decision** — what I chose. **Context** — what prompted it.
**Reasoning** — why. **Status** — settled, or open/revisit later.

---

## Repo structure: mono-repo under `threat-intelligence-portfolio`

**Decision:** This project lives at `threat-intelligence-portfolio/finished-intelligence/cti-pipeline/`
rather than as its own standalone repo.

**Context:** Weighed a single portfolio mono-repo (organized by intelligence-cycle
stage) against separate repos per project.

**Reasoning:** A mono-repo organized by intel-cycle stage
(`intelligence-requirements/`, `finished-intelligence/`, etc.) doubles as a
demonstration that I understand the CTI discipline itself, not just the
tooling. Nesting each project one level deep keeps it self-contained and
independently cloneable, while leaving room for other "finished intelligence"
projects later without merging files together.

**Status:** Settled. Revisit only if the portfolio grows large enough that
separate repos (for individual stars/commit history visibility) become worth
the tradeoff.

---

## First data source: ThreatFox

**Decision:** Phase 1 ingests from ThreatFox (abuse.ch) before any other feed.

**Context:** Needed to pick one source to prove the ingestion → normalize →
storage pipeline works before adding complexity.

**Reasoning:** Free, no auth required, clean well-documented JSON, and low
enough volume that I can sanity-check output by hand rather than trusting the
pipeline blindly on day one.

**Status:** Settled.

---

## Storage: SQLite locally, Postgres later

**Decision:** Start with SQLite for local development; migrate to Postgres
when the dashboard/multi-source work (Phase 3+) makes concurrent
reads/writes and richer querying worth the setup cost.

**Context:** Needed a storage layer for Phase 1 without over-engineering
before there's real multi-source data to store.

**Reasoning:** SQLite has zero setup friction and is plenty for single-source,
single-user development. Postgres adds real value once there are multiple
ingestion sources writing concurrently and a dashboard reading from it live —
premature to set that up before Phase 1 proves the schema is right.

**Status:** Settled for now. Revisit schema before the Postgres migration in
case normalization work in Phase 1–2 surfaces changes worth making before
locking in a production schema.

---

## LLM triage: local model vs. API

**Decision:** Not yet decided.

**Context:** Phase 2 needs an LLM for summarization/classification/confidence
scoring. Options are a hosted API (e.g. Claude) or a local model via Ollama.

**Reasoning so far:** A hosted API is faster to get working and likely
higher-quality output out of the box. A local/open model is a stronger signal
for security-focused roles specifically — it shows I've thought about not
sending threat data to a third party, which matters more here than in a
generic app. Possible middle ground: prototype the triage prompts against a
hosted API first (faster iteration), then swap in a local model once the
prompts are stable, and document the comparison.

**Status:** Open. Decide before starting Phase 2, and document the actual
tradeoff (cost, latency, quality) once both have been tried.

---

## Traceability: never overwrite raw data

**Decision:** LLM-generated fields (`llm_summary`, `llm_classification`, etc.)
are always stored alongside the original `raw` payload — never replacing it.

**Context:** Came up when designing the schema in the README.

**Reasoning:** CTI work lives and dies on being able to trace a conclusion
back to its source. If the LLM misclassifies something, I need to be able to
see exactly what it was working from. This also just seemed like the right
default for any AI-assisted security tooling, not something specific to this
project.

**Status:** Settled. This is a constraint I'd keep even under time pressure.

---

## Prompt versioning: prompts live in version control

**Decision:** LLM triage prompts live in `processing/prompts/` as their own
files, not inlined as strings in application code.

**Context:** Phase 2 planning.

**Reasoning:** Prompt iteration is real engineering work on a project like
this — the difference between a useful classification and a hallucinated one
often comes down to prompt wording. Keeping them as separate, versioned files
means the commit history itself documents that iteration, which is a better
portfolio signal than prompts buried inline and silently edited.

**Status:** Settled.
