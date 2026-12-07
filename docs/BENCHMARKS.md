# Benchmark protocol

Reference hardware: Snapdragon 685, Adreno 610, 6 GB RAM, Android 15/HyperOS. Record exact OS, Vulkan driver/extensions, page size, runtime version and artifact hash.

Use identical game version/save/scene, resolution, graphics, driver and settings in A/B builds. Record thermal state, charging, background load, duration and warm/cold shader cache. Repeat at least three times where practical; report median/variability, FPS, frame time p50/p95/p99, memory (PSS/RSS where available), crashes and visual defects.

Suggested progression: classic DOOM/POSTAL, The Witcher Enhanced Edition, Venetica, Blades of Time, The Witcher 2; Ryse: Son of Rome and Shadow of Mordor as exploratory stress tests. Record failure to launch separately, not zero FPS.

| Build / commit | Game / scene | Settings / runtime | FPS / frame time | Memory / thermal | Result |
|---|---|---|---|---|---|
| Not tested | — | — | — | — | Pending baseline |

No measured performance gains yet.

## Baseline #1 — initial smoke test (2026-12-07)

- Source: `5af77785698ab55d01e1f39aa4e7bfb4a1377cca`; [CI run](https://github.com/Lord-Drakin/Nexus/actions/runs/47891567142) succeeded.
- Target-device installation/setup: user reports completing the requested checks except launching a game (self-reported, no logs independently inspected).
- Game launch and performance: not tested; deliberately deferred. No FPS, memory, stability or ISA compatibility result can be inferred.
- APK signed with an ephemeral test key; persistent signing remains pending. Preserve game/save data before changing signing identity.
