# Build, distribution and platform qualification

[Project overview](../README.md) · [Testing and validation](testing-and-validation.md)

The product targets Linux and Windows. Continuous integration and distribution packaging are configured as distinct GitHub Actions workflows; native acceptance and manual platform checks remain separate evidence. This overview describes the December 2026 configuration (v4535), not the status of an unobserved CI run or a published release.

## Continuous integration

The check workflow runs on pushes to the main branch, pull requests and manual dispatch. The source job checks architectural boundaries, document consistency, named regression contracts and accepted-revision identity. A portable-owner job tests gameplay and persistence libraries. The Linux desktop job covers both Stock (default features) and Minimal (no default features), with independent outcomes rather than cancellation of the other configuration on failure.

Rust is pinned through the repository toolchain and dependencies are resolved with the lockfile. Formatting, compilation, Clippy and tests exercise distinct failure classes. Selected native test witnesses are checked in the emitted logs; a successful process exit does not substitute for evidence that the required cases actually ran.

## Distribution workflow

The separately dispatched distribution workflow builds release binaries and assembles standalone packages from the selected source revision:

| Target | Package and configuration | Smoke scope |
| --- | --- | --- |
| Linux x64 (Ubuntu 24.04 CI baseline) | Debian package, default feature configuration | Extract package, check expected payload and native resource admission |
| Windows x64 (Windows Server 2022 runner) | ZIP distribution, explicit native-audio, MIDI, voice and media-import features | Extract archive, check expected payload and native resource admission |

Native dependencies have platform-specific requirements; selected externally supplied assets (including PDFium) are pinned and verified by digest. The standalone Windows recipe uses WASAPI rather than assuming an ASIO SDK is available. The separate Steam depot staging recipe uses the platform-matching SDK redistributable. The current packaging recipe also prepares corresponding source material for applicable third-party license obligations; publication and final distribution policy are distinct from this documentation repository.

Package checks verify the assembled distribution, not just files in a developer build directory. They do not prove GUI correctness, actual playback, installation on every supported distribution or successful Steam publication.

## Cross-platform engineering: Unicode document paths

A historical Windows qualification stream (v4526–v4528) exposed a concrete portability problem in the external DjVuLibre backend. Its original Windows build failed Unicode path scenarios. Rather than silently restricting users to ASCII paths, the project qualified a derivative with process-level UTF-8 behavior. Against an ASCII control, the v4528 evidence recorded 72/72 path and working-directory checks and 12/12 additional Unicode-executable operations. A headless test using the production Reader owner verified staged Unicode documents, page geometry, render, text and outline output, and source replacement/deletion.

The original failure is retained. The headless integration does not establish Stock GUI or outline-navigation acceptance. Separate v4528 tests exercised PDFium load/render and library refusal, and ASIO build and route detection. Physical audio callbacks/playback and the full Windows GUI, dual-instance and performance scenarios remained unqualified. The host was Windows 10 x64 in a VM, not a representative native GPU or audio workstation.

## Scoped native acceptance and remaining work

A separate Linux qualification at v4533 recorded 880 successful tests, zero failures and two ignored tests **in each** of Stock and Minimal, with formatting, compilation/link, strict lint, named witnesses, initial/cold restart and explicit manual smoke accepted in that scope. It covers the identified Player/Reader and related consistency repairs, not every possible product behavior. The result is not transferred automatically to the v4535 tree.

Startup qualification is also independent of the package smoke. A historical Linux v4501 campaign recorded 12 of 12 standard-profile launches within the revised ceilings: 750 ms to the first product frame, 100 ms maximum loading-frame UI time, and 320 MiB sampled RSS (512 MiB for the large profile). Earlier v4500 measurements had exposed an overly tight RSS ceiling and host variance; the original non-passing results remain historical. The new limits were verified on fresh launches, not presented as an optimization speedup. Custom-scale workloads and Windows budgets are separate.

Release readiness requires its own current evidence, including outstanding platform and fault scenarios, manual acceptance and final distribution checks. CI provides repeatable automated gates; it does not replace those decisions.
