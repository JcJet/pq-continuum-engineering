# Physical sound modeling: from published equations to a playable instrument

[Project overview](../README.md) · [Audio worker scheduling](audio-worker-scheduling.md) · [Product screenshot](../assets/README.md#physical-harmonium)

**Focus:** scientific modeling, dimensional analysis, numerical integration, deterministic calibration, signal processing and bounded product acceptance.

## Problem

Harmonium offers a playable free-reed instrument rather than just a sample player. The goal was to preserve a musically useful sound while making the physical modeling claims precise. An initial scientific review found that a plausible sound and low numerical residuals alone could not establish agreement with the published models: the pressure coupling, beam boundary conditions and distinction between physical motion and artistic audio shaping needed explicit treatment.

The reference literature described physical mechanisms but did not provide a complete measured keyboard-wide parameter set. The implementation therefore had to distinguish published equations, intentional reductions and product-specific parameter choices.

## Model design

Two physical families share a pressure/flow system. Airflow uses one bending mode; Clamped Bar uses two to four clamped-free bending modes, depending on quality. The uniform Euler–Bernoulli beam is represented by analytical cantilever modes rather than reproducing the paper's finite-difference grid. The artistic Default oscillator is separate; Airflow Simple is a lower-resolution physical solver, not the DAFx wavetable model.

The repair uses reciprocal pressure-force and pumped-volume coupling, signed flow, and a scalar pressure solve for each predicted aperture. Mechanical state uses trapezoidal integration and chamber/inertance terms use backward differences. A stable closed-form solution of the reduced scalar equation avoids depending on fixed-point iteration. Residuals are independently evaluated for the discrete conservation and flow equations. This is a declared numerical approximation, not an exact solution of the continuous instrument.

```mermaid
flowchart TD
    T["Requested musical pitch and controls"] --> P["Bounded unloaded-frequency mapping"]
    P --> M["Coupled reed, chamber and flow solver"]
    M --> R["Raw motion and flow observations"]
    M --> O["Audio source taps and artistic output shaping"]
    T -->|Intended pitch for conditioning| O
    O --> A["Audio output"]
    R -.-> Q["Offline physical and musical qualification"]
    O -.-> Q
```

Conceptual flow for the eight physical qualities. Artistic output does not feed back into accepted physical state; the offline observer is not a second production solver. Numerical and spectral diagnostics are separated from ordinary rendering so measurement overhead is not mistaken for production cost.

## Scientific qualification versus musical tuning

Independent screening and holdout experiments evaluated whether raw motion was genuinely sustained, whether the geometry remained in an intended physical operating region, and how the loaded reed frequency differed from the unloaded mechanical seed. Low-register failures motivated separate geometric-similarity and compactness studies; these were diagnostic hypotheses, not accepted real-instrument geometry or automatic production retuning.

The product decision was to retain the accepted sound and introduce one bounded, monotone 27-knot inverse for the eight physical qualities. It maps intended pitch to an unloaded seed using median reference motion, without per-sample fitting, per-preset corrections or a second solver. The artistic Default remains identity. A calibration reference and its holdout are separate from newly rendered audio tests.

| Measurement | Scoped historical evidence |
| --- | --- |
| Historical inverse holdout (v4428 observations) | 352 withheld observations; median absolute inverse error 0.058 cents, p95 1.026 cents, max 2.270 cents. This predicts a known unloaded seed, not audio pitch accuracy. |
| Fresh paired core/app tuning (v4440) | 968 core pairs and 313 app pairs; 59 native stages passed, with explicit human smoke. |
| Ordinary reference core range, MIDI 36–96 | 488/488 raw observations; median 0.052 cents, p95 0.681 cents, max 2.369 cents. Output had 487/488 observations and was not fully accepted. |
| Full nominal keyboard, MIDI 24–108 | Raw core 648/680 and PCM 630/680 available; representative full-app Balanced/Standard coverage 158/170. The full-range criterion was not met. |

The pairwise protocol holds runtime, controls and configuration fixed and changes only the presence of the musical correction. It keeps missing, weak or nonperiodic observations explicit; unavailable pitch is not counted as zero error. Tone, physical limits, underruns and manual listening are independently reviewed. A passing test command is not equivalent to a passing scientific hypothesis.

## Final robustness and aliasing review

After the musical result was accepted, an independent numerical mirror investigated time refinement and spectral folding. The final native experiment (v4447) used the actual tuned production path in offline qualification: **96 directed cases, 576 observations**, including fixed outer-rate refinement and higher-rate references. All 12 native stages passed and the human smoke was explicitly accepted.

There were zero resets and zero residual-threshold failures. For available 4× to 8× fixed-rate comparisons, the maximum raw frequency delta was 0.534 cents and the motion-RMS delta 0.134 dB. The review nevertheless retained 32 pressure/Mach domain excursions, 80 reference-fold flags and 25 production nonharmonic-excess flags, along with weak or unavailable bass motion. These flags are triage evidence, not automatically audible defects. Higher-rate PCM folding is not an exact counterfactual for inserting a production antialias filter.

The decision was to retain the bounded musical result without an additional oversampling change, filter or speculative refit: no practically significant audible defect was reported in the scoped review. This does **not** establish alias freedom, full-range pitch, real-instrument fidelity, complete convergence or device/CPU qualification. The stop rule was a product decision, not a scientific certification. Future work would require a reproducible defect, changed inputs or a new explicit research goal.

## Engineering takeaway

The useful distinction is between implementing a physical hypothesis, satisfying the discrete numerical contract, observing sustained motion, producing musically usable output and proving fidelity to a real instrument. These require different evidence. Keeping the model, musical correction, signal shaping and validation separate makes those claims testable without forcing an endless geometry search or hiding rejected observations.

## Scientific references

- N. V. Puranik and G. P. Scavone, *Physical modelling synthesis of a harmonium*, Proceedings of Meetings on Acoustics 49, 035015 (Vienna 2022). [DOI: 10.1121/2.0001679](https://doi.org/10.1121/2.0001679).
- N. Puranik and G. Scavone, *Clamped Bar Model for Free Reeds*, Forum Acusticum 2023. [DOI: 10.61782/fa.2023.0853](https://doi.org/10.61782/fa.2023.0853).
- N. Puranik and G. Scavone, *Physically inspired signal model for harmonium sound synthesis*, DAFx23, pp. 379–382. [Paper](https://dafx.de/paper-archive/2023/DAFx23_paper_47.pdf). Cited as a distinct signal-model approach, not the source of Airflow Simple's physical integration.

The literature identities and model distinctions come from the retained scientific contract and reviews; numerical results are the project's own historical experiments. This repository does not redistribute the papers, solver source or reference recordings. The recorded v4440 and v4447 qualification results retain their original experimental scope; they were not rerun for this documentation update.
