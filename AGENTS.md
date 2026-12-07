# Nexus development instructions

Read PROJECT.md, ROADMAP.md, docs/UPSTREAM.md, docs/ARMV8.md and docs/BUILD.md before modifying runtime code. Fixed target: Snapdragon 685 (Cortex-A73/A53 class), ARMv8.0-A, Adreno 610, 6 GB RAM, Android 15/HyperOS, unrooted Bionic. Do not redirect work toward Steam Frame/Linux Steam ARM64.

- Preserve GOG, existing game data, controls, upstream notices and traditional Box64/x86-64 fallback.
- Keep main usable; isolate runtime changes in branches. One measurable change per experiment; avoid unrelated refactors.
- Do not present configuration presets as native optimizations or claim FPS gains without paired device tests. Separate compatibility fixes from performance work.
- Pin source commits, toolchain, patches, ABI, licenses and SHA-256 of artifacts in docs/UPSTREAM.md. Never import unknown binaries or the damaged APK as source.
- Android ARM64 ELF and Windows ARM64EC PE are different ABIs; audit both and JIT output. Compiler flags alone do not prove compatibility.
- Preserve atomic semantics, CPU feature checks, Vulkan capability checks and thermal protections.
- Audit inherited CI and downloads; do not use upstream release keys or publish to upstream. Establish unique Nexus package/signing identity before distribution.
- Record decisions, patches, tests, failures and rollback in ROADMAP.md and docs/BENCHMARKS.md. Mark untested work explicitly.
