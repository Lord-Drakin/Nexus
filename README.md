# Nexus

**A Bannerlator fork targeting ARMv8.0-A and Snapdragon 685.**

Nexus is an independent experimental Android project focused on the native Bionic Windows compatibility stack for older ARM64 devices. Reference hardware: Snapdragon 685, Adreno 610, 6 GB RAM, Android 15 (HyperOS).

**Status:** upstream baseline; ARMv8.0 runtime changes and device benchmarks are not yet implemented or validated. No Nexus release is claimed.

## Goals

- ARMv8.0-A compatibility across Bionic ARM64EC Wine/Proton and matching FEXCore.
- Preserve x86-64/Box64 fallback, GOG integration, controls and game saves.
- Reduce measured CPU, GPU and memory overhead through implementation changes, not presets.
- Prioritize older Windows games; use Ryse: Son of Rome and Middle-earth: Shadow of Mordor as stress tests.
- No root requirement. Steam Frame/Linux Steam ARM64 porting is out of scope.

## Documentation

- [Project scope](PROJECT.md)
- [Development rules](AGENTS.md)
- [Roadmap](ROADMAP.md)
- [Upstream dependencies](docs/UPSTREAM.md)
- [ARMv8.0 integration](docs/ARMV8.md)
- [Build audit](docs/BUILD.md)
- [Benchmarks](docs/BENCHMARKS.md)
- [Archived original README](docs/BANNERLATOR_ORIGINAL.md) — original relative links resolve at the [pinned upstream snapshot](https://github.com/The412Banner/Bannerlator/blob/cf0ec0d4f9cc94d3735ad7c9c30c55c0e7977cd0/README.md).

## Credits and license

Forked from [The412Banner/Bannerlator](https://github.com/The412Banner/Bannerlator), descended from Winlator, cmod, Bionic and Star. Original authors retain their credits and copyrights. Nexus is independent of the separate Nexus Xbox backend.

GPL-3.0 as a combined project; see [LICENSE](LICENSE), [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md) and the original notices. Individual components retain their licenses. Experimental software; use at your own risk.
