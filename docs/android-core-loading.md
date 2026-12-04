# Loading a custom core in Android RetroArch

## Debug with RetroArch's own log
- Enable Settings → Logging → Log to File, try loading the core, then read the newest log:
  `adb shell "cat /storage/emulated/0/RetroArch/logs/<latest>.log" | grep -i "error\|fail\|core"`
- Look for `dlopen` errors; they name the problem. `adb logcat` is noisy and usually misses them.
- RetroArch shows nothing in the UI when a core fails to load: "Load Core" just doesn't turn into "Unload Core".

## Build
- Link C++ statically (`APP_STL := c++_static` in `libgambatte/libretro/jni/Application.mk`). With `c++_shared` the load fails with `dlopen failed: library "libc++_shared.so" not found`, because RetroArch doesn't ship it.
- Match the device ABI (arm64-v8a on modern devices); check with `file <core>.so`.

## Install
- On Android 10+, cores in shared storage (`/storage/emulated/0/`) fail with namespace errors. Install with Load Core → "Install or Restore a Core", which copies into `/data/user/0/<package>/cores/`. adb can't list that folder.
- To install side by side with stock Gambatte, rename the `.so` but keep the `_libretro_android.so` suffix (e.g. `gambatte_layers_libretro_android.so`). An `.info` file only changes the display name (`display_name`, `corename`).
