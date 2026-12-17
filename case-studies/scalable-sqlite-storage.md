# Case study: Scaling local-first SQLite storage

**Focus:** data modeling, query complexity, bounded working sets, integrity verification.

[Project overview](../README.md) · [Persistence and concurrency](../architecture/persistence-and-concurrency.md)

## Problem

A notes application has at least two independent scaling dimensions: the number of records and the amount of authored text. A huge catalog of small notes can stress discovery, indexing and selection. A smaller catalog of large notes can stress memory and persistence. A single eager model, in which the full catalog and payloads are materialized together, couples these costs to routine UI operations.

The product requirement was to preserve authored data without imposing arbitrary note-count or corpus-byte limits to conceal an eager execution model.

## Design

The current Notes authority separates catalog metadata from authored fields. Catalog navigation uses indexed keyset pages; selection loads the relevant content. A metadata-only mutation must not read or rewrite text merely because it belongs to the same note. Retained domain work has its own bounds and does not require the UI to own a full corpus.

An active document is different from a corpus. The ordinary editor is permitted to hold the selected note's text. A bounded inactive-draft retention budget must refuse an unsafe transition before discarding a dirty draft, rather than silently dropping data. The design does not introduce a custom giant-document editor.

Alternatives worth considering are a fully resident object graph, fixed content quotas, or a more specialized paged text editor. The first couples unrelated work, the second trades away user capacity, and the third adds substantial complexity. The selected model keeps ordinary editing while bounding catalog and persistence work.

## Verification

Historical native qualification used real current-format SQLite authorities, populated through the domain's fixture/codec and writer seams, rather than a mock catalog or synthetic SQL benchmark. It reopened each fixture in a fresh process and verified actual stored bytes. The two count/byte-heavy scale fixtures also compared the first catalog page against a ten-times-smaller control.

### Accepted scale measurements

| Measurement | Count-heavy fixture | Byte-heavy fixture |
| --- | ---: | ---: |
| Notes | 262,145 | 4,160 |
| Authored bytes | 2,883,595 | 272,629,760 (260 MiB) |
| Maximum catalog page | 64 rows | 64 rows |
| First-page SQL VM progress-call ratio versus smaller control | 1.00× | 1.00× |
| Forbidden authored-content table accesses on metadata-only save | 0 | 0 |
| Strict cold reader admission | 27.199 s | 2.159 s |

The scale gate also checked the actual indexed query plans, stale cursor behavior after mutation, and cold-process reopen with content hash witnesses. The progress-call ratio is an instrumentation counter, not a CPU-time speedup. Strict admission includes integrity work and is not claimed to be constant time.

### Separate authored-capacity measurements

A later independent native gate verified corpora of 2,048, 4,160 and 16,384 notes, with respectively 128, 260 and 1,024 MiB of authored content. The cold child streamed every note, checking individual content hashes and total bytes, using read pages of at most 16 KiB. Two selected-document scenarios exercised 4 MiB and 4 MiB + 32 bytes, ordinary edit/save/Undo/Redo and safe refusal of an over-budget dirty transition.

The last two document sizes describe the historical fixtures, not a present-day maximum accepted note size. The project subsequently removed the old presentation cutoff; the ordinary editor remains best-effort for large selected text.

## Results and limitations

The accepted scale gate (internal checkpoint v3916) demonstrated indexed bounded-page behavior and independent metadata mutation under those fixtures. The authored-capacity gate (v3917) demonstrated preservation and streamed verification up to the tested 1 GiB corpus. These are historical, separately accepted native runs, not a fresh rerun on the December 2026 architecture snapshot.

Neither test proves a universal RAM plateau, fixed admission latency, smooth editing of arbitrary documents or a complete native GUI qualification. The engineering result is a more precise execution model with evidence for particular scaling axes, not a claim of unlimited practical performance.
