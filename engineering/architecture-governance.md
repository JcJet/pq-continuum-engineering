# Architecture governance

[Project overview](../README.md) · [Development workflow](development-workflow.md) · [Repository knowledge management](knowledge-management.md) · [Testing and validation](testing-and-validation.md)

## The problem: local success, global drift

A feature can work correctly in isolation while making the surrounding system harder to maintain. A second cache, a parallel command path, an unnecessary compatibility adapter or an additional owner of mutable state may solve the immediate problem yet introduce another invalidation rule, lifecycle or failure mode.

Continuum treats this as a recurring engineering problem. The aim is to preserve explicit ownership and make the correct local change easier to discover than a parallel implementation.

## Architectural invariants

| Invariant | Review question |
| --- | --- |
| Single durable authority per domain | Which owner can legitimately mutate this data? |
| Single accepted state owner | Is a transport or projection retaining another copy of already accepted state? |
| Effect-free render and snapshot paths | Could a frame start blocking I/O, a heavy computation or an uncontrolled background job? |
| Qualified asynchronous completions | Can a result still be applied after its request, revision or authority changes? |
| Bounded working sets | Does ordinary interaction scale with active demand or the entire stored corpus? |
| Explicit lifecycle | Who supervises cancellation, drain and shutdown? |
| Cohesive responsibility | Does a new abstraction or extraction remove a real ownership problem? |

These contracts apply across the codebase. They are grounded in the architecture described in the [system overview](../architecture/system-overview.md) and [persistence and concurrency model](../architecture/persistence-and-concurrency.md).

## Architecture evolved with the product

The initial broad refactoring program established guardrails, separated Synth, Player and overlay responsibilities, introduced an explicit shared audio runtime and action/effect boundaries, and then decomposed the deterministic engine and extracted media, voice and productivity crates. Later work moved Timeline storage and its retained runtime behind a dedicated crate while keeping deterministic computation in the core. Persistence evolution introduced independent authorities and shared coordination without moving domain SQL into the desktop shell.

See [Architecture evolution](../architecture/evolution.md) for a compact retrospective. These were staged changes with explicit acceptance boundaries, not a claim that the original design anticipated every future feature. The recurring rule is to split along ownership and effects when complexity warrants it, then retire superseded paths. This history predates the recent convergence audits and explains why today's architecture has both narrow domain owners and a composition layer.

## Make constraints enforceable

The private project uses dependency boundaries, structural and semantic checks, and behavioral tests to defend its contracts. Checks target specific failure families, not a generic score of architectural quality. Tests of the guardrails themselves introduce prohibited patterns or invalid policy entries and verify that the checker rejects them.

Module size is treated as an architecture-risk signal, not a direct measure of quality. Hard ceilings are reserved for composition boundaries where growth would indicate responsibility leaking back into the shell. Cohesive production owners have review thresholds instead. A review considers independent reasons to change, lifecycle and effect boundaries, coupling, and whether extraction would improve or widen the public interface. Generated tables and fixtures are treated differently from production logic. A smaller file is not an improvement if it merely distributes one invariant across forwarding layers.

This policy deliberately avoids automatic extraction by line count. Exceptions require a concrete ownership rationale, and a real semantic violation cannot be justified by reducing a metric.

## Audit-driven convergence

Focused audits examine recurring classes of problems across related code paths. They look for duplicate authority, stale or repeated work, allocations in idle paths, synchronous I/O in interaction paths, partial refactors, fragile invalidation and obsolete compatibility mechanisms.

The preferred sequence is to identify the existing correct owner, establish the defect and its affected siblings, choose the smallest coherent repair, and verify both the new behavior and the absence of the old path. A new helper or framework is justified when it removes genuinely shared complexity, not simply because several call sites look similar. Intentional variants are acceptable when they preserve the relevant invariants.

The [Synth state convergence case](../case-studies/asynchronous-state-convergence.md) is a concrete example. Instead of adding dirty flags to a transport-owned mirror, the refactor removed redundant accepted state and preserved only bounded in-flight ownership. Qualification caught a latency regression in the first approach, leading to a specific correction without reinstating the redundant cache.

## Limits

Static checks cannot prove behavioral correctness or find every form of architectural drift. Some invariants require runtime tests or engineering judgment. Audits are most useful when driven by evidence and constrained by product priorities; a local feature should not trigger an unrelated rewrite. The intent is to keep the system understandable, not to maximize the number of rules or refactors.
