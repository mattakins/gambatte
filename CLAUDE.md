# gambatte-layers

Fork of the Gambatte libretro core with layer alpha/depth buffer features for parallax (`LAYER-BUFFER-API.md`, `PARALLAX-IMPLEMENTATION.md`). Branch `depth` adds the depth buffer API. The Android build outputs `gambatte_layers_libretro_android.so`.

## Rules
- Keep `APP_STL := c++_static`; Android RetroArch doesn't ship `libc++_shared.so`.
- When a core won't load on Android, read RetroArch's own log file first, not `adb logcat`. Steps: `docs/android-core-loading.md`.
