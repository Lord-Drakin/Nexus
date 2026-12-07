# Nexus — project charter

Target: ARMv8.0-A Snapdragon 685, Adreno 610, 6 GB RAM, Android 15/HyperOS. Bionic runtime, no root requirement. Initial upstream snapshot: The412Banner/Bannerlator at cf0ec0d4f9cc94d3735ad7c9c30c55c0e7977cd0 (README identifies 3.3.1).

Primary path: Wine/Proton Bionic ARM64EC + matching FEXCore Unixlib; retain x86-64 Wine/Box64 fallback. Preserve GOG, input, saves and per-game compatibility. DirectX/OpenGL translation and GPU presentation are subsequent measured targets.

Out of scope: Steam Frame/DroidDeck Linux client port, cosmetic-only changes, preset-only “optimizations”, root-dependent performance tricks, unverified FPS promises.

Acceptance: reproducible build from pinned sources; unique package identity; correct ARMv8.0 execution and atomics; matching Wine/FEX ABI; regression tests in older games; compare CPU/GPU frame time, memory and stability on reference hardware. Ryse and Shadow of Mordor are exploratory stress tests, not promised playable.
