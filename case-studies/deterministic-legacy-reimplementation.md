# Preserving gameplay semantics in a legacy reimplementation

[Project overview](../README.md) · [System overview](../architecture/system-overview.md) · [Classic gameplay screenshot](../assets/README.md#classic-idle-rpg)

**Focus:** behavioral compatibility, deterministic replay, incomplete historical data and domain modeling.

## Problem

Continuum reimplements Progress Quest 6.4, originally written in Delphi, in Rust. Matching the visible rules is not enough: the order of state transitions and random draws also affects subsequent gameplay. The native engine must support reproducible history while accepting original Classic save snapshots that do not contain the original sequence of events.

The design distinguishes three things: the exact current character, reproducible history for characters created by the Rust engine, and estimated history for imported Classic characters. Rust's PRNG is not required to reproduce Delphi seed sequences.

## Preserve semantics, not incidental implementation

Gameplay rules live in a deterministic, platform-independent engine. Native origins retain causal RNG checkpoints; replay advances the same gameplay mechanisms and must reproduce the normalized endpoint and gameplay RNG. Character creation is a separate draft: rolling attributes and generating names consume one stream, and Undo restores the selected roll's post-roll checkpoint.

A targeted audit of the original Pascal found a subtle ordering difference at an act transition. The first scripted task must settle the preceding encounter before later random story content is constructed. Merely producing the same set of events in a different order changes the RNG continuation. The repair reused the existing transition owner and made failure roll back state, RNG and pending events together. A single current rule now applies to live play, replay and reconstruction; obsolete pre-release execution variants were removed without deleting saved data.

## Import when the original history is unknowable

The Classic import boundary validates the compressed snapshot and canonical values before any durable publication. Source-owned current values are preserved rather than replaced by the estimated trajectory. Reconstruction uses a frozen gameplay profile, deterministic source-derived seeds and Full or explicitly selected Faster estimation. Imported present and estimated history remain distinct in the preview; an unrecognized action requiring a safe reset is disclosed.

A separate earlier Timeline “Possible Pasts” research stream was inconclusive: the frozen retrodiction admission corpus accepted no candidates, so that feature was not enabled. The project did not turn an unsuccessful search into a claim of recovered history. Native replay requires exact endpoints; Classic reconstruction is a deterministic estimate, not the original event sequence.

Preparation runs on retained cancellable work, with bounded parallel calibration and deterministic reduction order. Only an accepted result enters the existing Character Store creation transaction. A successful import does not automatically start play or overwrite another character.

## Verification

- A historical real Classic-save import with Faster requested at 13% XP completed in **154.0 s** at v4103, within the defined 180 s cooperative and 240 s watchdog budgets, followed by store copy/reopen checks. All 18 scoped native stages and explicit human smoke passed; later v4106 import-completion repairs had their own six-stage native and human acceptance.
- The historical v4417 targeted parity gate passed **33/33 native stages** plus human smoke. Tests covered repeated/nested Undo, interleaved name draws, three cinematic branches across 48 seeds and three loot classes, once-only reward settlement and rollback. The control-flow oracle transcribed the original Pascal ordering while sharing reward primitives; it was not a second Delphi executable.

These are version-specific results for defined scenarios, not a proof of whole-game equivalence, recovery of unknowable history or current-build import latency. The engineering value is the distinction between compatibility requirements, deterministic behavior and information that an old format cannot supply.
