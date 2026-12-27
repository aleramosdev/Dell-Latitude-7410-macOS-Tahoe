<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <strong>English</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Tahoe%2026.7.5%20(25G450)-007AFF?style=for-the-badge&logo=apple&logoColor=white" />
  <img alt="OpenCore" src="https://img.shields.io/badge/Bootloader-OpenCore-1D1D1F?style=for-the-badge" />
  <img alt="CPU" src="https://img.shields.io/badge/CPU-Intel%20i7--10610U%20(Comet%20Lake--U)-0071C5?style=for-the-badge&logo=intel&logoColor=white" />
  <img alt="SMBIOS" src="https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-34C759?style=for-the-badge" />
    <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/aleramosdev/Dell-Latitude-7410-macOS-Tahoe?style=for-the-badge&color=30D158&logo=github" /></a>
  <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/total?style=for-the-badge&color=BF5AF2" /></a>
  <img alt="Upstream PRs" src="https://img.shields.io/badge/Upstream%20PRs-14%20Submitted-FF9F0A?style=for-the-badge&logo=git&logoColor=white" />
  <a href="../../releases"><img alt="Download EFI" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **Download the ready-to-use `EFI` folder exclusively from [GitHub Releases](../../releases).**
> The `main` branch intentionally contains **only multilingual documentation** (zero bloat, logs, or temporary files). Each Release archive contains **only the clean, SMBIOS-sanitized `EFI/` folder (`EFI/BOOT` + `EFI/OC`)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Table of Contents

1. [Hardware Specifications & Identifiers](#1-hardware-specifications--identifiers)
2. [Feature Status Matrix (What Works)](#2-feature-status-matrix-what-works)
3. [Boot Architecture & Load Order](#3-boot-architecture--load-order)
4. [Zero-Boot-Args Philosophy & OTA Update Safety](#4-zero-boot-args-philosophy--ota-update-safety)
5. [Complete Kext Inventory, Custom Forks & Upstream PRs](#5-complete-kext-inventory-custom-forks--upstream-prs)
6. [Deep-Dive Engineering Changelog (Per Subsystem)](#6-deep-dive-engineering-changelog-per-subsystem)
7. [Complete ACPI SSDT Reference](#7-complete-acpi-ssdt-reference)
8. [Sleep Modes: Native ACPI S3 + S4 Safe Sleep](#8-sleep-modes-native-acpi-s3--s4-safe-sleep)
9. [Complete Dell Latitude 7410 BIOS Settings](#9-complete-dell-latitude-7410-bios-settings)
10. [Live Hardware Benchmarks](#10-live-hardware-benchmarks)
11. [Installation, GenSMBIOS & Post-Install Verification](#11-installation-gensmbios--post-install-verification)
12. [Troubleshooting FAQ](#12-troubleshooting-faq)
13. [Credits](#13-credits)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. Hardware Specifications & Identifiers

| Component | Exact Hardware / Identifier | Driver / Method | Status |
| :--- | :--- | :--- | :--- |
| **Model** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | Fully Supported |
| **CPU** | Intel Core i7-10610U (4C/8T, vPro, Comet Lake-U) | Native XCPM (`SSDT-PLUG`) + `CPUFriend` | Full Turbo & C8/C10 |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal, QuickSync, 60fps Liquid Glass |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | Custom `ForbiddenItlwm 0.8.0` (`IO80211Family`) | Native Wi-Fi 6, AWDL, AirDrop, P2P Miracast |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + Custom `BTLEAdvFixup` | AirDrop, Handoff, Continuity, A2DP |
| **Audio** | Realtek ALC295 + Intel HDMI Audio (`HDEF`) | Custom `IOAudioHDA 2.0.0+` | MSI/IOC DMA, 192 kHz 24-bit, Dual-ADC, HDMI |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | Custom `VoodooI2C` + Custom `VoodooI2CHID` | Native Multi-Touch Gestures, Palm Rejection |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | Custom `VoodooI2C` + Custom `VoodooI2CHID` | Pure Direct Touch (Short-Report Fix) |
| **Keyboard** | Internal PS/2 Keyboard (ABNT2 ISO Layout) | Custom `VoodooPS2Controller` + `VoodooPS2Keyboard` | ISO Layout + Apple `Fn` (`0x3f`) Combos |
| **Card Reader** | Realtek RTS525A PCIe SD Card Reader (`10EC:525A`) | Custom `RealtekCardReader` + `RealtekCardReaderFriend` | Full Speed + PCIe L1.1/L1.2 C-States |
| **Sensors / Fan** | Dell SMM Thermal & Fan Controller | Custom `SMCDellSensors 1.3.9` + `VirtualSMC` | Low-SMI Polling (~75% fewer SMIs) |
| **Ambient Light** | ACPI Ambient Light Sensor (`ALSD` / `ACPI0008`) | `SSDT-ALSD` + `SMCLightSensor` | Working |
| **Sleep / Wake** | Native ACPI S3 + S4 Safe Sleep (`HibernateMode = Auto`) | `SSDT-GPRW` + `HibernationFixup` (`PowerTimeoutKernelPanic = False`) | Instant ~1.08s S3 Wake + S4 Safe Sleep |
| **VT-d / IOMMU** | Intel VT-d (2× DRHD: `0xFED90000` iGPU + `0xFED91000` PCIe) | `SSDT-DMAR.aml` (`136 B`, iGPU `RMRR #1` preserved) + `DisableIoMapperMapping = True` | Native `AppleVTD` Active (0 Faults) |
| **USB / TB3** | Intel Comet Lake-LP xHCI + Intel JHL7540 Titan Ridge TB3 | `SSDT-XHUB` + `SSDT-EC-USBX` + `SSDT-TB3-TitanRidge` + `RP05`/`PXSX` DeviceProperties + `AppleVTD` | Mapped USB 2.0/3.x & Native `AppleThunderboltNHIType3` TB3 (Hot-Plug USB-C Tested) |
| **macOS Tested** | **macOS Tahoe 26.7.5** (Build `25G450`) | `MinKernel=25.0.0` / `MaxKernel=25.99.99` guards | Daily-Driver Stable |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. Feature Status Matrix (What Works)

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

| Feature | Status | Notes |
| :--- | :---: | :--- |
| **Metal Acceleration & QuickSync** | ✅ | Hardware H.264/HEVC encode & decode via Intel UHD 630 (`0x3E9B`) |
| **Liquid Glass / WindowServer 60fps** | ✅ | `Skalea v1.0.46` (`30` patches: 1:1 fractional HiDPI, `QcLayerCull`, `QcBgSub`, `QcMaskEdge`, `AkBaseline`) + `CASyncFix 0.9.1` (`casyncflush=0 casyncfreeze=2`) + `WhateverGreen 1.7.2 + PR #131` + `igfxfw=2` + `rps-control` + `SharedCacheWire 0.1.1` |
| **Wi-Fi 6 (802.11ax, WPA3, 5 GHz)** | ✅ | Native macOS Wi-Fi menu (`IO80211Family`), zero HeliPort needed |
| **AirDrop, Handoff & Continuity** | ✅ | Bidirectional AirDrop + Universal Clipboard via `ForbiddenItlwm` AWDL + `BTLEAdvFixup` |
| **Wi-Fi Direct (P2P / Miracast)** | ✅ | Native AX201 P2P firmware engine (`ItlP2PService`, [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)) |
| **Speakers, Internal Mic, P2 Jack & HDMI Audio** | ✅ | `IOAudioHDA` MSI/IOC, Dual-ADC ALC295, 44.1–192 kHz, anti-pop EAPD, 500 ms debounce |
| **Multi-Touch Precision Touchpad** | ✅ | All macOS 1–4 finger gestures, Force Click, thumb-vs-palm rejection, APIC interrupt mode |
| **Direct Touchscreen (`ELAN900C`)** | ✅ | Short HID input report zero-padding fix + all finger transducer slots scanned |
| **Keyboard Backlight & Brightness Keys** | ✅ | Hardware EC backlight + `BrightnessKeys.kext` + `SSDT-PNLF.aml` |
| **Apple `Fn` Shortcuts (Emoji, Forward Delete, etc.)** | ✅ | `Insert` (`e052`) & `Menu` (`e05d`) mapped to Apple `Fn (0x3f)` while preserving `Alt Gr` |
| **SD Card Reader & CPU Deep C-States (C8/C10)** | ✅ | Fixed inverted L1SS/CLKREQ check in `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) |
| **Battery Readout & Thermal/Fan Monitoring** | ✅ | `SMCBatteryManager` + low-SMI `SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)) |
| **Native Intel VT-d (`AppleVTD` / IOMMU)** | ✅ | Surgical `SSDT-DMAR.aml` (`136 B`, keeps iGPU `RMRR #1` 72 MB, `Flags=0x01`) + `DisableIoMapper = False` + `DisableIoMapperMapping = True` + `IOAudioHDA` `AppleVTDDeviceMapper` ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)) |
| **Sleep / Wake (Native ACPI S3 + S4 Safe Sleep)** | ✅ | Verified ~1.08s S3 wake (AC & battery) + S4 Safe Sleep + bit-for-bit restored HDA audio ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)) |
| **macOS OTA Software Updates** | ✅ | `revpatch=sbvmm` + Safe Mode (`-x`) & Installer (`root-dmg`) guards in all custom kexts |
| **DRM (Safari Netflix / Apple TV+)** | ⚠️ | Intel iGPU limitation in Safari (works in Chrome/Firefox via Widevine) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. Boot Architecture & Load Order

```mermaid
flowchart LR
    OC["OpenCore Bootloader"] --> ACPI["15 ACPI SSDTs<br/>(DMAR, TB3, PLUG, EC-USBX, I2C, XHUB)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ Custom SMCDellSensors)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> SCW["[33] SharedCacheWire.kext<br/>(MUST BE LAST)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. Zero-Boot-Args Philosophy & OTA Update Safety

Previously, this setup required **17 separate `boot-args`** (`-vi2c-force-apic`, `itlwm_*`, `-itlawdl*`, `-btleadv*`, `iahda-lang=pt-BR`, etc.). We moved **all 15 hardware/driver defaults directly inside our custom kext builds**, leaving `NVRAM -> boot-args` with only **2 clean flags**:

```text
revpatch=sbvmm darkwake=0
```

- **`revpatch=sbvmm`**: Allows native macOS OTA updates via System Settings with `RestrictEvents.kext`.
- **`darkwake=0`**: Ensures clean wake behavior without spurious dark-wake loops.
- **Built-in Safe Mode (`-x`) & Installer (`root-dmg`) protection**:
  - Every Lilu plugin (`BTLEAdvFixup`, `SMCDellSensors`, `CASyncFix`, `SharedCacheWire`) registers with **`LiluAPI::AllowNormal`** (automatically skipped in Safe Mode, Single-User Mode, and macOS Installer).
  - Standalone IOKit kexts (`ForbiddenItlwm` P2P, `IOAudioHDA`) explicitly check `PE_parse_boot_argn("-x", ...)` and `PE_parse_boot_argn("root-dmg", ...)` so macOS upgrades and recovery boots can never panic or stall.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. Complete Kext Inventory, Custom Forks & Upstream PRs

Exact load order in `EFI/OC/config.plist -> Kernel -> Add`:

| # | BundlePath | Kernel Range | Upstream | Custom Fork & Upstream PR |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | All | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| `01` | `CPUFriend.kext` | All | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Upstream |
| `02` | `CPUFriendDataProvider.kext` | All | Custom | Dell Latitude 7410 i7-10610U XCPM vectors |
| `03` | `VirtualSMC.kext` | All | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| `04` | `SMCProcessor.kext` | All | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| `06` | `SMCBatteryManager.kext` | All | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| `07` | `SMCDellSensors.kext` | All | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `08` | `SMCLightSensor.kext` | All | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| `09` | `WhateverGreen.kext` | All | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Upstream |
| `10` | `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13` | `RestrictEvents.kext` | All | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) | Upstream |
| `14` | `FeatureUnlock.kext` | All | [acidanthera/FeatureUnlock](https://github.com/acidanthera/FeatureUnlock) | Upstream |
| `15` | `HibernationFixup.kext` | All | [acidanthera/HibernationFixup](https://github.com/acidanthera/HibernationFixup) | Upstream |
| `16` | `NVMeFix.kext` | All | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) | Upstream |
| `17` | `BrightnessKeys.kext` | All | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | Upstream |
| `18` | `XHCI-unsupported.kext` | All | [RehabMan/OS-X-USB-Inject-All](https://github.com/RehabMan/OS-X-USB-Inject-All) | Upstream |
| `19` | `IntelBluetoothFirmware.kext` | All | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | Upstream |
| `20` | `BlueToolFixup.kext` | `21.0.0+` | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Upstream |
| `21` | `BTLEAdvFixup.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | Custom build from [aleramosdev/ForbiddenItlwm](https://github.com/aleramosdev/ForbiddenItlwm) |
| `22` | `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23` | `RealtekCardReader.kext` | All | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `24` | `RealtekCardReaderFriend.kext` | All | [0xFireWolf/RealtekCardReaderFriend](https://github.com/0xFireWolf/RealtekCardReaderFriend) | Upstream |
| `25–28` | `VoodooI2C.kext` (+ `Services`, `GPIO`, `Input`) | All | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | All | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | All | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | All | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1) (**MUST BE LAST**) |

*(Disabled legacy entries kept for reference only: `SMCSuperIO`, `AppleALC`, `SimpleHDA`.)*

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. Deep-Dive Engineering Changelog (Per Subsystem)

### 6.1 Wi-Fi 6 (`ForbiddenItlwm 0.8.0-alpha.2`) & Bluetooth (`BTLEAdvFixup 0.9.15`)
- **Zero-boot-arg defaults:** Regulatory domain (`BR`), 802.11ax HE, WPA3-SAE, AWDL, and Wi-Fi Direct P2P enabled natively without cluttering `boot-args`.
- **AX201 Wi-Fi Direct (P2P / Miracast) Engine ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)):**
  - Full `iwx` firmware P2P MAC/STA/PHY context management (`ItlP2PService`) enabling native macOS Control Center → Miracast TV streaming.
  - Hardened `ItlP2PService` against double-`stop()` and missing retain/release pairs, added `p2pTransitioning` concurrency guards, fixed STA 4 teardown `SysAssert`, and reset P2P state cleanly in `iwx_stop()`.
  - Automatically disables P2P in Safe Mode (`-x`) and macOS Installer (`root-dmg`).
- **`BTLEAdvFixup` hardening:**
  - Restricted to `LiluAPI::AllowNormal`, converted shared counters and `interruptPipe` to atomics, reset `irkResolutionOn` upon USB re-enumeration, and added automatic retry for HCI opcode `0x202d` (verified: `BTLEAdvIrkPatches=4`, `BTLEAdvIrkResolutionStatus=0`, `BTLEAdvVerifyRescueFailures=0`).

### 6.2 Native HD Audio (`IOAudioHDA 2.0.0+` — [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9), [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10), [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11), [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12), [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13))
- **Native `AppleVTDDeviceMapper` (VT-d / IOMMU) Support ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)):** Sets `"IOPCIUseDeviceMapper" = True`, opens `pciDevice`, acquires `IOMapper::copyMapperForDevice(pciDevice)`, allocates DMA buffers with `kIOMemoryHostPhysicallyContiguous | kIOMemoryMapperNone` + `prepare()`/`complete()`, and passes `dmaMapper` into `IODMACommand::withSpecification(...)` (`IOAudioHDADMAMapper = "device"`, `HDAS@1F,3` `iommu-selection = <11000000>`).
- **Intel Gen9 DarkWake Power Well 2 Guard & `ICISBusy` Recovery ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)):** Guards `setupOutputs()`, `restoreAfterWake()`, and `routeDisplayAudio()` when `displayPowerState() == 0`, and clears stuck `kICISBusy` on timeout in `sendCommand()` so an unpowered Intel HDMI codec (`8086:280b`) can never wedge the Immediate Command bus for Realtek ALC295. Verified bit-for-bit identical `Boot` vs `Wake` codec registers (`icis=02`, `dac(p=00 a=57 s=00 f=0031)`, `pin14(p=00 c=40 e=02 a=00)`) across consecutive S3 sleep/wake cycles!
- **Dell ALC295 S3 Wake Speakers ([PR #10](https://github.com/chris1111/IOAudioHDA/pull/10)) & Dynamic HDMI Hotplug ([PR #11](https://github.com/chris1111/IOAudioHDA/pull/11)):** 50 ms AFG settle + speaker EAPD/PinControl re-assert after S3 wake, and `hotplugHDMI` so unplugged HDMI outputs never clutter Sound Settings / Control Center.
- **MSI / IOC DMA Interrupt Engine + Hi-Res + Dual-ADC:** Hardware MSI/IOC interrupts with lock-free seqlock (`SampleOffset = 256`), 44.1–192 kHz 16/24-bit PCM, Dell ALC295 Dual-ADC combo-jack headset mic (`Pin 0x19 -> Mixer 0x23 -> ADC 0x08`), EAPD anti-pop, Safe Mode (`-x`) / Installer (`root-dmg`) guard ([PR #12](https://github.com/chris1111/IOAudioHDA/pull/12)), and localized `pt-BR` names via `Info.plist`.

### 6.3 Precision Touchpad & Touchscreen (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) & `VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89), [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90), [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91))
- **`VoodooI2C` (`VoodooI2CDeviceNub` + `VoodooI2CNativeEngine`):**
  - **Direct hardware APIC (`>0x2f`) without `-vi2c-force-apic`:** Eliminates Comet Lake-LP `GPIROUTIOXAPIC` latency on `TPD1 (0x33)` and `TPL0 (0x5F)` out of the box.
  - Routed `readI2C()` through `command_gate->runAction(...)` with `isInactive()` guards (fixes concurrent I2C bus races).
  - Enforced strict polling vs APIC mutual exclusion (`else if (has_apic_interrupts)` returning `kIOReturnNoInterrupt`), fixed `sizeof(UInt16)` APIC pin read, and fixed `gpio_controller` retain/release leak.
  - Fixed `VoodooI2CNativeEngine` coordinate clamping, thumb-vs-palm rejection, and stale `isForceClickEnabled` cache invalidation.
- **`VoodooI2CHID` (`ELAN0670` Touchpad & `ELAN900C` Touchscreen):**
  - **ELAN900C `TPL0` Touchscreen resurrection:** Pre-allocated input report buffer + guarded `return_size <= 2` + **zero-padded short HID input reports up to `wMaxInputLength - 2`** (fixes macOS rejecting valid short ELAN900C touch packets as truncated!).
  - Scanned **all finger transducer slots** instead of stopping on the first inactive slot, fixed touchscreen timer leaks and `SInt64` timestamp/null-pointer bugs, and configured pure native direct touch (`should_have_interface = false`, `max_after_typing = 0`).
  - Routed `interruptOccured()` through `command_gate->runAction`, hardened `reset_completed` synchronization, fixed S3 sleep/wake ordering + `_PS0`, fixed `setReport` report ID `>= 0x0F`, deferred `registerService()` until after `parseElements()`, and verified Precision Touchpad mode after wake.

### 6.4 Internal PS/2 Keyboard (`VoodooPS2` — [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70))

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>
- **Dell Latitude 7410 ABNT2 ISO Profile (applied in `Default` so OpenCore `"Acidanthera"` SMBIOS never overrides it):**
  - `Use ISO layout keyboard = true` (fixes ABNT2 `/ ? °` and `\|` keys).
  - Maps **`Insert` (`e052`)** and **`Menu` (`Fn + ?/°`, `e05d`)** to native Apple **`Fn` (`0x3f`)** while keeping **`Alt Gr`** 100% intact for ABNT2 symbols.
- **Native Apple `Fn` (`0x3f`) Kernel Combos:**
  - `Fn + E` → macOS Emoji & Symbols picker
  - `Fn + Backspace` → Forward Delete
  - `Fn + Left / Right / Up / Down` → `Home` / `End` / `Page Up` / `Page Down`
- **6 Kernel Stability Fixes:** Initialized timestamp in `initKeyboard()`, used `kDP_SetDefaultsAndDisable` (`0xF5`), added bounded timeouts to i8042 polling loops, gated controller commands via `_cmdGate->runAction`, fixed SysRq `LeftAlt`, and added null-pointer guard in `setLEDs()`.

### 6.5 Power Management, C-States & Thermal (`RealtekCardReader` [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) & `SMCDellSensors` [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86))
- **`RealtekCardReader` (`RTS525A`):**
  - **Critical C-State bugfix:** Fixed inverted `&&` → `||` condition in `RealtekRTS525AController::setupCardClock()` that previously blocked `enableClockRequest()` whenever L1.1 or L1.2 was enabled — **unlocking PCIe L1 Substates (L1.1/L1.2) and CPU Package C8/C10**!
  - Also fixed ping-pong buffer offset (`0`), 64 KB DMA scatter-gather alignment mask, `prepareToSleep()` idle timer race, `setPowerState()` re-entrancy guard, and `0xFFFFFFFF` link-down IRQ storm filter.
- **`SMCDellSensors`:**
  - Added `KernelVersion::Tahoe` + `LiluAPI::AllowNormal`.
  - Skipped redundant `TempInfo::CPU` SMM polling (already handled lock-free via MSRs in `SMCProcessor`) and increased interval to `1000 ms`, cutting costly Dell SMM interrupts (SMIs) by **~75%**.
  - Fixed sleep/shutdown synchronization (`IOLockSleep`, deferred `IOSleepHandler` ack after `handlePowerOff` with timeout + `!busy` wait), `tempCount` indexing, `I8K_MAX_TEMP` filter, `properties` null check, and `minSpeed` clamp.

### 6.6 Graphics Smoothness & `bluetoothd` Stability on macOS Tahoe (`CASyncFix 0.9.0` + `SharedCacheWire 0.1.1` [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1))
- **`CASyncFix.kext`:** Patches CoreAnimation / WindowServer synchronization on Intel UHD 630 under macOS Tahoe `26.6–26.7.5`, eliminating Liquid Glass UI animation stutters.
- **`SharedCacheWire.kext` ([PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1)):** Filtered `wireChunk()` to wire **only** `dyld_shared_cache` vnodes (skipping user binaries like `/usr/sbin/bluetoothd`, which previously hit `CODESIGNING: Invalid Page` crash loops on macOS 26.7.x). **Must remain the last entry in `Kernel -> Add`**.

### 6.7 Native Intel VT-d (`AppleVTD` / IOMMU via `SSDT-DMAR.aml`)
- **OEM BIOS `DMAR` (`200 B`):** Contains 2 `DRHD` units (`0xFED90000` scoped to iGPU `00:02.0` + `0xFED91000` `INCLUDE_PCI_ALL` with IOAPIC `1e.7` & HPET `1e.6`) plus 3 conflicting `RMRR` blocks (`14.0` XHCI, `02.0` iGPU stolen memory, `16.7` ME).
- **Patched `SSDT-DMAR.aml` (`136 B`, checksum `0xb3`):** Preserves both `DRHD` units (`0xFED90000` + `0xFED91000`) **and `RMRR #1` (`0x58000000..0x5C7FFFFF`, 72 MB iGPU stolen/framebuffer memory for `00:02.0`)** while stripping only the conflicting USB XHCI (`14.0`) and ME (`16.7`) RMRRs, and sets `Flags=0x01` (`INTR_REMAP` only, matching real `MacBookPro16,2`).
- **OpenCore Configuration:** `ACPI -> Delete -> DMAR = True`, `ACPI -> Add -> SSDT-DMAR.aml = True`, `Kernel -> Quirks -> DisableIoMapper = False`, `DisableIoMapperMapping = True`. Verified bit-exact across **7.86M+ 4 KB IOMMU pages** under concurrent Metal VRAM (`1536 MB`) + NVMe `F_NOCACHE` + Wi-Fi AX201 + Audio DMA stress (**0 errors, 0 GPU recoveries**).
- **Verified Live:** `AppleVTD` active (`2× DRHD` in MSI, **0 kernel faults**), `ForbiddenItlwm` (`ItlwmDMAMapper = "device"`), `IOAudioHDA` (`IOAudioHDADMAMapper = "device"`), `RealtekCardReader` (`IODMACommandPool`), and `AppleThunderboltNHIType3` with real hardware IOMMU DMA protection.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. Complete ACPI SSDT Reference

All 15 enabled ACPI tables in `EFI/OC/ACPI/`:

| Table | Purpose |
| :--- | :--- |
| `SSDT-DMAR.aml` | Surgical `DMAR` (`136 B`, preserves both DRHDs + iGPU `RMRR #1` 72 MB, `Flags=0x01`) for native `AppleVTD` (VT-d) |
| `SSDT-PLUG.aml` | Injects `plugin-type = 1` on `PR00` for native Intel XCPM CPU power management |
| `SSDT-EC-USBX.aml` | Creates macOS-compatible `EC` device and `USBX` USB power properties |
| `SSDT-AWAC.aml` | Enables legacy `RTC0` / disables `AWAC` system clock incompatibility |
| `SSDT-XOSI.aml` | Routes `_OSI("Darwin")` to Windows ACPI paths for I2C, GPIO, and modern devices |
| `SSDT-GPI0.aml` | Activates Intel LPSS GPIO controller (`GPI0`) for `VoodooGPIO` |
| `SSDT-I2C.aml` | Configures Comet Lake-LP I2C controllers (`I2C0`/`I2C1`) for `TPD1` & `TPL0` |
| `SSDT-PNLF.aml` | Injects `PNLF` (`APP0002`) for native internal eDP backlight control |
| `SSDT-SBUS-MCHC.aml` | Injects `BUS0` (SMBus) and `MCHC` for native memory/bus power management |
| `SSDT-ALSD.aml` | Exposes ACPI Ambient Light Sensor (`ALSD` / `ACPI0008`) |
| `SSDT-GPRW.aml` | Prevents instant wake from USB/PCIe devices by patching `_PRW` (`GPRW`) |
| `SSDT-FixShutdown.aml` | Ensures clean power-off instead of rebooting when shutting down macOS |
| `SSDT-DMAC-XSPI.aml` | Aligns DMA Controller and SPI controller properties for Comet Lake-LP |
| `SSDT-XHUB.aml` | Complete Dell Latitude 7410 USB 2.0 / 3.x / Type-C port map |
| `SSDT-TB3-TitanRidge.aml` | Intel JHL7540 Titan Ridge TB3 ACPI topology (`601 B`, `_OSI("Darwin")` guarded: `RP05.PXSX` → `DSB0/NHI0`, `DSB1`, `DSB4`; paired with `RP05`/`PXSX` `DeviceProperties`, 0 ACPI collisions) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. Sleep Modes: Native ACPI S3 + S4 Safe Sleep

This EFI uses **100% native ACPI S3 + S4 Safe Sleep** (`HibernateMode = Auto`, `HibernateSkipsPicker = True`, `PowerTimeoutKernelPanic = False`) — verified at **~1.08 s wake on battery** with zero errors, working audio, Wi-Fi, Bluetooth, and Thunderbolt 3 across consecutive sleep cycles.

Recommended `pmset` settings (matches a real MacBook Pro):

```bash
sudo pmset -a hibernatemode 3 standby 1 autopoweroff 1 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Complete Dell Latitude 7410 BIOS Settings

| BIOS Section | Setting | Recommended Value |
| :--- | :--- | :--- |
| **General → Boot Sequence** | Boot List Option | **UEFI** |
| **System Configuration → SATA Operation** | SATA Mode | **AHCI** |
| **System Configuration → Thunderbolt Adapter** | Enable Thunderbolt Technology Support | **Enabled** (Security: *No Security* or *User Authorization*) |
| **System Configuration → Audio** | Enable Audio / Microphone / Internal Speaker | **Enabled** |
| **System Configuration → Miscellaneous** | Enable Camera / SD Card | **Enabled** |
| **Security → TPM 2.0 Security** | TPM On | **Disabled** (recommended for macOS) |
| **Security → Computrace / Absolute** | Absolute | **Disabled / Permanently Disabled** |
| **Security → Intel SGX** | Intel SGX Enable | **Disabled** |
| **Secure Boot → Secure Boot Enable** | Secure Boot | **Disabled** |
| **Performance** | Multi Core Support, Intel SpeedStep, C-States, TurboBoost, HyperThread | **Enabled** |
| **Power Management** | Wake on AC / Wake on LAN / Wake on Dell USB-C Dock | **Disabled** (prevents spurious wakes) |
| **Power Management → Block Sleep** | Block Sleep (S3 State) | **Disabled** (required for S3) |
| **POST Behavior → Fastboot** | Fastboot | **Thorough** (or Minimal; avoid aggressive Fast Boot if USB fails) |
| **Virtualization Support** | Virtualization / VT for Direct I/O (VT-d) | **Enabled** (**Required** for `SSDT-DMAR.aml` & native `AppleVTD`) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. Live Hardware Benchmarks

<p align="center">
  <img src="assets/benchmarks-dashboard.svg" alt="Dell Latitude 7410 Live Hardware Benchmarks Dashboard" width="100%" />
</p>

### Official Geekbench 7.1.2 Verified Results (macOS Tahoe `26.7.5`, `25G450`)

| Test | Score | Official Verified Link |
| :--- | :---: | :--- |
| **CPU Single-Core** (`i7-10610U`) | **`1,354`** | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **CPU Multi-Core** (`i7-10610U`, 4C/8T) | **`3,389`** | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **GPU Metal** (`UHD 630`, `2048 MB` VRAM) | **`4,514`** | [browser.geekbench.com/v7/gpu/547188](https://browser.geekbench.com/v7/gpu/547188) |
| **GPU OpenCL** (`UHD 630`, `24 CUs @ 1150 MHz`) | **`3,413`** | [browser.geekbench.com/v7/gpu/547209](https://browser.geekbench.com/v7/gpu/547209) |

| Subsystem | Measured Live Result (`macOS Tahoe 26.7.5` + `AppleVTD`) |
| :--- | :--- |
| **CPU (`i7-10610U`, 4C/8T)** | OpenSSL AES-256-CBC: **`2,253.0 MB/s`** (8T) · SHA-256: **`942.7 MB/s`** (8T) · 30s AVX/FMA Stress: **`1,493.6 M/s` peak** (`CPU_Speed_Limit = 100`, `0` thermal warnings) |
| **RAM (`16 GB DDR4-2667`)** | STREAM 8T Peak: **`15.47 GB/s` Triad / `14.25 GB/s` Copy** (768 MB) · 1T Copy: `10.35 GB/s` · `81%` free at idle |
| **NVMe SSD (`ADATA LEGEND 710 1 TB`)** | Seq Read: **`2,045.3 MB/s`** · Seq Write: **`1,536.8 MB/s`** (`F_NOCACHE + FULLFSYNC`) · 4K Rand Read: **`52,118 IOPS` (QD8)** / `7,352 IOPS` (QD1) |
| **GPU (`Intel UHD 630`, Metal 3)** | Metal 3 FP32 Compute: **`26.8 GFLOPS`** · QuickSync HW **H.264 1080p = YES** · **HEVC 1080p = YES** (`2048 MB` VRAM) |
| **Wi-Fi (`Intel AX201`, `ForbiddenItlwm`)** | `802.11ac` 5 GHz 80 MHz (`867 Mbps` PHY) · **`401.8 Mbps` Down / `89.9 Mbps` Up** (`networkQuality -s`) · `19.45 ms` ping (`0.0%` loss) |
| **Audio + VT-d + Sleep** | `AppleVTD` active (`0` faults) · `IOAudioHDA` `Mapper=device`, `MSI (IOC)`, **bit-for-bit identical Boot vs S3 Wake registers** · `1.08s` S3 wake |

> 📊 **Full raw numbers, methodology & register dumps:** see **[`BENCHMARKS.md`](BENCHMARKS.md)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. Installation, GenSMBIOS & Post-Install Verification

### Installation
1. Download **`Dell-Latitude-7410-EFI.zip`** from **[GitHub Releases](../../releases)**.
2. Extract the `EFI` folder (`EFI/BOOT` + `EFI/OC`) to your FAT32 EFI System Partition.
3. **Generate your own `MacBookPro16,2` SMBIOS** (all personal identifiers in the Release `config.plist` have been sanitized to placeholders):
   - Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) → Option `3` → type `MacBookPro16,2`.
   - Open `EFI/OC/config.plist` (e.g., with ProperTree or OpenCore Configurator) and fill `PlatformInfo -> Generic`:
     - `SystemSerialNumber`
     - `MLB`
     - `SystemUUID`
     - `ROM` (6-byte hex MAC address)
4. Reboot, clear NVRAM once in OpenCore picker (`ResetNvramEntry.efi`), and boot macOS!

### Post-Install Verification Commands
```bash
# 1. Verify all custom kexts loaded cleanly
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek"

# 2. Verify native AppleVTD (VT-d) + per-device DMA mappers
ioreg -rc AppleVTD -d 1
ioreg -rc IOAudioHDAController -d 1 | grep -E "IOAudioHDADMAMapper|IOAudioHDAInterrupts|IOAudioHDABootRegs|IOAudioHDAWakeRegs"
# Expected: IOAudioHDADMAMapper = "device", IOAudioHDAInterrupts = "MSI (IOC)"

# 3. Verify minimal boot-args
nvram boot-args
# Expected: revpatch=sbvmm darkwake=0

# 4. Verify Touchpad (TPD1) & Touchscreen (TPL0) attached
ioreg -r -c VoodooI2CHIDDevice -d 3 | grep -E "\+-o "

# 5. Verify ABNT2 ISO + Apple Fn keyboard profile
ioreg -r -c ApplePS2Keyboard -d 1 | grep -E '"Use ISO layout keyboard"|"Make Application key'
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. Troubleshooting FAQ

- **I have an US/ANSI keyboard instead of Brazilian ABNT2 ISO:**
  Open `EFI/OC/Kexts/VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext/Contents/Info.plist`, go to `IOKitPersonalities -> ApplePS2Keyboard -> Platform Profile -> Default`, and change `Use ISO layout keyboard` from `<true/>` to `<false/>`.
- **iMessage / FaceTime / iCloud won't sign in:**
  Make sure you generated unique `MacBookPro16,2` SMBIOS values with `GenSMBIOS` and did **not** boot with the sanitized placeholder serial (`C02XXXXXXXXX`).
- **macOS OTA Update shows an error or stalls:**
  Ensure `RestrictEvents.kext` is enabled and `revpatch=sbvmm` is in `boot-args`. All custom kexts automatically disable themselves inside the macOS Installer (`root-dmg`).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 13. Credits

- **[Acidanthera](https://github.com/acidanthera)** — OpenCore, Lilu, VirtualSMC, WhateverGreen, CPUFriend, VoodooPS2, RestrictEvents, FeatureUnlock, HibernationFixup, NVMeFix, BrightnessKeys, BrcmPatchRAM
- **[retropineaple](https://github.com/retropineaple/ForbiddenItlwm)** — `ForbiddenItlwm` & `BTLEAdvFixup`
- **[chris1111](https://github.com/chris1111/IOAudioHDA)** — `IOAudioHDA`
- **[VoodooI2C Team](https://github.com/VoodooI2C)** — `VoodooI2C`, `VoodooI2CHID`, `VoodooGPIO`, `VoodooInput`
- **[0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader)** — `RealtekCardReader` & `RealtekCardReaderFriend`
- **[trungkiengrxer](https://github.com/trungkiengrxer)** — `CASyncFix` & `SharedCacheWire`
- **[labrouss](https://github.com/labrouss/S0ixStandby)** & contributors — `S0ixStandby` & `DeepIdleInputWake`
- **[OpenIntelWireless](https://github.com/OpenIntelWireless)** — `IntelBluetoothFirmware`
