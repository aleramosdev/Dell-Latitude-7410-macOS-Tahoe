# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Español</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Descarga la carpeta `EFI` lista para usar exclusivamente desde [GitHub Releases](../../releases).**
> La rama principal (`main`) contiene únicamente documentación multilingüe (sin archivos innecesarios). El archivo de Release incluye **solo la carpeta `EFI/` limpia y sanitizada**.

---

## Especificaciones de Hardware

| Componente | Modelo / Detalles | Estado |
| :--- | :--- | :--- |
| **Portátil** | Dell Latitude 7410 (Comet Lake-U) | Soporte Completo |
| **CPU** | Intel Core i7-10610U (4C/8T, Comet Lake-U) | XCPM Nativo + `CPUFriend` |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `IO80211Family` Nativo (`ForbiddenItlwm` + AWDL + Miracast P2P) |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | Funcionando + Continuity/AirDrop (`BTLEAdvFixup`) |
| **Audio** | Realtek ALC295 + Audio HDMI Intel | `IOAudioHDA` Nativo (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | Gestos Multi-Touch Nativos (`VoodooI2C` modo APIC) |
| **Pantalla Táctil** | ELAN900C I2C-HID Touchscreen (`TPL0`) | Toque Directo Nativo (`VoodooI2CHID` fix de reportes cortos) |
| **Teclado** | Teclado Interno PS/2 (ABNT2 ISO) | Nativo + Combos Apple `Fn` (`0x3f`) (`VoodooPS2`) |
| **Lector SD** | Realtek RTS525A PCIe SD Card Reader | Funcionando + Fix PCIe L1.1/L1.2 C-States (`RealtekCardReader`) |
| **Sensores / Ventilador** | Controlador Térmico Dell SMM | Funcionando + Bajo SMI (`SMCDellSensors`) |
| **Suspensión** | ACPI S3 Nativo y S0ix Experimental (Deep Idle) | Funcionando (`S0ixStandby` + `DeepIdleInputWake`) |
| **macOS Probado** | **macOS Tahoe 26.7.3** (Build `25G342`) | Estable |
| **SMBIOS** | `MacBookPro16,2` | Sanitizado en Release (¡genera el tuyo antes de usar!) |

---

## Arquitectura de `boot-args` Mínimos

Casi todos los parámetros de las kexts se integraron **internamente en el código**, reduciendo `boot-args` de 17 banderas a solo **2**:

```text
revpatch=sbvmm darkwake=0
```

Todas las kexts personalizadas incluyen protección contra **Modo Seguro (`-x`)** e **Instalador de macOS (`root-dmg`)** (`LiluAPI::AllowNormal`), evitando conflictos durante actualizaciones OTA.

---

## Kexts Utilizadas, Forks Personalizados y Pull Requests Upstream

| Kext | Función | Upstream | Fork Personalizado y PR |
| :--- | :--- | :--- | :--- |
| **`Lilu.kext`** | Base de parches del kernel | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Upstream |
| **`VirtualSMC.kext`** + `SMCProcessor`, `SMCBatteryManager`, `SMCLightSensor` | Emulación SMC y sensores | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Upstream |
| **`SMCDellSensors.kext`** | Sensores térmicos y ventilador Dell SMM | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| **`CPUFriend.kext`** + `CPUFriendDataProvider.kext` | Gestión de energía/frecuencia XCPM | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Data provider para Dell 7410 |
| **`WhateverGreen.kext`** | Parches gráficos Intel UHD | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Upstream |
| **`CASyncFix.kext`** | Corrige tirones en animaciones Liquid Glass / WindowServer en iGPU Intel (macOS 26.6–26.7.4) | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| **`SharedCacheWire.kext`** | Fija páginas del dyld shared cache en RAM (**debe ir ÚLTIMA en `Kernel -> Add`**) | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire) |
| **`ForbiddenItlwm.kext`** | Wi-Fi 6 Intel AX201 nativo (`IO80211Family`) + AWDL + P2P Miracast | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| **`BTLEAdvFixup.kext`** | Corrección de Bluetooth LE Advertising / Continuity / AirDrop | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | Compilada de [aleramosdev/ForbiddenItlwm](https://github.com/aleramosdev/ForbiddenItlwm) |
| **`IntelBluetoothFirmware.kext`** + **`BlueToolFixup.kext`** | Firmware Bluetooth Intel AX201 | [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) / [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Upstream |
| **`IOAudioHDA.kext`** | Audio HD nativo desde el bootloader (reemplaza AppleALC) | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8) |
| **`VoodooI2C.kext`** (`VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`) | Controlador Intel LPSS I2C y motor multitouch | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| **`VoodooI2CHID.kext`** | Satélite I2C-HID para Precision Touchpad y Pantalla Táctil | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88) |
| **`VoodooPS2Controller.kext`** + `VoodooPS2Keyboard.kext` | Driver de teclado interno PS/2 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| **`RealtekCardReader.kext`** + `RealtekCardReaderFriend.kext` | Lector de tarjetas SD PCIe Realtek RTS525A | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| **`S0ixStandby.kext`** + **`DeepIdleInputWake.kext`** | Modern Standby (S0ix / XNU Deep Idle) + wake por PS/2 e I2C | [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) | [Fork](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) |
| **`RestrictEvents.kext`**, **`FeatureUnlock.kext`**, **`HibernationFixup.kext`**, **`NVMeFix.kext`**, **`BrightnessKeys.kext`**, **`XHCI-unsupported.kext`** | Utilidades de plataforma y energía | [Acidanthera](https://github.com/acidanthera) | Upstream |

---

## Modificaciones Principales Realizadas

- **Wi-Fi 6 y Bluetooth:** Valores predeterminados integrados sin `boot-args`, motor P2P/Miracast para AX201 ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)), y correcciones de atomicidad/re-enumeración USB en `BTLEAdvFixup`.
- **Audio HD (`IOAudioHDA` [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8)):** Modo DMA MSI/IOC con seqlock, audio Hi-Res hasta 192 kHz 24-bit, quirk Dual-ADC para Dell ALC295, HDMI tras suspensión, secuencia anti-pop EAPD y debounce de 500 ms.
- **Touchpad y Pantalla Táctil (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604), `VoodooI2CHID` [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88)):** Modo APIC directo sin `-vi2c-force-apic`, `runAction` en `readI2C`/`interruptOccured`, relleno con ceros para reportes HID cortos en la pantalla ELAN900C (`TPL0`), escaneo de todos los slots táctiles y correcciones S3.
- **Teclado (`VoodooPS2` [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)):** Perfil ABNT2 ISO (`Insert` y `Menu` → Apple `Fn 0x3f` manteniendo `Alt Gr`), combos `Fn+E`, `Fn+Backspace`, `Fn+Flechas`, y 6 correcciones de kernel en i8042/sleep.
- **Energía, Gráficos y Suspensión:** Corrección L1SS/CLKREQ en `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) que desbloquea C8/C10; reducción de ~75% de SMIs en `SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)); `CASyncFix` + `SharedCacheWire` para animaciones fluidas en Tahoe; y `S0ixStandby` + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml` para S0ix (totalmente reversible a S3 clásico desactivándolos en `config.plist`).

---

## Instalación

1. Descarga **`EFI.zip`** desde la última **[Release](../../releases)**.
2. Copia la carpeta `EFI` a tu partición EFI (FAT32).
3. Genera tu propio SMBIOS **`MacBookPro16,2`** con [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` fueron sanitizados) y colócalo en `PlatformInfo -> Generic`.
4. ¡Reinicia y disfruta!
