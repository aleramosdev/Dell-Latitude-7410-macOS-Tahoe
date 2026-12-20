# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Baixe a pasta `EFI` pronta para uso exclusivamente em [GitHub Releases](../../releases).**
> A branch principal (`main`) mantém intencionalmente apenas a documentação multilíngue (sem arquivos desnecessários). O arquivo `.zip` da Release contém **somente a pasta `EFI/` limpa e sanitizada**.

---

## Especificações de Hardware

| Componente | Modelo / Detalhes | Status |
| :--- | :--- | :--- |
| **Notebook** | Dell Latitude 7410 (Comet Lake-U) | Suporte Completo |
| **CPU** | Intel Core i7-10610U (4C/8T, Comet Lake-U) | XCPM Nativo + `CPUFriend` |
| **iGPU** | Intel UHD Graphics (Spoof `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `IO80211Family` Nativo (`ForbiddenItlwm` + AWDL + Miracast P2P) |
| **Bluetooth** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | Funcionando + Continuity/AirDrop (`BTLEAdvFixup`) |
| **Áudio** | Realtek ALC295 + Áudio HDMI Intel | `IOAudioHDA` Nativo (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **Touchpad** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | Gestos Multi-Touch Nativos (`VoodooI2C` modo APIC) |
| **Touchscreen** | ELAN900C I2C-HID Touchscreen (`TPL0`) | Toque Direto Nativo (`VoodooI2CHID` fix de reports curtos) |
| **Teclado** | Teclado Interno PS/2 (ABNT2 ISO) | Nativo + Combos Apple `Fn` (`0x3f`) (`VoodooPS2`) |
| **Leitor de Cartão** | Realtek RTS525A PCIe SD Card Reader | Funcionando + Fix PCIe L1.1/L1.2 C-States (`RealtekCardReader`) |
| **Sensores / Cooler** | Controlador Térmico e Ventoinha Dell SMM | Funcionando + Baixo SMI (`SMCDellSensors`) |
| **Suspensão** | ACPI S3 Nativo & S0ix Experimental (Deep Idle) | Funcionando (`S0ixStandby` + `DeepIdleInputWake`) |
| **macOS Testado** | **macOS Tahoe 26.7.3** (Build `25G342`) | Estável |
| **SMBIOS** | `MacBookPro16,2` | Sanitizado na Release (gere o seu antes de usar!) |

---

## Arquitetura de `boot-args` Mínimos

Quase todas as configurações das kexts foram implementadas **internamente no código das nossas builds** (reduzindo de 17 flags para apenas **2**):

```text
revpatch=sbvmm darkwake=0
```

Todas as kexts customizadas possuem proteção para **Safe Mode (`-x`)** e **Instalador do macOS (`root-dmg`)** (`LiluAPI::AllowNormal` ou checagem explícita), garantindo atualizações OTA do macOS sem conflitos.

---

## Kexts Utilizadas, Forks Customizados e Pull Requests Upstream

| Kext | Função | Projeto Original | Fork Customizado e PR Upstream |
| :--- | :--- | :--- | :--- |
| **`Lilu.kext`** | Base de patches no kernel | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | Original |
| **`VirtualSMC.kext`** + `SMCProcessor`, `SMCBatteryManager`, `SMCLightSensor` | Emulação SMC e sensores | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Original |
| **`SMCDellSensors.kext`** | Sensores térmicos e ventoinha Dell SMM | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork (`aleramosdev/VirtualSMC`)](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| **`CPUFriend.kext`** + `CPUFriendDataProvider.kext` | Otimização de energia/frequência XCPM | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend) | Data provider customizado para Dell 7410 |
| **`WhateverGreen.kext`** | Patches de vídeo Intel UHD | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | Original |
| **`CASyncFix.kext`** | Corrige engasgos nas animações Liquid Glass / WindowServer em iGPU Intel (macOS 26.6–26.7.4) | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork (`aleramosdev/CASyncFix`)](https://github.com/aleramosdev/CASyncFix) |
| **`SharedCacheWire.kext`** | Fixa páginas do dyld shared cache na RAM para UI mais fluida (**deve ser a ÚLTIMA em `Kernel -> Add`**) | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork (`aleramosdev/SharedCacheWire`)](https://github.com/aleramosdev/SharedCacheWire) |
| **`ForbiddenItlwm.kext`** | Wi-Fi 6 Intel AX201 nativo (`IO80211Family`) + AWDL + P2P Miracast | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork (`aleramosdev/ForbiddenItlwm`)](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| **`BTLEAdvFixup.kext`** | Correção de Bluetooth LE Advertising / Continuity / AirDrop | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | Compilada de [aleramosdev/ForbiddenItlwm](https://github.com/aleramosdev/ForbiddenItlwm) |
| **`IntelBluetoothFirmware.kext`** + **`BlueToolFixup.kext`** | Firmware Bluetooth Intel AX201 e pilha BT do macOS | [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) / [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Original |
| **`IOAudioHDA.kext`** | Áudio HD nativo a nível de bootloader (substitui AppleALC) | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork (`aleramosdev/IOAudioHDA`)](https://github.com/aleramosdev/IOAudioHDA) · [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8) |
| **`VoodooI2C.kext`** (`VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`) | Controlador Intel LPSS I2C e motor multitouch nativo | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork (`aleramosdev/VoodooI2C`)](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| **`VoodooI2CHID.kext`** | Satélite I2C-HID para Precision Touchpad e Touchscreen | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork (`aleramosdev/VoodooI2CHID`)](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88) |
| **`VoodooPS2Controller.kext`** + `VoodooPS2Keyboard.kext` | Driver do teclado interno PS/2 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork (`aleramosdev/VoodooPS2`)](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| **`RealtekCardReader.kext`** + `RealtekCardReaderFriend.kext` | Leitor de cartão SD PCIe Realtek RTS525A | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork (`aleramosdev/RealtekCardReader`)](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| **`S0ixStandby.kext`** + **`DeepIdleInputWake.kext`** | Modern Standby (S0ix / XNU Deep Idle) + wake via PS/2 e I2C | [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) | [Fork (`aleramosdev/S0ixStandby`)](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) |
| **`RestrictEvents.kext`**, **`FeatureUnlock.kext`**, **`HibernationFixup.kext`**, **`NVMeFix.kext`**, **`BrightnessKeys.kext`**, **`XHCI-unsupported.kext`** | Utilitários de plataforma e energia | [Acidanthera](https://github.com/acidanthera) | Original |

---

## Principais Modificações e Melhorias Aplicadas

### 1. Wi-Fi 6 (`ForbiddenItlwm`) e Bluetooth (`BTLEAdvFixup`)
- Padrões embutidos no código (`BR`, 802.11ax HE, WPA3, AWDL, P2P) sem precisar de `boot-args`.
- Motor de firmware **Wi-Fi Direct (P2P / Miracast)** para Intel AX201 ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)), proteção em Safe Mode/Installer, correções de ciclo de vida do `ItlP2PService`, guardas de transição P2P e correção de `SysAssert` ao desmontar STA.
- `BTLEAdvFixup`: `LiluAPI::AllowNormal`, contadores atômicos, reset de `irkResolutionOn` ao re-enumerar USB e retry automático do comando `0x202d`.

### 2. Áudio HD Nativo (`IOAudioHDA` — [PR #8](https://github.com/chris1111/IOAudioHDA/pull/8))
- **Interrupções DMA via MSI/IOC** com seqlock lock-free + validação DPIB (`dpibSeenNonZero`).
- **Áudio Hi-Res (44.1–192 kHz, 16/24-bit)** + correção de hotplug 24-bit (`supports24Bit`).
- **Quirk Dual-ADC para Dell ALC295**, restauração de pino HDMI pós-wake, sequência anti-pop no EAPD com cache e debounce de 500 ms no conector P2.
- Proteção contra Safe Mode/Installer + nomes em **Português do Brasil (`pt-BR`)** via `Info.plist`.

### 3. Touchpad e Touchscreen (`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) e `VoodooI2CHID` [PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88))
- APIC direto em hardware (`>0x2f`) sem precisar do boot-arg `-vi2c-force-apic`, `readI2C` via `runAction`, exclusão mútua APIC/polling, leitura `sizeof(UInt16)`, `retain` correto de `gpio_controller` e correções de clamp/palma/Force-Click no `VoodooI2CNativeEngine`.
- **Correção definitiva da tela sensível ao toque ELAN900C (`TPL0`):** buffer de entrada pré-alocado + zero-padding de reports HID curtos até `wMaxInputLength - 2`, varredura de todos os slots de toque, `runAction` em `interruptOccured`, ordenação correta de S3 + `_PS0` e modo de toque direto nativo (`should_have_interface = false`, `max_after_typing = 0`).

### 4. Teclado (`VoodooPS2` — [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70))
- **Perfil ABNT2 ISO para Dell Latitude 7410:** `Use ISO layout keyboard = true`, mapeia `Insert` (`e052`) e `Menu` (`e05d`) como tecla **`Fn` nativa da Apple (`0x3f`)**, mantendo o **`Alt Gr`** intacto para os símbolos ABNT2 (`/`, `?`, `°`).
- Atalhos nativos com `Fn` no kernel: `Fn+E` (Emojis e Símbolos), `Fn+Backspace` (Forward Delete), `Fn+Setas` (`Home`/`End`/`PageUp`/`PageDown`).
- 6 correções de kernel: timestamp em `initKeyboard`, `kDP_SetDefaultsAndDisable` (`0xF5`), timeout limitado no i8042, `_cmdGate->runAction`, SysRq `LeftAlt` e proteção nula em `setLEDs`.

### 5. Energia, C-States, Gráficos e Suspensão
- **`RealtekCardReader` ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)):** Corrigida condição invertida de L1SS/CLKREQ (`&&` → `||`), desbloqueando PCIe L1.1/L1.2 e estados profundos da CPU (C8/C10), além de máscara DMA SG 64 KB, offset ping-pong, cancelamento do timer no sleep e filtro de IRQ `0xFFFFFFFF`.
- **`SMCDellSensors` ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)):** Suporte a `KernelVersion::Tahoe` + `LiluAPI::AllowNormal`, remoção de polling redundante de CPU via SMM, intervalo de 1000 ms (~75% menos SMIs) e sincronização segura no S3/shutdown.
- **`CASyncFix` + `SharedCacheWire`:** Elimina engasgos nas animações Liquid Glass / WindowServer em Intel UHD 630 no macOS Tahoe 26.6–26.7.4.
- **`S0ixStandby` + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml`:** Habilita XNU Deep Idle (Modern Standby S0ix) utilizando o dispositivo nativo `PEPD` (`INT33A1`/`PNP0D80`) do Dell 7410, com proteção para Safe Mode/Installer. Para voltar ao S3 clássico a qualquer momento, basta desabilitar `SSDT-DEEPIDLE.aml`, `S0ixStandby.kext` e `DeepIdleInputWake.kext` no `config.plist`.

---

## SSDTs ACPI Habilitadas (`EFI/OC/ACPI/`)

| SSDT | Finalidade |
| :--- | :--- |
| `SSDT-PLUG.aml` | Gerenciamento nativo de energia XCPM (`plugin-type=1`) |
| `SSDT-EC-USBX.aml` | Embedded Controller e propriedades de energia USB |
| `SSDT-AWAC.aml` | Compatibilidade de relógio do sistema (`RTC0` / `AWAC`) |
| `SSDT-XOSI.aml` | Compatibilidade `_OSI` Darwin → Windows para I2C/ACPI |
| `SSDT-GPI0.aml` + `SSDT-I2C.aml` | Ativação dos controladores Intel LPSS I2C e GPIO |
| `SSDT-PNLF.aml` | Controle de brilho da tela interna |
| `SSDT-SBUS-MCHC.aml` | Injeção de SMBus e MCHC |
| `SSDT-ALSD.aml` | Sensor de luz ambiente (`ACPI0008`) |
| `SSDT-GPRW.aml` | Correção de despertar instantâneo (`GPRW` / `UPRW`) |
| `SSDT-FixShutdown.aml` | Correção de desligamento limpo (evita reiniciar ao desligar) |
| `SSDT-DMAC-XSPI.aml` | Alinhamento de controlador DMA e SPI |
| `SSDT-XHUB.aml` | Mapeamento das portas USB do Dell Latitude 7410 |
| `SSDT-DEEPIDLE.aml` | Habilita XNU Deep Idle (`_SB.LPS0` + `_GPE.LXEN`, apenas Darwin) |

---

## Configurações Recomendadas na BIOS

- **Desativar:** Secure Boot, Fast Boot, Intel SGX, TPM 2.0 Security, Absolute/Computrace, Wake on LAN/USB.
- **Ativar:** Modo UEFI, SATA Operation em AHCI, Thunderbolt (Security Level = No Security / User Authorization), NIC integrada, Áudio/Microfone/Câmera.

---

## Como Instalar

1. Baixe o arquivo **`EFI.zip`** na última **[Release](../../releases)**.
2. Extraia a pasta `EFI` para a sua partição EFI (FAT32).
3. **Gere o seu próprio SMBIOS (`MacBookPro16,2`):**
   - Todos os números de série (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) foram **removidos/sanitizados** no `config.plist` da Release.
   - Use o [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) para gerar dados únicos de `MacBookPro16,2` e insira em `PlatformInfo -> Generic`.
4. Reinicie e aproveite!

---

## Créditos

- [Acidanthera](https://github.com/acidanthera) · [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) · [chris1111](https://github.com/chris1111/IOAudioHDA) · [VoodooI2C Team](https://github.com/VoodooI2C) · [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) · [trungkiengrxer](https://github.com/trungkiengrxer) · [labrouss](https://github.com/labrouss/S0ixStandby)
