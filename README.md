# GitHub Stars Research Assistant

[中文版 README](./README.zh-CN.md)

A public-safe, documentation-first guide for deciding which GitHub repositories are worth saving, organizing, or revisiting.

This repository is intentionally **not** a dump of personal stars. It contains reusable judgment rules for a research-assistant-style workflow.

## What this is

This repo helps an automation agent or human reviewer answer:

- Is this repository worth saving?
- Why is it interesting?
- Which broad category does it belong to?
- Should it be starred, ignored, watched, or revisited later?
- What signal made the decision defensible?

The preferred operating style is **flexible research assistant**, not rigid classifier. The documents provide judgment scaffolding while leaving room for taste, context, and strategic exploration.

## What this is not

This repo should not contain:

- raw GitHub star exports
- private GitHub list IDs or repository node IDs
- personal account identifiers
- token-bearing scripts or `.env` files
- recommendation history or browsing traces
- generated logs from private automation runs

If future automation is added, keep private data in local ignored caches and only commit generalized rules or sanitized summaries.

## Documents

| File | Purpose |
| --- | --- |
| [`AGENTS.md`](./AGENTS.md) | Instructions for agents working in this repository |
| [`profile.md`](./profile.md) | High-level interest profile and taste model |
| [`collection-policy.md`](./collection-policy.md) | Flexible rules for deciding what to save or skip |
| [`scoring-rubric.md`](./scoring-rubric.md) | Lightweight scoring framework for ambiguous repositories |
| [`automation-prompt.md`](./automation-prompt.md) | Prompt-ready instructions for recurring review agents |

## Core philosophy

Good GitHub curation is not about hoarding. It is about preserving tools, references, and ideas that are likely to become useful later.

A repository is usually worth saving when it has at least one of these properties:

1. **Practical utility** — solves a real problem or automates annoying work.
2. **Strategic relevance** — aligns with AI agents, developer tooling, infra, data, security, or self-hosting interests.
3. **Idea density** — contains patterns, architectures, prompts, datasets, or workflows worth studying.
4. **Execution quality** — readable implementation, strong docs, active maintenance, or unusually sharp design.
5. **Future option value** — not needed today, but likely to matter when building or researching later.

## Suggested workflow

When reviewing a candidate repository:

1. Read the repo name, description, README, topics, activity, and examples.
2. Identify the strongest reason to save it.
3. Check whether it overlaps with already-known tools.
4. Decide one of:
   - save
   - ignore
   - revisit later
   - save only as reference
5. Record a short rationale if the decision is non-obvious.

## Category model

Use broad categories rather than brittle labels:

- AI / LLM
- Agents & Automation
- DevTools & CLI
- Infra / Networking / Self-Hosting
- Frontend / UI / Design
- Data / API / Scraping
- Security / Privacy
- Research / Learning / Awesome
- Finance / Markets / Analysis
- Miscellaneous useful references

These categories are intentionally flexible. A repo may belong to multiple categories; choose the one that best explains why it is being saved.

## Cross-cutting lists

Some lists should behave as dimensions rather than primary categories. A repository may belong to one primary category and one or more cross-cutting lists.

### Server-deployable

Use **Server-deployable** for repositories that can reasonably be deployed as a long-running server, backend, hosted API, worker, dashboard, or self-hosted service.

Good signals include:

- explicit self-hosting or deployment instructions
- Docker / Compose / container images
- Kubernetes / Helm / systemd / VPS-oriented docs
- server, backend, API, daemon, worker, or dashboard runtime
- Cloudflare Workers or other serverless deployment paths
- reverse proxy, storage, database, auth, or monitoring integration

Do **not** add a repo only because it can technically run inside a container. Libraries, pure CLIs, local desktop apps, templates, awesome lists, prompt packs, and documentation-only repos should not be tagged unless the repo itself provides a deployable service.

Examples of appropriate use:

- a self-hosted dashboard that also belongs in Infra / Self-Hosting
- an AI gateway that also belongs in AI / LLM
- an API proxy that also belongs in DevTools & CLI or Data / API / Scraping
- a Cloudflare Worker service that also belongs in Infra / Self-Hosting

## Privacy note

This repository is intended to be safe for public release. Do not add personal GitHub exports, private list names, internal GitHub IDs, or account-specific automation logs.
