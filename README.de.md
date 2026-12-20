# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Laden Sie den fertigen `EFI`-Ordner ausschließlich über [GitHub Releases](../../releases) herunter.**
> Der `main`-Branch enthält bewusst nur mehrsprachige Dokumentation (keine unnötigen Dateien). Das Release-Archiv enthält **ausschließlich den bereinigten `EFI/`-Ordner**.

---

## Hardware-Spezifikationen

| Komponente | Modell / Details | Status |
| :--- | :--- | :--- |
| **Notebook** | Dell Latitude 7410 (Comet Lake-U) | Vollständig unterstützt |
| **CPU** | Intel Core i7-10610U (4C/8T) | Natives XCPM + `CPUFriend` |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **WLAN** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | Natives `IO80211Family` (`ForbiddenItlwm` + AWDL + Miracast P2P) |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | Funktioniert + Continuity/AirDrop (`BTLEAdvFixup`) |
| **Audio** | Realtek ALC295 + Intel HDMI Audio | Natives `IOAudioHDA` (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | Native Multi-Touch-Gesten (`VoodooI2C` APIC-Modus) |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`) | Natives Direct Touch (`VoodooI2CHID`) |
| **Tastatur** | Interne PS/2-Tastatur (ABNT2 ISO) | Nativ + Apple `Fn` (`0x3f`) Kombinationen (`VoodooPS2`) |
| **Kartenleser** | Realtek RTS525A PCIe SD Card Reader | Funktioniert + PCIe L1.1/L1.2 C-State-Fix (`RealtekCardReader`) |
| **Sensoren / Lüfter** | Dell SMM Thermal- & Lüftersteuerung | Funktioniert + reduzierte SMIs (`SMCDellSensors`) |
| **Ruhezustand** | Natives ACPI S3 & Experimentelles S0ix (Deep Idle) | Funktioniert (`S0ixStandby` + `DeepIdleInputWake`) |
| **Getestetes macOS** | **macOS Tahoe 26.7.3** (Build `25G342`) | Stabil |
| **SMBIOS** | `MacBookPro16,2` | Im Release bereinigt (bitte neu generieren!) |

---

## Minimale `boot-args`-Architektur

```text
revpatch=sbvmm darkwake=0
```

Fast alle Kext-Optionen wurden direkt in unsere angepassten Builds integriert, inklusive Schutz für **Abgesicherten Modus (`-x`)** und **macOS Installer (`root-dmg`)** (`LiluAPI::AllowNormal`).

---

## Verwendete Kexts, Forks & Upstream-Pull-Requests

- **WLAN & Bluetooth:** [`ForbiddenItlwm`](https://github.com/aleramosdev/ForbiddenItlwm) ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)), `BTLEAdvFixup`, [`IntelBluetoothFirmware`](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [`BlueToolFixup`](https://github.com/acidanthera/BrcmPatchRAM)
- **HD-Audio:** [`IOAudioHDA`](https://github.com/aleramosdev/IOAudioHDA) ([PR #8](https://github.com/chris1111/IOAudioHDA/pull/8)) — MSI/IOC DMA, 192 kHz 24-Bit, Dual-ADC ALC295, HDMI nach Wake, Anti-Pop EAPD
- **Touchpad & Touchscreen:** [`VoodooI2C`](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) ([PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604)) + [`VoodooI2CHID`](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) ([PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88)) — direktes Hardware-APIC ohne `-vi2c-force-apic`, Short-HID-Report-Fix für ELAN900C (`TPL0`), `runAction`, S3-Fixes
- **Tastatur:** [`VoodooPS2`](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) ([PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)) — ABNT2-ISO-Profil (`Insert`/`Menu` → Apple `Fn 0x3f`), `Fn+E`, `Fn+Backspace`, `Fn+Pfeiltasten`, 6 Kernel-Fixes
- **Grafik (macOS Tahoe):** [`CASyncFix`](https://github.com/aleramosdev/CASyncFix) + [`SharedCacheWire`](https://github.com/aleramosdev/SharedCacheWire) (als letzter Eintrag in `Kernel -> Add`) + [`WhateverGreen`](https://github.com/acidanthera/WhateverGreen)
- **Energie & Ruhezustand:** [`RealtekCardReader`](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67), aktiviert PCIe L1.1/L1.2 & C8/C10), [`SMCDellSensors`](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86), ~75 % weniger SMIs), [`S0ixStandby`](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml` (jederzeit durch Deaktivieren in `config.plist` auf klassisches S3 zurückstellbar)
- **Acidanthera-Basis:** `Lilu`, `VirtualSMC`, `CPUFriend`, `RestrictEvents`, `FeatureUnlock`, `HibernationFixup`, `NVMeFix`, `BrightnessKeys`, `XHCI-unsupported`

---

## Installation

1. Laden Sie **`EFI.zip`** aus dem neuesten **[Release](../../releases)** herunter.
2. Kopieren Sie den Ordner `EFI/` auf Ihre FAT32-EFI-Partition.
3. Generieren Sie Ihr eigenes **`MacBookPro16,2`**-SMBIOS mit [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` wurden entfernt) unter `PlatformInfo -> Generic`.
4. Neustarten und fertig!
