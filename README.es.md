<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Español</strong> ·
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
  <a href="../../releases"><img alt="Descargar EFI" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **Descarga la carpeta `EFI` lista para usar exclusivamente desde [GitHub Releases](../../releases).**
> La rama `main` contiene intencionalmente **solo documentación multilingüe** (sin archivos innecesarios). Cada Release incluye **únicamente la carpeta `EFI/` limpia y sanitizada (`EFI/BOOT` + `EFI/OC`)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Tabla de Contenidos

1. [Especificaciones de Hardware e Identificadores](#1-especificaciones-de-hardware-e-identificadores)
2. [Matriz de Funciones (Qué Funciona)](#2-matriz-de-funciones-qué-funciona)
3. [Arquitectura de Arranque y Orden de Carga](#3-arquitectura-de-arranque-y-orden-de-carga)
4. [Filosofía Zero-Boot-Args y Seguridad en Actualizaciones OTA](#4-filosofía-zero-boot-args-y-seguridad-en-actualizaciones-ota)
5. [Inventario Completo de Kexts, Forks y Pull Requests Upstream](#5-inventario-completo-de-kexts-forks-y-pull-requests-upstream)
6. [Registro Técnico Detallado (Por Subsistema)](#6-registro-técnico-detallado-por-subsistema)
7. [Referencia Completa de SSDTs ACPI](#7-referencia-completa-de-ssdts-acpi)
8. [Modos de Suspensión: ACPI S3 Nativo + S4 Safe Sleep](#8-modos-de-suspensión-acpi-s3-nativo--s4-safe-sleep)
9. [Configuración Completa de la BIOS del Dell Latitude 7410](#9-configuración-completa-de-la-bios-del-dell-latitude-7410)
10. [Benchmarks Reales de Hardware](#10-benchmarks-reales-de-hardware)
11. [Instalación, GenSMBIOS y Comandos de Verificación](#11-instalación-gensmbios-y-comandos-de-verificación)
12. [Solución de Problemas (FAQ)](#12-solución-de-problemas-faq)
13. [Créditos](#13-créditos)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. Especificaciones de Hardware e Identificadores

| Componente | Hardware Exacto / Identificador | Driver / Método | Estado |
| :--- | :--- | :--- | :--- |
| **Modelo** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | Soporte Completo |
| **CPU** | Intel Core i7-10610U (4C/8T, vPro, Comet Lake-U) | XCPM Nativo (`SSDT-PLUG`) + `CPUFriend` | Turbo Completo y C8/C10 |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal, QuickSync, Liquid Glass 60fps |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `ForbiddenItlwm 0.8.0` personalizada (`IO80211Family`) | Wi-Fi 6 Nativo, AWDL, AirDrop, Miracast P2P |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` | AirDrop, Handoff, Continuity, A2DP |
| **Audio** | Realtek ALC295 + Audio HDMI Intel (`HDEF`) | `IOAudioHDA 2.0.0+` personalizada | MSI/IOC DMA, 192 kHz 24-bit, Dual-ADC, HDMI |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | `VoodooI2C` + `VoodooI2CHID` personalizadas | Gestos Multi-Touch Nativos, Rechazo de Palma |
| **Pantalla Táctil** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | `VoodooI2C` + `VoodooI2CHID` personalizadas | Toque Directo Nativo (Fix Reportes Cortos) |
| **Teclado** | Teclado Interno PS/2 (ABNT2 ISO) | `VoodooPS2Controller` + `VoodooPS2Keyboard` personalizadas | Layout ISO + Combos Apple `Fn` (`0x3f`) |
| **Lector SD** | Realtek RTS525A PCIe SD Card Reader (`10EC:525A`) | `RealtekCardReader` personalizada + `RealtekCardReaderFriend` | Velocidad Completa + PCIe L1.1/L1.2 C-States |
| **Sensores / Ventilador** | Controlador Térmico Dell SMM | `SMCDellSensors 1.3.9` personalizada + `VirtualSMC` | Bajo SMI (~75% menos SMIs) |
| **Luz Ambiental** | Sensor de Luz Ambiental ACPI (`ALSD` / `ACPI0008`) | `SSDT-ALSD` + `SMCLightSensor` | Funcionando |
| **Suspensión / Wake** | ACPI S3 Nativo + S4 Safe Sleep (`HibernateMode = Auto`) | `SSDT-GPRW` + `HibernationFixup` (`PowerTimeoutKernelPanic = False`) | Wake ~1.08s + S4 Safe Sleep |
| **VT-d / IOMMU** | Intel VT-d (2× DRHD: `0xFED90000` iGPU + `0xFED91000` PCIe) | `SSDT-DMAR.aml` (`136 B`, conserva `RMRR #1` iGPU) + `DisableIoMapperMapping = True` | `AppleVTD` Nativo Activo (0 Fallos) |
| **macOS Probado** | **macOS Tahoe 26.7.5** (Build `25G450`) | Guardas `MinKernel=25.0.0` / `MaxKernel=25.99.99` | Estable para Uso Diario |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. Matriz de Funciones (Qué Funciona)

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

| Función | Estado | Detalles |
| :--- | :---: | :--- |
| **Aceleración Metal y QuickSync** | ✅ | Codificación/decodificación H.264/HEVC por hardware Intel UHD 630 (`0x3E9B`) |
| **Liquid Glass / WindowServer 60fps** | ✅ | Corregido con `CASyncFix 0.9.1` + `SharedCacheWire 0.1.1` en macOS 26.6–26.7.5 |
| **Wi-Fi 6 (802.11ax, WPA3, 5 GHz)** | ✅ | Menú Wi-Fi nativo de macOS (`IO80211Family`), sin HeliPort |
| **AirDrop, Handoff y Continuity** | ✅ | AirDrop bidireccional + Portapapeles Universal vía AWDL + `BTLEAdvFixup` |
| **Wi-Fi Direct (P2P / Miracast)** | ✅ | Motor P2P nativo en firmware AX201 ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)) |
| **Altavoces, Micrófono, Jack P2 y HDMI** | ✅ | `IOAudioHDA` MSI/IOC, Dual-ADC ALC295, 44.1–192 kHz, anti-pop EAPD, debounce 500 ms |
| **Precision Touchpad Multi-Touch** | ✅ | Gestos de 1–4 dedos, Force Click, rechazo palma/pulgar, modo APIC |
| **Pantalla Táctil Directa (`ELAN900C`)** | ✅ | Relleno con ceros para reportes HID cortos + escaneo de todos los slots táctiles |
| **Atajos Apple `Fn` (Emojis, Delete, etc.)** | ✅ | `Insert` (`e052`) y `Menu` (`e05d`) → Apple `Fn (0x3f)` preservando `Alt Gr` |
| **Lector SD y Estados C Profundos (C8/C10)** | ✅ | Fix L1SS/CLKREQ en `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) |
| **Intel VT-d Nativo (`AppleVTD` / IOMMU)** | ✅ | `SSDT-DMAR.aml` (`136 B`, conserva `RMRR #1` 72 MB iGPU, `Flags=0x01`) + `DisableIoMapper = False` + `DisableIoMapperMapping = True` + `IOAudioHDA` `AppleVTDDeviceMapper` ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)) |
| **Suspensión / Despertar (S3 + S4 Safe Sleep)** | ✅ | Wake S3 en ~1.08s + S4 Safe Sleep + audio HDA restaurado bit a bit ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)) |
| **Actualizaciones OTA de macOS** | ✅ | `revpatch=sbvmm` + guardas de Modo Seguro (`-x`) e Instalador (`root-dmg`) |
| **DRM (Netflix / Apple TV+ en Safari)** | ⚠️ | Limitación de iGPU Intel en Safari (funciona en Chrome/Firefox vía Widevine) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. Arquitectura de Arranque y Orden de Carga

```mermaid
flowchart LR
    OC["OpenCore"] --> ACPI["15 SSDTs ACPI<br/>(DMAR, TB3, PLUG, EC-USBX, I2C, XHUB)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ SMCDellSensors Custom)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> SCW["[33] SharedCacheWire.kext<br/>(DEBE IR ÚLTIMA)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. Filosofía Zero-Boot-Args y Seguridad en Actualizaciones OTA

Reducimos `boot-args` de 17 banderas a solo **2**:

```text
revpatch=sbvmm darkwake=0
```

Todos los plugins Lilu usan **`LiluAPI::AllowNormal`** y las kexts IOKit personalizadas verifican `-x` (Modo Seguro) y `root-dmg` (Instalador), garantizando actualizaciones OTA sin errores ni kernel panics.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. Inventário Completo de Kexts, Forks y Pull Requests Upstream

| # | BundlePath | Rango Kernel | Upstream | Fork Personalizado y PR |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | Todos | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| `01–02` | `CPUFriend.kext` + `CPUFriendDataProvider.kext` | Todos | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Vectores XCPM Dell 7410 |
| `03–08` | `VirtualSMC` + `SMCProcessor`, `SMCBatteryManager`, `SMCDellSensors`, `SMCLightSensor` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | `SMCDellSensors`: [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `09` | `WhateverGreen.kext` | Todos | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Upstream |
| `10` | `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13–18` | `RestrictEvents`, `FeatureUnlock`, `HibernationFixup`, `NVMeFix`, `BrightnessKeys`, `XHCI-unsupported` | Todos | [Acidanthera](https://github.com/acidanthera) | Upstream |
| `19–20` | `IntelBluetoothFirmware` + `BlueToolFixup` | `21.0.0+` | [OpenIntelWireless](https://github.com/OpenIntelWireless) / [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Upstream |
| `21–22` | `BTLEAdvFixup.kext` + `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23–24` | `RealtekCardReader.kext` + `RealtekCardReaderFriend.kext` | Todos | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `25–28` | `VoodooI2C.kext` (+ `Services`, `GPIO`, `Input`) | Todos | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | Todos | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | Todos | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | Todos | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1) (**ÚLTIMA**) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. Registro Técnico Detallado (Por Subsistema)

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>

- **Wi-Fi 6 & Bluetooth (`ForbiddenItlwm` [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177), `BTLEAdvFixup`):** Región `BR`, 802.11ax HE, WPA3, AWDL y motor P2P/Miracast AX201 integrados sin `boot-args`; correcciones de ciclo de vida/retain/SysAssert en `ItlP2PService`; contadores atómicos, reset de `irkResolutionOn` y reintento `0x202d` en `BTLEAdvFixup`.
- **Audio HD (`IOAudioHDA` [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)):** Interrupciones DMA MSI/IOC con seqlock lock-free, DPIB `dpibSeenNonZero`, 44.1–192 kHz 16/24-bit + fix hotplug 24-bit, quirk Dual-ADC para Dell ALC295, restauración HDMI tras wake, anti-pop EAPD con caché y debounce de 500 ms.
- **Touchpad & Pantalla Táctil (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604), `VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91)):** APIC hardware directo (`>0x2f`) sin `-vi2c-force-apic`; `readI2C` y `interruptOccured` vía `runAction`; relleno con ceros de reportes HID cortos hasta `wMaxInputLength - 2` (revive la pantalla ELAN900C `TPL0`); escaneo de todos los slots táctiles; correcciones de timers, S3/`_PS0` y verificación PTP tras wake.
- **Teclado (`VoodooPS2` [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)):** Perfil ABNT2 ISO aplicado en `Default` (`Insert`/`Menu` → Apple `Fn 0x3f` conservando `Alt Gr`), combos `Fn+E`, `Fn+Backspace`, `Fn+Flechas`, y 6 correcciones de estabilidad en i8042/sleep.
- **Energía, Gráficos y VT-d:** Fix L1SS/CLKREQ (`&&` → `||`) en `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) desbloqueando C8/C10; reducción de ~75% de SMIs y soporte Tahoe en `SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)); `CASyncFix` + `SharedCacheWire` ([PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1)) para animaciones fluidas sin crashes de `bluetoothd`; y **Intel VT-d nativo (`AppleVTD`)** vía `SSDT-DMAR.aml` (`136 B`, `RMRR #1` iGPU, `DisableIoMapper = False`, `DisableIoMapperMapping = True`).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. Referencia Completa de SSDTs ACPI

`SSDT-DMAR` (`136 B`, conserva `RMRR #1` iGPU para `AppleVTD`), `SSDT-PLUG`, `SSDT-EC-USBX`, `SSDT-AWAC`, `SSDT-XOSI`, `SSDT-GPI0`, `SSDT-I2C`, `SSDT-PNLF`, `SSDT-SBUS-MCHC`, `SSDT-ALSD`, `SSDT-GPRW`, `SSDT-FixShutdown`, `SSDT-DMAC-XSPI` y `SSDT-XHUB` (mapa USB completo Dell 7410).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. Modos de Suspensión: ACPI S3 Nativo + S4 Safe Sleep

Esta EFI utiliza **ACPI S3 nativo + S4 Safe Sleep** (`HibernateMode = Auto`, `HibernateSkipsPicker = True`, `PowerTimeoutKernelPanic = False`), verificado con despertar en **~1.08 s** en batería.

```bash
sudo pmset -a hibernatemode 3 standby 1 autopoweroff 1 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Configuración Completa de la BIOS del Dell Latitude 7410

- **Activar:** Boot List = **UEFI**, SATA = **AHCI**, Thunderbolt (*No Security* / *User Authorization*), Audio/Mic/Cámara/SD, SpeedStep, C-States, TurboBoost, HyperThread, Virtualization/VT-d (**requerido para `AppleVTD`**).
- **Desactivar:** Secure Boot, Intel SGX, TPM 2.0 Security, Absolute/Computrace, Wake on AC/LAN/USB-C Dock, **Block Sleep (S3 State) = Disabled**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. Benchmarks Reales de Hardware

<p align="center"><img src="assets/benchmarks-dashboard.svg" alt="Benchmarks" width="100%" /></p>

> 📊 **CPU (`2,253 MB/s` AES-256 / `1,493.6 M/s` estrés 30s AVX/FMA, `0` alertas térmicas) · RAM (`15.47 GB/s` 8T STREAM) · SSD (`2,045 MB/s` R / `1,537 MB/s` W / `52,118 IOPS` QD8) · GPU (`Metal 3` + QuickSync H.264/HEVC) · Wi-Fi (`401.8 Mbps` Down) · `AppleVTD` (`0` fallos):** ver reporte completo en **[`BENCHMARKS.md`](BENCHMARKS.md)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. Instalación, GenSMBIOS y Comandos de Verificación

1. Descarga **`Dell-Latitude-7410-EFI.zip`** desde **[GitHub Releases](../../releases)** y copia `EFI/` a tu partición EFI (FAT32).
2. Genera tu propio SMBIOS **`MacBookPro16,2`** con [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` fueron sanitizados).
3. Reinicia, haz Reset NVRAM una vez y verifica:
```bash
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek"
ioreg -rc AppleVTD -d 1
nvram boot-args
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. Solución de Problemas (FAQ)

- **Teclado US/ANSI o ES en lugar de ABNT2:** En `VoodooPS2Keyboard.kext/Contents/Info.plist` → `Platform Profile -> Default`, cambia `Use ISO layout keyboard` según tu distribución.
- **iMessage/iCloud:** Asegúrate de haber generado tu propio SMBIOS `MacBookPro16,2` (no uses `C02XXXXXXXXX`).
- **Actualización OTA:** Confirma que `RestrictEvents.kext` está activa y `revpatch=sbvmm` está en `boot-args`.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 13. Créditos

[Acidanthera](https://github.com/acidanthera) · [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) · [chris1111](https://github.com/chris1111/IOAudioHDA) · [VoodooI2C Team](https://github.com/VoodooI2C) · [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) · [trungkiengrxer](https://github.com/trungkiengrxer) · [OpenIntelWireless](https://github.com/OpenIntelWireless)
