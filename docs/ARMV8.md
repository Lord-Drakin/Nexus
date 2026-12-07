# ARMv8.0 integration

Use ARMv8.0-A as minimum native ISA, Cortex-A73/A53-class tuning as an experiment. Build with appropriate Bionic NDK or Windows ARM64EC cross toolchain; not interchangeable. Do not globally replace architecture flags. Audit host ELF, PE DLLs, FEX-generated ARM instructions, helper libraries and dependencies.

1. Measure device CPU HWCAP/HWCAP2, page size, Vulkan API/extensions. Capture original runtime versions and logs; identify SIGILL instruction/PC if present.
2. Audit build flags and disassembly for unconditional LSE, RCpc and later instructions. Keep correctly guarded runtime-dispatched paths. Consider -march=armv8-a, appropriate -mtune, and supported outlined atomics or LL/SC; verify compiler behavior.
3. Review FEX host-feature detection and JIT atomics, memory ordering and exception handling. Validate matching PE/Unixlib and ARM64EC ABI boundaries.
4. Build and test Proton/Wine and FEX as a pair. Test x86 and x64 programs, threads/atomics, exceptions, D3D9/D3D11, OpenGL and representative games.
5. Integrate versioned WCP artifacts via existing loader; retain fallback and rollback. Compare performance only after correctness.
6. Profile A610 using its real Vulkan feature set. Investigate synchronization, shader translation, memory traffic and frame presentation; never advertise unsupported features.

ARMv8.0 compatibility is not itself an FPS optimization. No implementation or target hardware validation yet.
