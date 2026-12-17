# Physical audio synthesis: selecting a scheduling policy under load

[Project overview](../README.md) · [System overview](../architecture/system-overview.md) · [Physical sound modeling](physical-sound-modeling.md)

**Focus:** concurrency, real-time resource trade-offs, experimental design and explicit overload behavior.

## Problem and alternatives

Harmonium includes computationally expensive physical reed synthesis. Multiple live voices must react to user controls while producing audio continuously. Worker scheduling therefore affects both sound quality and deadline pressure. A smaller thread count is not automatically a better design if each lane cannot produce enough samples in time.

The early v1877 research compared three worker strategies using the same solver workloads: a dedicated worker per expensive voice, fixed shared lanes, and a hybrid. The benchmark used a paced callback driver, bounded PCM queues and the same requested voice settings; it measured delivered samples, callback wall-time ratio, underruns and worker lifecycle, not just throughput.

## What the experiments found

On the measured four-core system, practical real-time capacity was about three to four expensive voices. At 48 kHz and four voices there was no consistent advantage sufficient to replace dedicated ownership. At eight and sixteen voices, Airflow Max on four fixed lanes delivered only about 29% and 16% of required samples, respectively. At 96 kHz even four expensive voices were near or beyond the machine's practical capacity.

A separate 48 kHz overload probe made the trade-off particularly visible:

| Strategy, 32 requested voices | Callback wall-time ratio | Approx. delivered sample coverage | Worker high-water |
| --- | ---: | ---: | ---: |
| Dedicated | 7.70× | 62.9% | 32 |
| Fixed lanes | 1.00× | 7.4% | 4 |
| Hybrid | 1.34× | 10.6% | 8 |

A ratio above 1 means the driver fell behind real time. Dedicated-worker coverage is not directly comparable in that regime: the slow callback gives workers extra computation time. None of these overload configurations is a real-time success. The benchmark used a single-thread driver, not a physical audio device; CPU model and OS were not captured in these early reports.

## Decision and trade-offs

The project retained dedicated voice ownership for the expensive modes. Fixed-lane and hybrid implementations remained research-only. The accepted policy (v1878 implementation, v1891 local gate) does not impose a universal CPU-count-derived cap or silently reduce solver quality based on one host. The existing live-polyphony owner controls admission. Heavy modes are explicitly intended for machines with headroom; overload and underruns remain observable rather than hidden by a quality substitution.

Workers own their renderers and publish bounded PCM. Retirement requests cancellation and hands off owned worker handles for non-real-time reaping. Rare OS thread-spawn failure deliberately uses the same-settings inline renderer; this preserves requested behavior but can underrun. It is an explicit limitation, not a hard-real-time guarantee.

The lesson is not that one thread per task is generally preferable. It is that scheduler evaluation must include the actual deadline, the usefulness of delivered work, lifecycle cost and product semantics. This historical comparison justified rejecting a more complex scheduler for this particular workload. Current physical model and device performance require their own measurements.
