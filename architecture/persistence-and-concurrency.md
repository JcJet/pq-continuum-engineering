# Persistence and concurrency

[Project overview](../README.md) · [System overview](system-overview.md)

## Durable data and transient state

The application distinguishes four kinds of state:

| State | Owner and behavior |
| --- | --- |
| Durable domain data | One explicit authority per domain; mutations and validation use its own contracts |
| Active domain state | Resident simulation, selected documents, accepted catalogs or other working sets owned by the relevant runtime |
| In-flight work | A retained task or worker with qualified request identity, bounded communication and completion policy |
| UI interaction state | Presentation concerns such as cursor, hover, local drafts and geometry, unless durability is part of the feature contract |

Several domains use SQLite; not every durable object is a database row. Mod authoring includes native files, and some authorities have multiple components. The architecture does not assume that copying a directory or issuing a transaction on one database automatically creates a valid product-wide snapshot.

SQLite owners define schema admission, transactions, error classification, read/write ordering and replacement semantics. Common connection policies are shared where appropriate, but different domains retain their own schemas, connections and identities. UI code does not execute SQL. Current-only schemas are an explicit policy of the pre-release project; noncurrent stores are refused without silently deleting or converting them. Classic save import is a separate, supported operation.

## Identity and ordering

The following contracts protect asynchronous operations:

- **Generation:** identifies a particular incarnation of a replaceable authority; old completions must not apply after replacement.
- **Semantic request:** identifies what data or action is requested, rather than only when a message was sent.
- **Attempt and revision:** distinguish retries, superseded requests and results that no longer describe the current durable state.
- **Acknowledgement:** a successful durable mutation is distinguished from request admission. Subsequent local edits must not be overwritten by an earlier acknowledgement.

Owners use the identity components appropriate to their operation; these terms are not a universal message schema. On selection change, cancellation or authority replacement, stale completions are retired rather than adopted. If a valid request remains unresolved, its owner can retry under a current identity.

## Bounded work, not arbitrary user capacity

Catalogs use bounded pages and projections. Large payloads are read on demand, retained only where needed, and shared when immutable. Workers have bounded communication and explicit cancellation, drain and shutdown contracts. Repeated idle frames should not trigger fresh work just to reproduce an already accepted result.

This policy does not promise constant resource use for every operation. A strict integrity scan can grow with the size of the authority; the ordinary text editor may need the full active document; a real-time media path has separate buffering requirements. The important distinction is between work that is necessary for the requested operation and eager work unrelated to it.

## Lifecycle and failure boundaries

Background tasks have explicit owners. Accepted work is either completed, cancelled safely, or drained according to its contract. A runtime being replaced must not block an interactive frame while joining a worker. Hidden or nonvisual application progress can advance retained work and safe shutdown without depending on a paint frame.

Cross-domain operations use durable identities and evidence to coordinate domain-specific steps. Destructive restore requires verified incoming material, rollback evidence, quiescence and fresh reopen proofs; an operation cannot be declared complete from filename presence alone. For the concrete recovery protocol, see [Crash-consistent backup and restore](../case-studies/crash-safe-backup-restore.md).

The boundaries are engineering invariants rather than a claim that every possible implementation defect has been eliminated. Source guardrails and native qualification check specific contracts; new workloads and platforms require their own evidence.
