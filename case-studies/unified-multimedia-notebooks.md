# Case study: Unified multimedia notebooks

[Project overview](../README.md) · [System overview](../architecture/system-overview.md) · [Notebook screenshot](../assets/README.md#unified-notebooks)

**Focus:** domain modeling, cross-domain queries, asynchronous consistency, media identity and evidence-based optimization.

## Problem

Reader originally stored document annotations while Player had its own bookmark workflow. A user who studies a subject using books and recordings needs to organize quotations and audio fragments together, edit them once and revisit the original source. Keeping two writable annotation systems would leave overlapping data ownership, divergent search and backup semantics, and fragile references tied to playlist membership.

## Design

The Reader notebook domain became the sole owner of authored entries. An entry can carry a text quotation, a visual excerpt or a typed audio location. Player captures the actual installed playback position and routes it to the existing notebook save workflow. Ordinary free-form Notes remain a separate domain. A playlist may remember a preferred destination notebook, but it does not own the audio note.

```mermaid
flowchart TD
    CAP["Reader and Player capture"] --> NOTE["Notebook owner"]
    NOTE --> DB[("Reader storage")]
    DB --> Q["Revision-checked read views"]
    Q --> CARDS["Reader notebook cards"]
    Q --> LIST["Player bookmark list"]
    CARDS --> AUD["Independent audition session"]
    LIST --> PLAY["Main Player transport"]
    AUD --> OUT["Shared audio output"]
    PLAY --> OUT
```

A saved audio location identifies the exact file and a start time, with an optional end. Removing a playlist does not remove its notes. Missing media remains a recoverable condition rather than a reason to erase authored content. Relinking changes the note source under an explicit operation, without rewriting the media file. A path is not a content hash: another recording substituted at the same path cannot always be detected.

An audio fragment uses a checked half-open range over decoded frames before buffering or tempo processing. Inline audition has a distinct cancellable session on the shared output; it neither changes the main Player checkpoint nor advances to the next playlist item. Codec seek accuracy remains a limitation.

## Consistency without another cache

The Player bookmark index uses a dedicated read-only worker, separate from ordinary track and seek queries. It joins distinct exact file keys with a pinned Reader transaction, publishes bounded result pages and discards results for replaced sources, selections or revisions. Exact result counts may still require a scan. Cancellation is cooperative, not a fixed-time guarantee inside SQLite or text matching.

The persistent store chooses the outcome of an edit. Draft text survives noncommitted writes and conflicts; only a matching durable acknowledgement releases the submitted draft. Unrelated progress or appearance changes need not invalidate an otherwise current note index, but every new SQL read still requires the correct store generation. This separates semantic freshness from admission to a particular database state.

An alternative would have been to synchronize separate writable bookmark and notebook stores. That would add reconciliation and dual-write failure modes to every edit. A permanent cross-domain result cache would add another invalidation contract. The selected design reuses the Reader writer and bounded query mechanism instead.

## Verification and optimization decisions

The historical v4517 rollout recorded successful native and human acceptance for its scoped gate. The evidence includes distinct fixtures rather than one combined scale test:

| Workload | Scope |
| --- | --- |
| On-disk SQL preflight | 40,000 playlist entries, 20,000 distinct lossless paths, 100,000 indexed rows across 1,000 notebooks; exact count, ordering and deep-page checks |
| Native Reader fixture | 2,048 authored audio notes; deep pages, cancellation, stale and failed writes, backup and replacement with unavailable media |
| Paired Reader comparison, v4515/v4517 | 4,096 source keys, 2,048 notes across 1,024 sources, 128 rows per page; 240 samples per version |

The paired comparison showed higher p95 costs in nine of ten non-cancellation scenarios. It did not isolate a single change or establish a controlled regression; no latency improvement is claimed. Statement reuse within a read transaction was retained, while speculative persistent caches and search-index changes were deferred. Pure retiming was optimized to update revisions without rebuilding unchanged membership summaries, retaining full refresh for membership changes.

A separate v4519 Linux release-mode headless presentation measurement recorded p95 CPU composition of 473.7 µs for 100 stopped rows and 558.7 µs for 100 playing rows at the tested width. The measurement covered 1,304 samples in 55 groups; completeness passed, but no overall performance verdict was assigned. The isolated input/projection gate at that revision was non-passing and was repaired in v4520. The presentation measurement is not a full rendered frame, GPU timing or process-memory budget. The project deferred additional optimization of that measured path pending material full-GUI evidence.

## Result and limits

The sole notebook workflow became the default across the build configurations. The former Player authoring table remains inert for structural integrity; old prerelease test bookmarks were not migrated into the new model. Later scoped validation at v4533 covered further Player/Reader consistency repairs in both Linux configurations. Cross-window dirty-draft behavior under specific conditions and wider platform, device and fault qualification remain separate work.

The useful architectural result is one authoring and recovery contract for several media types, without forcing the independent playback or UI lifecycles into one runtime.
