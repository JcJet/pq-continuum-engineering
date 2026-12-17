# System overview

[Project overview](../README.md) · [Persistence and concurrency](persistence-and-concurrency.md)

## Context and design drivers

Continuum is an application that may remain open for long periods while several independently useful tools coexist. A game simulation advances in the background; a user may simultaneously read a document, edit a note, play audio or work on music. These workloads have different latency, durability and memory requirements. The system needs explicit boundaries without introducing distributed deployment or network dependencies into local workflows.

The architecture prioritizes deterministic game behavior, responsive interaction, preservation of authored data, and the ability to reason about failures. Rust provides strong typing and ownership tools, but those alone do not define the lifecycle or data ownership of an application.

## Logical subsystem ownership

| Area | Responsibility | Boundary |
| --- | --- | --- |
| Gameplay | Rules, causal event ordering, portable character semantics, deterministic computation | Independent of UI and platform services |
| Simulation and timeline | Resident character engines, historical reconstruction and timeline analysis/storage | One mutable engine per resident character; UI does not own it |
| Productivity and Reader | Notes, habits, library, reading progress and unified multimedia notebooks | Domain-specific data and persistence contracts |
| Player and Synth | Media catalogs, playback, independent notebook audition, authored music and audio processing | Device policy at the application boundary; retained work and bounded data flow |
| Desktop shell | Composition, windows, input, dialogs, UI-local state and platform integration | Commands enter domain/application owners; projections return to UI |
| Storage services | Backup repository, durable multi-step coordination, migration and portable transfer | Shared operation mechanics; authority mutation remains with domain owners |
| Optional platform services | Steam integration and account-qualified operations | Platform SDK is not the authority for local saves |

These are logical areas: some are independent workspace crates, others are focused owners in application composition. The dependency direction is toward neutral or domain layers. The shell can compose these owners; deterministic domain crates do not depend on the desktop shell.

## Interaction model

```mermaid
sequenceDiagram
    participant UI as Desktop UI
    participant Owner as Application or domain owner
    participant Worker as Retained worker
    participant Store as Domain authority
    UI->>Owner: Typed intent (target identity)
    Owner->>Owner: Validate and admit work
    Owner->>Worker: Qualified request
    Worker->>Store: Read or mutate
    Store-->>Worker: Result / durable outcome
    Worker-->>Owner: Result with request identity
    Owner->>Owner: Check current identity and revision
    alt Completion still matches active demand
        Owner->>Owner: Adopt accepted state
        Owner-->>UI: Prepared immutable projection
    else Superseded or stale completion
        Owner->>Owner: Retire result or qualify retry
    end
```

A synchronous computation may remain in its owner when its work is appropriate for the calling path. The diagram is the typical asynchronous effect flow, not a mandatory transport for every action. Filesystem work, blocking database work, process execution, heavy computation and joins do not belong in paint or snapshot creation.

An asynchronous completion is not automatically permission to update the visible state. It must still match the active owner, semantic request, revision or other relevant identity. This matters when a user changes selection, a store is replaced, a write changes the revision, or the application closes while a read is running.

## Design trade-offs

**Separate authorities rather than one application-wide persistence model.** Notes, reader metadata, characters and music have different identities, mutations and recovery semantics. Independent ownership helps isolate changes, at the cost of explicit coordination during shared operations.

**Focused owners rather than a universal runtime framework.** Where queue handling, requests and lifecycle semantics match, shared mechanics can help. Where the semantics differ, forced generalization risks hiding important distinctions. The project keeps the contracts explicit and converges duplicated behavior when evidence justifies it.

**Prepared projections rather than direct UI access to mutable domain state.** This makes rendering and asynchronous lifecycles easier to reason about, but requires precise invalidation, shared payload ownership and demand-driven updates. A projection must not become an accidental second authority.

**Original game semantics rather than a redesigned game engine.** Compatibility targets the rules and causal order of original gameplay, not bit-identical Delphi PRNG sequences. A legacy save snapshot cannot reconstruct an event history it does not contain.

## Other subsystem boundaries

Media uses a shared audio runtime with separate source preparation and playback. The optional continuous Player path prefetches a bounded number of successor decoders and retains processing across natural track boundaries. Playback identity follows consumed PCM, not the speculative next track. The more expensive physical synthesis modes have a separately measured [worker policy](../case-studies/audio-worker-scheduling.md).

**Unified Notebooks.** Reader owns authored notebook entries, including text quotations, images and audio locations. Player owns capture and playback, not a second copy of the note. Playlist and global bookmark views query the Reader index through a dedicated bounded read-only worker. A saved audio point or fragment identifies its file independently of playlist membership. Inline audition has its own playback session on the shared output and does not change the main Player checkpoint. See [the notebook case study](../case-studies/unified-multimedia-notebooks.md).

**Text mods and authoring.** Text mods change presentation over stable semantic IDs, not the numerical rules, random-number sequence or durable gameplay identity. An ordered composition of exact package revisions determines the displayed text, with provenance for the contributing mod. Editable projects and immutable installed content have separate lifecycles. Package preparation verifies content and resources before activation; the live composition changes only after the durable selection is acknowledged. Previews and search projections are isolated from the running game. Invalid drafts may be saved but cannot become active content. See the [Mods and themes gallery](../assets/README.md#mods-and-theme-manager) and [Mod Editor](../assets/README.md#mod-editor).

**Optional platform integration.** Steam is a late-loaded adapter for account-qualified achievements and leaderboard operations. A retained worker owns SDK calls, validates responses against the current request and account, and applies retry/backoff and upload pacing. The deterministic engine and local stores do not depend on Steam. Missing SDK, unavailable client or offline services do not block local play. This is an integration boundary, not a claim of completed platform release.

## Further reading

[Persistence and concurrency](persistence-and-concurrency.md) explains the invariants that connect these areas. [Architecture evolution](evolution.md) describes how the boundaries emerged over the course of development. The [Timeline storage](../case-studies/timeline-storage-engineering.md) and [legacy reimplementation](../case-studies/deterministic-legacy-reimplementation.md) cases explain two early design drivers. See [all technical case studies](../README.md#technical-case-studies) for further evidence.
