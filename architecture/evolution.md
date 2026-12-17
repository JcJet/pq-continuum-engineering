# Architecture evolution

[Project overview](../README.md) · [Current system overview](system-overview.md) · [Architecture governance](../engineering/architecture-governance.md)

The current architecture was not designed in one pass. Continuum began as a reimplementation of the original Progress Quest and grew into a long-running desktop workspace. Each major transition addressed a different source of complexity. The sequence below is a selected engineering history, not a complete feature or commit chronology.

| Stage | Problem that motivated change | Design response |
| --- | --- | --- |
| Original reimplementation | Preserve game semantics across a language and runtime change | Separate deterministic gameplay, state and event ordering from the desktop application |
| Growing desktop workspace | Media, productivity and overlay features accumulated distinct state and effects | Staged domain/module separation, shared audio runtime and explicit action/effect boundaries |
| Long-horizon analysis | File-per-segment storage and growing query costs | SQLite chunks, indexed navigation, retained Timeline runtime and workload-based publication policy |
| Local-first scale | Eager catalog and payload loading; independent data lifecycles | Domain-owned storage, indexed bounded working sets and explicit mutation/acknowledgement |
| Reliability and lifecycle | Cross-domain updates and interrupted destructive operations | Domain-specific capture and replacement, durable coordination, verified rollback and startup reconciliation |
| Convergence | Locally useful additions left repeated command paths, state mirrors and invalidation rules | Remove redundant accepted ownership, validate asynchronous completions and prevent old paths from returning |
| Unified authoring | Reader and Player had separate ways to save references to personal materials | One notebook authority with typed media locations, independent playback and consistent views |

The stages overlap: new product features and qualification continued throughout.

## The first substantial refactoring program

As the application expanded, a staged Phase 0–10 program established verification guardrails before the higher-risk changes. Synth, Player and the overlay/window subsystem were separated first. An explicit audio runtime and action/effect seams then moved effect execution behind identifiable owners. The deterministic engine gained focused rule modules and typed events; reusable media, voice and productivity responsibilities were extracted from the desktop shell.

This order mattered. Separating ownership and effects before further crate extraction made the intended boundary clearer than splitting a large module only to reduce its size. Later changes refined these boundaries rather than freezing every early abstraction.

## From storage structures to operational contracts

The [Timeline storage investigation](../case-studies/timeline-storage-engineering.md) illustrates the transition from a representation that worked at small scale to one selected by measurement. Its retained runtime was subsequently separated from the UI; deterministic computation remained in the core. The work did not require a separate service deployment.

The [SQLite working-set case](../case-studies/scalable-sqlite-storage.md) describes the next kind of separation: catalogs and payloads have different access patterns, and routine UI demand need not materialize every stored record. The [backup and recovery protocol](../case-studies/crash-safe-backup-restore.md) then addresses a consequence of independent stores: coordinated operations need explicit admission, durability and failure classification instead of pretending that separate resources share a single transaction.

## From modularity to convergence

A system can have good module boundaries and still accumulate duplicate state ownership. Later targeted audits examined repeated work, compatibility remnants, duplicated command/effect paths and incomplete refactoring. The [Synth convergence case](../case-studies/asynchronous-state-convergence.md) is representative: the important change was to remove a redundant accepted-state owner, not to hide its work behind another cache. A bounded transient result was retained only where real demand required it.

The [Unified Notebooks case](../case-studies/unified-multimedia-notebooks.md) illustrates a related product-level change: previously separate authoring models were replaced with one persistent notebook owner, without merging playback and reading runtimes. Later measurements guided which optimization work to defer.

Across these stages the same rule emerged: a boundary earns its place by expressing a distinct responsibility, lifecycle or invariant. Shared infrastructure is useful when it removes genuinely shared complexity; it is not a goal in itself. [Architecture governance](../engineering/architecture-governance.md) describes how this is maintained in ongoing development.

## Scope

The earliest stages are supported by the retained historical refactoring roadmap and research records. Later changes are also represented in the adopted Git history and current focused architecture documents. This is a curated retrospective, not a complete reconstruction of every early revision. Case-study measurements belong to their original workloads and revisions. The [current system overview](system-overview.md) describes the December 2026 architecture; the [development workflow](../engineering/development-workflow.md) describes how changes are scoped and accepted.
