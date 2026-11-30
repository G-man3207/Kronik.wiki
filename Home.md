# Kronik wiki

Guides and project documents for the code on `main` (`0.7.0-dev`). The
latest release is
[v0.6.0](https://github.com/G-man3207/Kronik/releases/tag/v0.6.0). Kronik is
pre-alpha and not ready for production.

The [repository](https://github.com/G-man3207/Kronik) keeps the documents
that have to stay with a commit: the reference, the generated glossary and
error catalog, the operations and security guides, measurements, design
notes and ADRs. This wiki holds the guides and the project record.

## Start

- [Introduction](Introduction) — what Kronik is, and the milestone list.
- [Quickstart](Quickstart) — from an empty machine to a verified deploy.
- [Installing](Installing) — release contents, trust and SDK toolchains.
- [Architecture](Architecture) — processes, crates, files on disk and log records.

## Guides

- [Writing actors](Writing-actors)
- [WebSocket and SSE connections](Connections)
- [Privacy mode](Privacy)
- [GitHub Action](GitHub-Action)
- [Compatibility and deprecation](Compatibility)
- [Agent guide](Agent-guide) — the text the binary embeds
- [Operating Kronik](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md) — versioned with the code, because tests check it
- [Security model](https://github.com/G-man3207/Kronik/blob/main/docs/guides/security.md) — same reason

## Runbooks

- [Backup](Backup)
- [Restore](Restore)
- [Upgrade](Upgrade)
- [Node loss](Node-loss)
- [Leaked secret](Leaked-secret)

## Reference, in the repository

- [Concepts](https://github.com/G-man3207/Kronik/blob/main/docs/concepts/glossary.md) — generated from `kronik explain`
- [CLI](https://github.com/G-man3207/Kronik/blob/main/docs/reference/cli.md)
- [WIT](https://github.com/G-man3207/Kronik/blob/main/docs/reference/wit.md)
- [Error codes](https://github.com/G-man3207/Kronik/blob/main/docs/errors.md)
- [Performance measurements](https://github.com/G-man3207/Kronik/blob/main/docs/perf.md)
- [Design notes](https://github.com/G-man3207/Kronik/tree/main/docs/design)
- [ADRs](https://github.com/G-man3207/Kronik/tree/main/docs/adr)

## Project

- [Project status](Project-status) — releases, milestone state, open questions.
- [Build brief](Build-Brief) — scope, invariants and milestones. The
  [Swedish original](Build-Brief-Original-Swedish) wins if the two disagree.
- [Compliance audit](Compliance-audit) — each acceptance criterion mapped to the tree, as of `v0.6.0`.
- [Performance evidence](Performance-evidence) — hardware, method and recorded results.
- [M0 spikes](Spikes) — the five original research spikes.
