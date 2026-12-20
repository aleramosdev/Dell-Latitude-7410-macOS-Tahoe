# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <strong>English</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Download the ready-to-use `EFI` folder exclusively from [GitHub Releases](../../releases).**
> This repository intentionally keeps only multilingual documentation on `main` (zero bloat or temporary files). The Release archive contains **only the clean, sanitized `EFI/` directory**.

---

## Hardware Specifications

| Component | Model / Details | Status |
| :--- | :--- | :--- |
| **Laptop** | Dell Latitude 7410 (Comet Lake-U) | Fully Supported |
| **CPU** | Intel Core i7-10610U (4C/8T, Comet Lake-U) | Native XCPM + `CPUFriend` |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | Native `IO80211Family` (`ForbiddenItlwm` + AWDL + P2P Miracast) |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | Working + Continuity/AirDrop (`BTLEAdvFixup`) |
| **Audio** | Realtek ALC295 + Intel HDMI Audio | Native `IOAudioHDA` (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | Native Multi-Touch Gestures (`VoodooI2C` APIC mode) |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`) | Native Direct Touch (`VoodooI2CHID` short-report fix) |
| **Keyboard** | Internal PS/2 Keyboard (ABNT2 ISO) | Native + Apple `Fn` (`0x3f`) combos (`VoodooPS2`) |
| **Card Reader** | Realtek RTS525A PCIe SD Card Reader | Working + PCIe L1.1/L1.2 C-State fix (`RealtekCardReader`) |
| **Sensors / Fan** | Dell SMM Thermal & Fan Controller | Working + low-SMI polling (`SMCDellSensors`) |
| **Sleep** | Native ACPI S3 & Experimental S0ix (Deep Idle) | Working (`S0ixStandby` + `DeepIdleInputWake`) |
| **macOS Tested** | **macOS Tahoe 26.7.3** (Build `25G342`) | Stable |
| **SMBIOS** | `MacBookPro16,2` | Sanitized in Release (regenerate before use!) |

---

## Minimal `boot-args` Architecture

Nearly all kext parameters were moved **internally into our custom kext builds** (zero-boot-arg philosophy), reducing `boot-args` from 17 flags down to just **2**:

```text
revpatch=sbvmm darkwake=0
```

Every custom kext also guards against **Safe Mode (`-x`)** and **macOS Installer (`root-dmg`)** (`LiluAPI::AllowNormal` or explicit boot-arg checks) so OTA macOS updates and recovery boots are never disrupted.

---

## Kexts Used, Custom Forks & Upstream Pull Requests

| Kext | Role | Upstream | Custom Fork & Upstream PR |
| :--- | :--- | :--- | :--- |
| **`Lilu.kext`** | Kernel patcher foundation | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| **`VirtualSMC.kext`** + `SMCProcessor`, `SMCBatteryManager`, `SMCLightSensor` | SMC emulation & sensors | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| **`SMCDellSensors.kext`** | Dell SMM fan & thermal sensors | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork (`aleramosdev/VirtualSMC`)](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| **`CPUFriend.kext`** + `CPUFriendDataProvider.kext` | XCPM power/frequency tuning | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Custom Dell 7410 data provider |
| **`WhateverGreen.kext`** | Intel UHD iGPU & display patching | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Upstream |
| **`CASyncFix.kext`** | Fixes Liquid Glass / WindowServer animation stutters on Intel iGPU (macOS 26.6–26.7.4) | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork (`aleramosdev/CASyncFix`)](https://github.com/aleramosdev/CASyncFix) |
| **`SharedCacheWire.kext`** | Wires dyld shared cache pages for smoother UI (**must be LAST in `Kernel -> Add`**) | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork (`aleramosdev/SharedCacheWire`)](https://github.com/aleramosdev/SharedCacheWire) |
| **`ForbiddenItlwm.kext`** | Native `IO80211Family` Intel AX201 Wi-Fi 6 + AWDL + P2P Miracast | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork (`aleramosdev/ForbiddenItlwm`)](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| **`BTLEAdvFixup.kext`** | Bluetooth LE Advertising / Continuity / AirDrop fix | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | Built from [aleramosdev/ForbiddenItlwm](https://github.com/aleramosdev/ForbiddenItlwm) |
| **`IntelBluetoothFirmware.kext`** + **`BlueToolFixup.kext`** | Intel AX201 Bluetooth firmware & macOS BT stack | [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) / [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Upstream |
| **`IOAudioHDA.kext`** | Native bootloader-level HD Audio (replaces AppleALC) | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork (`aleramosdev/IOAudioHDA`)](https://github.com/aleramosdev/IOAudioHDA) · [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8) |
| **`VoodooI2C.kext`** (`VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`) | Intel LPSS I2C controller & native multitouch engine | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork (`aleramosdev/VoodooI2C`)](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| **`VoodooI2CHID.kext`** | I2C-HID satellite for Precision Touchpad & Touchscreen | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork (`aleramosdev/VoodooI2CHID`)](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88) |
| **`VoodooPS2Controller.kext`** + `VoodooPS2Keyboard.kext` | Internal PS/2 keyboard driver | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork (`aleramosdev/VoodooPS2`)](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| **`RealtekCardReader.kext`** + `RealtekCardReaderFriend.kext` | Realtek RTS525A PCIe SD card reader | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork (`aleramosdev/RealtekCardReader`)](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| **`S0ixStandby.kext`** + **`DeepIdleInputWake.kext`** | Modern Standby (S0ix / XNU Deep Idle) + PS/2 & I2C wake | [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) | [Fork (`aleramosdev/S0ixStandby`)](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) |
| **`RestrictEvents.kext`**, **`FeatureUnlock.kext`**, **`HibernationFixup.kext`**, **`NVMeFix.kext`**, **`BrightnessKeys.kext`**, **`XHCI-unsupported.kext`** | Platform & power utilities | [Acidanthera](https://github.com/acidanthera) | Upstream |

---

## Key Custom Modifications & Engineering Highlights

### 1. Wi-Fi 6 (`ForbiddenItlwm`) & Bluetooth (`BTLEAdvFixup`)
- Built-in defaults (`BR` regulatory domain, 802.11ax HE, WPA3, AWDL, P2P) with zero `boot-args`.
- Full **AX201 Wi-Fi Direct (P2P / Miracast)** firmware engine ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)) with Safe Mode/Installer P2P disable, `ItlP2PService` lifecycle/retain fixes, `p2pTransitioning` guards, and STA teardown SysAssert fix.
- `BTLEAdvFixup`: `LiluAPI::AllowNormal`, atomic counters, `irkResolutionOn` reset on USB re-enumeration, and automatic `0x202d` retry.

### 2. Native HD Audio (`IOAudioHDA` — [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8))
- **MSI/IOC DMA interrupt mode** with lock-free seqlock + DPIB `dpibSeenNonZero` validation.
- **Hi-Res audio (44.1–192 kHz, 16/24-bit)** + 24-bit hotplug fix (`supports24Bit`).
- **Dell ALC295 Dual-ADC quirk**, HDMI wake pin re-show, EAPD anti-pop ordering + pin cache, and 500 ms jack debounce.
- Safe Mode / Installer skip + localized `pt-BR` names via `Info.plist`.

### 3. Touchpad & Touchscreen (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) & `VoodooI2CHID` [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88))
- Direct hardware APIC (`>0x2f`) without needing `-vi2c-force-apic`, `readI2C` `runAction` workloop safety, polling/APIC mutual exclusion, `sizeof(UInt16)` APIC read, `gpio_controller` retain, and `VoodooI2CNativeEngine` coordinate clamp + palm-vs-thumb + force-click cache fix.
- **ELAN900C Touchscreen (`TPL0`) fix:** pre-allocated input report buffer + zero-padding short HID input reports up to `wMaxInputLength - 2`, scanning all finger transducer slots, `runAction` in `interruptOccured`, S3 sleep/wake ordering + `_PS0`, and pure native touch (`should_have_interface = false`, `max_after_typing = 0`).

### 4. Keyboard (`VoodooPS2` — [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70))
- **Dell Latitude 7410 ABNT2 ISO profile:** `Use ISO layout keyboard = true`, maps `Insert` (`e052`) and `Menu` (`e05d`) to native Apple **`Fn` (`0x3f`)** while keeping `Alt Gr` intact for ABNT2 symbols.
- Native Apple `Fn` combos in kernel: `Fn+E` (Emoji & Symbols), `Fn+Backspace` (Forward Delete), `Fn+Arrows` (`Home`/`End`/`PageUp`/`PageDown`).
- 6 kernel fixes: `initKeyboard` timestamp, `kDP_SetDefaultsAndDisable` (`0xF5`), bounded i8042 polling timeout, `_cmdGate->runAction`, SysRq `LeftAlt`, and `setLEDs` null check.

### 5. Power Management, C-States, Graphics & Sleep
- **`RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)):** Fixed inverted L1SS/CLKREQ check (`&&` → `||`), unlocking PCIe L1.1/L1.2 and deep CPU package C-states (C8/C10), plus 64 KB DMA SG mask, ping-pong offset, sleep timer cancel, and `0xFFFFFFFF` IRQ filter.
- **`SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)):** Enabled `KernelVersion::Tahoe` + `LiluAPI::AllowNormal`, skipped redundant CPU SMM polling, 1000 ms interval (~75% fewer SMIs), and safe S3/shutdown synchronization.
- **`CASyncFix` + `SharedCacheWire`:** Eliminates Liquid Glass / WindowServer animation stutters on Intel UHD 630 under macOS Tahoe 26.6–26.7.4.
- **`S0ixStandby` + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml`:** Enables XNU Deep Idle (S0ix Modern Standby) using the Dell 7410's native `PEPD` (`INT33A1`/`PNP0D80`) device, with Safe Mode/Installer guards. To revert to classic ACPI S3 at any time, simply disable `SSDT-DEEPIDLE.aml`, `S0ixStandby.kext`, and `DeepIdleInputWake.kext` in `config.plist`.

---

## Enabled ACPI SSDTs (`EFI/OC/ACPI/`)

| SSDT | Purpose |
| :--- | :--- |
| `SSDT-PLUG.aml` | Native XCPM CPU power management (`plugin-type=1`) |
| `SSDT-EC-USBX.aml` | Embedded Controller & USB power properties |
| `SSDT-AWAC.aml` | System clock (`RTC0` / `AWAC`) compatibility |
| `SSDT-XOSI.aml` | `_OSI` Darwin → Windows compatibility for I2C/ACPI devices |
| `SSDT-GPI0.aml` + `SSDT-I2C.aml` | Intel LPSS I2C & GPIO controller enablement |
| `SSDT-PNLF.aml` | Internal display backlight control |
| `SSDT-SBUS-MCHC.aml` | SMBus & MCHC device injection |
| `SSDT-ALSD.aml` | Ambient Light Sensor (`ACPI0008`) |
| `SSDT-GPRW.aml` | Instant wake fix (`GPRW` / `UPRW`) |
| `SSDT-FixShutdown.aml` | Clean shutdown fix (prevents reboot on shutdown) |
| `SSDT-DMAC-XSPI.aml` | DMA Controller & SPI device alignment |
| `SSDT-XHUB.aml` | USB port mapping for Dell Latitude 7410 |
| `SSDT-DEEPIDLE.aml` | Enables XNU Deep Idle (`_SB.LPS0` + `_GPE.LXEN`, Darwin only) |

---

## Recommended BIOS Settings

- **Disable:** Secure Boot, Fast Boot, Intel SGX, TPM 2.0 Security (or keep disabled for macOS), Absolute/Computrace, Wake on LAN/USB (for clean sleep).
- **Enable:** UEFI Boot Mode, AHCI SATA Operation, Thunderbolt (with Security Level = No Security / User Authorization), Enable Integrated NIC, Enable Audio/Microphone/Camera.

---

## Installation Instructions

1. Download **`EFI.zip`** from the latest **[Release](../../releases)**.
2. Extract the `EFI` folder to your FAT32 EFI System Partition.
3. **Generate your own SMBIOS (`MacBookPro16,2`):**
   - All serial numbers (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) have been **sanitized** in the released `config.plist`.
   - Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate unique `MacBookPro16,2` values and paste them into `PlatformInfo -> Generic`.
4. Reboot and enjoy!

---

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, WhateverGreen, VoodooPS2, and utilities
- [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) for `ForbiddenItlwm` & `BTLEAdvFixup`
- [chris1111](https://github.com/chris1111/IOAudioHDA) for `IOAudioHDA`
- [VoodooI2C Team](https://github.com/VoodooI2C) for `VoodooI2C` & `VoodooI2CHID`
- [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) for `RealtekCardReader`
- [trungkiengrxer](https://github.com/trungkiengrxer) for `CASyncFix` & `SharedCacheWire`
- [labrouss](https://github.com/labrouss/S0ixStandby) & contributors for `S0ixStandby` & `DeepIdleInputWake`
