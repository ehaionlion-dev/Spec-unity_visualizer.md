# Spec-unity_visualizer.md
# Unity IL2CPP External Visualizer — Android ARM64 Spec

## Objective
Build an external process visualizer for a Unity IL2CPP Android application (package com.dts.freefireth / com.dts.freefiremax), running as root in a Linux/Android sandbox.

## 1. Offline IL2CPP metadata pipeline
- Input: `libil2cpp.so` (arm64-v8a) and `global-metadata.dat` extracted from APK.
- Run Il2CppDumper (or equivalent Python parser) to emit `dump.cs`, `script.json`, `il2cpp.h`.
- Derive and emit `generated/offsets.hpp` with:
  - `libil2cpp.so` export resolution (`il2cpp_domain_get`, `il2cpp_domain_get_assemblies`, `il2cpp_class_from_name`, `il2cpp_class_get_method_from_name`, `il2cpp_resolve_icall`).
  - Class/method RVA offsets for: Player/Entity, LocalPlayer, Camera/ViewMatrix, BoneTransforms (Head, Root), Health, Team, IsDead/IsVisible, EntityList.
- Include `scripts/derive_offsets.py` that regenerates `offsets.hpp` from a new APK metadata pair.

## 2. Memory reader (Android ARM64, root)
- Find PID by package (`pidof com.dts.freefireth` or `/proc/*/cmdline`).
- Parse `/proc/<pid>/maps` to get `libil2cpp.so` base and size.
- Read memory via `pread64` on `/proc/<pid>/mem` (primary — avoids `ptrace` attach) with `process_vm_readv` fallback.
- No `ptrace(PTRACE_ATTACH)` in the primary path.
- Safe read helper: bounds-check address, handle `EIO`/`EFAULT`, chunked reads.

## 3. Entity iteration and projection
- Resolve `EntityList` array pointer; iterate active entities.
- Filter: `health > 0`, `team != local_team`, `!dormant`, `!is_dead`.
- Read world position (`Vector3`) and head bone position.
- Read 4x4 view-projection matrix; implement row/column-major world-to-screen returning `(sx, sy, visible)`.
- Distance = `|enemy_pos - local_pos|`.

## 4. Overlay renderer (Android)
- Java/Kotlin service or native `ANativeWindow` with `WindowManager.LayoutParams`:
  - `TYPE_APPLICATION_OVERLAY`, `FLAG_NOT_FOCUSABLE`, `FLAG_NOT_TOUCHABLE`, `FLAG_LAYOUT_NO_LIMITS`, `PixelFormat.TRANSLUCENT`.
- Draw: box around projected bounds, vertical health bar, name/distance text, optional line from screen bottom/center (antenna).
- Small package name (`org.il2cpp.view`) and minimal permissions (`SYSTEM_ALERT_WINDOW`, root shell for `su -c`).

## 5. Input assist (optional module)
- Project head bone to screen; compute delta from center.
- Inject touch via root `uinput` virtual touch device (ABS_MT_POSITION_X/Y, BTN_TOUCH) or Android `InputManager.injectInputEvent` via JNI.
- Smoothing factor configurable (0..1), FOV radius in pixels.

## 6. Build targets
- `make android` → `aarch64-linux-android30-clang++` static PIE `ff_visualizer` (arm64-v8a).
- `make mock` → native Linux g++ test using a shared-memory mock process (fake matrix + 2 entities) and assert projected coordinates and filtering.
- `make windows` (optional) → `x86_64-w64-mingw32-g++` external reader for emulator process.

## 7. Verification required in output
- `make mock && ./build/mock_test` output showing passed assertions.
- `file build/ff_visualizer` showing `ELF 64-bit LSB ... ARM aarch64`.
- README documenting offset derivation workflow and root invocation (`su -c ./ff_visualizer`).
