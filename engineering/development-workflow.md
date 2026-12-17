# Development workflow

[Project overview](../README.md) · [Architecture governance](architecture-governance.md) · [Repository knowledge management](knowledge-management.md) · [Testing and validation](testing-and-validation.md)

## Engineering responsibility

Continuum is an independent software product. As its developer, I define product behavior, choose and review technical directions, set constraints and acceptance criteria, and evaluate the results of implementation and validation. The goal is to deliver a maintainable product, not to maximize the volume of code or the number of abstractions.

AI coding assistants, including Codex and Claude Code, are part of the development toolset and contribute substantially to implementation, analysis, debugging, test development and documentation. Responsibility for engineering decisions and acceptance remains with me.

## From a requirement to an accepted change

```mermaid
flowchart TD
    A[Product behavior and acceptance criteria] --> B[Locate owner and relevant contracts]
    B --> C[Scoped design and implementation]
    C --> D[Review diff and update changed contracts]
    D --> E[Focused checks and required qualification]
    E --> F{"Evidence sufficient?"}
    F -->|No| G[Diagnose and revise]
    G --> C
    F -->|Yes| H[Interactive acceptance where needed]
    H --> J{"Acceptance criteria met?"}
    J -->|No| G
    J -->|Yes| I[Accepted change in Git]
```

Start with the intended behavior and existing ownership boundaries. A local fix should remain local. Changes to durable data, concurrent ownership or lifecycle semantics warrant explicit alternatives, risk assessment and boundary tests. Acceptance criteria should not be weakened because an initial implementation fails them.

Git provides the change history. Related edits belong in meaningful commits; isolated branches or worktrees can be used when the scope or risk warrants them. Review the task diff and, for larger refactors, the cumulative change before acceptance. Existing work must not be discarded. These are engineering practices, not a requirement to introduce a separate process milestone for every edit.

## Review and acceptance

| Area | Review focus |
| --- | --- |
| Product behavior | Expected outcomes, edge cases and explicit non-goals |
| Design | Ownership, alternatives, trade-offs and failure modes |
| Implementation | Correctness of important paths, scope and removal of superseded behavior |
| Verification | Tests that exercise the relevant production path, recorded inputs and results |
| Acceptance | Unresolved failures, limitations and interactive behavior where applicable |

A successful test is evidence for its assertions and exercised paths, not a general certificate of correctness. Automated review is not independent human review. Important decisions and critical changes require technical understanding, and incomplete checks remain explicit.

## Keep the process proportionate

[Architecture governance](architecture-governance.md) describes enforceable boundaries and audit-driven improvements; [repository knowledge management](knowledge-management.md) explains how to locate the relevant contracts without duplicating them; [testing and validation](testing-and-validation.md) distinguishes evidence from inference.

The [state convergence case](../case-studies/asynchronous-state-convergence.md) illustrates this approach: an initially promising refactor was not accepted until a latency regression and a comparator identity problem were resolved. The final change removed redundant state ownership rather than introducing another layer of infrastructure.
