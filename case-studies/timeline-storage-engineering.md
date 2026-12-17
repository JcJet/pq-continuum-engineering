# Timeline Analyzer: long-horizon storage and write amplification

[Project overview](../README.md) · [System overview](../architecture/system-overview.md) · [Timeline screenshot](../assets/README.md#timeline-analyzer)

**Focus:** workload-driven storage design, indexed queries, controlled experiments and durability-preserving optimization.

## Problem

Timeline Analyzer computes and explores a character's history and projected future over potentially very long horizons. It must support random inspection, viewport navigation and background publication without loading the complete timeline or making the UI responsible for computation. The deterministic simulation is independent of the persistent timeline runtime.

The original file-per-segment approach produced too many filesystem objects. A storage research lab compared it with SQLite row-per-segment and SQLite chunk storage, using repeated synthetic years to isolate storage scale. At 100 synthetic years, the file approach created 842,204 filesystem objects and exhibited unstable multi-second tail latencies. Row-per-segment SQLite added roughly 38% storage overhead. Chunk storage kept the representation close to encoded payload size.

## Storage decision and query refinement

The selected layout uses lane-local immutable chunks, indexed predecessor/successor and bounded range queries, and persisted summary pages for broad navigation. A query that scanned an increasingly long interval prefix was replaced with indexed candidate probes. Chunk size was selected against query latency, auxiliary memory and read amplification, rather than disk size alone.

Historical v2456 storage-lab results for 32-segment chunks (warm workload):

| Metric | 1 synthetic year | 100 synthetic years |
| --- | ---: | ---: |
| Fixture segments | 8,422 | 842,200 |
| Point lookup p50 | 255 µs | 299 µs |
| Random seek p50 | 268 µs | 384 µs |
| Complete warm workload | 675 ms | 685 ms |
| Filesystem objects | 5 | 5 |

![Warm point lookup and random seek medians for the 1- and 100-year synthetic storage fixtures](../assets/charts/timeline-warm-lookup.svg)

These are storage fixtures, not a 100-year gameplay simulation or a guarantee of cold latency. The adjacent-read plan still used a temporary ordering B-tree; that index was corrected in the next lab revision. A separate production diagnostic (v2478, then-current schema) recorded 100-year point p95 of 16.5 ms on the first connection versus 7 µs warm and 10 µs reopened, with actual storage reads only in the first phase. It did not flush the OS page cache.

## A second problem: expensive durable publication

Later research identified two avoidable sources of write amplification: redundant active WAL checkpoints and repeated replacement of a partial immutable tail after a time-triggered publication. A naive comparison was confounded because changing runtime changed the wall-clock publication schedule. The research tool therefore captured and replayed the same publication boundaries to isolate checkpoint cost.

The combined candidate removed redundant checkpoints while retaining SQLite automatic checkpointing and FULL durability. It also realigned the next ordinary count batch to the chunk boundary after a partial publication. Forced and periodic flushes retained their semantics; published chunks stayed immutable.

The separate v2971 Balanced 100-year research confirmation allowed the new batching policy to change publication shape. Both variants produced 130,616 semantic segments and exactly the same reachable payload (977,251,059 bytes).

| Metric | Old policy | Combined candidate |
| --- | ---: | ---: |
| Physical bytes written | 3.506 GB | 2.789 GB |
| Writes / final allocated database | 3.56× | 2.84× |
| Partial-tail replacements | 2,228 | 655 |
| Peak WAL | 1.01 MB | 4.81 MB |

![Physical bytes written: old publication policy and combined candidate](../assets/charts/timeline-physical-writes.svg)

Physical writes fell **20.45%** and partial-tail replacements **70.60%**. The trade-offs were real: more publication transactions, higher peak WAL and 16.49% more observed storage reads. Elapsed time was not treated as causal evidence because the host was concurrently used.

## Integration and limits

The design was subsequently integrated into the mainline (v3088) without a durable format or Backup/Restore contract change. The current architecture separates deterministic computation, the retained Timeline writer/reader runtime and UI projections. A later focused native gate (v3929) passed 203 Timeline library tests and inspected at most 128 resident segments in a 400-segment capacity fixture, with zero stale-generation applications. This is separate evidence, not a rerun of the historical 100-year experiment.

The result is a workload-driven design with explicit durability and resource trade-offs, not a claim that arbitrary horizons have constant cost or that all platforms reproduce these timings.
