# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Téléchargez le dossier `EFI` prêt à l'emploi exclusivement depuis [GitHub Releases](../../releases).**
> La branche `main` ne contient volontairement que la documentation multilingue (aucun fichier superflu). L'archive Release contient **uniquement le dossier `EFI/` propre et anonymisé**.

---

## Spécifications Matérielles

| Composant | Modèle / Détails | Statut |
| :--- | :--- | :--- |
| **Ordinateur** | Dell Latitude 7410 (Comet Lake-U) | Entièrement supporté |
| **CPU** | Intel Core i7-10610U (4C/8T) | XCPM Natif + `CPUFriend` |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `IO80211Family` natif (`ForbiddenItlwm` + AWDL + Miracast P2P) |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | Fonctionnel + Continuity/AirDrop (`BTLEAdvFixup`) |
| **Audio** | Realtek ALC295 + Audio HDMI Intel | `IOAudioHDA` natif (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **Pavé tactile** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | Gestes Multi-Touch natifs (`VoodooI2C` mode APIC) |
| **Écran tactile** | ELAN900C I2C-HID Touchscreen (`TPL0`) | Tactile direct natif (`VoodooI2CHID`) |
| **Clavier** | Clavier interne PS/2 (ABNT2 ISO) | Natif + raccourcis Apple `Fn` (`0x3f`) (`VoodooPS2`) |
| **Lecteur SD** | Realtek RTS525A PCIe SD Card Reader | Fonctionnel + correctif PCIe L1.1/L1.2 (`RealtekCardReader`) |
| **Capteurs / Ventilateur** | Contrôleur thermique Dell SMM | Fonctionnel + faible SMI (`SMCDellSensors`) |
| **Veille** | ACPI S3 natif & S0ix expérimental (Deep Idle) | Fonctionnel (`S0ixStandby` + `DeepIdleInputWake`) |
| **macOS testé** | **macOS Tahoe 26.7.3** (Build `25G342`) | Stable |
| **SMBIOS** | `MacBookPro16,2` | Anonymisé dans la Release (régénérez le vôtre !) |

---

## Architecture `boot-args` Minimale

```text
revpatch=sbvmm darkwake=0
```

La quasi-totalité des options a été intégrée directement dans nos builds personnalisés, avec protection **Mode sans échec (`-x`)** et **Installateur macOS (`root-dmg`)** (`LiluAPI::AllowNormal`).

---

## Kexts Utilisées, Forks et Pull Requests Upstream

- **Wi-Fi & Bluetooth :** [`ForbiddenItlwm`](https://github.com/aleramosdev/ForbiddenItlwm) ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)), `BTLEAdvFixup`, [`IntelBluetoothFirmware`](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [`BlueToolFixup`](https://github.com/acidanthera/BrcmPatchRAM)
- **Audio HD :** [`IOAudioHDA`](https://github.com/aleramosdev/IOAudioHDA) ([PR #8](https://github.com/chris1111/IOAudioHDA/pull/8)) — MSI/IOC DMA, 192 kHz 24-bit, Dual-ADC ALC295, HDMI post-veille, anti-pop EAPD
- **Pavé & Écran tactiles :** [`VoodooI2C`](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) ([PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604)) + [`VoodooI2CHID`](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) ([PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88)) — APIC natif sans `-vi2c-force-apic`, correctif de rapports HID courts pour ELAN900C (`TPL0`), `runAction`, correctifs S3
- **Clavier :** [`VoodooPS2`](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) ([PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)) — profil ABNT2 ISO (`Insert`/`Menu` → Apple `Fn 0x3f`), combos `Fn+E`, `Fn+Backspace`, `Fn+Flèches`, 6 correctifs noyau
- **Graphismes (macOS Tahoe) :** [`CASyncFix`](https://github.com/aleramosdev/CASyncFix) + [`SharedCacheWire`](https://github.com/aleramosdev/SharedCacheWire) (en dernière position de `Kernel -> Add`) + [`WhateverGreen`](https://github.com/acidanthera/WhateverGreen)
- **Gestion d'énergie & Veille :** [`RealtekCardReader`](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67), débloque PCIe L1.1/L1.2 & C8/C10), [`SMCDellSensors`](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86), −75 % de SMI), [`S0ixStandby`](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml` (réversible en S3 classique en les désactivant dans `config.plist`)
- **Base Acidanthera :** `Lilu`, `VirtualSMC`, `CPUFriend`, `RestrictEvents`, `FeatureUnlock`, `HibernationFixup`, `NVMeFix`, `BrightnessKeys`, `XHCI-unsupported`

---

## Installation

1. Téléchargez **`EFI.zip`** depuis la dernière **[Release](../../releases)**.
2. Extrayez `EFI/` sur votre partition EFI (FAT32).
3. Générez votre propre SMBIOS **`MacBookPro16,2`** avec [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` ont été effacés) dans `PlatformInfo -> Generic`.
4. Redémarrez !
