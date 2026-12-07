# Build audit — initial baseline

Source: fork commit cf0ec0d4f9cc94d3735ad7c9c30c55c0e7977cd0.

| File | Observation |
|---|---|
| .github/workflows/build-artifacts.yml | Manual dispatch and main push (Markdown ignored); delegates to _build.yml |
| .github/workflows/_build.yml | Ubuntu 22.04, Java 17, recursive submodules, Gradle cache, per-flavor builds, NDK 26.1.10909125 and CMake 3.22.1 setup for helpers; external assets and tools |
| app/build.gradle | AGP 8.8.0, Kotlin 2.0.21, compileSdk 34, targetSdk 28, minSdk 26, arm64-v8a, NDK 29.0.14206865 for app |
| app/build.gradle downloadImageFS | Downloads pinned ImageFS and checks SHA-256; verify cached artifact too before use |
| .gitmodules | vkBasalt submodule |
| signing | Optional upstream release key secrets; fallback test key. Never request or reuse upstream private key. |

Inherited flavors: standard com.winlator.banner, ludashi com.ludashi.benchmark, pubg com.tencent.ig, antutu com.antutu.ABenchMark. Nexus should adopt an independent ID and own key before distribution. Audit manifest authorities, hardcoded paths, launcher integration and Gradle/workflow matrix together; do not blindly rename Java namespace.

Next: inspect workflow triggers/secrets; isolate build-only manual CI and upstream-specific release/AMA automation. Pin mutable external sources (e.g. JavaSteam branch), check cached assets and record exact toolchains. Establish baseline before runtime changes. Actions execution/artifact output not yet verified. No CI edits in documentation commit.

## Stage 1 — develop/build (2026-12-07)

- Single standard flavor: applicationId com.nexus.emu, label Nexus. Java/JNI namespace unchanged; manifest providers already use applicationId. Package/path regression tests remain necessary.
- App updater points to Lord-Drakin/Nexus; notifications default off. Existing runtime content catalogs retained for baseline.
- Gradle release unsigned, CI signs with optional Nexus-owned PKCS12 secrets NEXUS_KEYSTORE_B64 and NEXUS_KEYSTORE_PASSWORD (alias nexus, same store/key password). Without both, use a fresh ephemeral test key: **cannot upgrade across runs; do not distribute**. Back up saves and configure persistent signing before regular testing. Never commit private keys.
- Manual artifact-only workflow with read-only contents, checkout credentials not persisted, single flavor. Inherited workflows archived on this branch; main retains upstream workflows, do not run upstream release automation. Select develop/build in build-artifacts.yml manual run. No public release.
- ImageFS SHA verified on cache hits and downloads; final APK checked for ZIP integrity, signature, package/label, alignment and SHA-256. JavaSteam pinned to 433f2ad15c36d5e690a4fe77401ec3f6b960641e; install app NDK 29 explicitly in addition to NDK 26. Other dependencies remain to audit.
- No runtime changes. Build and device testing pending. Do not merge until baseline succeeds.

## Baseline result — 2026-12-07

[Run 47891567142](https://github.com/Lord-Drakin/Nexus/actions/runs/47891567142) completed successfully for `5af77785698ab55d01e1f39aa4e7bfb4a1377cca`. CI verified ImageFS SHA-256, APK package/label, alignment, ZIP integrity and signature. Artifact 16094217402, archive size 601608669 bytes, archive digest `sha256:a3a8b2964a520e72ba08f9583f0abcc3575e9d71d493225a4f0b494b6447d182` (not APK hash). Signing was ephemeral; persistent signing is pending. User reports setup smoke checks completed except game execution; no device logs inspected. Runtime and performance validation remain pending.
