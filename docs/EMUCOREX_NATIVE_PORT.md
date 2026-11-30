# EmuCoreX native PS2 integration — engineering notes

Status: research checkpoint only. This document does not claim that an EmuCoreX core has been ported or that a playable build exists.

## Target

Integrate the EmuCoreX/PCSX2 Android runtime into Lemuroid as a first-class PS2 execution backend, while retaining the existing ARMSX2 backend as a selectable fallback. The intended LemuroidCores module name is `lemuroid_core_emucorex`.

## Source pin audited

- Repository: https://github.com/sashkinbro/EmuCoreX
- Audited branch: `main`
- Audited commit: `8baf362906ffb2df2e3a336b71a78ba449dc5c2f`
- Android native build entry: `app/src/main/cpp/ARM_ANDROID/CMakeLists.txt`
- Android runtime API: `app/src/main/cpp/ARM_ANDROID/include/emucorex/android_runtime.h`
- PCSX2 bridge: `app/src/main/cpp/ARM_ANDROID/src/runtime/upstream_vm_bridge.cpp`

Do not track a moving upstream branch in a release build. Any vendored source or submodule must be pinned to an immutable commit and reviewed for license notices.

## Findings that affect the port

1. EmuCoreX is not a Libretro core. Its Android runtime exposes an application-specific C++ API and JNI integration.
2. The runtime owns VM lifecycle and threading: initialize, start VM, pause, resume, shutdown, change disc, save/load state, and pad input.
3. Rendering is coupled to Android native-window/surface lifecycle. The runtime exposes `SetNativeSurface` and `ClearSurface`, including a surface-generation value.
4. The bridge also exposes settings, performance metrics, memory-card operations, and game metadata. These need a Lemuroid-owned adapter rather than a copied EmuCoreX Compose/UI layer.
5. The CMake entry requires a separate clean PCSX2 checkout at `app/src/main/cpp/PCSX2`, plus Oaknut headers and PCSX2 third-party dependencies. It verifies selected PCSX2 v2.8.0 files by SHA-256 and configures Vulkan/OpenGL for Android.
6. The EmuCoreX repository does contain the full vendored PCSX2 source tree under `app/src/main/cpp/pcsx2` (lowercase), and `.gitmodules` is empty. However, the Android CMake and Gradle files refer to `app/src/main/cpp/PCSX2` (uppercase). On case-sensitive Linux/Android build hosts these paths do not resolve as written. The port must normalize this path in our own vendored layout or apply a reviewed upstream fix before attempting a build. Do not assume the source tree is absent.
7. The existing ARMSX2 module is a Play Dynamic Feature module carrying a Libretro shared library. Reusing its Libretro loader for EmuCoreX would be incorrect.

## Required integration design

### Native layer

- Vendor or fetch the exact PCSX2 source revision required by the audited EmuCoreX CMake configuration.
- Reconcile EmuCoreX's adapted PCSX2 files with the clean upstream PCSX2 tree using the upstream commit and file-hash checks as guardrails.
- Build an Android ARM64 shared library with a dedicated JNI boundary owned by this project.
- Keep the runtime independent of EmuCoreX's application package, Compose UI, Firebase, and app-specific callbacks.
- Implement deterministic surface attach/detach, VM start/stop, pause/resume, audio routing, controller input, and error reporting.
- Keep BIOS and game images user-provided; do not bundle copyrighted firmware or game data.

### Lemuroid adapter

- Implement a dedicated dynamic-feature module, separate from `lemuroid_core_armsx2`.
- Integrate a PS2 session route in the Lemuroid app because the current Libretro core contract cannot directly represent this runtime.
- Map Lemuroid game launch, activity lifecycle, display surface, audio focus, controller events, and save-state actions to the native runtime.
- Preserve ARMSX2 as a fallback and avoid changing other systems.
- Add explicit capability checks so unsupported devices fail gracefully instead of crashing.

### Device profiles

Profiles are policy presets, not promises of a fixed frame rate:

- **Leve:** native resolution, conservative renderer defaults, reduced optional effects, bounded background work.
- **Equilíbrio:** balanced internal resolution and graphics settings.
- **Pesado:** higher rendering quality and optional enhancements when the GPU/thermal budget allows.

Detect Adreno and Mali using Android GPU/device capabilities, but retain a safe fallback for unknown GPUs. The Galaxy M23 (Snapdragon 750G / Adreno 619) must be treated as a low-to-mid-range compatibility target; 60 FPS cannot be guaranteed across PS2 titles.

## Port sequence and acceptance gates

1. **Dependency closure:** identify exact PCSX2 source commit, all required submodules/third-party libraries, generated resources, and license obligations. No integration code until the dependency graph is reproducible.
2. **Standalone native build:** produce the ARM64 native library in a minimal Android test harness, without EmuCoreX's app UI.
3. **Runtime validation:** boot BIOS and one legally dumped game; verify surface recreation, audio, touch/gamepad input, pause/resume, and clean shutdown.
4. **Lemuroid session adapter:** integrate launch and lifecycle into Lemuroid without routing through Libretro.
5. **Regression:** verify ARMSX2 and non-PS2 systems are unchanged.
6. **Performance:** profile CPU/GPU/memory and thermals on Mali and Adreno devices; only then tune the three profiles.
7. **Release:** build APK/AAB, run install/launch smoke tests, and publish only after the above gates pass.

## Additional audit: source-tree path blocker

At audited commit `8baf362906ffb2df2e3a336b71a78ba449dc5c2f`:

- The complete PCSX2 tree is present at `app/src/main/cpp/pcsx2/` (lowercase).
- `app/src/main/cpp/ARM_ANDROID/CMakeLists.txt` defaults `PCSX2_UPSTREAM_DIR` to `../PCSX2` (uppercase) and checks for `pcsx2/VMManager.h` below that directory.
- `app/src/main/cpp/CMakeLists.txt` adds the Android subdirectory but does not normalize the directory name.
- `app/build.gradle.kts` also references `src/main/cpp/PCSX2/...` for SDL ProGuard rules, PCSX2 assets, and SDL Java sources.
- `app/src/main/cpp/pcsx2/.gitmodules` is empty; the vendored tree is not populated by a submodule.

This is a case-sensitive path mismatch and must be resolved before trusting a Linux CI build of the upstream project. The integration should use a controlled source staging step or a minimal reviewed path correction; do not blindly rename large source trees or alter upstream history.

## Reproducible native validation workflow

A manual GitHub Actions workflow was added at `.github/workflows/emucorex-native-validation.yml` on the `dimm/emucorex` branch. It:

- checks out the immutable EmuCoreX commit above;
- copies the lowercase vendored `pcsx2` directory to the uppercase `PCSX2` path only inside the temporary CI workspace (does not rewrite upstream or vendor a second copy into this repository);
- verifies the required Oaknut header, seven prebuilt static libraries, and three PCSX2 v2.8.0 SHA-256 guard files;
- attempts both 4 KiB and 16 KiB ARM64 native builds using the upstream Gradle/CMake configuration;
- uploads the resulting `.so` files for seven days if both builds succeed.

The workflow is manual (`workflow_dispatch`) to avoid expensive native builds on documentation commits. It has been committed but has not yet been dispatched or run, so build success is not claimed.

## Current status

- This branch remains an engineering checkpoint.
- The PCSX2 source, Oaknut headers, required static libraries, and patch archive are present in the pinned upstream tree.
- The Linux case mismatch is handled in an isolated CI workspace by a deterministic copy step.
- A reproducible ARM64 4 KiB/16 KiB native validation workflow is committed but not yet executed.
- No native source has been copied into Lemuroid.
- No EmuCoreX JNI bridge has been integrated into Lemuroid.
- No APK/AAB, tag, or release has been produced.
