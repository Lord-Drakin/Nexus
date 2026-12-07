# Roadmap

- [x] Create fork and establish documented target.
- [x] Inspect upstream README, root tree, Gradle build and CI entrypoints.
- [ ] Audit inherited workflow triggers, external downloads and package/signing dependencies.
- [ ] Establish independent package identity and test-only pipeline; compile unmodified runtime baseline.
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
