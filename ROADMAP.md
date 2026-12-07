# Roadmap

- [x] Create fork and establish documented target.
- [x] Inspect upstream README, root tree, Gradle build and CI entrypoints.
- [ ] Audit inherited workflow triggers, external downloads and package/signing dependencies.
- [x] Establish independent package identity and test-only pipeline; compile unmodified runtime baseline.
- [ ] Capture device HWCAP, page size, Vulkan capabilities and baseline logs.
- [ ] Pin Proton Bionic, FEX and graphics revisions; inventory ELF, PE and JIT instruction requirements.
- [ ] Port ARMv8.0 fixes to Proton/Wine and FEX; compile matching Unixlib and PE components.
- [ ] Validate atomics, exception handling, memory ordering, launch and 32/64-bit compatibility.
- [ ] Package versioned WCP components, integrate with loader and test rollback.
- [ ] Profile CPU/GPU, shaders, buffers and memory; optimize verified bottlenecks.
- [ ] Run paired benchmarks; publish only validated builds.

## Log
2026-12-07: Nexus fork baseline cf0ec0d4f9cc94d3735ad7c9c30c55c0e7977cd0. Documentation and initial CI inspection only. No runtime patches, build or hardware tests yet.

2026-12-07: Stage 1 develop/build: independent package, updater, artifact-only CI, signing, ImageFS verification and JavaSteam pin prepared. Build/device results pending. No motor changes.

2026-12-07: CI baseline #1 succeeded (run 47891567142; source 5af7778; artifact 16094217402). User reports completing the requested installation/setup checks on the target device except launching a game. Game execution, runtime ISA compatibility and performance remain unverified. Persistent signing and full dependency audit remain open. Next technical milestone: audit pinned Proton Bionic and FEXCore source/build targets for ARMv8.0-A; no game benchmark required to begin that audit.
