# System overview

[Portfolio home](../README.md) · [Persistence and concurrency](persistence-and-concurrency.md)

## Context and design drivers

Continuum is an application that may remain open for long periods while several independently useful tools coexist. A game simulation advances in the background; a user may simultaneously read a document, edit a note, play audio or work on music. These workloads have different latency, durability and memory requirements. The system needs explicit boundaries without introducing distributed deployment or network dependencies into local workflows.

The architecture prioritizes deterministic game behavior, responsive interaction, preservation of authored data, and the ability to reason about failures. Rust provides strong typing and ownership tools, but those alone do not define the lifecycle or data ownership of an application.

## Logical subsystem ownership

| Area | Responsibility | Boundary |
| --- | --- | --- |
| Gameplay | Rules, causal event ordering, portable character semantics, deterministic computation | Independent of UI and platform services |
| Simulation and timeline | Resident character engines, historical reconstruction and timeline analysis/storage | One mutable engine per resident character; UI does not own it |
| Productivity and Reader | Notes, habits, library, reading progress and other user-authored state | Domain-specific data and persistence contracts |
| Player and Synth | Media catalogs, playback, authored music and audio processing | Device policy at the application boundary; retained work and bounded data flow |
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
    Worker-->>Owner: Qualified completion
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

Text mods are presentation overlays over canonical semantic IDs, not alternate gameplay. Ordered composition and exact revisions determine which text wins; previews do not consume the live gameplay RNG. Authoring state and installed immutable content have distinct owners. This makes localization and creative presentation independent of game rules.

## Further reading

[Persistence and concurrency](persistence-and-concurrency.md) explains the invariants that connect these areas. [Architecture evolution](evolution.md) describes how the boundaries emerged over the course of development. The [Timeline storage](../case-studies/timeline-storage-engineering.md) and [legacy reimplementation](../case-studies/deterministic-legacy-reimplementation.md) cases explain two early design drivers. See [all selected case studies](../README.md#selected-case-studies) for further evidence.
