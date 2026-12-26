# NT 3.5 ARM64 Port & Real Chromium M136 (Chrome UI) Bringup Toolkit

**Cleanroom ARM64 UEFI Bootloader, VirtIO Kernel Drivers, Embedded lwIP 2.2.1 TCP/IP Stack, Modern Win32/Winsock2/CNG/COM Compatibility Layer, Full Upstream Chromium M136 (`136.0.7103.187`: `chrome.exe` + `chrome.dll` + `chrome_elf.dll`) FreeType+GDI Port Patches, and Automated QEMU/UTM Verification Tooling for Windows NT 3.5 (Build 782) on AArch64.**

**面向 Windows NT 3.5 (Build 782) ARM64 移植与完整上游 Chromium M136（真实多标签 Chrome 浏览器 UI：`chrome.exe` + `chrome.dll` + `chrome_elf.dll`）原生运行的纯净室（Cleanroom）开源工具集：包含 ARM64 UEFI 引导器、VirtIO 全套内核驱动、lwIP 2.2.1 TCP/IP 协议栈、Win32/Winsock2/CNG/COM 现代兼容层、Chromium M136 无 DirectWrite/DirectComposition 补丁、中文字体回退支持，以及完整的 QEMU/HVF & UTM 自动化测试框架。**

---

> [!IMPORTANT]
> ### Legal & Copyright Notice / 版权与法律声明
>
> **English:** This repository contains **ONLY** cleanroom original code authored under the [MIT License](./LICENSE), upstream BSD-3-Clause [lwIP 2.2.1](./arm64_port/kernel/lwip/COPYING), BSD-3-Clause [Chromium M136 patches](./arm64_port/chromium/nt35_patches.diff), and self-created icons/screenshots. **ZERO proprietary Microsoft Windows NT source code, SDK headers, compiled OS binaries (`.exe`/`.dll`/`.efi`/`.img`), fonts (`.ttf`/`.fon`), wallpapers (`.bmp`), message-table binaries (`.bin`/`.res`), or NLS tables (`.nls`) are included in this repository.** To run the full build scripts, researchers must independently supply their own external Windows NT 3.5 source tree, open-source CJK fonts (e.g., Noto Sans SC), and Clang/LLD/Chromium toolchains.
>
> **中文：** 本仓库**仅包含**以 [MIT 协议](./LICENSE) 开源的自研纯净室代码、BSD-3-Clause 协议的 [lwIP 2.2.1](./arm64_port/kernel/lwip/COPYING) 协议栈、BSD-3-Clause 协议的 [Chromium M136 源码补丁](./arm64_port/chromium/nt35_patches.diff) 以及自制图标与运行截图。**本仓库不包含任何受 Microsoft 版权保护的 Windows NT 源代码、SDK 头文件、已编译系统二进制文件（`.exe`/`.dll`/`.efi`/`.img`）、字体（`.ttf`/`.fon`）、壁纸（`.bmp`）、消息表二进制（`.bin`/`.res`）或 NLS 数据表（`.nls`）。** 构建脚本仅在本地指向研究者自行准备的外部目录。

---

## Live Showcase: Full Multi-Tab Chrome M136 UI on Windows NT 3.5 ARM64 / 实机运行截图

Real upstream **Chromium M136 (`136.0.7103.187`: `chrome.exe` + `chrome.dll` + `chrome_elf.dll`, Blink + V8 + Skia + BoringSSL + Chromium `net`)** compiled natively to `win/arm64` PE32+ and launched directly by double-clicking the **Chrome** icon in 1994 Windows NT 3.5 Program Manager on Apple Silicon QEMU/HVF & UTM (`1024×768 32bpp`, 3 GB RAM, live VirtIO-Net + lwIP + TLS 1.3 HTTPS + `Noto Sans SC` CJK rendering):

在 Apple Silicon QEMU/HVF 与 UTM 上，直接双击 1994 年 Windows NT 3.5 程序管理器（Program Manager）中的 **Chrome** 图标，零参数原生启动完整 **Chrome M136 多标签浏览器**（支持中文界面、`Noto Sans SC` 简体中文无豆腐块渲染、地址栏裸域名自动升级 TLS 1.3 HTTPS、`Ctrl+T` 多标签页并行浏览、完整运行现代单页应用 **`gemini.google.com/app`**）：

### Featured: Live Google Gemini (`gemini.google.com/app`) + 3 Concurrent Tabs (Gemini + Chinese Wikipedia + Hacker News)
![Chrome M136 running live Google Gemini alongside Chinese Wikipedia and Hacker News across 3 tabs on Windows NT 3.5 ARM64](docs/screenshots/05_chrome_gemini_3tabs.png)

> **Key `gemini.google.com` stability & networking fixes (synced in [`nt35_patches.diff`](./arm64_port/chromium/nt35_patches.diff)):**
> - **`AudioServiceOutOfProcess` single-process guard**: Disables `AudioServiceOutOfProcess` in NT 3.5 defaults, enforces `--single-process` checks in `BrowserMainLoop`, `AudioServiceListener`, and `MediaDevicesManager`, and guards `audio::Service::BindDeviceNotifier` / `BindLogFactoryManager` against in-process mismatch crashes.
> - **WebGL / WebGPU software null-deref guards (`--use-gl=disabled`)**: Early `ContextResult::kFatalFailure` returns in `GLES2CommandBufferStub::Initialize` and `GpuChannelManager::GetSharedContextState` when `default_offscreen_surface()` is null, plus a null `decoder_context()` check in `~WebGPUCommandBufferStub()`.
> - **`--disable-quic` default**: Appended in `ChromeMainDelegate` and `ShellMainDelegate` so HTTPS subresources use TCP/HTTP2 cleanly under QEMU SLIRP without UDP/443 QUIC stalls.
> - **64-bit NT heap tail-slot fix (external NT tree note)**: Fixes 64-bit `HEAP_UNCOMMITTED_RANGE` (24-byte entries on 4 KB pages) so a partial 16-byte tail slot at `+0xFF0` is never enqueued across an adjacent uncommitted page boundary, alongside 64-bit pointer cast widening for >4 GB heap segments.

### 1. Classic 1994 Program Manager (`Main` Group) with Clickable Chrome Icon
![Program Manager Main group showing crisp 32x32 Chrome icon on Row 1](docs/screenshots/01_progman_chrome_icon.png)

### 2. Double-Click Launch -> Authentic Chrome M136 UI (Tab Strip `新标签页`, Omnibox, Chinese New Tab Page)
![Authentic Chrome M136 browser UI launched directly via double-click on NT 3.5 ARM64](docs/screenshots/02_chrome_launched_ui.png)

### 3. Live Chinese HTTPS: `zh.wikipedia.org/wiki/Windows_NT_3.5` (Bare-Domain Auto-HTTPS + Crisp `Noto Sans SC`, Zero Tofu Boxes)
![Chrome M136 rendering live Chinese Wikipedia Windows NT 3.5 over TLS 1.3 with Noto Sans SC](docs/screenshots/03_chrome_zh_wikipedia.png)

### 4. Multi-Tab Browsing (`Ctrl+T`): Tab 1 Chinese Wikipedia + Tab 2 Live HTTPS Hacker News
![Dual-tab Chrome M136 running Tab 1 Chinese Wikipedia and Tab 2 live HTTPS Hacker News on NT 3.5 ARM64](docs/screenshots/04_chrome_second_tab_hn.png)

<details>
<summary><b>Earlier Phase 3 Engine Verification Screenshots (`content_shell` inside classic NT 3.5 window chrome) / Phase 3 引擎验证截图</b></summary>

- **English Wikipedia (`https://en.wikipedia.org/wiki/Windows_NT_3.5`) over TLS 1.3**:
  ![Chromium M136 rendering live HTTPS Wikipedia Windows NT 3.5 on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_https_wikipedia_nt35.png)
- **Hacker News (`https://news.ycombinator.com/`) over TLS 1.3**:
  ![Chromium M136 rendering live HTTPS Hacker News on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_https_hackernews.png)
- **Interactive HTML5 / CSS3 / SVG / Canvas2D / V8 + VirtIO Mouse Wheel & Keyboard Verification**:
  ![Chromium M136 local interactive DOM click, scroll, and typing verification on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_local_interactive.png)

</details>

---

## Architecture Breakdown / 核心架构总览

### 1. UEFI ARM64 Bootloader & MMU Trampoline (`arm64_port/boot/`)
- **`bootaa64.c` / `trampoline.S` / `efi_types.h`**: Freestanding `BOOTAA64.EFI` OS loader for QEMU ARM64 `virt` and UTM.
  - Parses GPT/FAT32 ESP, loads `NTOSKRNL.EXE`, `HAL.DLL`, NLS codepage tables, `SYSTEM` registry hive, and boot volume binaries.
  - Relocates PE32+ AArch64 images, binds kernel/HAL imports, constructs `LOADER_PARAMETER_BLOCK` + ARC configuration tree + UEFI GOP framebuffer descriptor.
  - Builds 3-level 4 KB AArch64 translation tables (KSEG0 direct map for first 512 MB + high-memory physical page support up to 4 GB), cleanly calls `ExitBootServices`, flushes D-cache/TLB in `trampoline.S`, and transfers execution to `KiSystemStartup`.

### 2. ARM64 Kernel ABI, Memory/VAD, PE32+, Win64 TEB & SEH (`arm64_port/gen/`, `arm64_port/kernel/`, `arm64_port/user/`)
- **Cleanroom Clang ARM64 Prelude (`gen/inc/arm64_compat.h`)** & **Freestanding Kernel CRT (`kernel/arm64_crt.c`)** supporting NT-specific `%Z`, `%wZ`, and `%ws` format specifiers.
- **EL0 System Call ABI (`tools/gen_syscalls.py`, `gen/src/usrstubs_arm64.S`, `gen/src/ntdll_syscalls.def`)**: Generates all 187 ARM64 `mov x8, #N; svc #0; ret` user-mode stubs and kernel dispatch tables.
- **Win64 ABI Alignment & Runtime (`user/ntdll_arm64_rt.c`, `user/ntdll_arm64_asm.S`, `user/kernel32_fiber_asm.S`)**:
  - `NtCurrentTeb()` via `TPIDR_EL0` / `x18`, compile-time verified Win64 `TEB.TlsSlots` (`+0x1480`) and `TEB.ReservedForOle` (`+0x1758`) offsets for Chromium `base/win/com_init_util.cc`.
  - Native AArch64 `setjmp` / `_setjmp` / `_setjmpex` / `longjmp` / `RtlCaptureContext` and AAPCS64 fiber context switching (`x19..x30`, `sp`, `d8..d15`, preserving `x18`).
  - UP priority-inversion-safe spinlock backoff (`NtDelayExecution` after 4 `yield`s) so strict-priority UP scheduling never starves lower-priority lock holders.

### 3. Built-in ARM64 Kernel Drivers (`arm64_port/kernel/`)
| Component | Files | Capabilities / 功能说明 |
|---|---|---|
| **VirtIO 1.0 Bus** | `virtio_bus.{c,h}` | Shared PCIe ECAM & VirtIO-MMIO discovery, deduplicated `MmMapIoSpace` mappings, GIC SPI interrupt sharing (`highmem=on` & `highmem=off`). |
| **Storage & FAT32** | `virtio_blk.{c,h}`, `fat32_fs.{c,h}`, `bootvol_fs.c` | Persistent read/write/flush 512B sector I/O + VFAT LFN/8.3 FAT32 filesystem mounted on `\Device\Harddisk0\Partition1` (`C:`). |
| **Display Framebuffer** | `video_fb.c` | Linear 1024×768 32bpp UEFI GOP framebuffer (`\Device\Video0` / `\DosDevices\DISPLAY1`) implementing `IOCTL_VIDEO_*` + EL0 FB mapping. |
| **Keyboard & Tablet/Mouse** | `virtio_input.{c,h}` | VirtIO-PCI (`1AF4:1052`) & MMIO input driver exposing `\Device\KeyboardClass0` and `\Device\PointerClass0` with async `STATUS_PENDING` IRPs, cancel routines, and Linux evdev → PS/2 Set 1 translation. |
| **Hardware CSPRNG** | `virtio_rng.{c,h}` | VirtIO-RNG (`1AF4:1005`/`1044`) + kernel ChaCha20-DRBG exposing `\Device\Arm64Rng` (`\\.\Arm64Rng`) for BoringSSL TLS 1.3 entropy. |
| **TCP/IPv4 Network Stack** | `virtio_net.{c,h}`, `arm64_net_drv.c`, `arm64_net_ioctl.h`, `lwip/` | VirtIO-Net NIC driver + embedded **lwIP 2.2.1** (DHCP, ARP, IPv4, ICMP, UDP, TCP, DNS) exposing `\Device\Arm64Net` with priority-13 worker thread and native overlapped IRP/IOCP completion. |
| **Named Pipes** | `npfs_lite.{c,h}` | Lightweight Named Pipe File System (`\Device\NamedPipe` / `\DosDevices\PIPE`) supporting `CreatePipe` and Chromium IPC. |

### 4. Modern Win32 / Winsock2 / CNG / COM Compatibility Layer (`arm64_port/user/`, `build_compat_dlls.py`, `build_net_dlls.py`)
- **Winsock 2.2 & Networking**:
  - `ws2_32_arm64.{c,def}` (pinned exact Windows ordinals): Every `SOCKET` is a real NT kernel handle to `\Device\Arm64Net` (`FILE_FLAG_OVERLAPPED`), natively supporting `CreateIoCompletionPort`, overlapped `WSARecv`/`WSASend`/`WSARecvFrom`/`ConnectEx`/`AcceptEx`, `select`/`WSAPoll`, `getaddrinfo`, and `WSCEnumProtocols`.
  - `wsock32_arm64.{c,def}`, `dnsapi_arm64.{c,def}`, `iphlpapi_arm64.{c,def}` (exact Win64 `IP_ADAPTER_ADDRESSES_LH` / `FIXED_INFO` / `GetIfTable2` layouts for Chromium `net`).
- **CNG Cryptography**: `bcryptprimitives_arm64.{c,def}` (`ProcessPrng` → `\\.\Arm64Rng`) and `bcrypt_arm64.{c,def}` (`BCryptGenRandom`, SHA-256).
- **Full Chrome Win10+ Win32 API Shims**:
  - `ntdll_arm64_rt.c`: `NtOpenKeyEx` / `ZwOpenKeyEx`, 64-bit safe resource lookup helpers, Win64 TEB offset static assertions.
  - `kernel32_compat.c`: `SRWLock`, `ConditionVariable`, `InitOnceExecuteOnce`, `WaitOnAddress` / `WakeByAddressAll`, Fibers, FLS, ThreadPool, `GetTickCount64`, `GetSystemTimePreciseAsFileTime`, UTC timezone & volume/toolhelp APIs, `kernel32_version.rc` (reporting `10.0.19045.0`).
  - `user32_compat.c`: 64-bit safe `Get/SetWindowLongPtrW/A` & `Get/SetClassLongPtrW/A` side-table, monitor/DPI/pointer/raw-input shims.
  - `gdi32_compat.c`: Real premultiplied 32bpp BGRA Porter-Duff Source-Over `GdiAlphaBlend` via `CreateDIBSection` + `BitBlt` for Skia/Viz software compositing.
  - `advapi32_compat.c`, `shell32_compat.c`, `winmm_compat.c`, `crtdll_arm64.c`, `user/compat/{crypt32,ole32,oleaut32,shlwapi}_compat.c` (deterministic `LookupAccountName/Sid`, real per-thread `OleTlsData`, `RoInitialize`→`CoInitializeEx`, pinned `OLEAUT32`/`SHELL32`/`SHLWAPI`/`WINSPOOL` ordinals, `CryptProtectData`/cert chain shims), plus 35+ Win10/API-Set compatibility DLLs (`API-MS-WIN-POWER-SETTING-L1-1-0`, `CREDUI`, `CRYPTUI`, `ESENT`, `NDFAPI`, `WINTRUST`, `WINHTTP`, `SECUR32`, `USERENV`, etc.) built by `build_compat_dlls.py`.
- **100% PE32+ Import Closure for Full `chrome`**: **108 PE32+ binaries** (88 DLLs/DRVs/CPLs + 20 EXEs, including `chrome.exe`, `chrome.dll`, and `chrome_elf.dll`) verified with **0 unresolved eager/delayload symbols and 0 base-address overlaps** (see [`arm64_port/chromium/out_imports_manifest.txt`](./arm64_port/chromium/out_imports_manifest.txt)).

### 5. Full Upstream Chromium M136 (`136.0.7103.187`) Port Patches (`arm64_port/chromium/`)
- **`nt35_patches.diff`** (**38 files** against BSD-3-Clause Chromium M136 `//chrome`):
  - **Zero `DWrite.dll` imports**: Replaces DirectWrite with FreeType (`SkFontMgr_New_Custom_Directory` scanning `C:\NT\SYSTEM32;C:\Windows\Fonts;C:\CHROME\fonts;C:\CHROMIUM\fonts` with basename deduplication, case-insensitive matching, and real CJK glyph fallback for `NotoSansSC-Regular.ttf`).
  - **Zero `dcomp.dll` imports**: Forces Win32 GDI `SoftwareOutputDeviceWinDirect` (`CreateDIBSection` + `BitBlt`), `OpaqueBrowserFrameView` (`CUSTOM_DRAWN`) when DWM is off, and cleanly supports `--use-gl=disabled` without D3D/ANGLE (including WebGL/WebGPU software null-deref guards in `GLES2CommandBufferStub`, `GpuChannelManager`, and `~WebGPUCommandBufferStub`).
  - **Full Chrome Single-Process Bringup & Modern SPA Stability**: Heap-backed `NoDestructor` fallback in `DiscardableMemoryAllocator::GetInstance()`, `AudioServiceOutOfProcess` single-process guards (`BrowserMainLoop`, `AudioServiceListener`, `MediaDevicesManager`, `audio::Service`), `chrome_elf` bypass, `C:\CHROME\UserData` default, `ProcessSingleton` without `Local\` prefix, `OSCrypt` HKDF fallback without DPAPI, suppressed `--no-sandbox`/`--single-process` infobar, skipped `PreReadFile`, and automatic `--single-process --no-sandbox --disable-gpu --use-gl=disabled --disable-quic --lang=zh-CN` zero-flag defaults.
  - **Static CRT `/MT` + WinHeap** (`ucrtbase.dll` = 0 imports) and **Apple Silicon macOS → `win/arm64` cross-compile glue** (`vs_toolchain.py`, `sdk_info.py`, `find_sdk.py`).
- See [`arm64_port/chromium/README.md`](./arm64_port/chromium/README.md) for exact `args.gn` flags and staging instructions.

---

## Automated Test Gates / 自动化验证门禁

All verification harnesses live under `arm64_port/tools/` and drive QEMU/HVF (`qrun.c` + `hvf.entitlements`) with serial log assertions, QMP input injection, framebuffer capture, and FAT32 disk verification:

| Gate / Script | What It Verifies / 验证内容 |
|---|---|
| `tools/test_drivers.py` | Kernel SEH (`ProbeForRead`/`Write` fault survival), `\Device\Video0` EL0 framebuffer draw, VirtIO-Input, cross-process LPC & shared memory sections. |
| `tools/test_rw_disk.py` | Two-boot cold-reboot persistence test (`rw_disk_el0.c`): create/write/append/rename/delete/mmap + `NtShutdownSystem` verified across both `highmem=on` and `highmem=off`. |
| `tools/test_ui.py` | Full PE32+ eager + delayload import closure & base-address overlap auditor (`--audit-pe-only --check-delayload`, **108 binaries PASS**) + live UTM topology E2E (Program Manager double-click → multi-tab Chrome UI → bare-domain Chinese & English HTTPS). |
| `tools/test_phase1_kernel_net.py` | **Phase 1 Gate (`phase1_smoke_win32.c`)**: VirtIO-Net DHCP/DNS/TCP, Winsock2 overlapped I/O + IOCP, VirtIO-RNG `ProcessPrng`/`BCryptGenRandom`, `SRWLock`/`CondVar`/`WaitOnAddress`/Fibers. |
| `tools/test_phase2_win32_skia.py` | **Phase 2 Gate (`phase2_win32_gui.c`)**: Win32 Compat DLL suite closure, `KERNEL32` Win10 version info, 32bpp `CreateDIBSection` + `GdiAlphaBlend` Skia/GDI compositing, TrueType fonts & input. |
| `tools/test_phase3_chromium.py` | **Phase 3 Gate**: End-to-end live Chromium M136 engine verification (local HTML5/CSS3/SVG/Canvas2D/V8 + interactive VirtIO mouse click/wheel/keyboard + live outbound TLS 1.3 HTTPS). |

---

## Build Overview / 构建概览

> **Prerequisites / 前置条件：**
> - Apple Silicon macOS (or Linux/Windows host with LLVM/Clang `aarch64-pc-windows-msvc` + `lld-link` + `llvm-rc` + `llvm-lib` + Python 3.10+).
> - QEMU 10+ (`qemu-system-aarch64` / `qrun.c` signed with `hvf.entitlements`) or UTM 5+ for running the generated disk image.
> - Your own externally provided Windows NT 3.5 (Build 782) source tree (placed at `windows_nt_3_5_source_code/NT-782` relative to the workspace root — **not included here**).
> - Optional: Chromium M136 (`136.0.7103.187`) source tree patched with `arm64_port/chromium/nt35_patches.diff`, plus open-source CJK TrueType font (e.g. `NotoSansSC-Regular.ttf`) for Chinese rendering.

### High-Level Build Pipeline / 构建流程

1. **Generate Syscall & Message Tables** (from your external source tree):
   ```bash
   python3 arm64_port/tools/gen_syscalls.py <SERVICES.TAB> <out_systable.c> \
       arm64_port/gen/src/usrstubs_arm64.S arm64_port/gen/src/ntdll_syscalls.def
   python3 arm64_port/tools/gen_bugcodes.py <BUGCODES.MC> \
       arm64_port/gen/inc/bugcodes.h arm64_port/gen/res/msg00001.bin
   ```
2. **Build Cleanroom Win32 Runtime, GDI, Shell, Networking & Compat DLLs**:
   ```bash
   python3 arm64_port/build_runtime.py      # NTDLL, KERNEL32, ADVAPI32, CRTDLL, CSRSRV, BASESRV
   python3 arm64_port/build_gdi.py          # GDI32, FRAMEBUF, font drivers
   python3 arm64_port/build_user_shell.py   # USER32, WINSRV, SHELL32, KBDUS, CHROME_ICON.DLL, desktop apps
   python3 arm64_port/build_net_dlls.py     # BCRYPTPRIMITIVES, BCRYPT, WS2_32, WSOCK32, DNSAPI, IPHLPAPI
   python3 arm64_port/build_compat_dlls.py  # OLE32, OLEAUT32, CRYPT32, SHLWAPI + 35+ Win10/API-Set DLLs
   ```
3. **Build Bootloader, Kernel, 1.5 GB GPT+FAT32 Disk Image & 3 GB RAM UTM Bundle**:
   ```bash
   # Stages BOOTAA64.EFI, NTOSKRNL, HAL, SYSTEM hive, Win32/compat DLLs, Chrome bundle, and CJK TTF font
   python3 arm64_port/build_nt35.py \
       --chrome-dir /path/to/dist_chrome \
       --fonts-dir /path/to/dist_fonts
   ```
4. **Run Static PE32+ Import Closure Audit & Automated Verification**:
   ```bash
   python3 arm64_port/tools/test_ui.py --audit-pe-only --check-delayload \
       --extra-pe /path/to/dist_chrome/chrome.exe \
       --extra-pe /path/to/dist_chrome/chrome.dll \
       --extra-pe /path/to/dist_chrome/chrome_elf.dll
   python3 arm64_port/tools/test_ui.py --utm --verify-utm --mem 3072 --machine virt,highmem=on --net user
   ```

---

## Repository Structure / 目录结构

```text
nt35-arm64-chromium/
├── LICENSE                                 # MIT License (cleanroom port & tooling)
├── THIRD_PARTY_LICENSES.md                 # BSD-3-Clause attributions (lwIP 2.2.1 & Chromium M136)
├── README.md                               # Bilingual documentation (this file)
├── docs/screenshots/                       # Verified live 1024x768 Chrome UI & Phase 3 screenshots
└── arm64_port/
    ├── boot/                               # UEFI ARM64 OS Loader (bootaa64.c, trampoline.S, efi_types.h)
    ├── kernel/                             # VirtIO bus/blk/input/rng/net, FAT32, Video FB, NPFS, lwIP 2.2.1
    ├── user/                               # NTDLL/KERNEL32/USER32/GDI32/ADVAPI32/SHELL32/WINMM/WS2_32/BCRYPT/COM shims
    ├── user_shell/                         # Win32 bringup shell helpers & cleanroom Chromium globe icon
    ├── gen/                                # Cleanroom ARM64 compat header, syscall ABI stubs & export defs
    ├── chromium/                           # Chromium M136 38-file nt35_patches.diff, full Chrome import manifest & README
    ├── tools/                              # mkdisk.py, mkutm.py, gen_hive.py, gen_syscalls.py, qrun.c & Phase 1–3 tests
    └── build_*.py                          # Cross-compilation & image packaging scripts
```

---

## License / 开源协议

- Original cleanroom code in `arm64_port/` and documentation: **[MIT License](./LICENSE)**
- Embedded lwIP 2.2.1 under `arm64_port/kernel/lwip/`: **BSD-3-Clause** ([`COPYING`](./arm64_port/kernel/lwip/COPYING))
- Chromium M136 patches under `arm64_port/chromium/nt35_patches.diff`: **BSD-3-Clause** (see [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md))
