<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <strong>Português (Brasil)</strong> ·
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
  <a href="../../releases"><img alt="Baixar EFI" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **Baixe a pasta `EFI` pronta para uso exclusivamente em [GitHub Releases](../../releases).**
> A branch principal (`main`) contém intencionalmente **apenas a documentação multilíngue** (zero arquivos desnecessários, logs ou temporários). Cada Release contém **somente a pasta `EFI/` limpa e com SMBIOS sanitizado (`EFI/BOOT` + `EFI/OC`)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Sumário

1. [Especificações de Hardware e Identificadores](#1-especificações-de-hardware-e-identificadores)
2. [Matriz de Recursos (O que Funciona)](#2-matriz-de-recursos-o-que-funciona)
3. [Arquitetura de Boot e Ordem de Carregamento](#3-arquitetura-de-boot-e-ordem-de-carregamento)
4. [Filosofia Zero-Boot-Args e Segurança em Atualizações OTA](#4-filosofia-zero-boot-args-e-segurança-em-atualizações-ota)
5. [Inventário Completo de Kexts, Forks e Pull Requests Upstream](#5-inventário-completo-de-kexts-forks-e-pull-requests-upstream)
6. [Changelog Técnico Detalhado (Por Subsistema)](#6-changelog-técnico-detalhado-por-subsistema)
7. [Referência Completa de SSDTs ACPI](#7-referência-completa-de-ssdts-acpi)
8. [Modos de Suspensão: ACPI S3 Nativo + S4 Safe Sleep](#8-modos-de-suspensão-acpi-s3-nativo--s4-safe-sleep)
9. [Configurações Completas da BIOS do Dell Latitude 7410](#9-configurações-completas-da-bios-do-dell-latitude-7410)
10. [Benchmarks Reais de Hardware](#10-benchmarks-reais-de-hardware)
11. [Instalação, GenSMBIOS e Comandos de Verificação Pós-Boot](#11-instalação-gensmbios-e-comandos-de-verificação-pós-boot)
12. [Perguntas Frequentes e Solução de Problemas](#12-perguntas-frequentes-e-solução-de-problemas)
13. [Créditos](#13-créditos)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. Especificações de Hardware e Identificadores

| Componente | Hardware Exato / Identificador | Driver / Método | Status |
| :--- | :--- | :--- | :--- |
| **Modelo** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | Suporte Completo |
| **CPU** | Intel Core i7-10610U (4C/8T, vPro, Comet Lake-U) | XCPM Nativo (`SSDT-PLUG`) + `CPUFriend` | Turbo Completo e C8/C10 |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal, QuickSync, Liquid Glass 60fps |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `ForbiddenItlwm 0.8.0` customizada (`IO80211Family`) | Wi-Fi 6 Nativo, AWDL, AirDrop, Miracast P2P |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` customizada | AirDrop, Handoff, Continuity, A2DP |
| **Áudio** | Realtek ALC295 + Áudio HDMI Intel (`HDEF`) | `IOAudioHDA 2.0.0+` customizada | MSI/IOC DMA, 192 kHz 24-bit, Dual-ADC, HDMI |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | `VoodooI2C` + `VoodooI2CHID` customizadas | Gestos Multi-Touch Nativos, Rejeição de Palma |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | `VoodooI2C` + `VoodooI2CHID` customizadas | Toque Direto Nativo (Fix de Reports Curtos) |
| **Teclado** | Teclado Interno PS/2 (Layout ABNT2 ISO) | `VoodooPS2Controller` + `VoodooPS2Keyboard` customizadas | Layout ISO + Combos Apple `Fn` (`0x3f`) |
| **Leitor SD** | Realtek RTS525A PCIe SD Card Reader (`10EC:525A`) | `RealtekCardReader` customizada + `RealtekCardReaderFriend` | Velocidade Total + PCIe L1.1/L1.2 C-States |
| **Sensores / Cooler** | Controlador Térmico e Ventoinha Dell SMM | `SMCDellSensors 1.3.9` customizada + `VirtualSMC` | Polling de Baixo SMI (~75% menos SMIs) |
| **Luz Ambiente** | Sensor de Luz Ambiente ACPI (`ALSD` / `ACPI0008`) | `SSDT-ALSD` + `SMCLightSensor` | Funcionando |
| **Suspensão / Wake** | ACPI S3 Nativo + S4 Safe Sleep (`HibernateMode = Auto`) | `SSDT-GPRW` + `HibernationFixup` (`PowerTimeoutKernelPanic = False`) | Wake ~1.08s + S4 Safe Sleep |
| **VT-d / IOMMU** | Intel VT-d (2× DRHD: `0xFED90000` iGPU + `0xFED91000` PCIe) | `SSDT-DMAR.aml` (`136 B`, `RMRR #1` da iGPU preservado) + `DisableIoMapperMapping = True` | `AppleVTD` Nativo Ativo (0 Falhas) |
| **USB / TB3** | Intel Comet Lake-LP xHCI + Intel JHL7540 Titan Ridge TB3 | `SSDT-XHUB` + `SSDT-EC-USBX` + `SSDT-TB3-TitanRidge` + `DeviceProperties` `RP05`/`PXSX` + `AppleVTD` | USB 2.0/3.x Mapeado e TB3 Nativo (`AppleThunderboltNHIType3`, Hot-Plug USB-C Validado) |
| **macOS Testado** | **macOS Tahoe 26.7.5** (Build `25G450`) | Guardas `MinKernel=25.0.0` / `MaxKernel=25.99.99` | Estável para Uso Diário |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. Matriz de Recursos (O que Funciona)

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

| Recurso | Status | Observações |
| :--- | :---: | :--- |
| **Aceleração Metal e QuickSync** | ✅ | Codificação e decodificação H.264/HEVC via hardware Intel UHD 630 (`0x3E9B`) |
| **Liquid Glass / WindowServer 60fps** | ✅ | `Skalea v1.0.46` (`30` patches: HiDPI 1:1 fracionário, `QcLayerCull`, `QcBgSub`, `QcMaskEdge`, `AkBaseline`) + `CASyncFix 0.9.1` (`casyncflush=0 casyncfreeze=2`) + `WhateverGreen 1.7.2 + PR #131` + `igfxfw=2` + `rps-control` + `SharedCacheWire 0.1.1` |
| **Wi-Fi 6 (802.11ax, WPA3, 5 GHz)** | ✅ | Menu Wi-Fi nativo do macOS (`IO80211Family`), sem necessidade do HeliPort |
| **AirDrop, Handoff e Continuity** | ✅ | AirDrop bidirecional + Área de Transferência Universal via AWDL (`ForbiddenItlwm`) + `BTLEAdvFixup` |
| **Wi-Fi Direct (P2P / Miracast)** | ✅ | Motor P2P nativo no firmware AX201 (`ItlP2PService`, [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)) |
| **Alto-falantes, Microfone, P2 e HDMI** | ✅ | `IOAudioHDA` MSI/IOC, Dual-ADC ALC295, 44.1–192 kHz, EAPD anti-pop, debounce 500 ms |
| **Precision Touchpad Multi-Touch** | ✅ | Todos os gestos de 1–4 dedos, Force Click, rejeição de palma vs polegar, modo APIC |
| **Touchscreen Direto (`ELAN900C`)** | ✅ | Fix de zero-padding para reports HID curtos + varredura de todos os slots de dedo |
| **Retroiluminação do Teclado e Brilho** | ✅ | Retroiluminação via EC + `BrightnessKeys.kext` + `SSDT-PNLF.aml` |
| **Atalhos `Fn` da Apple (Emojis, Delete, etc.)** | ✅ | `Insert` (`e052`) e `Menu` (`e05d`) mapeados para `Fn (0x3f)` mantendo `Alt Gr` intacto |
| **Leitor SD e C-States Profundos (C8/C10)** | ✅ | Fix da condição invertida L1SS/CLKREQ no `RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)) |
| **Bateria, Temperaturas e Ventoinha** | ✅ | `SMCBatteryManager` + `SMCDellSensors` otimizado ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)) |
| **Intel VT-d Nativo (`AppleVTD` / IOMMU)** | ✅ | `SSDT-DMAR.aml` cirúrgica (`136 B`, preserva `RMRR #1` 72 MB da iGPU, `Flags=0x01`) + `DisableIoMapper = False` + `DisableIoMapperMapping = True` + `IOAudioHDA` `AppleVTDDeviceMapper` ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)) |
| **Suspensão / Despertar (S3 Nativo + S4 Safe Sleep)** | ✅ | Wake S3 em ~1.08s (AC e bateria) + S4 Safe Sleep + áudio HDA restaurado bit a bit ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)) |
| **Atualizações OTA do macOS** | ✅ | `revpatch=sbvmm` + guardas de Safe Mode (`-x`) e Instalador (`root-dmg`) em todas as kexts |
| **DRM (Netflix / Apple TV+ no Safari)** | ⚠️ | Limitação da iGPU Intel no Safari (funciona perfeitamente no Chrome/Firefox via Widevine) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. Arquitetura de Boot e Ordem de Carregamento

```mermaid
flowchart LR
    OC["Bootloader OpenCore"] --> ACPI["15 SSDTs ACPI<br/>(DMAR, TB3, PLUG, EC-USBX, I2C, XHUB)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ SMCDellSensors Custom)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> SCW["[33] SharedCacheWire.kext<br/>(DEVE SER A ÚLTIMA)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. Filosofia Zero-Boot-Args e Segurança em Atualizações OTA

Anteriormente, esta EFI exigia **17 `boot-args`** (`-vi2c-force-apic`, `itlwm_*`, `-itlawdl*`, `-btleadv*`, `iahda-lang=pt-BR`, etc.). Implementamos **todos os 15 padrões diretamente no código interno das kexts**, reduzindo `NVRAM -> boot-args` para apenas **2 flags limpas**:

```text
revpatch=sbvmm darkwake=0
```

- **`revpatch=sbvmm`**: Permite atualizações OTA nativas nos Ajustes do Sistema com `RestrictEvents.kext`.
- **`darkwake=0`**: Garante despertar limpo sem loops de dark-wake.
- **Proteção embutida para Safe Mode (`-x`) e Instalador (`root-dmg`)**:
  - Todos os plugins Lilu (`BTLEAdvFixup`, `SMCDellSensors`, `CASyncFix`, `SharedCacheWire`) usam **`LiluAPI::AllowNormal`** (desligam automaticamente no Modo Seguro e no Instalador do macOS).
  - Kexts IOKit puras (`ForbiddenItlwm` P2P, `IOAudioHDA`) verificam explicitamente `-x` e `root-dmg`, impedindo kernel panics ou travamentos durante atualizações do macOS.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. Inventário Completo de Kexts, Forks e Pull Requests Upstream

Ordem exata em `EFI/OC/config.plist -> Kernel -> Add`:

| # | BundlePath | Faixa de Kernel | Projeto Original | Fork Customizado e PR Upstream |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | Todos | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Original |
| `01` | `CPUFriend.kext` | Todos | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Original |
| `02` | `CPUFriendDataProvider.kext` | Todos | Customizado | Vetores XCPM para Dell Latitude 7410 i7-10610U |
| `03` | `VirtualSMC.kext` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Original |
| `04` | `SMCProcessor.kext` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Original |
| `06` | `SMCBatteryManager.kext` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Original |
| `07` | `SMCDellSensors.kext` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `08` | `SMCLightSensor.kext` | Todos | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Original |
| `09` | `WhateverGreen.kext` | Todos | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Original |
| `10` | `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13` | `RestrictEvents.kext` | Todos | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) | Original |
| `14` | `FeatureUnlock.kext` | Todos | [acidanthera/FeatureUnlock](https://github.com/acidanthera/FeatureUnlock) | Original |
| `15` | `HibernationFixup.kext` | Todos | [acidanthera/HibernationFixup](https://github.com/acidanthera/HibernationFixup) | Original |
| `16` | `NVMeFix.kext` | Todos | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) | Original |
| `17` | `BrightnessKeys.kext` | Todos | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | Original |
| `18` | `XHCI-unsupported.kext` | Todos | [RehabMan/OS-X-USB-Inject-All](https://github.com/RehabMan/OS-X-USB-Inject-All) | Original |
| `19` | `IntelBluetoothFirmware.kext` | Todos | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | Original |
| `20` | `BlueToolFixup.kext` | `21.0.0+` | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Original |
| `21` | `BTLEAdvFixup.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | Compilada de [aleramosdev/ForbiddenItlwm](https://github.com/aleramosdev/ForbiddenItlwm) |
| `22` | `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23` | `RealtekCardReader.kext` | Todos | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `24` | `RealtekCardReaderFriend.kext` | Todos | [0xFireWolf/RealtekCardReaderFriend](https://github.com/0xFireWolf/RealtekCardReaderFriend) | Original |
| `25–28` | `VoodooI2C.kext` (+ `Services`, `GPIO`, `Input`) | Todos | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | Todos | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | Todos | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | Todos | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1) (**DEVE SER A ÚLTIMA**) |

*(Entradas legadas desabilitadas mantidas apenas como referência: `SMCSuperIO`, `AppleALC`, `SimpleHDA`.)*

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. Changelog Técnico Detalhado (Por Subsistema)

### 6.1 Wi-Fi 6 (`ForbiddenItlwm 0.8.0-alpha.2`) e Bluetooth (`BTLEAdvFixup 0.9.15`)
- **Padrões zero-boot-args:** Região regulatória (`BR`), 802.11ax HE, WPA3-SAE, AWDL e Wi-Fi Direct P2P habilitados internamente sem poluir `boot-args`.
- **Motor Wi-Fi Direct (P2P / Miracast) para AX201 ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)):**
  - Gerenciamento completo de contextos MAC/STA/PHY no firmware `iwx` (`ItlP2PService`), permitindo transmissão nativa da Central de Controle do macOS para TVs Miracast.
  - Blindagem contra double-`stop()`, correção de pares `retain`/`release`, guardas de concorrência `p2pTransitioning`, correção de `SysAssert` ao desmontar STA 4 e reset limpo em `iwx_stop()`.
  - Desabilita P2P automaticamente no Modo Seguro (`-x`) e Instalador (`root-dmg`).
- **Blindagem do `BTLEAdvFixup`:**
  - Restrito a `LiluAPI::AllowNormal`, contadores e `interruptPipe` atômicos, reset de `irkResolutionOn` ao re-enumerar USB e retry automático do comando HCI `0x202d` (verificado: `BTLEAdvIrkPatches=4`, `BTLEAdvIrkResolutionStatus=0`, `BTLEAdvVerifyRescueFailures=0`).

### 6.2 Áudio HD Nativo (`IOAudioHDA 2.0.0+` — [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9), [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10), [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11), [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12), [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13))
- **Suporte nativo a `AppleVTDDeviceMapper` (VT-d / IOMMU) ([PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)):** Ativa `"IOPCIUseDeviceMapper" = True`, abre `pciDevice`, obtém `IOMapper::copyMapperForDevice(pciDevice)`, aloca buffers com `kIOMemoryHostPhysicallyContiguous | kIOMemoryMapperNone` + `prepare()`/`complete()` e passa `dmaMapper` ao `IODMACommand::withSpecification(...)` (`IOAudioHDADMAMapper = "device"`, `HDAS@1F,3` `iommu-selection = <11000000>`).
- **Proteção Gen9 Power Well 2 e Recuperação de `ICISBusy` ([PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)):** Protege `setupOutputs()`, `restoreAfterWake()` e `routeDisplayAudio()` quando `displayPowerState() == 0`, e limpa `kICISBusy` preso em `sendCommand()` — impedindo que o codec Intel HDMI (`8086:280b`) desligado trave o barramento de comandos do Realtek ALC295. Verificado ao vivo com registradores de boot e pós-S3 **bit a bit idênticos** (`icis=02`, `dac(p=00 a=57 s=00 f=0031)`, `pin14(p=00 c=40 e=02 a=00)`)!
- **Wake dos Alto-falantes Dell ALC295 ([PR #10](https://github.com/chris1111/IOAudioHDA/pull/10)) e Hotplug Dinâmico de HDMI ([PR #11](https://github.com/chris1111/IOAudioHDA/pull/11)):** Espera de 50 ms do AFG + reafirmação de EAPD/PinControl no S3 wake, e `hotplugHDMI` para exibir saídas HDMI apenas quando um monitor estiver conectado.
- **Interrupções DMA via MSI / IOC + Hi-Res + Dual-ADC:** Interrupções reais MSI/IOC com seqlock lock-free (`SampleOffset = 256`), áudio 44.1–192 kHz 16/24-bit, Dual-ADC ALC295 para headset P2 (`Pin 0x19 -> Mixer 0x23 -> ADC 0x08`), EAPD anti-pop, guarda Safe Mode (`-x`) / Instalador (`root-dmg`) ([PR #12](https://github.com/chris1111/IOAudioHDA/pull/12)) e nomes em `pt-BR` via `Info.plist`.

### 6.3 Precision Touchpad e Touchscreen (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) e `VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89), [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90), [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91))
- **`VoodooI2C` (`VoodooI2CDeviceNub` + `VoodooI2CNativeEngine`):**
  - **APIC direto em hardware (`>0x2f`) sem `-vi2c-force-apic`:** Elimina a latência do `GPIROUTIOXAPIC` em Comet Lake-LP no `TPD1 (0x33)` e `TPL0 (0x5F)` de forma nativa.
  - `readI2C()` roteado via `command_gate->runAction(...)` com proteção `isInactive()` contra corridas no barramento I2C.
  - Exclusão mútua estrita APIC vs polling (`else if (has_apic_interrupts)` retornando `kIOReturnNoInterrupt`), leitura correta de `sizeof(UInt16)` no pino APIC e `retain`/`release` correto de `gpio_controller`.
  - Correções no `VoodooI2CNativeEngine`: clamp de coordenadas, rejeição palma vs polegar e invalidação do cache `isForceClickEnabled`.
- **`VoodooI2CHID` (`ELAN0670` Touchpad e `ELAN900C` Touchscreen):**
  - **Ressurreição do Touchscreen ELAN900C (`TPL0`):** Buffer de entrada pré-alocado + guarda `return_size <= 2` + **zero-padding de reports HID curtos até `wMaxInputLength - 2`** (corrige o macOS rejeitando pacotes válidos do ELAN900C como truncados!).
  - Varredura de **todos os slots de transdutores de dedo**, correção de vazamentos de timer e `SInt64`/ponteiros nulos, e modo de toque direto puro (`should_have_interface = false`, `max_after_typing = 0`).
  - `interruptOccured()` via `command_gate->runAction`, sincronização segura de `reset_completed`, ordem correta de S3 + `_PS0`, `setReport` para IDs `>= 0x0F`, `registerService()` após `parseElements()` e verificação do modo Precision Touchpad pós-wake.

### 6.4 Teclado Interno PS/2 (`VoodooPS2` — [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70))

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>
- **Perfil ABNT2 ISO para Dell Latitude 7410 (aplicado no `Default` para que o SMBIOS `"Acidanthera"` nunca o sobrescreva):**
  - `Use ISO layout keyboard = true` (corrige teclas ABNT2 `/ ? °` e `\|`).
  - Mapeia **`Insert` (`e052`)** e **`Menu` (`Fn + ?/°`, `e05d`)** como tecla **`Fn` nativa da Apple (`0x3f`)**, mantendo **`Alt Gr`** 100% preservado para símbolos ABNT2.
- **Combos Nativos Apple `Fn` (`0x3f`) no Kernel:**
  - `Fn + E` → Seletor de Emojis e Símbolos do macOS
  - `Fn + Backspace` → Forward Delete
  - `Fn + Setas` → `Home` / `End` / `Page Up` / `Page Down`
- **6 Correções de Estabilidade no Kernel:** Timestamp inicializado em `initKeyboard()`, `kDP_SetDefaultsAndDisable` (`0xF5`), timeouts limitados nos loops i8042, `_cmdGate->runAction`, SysRq `LeftAlt` e guarda nula em `setLEDs()`.

### 6.5 Energia, C-States e Térmica (`RealtekCardReader` [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) e `SMCDellSensors` [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86))
- **`RealtekCardReader` (`RTS525A`):**
  - **Correção crítica de C-States:** Corrigida condição invertida `&&` → `||` em `RealtekRTS525AController::setupCardClock()` que impedia `enableClockRequest()` sempre que L1.1 ou L1.2 estava ativo — **desbloqueando PCIe L1.1/L1.2 e Package C8/C10 da CPU**!
  - Também corrigidos: offset ping-pong (`0`), máscara DMA scatter-gather de 64 KB, corrida do timer em `prepareToSleep()`, guarda em `setPowerState()` e filtro de tempestade de IRQ `0xFFFFFFFF`.
- **`SMCDellSensors`:**
  - Suporte a `KernelVersion::Tahoe` + `LiluAPI::AllowNormal`.
  - Removido polling redundante de `TempInfo::CPU` via SMM (já lido sem bloqueio via MSRs pelo `SMCProcessor`) e intervalo ajustado para `1000 ms`, reduzindo interrupções SMM (SMIs) em **~75%**.
  - Sincronização segura no sleep/shutdown (`IOLockSleep`, ack de `IOSleepHandler` após `handlePowerOff` com timeout + espera `!busy`), índice `tempCount`, filtro `I8K_MAX_TEMP`, guarda nula em `properties` e clamp de `minSpeed`.

### 6.6 Fluidez Gráfica e Estabilidade do `bluetoothd` no macOS Tahoe (`CASyncFix 0.9.0` + `SharedCacheWire 0.1.1` [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1))
- **`CASyncFix.kext`:** Corrige a sincronização CoreAnimation / WindowServer em Intel UHD 630 no macOS Tahoe `26.6–26.7.5`, eliminando engasgos das animações Liquid Glass.
- **`SharedCacheWire.kext` ([PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1)):** Filtra `wireChunk()` para fixar **somente** vnodes do `dyld_shared_cache` (pulando binários como `/usr/sbin/bluetoothd`, que sofriam crash loop `CODESIGNING: Invalid Page` no macOS 26.7.x). **Deve permanecer como última entrada em `Kernel -> Add`**.

### 6.7 Intel VT-d Nativo (`AppleVTD` / IOMMU via `SSDT-DMAR.aml`)
- **Tabela `DMAR` original do BIOS (`200 B`):** Contém 2 unidades `DRHD` (`0xFED90000` dedicada à iGPU `00:02.0` + `0xFED91000` `INCLUDE_PCI_ALL` com IOAPIC `1e.7` e HPET `1e.6`) e 3 blocos `RMRR` conflitantes (`14.0` XHCI, `02.0` memória reservada da iGPU, `16.7` ME).
- **`SSDT-DMAR.aml` cirúrgica (`136 B`, checksum `0xb3`):** Preserva ambas as unidades `DRHD` (`0xFED90000` + `0xFED91000`) **e o `RMRR #1` (`0x58000000..0x5C7FFFFF`, 72 MB de *stolen/framebuffer memory* da iGPU `00:02.0`)**, removendo apenas os RMRRs conflitantes de USB XHCI (`14.0`) e ME (`16.7`), e ajusta `Flags=0x01` (`INTR_REMAP` apenas, idêntico ao `MacBookPro16,2` real).
- **Configuração no OpenCore:** `ACPI -> Delete -> DMAR = True`, `ACPI -> Add -> SSDT-DMAR.aml = True`, `Kernel -> Quirks -> DisableIoMapper = False`, `DisableIoMapperMapping = True`. Validado bit-a-bit em **7,86M+ páginas IOMMU de 4 KB** sob estresse simultâneo de Metal VRAM (`1536 MB`) + NVMe `F_NOCACHE` + Wi-Fi AX201 + Áudio (**0 erros, 0 resets de GPU**).
- **Verificado ao vivo:** `AppleVTD` ativo (`2× DRHD` em MSI, **0 falhas no kernel**), `ForbiddenItlwm` (`ItlwmDMAMapper = "device"`), `IOAudioHDA` (`IOAudioHDADMAMapper = "device"`), `RealtekCardReader` (`IODMACommandPool`) e `AppleThunderboltNHIType3` com proteção real de DMA por hardware.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. Referência Completa de SSDTs ACPI

Todas as 15 tabelas ACPI habilitadas em `EFI/OC/ACPI/`:

| Tabela | Finalidade |
| :--- | :--- |
| `SSDT-DMAR.aml` | `DMAR` cirúrgica (`136 B`, preserva ambos os DRHDs + `RMRR #1` 72 MB da iGPU, `Flags=0x01`) para `AppleVTD` (VT-d) nativo |
| `SSDT-PLUG.aml` | Injeta `plugin-type = 1` em `PR00` para gerenciamento de energia XCPM nativo |
| `SSDT-EC-USBX.aml` | Cria dispositivo `EC` compatível com macOS e propriedades de energia `USBX` |
| `SSDT-AWAC.aml` | Habilita relógio legado `RTC0` / desativa incompatibilidade do `AWAC` |
| `SSDT-XOSI.aml` | Roteia `_OSI("Darwin")` para caminhos Windows na ACPI (I2C, GPIO, etc.) |
| `SSDT-GPI0.aml` | Ativa controlador Intel LPSS GPIO (`GPI0`) para `VoodooGPIO` |
| `SSDT-I2C.aml` | Configura controladores I2C Comet Lake-LP (`I2C0`/`I2C1`) para `TPD1` e `TPL0` |
| `SSDT-PNLF.aml` | Injeta `PNLF` (`APP0002`) para controle nativo de brilho da tela |
| `SSDT-SBUS-MCHC.aml` | Injeta `BUS0` (SMBus) e `MCHC` para gerenciamento de memória/barramento |
| `SSDT-ALSD.aml` | Expõe sensor de luz ambiente ACPI (`ALSD` / `ACPI0008`) |
| `SSDT-GPRW.aml` | Corrige despertar instantâneo de dispositivos USB/PCIe via `_PRW` (`GPRW`) |
| `SSDT-FixShutdown.aml` | Garante desligamento limpo sem reiniciar o notebook ao desligar |
| `SSDT-DMAC-XSPI.aml` | Alinha propriedades do controlador DMA e SPI para Comet Lake-LP |
| `SSDT-XHUB.aml` | Mapeamento completo das portas USB 2.0 / 3.x / Type-C do Dell Latitude 7410 |
| `SSDT-TB3-TitanRidge.aml` | Topologia ACPI do Thunderbolt 3 Intel JHL7540 Titan Ridge (`601 B`, protegido por `_OSI("Darwin")`: `RP05.PXSX` → `DSB0/NHI0`, `DSB1`, `DSB4`; combinado com `DeviceProperties` em `RP05`/`PXSX`, 0 colisões ACPI) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. Modos de Suspensão: ACPI S3 Nativo + S4 Safe Sleep

Esta EFI utiliza **ACPI S3 nativo + S4 Safe Sleep** (`HibernateMode = Auto`, `HibernateSkipsPicker = True`, `PowerTimeoutKernelPanic = False`) — verificado com **despertar em ~1.08s na bateria**, zero erros, áudio, Wi-Fi, Bluetooth e Thunderbolt 3 funcionando em ciclos consecutivos.

Configuração recomendada de `pmset` (idêntica a um MacBook Pro real):

```bash
sudo pmset -a hibernatemode 3 standby 1 autopoweroff 1 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Configurações Completas da BIOS do Dell Latitude 7410

| Menu da BIOS | Opção | Valor Recomendado |
| :--- | :--- | :--- |
| **General → Boot Sequence** | Boot List Option | **UEFI** |
| **System Configuration → SATA Operation** | Modo SATA | **AHCI** |
| **System Configuration → Thunderbolt Adapter** | Enable Thunderbolt Technology Support | **Enabled** (Security: *No Security* ou *User Authorization*) |
| **System Configuration → Audio** | Enable Audio / Microphone / Internal Speaker | **Enabled** |
| **System Configuration → Miscellaneous** | Enable Camera / SD Card | **Enabled** |
| **Security → TPM 2.0 Security** | TPM On | **Disabled** (recomendado para macOS) |
| **Security → Computrace / Absolute** | Absolute | **Disabled / Permanently Disabled** |
| **Security → Intel SGX** | Intel SGX Enable | **Disabled** |
| **Secure Boot → Secure Boot Enable** | Secure Boot | **Disabled** |
| **Performance** | Multi Core Support, Intel SpeedStep, C-States, TurboBoost, HyperThread | **Enabled** |
| **Power Management** | Wake on AC / Wake on LAN / Wake on Dell USB-C Dock | **Disabled** (evita despertares acidentais) |
| **Power Management → Block Sleep** | Block Sleep (S3 State) | **Disabled** (obrigatório para S3) |
| **POST Behavior → Fastboot** | Fastboot | **Thorough** (ou Minimal) |
| **Virtualization Support** | Virtualization / VT for Direct I/O (VT-d) | **Enabled** (`DisableIoMapper` gerenciado pelo OpenCore) |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. Benchmarks Reais de Hardware

<p align="center">
  <img src="assets/benchmarks-dashboard.svg" alt="Dell Latitude 7410 Benchmarks Reais de Hardware" width="100%" />
</p>

### Resultados Oficiais Verificados — Geekbench 7.1.2 (macOS Tahoe `26.7.5`, `25G450`)

| Teste | Pontuação | Link Oficial Verificado |
| :--- | :---: | :--- |
| **CPU Single-Core** (`i7-10610U`) | **`1.354`** | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **CPU Multi-Core** (`i7-10610U`, 4C/8T) | **`3.389`** | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **GPU Metal** (`UHD 630`, `2048 MB` VRAM) | **`4.514`** | [browser.geekbench.com/v7/gpu/547188](https://browser.geekbench.com/v7/gpu/547188) |
| **GPU OpenCL** (`UHD 630`, `24 CUs @ 1150 MHz`) | **`3.413`** | [browser.geekbench.com/v7/gpu/547209](https://browser.geekbench.com/v7/gpu/547209) |

| Subsistema | Resultado Medido ao Vivo (`macOS Tahoe 26.7.5` + `AppleVTD`) |
| :--- | :--- |
| **CPU (`i7-10610U`, 4C/8T)** | OpenSSL AES-256-CBC: **`2.253,0 MB/s`** (8T) · SHA-256: **`942,7 MB/s`** (8T) · Estresse 30s AVX/FMA: **`1.493,6 M/s` pico** (`CPU_Speed_Limit = 100`, `0` alertas térmicos) |
| **Memória RAM (`16 GB DDR4-2667`)** | STREAM 8T Pico: **`15,47 GB/s` Triad / `14,25 GB/s` Copy** (768 MB) · 1T Copy: `10,35 GB/s` · `81%` livre em idle |
| **SSD NVMe (`ADATA LEGEND 710 1 TB`)** | Leitura Seq.: **`2.045,3 MB/s`** · Escrita Seq.: **`1.536,8 MB/s`** (`F_NOCACHE + FULLFSYNC`) · 4K Rand Read: **`52.118 IOPS` (QD8)** / `7.352 IOPS` (QD1) |
| **GPU / Vídeo (`Intel UHD 630`, Metal 3)** | Metal 3 FP32 Compute: **`96,4 GFLOPS`** (`igfxfw=2` GuC + `rps-control`) · **Tela Retina Nativa `2.00x` (`1920×1080 HiDPI`)** · QuickSync HW **H.264/HEVC = SIM** (`2048 MB` VRAM) |
| **Wi-Fi (`Intel AX201`, `ForbiddenItlwm`)** | `802.11ac` 5 GHz 80 MHz (`867 Mbps` PHY) · **`401,8 Mbps` Down / `89,9 Mbps` Up** (`networkQuality -s`) · `19,45 ms` ping (`0,0%` perda) |
| **Áudio + VT-d + Suspensão** | `AppleVTD` ativo (`0` falhas) · `IOAudioHDA` `Mapper=device`, `MSI (IOC)`, **registradores Boot vs S3 Wake bit a bit idênticos** · wake S3 em `1,08s` |

> 📊 **Relatório completo com tabelas brutas, metodologia e dump de registradores:** veja **[`BENCHMARKS.md`](BENCHMARKS.md)**.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. Instalação, GenSMBIOS e Comandos de Verificação Pós-Boot

### Instalação
1. Baixe **`Dell-Latitude-7410-EFI.zip`** em **[GitHub Releases](../../releases)**.
2. Extraia a pasta `EFI` (`EFI/BOOT` + `EFI/OC`) na partição EFI (FAT32).
3. **Gere o seu próprio SMBIOS `MacBookPro16,2`** (todos os identificadores pessoais da Release foram sanitizados):
   - Execute o [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) → Opção `3` → digite `MacBookPro16,2`.
   - Abra `EFI/OC/config.plist` (ProperTree ou OpenCore Configurator) e preencha `PlatformInfo -> Generic`:
     - `SystemSerialNumber`
     - `MLB`
     - `SystemUUID`
     - `ROM` (endereço MAC em 6 bytes hex)
4. Reinicie, faça 1 Reset NVRAM no menu do OpenCore (`ResetNvramEntry.efi`) e inicie o macOS!

### Comandos de Verificação Pós-Boot
```bash
# 1. Confirmar que todas as kexts customizadas carregaram
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek"

# 2. Confirmar AppleVTD (VT-d) nativo + DMA mappers por dispositivo
ioreg -rc AppleVTD -d 1
ioreg -rc IOAudioHDAController -d 1 | grep -E "IOAudioHDADMAMapper|IOAudioHDAInterrupts|IOAudioHDABootRegs|IOAudioHDAWakeRegs"
# Esperado: IOAudioHDADMAMapper = "device", IOAudioHDAInterrupts = "MSI (IOC)"

# 3. Confirmar boot-args mínimos
nvram boot-args
# Esperado: revpatch=sbvmm darkwake=0

# 4. Confirmar Touchpad (TPD1) e Touchscreen (TPL0) anexados
ioreg -r -c VoodooI2CHIDDevice -d 3 | grep -E "\+-o "

# 5. Confirmar perfil ABNT2 ISO + Apple Fn no teclado
ioreg -r -c ApplePS2Keyboard -d 1 | grep -E '"Use ISO layout keyboard"|"Make Application key'
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. Perguntas Frequentes e Solução de Problemas

- **Meu teclado é US/ANSI (sem tecla `Ç`), e não ABNT2 ISO:**
  Abra `EFI/OC/Kexts/VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext/Contents/Info.plist`, vá em `IOKitPersonalities -> ApplePS2Keyboard -> Platform Profile -> Default` e altere `Use ISO layout keyboard` de `<true/>` para `<false/>`.
- **iMessage / FaceTime / iCloud não conectam:**
  Certifique-se de ter gerado valores únicos de `MacBookPro16,2` com o `GenSMBIOS` e **não** usar o serial sanitizado de exemplo (`C02XXXXXXXXX`).
- **Atualização OTA do macOS travando ou dando erro:**
  Confirme que `RestrictEvents.kext` está habilitada e `revpatch=sbvmm` está nos `boot-args`. Todas as nossas kexts customizadas se desativam automaticamente dentro do Instalador (`root-dmg`).

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 13. Créditos

- **[Acidanthera](https://github.com/acidanthera)** — OpenCore, Lilu, VirtualSMC, WhateverGreen, CPUFriend, VoodooPS2, RestrictEvents, FeatureUnlock, HibernationFixup, NVMeFix, BrightnessKeys, BrcmPatchRAM
- **[retropineaple](https://github.com/retropineaple/ForbiddenItlwm)** — `ForbiddenItlwm` e `BTLEAdvFixup`
- **[chris1111](https://github.com/chris1111/IOAudioHDA)** — `IOAudioHDA`
- **[VoodooI2C Team](https://github.com/VoodooI2C)** — `VoodooI2C`, `VoodooI2CHID`, `VoodooGPIO`, `VoodooInput`
- **[0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader)** — `RealtekCardReader` e `RealtekCardReaderFriend`
- **[trungkiengrxer](https://github.com/trungkiengrxer)** — `CASyncFix` e `SharedCacheWire`
- **[labrouss](https://github.com/labrouss/S0ixStandby)** e contribuidores — `S0ixStandby` e `DeepIdleInputWake`
- **[OpenIntelWireless](https://github.com/OpenIntelWireless)** — `IntelBluetoothFirmware`
