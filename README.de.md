<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Tahoe%2026.7.4%20(25G429)-007AFF?style=for-the-badge&logo=apple&logoColor=white" />
  <img alt="OpenCore" src="https://img.shields.io/badge/Bootloader-OpenCore-1D1D1F?style=for-the-badge" />
  <img alt="CPU" src="https://img.shields.io/badge/CPU-Intel%20i7--10610U%20(Comet%20Lake--U)-0071C5?style=for-the-badge&logo=intel&logoColor=white" />
  <img alt="SMBIOS" src="https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-34C759?style=for-the-badge" />
    <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/aleramosdev/Dell-Latitude-7410-macOS-Tahoe?style=for-the-badge&color=30D158&logo=github" /></a>
  <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/total?style=for-the-badge&color=BF5AF2" /></a>
  <img alt="Upstream PRs" src="https://img.shields.io/badge/Upstream%20PRs-8%20Submitted-FF9F0A?style=for-the-badge&logo=git&logoColor=white" />
  <a href="../../releases"><img alt="EFI herunterladen" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **Laden Sie den fertigen `EFI`-Ordner ausschließlich über [GitHub Releases](../../releases) herunter.**
> Der `main`-Branch enthält bewusst **nur mehrsprachige Dokumentation** (keine unnötigen Dateien). Jedes Release-Archiv enthält **ausschließlich den bereinigten `EFI/`-Ordner (`EFI/BOOT` + `EFI/OC`)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Inhaltsverzeichnis

1. [Hardware-Spezifikationen & Kennungen](#1-hardware-spezifikationen--kennungen)
2. [Funktionsübersicht](#2-funktionsübersicht)
3. [Boot-Architektur & Ladereihenfolge](#3-boot-architektur--ladereihenfolge)
4. [Zero-Boot-Args-Prinzip & OTA-Update-Sicherheit](#4-zero-boot-args-prinzip--ota-update-sicherheit)
5. [Vollständige Kext-Liste, Forks & Upstream-Pull-Requests](#5-vollständige-kext-liste-forks--upstream-pull-requests)
6. [Technisches Changelog im Detail (Pro Subsystem)](#6-technisches-changelog-im-detail-pro-subsystem)
7. [Vollständige ACPI-SSDT-Referenz](#7-vollständige-acpi-ssdt-referenz)
8. [Ruhezustand: Natives ACPI S3 vs. Experimentelles S0ix (Modern Standby)](#8-ruhezustand-natives-acpi-s3-vs-experimentelles-s0ix-modern-standby)
9. [Vollständige BIOS-Einstellungen für Dell Latitude 7410](#9-vollständige-bios-einstellungen-für-dell-latitude-7410)
10. [Installation, GenSMBIOS & Prüfkommandos nach dem Start](#10-installation-gensmbios--prüfkommandos-nach-dem-start)
11. [Fehlerbehebung (FAQ)](#11-fehlerbehebung-faq)
12. [Danksagung](#12-danksagung)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. Hardware-Spezifikationen & Kennungen

| Komponente | Genaue Hardware / Kennung | Treiber / Methode | Status |
| :--- | :--- | :--- | :--- |
| **Modell** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | Vollständig unterstützt |
| **CPU** | Intel Core i7-10610U (4C/8T, vPro) | Natives XCPM (`SSDT-PLUG`) + `CPUFriend` | Voller Turbo & C8/C10 |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal, QuickSync, Liquid Glass 60fps |
| **WLAN** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | Eigene `ForbiddenItlwm 0.8.0` (`IO80211Family`) | Natives Wi-Fi 6, AWDL, AirDrop, Miracast P2P |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` | AirDrop, Handoff, Continuity, A2DP |
| **Audio** | Realtek ALC295 + Intel HDMI Audio (`HDEF`) | Eigene `IOAudioHDA 2.0.0+` | MSI/IOC DMA, 192 kHz 24-Bit, Dual-ADC, HDMI |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | Eigene `VoodooI2C` + `VoodooI2CHID` | Native Multi-Touch-Gesten, Handballenerkennung |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | Eigene `VoodooI2C` + `VoodooI2CHID` | Natives Direct Touch (Short-Report-Fix) |
| **Tastatur** | Interne PS/2-Tastatur (ABNT2 ISO) | Eigene `VoodooPS2Controller` + `VoodooPS2Keyboard` | ISO-Layout + Apple `Fn` (`0x3f`) Kombinationen |
| **Kartenleser** | Realtek RTS525A PCIe SD Card Reader (`10EC:525A`) | Eigene `RealtekCardReader` + `RealtekCardReaderFriend` | Volle Leistung + PCIe L1.1/L1.2 C-States |
| **Sensoren / Lüfter** | Dell SMM Thermal- & Lüftersteuerung | Eigene `SMCDellSensors 1.3.9` + `VirtualSMC` | Low-SMI-Polling (~75 % weniger SMIs) |
| **Ruhezustand / Wake** | ACPI S3 & `PEPD` (`INT33A1` / `PNP0D80`, `_STA=15`) | Natives S3 + `S0ixStandby` + `DeepIdleInputWake` | S3 & Experimentelles S0ix Deep Idle |
| **Getestetes macOS** | **macOS Tahoe 26.7.4** (Build `25G429`) | `MinKernel=25.0.0` / `MaxKernel=25.99.99` | Alltagsstabil |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. Funktionsübersicht

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

- ✅ **Metal, QuickSync & Liquid Glass 60fps** (`WhateverGreen` + `CASyncFix 0.9.0` + `SharedCacheWire 0.1.1`)
- ✅ **Natives Wi-Fi 6, AirDrop, Handoff, Continuity & Miracast P2P** (`ForbiddenItlwm 0.8.0` + `BTLEAdvFixup 0.9.14`)
- ✅ **192 kHz MSI/IOC HD-Audio, Dual-ADC ALC295, HDMI nach Wake, Anti-Pop EAPD** (`IOAudioHDA 2.0.0+`)
- ✅ **Precision Touchpad & ELAN900C Touchscreen** (`VoodooI2C` + `VoodooI2CHID`)
- ✅ **ISO-Tastatur + Apple `Fn`-Kombinationen (`Insert`/`Menu` → `0x3f`)** (`VoodooPS2`)
- ✅ **SD-Kartenleser & tiefe CPU-C-States (C8/C10)** (`RealtekCardReader` L1SS/CLKREQ-Fix)
- ✅ **Natives ACPI S3 & Experimentelles S0ix Deep Idle** (`S0ixStandby` + `DeepIdleInputWake`, 100 % reversibel)
- ⚠️ **Safari DRM (Netflix / Apple TV+):** Intel-iGPU-Einschränkung in Safari (funktioniert in Chrome/Firefox über Widevine)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. Boot-Architektur & Ladereihenfolge

```mermaid
flowchart LR
    OC["OpenCore"] --> ACPI["14 ACPI-SSDTs<br/>(PLUG, EC-USBX, I2C, XHUB, DEEPIDLE)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ Custom SMCDellSensors)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> S0IX["[33-34] S0ixStandby<br/>+ DeepIdleInputWake"]
    S0IX --> SCW["[35] SharedCacheWire.kext<br/>(MUSS LETZTE SEIN)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. Zero-Boot-Args-Prinzip & OTA-Update-Sicherheit

Von ehemals 17 `boot-args` bleiben nur noch **2**:

```text
revpatch=sbvmm darkwake=0
```

Alle Lilu-Plugins nutzen **`LiluAPI::AllowNormal`**, und alle eigenen IOKit-Kexts prüfen explizit `-x` (Abgesicherter Modus) und `root-dmg` (macOS-Installer), damit OTA-Updates stets problemlos durchlaufen.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. Vollständige Kext-Liste, Forks & Upstream-Pull-Requests

| # | BundlePath | Kernel | Upstream | Fork & Upstream-PR |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | Alle | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| `01–08` | `CPUFriend` + `VirtualSMC` (`SMCDellSensors` custom) | Alle | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `09–10` | `WhateverGreen.kext` + `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13–20` | `RestrictEvents`, `FeatureUnlock`, `HibernationFixup`, `NVMeFix`, `BrightnessKeys`, `XHCI-unsupported`, `IntelBluetoothFirmware`, `BlueToolFixup` | `21.0.0+` | [Acidanthera](https://github.com/acidanthera) / [OpenIntelWireless](https://github.com/OpenIntelWireless) | Upstream |
| `21–22` | `BTLEAdvFixup.kext` + `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23–24` | `RealtekCardReader.kext` + `RealtekCardReaderFriend.kext` | Alle | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `25–28` | `VoodooI2C.kext` (+ `Services`, `GPIO`, `Input`) | Alle | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | Alle | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | Alle | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | Alle | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33–34` | `S0ixStandby.kext` + `DeepIdleInputWake.kext` | `20.0.0–25.99.99` | [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) | [Fork](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) |
| `35` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1) (**LETZTE**) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. Technisches Changelog im Detail (Pro Subsystem)

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>

- **WLAN & Bluetooth (`ForbiddenItlwm` [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177), `BTLEAdvFixup`):** Integrierte Standardwerte ohne `boot-args`, AX201 Wi-Fi Direct (P2P/Miracast)-Engine, Lifecycle/Retain/SysAssert-Fixes, atomare Zähler & `0x202d`-Retry.
- **HD-Audio (`IOAudioHDA` [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)):** MSI/IOC-DMA-Interrupts mit Lock-Free-Seqlock, 44.1–192 kHz 16/24-Bit + 24-Bit-Hotplug-Fix, Dell ALC295 Dual-ADC-Quirk, HDMI nach Wake, Anti-Pop-EAPD und 500 ms Debounce.
- **Touchpad & Touchscreen (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604), `VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91)):** Direktes Hardware-APIC (`>0x2f`) ohne `-vi2c-force-apic`; `runAction` für `readI2C`/`interruptOccured`; Zero-Padding kurzer HID-Reports bis `wMaxInputLength - 2` (behebt ELAN900C `TPL0`); vollständiges Slot-Scanning; S3/`_PS0`-Fixes.
- **Tastatur (`VoodooPS2` [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)):** ISO-Profil (`Insert`/`Menu` → Apple `Fn 0x3f`), `Fn+E`/`Fn+Backspace`/`Fn+Pfeiltasten`, plus 6 i8042/Sleep-Kernel-Fixes.
- **Energie, Grafik & Ruhezustand:** L1SS/CLKREQ-Fix (`&&` → `||`) in `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) für C8/C10; ~75 % weniger SMIs in `SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)); `CASyncFix` + `SharedCacheWire`; `S0ixStandby` + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml` für `PEPD` (`PNP0D80`).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. Vollständige ACPI-SSDT-Referenz

`SSDT-PLUG`, `SSDT-EC-USBX`, `SSDT-AWAC`, `SSDT-XOSI`, `SSDT-GPI0`, `SSDT-I2C`, `SSDT-PNLF`, `SSDT-SBUS-MCHC`, `SSDT-ALSD`, `SSDT-GPRW`, `SSDT-FixShutdown`, `SSDT-DMAC-XSPI`, `SSDT-XHUB` und `SSDT-DEEPIDLE`.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. Ruhezustand: Natives ACPI S3 vs. Experimentelles S0ix (Modern Standby)

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

Zur sofortigen Rückkehr zum klassischen **ACPI S3** deaktivieren Sie in `config.plist` einfach `SSDT-DEEPIDLE.aml`, `S0ixStandby.kext` und `DeepIdleInputWake.kext`.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Vollständige BIOS-Einstellungen für Dell Latitude 7410

- **Aktivieren:** UEFI, SATA AHCI, Thunderbolt (*No Security* / *User Authorization*), Audio/Kamera/SD, SpeedStep, C-States, TurboBoost, HyperThread, Virtualization/VT-d.
- **Deaktivieren:** Secure Boot, Intel SGX, TPM 2.0, Absolute/Computrace, Wake on AC/LAN/Dock, **Block Sleep (S3 State) = Disabled**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. Installation, GenSMBIOS & Prüfkommandos nach dem Start

1. Laden Sie **`Dell-Latitude-7410-EFI.zip`** aus **[GitHub Releases](../../releases)** herunter und kopieren Sie `EFI/` auf Ihre FAT32-EFI-Partition.
2. Erzeugen Sie ein eigenes **`MacBookPro16,2`**-SMBIOS mit [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` wurden bereinigt).
3. Neustarten, NVRAM einmal zurücksetzen und prüfen:
```bash
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek|S0ix|DeepIdle"
nvram boot-args
ioreg -rd1 -c IOPMrootDomain | grep -E "IOSleepSupported|IOPMDeepIdleSupported"
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. Fehlerbehebung (FAQ)

- **QWERTZ / ANSI-Tastatur:** `Use ISO layout keyboard` in `VoodooPS2Keyboard.kext/Contents/Info.plist` → `Platform Profile -> Default` nach Bedarf anpassen.
- **iMessage / iCloud:** Stellen Sie sicher, dass die Platzhalter-Seriennummer (`C02XXXXXXXXX`) durch eigene `GenSMBIOS`-Werte ersetzt wurde.
- **Zurück zu S3:** `SSDT-DEEPIDLE.aml`, `S0ixStandby.kext` und `DeepIdleInputWake.kext` in `config.plist` deaktivieren.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. Danksagung

[Acidanthera](https://github.com/acidanthera) · [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) · [chris1111](https://github.com/chris1111/IOAudioHDA) · [VoodooI2C Team](https://github.com/VoodooI2C) · [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) · [trungkiengrxer](https://github.com/trungkiengrxer) · [labrouss](https://github.com/labrouss/S0ixStandby) · [OpenIntelWireless](https://github.com/OpenIntelWireless)

> [!TIP]
> **Neu in v1.0.2:** Natives **Intel VT-d (`AppleVTD` / IOMMU)** aktiviert über `SSDT-DMAR.aml` (`104 B`, ohne RMRR, beide DRHDs `0xFED90000`/`0xFED91000` erhalten, `DisableIoMapper = False`), **`AppleVTDDeviceMapper`**-Unterstützung in `IOAudioHDA` ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)) sowie `ICISBusy`-Recovery + Power-Well-2-Guard ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)) für fehlerfreies Audio nach S3/S4 Safe Sleep.

## Echte Hardware-Benchmarks

<p align="center"><img src="assets/benchmarks-dashboard.svg" alt="Benchmarks" width="100%" /></p>

> 📊 **CPU (`2.253 MB/s` AES-256 / `4.09×` 8T) · RAM (`10.35 GB/s` STREAM) · SSD (`2.045 MB/s` R / `1.537 MB/s` W) · GPU (`Metal 3` + QuickSync H.264/HEVC) · Wi-Fi (`401.8 Mbps` Down) · `AppleVTD` (`0` Faults):** vollständiger Bericht in **[`BENCHMARKS.md`](BENCHMARKS.md)**.
