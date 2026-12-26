# Roblox Client Decryptor / Dumper

Static and live Roblox client decryption / dumping toolkit for Windows x64.

> Research tooling. Use it only on clients and binaries you are allowed to analyze, and do not redistribute Roblox binaries or decrypted derivatives.

## Components

| File | Purpose |
|---|---|
| `decrypt_offline.cpp` | Offline Unicorn-based `.text` decryptor for Roblox `RobloxPlayerBeta.exe` + `RobloxPlayerBeta.dll`. Recovers INT3 branch traps, IAT and `.pdata` and writes a decrypted PE. |
| `decrypt_offline_ci.cpp` | CI-oriented variant of the offline decryptor (no console splash / automation-friendly output). |
| `decrypt_rbx.cpp` | Native static + live-paged `.text` decryptor. |
| `decrypt_rbx.py` | Python reference implementation of the static `.text` decryptor. |
| `rblx_dumper.cpp` | Live process dumper: reconstructed PE, RTTI/vtables, engine anchors, live-instance scans. |
| `offset_dumper.cpp` | Builds offset headers, RTTI vtable tables, FFlags and Luau function tables from a decrypted PE. |
| `deobf_byfron.cpp` | Recursive-descent CFG tracer and dead-byte cleaner for `.byfron`. |
| `byfron_tracer.py` | Python CFG tracer, VEH/syscall anchor finder and `.byfron` cleaner. |
| `rblx_fault_agent.cpp`, `rblx_pic_stub.cpp`, `rblx_fault_ipc.h` | In-process page-fault helper, position-independent stub and IPC definitions used by the live dumper. |
| `driver/rblx_kdrv.cpp`, `driver/rblx_kdrv_ioctl.h`, `driver/build_drv.ps1` | Optional kernel driver (`--kdrv`) built with the Windows Driver Kit. |

## Requirements

- Windows 10/11 x64
- Visual Studio 2022/2026 with **Desktop development with C++** (C++20, MSVC)
- Python 3 with `unicorn` and `capstone` packages (`pip install unicorn capstone` for the native builds, `pefile` for the Python scripts)
- Windows Driver Kit (WDK) only if you want to build `rblx_kdrv.sys`

`build.ps1` locates the Unicorn and Capstone headers/libraries inside the installed Python packages.

## Build

Run from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Outputs are written to `out\`:

- `rblx_pic_stub.dll`, `rblx_fault_agent.dll`, `rblx_dumper.exe`
- `decrypt_rbx.exe`, `decrypt_offline.exe`, `decrypt_offline_ci.exe`
- `deobf_byfron.exe`, `offset_dumper.exe`
- copied runtime DLLs `unicorn.dll` / `capstone.dll`

Build the kernel driver separately (requires WDK):

```powershell
powershell -ExecutionPolicy Bypass -File driver\build_drv.ps1
```

## Offline decryption

1. Put the target build files into `out\raw_cdn\`:
   - `RobloxPlayerBeta.exe`
   - `RobloxPlayerBeta.dll`
   - `WebView2Loader.dll`
2. Run full decryption (`.text` + INT3 branch traps + IAT + `.pdata`):

```powershell
.\out\decrypt_offline.exe
```

Fast mode (skip INT3 branch trap recovery):

```powershell
.\out\decrypt_offline.exe --no-int3
```

The decrypted PE is written to `out\RobloxPlayerBeta.exe.offline_decrypted.exe`.

## Live dumping

Start Roblox, then:

```powershell
.\out\rblx_dumper.exe --kdrv
.\out\rblx_dumper.exe --kdrv --module RobloxPlayerBeta.dll
.\out\decrypt_rbx.exe
```

`rblx_dumper.exe` options:

```
--pid <id>        Attach to a specific PID instead of RobloxPlayerBeta.exe
--proc <name>     Target process name (default: RobloxPlayerBeta.exe)
--module <name>   Module to dump (default: target process exe)
--out <dir>       Output directory (default: dump_out)
--agent <dll>     Path to rblx_fault_agent.dll
--kdrv            Use the kernel driver (\\.\RblxDumpDrv)
--unload-kdrv     Unload / detach the driver device and symlink
--external-only   Skip the in-process fault agent; use VirtualProtectEx + RPM
--no-pe           Skip writing the reconstructed PE
--no-instances    Skip live instance vtable scan
```

Without the optional driver, use `--external-only` (requires the matching access rights for the target process).

## Offset dumping

After decrypting the target build, run `offset_dumper.exe` from the folder containing the decrypted PE and generated dump files to emit offset, vtable, property, FFlag and Luau table headers.

## Output notes

- `out\` and dump directories are ignored by git and may contain proprietary Roblox data. Do not commit them.
- `decrypt_offline.cpp` expects the same build layout as `out\raw_cdn\`; paths are relative to the executable.
- The live helper DLLs (`rblx_fault_agent.dll`, `rblx_pic_stub.dll`) must stay next to `rblx_dumper.exe` unless `--agent` points elsewhere.

## License

MIT — see [LICENSE](LICENSE).
