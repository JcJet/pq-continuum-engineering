# Case study: Eliminating redundant asynchronous state publication

**Focus:** concurrency, state ownership, latency, allocation profiling, regression control.

[Project overview](../README.md) · [Persistence and concurrency](../architecture/persistence-and-concurrency.md) · [Synth screenshot](../assets/README.md#music-composition)

## Problem

The music editor reads paged catalogs, selected sequence or arrangement detail, prepared references and presets from SQLite through a retained query worker. Its visible state also belongs to the appropriate product owners. Over time, the transport retained copies of accepted results and repeatedly published them into the application state. Even without new user demand, an idle tick could perform avoidable allocation and publication work.

The issue was not primarily a slow database query. It was an ownership problem: the transport and consumers both retained state that had already been accepted.

## Design

```mermaid
flowchart LR
    subgraph Before["Before: duplicated accepted state"]
      B1["Query transport"] --> B2["Retained result mirror"]
      B2 -->|Repeated publication| B3["Product owner"]
      B3 --> B4["UI projection"]
    end
    subgraph After["After: one accepted owner"]
      A1["Bounded query transport"] -->|Result with request identity| A2["Product owner"]
      A2 --> A3["UI projection"]
      A2 -.->|Current demand| A1
    end
```

The transport now owns bounded request/completion queues, not accepted product data. Existing library, selected-detail, reference and preset owners retain accepted data. Each request is qualified by its current authority and relevant key, attempt and revision. Identical demand is deduplicated; superseded requests and stale results are retired. Queue saturation retains unresolved demand for retry rather than pretending the data is loaded.

The UI can continue to display accepted content while a new selection is loading. This avoids turning a pending request into a destructive replacement of the currently displayed state.

An alternative would have been to keep both copies and introduce additional dirty flags or a generic cache framework. That could reduce some repeated work, but would leave duplicate accepted ownership and new invalidation obligations. The selected refactor removes the redundant owner and keeps family-specific semantics.

## A regression caught by qualification

The initial convergence removed redundant idle publication, but a large selected-detail result arriving while a write barrier prevented adoption could be discarded and read again. Releasing the barrier at the same revision then introduced excessive latency; the intermediate comparison exceeded the existing 50 ms review threshold.

The final correction stores at most one **not-yet-adopted** selected-detail result in its existing selection intent. On barrier release it is checked again against the current identity and revision before adoption. Supersession, authority replacement or revision change retires it. This is bounded transient ownership, not a second cache of accepted state. At the same revision, adoption requires no second database read.

A separate issue in an intermediate qualification attempt was comparator executable identity: a shared build directory could reuse the wrong baseline's executable. That comparison was invalidated; isolated exact-baseline comparisons, rather than convenient but ambiguous results, were required for acceptance.

## Native results

The accepted final comparison used five paired native rounds on identical targeted large-content fixtures, comparing internal baseline v4467 against v4473. The fixture set included 4,097 library rows, a 200,001-musical-note workload, a large arrangement, reference-cache pressure and more than 256 presets. The performance scope is the affected music-editor path, not whole-application rendering or audio processing.

| Metric | Before | After |
| --- | ---: | ---: |
| Median idle tick | 406.880 µs | 13.899 ns |
| Allocations per 1,000 ticks | 19,000 | 0 |
| Requested allocation bytes per 1,000 ticks | 37,168,000 | 0 |
| Admissions for identical demand | 128 | 1 |

![Measured Synth idle-path allocation counts before and after the ownership refactor](../assets/charts/synth-idle-allocations.svg)

The final same-revision large blocked-detail release measured **1.115 ms median**, with **1.093 ms paired additional latency** against the comparison baseline and **zero additional reads**. The existing 50 ms review threshold was not relaxed. Reference and preset residency bounds were preserved.

The exact final checkpoint also passed all 69 stages of the scoped native gate, 147 required named witnesses across default, minimal and qualification configurations, explicit human smoke, 17/17 targeted qualification scenarios and the affected capacity case. The five paired comparisons were independently recomputed from the retained evidence. Earlier invalid or review-required runs were not counted as passes.

## Limits and takeaway

This is a targeted local benchmark. It does not establish zero allocations for all UI frames, the same performance on every machine, new Windows qualification, or a 29,000× whole-application speedup. The benchmark demonstrates that repeated accepted-state publication was removed from the measured path; work remains when actual demand changes.

The important engineering result is the combination of single accepted-state ownership, exact completion qualification and bounded transient handling. The regression and its correction are part of the result, not details to hide behind the final numbers.
