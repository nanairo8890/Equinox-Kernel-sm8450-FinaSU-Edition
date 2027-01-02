<div align="center">

<img src="finasu-edition-banner.webp" alt="Equinox FinaSU Edition by Nanairo8890" width="100%">

# Equinox FinaSU Edition by Nanairo8890

**POCO F5 Pro / Redmi K60** · `mondrian` · Snapdragon 8+ Gen 1 · **MistOS 5.1 Beta**

**Developer:** [LF52406](https://github.com/LF52406) · **[Download builds](../../releases)**

</div>

---

> [!NOTE]
> **This repository is the FinaSU edition of Equinox**, made by **Nanairo** with
> LF52406's permission. It is Equinox 5.10.269 as released, with these changes:
>
> - **[FinaSU](https://github.com/LyraVoid/FinaSU)** by LyraVoid (a fork of [KernelSU](https://github.com/tiann/KernelSU)) instead of KernelSU-Next, as the `KernelSU/` submodule at `2348cf0` (`v2.3.1`, version 33499), built into the kernel with FinaSU's default Tracepoint hook backend. Use the **official FinaSU manager** (`FinaSU_v2.3.1_33499-release.apk`, package `me.yuki.fina`): the kernel trusts that manager's signing certificate in FinaSU's release trust slot, and other KernelSU-family managers are recognized but never granted. FinaSU uses UAPI 7.
> - **SUSFS v2.4.0** from [simonpunk's](https://gitlab.com/simonpunk/susfs4ksu) `gki-android12-5.10` branch, through FinaSU's SUSFS support. FinaSU v1.6.0 and later register the SELinux types and rules KernelSU injects as SUSFS hidden entries themselves, so SELinux queries from apps do not see them.
> - **BBR** as the default TCP congestion control.
> - **[NoMount](https://github.com/maxsteeel/nomount) v2.4.1** by maxsteeel built in (`fs/nomount`), which includes deref3046's fix. FinaSU detects the built-in driver and uses it as the **NoMount** mount backend, so **no metamodule is needed** (choose NoMount in the manager; remove the NoMount metamodule if installed). Processes that FinaSU/SUSFS umount modules for see the stock filesystem, and NoMount is hidden from `/sys/module` and `/proc/kallsyms`.
> - **Extra `/proc/kallsyms` hiding** (r2, extended in 1.8): FinaSU exports many driver symbols whose names do not start with the usual KernelSU/SUSFS prefixes, so SUSFS's filter left them visible. The filter now also hides those, each one checked against a clean Equinox build; the prefixes added in 1.8 were also checked against the vendor modules of MistOS 20261025 and Infinity-X 4.1, so only FinaSU's own symbols are hidden.
>
> Everything else, DroidSpaces included, is LF52406's work, described below. The official Equinox
> builds are at [LF52406/Equinox-Kernel-sm8450](https://github.com/LF52406/Equinox-Kernel-sm8450).
> Report problems with this edition to Nanairo8890, not to LF52406 or LyraVoid.
>
> Build: `CLANG_DIR=/path/to/clang/bin scripts/equinox/build-finasu.sh`, then `scripts/equinox/package-finasu.sh` · Changes: [release notes](scripts/equinox/release-notes/5.10.269-finasu-2.7.5.md) · Changelog: [English](CHANGELOG.en.txt) · [Español](CHANGELOG.es.txt) · [Português (Brasil)](CHANGELOG.pt-BR.txt) · [Русский](CHANGELOG.ru.txt)

---

## Current Build

| Component | Current |
|:--|:--|
| **Version** | `2.7.5` |
| **Linux** | `5.10.269-Nanairo-FinaSU` |
| **Compatibility** | MistOS and the AOSP ROMs listed in [Other AOSP ROMs](#other-aosp-roms); MistOS 5.2 Stable 20261129 checked by vendor module CRCs; 2.7.5, 2.7.4, 2.7.3, 2.7.2, 2.7.1, 2.7.0, 2.6.9, 2.6.8 and 2.6.7 not booted on a phone yet; 2.6.6 and 2.6.5 booted on a POCO F5 Pro with MistOS 5.2 |
| **FinaSU** | `v2.3.1` (33499), built in · Tracepoint hooks |
| **SUSFS** | `2.4.0` (`fecbf96`) |
| **NoMount** | `v2.4.1` built in |
| **DroidSpaces** | Supported |
| **TCP** | BBR default · CUBIC available |
| **Toolchain** | AOSP Clang `23.0.1` (r614150) |
| **Build** | ThinLTO · Clang CFI · MODVERSIONS |
| **KMI** | Verified against clean Equinox 5.10.269 |

---

## Features

| Group | Included |
|:--|:--|
| **Root & hiding** | FinaSU integration · SUSFS · extra `/proc/kallsyms` hiding |
| **Containers** | DroidSpaces · PID namespaces · IPC / SYSVIPC |
| **Networking** | TCP BBR · runtime congestion-control switching |
| **Device** | mondrian production config · Goodix touch stability fixes |
| **Packaging** | Verified AnyKernel3 release package · vendor module check before flashing |

---

## Latest Changes

### 2.7.5

- FinaSU updated from v2.3.0 to v2.3.1 (`2348cf0`, version 33499); use the FinaSU v2.3.1 manager
- Small driver update, mostly for older kernels: here, an app list scan that cannot be queued is no longer run inside the file watcher
- Flash the new kernel together with the new manager (the home screen should show `33499-7`)
- Same NoMount v2.4.1, SUSFS v2.4.0, BBR, DroidSpaces and installer

### 2.7.4

- FinaSU updated from v2.2.0 to v2.3.0 (`34e9932`, version 33493); use the FinaSU v2.3.0 manager
- New in FinaSU: optional automatic safe mode after two boots that do not finish, advanced options on the install page, NekoZygisk and KriZygisk recognized as Zygisk providers, SU log entries in local time, and fixes for SELinux hide and for reading the SELinux policy after a rule update
- NoMount updated from v2.4.0 to v2.4.1 (`76dd549`, driver version 24, count 900): reworked and faster directory listing, up-to-date sizes for virtual files, and fixes for overlay, tmpfs and per-UID rules
- SUSFS updated to the latest fixes of `gki-android12-5.10` (`fecbf96`, still v2.4.0): apps with root permission always see the hidden paths
- Removed the SUSFS helper added in 2.7.3: FinaSU v2.3.0 leaves path hiding to SUSFS and no longer needs it
- Flash the new kernel together with the new manager (the home screen should show `33493-7`)
- Same BBR, DroidSpaces and installer

### 2.7.3

- FinaSU updated from v2.1.1 to v2.2.0 (`708bf72`, version 33457); use the FinaSU v2.2.0 manager
- New in FinaSU: manager updates from the app itself, a UID filter for SUS paths, time limits for startup scripts, Sui stability fixes and its own page to hide paths; while SUSFS runs, as in this kernel, SUSFS takes priority
- Added the SUSFS helper that FinaSU v2.2.0 calls when it is built into the kernel; without it the kernel does not link
- Flash the new kernel together with the new manager (the home screen should show `33457-7`)
- Same SUSFS, NoMount v2.4.0, BBR, DroidSpaces and installer

### 2.7.2

- FinaSU updated from v2.1.0 to v2.1.1 (`19ab34b`, version 33448); use the FinaSU v2.1.1 manager
- Urgent upstream fix: the ioctls for UID policy snapshots, change notifications and the fastbootd rescue are back on the upstream KernelSU numbers; earlier drivers answered `ENOTTY` when modules used them
- Flash the new kernel, updating only the manager is not enough (the home screen should show `33448-7`)
- Same SUSFS, NoMount v2.4.0, BBR, DroidSpaces and installer

### 2.7.1

- FinaSU updated from v2.0.6 to v2.1.0 (`4a9b5d6`, version 33447); use the FinaSU v2.1.0 manager
- The kernel driver of FinaSU did not change between v2.0.6 and v2.1.0 (UAPI stays 7): the new things are in the manager, ksud and FolkZygisk
- ksud: the GKI kernel version check is fixed, and NoMount is updated to v2.4.0 on its side (it accepts v23 and v24 drivers)
- FolkZygisk: synced with ReZygisk upstream
- Manager: new app icon and logo, bottom navigation labels can be hidden, one dialog style everywhere
- Same SUSFS, NoMount v2.4.0, BBR, DroidSpaces and installer

### 2.7.0

- NoMount updated from v2.3.1 to v2.4.0 (`950d2ca`, driver version 24, count 875)
- NoMount v2.4.0: multipage payload batches negotiated with the userspace, `--mod` filter in `rule list`, `module load/unload --all`, faster module walk and rule payloads, sysfs nodes removed at load and restored at unload
- The edition changes stay on top of it: processes that the root driver/SUSFS umounted modules for see the stock filesystem, and no `/sys/module/nomount/version` when built in
- SUSFS updated to the latest v2.4.0 of `gki-android12-5.10` (`cfa08c38`): sus_path uid filter, selinux_hide refactor and new context-to-sid helpers; the edition's `/proc/kallsyms` hiding and selinux_hide additions are kept
- Same FinaSU v2.0.6, BBR, DroidSpaces and installer

### 2.6.9

- FinaSU updated from v2.0.4 to v2.0.6 (`2021267`, version 33434); use the FinaSU v2.0.6 manager
- Kernel: per-app dynamic manager version overrides, and the ksu syscall marks are separate from the tracepoint flag (UAPI stays 7)
- Manager: smoother COUI search bar

### 2.6.8

- FinaSU updated from v2.0.3 to v2.0.4 (`b6e1ce7`, version 33428); use the FinaSU v2.0.4 manager
- The kernel part of FinaSU did not change (UAPI stays 7)
- Manager and FolkZygisk changes

### 2.6.7

- FinaSU updated from v2.0.2 to v2.0.3 (`8633a6d`, version 33418); use the FinaSU v2.0.3 manager
- The kernel part of FinaSU did not change (UAPI stays 7)
- FolkZygisk and manager changes

### 2.6.6

- FinaSU updated from v2.0.0 to v2.0.2 (`e2be5f0`, version 33394); use the FinaSU v2.0.2 manager
- Kernel part of FinaSU: new UID policy snapshots and change notifications
- Manager: interface changes from v2.0.1 and v2.0.2

### 2.6.5

- FinaSU updated from v1.8.4 to v2.0.0 (`ca5a410`, version 33378); use the FinaSU v2.0.0 manager
- The kernel part of FinaSU did not change: the new things are in the manager
- Manager: new COUI interface, now the default, switchable to Material in Settings, Appearance
- Manager: new default home layout (GridUI) and all settings, module, SUSFS and backup screens redone in COUI
- Downloads now have a public GitHub mirror
- Booted and tested on a POCO F5 Pro with MistOS 5.2 Stable (Android 17)

### 2.6.3

- FinaSU updated from v1.8.3 to v1.8.4 (`28e15fd`, version 33261); use the FinaSU v1.8.4 manager
- The kernel part of FinaSU did not change: the new things are in the manager and ksud
- ksud blocks module installation in safe mode
- Manager: native module documentation, search in more screens, customizable home mode labels, no more crash on a malformed repository URL
- Not booted on a phone yet

### 2.6.2

- FinaSU updated from v1.8.1 to v1.8.3 (`562c771`, version 33245); use the FinaSU v1.8.3 manager
- New rescue in the kernel: pressing volume up three times during boot asks for fastbootd
- The ksud execve hook is disabled in late-load mode (does not affect this built-in kernel)
- The `/proc/kallsyms` filter also hides the SUSFS init symbols and the two new rescue symbols
- Not booted on a phone yet

### 2.6.1

- FinaSU updated from `v1.8.0` to `v1.8.1` (33241); use the FinaSU `v1.8.1` manager
- Kernel: SELinux hiding reworked upstream; this edition keeps using the SUSFS SELinux hooks
- Manager: SUSFS full-clone kstat restored on compatible integrated kernels; module list reload fixes
- Vendor module CRCs OK for MistOS 5.2 Stable 20261129; thanks to Karurosu for testing 2.6.1 and confirming that it works
- The installer shows FinaSU v1.8.1 (33241)
- Same NoMount v2.3.1, SUSFS v2.4.0, KMI and ROM compatibility as 2.6.0

### 2.6.0

- FinaSU updated from `v1.7.1` to `v1.8.0` (33235); use the FinaSU `v1.8.0` manager
- Kernel changes in v1.8.0: SELinux hiding resolves non-exported symbols through kallsyms for wider kernel compatibility; `SET_SEPOLICY` now requires SELinux `load_policy` permission; late-load switches `ksud` to the init mount namespace
- Manager changes (not in kernel): SUSFS controls selected by provider's compatible protocol and advertised ABI capabilities; priority UID filtering on all providers advertising `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER`; redirect UID schemes 0-4 on audited ABI; AVC spoof reports unknown until proc control advertised; protected apps picker refined; AMOLED surfaces darkened
- Tested on the phone after flashing: SELinux Enforcing, `ksud` 1.8.0, kernel version 33235, 0 modules rejected, NoMount and SUSFS v2.4.0 work
- The installer shows FinaSU v1.8.0 (33235)
- Same NoMount v2.3.1, SUSFS v2.4.0, KMI and ROM compatibility as 2.5.9

### 2.5.9

- FinaSU updated from `v1.7.0` to `v1.7.1` (33227); use the FinaSU `v1.7.1` manager. Nothing changes in the kernel: v1.7.1 only touches the manager and `ksud`
- SELinux Hide is on by default (a saved `selinux_hide=0` is respected), and the ROM's `adbroot`/`adbroot_exec` types are hidden from the selinuxfs queries of apps while the ROM's real ADB root keeps working
- Tested on the phone after flashing: SELinux Enforcing, `ksud` 1.7.1, kernel version 33227, 0 modules rejected, NoMount and SUSFS v2.4.0 work
- The installer shows FinaSU v1.7.1 (33227)
- Same NoMount v2.3.1, SUSFS v2.4.0, KMI and ROM compatibility as 2.5.8

### 2.5.8

- FinaSU updated from `v1.6.5` to `v1.7.0` (33224); use the FinaSU `v1.7.0` manager. In the kernel, SELinux now allows `logd` to read the attributes of root processes; the manager gets a FolkZygisk panel, a separate LKM and AnyKernel3 install page, and a new icon
- Tested on the phone after flashing: root, SELinux Enforcing, `ksud` 1.7.0, kernel version 33224, NoMount and SUSFS v2.4.0 work
- The installer shows FinaSU v1.7.0 (33224)
- Same NoMount v2.3.1, SUSFS v2.4.0, KMI and ROM compatibility as 2.5.7

### 2.5.7

- FinaSU updated from `v1.6.4` to `v1.6.5` (33213); use the FinaSU `v1.6.5` manager. The kernel code of FinaSU does not change; `ksud` and the manager follow NoMount v2.3.1 and the SUSFS page switcher becomes a tab row
- Tested on the phone after flashing: root, SELinux Enforcing, `ksud` 1.6.5, NoMount and SUSFS v2.4.0 work, and `/proc/kallsyms` shows no root-revealing names
- The installer shows FinaSU v1.6.5 (33213)
- Same NoMount v2.3.1, SUSFS v2.4.0, KMI and ROM compatibility as 2.5.6

### 2.5.6

- NoMount updated from `v2.3.0` to `v2.3.1` (driver version 23, count 785): upstream kernel fixes (hot-path and lifetime pass, larger rule and UID hash tables, file handle export for redirected files); FinaSU keeps using it as its built-in NoMount backend
- Tested on the phone with `fastboot boot`: root, SELinux Enforcing, NoMount 23 (785) and SUSFS v2.4.0 work, and `/proc/kallsyms` shows no root-revealing names
- Same FinaSU v1.6.4, SUSFS v2.4.0, KMI, installer and ROM compatibility as 2.5.5

### 2.5.5

- FinaSU updated from `v1.6.3` to `v1.6.4` (33211); use the FinaSU `v1.6.4` manager
- The only kernel change is in FinaSU's symbol resolver: the exact symbol lookup now stops at the first match; the rest of `v1.6.4` is the manager and `ksud`
- Same NoMount v2.3.0, SUSFS v2.4.0, KMI, installer and ROM compatibility as 2.5.1

### 2.5.1

- FinaSU updated from `v1.6.2` to `v1.6.3` (33204); use the FinaSU `v1.6.3` manager
- The new SELinux hook of `v1.6.3` is for kernels without SUSFS and is not installed on SUSFS builds, so it does not apply here; the SELinux context parser now stops at the first unknown user or role
- Same NoMount v2.3.0, SUSFS v2.4.0, KMI, installer and ROM compatibility as 2.5

### 2.5

- NoMount updated from `v2.2.0` to `v2.3.0` (driver version 23): inode-based rules, faster opens of redirected files, memory and security fixes, and fixes for crashes with FUSE mounts and cgroup2
- FinaSU updated from `v1.6.1` to `v1.6.2` (33203); its kernel side is unchanged, the new things are in the manager (theme import selection and theme preview); use the FinaSU `v1.6.2` manager
- Same SUSFS v2.4.0, same KMI, same installer and same ROM compatibility as 2.1

### 2.1

- FinaSU updated from `v1.5.2` to `v1.6.1` (33198); use the FinaSU `v1.6.1` manager
- SELinux hiding is now done by FinaSU itself: every type and allow rule KernelSU injects is registered as a SUSFS hidden entry, so the patch that 2.0.1 applied at build time is gone and the submodule is built as released
- FinaSU now dispatches the SUSFS priority UID filter, so BRENE should see all 10 SUSFS functions
- Same KMI as 2.0 and 2.0.1, same NoMount v2.2.0, same installer and same ROM compatibility

### 2.0.1

- Hides KernelSU's own SELinux types (`ksu`, `ksu_file`) from apps through SUSFS, as a patch applied over the KernelSU submodule at build time; same KMI as 2.0

### 2.0

- FinaSU updated from `v1.5.0` to `v1.5.1` (33177); use the FinaSU `v1.5.1` manager
- Kernel side of FinaSU `v1.5.1` that applies here: SELinux hiding parses the context a process writes once, against the live policy, and handles blank and newline-only contexts correctly
- Everything else is the same as 1.9: Tracepoint hooks, SUSFS `eb95da0` (v2.3.0, v2.4.0 is not supported by FinaSU yet), NoMount v2.2.0, same installer and same ROM compatibility

### 1.9

- FinaSU updated from `v1.4.4` to `v1.5.0` (33174); use the FinaSU `v1.5.0` manager
- Kernel side of FinaSU `v1.5.0`: two SELinux fixes (policy generation tracking when the policy is updated at run time, and marking the original SELinux types for SELinux hiding)
- Everything else is the same as 1.8: Tracepoint hooks, SUSFS `eb95da0` (v2.3.0, v2.4.0 is not supported by FinaSU yet), NoMount v2.2.0, same installer and same ROM compatibility

### 1.8

- FinaSU updated from `v1.2.1` to `v1.4.4` (33167); use the FinaSU `v1.4.4` manager. With FinaSU's 1.4 userspace, the r2 kernel could not list the kernel umount paths or report the hook type; 1.8 can
- Hooks: FinaSU's default Tracepoint backend, as before (the new SUSFS Inline backend is not enabled)
- SUSFS stays at `eb95da0` (v2.3.0): newer SUSFS commits change SELinux hiding in a way FinaSU does not support yet
- `/proc/kallsyms` filter extended to the symbols FinaSU added since v1.2.1 (the vivo module filter and `get_try_umount`) and to older FinaSU symbols that r2 still showed
- Same installer as 1.5, with the vendor module check; 1.5 was not published as a separate release
- Exports the same symbol CRCs as r2 and 1.5, so the ROM compatibility below still holds; tested on the phone with MistOS 5.1 Beta 20261025 (`fastboot boot`, not flashed), where the installer's `kmicheck` was also run

### 1.5

- Same kernel as r2 (`5.10.269-Nanairo-FinaSU`, identical `Image`); this version changes the installer
- The installer checks the ROM's `vendor_boot` and `vendor_dlkm` modules against the kernel before flashing and stops without writing anything if they would not load
- `checkonly` package: tells whether a ROM is compatible and flashes nothing
- Checked compatible: MistOS, the latest builds from Keosh (crDroid, Evolution X, Infinity-X, Lunaris, LineageOS, Axion), Infinity-X 4.1 by LF5 and crDroid 12.12 by Taha Keles; not compatible: AOSPA and PenguinOS

### 5.10.269 r2

- FinaSU `v1.2.1` (33074) built in, with the official FinaSU manager trusted in the release signature slot
- SUSFS updated to `eb95da0` (v2.3.0), which fixes a use-after-free in the priority-uid filter
- NoMount `v2.2.0` by maxsteeel built in; used as FinaSU's built-in NoMount backend, no metamodule needed
- Extra `/proc/kallsyms` hiding for FinaSU's own driver symbols, validated against clean Equinox
- Kernel named `5.10.269-Nanairo-FinaSU`
- Vendor module CRCs checked against MistOS 5.1 Beta 20261025, 20261024, 20261023 and 20261011, and MistOS 5.0 Alpha 20260914
- KMI verified against clean Equinox 5.10.269

[View full release notes](../../releases)

---

## Downloads & Flashing

Builds are published through **GitHub Releases**, with the SHA256 of each file on the release page.

**Current package:** `Equinox-5.10.269-FinaSU-2.7.5-mondrian.zip`

Download the release asset and flash the AnyKernel3 ZIP using a compatible recovery or kernel flasher. The ZIP only replaces the kernel `Image`, after checking that the ROM's vendor modules accept it; if you update the ROM, flash it again afterwards. Install the FinaSU manager from the release to manage root, modules and SUSFS.

Not sure whether your ROM is compatible? Flash `Equinox-5.10.269-FinaSU-2.7.5-mondrian-checkonly.zip` first: it runs the same check and flashes nothing.

> GitHub-generated `Source code` archives are not flashable kernel packages.

---

## Other AOSP ROMs

The ZIP keeps the ROM's vendor modules (`vendor_boot` and `vendor_dlkm`), and those only load on a kernel with the same symbol CRCs (KMI) as the kernel they were built with. A single `Image` therefore works on the ROMs whose kernel comes from the same source as Equinox, not on every ROM:

| ROM | ROM kernel | Status |
|:--|:--|:--|
| MistOS 5.2 Stable 20261129 | 5.10.269 | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| MistOS 5.1 Beta (20261011 to 20261025) | 5.10.269 | Tested on 20261025 (`fastboot boot`); the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| MistOS 5.0 Alpha 20260914 | `5.10.256-gki-gb48a614d5811` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| Latest builds from Keosh: crDroid 12.12 (20260928), Evolution X 11.11, Infinity-X 3.12 (VANILLA, GAPPS core and extra, 29.09.2026), Lunaris 3.12 (VANILLA and GMS), LineageOS 23.2 (20260929), Axion 2.8 (VANILLA and GMS) | `5.10.269-gki-g1598dc02ea84` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match (checked with r2 and with 2.0) |
| Infinity-X 4.1 by LF5 (17.10.2026) | `5.10.269-gki-g283772ceb844` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match (checked with r2 and with 2.0) |
| crDroid 12.12 by Taha Keles (20260930) | `5.10.260-Weil+` | Compatible: all 725 non-blocklisted modules match the r2 kernel (`kmicheck`), which exports the same CRCs as 2.0 |
| AOSPA calcite (a17-gms 20261012, a17-microg 20261013), PenguinOS celerity (20261011) | `5.10.269-beryl-7156c6f9fb`, their own | **Not compatible**: 376 + 279 `vendor_boot` / `vendor_dlkm` modules, almost all with other CRCs |
| LineageOS `lineage-24.0` (Android 17) and `lineage-23.2` (Android 16 QPR2), and ROMs built on them | 5.10.269 | Expected to work: same tree as Equinox |
| LineageOS `lineage-23.0` / `lineage-23.1` (Android 16) | 5.10.247 | Not verified |
| LineageOS `lineage-22.2` (Android 15) | 5.10.245 | Not verified |
| HyperOS / MIUI | | Not supported |

Packages made with `scripts/equinox/package-finasu.sh` check this before flashing: `kmicheck` reads the ROM's modules from `vendor_boot` and `vendor_dlkm` and compares them with the kernel's own symbol table (`kmi.symvers`). If any module would be rejected (different CRC, a symbol this kernel does not export, a duplicate export or a different vermagic), the installer stops before writing anything and lists the modules. A ZIP with `nocheck` in its file name skips the check; one with `checkonly` runs the check and flashes nothing, to find out whether a ROM is compatible. Released packages from 1.8 on include this check (1.5 was not released separately); r2 does not.

---

## Reporting Issues

When reporting a problem to Nanairo8890, include the kernel version, a short reproduction description and relevant logs such as `dmesg`, `logcat`, `pstore / ramoops`, or watchdog / panic logs when available.

---

## Support Development

If you find **Equinox Kernel** useful and would like to support its continued development, donations are always appreciated but entirely optional.

<div align="center">

[![PayPal](https://img.shields.io/badge/PayPal-Support-003087?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.me/LF52406)
[![Patreon](https://img.shields.io/badge/Patreon-Support-FF424D?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/InfernalGT)
[![Boosty](https://img.shields.io/badge/Boosty-Support-F15F2C?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/infernalgt/donate)

</div>

---

## Support Nanairo

If this FinaSU edition is useful to you and you would like to support Nanairo8890's work on it (the FinaSU, SUSFS and NoMount integration, and the vendor module check), donations are welcome but entirely optional.

<div align="center">

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/nanairo8890)

</div>

---

## Credits & Upstreams

- [**LF52406**](https://github.com/LF52406) — Equinox Kernel, the base of this edition
- [**LineageOS/android_kernel_xiaomi_sm8450**](https://github.com/LineageOS/android_kernel_xiaomi_sm8450) — primary kernel base used by Equinox
- [**LineageOS/android_kernel_qcom_sm8450**](https://github.com/LineageOS/android_kernel_qcom_sm8450) — Qualcomm common-kernel upstream used by Equinox
- [**Android Common Kernel**](https://android.googlesource.com/kernel/common) / [**Linux Kernel**](https://www.kernel.org/) — Android kernel infrastructure and upstream Linux
- [**FinaSU**](https://github.com/LyraVoid/FinaSU) by **LyraVoid**, based on [**KernelSU**](https://github.com/tiann/KernelSU) by **tiann** — kernel root implementation of this edition
- [**SUSFS**](https://gitlab.com/simonpunk/susfs4ksu) by **simonpunk** — SUSFS integration for Linux 5.10
- [**DroidSpaces**](https://github.com/ravindu644/Droidspaces-OSS) by **ravindu644** — container runtime and kernel requirements
- [**NoMount**](https://github.com/maxsteeel/nomount) by **maxsteeel**, with a fix by **deref3046** — VFS path redirection, built in as FinaSU's NoMount backend
- [**AnyKernel3**](https://github.com/osm0sis/AnyKernel3) by **osm0sis** — flashable kernel packaging
- [**Nanairo8890**](https://github.com/nanairo8890) — FinaSU, SUSFS, BBR and NoMount integration of this edition

Thanks to Qualcomm, LineageOS contributors, Android Common Kernel contributors, and the broader Linux kernel community for the upstream kernel, platform, and driver work that Equinox builds upon.
