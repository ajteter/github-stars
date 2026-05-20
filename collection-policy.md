# Collection Policy

This policy guides whether a GitHub repository should be saved, ignored, or revisited later.

It is intentionally flexible. Use judgment.

## Default stance

Do not save everything. Save repositories that preserve useful future options.

A repo should usually be saved when it has a clear reason such as:

- solves a practical problem
- supports AI, agents, automation, infra, data, security, or developer workflows
- teaches a reusable technique
- has strong implementation quality
- provides a useful reference, dataset, protocol, or benchmark
- is likely to be needed in future projects

## Decision outcomes

### Save
Use when the repository has clear practical, strategic, or reference value.

Good reasons:

- immediately useful tool
- likely integration target
- strong docs and examples
- active maintenance plus relevant scope
- unique implementation pattern
- high-quality reference material

### Ignore
Use when the repository is low-signal or unlikely to be useful.

Common reasons:

- no README or unclear purpose
- abandoned and not uniquely valuable
- thin wrapper around a service
- obvious duplicate of better-known tools
- generated code dump
- hype-heavy but implementation-light
- irrelevant to the interest profile

### Revisit later
Use when the idea is relevant but current evidence is insufficient.

Common reasons:

- early project with interesting direction
- sparse docs but promising demo
- recently launched and may mature
- needs comparison with alternatives
- unclear licensing or operational model

### Save as reference only
Use when the repo is not necessarily a tool to adopt, but contains useful ideas.

Common reasons:

- architecture pattern
- benchmark methodology
- prompt collection
- educational explanation
- historical or ecosystem context
- useful examples despite weak maintenance

## Strong positive signals

- Clear README with examples
- Simple installation or demo path
- Recent commits or releases
- Issues and PRs show maintainership
- Used by credible projects or developers
- Solves a real pain point
- Good API or CLI design
- Small surface area with sharp execution
- Good tests, docs, and examples
- Self-hostable or locally inspectable

## Weak or negative signals

- Empty or marketing-only README
- No license for code intended to be reused
- Many unresolved critical issues
- Suspicious install instructions
- Requires broad credentials without explanation
- Closed-source backend dependency with little local value
- Duplicate of a mature tool without clear advantage
- Heavy dependencies for trivial functionality
- No evidence that the project works

## Category guidance

Choose the category based on the reason for saving, not merely the language or implementation.

Examples:

- A CLI for managing LLM prompts belongs in **Agents & Automation** or **DevTools & CLI**, depending on why it is useful.
- A dashboard for a local AI gateway may belong in **AI / LLM** if model operation is the main value, or **Infra / Self-Hosting** if deployment is the main value.
- A scraping library for social platforms belongs in **Data / API / Scraping**, even if written as a browser extension.

## Cross-cutting list guidance

Primary categories explain the main reason a repository is being saved. Cross-cutting lists capture independent traits that can apply across categories.

A repository may belong to both a primary category and a cross-cutting list. Adding a cross-cutting list should be **additive**, not a replacement for the existing category.

### Server-deployable

Add a repository to **Server-deployable** when the repo itself can be deployed as a long-running service, backend, API, worker, dashboard, or self-hosted application.

Strong inclusion signals:

- self-hosted or deployment instructions in the README
- Dockerfile, Docker Compose, container image, Kubernetes, Helm, systemd, or VPS deployment docs
- backend/server/API/daemon/worker runtime
- hosted dashboard, admin UI, gateway, proxy, monitor, storage, mail, file hosting, or similar service role
- Cloudflare Workers, serverless functions, or edge deployment when the repo provides a service
- explicit production, reverse proxy, database, auth, or persistence configuration

Usually exclude:

- pure libraries, SDKs, or code examples
- pure CLI utilities without a persistent service
- local-only desktop or browser-extension apps
- awesome lists, prompt packs, templates, documentation-only repos, and skill collections
- repos that merely have a Dockerfile for development but do not provide a deployable service

Borderline cases should be recorded as **Revisit** or reviewed manually. Do not broaden this list until it becomes another junk drawer with a nicer name.

## Handling duplicates

If two repositories solve the same problem:

1. Prefer the one with better docs, maintenance, and adoption.
2. Save both only if they represent meaningfully different approaches.
3. If one is a reference implementation and the other is production-ready, saving both can be justified.
4. Avoid saving many clones of the same idea unless surveying the ecosystem.

## Handling archived or inactive repos

Archived or inactive repos can still be saved if they provide:

- canonical reference value
- rare implementation detail
- educational clarity
- stable small utility
- historically important design

Otherwise, prefer active alternatives.

## Privacy and safety

Do not commit account-specific review artifacts. Keep private analysis local.

Public documents may mention broad categories and generic examples, but should not expose personal stars, private list names, repository node IDs, or automation logs.
