# Progress Quest: Continuum — Engineering Portfolio

**A local-first desktop product combining deterministic game simulation, personal productivity, reading and audio tools. Built with Rust.**

Progress Quest: Continuum is an independent, Linux-first, cross-platform reimplementation of the original Progress Quest. The product extends the idle RPG with a companion workspace for notes, habits, reading, time management, audio playback and music creation. The engineering challenge is to support these independent activities in one long-running application without compromising responsiveness or the integrity of personal data.

This repository is a technical companion to the product. It presents selected architecture decisions, measured engineering results and development practices; it is not the application source repository.

## Product preview

[![Continuum desktop workspace with audio player, habits, timers, statistics and time controls](assets/screenshots/productivity-workspace.webp)](assets/README.md)

[**View the product gallery**](assets/README.md) — six actual screenshots, including the classic RPG, Timeline Analyzer, music editor, physical instrument and Reader.

**Steam page:** link to be added · **Product video:** link to be added

## Engineering highlights

- **Deterministic domain logic:** gameplay rules and causal event ordering are separated from presentation and platform integration.
- **Local-first data ownership:** independently owned SQLite and file-backed authorities; durable multi-domain backup and recovery without a global database abstraction.
- **Bounded execution:** paginated catalogs, lazy payload reads, bounded queues and working sets instead of arbitrary content quotas. Long-horizon timeline storage and physical audio scheduling are evaluated against their own workloads.
- **Responsive interaction:** typed commands, retained workers and immutable UI projections; asynchronous results are qualified before adoption.
- **Evidence-based change:** architecture guardrails, native qualification, explicit human acceptance and results tied to tested revisions.

## Architecture at a glance

```mermaid
flowchart TD
    UI["Desktop UI · egui / eframe"]
    APP["Application composition and lifecycle"]
    subgraph OWNERS["Domain and runtime owners"]
        SIM["Gameplay, simulation and timeline"]
        DATA["Productivity, reader and authored content"]
        MEDIA["Media and audio"]
    end
    COORD["Backup, restore and storage coordination"]
    SIMDB[("Simulation / timeline data")]
    DATADB[("Productivity / reader data")]
    MEDIADB[("Media / music data")]
    UI -->|Typed intents| APP
    APP -->|Prepared projections| UI
    APP --> SIM
    APP --> DATA
    APP --> MEDIA
    APP --> COORD
    COORD -.->|Coordinate owner-native operations| OWNERS
    SIM --> SIMDB
    DATA --> DATADB
    MEDIA --> MEDIADB
```

This diagram describes logical responsibilities, not the exact Cargo dependency graph or a database inventory. Separate stores are owned by their domains; cross-domain operations coordinate owners rather than bypassing them. See the [system overview](architecture/system-overview.md), [persistence and concurrency model](architecture/persistence-and-concurrency.md) and [architecture evolution](architecture/evolution.md).

## Engineering at a glance

| Area | Measured result or qualification scope |
| --- | --- |
| [Long-horizon storage](case-studies/timeline-storage-engineering.md) | 842,200 segments in a 100-synthetic-year storage fixture; 5 filesystem objects |
| [Write amplification](case-studies/timeline-storage-engineering.md) | 20.45% fewer physical bytes written in a separate controlled research comparison |
| [Local-first scalability](case-studies/scalable-sqlite-storage.md) | 262,145 notes in one fixture; 1 GiB of authored content in a separate fixture |
| [Recovery design](case-studies/crash-safe-backup-restore.md) | 10 independently owned domains; 81 mandatory scenarios (50 control, 31 fault). Matrix scope, not a claim of a full current pass |
| [Idle-path efficiency](case-studies/asynchronous-state-convergence.md) | 19,000 → 0 allocations per 1,000 ticks in the targeted Synth comparison |
| [Scientific computing](case-studies/physical-sound-modeling.md) | 96 directed cases and 576 native robustness observations; bounded product acceptance, not full physical qualification |

These results refer to distinct historical fixtures, scopes and tested revisions. They are not whole-application performance claims or current measurements on every platform.

## Selected case studies

For a quick technical review, start with the Timeline storage, backup/recovery and legacy reimplementation cases. The others cover complementary engineering concerns.

| Case study | Evidence and design focus |
| --- | --- |
| [Timeline storage engineering](case-studies/timeline-storage-engineering.md) | Comparing three storage models, query plans, chunk sizing and durable write policy |
| [Crash-consistent backup and restore](case-studies/crash-safe-backup-restore.md) | Recoverable multi-resource publication, rollback and fault injection |
| [Deterministic legacy reimplementation](case-studies/deterministic-legacy-reimplementation.md) | Causal gameplay parity, exact native replay, honest reconstruction of Classic save history |
| [Scaling local-first SQLite storage](case-studies/scalable-sqlite-storage.md) | Bounded queries, independent metadata writes and strict cold reopen |
| [Audio worker scheduling](case-studies/audio-worker-scheduling.md) | Measured comparison of dedicated, fixed-lane and hybrid workers; rejection of a more complex scheduling policy |
| [Asynchronous state convergence](case-studies/asynchronous-state-convergence.md) | Removing redundant accepted state; a latency regression caught before acceptance |
| [Physical sound modeling](case-studies/physical-sound-modeling.md) | Published model equations, numerical reductions, musical calibration and a practical stop rule |

The cases span early architecture and research through the current development checkpoint. Each describes constraints, trade-offs, verification and remaining limitations.

## Engineering process

As an independent software developer, I am responsible for product design, system architecture, implementation, technical decisions, performance work, testing and acceptance. The development process emphasizes explicit ownership, focused changes, source-controlled technical knowledge and evidence-based decisions.

| Engineering practice | What it addresses |
| --- | --- |
| [Development workflow](engineering/development-workflow.md) | Requirements, scoped changes, review and acceptance |
| [Architecture governance](engineering/architecture-governance.md) | Architectural drift, enforceable invariants and audit-driven convergence |
| [Repository knowledge management](engineering/knowledge-management.md) | Canonical technical knowledge and focused subsystem documentation |
| [Testing and validation](engineering/testing-and-validation.md) | Native tests, qualification, benchmark integrity and human acceptance |

## Technology

Rust (Cargo workspace, pinned toolchain), egui/eframe, SQLite through rusqlite, native audio/media components and Python verification tooling. Linux is the primary native validation platform; Windows qualification is tracked independently.

## Scope and attribution

This portfolio describes the architecture at an internally validated December 2026 development checkpoint. Case-study measurements retain their original scope and tested revision. The product is in pre-release development at the time of this snapshot; no user adoption, sales or release status is implied by the engineering evidence.

The original Progress Quest v6.4 and its content are credited to Eric Fredricksen and distributed under the MIT license. Continuum is an independent reimplementation. This documentation repository does not distribute the product source, internal history, user profile files or build artifacts. See the [documentation license](LICENSE); its scope does not include product source or screenshot assets.
