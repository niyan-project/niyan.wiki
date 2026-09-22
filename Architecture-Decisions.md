# Architecture Decision Records

Architecture decision records (ADRs) capture consequential choices, their context, and their tradeoffs. They complement the specifications: an ADR explains why; a specification defines observable behavior.

## Status

- **Proposed**: drafted for review and not yet binding.
- **Accepted**: approved and expected to guide implementation.
- **Deprecated**: still present but discouraged.
- **Superseded**: replaced by a later ADR, which must be linked.

## Index

- [ADR 0001: Use a modular monorepo](https://github.com/niyan-project/niyan/wiki/ADR-0001-Modular-Monorepo) — Accepted
- [ADR 0002: Model datasets as Git repositories](https://github.com/niyan-project/niyan/wiki/ADR-0002-Git-Native-Datasets) — Accepted
- [ADR 0003: Use Git LFS with an S3-compatible data plane](https://github.com/niyan-project/niyan/wiki/ADR-0003-Git-LFS-S3-Data-Plane) — Accepted
- [ADR 0004: Use the dataset as the read-authorization boundary](https://github.com/niyan-project/niyan/wiki/ADR-0004-Dataset-Access-Boundary) — Accepted
- [ADR 0005: Transfer large objects directly rather than through Django](https://github.com/niyan-project/niyan/wiki/ADR-0005-Direct-Object-Transfers) — Accepted
- [ADR 0006: Store bare repositories on a persistent filesystem and serve them with Git](https://github.com/niyan-project/niyan/wiki/ADR-0006-Git-Repository-Hosting) — Accepted
- [ADR 0007: Use one S3-compatible bucket with dataset-scoped keys](https://github.com/niyan-project/niyan/wiki/ADR-0007-Shared-S3-Bucket) — Accepted
- [ADR 0008: Use Python 3.13 and Django 5.2 LTS](https://github.com/niyan-project/niyan/wiki/ADR-0008-Backend-Baseline) — Accepted
- [ADR 0009: Distribute the CLI and filesystem client as one Python package](https://github.com/niyan-project/niyan/wiki/ADR-0009-Unified-Python-Client) — Accepted
- [ADR 0010: Deploy the Nuxt web application as a static SPA](https://github.com/niyan-project/niyan/wiki/ADR-0010-Static-Nuxt-SPA) — Accepted
- [ADR 0011: Support standard Git and Git LFS workflows](https://github.com/niyan-project/niyan/wiki/ADR-0011-Standard-Git-Workflows) — Accepted
- [ADR 0012: Ship one self-contained single-node Compose deployment](https://github.com/niyan-project/niyan/wiki/ADR-0012-Self-Contained-Compose) — Accepted

## Creating an ADR

Copy this shape into the next zero-padded file:

```markdown
# ADR NNNN: Decision title

- **Status:** Proposed
- **Date:** YYYY-MM-DD

## Context

What forces and constraints require a decision?

## Decision

What are we choosing?

## Consequences

What becomes easier, harder, or deliberately deferred?
```

Do not rewrite an accepted ADR to conceal a changed decision. Supersede it with a new record.
