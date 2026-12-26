# Chromium M136 (`136.0.7103.187`) for Windows NT 3.5 (Build 782) ARM64

This directory preserves the reproducible source patches and PE32+ import closure manifest for running real modern **upstream Chromium M136 (`136.0.7103.187`: full `chrome.exe` + `chrome.dll` + `chrome_elf.dll`, plus `content_shell`)** natively on our ARM64 port of Windows NT 3.5 (Build 782).

## Preserved Artifacts

- `nt35_patches.diff` — Complete **38-file** patch against BSD-3-Clause Chromium `136.0.7103.187` covering full upstream `//chrome` (`chrome.exe` + `chrome.dll` + `chrome_elf.dll`) and `content_shell`.
- `out_imports_manifest.txt` — Full PE32+ import manifest of the linked ARM64 `chrome.exe`, `chrome.dll`, and `chrome_elf.dll` (**100% resolved on NT 3.5 ARM64 across 108 audited PE32+ binaries**, with **0** imports from `DWrite.dll`, `dcomp.dll`, or `ucrtbase.dll`).

## Key Chromium Patches (`nt35_patches.diff`)

1. **DirectWrite-Free FreeType Text Stack with CJK Fallback (`DWrite.dll` = 0 imports)**:
   - `skia/BUILD.gn`, `skia/ext/font_utils.cc`, `ui/gfx/win/direct_write.cc`, `content/child/dwrite_font_proxy/dwrite_font_proxy_init_impl_win.cc`, `content/child/font_warmup_win.cc`, `third_party/blink/renderer/platform/fonts/font_cache.cc`
   - Uses `SkFontMgr_New_Custom_Directory` scanning `C:\NT\SYSTEM32;C:\Windows\Fonts;C:\CHROME\fonts;C:\CHROMIUM\fonts` with basename deduplication, case-insensitive `onMatchFamily`, and real `onMatchFamilyStyleCharacter` glyph fallback (supporting `NotoSansSC-Regular.ttf` for Simplified Chinese alongside NT 3.5 Latin TrueType fonts).
2. **Pure Win32 GDI Software Compositor & Non-DWM Chrome Frame (`dcomp.dll` = 0 imports)**:
   - `components/viz/service/display_embedder/software_output_device_win.cc`: forces `SoftwareOutputDeviceWinDirect` (`CreateDIBSection` + `BitBlt`) unconditionally.
   - `chrome/browser/ui/views/frame/browser_desktop_window_tree_host_win.cc`: uses `OpaqueBrowserFrameView` (`CUSTOM_DRAWN`) cleanly when DWM is unavailable.
   - `ui/gl/init/gl_initializer_win.cc`, `ui/gl/init/gl_factory_win.cc`, `gpu/ipc/service/gpu_init.cc`, `gpu/ipc/service/gles2_command_buffer_stub.cc`, `gpu/ipc/service/gpu_channel_manager.cc`, `gpu/ipc/service/webgpu_command_buffer_stub.cc`, `gpu/command_buffer/service/BUILD.gn`, `gpu/command_buffer/service/shared_image/d3d_image_*`: cleanly supports `--use-gl=disabled` (`kGLImplementationDisabled`) on Windows without D3D/ANGLE/DirectComposition, including WebGL/WebGPU null-surface and null-decoder guards.
3. **Full Chrome Single-Process Runtime Defaults & Static CRT**:
   - `chrome/app/chrome_main_delegate.cc` & `content/shell/app/shell_main_delegate.cc`: appends `--single-process --no-sandbox --disable-gpu --disable-gpu-compositing --disable-software-rasterizer --disable-accelerated-2d-canvas --use-gl=disabled --disable-quic --no-zygote --lang=zh-CN --disable-features=RemoveRedirectionBitmap,CalculateNativeWinOcclusion,AudioServiceOutOfProcess` automatically so `C:\CHROME\chrome.exe` launches directly with zero CLI flags from Program Manager and uses TCP/HTTP2 cleanly under QEMU SLIRP.
   - `content/browser/browser_main_loop.cc`, `content/browser/renderer_host/media/audio_service_listener.cc`, `content/browser/renderer_host/media/media_devices_manager.cc`, `services/audio/service.cc`: guards out-of-process audio service remote-client calls under `--single-process`.
   - `base/memory/discardable_memory_allocator.cc`: heap-backed `base::NoDestructor` fallback allocator when `GetInstance()` is called before `SetInstance()` in `--single-process` mode.
   - `chrome/chrome_elf/chrome_elf_main.cc`, `chrome/install_static/user_data_dir.cc` (`C:\CHROME\UserData`), `chrome/browser/process_singleton_win.cc` (without `Local\` prefix), `components/os_crypt/sync/os_crypt_win.cc` (HKDF fallback without DPAPI), `chrome/browser/ui/startup/bad_flags_prompt.cc`, `chrome/app/main_dll_loader_win.cc` (skip `PreReadFile`).
   - `base/win/windows_version.cc`, `base/allocator/partition_allocator/.../allocator_shim_default_dispatch_to_winheap.cc`, `build/config/win/BUILD.gn`: reports Windows 10.0.19045 fallback, uses static CRT `/MT` and WinHeap dispatch, and disables V8 sandbox / Dawn.
4. **macOS Host → Win_Arm64 Cross-Compile Toolchain Glue**:
   - `build/vs_toolchain.py`, `build/config/apple/sdk_info.py`, `build/mac/find_sdk.py`: enables building `target_os = "win"`, `target_cpu = "arm64"` on Apple Silicon macOS with an `xwin`-staged Windows SDK/CRT.

## Exact Cross-Compile GN Arguments (`args.gn`)

```gn
target_os = "win"
target_cpu = "arm64"
is_debug = false
is_component_build = false
symbol_level = 0
blink_symbol_level = 0
v8_symbol_level = 0
optimize_for_size = true
v8_enable_sandbox = false
use_partition_alloc_as_malloc = false
enable_backup_ref_ptr_support = false
enable_nacl = false
enable_widevine = false
use_kerberos = false
enable_mdns = false
enable_vr = false
skia_use_dawn = false
treat_warnings_as_errors = false
fatal_linker_warnings = false
dawn_use_built_dxc = false
```

## Staging & Running Inside Windows NT 3.5 ARM64

### 1. Build the 1.5 GB Shipping Disk Image & 3 GB RAM UTM Bundle
`arm64_port/build_nt35.py` auto-detects `dist_chrome` (or pass `--chrome-dir <dir>` and `--fonts-dir <dir>` for an open-source CJK `.ttf` font):

```bash
python3 arm64_port/build_nt35.py \
    --chrome-dir /path/to/dist_chrome \
    --fonts-dir /path/to/dist_fonts
```

When full Chrome is staged:
- Disk image `arm64_port/build/nt35-arm64.img` is built at **1536 MB** (`FAT32`, `spc=8` / 4 KB clusters).
- Runtime bundle is staged to `C:\CHROME\` (`chrome.exe`, `chrome.dll`, `chrome_elf.dll`, `icudtl.dat`, `*.pak`, `locales\`, `CHROME_ICON.DLL`, `UserData\`, `fonts\`).
- Program Manager's `Main` group displays a clickable 32×32 **Chrome** icon launching `C:\CHROME\chrome.exe`, and `C:\NT\SYSTEM32\CHROME.CMD` is installed on `PATH`.
- UTM bundle is configured with **3072 MB RAM**, `virtio-ramfb`, `virtio-keyboard-pci`, `virtio-tablet-pci`, and `virtio-net-pci`.

### 2. PE32+ Import Closure Audit & Automated E2E Verification
```bash
python3 arm64_port/tools/test_ui.py \
    --audit-pe-only \
    --extra-pe /path/to/dist_chrome/chrome.exe \
    --extra-pe /path/to/dist_chrome/chrome.dll \
    --extra-pe /path/to/dist_chrome/chrome_elf.dll \
    --check-delayload
```
