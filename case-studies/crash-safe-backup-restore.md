# Case study: Crash-consistent backup and restore

**Focus:** durability, multi-resource consistency, interruption recovery, failure-oriented testing.

[Project overview](../README.md) · [Persistence and concurrency](../architecture/persistence-and-concurrency.md)

## Problem

Continuum's personal data is spread across independently owned stores. A backup may include characters, settings, statistics, timeline, notes, habits, reader, player, synth and mod projects. Some domains are composite: a reader backup can include database state and referenced assets, while timeline data can span multiple epochs.

Replacing all of these resources cannot be implemented as one ordinary SQL transaction. A process could stop after replacing one authority but before replacing another, or after durable publication but before acknowledging completion. Treating every file found at startup as current would risk silent inconsistency.

## Decision

A domain-neutral coordinator tracks durable operation identity, approved paths, pins and receipts. Backup repository policy, verification and retention are separate responsibilities. Each domain supplies its own capture, staged validation, mutation and reopen evidence. This preserves domain semantics while giving the operation a recoverable global lifecycle.

Backup captures a current-visible cut from selected owners, stages immutable domain artifacts and publishes a verified repository generation. It does not expose a successful generation solely because a directory exists. A shared backup repository is also distinct from a portable transfer format; these solve different problems and have separate admission contracts.

Restore is deliberately stricter than a file copy. It requires validated incoming artifacts, acknowledged quiescence, independently verified rollback inventory and a durable identity for the operation before destructive publication. The runtime set travels with the accepted operation; publication and thread joins occur off-frame.

```mermaid
flowchart TD
    A[Bind source and destination identities] --> B[Validate staged incoming data]
    B --> C[Capture rollback evidence and acknowledge quiescence]
    C --> D{Irreversible admission valid?}
    D -->|No| E[Refuse without destructive replacement]
    D -->|Yes| F[Publish through domain owners]
    F --> G[Reopen and verify fresh generations and operation markers]
    G --> H[Record terminal success]
    F -.->|Interruption| I["Startup reconciliation"]
    G -.->|Interruption| I
    I --> J{Exact evidence establishes outcome?}
    J -->|Consistent completed outcome| K[Record or preserve verified outcome]
    J -->|Partial publication with valid rollback| L[Normalize through verified rollback]
    J -->|Missing or contradictory evidence| M[Fail closed; preserve evidence]
    L --> K
```

The diagram abstracts a multi-stage protocol. Rollback capture and owner barriers have domain-specific ordering; the critical invariant is that all required rollback and quiescence evidence exists before irreversible admission.

## Why not restore by overwriting files?

A simple file-copy approach has fewer components, but cannot distinguish a fresh successful publication from a partial operation, stale file or lost acknowledgement. A global database would simplify some atomicity questions but would force unrelated domains and native-file authorities into a common storage model. The selected protocol accepts coordination complexity in exchange for preserving owner semantics and making crash outcomes explicit.

Generation identity alone is insufficient: each fresh owner must prove the expected restore or rollback operation and source manifest, and successfully reopen. Recovery retains the original immutable evidence even when a fresh rollback generation must be published. Unknown or contradictory states are refused rather than guessed.

## Verification strategy

The current ten-domain qualification design contains **81 mandatory native scenarios: 50 controls and 31 fault scenarios**. The harness exercises production capture, restore, publication and reconciliation seams. It checks exact scenario inventory, verifies report identities, and runs interruption and reopen tests using disposable profiles.

Representative scenarios include:

- Backup creation, verification and selected-domain restore, including composite members.
- Missing referenced assets, stale confirmation or generation, and source/rollback evidence mismatch.
- Process interruption at durable publication boundaries, before terminal receipt, and after publication but before acknowledgement.
- Cold-process reconciliation, verified rollback normalization and repeated-startup idempotence.
- Preservation of unrelated domain state in selective restore.

The current matrix inventory is a statement of required coverage, **not an assertion that all 81 rows passed on the December 2026 checkpoint**. Historical smaller matrices and scoped repairs cannot qualify a newer full matrix. A fault-injection result also does not replace physical power-loss testing, all-filesystem testing or human UI acceptance.

## Engineering takeaway

Crash safety comes from an explicit operation protocol and verification of invariants across recovery boundaries, not merely from choosing SQLite or calling an operation transactional. The design increases the amount of coordination state; the corresponding benefit is that success, safe rollback and unresolved evidence have distinct meanings. The system must be able to refuse an operation without destroying the very evidence required for diagnosis.
