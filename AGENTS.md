# AGENTS.md

## Purpose
This repository contains flexible, research-assistant-style guidance for deciding whether to save GitHub repositories discovered from feeds, links, recommendations, or manual review.

The goal is not to maximize collection volume. The goal is to preserve high-signal repositories that are likely to be practically useful, strategically relevant, or structurally aligned with the user's technical interests.

## Repository Scope
This repo is documentation-first. It is intended to hold:

- interest/profile documents
- collection policy and heuristics
- scoring rubrics
- prompt-ready instructions for automation agents
- optional future helper scripts that do not contain personal secrets

Do not commit:

- raw personal GitHub stars exports
- list IDs, repository node IDs, or account identifiers
- private browsing or recommendation histories
- tokens, cookies, or `.env` files
- generated logs containing account-specific traces

## Working Style
When updating this repository:

1. Prefer preserving generalizable logic over account-specific detail.
2. Keep documents useful for both humans and automation agents.
3. Favor practical heuristics over theoretical completeness.
4. Avoid hardcoding private usernames, internal IDs, or personal list names.
5. When adding examples, prefer public, generic examples unless the user explicitly wants personal examples included.
6. When collection rules, category definitions, list semantics, scoring criteria, or automation behavior change, update all related documentation in the same change. At minimum, check `README.md`, `README.zh-CN.md`, `collection-policy.md`, `scoring-rubric.md`, and `automation-prompt.md` for consistency.
7. Treat cross-cutting lists as additive dimensions. Adding a repo to a dimensional list such as `Server-deployable` should not replace its primary category membership.

## Content Design Principles

### 1. Flexible over rigid
This repository uses a research-assistant style, not a hard enforcement style. Documents should guide judgment, not turn the system into a brittle rules engine.

### 2. Explainability matters
A future agent should be able to answer not only:
- should this repo be saved?

but also:
- why was it saved?
- why was it ignored?
- why did it go into this category?

### 3. Prefer layered guidance
Use these layers:
- profile: who the user seems to be interested in becoming / supporting
- policy: what kinds of repos should generally be collected
- rubric: how to score and compare uncertain candidates
- prompt: compact instructions for recurring automation tasks

### 4. Public-safe by default
Anything committed here should be safe to publish in a public repository.

## If future automation is added
If scripts or workflows are added later:

- keep inputs and outputs privacy-aware
- allow dry-run mode
- emit compact summaries instead of raw data dumps
- separate private local cache from public repository artifacts
- default to reviewable markdown/JSON summaries instead of opaque state
