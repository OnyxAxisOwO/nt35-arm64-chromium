# NT 3.5 ARM64 Port & Chromium M136 Bringup Toolkit

**Cleanroom ARM64 UEFI Bootloader, VirtIO Kernel Drivers, Embedded lwIP 2.2.1 TCP/IP Stack, Modern Win32/Winsock2/CNG Compatibility Layer, Chromium M136 (`136.0.7103.187`) FreeType+GDI Port Patches, and Automated QEMU/UTM Verification Tooling for Windows NT 3.5 (Build 782) on AArch64.**

**面向 Windows NT 3.5 (Build 782) ARM64 移植与现代 Chromium M136 (`136.0.7103.187`) 运行的纯净室（Cleanroom）开源工具集：包含 ARM64 UEFI 引导器、VirtIO 全套内核驱动、lwIP 2.2.1 TCP/IP 协议栈、Win32/Winsock2/CNG 现代兼容层、Chromium M136 无 DirectWrite/DirectComposition 补丁，以及完整的 QEMU/HVF & UTM 自动化测试框架。**

---

> [!IMPORTANT]
> ### Legal & Copyright Notice / 版权与法律声明
>
> **English:** This repository contains **ONLY** cleanroom original code authored under the [MIT License](./LICENSE), upstream BSD-3-Clause [lwIP 2.2.1](./arm64_port/kernel/lwip/COPYING), BSD-3-Clause [Chromium M136 patches](./arm64_port/chromium/nt35_patches.diff), and self-created icons/screenshots. **ZERO proprietary Microsoft Windows NT source code, SDK headers, compiled OS binaries (`.exe`/`.dll`/`.efi`/`.img`), fonts (`.ttf`/`.fon`), wallpapers (`.bmp`), message-table binaries (`.bin`/`.res`), or NLS tables (`.nls`) are included in this repository.** To run the full build scripts, researchers must independently supply their own external Windows NT 3.5 source tree and Clang/LLD/Chromium toolchains.
>
> **中文：** 本仓库**仅包含**以 [MIT 协议](./LICENSE) 开源的自研纯净室代码、BSD-3-Clause 协议的 [lwIP 2.2.1](./arm64_port/kernel/lwip/COPYING) 协议栈、BSD-3-Clause 协议的 [Chromium M136 源码补丁](./arm64_port/chromium/nt35_patches.diff) 以及自制图标与运行截图。**本仓库不包含任何受 Microsoft 版权保护的 Windows NT 源代码、SDK 头文件、已编译系统二进制文件（`.exe`/`.dll`/`.efi`/`.img`）、字体（`.ttf`/`.fon`）、壁纸（`.bmp`）、消息表二进制（`.bin`/`.res`）或 NLS 数据表（`.nls`）。** 构建脚本仅在本地指向研究者自行准备的外部目录。

---

## Live Showcase / 实机运行截图

Real **Chromium M136 (`136.0.7103.187`: Blink + V8 + Skia + BoringSSL + Chromium `net`)** compiled natively to `win/arm64` PE32+ and running inside classic 1994 Windows NT 3.5 window chrome on Apple Silicon QEMU/HVF & UTM (`1024×768 32bpp`, live VirtIO-Net + lwIP + TLS 1.3 HTTPS):

在 Apple Silicon QEMU/HVF 与 UTM 上，原生 `win/arm64` PE32+ **Chromium M136** 运行在经典 1994 年 Windows NT 3.5 蓝框窗口中，通过内核态 VirtIO-Net + lwIP + VirtIO-RNG/BoringSSL 实现真实 TLS 1.3 HTTPS 现代网页渲染与鼠标键盘交互：

### 1. Live HTTPS: Wikipedia — *Windows NT 3.5* (TLS 1.3 over VirtIO-Net + lwIP + BoringSSL)
![Chromium M136 rendering live HTTPS Wikipedia Windows NT 3.5 on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_https_wikipedia_nt35.png)

### 2. Live HTTPS: Hacker News (Real-time DNS + TCP + TLS 1.3 + FreeType Web Text)
![Chromium M136 rendering live HTTPS Hacker News on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_https_hackernews.png)

### 3. Interactive HTML5 / CSS3 / SVG / Canvas2D / V8 + Real VirtIO Mouse Wheel & Keyboard Verification
![Chromium M136 local interactive DOM click, scroll, and typing verification on Windows NT 3.5 ARM64](docs/screenshots/phase3_chromium_local_interactive.png)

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
  - `ws2_32_arm64.c` / `.def` (pinned exact Windows ordinals): Every `SOCKET` is a real NT kernel handle to `\Device\Arm64Net` (`FILE_FLAG_OVERLAPPED`), natively supporting `CreateIoCompletionPort`, overlapped `WSARecv`/`WSASend`/`WSARecvFrom`/`ConnectEx`/`AcceptEx`, `select`/`WSAPoll`, and `getaddrinfo`.
  - `wsock32_arm64.{c,def}`, `dnsapi_arm64.{c,def}`, `iphlpapi_arm64.{c,def}` (exact Win64 `IP_ADAPTER_ADDRESSES_LH` / `FIXED_INFO` layouts for Chromium `net`).
- **CNG Cryptography**: `bcryptprimitives_arm64.{c,def}` (`ProcessPrng` → `\\.\Arm64Rng`) and `bcrypt_arm64.{c,def}` (`BCryptGenRandom`, SHA-256).
- **Modern Win10+ Win32 API Shims**:
  - `kernel32_compat.c`: `SRWLock`, `ConditionVariable`, `InitOnceExecuteOnce`, `WaitOnAddress` / `WakeByAddressAll`, Fibers, FLS, ThreadPool, `GetTickCount64`, `GetSystemTimePreciseAsFileTime`, `kernel32_version.rc` (reporting `10.0.19045.0` for Chromium `windows_version.cc`).
  - `user32_compat.c`: 64-bit safe `Get/SetWindowLongPtrW/A` & `Get/SetClassLongPtrW/A` side-table, monitor/DPI/raw-input shims.
  - `gdi32_compat.c`: Real premultiplied 32bpp BGRA Porter-Duff Source-Over `GdiAlphaBlend` via `CreateDIBSection` + `BitBlt` for Skia/Viz software compositing.
  - `advapi32_compat.c`, `shell32_compat.c`, `winmm_compat.c`, `crtdll_arm64.c`, `user/compat/{crypt32,ole32,oleaut32,shlwapi}_compat.c` (real per-thread `OleTlsData`, `RoInitialize`→`CoInitializeEx`, pinned `OLEAUT32` ordinals, `CryptProtectData`/empty cert stores), plus 30+ Win10/API-Set compatibility DLLs built by `build_compat_dlls.py`.
- **100% PE32+ Import Closure**: Achieves **1,000 / 1,000** resolved symbols (**13 eager DLLs / 514 symbols + 37 delayload DLLs / 486 symbols**) for Chromium M136 with zero unresolved imports and zero base-address overlaps (see [`arm64_port/chromium/out_imports_manifest.txt`](./arm64_port/chromium/out_imports_manifest.txt)).

### 5. Chromium M136 (`136.0.7103.187`) Port Patches (`arm64_port/chromium/`)
- **`nt35_patches.diff`** (21 files against BSD-3-Clause Chromium M136):
  - **Zero `DWrite.dll` imports**: Replaces DirectWrite with FreeType (`SkFontMgr_New_Custom_Directory` scanning `C:\Windows\Fonts` → `C:\NT\SYSTEM32`).
  - **Zero `dcomp.dll` imports**: Forces Win32 GDI `SoftwareOutputDeviceWinDirect` (`CreateDIBSection` + `BitBlt`) and cleanly supports `--use-gl=disabled` without D3D/ANGLE.
  - **Static CRT `/MT` + WinHeap** (`ucrtbase.dll` = 0 imports) + automatic NT 3.5 single-process/software-compositing defaults.
  - **Apple Silicon macOS → `win/arm64` cross-compile glue** (`vs_toolchain.py`, `sdk_info.py`, `find_sdk.py`).
- See [`arm64_port/chromium/README.md`](./arm64_port/chromium/README.md) for exact `args.gn` flags and build details.

---

## Automated Test Gates / 自动化验证门禁

All verification harnesses live under `arm64_port/tools/` and drive QEMU/HVF (`qrun.c` + `hvf.entitlements`) with serial log assertions, QMP input injection, framebuffer capture, and FAT32 disk verification:

| Gate / Script | What It Verifies / 验证内容 |
|---|---|
| `tools/test_drivers.py` | Kernel SEH (`ProbeForRead`/`Write` fault survival), `\Device\Video0` EL0 framebuffer draw, VirtIO-Input, cross-process LPC & shared memory sections. |
| `tools/test_rw_disk.py` | Two-boot cold-reboot persistence test (`rw_disk_el0.c`): create/write/append/rename/delete/mmap + `NtShutdownSystem` verified across both `highmem=on` and `highmem=off`. |
| `tools/test_ui.py` | Full PE32+ eager + delayload import closure & base-address overlap auditor (`--audit-pe-only --check-delayload`) + live desktop GUI/mouse/keyboard bringup. |
| `tools/test_phase1_kernel_net.py` | **Phase 1 Gate (`phase1_smoke_win32.c`)**: VirtIO-Net DHCP/DNS/TCP, Winsock2 overlapped I/O + IOCP, VirtIO-RNG `ProcessPrng`/`BCryptGenRandom`, `SRWLock`/`CondVar`/`WaitOnAddress`/Fibers. |
| `tools/test_phase2_win32_skia.py` | **Phase 2 Gate (`phase2_win32_gui.c`)**: Win32 Compat DLL suite closure, `KERNEL32` Win10 version info, 32bpp `CreateDIBSection` + `GdiAlphaBlend` Skia/GDI compositing, TrueType fonts & input. |
| `tools/test_phase3_chromium.py` | **Phase 3 Gate**: End-to-end live Chromium M136 boot inside NT 3.5 ARM64 — local HTML5/CSS3/SVG/Canvas2D/V8 + interactive VirtIO mouse click/wheel/keyboard + live outbound TLS 1.3 HTTPS (`news.ycombinator.com`, `en.wikipedia.org/wiki/Windows_NT_3.5`). |

---

## Build Overview / 构建概览

> **Prerequisites / 前置条件：**
> - Apple Silicon macOS (or Linux/Windows host with LLVM/Clang `aarch64-pc-windows-msvc` + `lld-link` + `llvm-rc` + `llvm-lib` + Python 3.10+).
> - QEMU 10+ (`qemu-system-aarch64` / `qrun.c` signed with `hvf.entitlements`) or UTM 5+ for running the generated disk image.
> - Your own externally provided Windows NT 3.5 (Build 782) source tree (placed at `windows_nt_3_5_source_code/NT-782` relative to the workspace root — **not included here**).
> - Optional: Chromium M136 (`136.0.7103.187`) source tree patched with `arm64_port/chromium/nt35_patches.diff`.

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
   python3 arm64_port/build_user_shell.py   # USER32, WINSRV, SHELL32, KBDUS, desktop apps
   python3 arm64_port/build_net_dlls.py     # BCRYPTPRIMITIVES, BCRYPT, WS2_32, WSOCK32, DNSAPI, IPHLPAPI
   python3 arm64_port/build_compat_dlls.py  # OLE32, OLEAUT32, CRYPT32, SHLWAPI + Win10/API-Set DLLs
   ```
3. **Build Bootloader, Kernel, GPT+FAT32 Disk Image & UTM Bundle**:
   ```bash
   # Stages BOOTAA64.EFI, NTOSKRNL, HAL, SYSTEM hive, Win32/compat DLLs, and optional Chromium bundle
   python3 arm64_port/build_nt35.py --chromium-dir /path/to/chromium_dist
   ```
4. **Run Static PE32+ Import Closure Audit & Automated Verification**:
   ```bash
   python3 arm64_port/tools/test_ui.py --audit-pe-only --check-delayload \
       --extra-pe /path/to/chromium_dist/content_shell.exe
   python3 arm64_port/tools/test_phase3_chromium.py --chromium-dir /path/to/chromium_dist --check-delayload
   ```

---

## Repository Structure / 目录结构

```text
nt35-arm64-chromium/
├── LICENSE                                 # MIT License (cleanroom port & tooling)
├── THIRD_PARTY_LICENSES.md                 # BSD-3-Clause attributions (lwIP 2.2.1 & Chromium M136)
├── README.md                               # Bilingual documentation (this file)
├── docs/screenshots/                       # Verified live 1024x768 screenshots
└── arm64_port/
    ├── boot/                               # UEFI ARM64 OS Loader (bootaa64.c, trampoline.S, efi_types.h)
    ├── kernel/                             # VirtIO bus/blk/input/rng/net, FAT32, Video FB, NPFS, lwIP 2.2.1
    ├── user/                               # NTDLL/KERNEL32/USER32/GDI32/ADVAPI32/SHELL32/WINMM/WS2_32/BCRYPT/COM shims
    ├── user_shell/                         # Win32 bringup shell helpers & cleanroom Chromium globe icon
    ├── gen/                                # Cleanroom ARM64 compat header, syscall ABI stubs & export defs
    ├── chromium/                           # Chromium M136 nt35_patches.diff, import manifest & build guide
    ├── tools/                              # mkdisk.py, mkutm.py, gen_hive.py, gen_syscalls.py, qrun.c & Phase 1–3 tests
    └── build_*.py                          # Cross-compilation & image packaging scripts
```

---

## License / 开源协议

- Original cleanroom code in `arm64_port/` and documentation: **[MIT License](./LICENSE)**
- Embedded lwIP 2.2.1 under `arm64_port/kernel/lwip/`: **BSD-3-Clause** ([`COPYING`](./arm64_port/kernel/lwip/COPYING))
- Chromium M136 patches under `arm64_port/chromium/nt35_patches.diff`: **BSD-3-Clause** (see [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md))
