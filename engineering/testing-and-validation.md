# Testing and validation

[Project overview](../README.md) · [Development workflow](development-workflow.md) · [Architecture governance](architecture-governance.md)

## Distinct evidence layers

A source tree can be structurally consistent yet fail to compile. A compiling binary can still lose data, mis-handle a platform event or behave poorly in a visual interaction. Each result must be interpreted at the layer that was actually exercised.

| Layer | Purpose | Does not establish |
| --- | --- | --- |
| Source / architecture checks | Protect ownership boundaries, expected structure and recurring regressions | Native compilation or runtime acceptance |
| Formatting, compilation, lint and tests | Verify formatting, selected toolchain, targets, feature configurations and tested behavior | Untested scenarios or visual behavior |
| Native qualification | Exercise production seams with realistic data, fault injection, resource measurements and cold reopen | Unmeasured workloads, other platforms or human usability |
| Interactive smoke | Observe actual visual and behavioral outcomes | Exhaustive correctness or performance |
| Benchmarks | Measure defined operations under a controlled workload | Whole-product performance or unrelated configurations |

Checks should start with the affected subsystem. Broader workspace and specialized qualification gates are appropriate for cross-cutting changes and larger integration boundaries. A blocked or interrupted step is distinct from PASS. An earlier result retains its original identity and is not relabeled as a new run. Linux is the primary development and validation platform; Windows evidence has its own scope. The [build and distribution overview](build-and-distribution.md) describes the configured continuous integration checks and the separate platform qualification process.

## Revision-specific validation

Relevant checks should use the repository's pinned native toolchain and existing test runners. A change to Rust code requires canonical formatting (`cargo fmt --all`) with the pinned toolchain and a formatting check (`cargo fmt --all -- --check`), followed by affected structural and behavioral checks. The selection of additional gates depends on the change: a persistence mutation and a visual layout fix do not need identical qualification.

The normal unit of review is a Git diff and the exact tested source revision. Record the command, toolchain, platform, feature configuration and relevant fixtures alongside the result. Uncommitted changes affecting a run must also be accounted for. If an input changes, do not claim that a previous result covers the new configuration unless the affected inputs and dependencies are demonstrably unchanged. A missing dependency or failed prerequisite is reported as a blocker for the dependent check, not as success or a fabricated result.

## Safe qualification environments

Destructive and large-data qualification use disposable, isolated fixtures, not personal profiles. Fresh subprocesses verify durable state after reopen and selected interrupted-operation boundaries. Qualification features exercise production seams; they own fixture creation, deliberate fault placement and evidence reporting, not alternative product state machines.

For example, the [backup and restore case](../case-studies/crash-safe-backup-restore.md) exercises interrupted publication, rollback and cold-start reconciliation. The [SQLite case](../case-studies/scalable-sqlite-storage.md) distinguishes count-heavy and byte-heavy workloads and verifies stored content rather than trusting a successful return value.

## Benchmark integrity and human acceptance

A comparison is invalid if its executables were inadvertently built from the same cached source. The [state convergence case](../case-studies/asynchronous-state-convergence.md) records such an invalid comparison and a genuine latency regression before the final accepted measurement. Independent build inputs, paired measurements and scoped claims matter more than an impressive headline number. The earlier [Timeline storage experiments](../case-studies/timeline-storage-engineering.md) also exposed a comparison confound: wall-clock publication changed the transaction shape. Capturing and replaying identical boundaries isolated checkpoint cost before a separate combined-policy confirmation.

Automated smoke preparation may create a disposable scenario and collect logs. It does not decide whether an interface looks right or whether a human interaction passed. A human verdict is separate evidence. Likewise, an automated test is useful only insofar as its assertions, fixtures and exercised production path establish the intended behavior.

## Public evidence and limitations

This repository reports selected results with workload and scope, and distinguishes historical acceptance from the current architecture. Raw proprietary logs, internal source history and user data remain private. An external reader can assess the reported methods, measurements and trade-offs, but cannot independently rerun the closed-source product's native gates from this repository alone. This repository does not claim that every workload or platform has been qualified, or that a public release pipeline has been completed.
