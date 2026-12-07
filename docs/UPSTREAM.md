# Upstream registry

Application baseline: [The412Banner/Bannerlator](https://github.com/The412Banner/Bannerlator) at `cf0ec0d4f9cc94d3735ad7c9c30c55c0e7977cd0`, README version 3.3.1. Original README retained byte-for-byte in BANNERLATOR_ORIGINAL.md. Original notices and LICENSE unchanged.

| Source | Role | Revision / status |
|---|---|---|
| [The412Banner/proton-wine](https://github.com/The412Banner/proton-wine) | Primary Bionic Wine/Proton candidate | Pin after audit |
| [The412Banner/Nightlies](https://github.com/The412Banner/Nightlies) | Component build/WCP recipes | Pin after audit |
| [The412Banner/winlator-contents](https://github.com/The412Banner/winlator-contents) | Catalog and base assets | ImageFS base-assets-v1 SHA below |
| [Azkali/proton-arm64-a57](https://github.com/Azkali/proton-arm64-a57) | ARMv8.0 port reference, not drop-in Android binaries | Verify patches/revision |
| [FEX-Emu/FEX](https://github.com/FEX-Emu/FEX) | FEX JIT and ARM64EC | Pin matching Bionic revision |
| [ptitSeb/box64](https://github.com/ptitSeb/box64) | x86-64 fallback/experimental EC | Pin after audit |
| [utkarshdalal/GameNative](https://github.com/utkarshdalal/GameNative) | Bionic lineage/integration | Pin relevant commits |
| [GameNative/proton-wine](https://github.com/GameNative/proton-wine) | Bionic build reference | Verify exact source/revision |
| [doitsujin/dxvk](https://github.com/doitsujin/dxvk) | DX graphics translation | Pin compatible revision |
| [pythonlover02](https://github.com/pythonlover02) | DXVK-Sarek lineage per upstream README | Locate precise source/tag |
| [HansKristian-Work/vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) | D3D12 | Pin after audit |
| [Mesa](https://gitlab.freedesktop.org/mesa/mesa) | Turnip/Freedreno | Pin after A610 capability audit |
| [The412Banner/Banners-Turnip](https://github.com/The412Banner/Banners-Turnip) | Android driver recipes | Pin after audit |
| [DadSchoorse/vkBasalt](https://github.com/DadSchoorse/vkBasalt) | Existing Git submodule | Inherited gitlink; inspect before changing |

ImageFS from app/build.gradle: base-assets-v1/imagefs.tar.zst, SHA-256 `7838756e6a05c91afff68f4bf12aa2780f815877753f8dd354e203e99b9caf8a`.

Candidate/reference entries are not adopted or independently validated. Before importing, record URL, exact commit, license, patch series, toolchain, build command, artifact hash and validation. Do not copy Linux/glibc binaries into Bionic without ABI verification. Steam Frame and LSE-Emu are excluded from active work; reconsider instruction trapping only for necessary non-rebuildable Bionic binaries.

Stage 1: [JavaSteam](https://github.com/joshuatam/JavaSteam) gamenative-latest observed at `433f2ad15c36d5e690a4fe77401ec3f6b960641e`; CI checkout pinned. Other dependencies still require audit.
