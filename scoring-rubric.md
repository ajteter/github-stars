# Scoring Rubric

Use this rubric when a repository is ambiguous. It is not meant to replace judgment.

Score each dimension from 0 to 3.

| Score | Meaning |
| --- | --- |
| 0 | Not present or actively negative |
| 1 | Weak signal |
| 2 | Good signal |
| 3 | Strong signal |

## Dimensions

### 1. Relevance
How well does the repo match the interest profile?

- 0: unrelated
- 1: loosely adjacent
- 2: clearly relevant
- 3: directly aligned with core interests

### 2. Practical utility
Can this solve a real problem or save time?

- 0: no obvious use
- 1: niche or speculative use
- 2: useful in plausible workflows
- 3: immediately useful or high-leverage

### 3. Idea density
Does it contain patterns, architectures, methods, or examples worth studying?

- 0: no reusable idea
- 1: one minor idea
- 2: multiple useful ideas
- 3: unusually rich reference value

### 4. Execution quality
Is the repo implemented and presented well?

- 0: broken, unclear, or suspicious
- 1: rough but understandable
- 2: solid docs/code/examples
- 3: excellent implementation and ergonomics

### 5. Maintenance / durability
Is it likely to remain usable or valuable?

- 0: abandoned with no reference value
- 1: inactive but maybe usable
- 2: maintained or stable
- 3: active, adopted, and durable

### 6. Distinctiveness
Does it add something not already covered by better-known tools?

- 0: redundant clone
- 1: minor variation
- 2: meaningfully different approach
- 3: unique or best-in-class

### Optional deployment dimension
Use this only when deciding cross-cutting list membership, especially **Server-deployable**.

Score deployment fit from 0 to 3:

- 0: no service/deployment relevance, or only a library/example
- 1: can technically run on a server, but no clear long-running service role
- 2: clear deployable service/backend/API/worker/dashboard with docs or config
- 3: strong self-hosting story: Docker/Compose/Kubernetes/systemd/VPS/serverless docs, persistence, auth, reverse proxy, or production guidance

A repo should usually be added to **Server-deployable** only at deployment fit 2 or 3. A Dockerfile alone is not enough when the repo is fundamentally a library, CLI, template, or example.

## Interpreting totals

| Total | Suggested action |
| --- | --- |
| 0-5 | Ignore |
| 6-9 | Usually ignore, unless one dimension is exceptionally important |
| 10-13 | Revisit later or save as reference |
| 14-18 | Save |

## Overrides

### Save despite low score
Save a repo with a low total if it has one rare high-value trait:

- canonical implementation
- rare dataset or protocol reference
- excellent educational explanation
- directly needed for a current project
- unique security or debugging utility

### Ignore despite high score
Ignore a repo with a high total if:

- it has unacceptable privacy/security risk
- licensing prevents intended use
- it depends on a dead closed service
- it duplicates an already saved better option
- it is outside the desired collection scope

## Minimal rationale format

For non-obvious decisions, record:

```text
Decision: Save / Ignore / Revisit / Reference
Category: <broad category>
Reason: <one-sentence explanation>
Signals: <2-4 short bullets>
Concern: <optional caveat>
```

Example:

```text
Decision: Save as reference
Category: Agents & Automation
Reason: Useful implementation pattern for tool-calling orchestration, even if not production-ready.
Signals:
- Clear architecture notes
- Good examples
- Relevant to agent workflow design
Concern: Maintenance activity is low
```
