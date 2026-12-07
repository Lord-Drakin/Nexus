# Benchmark protocol

Reference hardware: Snapdragon 685, Adreno 610, 6 GB RAM, Android 15/HyperOS. Record exact OS, Vulkan driver/extensions, page size, runtime version and artifact hash.

Use identical game version/save/scene, resolution, graphics, driver and settings in A/B builds. Record thermal state, charging, background load, duration and warm/cold shader cache. Repeat at least three times where practical; report median/variability, FPS, frame time p50/p95/p99, memory (PSS/RSS where available), crashes and visual defects.

Suggested progression: classic DOOM/POSTAL, The Witcher Enhanced Edition, Venetica, Blades of Time, The Witcher 2; Ryse: Son of Rome and Shadow of Mordor as exploratory stress tests. Record failure to launch separately, not zero FPS.

| Build / commit | Game / scene | Settings / runtime | FPS / frame time | Memory / thermal | Result |
|---|---|---|---|---|---|
| Not tested | — | — | — | — | Pending baseline |

No measured performance gains yet.
