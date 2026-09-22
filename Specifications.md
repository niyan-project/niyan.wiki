# Niyān Specifications

The specifications describe what Niyān is intended to do. They live outside `AGENTS.md` so that product and protocol detail can evolve without turning the always-loaded agent instructions into a large design document.

## Status

Every specification starts with one of these states:

- **Draft**: under discussion; implementation must not assume it is final.
- **Accepted**: approved as the intended behavior.
- **Superseded**: retained for history and linked to its replacement.

Architecture decision records use corresponding `Proposed`, `Accepted`, `Deprecated`, and `Superseded` states.

## Current Documents

- [System overview](https://github.com/niyan-project/niyan/wiki/System-Overview) — the initial product boundary, system model, workflows, and open questions.
- [Authentication](https://github.com/niyan-project/niyan/wiki/Authentication) — browser sessions, CLI login, access tokens, scopes, and credential handling.
- [Authorization](https://github.com/niyan-project/niyan/wiki/Authorization) — namespace roles, dataset grants, permission inheritance, and the shared policy boundary.
- [Repository access](https://github.com/niyan-project/niyan/wiki/Repository-Access) — read-only Git-over-HTTPS transport and repository browsing APIs.
- [Git write transport and ref-update policy](https://github.com/niyan-project/niyan/wiki/Git-Write-Transport) — authenticated receive-pack, initial branch and tag rules, concurrency, hooks, and LFS publication checks.
- [Git LFS and object-storage protocol](https://github.com/niyan-project/niyan/wiki/Git-LFS-and-Object-Storage) — large-object identity, direct and multipart transfers, verification, retries, and failed-push cleanup.
- [CLI Git LFS tracking policy](https://github.com/niyan-project/niyan/wiki/CLI-Git-LFS-Tracking-Policy) — deterministic binary and size classification, attribute precedence, overrides, and directory traversal.
- [CLI](https://github.com/niyan-project/niyan/wiki/CLI) — the command surface and behavior of the `niyan` console entry point.
- [Namespaces and datasets](https://github.com/niyan-project/niyan/wiki/Namespaces-and-Datasets) — stable identity, human-facing paths, and dataset repository creation.
- [Python filesystem client](https://github.com/niyan-project/niyan/wiki/Python-Filesystem-Client) — the unified package's read-only `fsspec` surface for streaming and downloads.
- [Web application](https://github.com/niyan-project/niyan/wiki/Web-Application) — the Nuxt SPA, same-origin deployment, visual system, browser workflows, and Phase 3 acceptance boundary.
- [Protected refs](https://github.com/niyan-project/niyan/wiki/Protected-Refs) — optional dataset branch and tag mutation restrictions layered over baseline Git write policy.
- [Browser uploads and commits](https://github.com/niyan-project/niyan/wiki/Browser-Uploads-and-Commits) — draft staging, direct LFS transfer, and conflict-safe Git commit publication from the web application.
- [Audit events](https://github.com/niyan-project/niyan/wiki/Audit-Events) — durable, append-only security and collaboration history with scoped visibility.

The system overview, authentication, authorization, namespace and dataset lifecycle, repository-read contract, Git write policy, Git LFS protocol, Git LFS tracking policy, CLI, Python filesystem client, web application, protected-ref, browser-commit, and audit-event specifications are accepted.

As the design becomes concrete, split the overview into focused specifications for the remaining storage lifecycle, REST API, viewer plugins, and deployment behavior. Do not create those documents merely to fill out a directory; create each when it has enough substance to review.

## Writing a Specification

A specification should state:

1. Its status and intended audience.
2. The problem and goals.
3. Normative behavior, using **must**, **should**, and **may** deliberately.
4. Failure behavior and security boundaries.
5. Compatibility or migration constraints.
6. Explicit non-goals and unresolved questions.

Keep rationale brief and link to the ADR that records a significant architectural tradeoff. Specifications define behavior; ADRs explain why a durable choice was made.
