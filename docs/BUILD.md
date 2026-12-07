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
