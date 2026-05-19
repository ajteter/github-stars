# GitHub Stars Research Assistant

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

## Privacy note

This repository is intended to be safe for public release. Do not add personal GitHub exports, private list names, internal GitHub IDs, or account-specific automation logs.
