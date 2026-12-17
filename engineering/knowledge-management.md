# Repository knowledge management

[Project overview](../README.md) · [Development workflow](development-workflow.md) · [Architecture governance](architecture-governance.md)

## A source-controlled knowledge base

A growing application needs a reliable way to locate the owner of a behavior, the invariants that constrain it, and the tests that can disprove a proposed change. Continuum uses a layered documentation structure with explicit scope for each document. The intent is to make the repository understandable without requiring every reader to absorb the entire system at once.

```mermaid
flowchart TD
    E[Repository entry guidance] --> P[Project brief]
    E --> A[Global architecture map]
    A --> I[Subsystem index]
    I --> O[Focused subsystem documentation]
    O --> C[Implementation and local tests]
    E --> T[Task requirements and validation policy]
    T --> C
    G[Git history] -.->|Historical decisions| O
```

The entry layer explains navigation and stable constraints. The architecture map records relationships and dependency directions, while the subsystem index leads to focused descriptions of ownership, effects, persistence and verification. Code and tests provide the implementation details for the task.

## Ownership of knowledge

| Knowledge | Canonical location |
| --- | --- |
| Product mission and stable constraints | Project brief |
| Global relationships and invariants | Architecture map |
| Subsystem decisions and contracts | Focused subsystem documentation |
| Task requirements and open decisions | Relevant task or design plan |
| Detailed change chronology | Git history |
| Test commands, outcomes and limitations | Relevant validation evidence |

Root documents summarize and route rather than repeat every detail. When implementation changes a focused contract, update its owning document. Change the global architecture map only when a global relationship or invariant changes. Git records detailed chronology; current documentation records the decisions and constraints that still apply.

The private repository maintains concise entry guidance, an index of architecture documents, and automated checks of canonical documentation structure and size budgets. Tool-specific instructions should point to the same canonical material rather than become competing descriptions of the system.

## Example: an asynchronous read change

Changing selected music detail does not require studying the entire application's persistence history. Start with the selected-detail owner and read transport, then examine their identity and revision contracts, barrier behavior and tests. The global invariant that UI snapshots must not perform blocking work still applies. If a change affects a cross-domain relationship, expand the design scope explicitly.

This reduces repeated investigation, conflicting guidance and unrelated edits, while giving a reviewer a common reference for evaluating the diff.

## Limits and maintenance

Documentation is not proof that implementation follows its contracts. Investigate contradictions against code and tests. Automated documentation checks can detect selected structural issues but cannot establish semantic accuracy. Retire obsolete guidance and link to current owners instead of copying their contracts into multiple places.
