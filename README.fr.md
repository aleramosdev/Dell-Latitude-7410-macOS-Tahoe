<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Français</strong> ·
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
  <a href="../../releases"><img alt="Télécharger EFI" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **Téléchargez le dossier `EFI` prêt à l'emploi exclusivement depuis [GitHub Releases](../../releases).**
> La branche `main` ne contient volontairement que la **documentation multilingue** (aucun fichier superflu). Chaque archive Release contient **uniquement le dossier `EFI/` propre et anonymisé (`EFI/BOOT` + `EFI/OC`)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Sommaire

1. [Spécifications Matérielles et Identifiants](#1-spécifications-matérielles-et-identifiants)
2. [Matrice des Fonctionnalités](#2-matrice-des-fonctionnalités)
3. [Architecture de Démarrage et Ordre de Chargement](#3-architecture-de-démarrage-et-ordre-de-chargement)
4. [Philosophie Zero-Boot-Args et Sécurité OTA](#4-philosophie-zero-boot-args-et-sécurité-ota)
5. [Inventaire Complet des Kexts, Forks et Pull Requests Upstream](#5-inventaire-complet-des-kexts-forks-et-pull-requests-upstream)
6. [Journal Technique Détaillé (Par Sous-Système)](#6-journal-technique-détaillé-par-sous-système)
7. [Référence Complète des SSDTs ACPI](#7-référence-complète-des-ssdts-acpi)
8. [Modes de Veille : ACPI S3 Natif + S4 Safe Sleep](#8-modes-de-veille--acpi-s3-natif--s4-safe-sleep)
9. [Configuration Complète du BIOS Dell Latitude 7410](#9-configuration-complète-du-bios-dell-latitude-7410)
10. [Benchmarks Matériels Réels](#10-benchmarks-matériels-réels)
11. [Installation, GenSMBIOS et Vérification Post-Démarrage](#11-installation-gensmbios-et-vérification-post-démarrage)
12. [Dépannage (FAQ)](#12-dépannage-faq)
13. [Crédits](#13-crédits)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. Spécifications Matérielles et Identifiants

| Composant | Matériel Exact / Identifiant | Pilote / Méthode | Statut |
| :--- | :--- | :--- | :--- |
| **Modèle** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | Support Complet |
| **CPU** | Intel Core i7-10610U (4C/8T, vPro) | XCPM Natif (`SSDT-PLUG`) + `CPUFriend` | Turbo & C8/C10 |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal, QuickSync, Liquid Glass 60fps |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `ForbiddenItlwm 0.8.0` personnalisée (`IO80211Family`) | Wi-Fi 6 Natif, AWDL, AirDrop, Miracast P2P |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` | AirDrop, Handoff, Continuity, A2DP |
| **Audio** | Realtek ALC295 + Audio HDMI Intel (`HDEF`) | `IOAudioHDA 2.0.0+` personnalisée | MSI/IOC DMA, 192 kHz 24-bit, Dual-ADC, HDMI |
| **Pavé tactile** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | `VoodooI2C` + `VoodooI2CHID` personnalisées | Gestes Multi-Touch Natifs, Rejet Paume |
| **Écran tactile** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | `VoodooI2C` + `VoodooI2CHID` personnalisées | Tactile Direct Natif (Correctif Rapports Courts) |
| **Clavier** | Clavier Interne PS/2 (ABNT2 ISO) | `VoodooPS2Controller` + `VoodooPS2Keyboard` personnalisées | Layout ISO + Raccourcis Apple `Fn` (`0x3f`) |
| **Lecteur SD** | Realtek RTS525A PCIe SD Card Reader (`10EC:525A`) | `RealtekCardReader` personnalisée + `RealtekCardReaderFriend` | Pleine Vitesse + PCIe L1.1/L1.2 C-States |
| **Capteurs / Ventilateur** | Contrôleur Thermique Dell SMM | `SMCDellSensors 1.3.9` personnalisée + `VirtualSMC` | Faible SMI (~75 % moins de SMI) |
| **Veille / Réveil** | ACPI S3 Natif + S4 Safe Sleep (`HibernateMode = Auto`) | `SSDT-GPRW` + `HibernationFixup` (`PowerTimeoutKernelPanic = False`) | Réveil ~1.08s + S4 Safe Sleep |
| **VT-d / IOMMU** | Intel VT-d (2× DRHD : `0xFED90000` iGPU + `0xFED91000` PCIe) | `SSDT-DMAR.aml` (`136 o`, `RMRR #1` iGPU conservé) + `DisableIoMapperMapping = True` | `AppleVTD` Natif Actif (0 Fautes) |
| **macOS Testé** | **macOS Tahoe 26.7.5** (Build `25G450`) | Gardes `MinKernel=25.0.0` / `MaxKernel=25.99.99` | Stable au Quotidien |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. Matrice des Fonctionnalités

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

- ✅ **Metal, QuickSync & Liquid Glass 60fps** (`WhateverGreen` + `CASyncFix 0.9.0` + `SharedCacheWire 0.1.1`)
- ✅ **Wi-Fi 6 natif, AirDrop, Handoff, Continuity & Miracast P2P** (`ForbiddenItlwm 0.8.0-alpha.2` + `BTLEAdvFixup 0.9.15`)
- ✅ **Audio HD 192 kHz MSI/IOC, Dual-ADC ALC295, HDMI post-veille, anti-pop EAPD** (`IOAudioHDA 2.0.0+`)
- ✅ **Pavé tactile Precision Multi-Touch & Écran tactile direct `ELAN900C`** (`VoodooI2C` + `VoodooI2CHID`)
- ✅ **Clavier ISO + raccourcis Apple `Fn` (`Insert`/`Menu` → `0x3f`)** (`VoodooPS2`)
- ✅ **Lecteur SD RTS525A & C-States C8/C10** (`RealtekCardReader` L1SS/CLKREQ fix)
- ✅ **Intel VT-d natif (`AppleVTD` / IOMMU)** (`SSDT-DMAR.aml` `136 o` (`RMRR #1` iGPU) + `DisableIoMapper = False` + `DisableIoMapperMapping = True` + `IOAudioHDA` `AppleVTDDeviceMapper` [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13))
- ✅ **Veille ACPI S3 native + S4 Safe Sleep** (réveil ~1.08s + audio HDA restauré bit à bit [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9))
- ⚠️ **DRM Safari (Netflix / Apple TV+)** : limitation matérielle iGPU Intel dans Safari (fonctionne sous Chrome/Firefox via Widevine)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. Architecture de Démarrage et Ordre de Chargement

```mermaid
flowchart LR
    OC["OpenCore"] --> ACPI["15 SSDTs ACPI<br/>(DMAR, TB3, PLUG, EC-USBX, I2C, XHUB)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ SMCDellSensors Custom)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> SCW["[33] SharedCacheWire.kext<br/>(DOIT ÊTRE DERNIÈRE)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. Philosophie Zero-Boot-Args et Sécurité OTA

Les `boot-args` ont été réduits de 17 paramètres à seulement **2** :

```text
revpatch=sbvmm darkwake=0
```

Tous les plugins Lilu utilisent **`LiluAPI::AllowNormal`** et nos kexts IOKit vérifient `-x` (Mode sans échec) et `root-dmg` (Installateur macOS) pour garantir des mises à jour OTA sans incident.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. Inventaire Complet des Kexts, Forks et Pull Requests Upstream

| # | BundlePath | Kernel | Upstream | Fork & PR Upstream |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | Tous | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| `01–08` | `CPUFriend` + `VirtualSMC` (`SMCDellSensors` custom) | Tous | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `09–10` | `WhateverGreen.kext` + `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13–20` | `RestrictEvents`, `FeatureUnlock`, `HibernationFixup`, `NVMeFix`, `BrightnessKeys`, `XHCI-unsupported`, `IntelBluetoothFirmware`, `BlueToolFixup` | `21.0.0+` | [Acidanthera](https://github.com/acidanthera) / [OpenIntelWireless](https://github.com/OpenIntelWireless) | Upstream |
| `21–22` | `BTLEAdvFixup.kext` + `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23–24` | `RealtekCardReader.kext` + `RealtekCardReaderFriend.kext` | Tous | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `25–28` | `VoodooI2C.kext` (+ `Services`, `GPIO`, `Input`) | Tous | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | Tous | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | Tous | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | Tous | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1) (**DERNIÈRE**) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. Journal Technique Détaillé (Par Sous-Système)

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>

- **Wi-Fi 6 & Bluetooth (`ForbiddenItlwm` [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177), `BTLEAdvFixup`) :** Paramètres par défaut intégrés (`BR`, 802.11ax HE, WPA3, AWDL, P2P/Miracast AX201) sans `boot-args` ; correctifs de cycle de vie/retain/SysAssert ; compteurs atomiques et réessai `0x202d` dans `BTLEAdvFixup`.
- **Audio HD (`IOAudioHDA` [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)) :** Interruptions DMA MSI/IOC avec seqlock lock-free, 44.1–192 kHz 16/24-bit + correctif hotplug 24-bit, quirk Dual-ADC Dell ALC295, HDMI post-veille, anti-pop EAPD et debounce 500 ms.
- **Pavé & Écran tactiles (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604), `VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91)) :** APIC matériel direct (`>0x2f`) sans `-vi2c-force-apic` ; `readI2C`/`interruptOccured` via `runAction` ; remplissage à zéro des rapports HID courts jusqu'à `wMaxInputLength - 2` (corrige l'écran tactile ELAN900C `TPL0`) ; balayage de tous les slots tactiles ; correctifs S3/`_PS0`.
- **Clavier (`VoodooPS2` [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)) :** Profil ISO (`Insert`/`Menu` → Apple `Fn 0x3f`), combos `Fn+E`, `Fn+Backspace`, `Fn+Flèches`, et 6 correctifs noyau i8042/veille.
- **Énergie, Graphismes & VT-d :** Correctif L1SS/CLKREQ (`&&` → `||`) dans `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) débloquant C8/C10 ; −75 % de SMI dans `SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)) ; `CASyncFix` + `SharedCacheWire` ([PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1)) ; et **Intel VT-d natif (`AppleVTD`)** via `SSDT-DMAR.aml` (`136 o`, `RMRR #1` iGPU, `DisableIoMapper = False`, `DisableIoMapperMapping = True`).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. Référence Complète des SSDTs ACPI

`SSDT-DMAR` (`136 o`, `RMRR #1` iGPU pour `AppleVTD`), `SSDT-PLUG`, `SSDT-EC-USBX`, `SSDT-AWAC`, `SSDT-XOSI`, `SSDT-GPI0`, `SSDT-I2C`, `SSDT-PNLF`, `SSDT-SBUS-MCHC`, `SSDT-ALSD`, `SSDT-GPRW`, `SSDT-FixShutdown`, `SSDT-DMAC-XSPI` et `SSDT-XHUB`.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. Modes de Veille : ACPI S3 Natif + S4 Safe Sleep

Cette EFI utilise **ACPI S3 natif + S4 Safe Sleep** (`HibernateMode = Auto`, `HibernateSkipsPicker = True`, `PowerTimeoutKernelPanic = False`), vérifié avec un réveil en **~1.08 s** sur batterie.

```bash
sudo pmset -a hibernatemode 3 standby 1 autopoweroff 1 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Configuration Complète du BIOS Dell Latitude 7410

- **Activer :** UEFI, SATA AHCI, Thunderbolt (*No Security* / *User Authorization*), Audio/Caméra/SD, SpeedStep, C-States, TurboBoost, HyperThread, Virtualization/VT-d (**requis pour `AppleVTD`**).
- **Désactiver :** Secure Boot, Intel SGX, TPM 2.0, Absolute/Computrace, Wake on AC/LAN/Dock, **Block Sleep (S3 State) = Disabled**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. Benchmarks Matériels Réels

<p align="center"><img src="assets/benchmarks-dashboard.svg" alt="Benchmarks" width="100%" /></p>

> 📊 **CPU (`2 253 Mo/s` AES-256 / `1 493.6 M/s` stress 30s AVX/FMA, `0` alerte thermique) · RAM (`15.47 Go/s` 8T STREAM) · SSD (`2 045 Mo/s` R / `1 537 Mo/s` W / `52 118 IOPS` QD8) · GPU (`Metal 3` + QuickSync H.264/HEVC) · Wi-Fi (`401.8 Mbps` Down) · `AppleVTD` (`0` fautes) :** rapport complet dans **[`BENCHMARKS.md`](BENCHMARKS.md)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. Installation, GenSMBIOS et Vérification Post-Démarrage

1. Téléchargez **`Dell-Latitude-7410-EFI.zip`** depuis **[GitHub Releases](../../releases)** et copiez `EFI/` sur votre partition EFI (FAT32).
2. Générez votre propre SMBIOS **`MacBookPro16,2`** avec [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` ont été anonymisés).
3. Redémarrez, réinitialisez la NVRAM une fois et vérifiez :
```bash
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek"
ioreg -rc AppleVTD -d 1
nvram boot-args
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. Dépannage (FAQ)

- **Clavier AZERTY / ANSI :** Ajustez `Use ISO layout keyboard` dans `VoodooPS2Keyboard.kext/Contents/Info.plist` → `Platform Profile -> Default`.
- **iMessage / iCloud :** Assurez-vous d'avoir remplacé les identifiants anonymisés (`C02XXXXXXXXX`) par vos propres valeurs `GenSMBIOS`.
- **Mises à jour OTA :** Vérifiez que `RestrictEvents.kext` est activée et que `revpatch=sbvmm` figure dans `boot-args`.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 13. Crédits

[Acidanthera](https://github.com/acidanthera) · [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) · [chris1111](https://github.com/chris1111/IOAudioHDA) · [VoodooI2C Team](https://github.com/VoodooI2C) · [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) · [trungkiengrxer](https://github.com/trungkiengrxer) · [OpenIntelWireless](https://github.com/OpenIntelWireless)
