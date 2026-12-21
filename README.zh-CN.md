<p align="center">
  <img src="assets/hero-banner.svg" alt="Dell Latitude 7410 — macOS Tahoe OpenCore EFI" width="100%" />
</p>

# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>简体中文</strong>
</p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Tahoe%2026.7.4%20(25G429)-007AFF?style=for-the-badge&logo=apple&logoColor=white" />
  <img alt="OpenCore" src="https://img.shields.io/badge/Bootloader-OpenCore-1D1D1F?style=for-the-badge" />
  <img alt="CPU" src="https://img.shields.io/badge/CPU-Intel%20i7--10610U%20(Comet%20Lake--U)-0071C5?style=for-the-badge&logo=intel&logoColor=white" />
  <img alt="SMBIOS" src="https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-34C759?style=for-the-badge" />
    <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/aleramosdev/Dell-Latitude-7410-macOS-Tahoe?style=for-the-badge&color=30D158&logo=github" /></a>
  <a href="https://github.com/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/aleramosdev/Dell-Latitude-7410-macOS-Tahoe/total?style=for-the-badge&color=BF5AF2" /></a>
  <img alt="Upstream PRs" src="https://img.shields.io/badge/Upstream%20PRs-8%20Submitted-FF9F0A?style=for-the-badge&logo=git&logoColor=white" />
  <a href="../../releases"><img alt="下载 EFI" src="https://img.shields.io/badge/Download-EFI%20Release-FF9500?style=for-the-badge&logo=github" /></a>
</p>

> [!IMPORTANT]
> **请仅从 [GitHub Releases](../../releases) 下载可直接使用的 `EFI` 文件夹。**
> `main` 分支仅保留**多语言说明文档**（无多余文件或日志）。每个 Release 压缩包中**仅包含干净且已清除三码的 `EFI/` 文件夹 (`EFI/BOOT` + `EFI/OC`)**。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 目录

1. [硬件配置与设备标识](#1-硬件配置与设备标识)
2. [功能支持矩阵](#2-功能支持矩阵)
3. [启动架构与加载顺序](#3-启动架构与加载顺序)
4. [零 boot-args 理念与 OTA 升级安全](#4-零-boot-args-理念与-ota-升级安全)
5. [完整 Kext 清单、自定义分支与上游 Pull Requests](#5-完整-kext-清单自定义分支与上游-pull-requests)
6. [各子系统深度修改说明](#6-各子系统深度修改说明)
7. [完整 ACPI SSDT 参考](#7-完整-acpi-ssdt-参考)
8. [睡眠模式：原生 ACPI S3 与实验性 S0ix (Modern Standby)](#8-睡眠模式原生-acpi-s3-与实验性-s0ix-modern-standby)
9. [Dell Latitude 7410 完整 BIOS 设置](#9-dell-latitude-7410-完整-bios-设置)
10. [安装步骤、GenSMBIOS 与开机验证命令](#10-安装步骤gensmbios-与开机验证命令)
11. [常见问题解答 (FAQ)](#11-常见问题解答-faq)
12. [致谢](#12-致谢)

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 1. 硬件配置与设备标识

| 组件 | 硬件型号 / 设备标识 | 驱动 / 方案 | 状态 |
| :--- | :--- | :--- | :--- |
| **机型** | Dell Latitude 7410 (Comet Lake-U PCH-LP) | OpenCore (`MacBookPro16,2`) | 完整支持 |
| **处理器** | Intel Core i7-10610U (4核8线程, vPro) | 原生 XCPM (`SSDT-PLUG`) + `CPUFriend` | 完整睿频与 C8/C10 |
| **核显** | Intel UHD Graphics (仿冒 `0x3E9B` / UHD 630, `IGPU@2`) | `WhateverGreen` + `CASyncFix` + `SharedCacheWire` | Metal、QuickSync、Liquid Glass 60fps |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | 自定义 `ForbiddenItlwm 0.8.0` (`IO80211Family`) | 原生 Wi-Fi 6、AWDL、隔空投送、Miracast P2P |
| **蓝牙** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` | 隔空投送、接力、通用剪贴板、A2DP |
| **声卡** | Realtek ALC295 + Intel HDMI 音频 (`HDEF`) | 自定义 `IOAudioHDA 2.0.0+` | MSI/IOC DMA、192 kHz 24-bit、Dual-ADC、HDMI |
| **触控板** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`, `0488:120A`, APIC `0x33`) | 自定义 `VoodooI2C` + `VoodooI2CHID` | 原生多点触控手势、防误触 |
| **触控屏** | ELAN900C I2C-HID Touchscreen (`TPL0`, `04F3:2846`, APIC `0x5F`) | 自定义 `VoodooI2C` + `VoodooI2CHID` | 原生直接触控（短报告补零修复） |
| **键盘** | 内置 PS/2 键盘 (ABNT2 ISO) | 自定义 `VoodooPS2Controller` + `VoodooPS2Keyboard` | ISO 布局 + Apple `Fn` (`0x3f`) 组合键 |
| **读卡器** | Realtek RTS525A PCIe SD 读卡器 (`10EC:525A`) | 自定义 `RealtekCardReader` + `RealtekCardReaderFriend` | 全速 + PCIe L1.1/L1.2 C-States |
| **传感器 / 风扇** | Dell SMM 温度与风扇控制器 | 自定义 `SMCDellSensors 1.3.9` + `VirtualSMC` | 低 SMI 轮询（减少约 75% SMI） |
| **睡眠 / 唤醒** | ACPI S3 与 `PEPD` (`INT33A1` / `PNP0D80`, `_STA=15`) | 原生 S3 + `S0ixStandby` + `DeepIdleInputWake` | S3 与实验性 S0ix Deep Idle |
| **测试系统** | **macOS Tahoe 26.7.4** (Build `25G429`) | `MinKernel=25.0.0` / `MaxKernel=25.99.99` | 日用稳定 |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 2. 功能支持矩阵

<p align="center">
  <img src="assets/architecture-cards.svg" alt="Engineering Highlights" width="100%" />
</p>

- ✅ **Metal 加速、QuickSync 与 Liquid Glass 60fps**（`WhateverGreen` + `CASyncFix 0.9.0` + `SharedCacheWire 0.1.1`）
- ✅ **原生 Wi-Fi 6、隔空投送、接力与 Miracast P2P**（`ForbiddenItlwm 0.8.0` + `BTLEAdvFixup 0.9.14`）
- ✅ **192 kHz MSI/IOC 高清音频、ALC295 Dual-ADC、唤醒恢复 HDMI、EAPD 防爆音**（`IOAudioHDA 2.0.0+`）
- ✅ **Precision 触控板多指手势 & ELAN900C 触控屏**（`VoodooI2C` + `VoodooI2CHID`）
- ✅ **Apple `Fn` 快捷键（`Insert`/`Menu` → `0x3f`）**（`VoodooPS2`）
- ✅ **SD 读卡器与 CPU 深度节能状态 C8/C10**（`RealtekCardReader` L1SS/CLKREQ 修复）
- ✅ **原生 ACPI S3 与实验性 S0ix Deep Idle**（`S0ixStandby` + `DeepIdleInputWake`，可随时一键切回 S3）
- ⚠️ **Safari DRM (Netflix / Apple TV+)**：Intel 核显限制（Chrome/Firefox 通过 Widevine 正常播放）

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 3. 启动架构与加载顺序

```mermaid
flowchart LR
    OC["OpenCore"] --> ACPI["14 个 ACPI SSDT<br/>(PLUG, EC-USBX, I2C, XHUB, DEEPIDLE)"]
    ACPI --> LILU["[00] Lilu.kext"]
    LILU --> SMC["[01-08] CPUFriend & VirtualSMC<br/>(+ 自定义 SMCDellSensors)"]
    SMC --> GFX["[09-10] WhateverGreen<br/>+ CASyncFix (Tahoe)"]
    GFX --> UTIL["[13-18] RestrictEvents, FeatureUnlock,<br/>HibernationFixup, NVMeFix, BrightnessKeys"]
    UTIL --> NET["[19-22] IntelBT, BlueToolFixup,<br/>BTLEAdvFixup, ForbiddenItlwm"]
    NET --> IO["[23-32] RealtekCardReader, VoodooI2C/HID,<br/>VoodooPS2, IOAudioHDA"]
    IO --> S0IX["[33-34] S0ixStandby<br/>+ DeepIdleInputWake"]
    S0IX --> SCW["[35] SharedCacheWire.kext<br/>(必须位于最后)"]
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 4. 零 `boot-args` 理念与 OTA 升级安全

已将原有的 17 个 `boot-args` 精简为仅 **2 个**：

```text
revpatch=sbvmm darkwake=0
```

所有 Lilu 插件均使用 **`LiluAPI::AllowNormal`**，独立 IOKit 驱动均显式检测 `-x`（安全模式）与 `root-dmg`（macOS 安装器），确保系统 OTA 升级顺畅无阻。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 5. 完整 Kext 清单、自定义分支与上游 Pull Requests

| # | BundlePath | 内核范围 | 上游仓库 | 自定义分支与上游 PR |
| :-: | :--- | :--- | :--- | :--- |
| `00` | `Lilu.kext` | 全部 | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | 上游原版 |
| `01–08` | `CPUFriend` + `VirtualSMC`（含自定义 `SMCDellSensors`） | 全部 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | [Fork](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) · [PR #86](https://github.com/acidanthera/VirtualSMC/pull/86) |
| `09–10` | `WhateverGreen.kext` + `CASyncFix.kext` | `25.0.0–25.99.99` | [trungkiengrxer/CASyncFix](https://github.com/trungkiengrxer/CASyncFix) | [Fork](https://github.com/aleramosdev/CASyncFix) |
| `13–20` | `RestrictEvents`、`FeatureUnlock`、`HibernationFixup`、`NVMeFix`、`BrightnessKeys`、`XHCI-unsupported`、`IntelBluetoothFirmware`、`BlueToolFixup` | `21.0.0+` | [Acidanthera](https://github.com/acidanthera) / [OpenIntelWireless](https://github.com/OpenIntelWireless) | 上游原版 |
| `21–22` | `BTLEAdvFixup.kext` + `ForbiddenItlwm.kext` | `25.0.0–25.99.99` | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | [Fork](https://github.com/aleramosdev/ForbiddenItlwm) · [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177) |
| `23–24` | `RealtekCardReader.kext` + `RealtekCardReaderFriend.kext` | 全部 | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) | [Fork](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) · [PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67) |
| `25–28` | `VoodooI2C.kext`（含 `Services`、`GPIO`、`Input`） | 全部 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | [Fork](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) · [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604) |
| `29` | `VoodooI2CHID.kext` | 全部 | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | [Fork](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) · [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91) |
| `30–31` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | 全部 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | [Fork](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) · [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70) |
| `32` | `IOAudioHDA.kext` | 全部 | [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA) | [Fork](https://github.com/aleramosdev/IOAudioHDA) · [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13) |
| `33–34` | `S0ixStandby.kext` + `DeepIdleInputWake.kext` | `20.0.0–25.99.99` | [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) | [Fork](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) |
| `35` | `SharedCacheWire.kext` | `25.0.0–25.99.99` | [trungkiengrxer/SharedCacheWire](https://github.com/trungkiengrxer/SharedCacheWire) | [Fork](https://github.com/aleramosdev/SharedCacheWire/tree/fix/skip-non-shared-cache-vnodes) · [PR #1](https://github.com/trungkiengrxer/SharedCacheWire/pull/1)（**必须位于最后**） |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 6. 各子系统深度修改说明

<p align="center">
  <img src="assets/keyboard-abnt2-fn.svg" alt="Dell Latitude 7410 ABNT2 ISO Apple Fn Keymap" width="100%" />
</p>

- **Wi-Fi 6 与蓝牙（`ForbiddenItlwm` [PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177)、`BTLEAdvFixup`）：** 内置默认参数无需 `boot-args`，AX201 Wi-Fi Direct (P2P/Miracast) 固件引擎，生命周期/retain/SysAssert 修复，原子计数器与 `0x202d` 自动重试。
- **高清音频（`IOAudioHDA` [PR #9](https://github.com/chris1111/IOAudioHDA/pull/9) · [PR #10](https://github.com/chris1111/IOAudioHDA/pull/10) · [PR #11](https://github.com/chris1111/IOAudioHDA/pull/11) · [PR #12](https://github.com/chris1111/IOAudioHDA/pull/12) · [PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)）：** MSI/IOC DMA 硬件中断与无锁 seqlock，44.1–192 kHz 16/24-bit 与 24-bit 热插拔修复，Dell ALC295 Dual-ADC 适配，唤醒恢复 HDMI，EAPD 防爆音与 500 ms 耳机孔防抖。
- **触控板与触控屏（`VoodooI2C` [PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604)、`VoodooI2CHID` [PR #89](https://github.com/VoodooI2C/VoodooI2CHID/pull/89) · [PR #90](https://github.com/VoodooI2C/VoodooI2CHID/pull/90) · [PR #91](https://github.com/VoodooI2C/VoodooI2CHID/pull/91)）：** 无需 `-vi2c-force-apic` 直接启用硬件 APIC (`>0x2f`)；`readI2C`/`interruptOccured` 改用 `runAction`；将短 HID 报告补零至 `wMaxInputLength - 2`（彻底修复 ELAN900C `TPL0` 触控屏）；扫描所有触控槽位；S3/`_PS0` 唤醒修复。
- **键盘（`VoodooPS2` [PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)）：** ISO 布局配置（`Insert`/`Menu` → Apple `Fn 0x3f`），`Fn+E`/`Fn+Backspace`/`Fn+方向键`，以及 6 项 i8042/睡眠内核稳定性修复。
- **电源管理、图形与睡眠：** 修复 `RealtekCardReader` 中反转的 L1SS/CLKREQ 条件（`&&` → `||`，[PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)）解锁 C8/C10；`SMCDellSensors`（[PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)）减少约 75% SMI 并支持 Tahoe；`CASyncFix` + `SharedCacheWire` 修复 Liquid Glass 掉帧；`S0ixStandby` + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml` 利用原生 `PEPD` (`PNP0D80`) 实现 S0ix。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 7. 完整 ACPI SSDT 参考

`SSDT-PLUG`、`SSDT-EC-USBX`、`SSDT-AWAC`、`SSDT-XOSI`、`SSDT-GPI0`、`SSDT-I2C`、`SSDT-PNLF`、`SSDT-SBUS-MCHC`、`SSDT-ALSD`、`SSDT-GPRW`、`SSDT-FixShutdown`、`SSDT-DMAC-XSPI`、`SSDT-XHUB` 与 `SSDT-DEEPIDLE`。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 8. 睡眠模式：原生 ACPI S3 与实验性 S0ix (Modern Standby)

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0 networkoversleep 0 lidwake 1
```

如需随时切回经典 **原生 ACPI S3**，只需在 `EFI/OC/config.plist` 中禁用 `SSDT-DEEPIDLE.aml`、`S0ixStandby.kext` 和 `DeepIdleInputWake.kext` 即可。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 9. Dell Latitude 7410 完整 BIOS 设置

- **开启：** UEFI、SATA AHCI、Thunderbolt (*No Security* / *User Authorization*)、音频/摄像头/SD 卡、SpeedStep、C-States、TurboBoost、HyperThread、Virtualization/VT-d。
- **关闭：** Secure Boot、Intel SGX、TPM 2.0、Absolute/Computrace、Wake on AC/LAN/Dock、**Block Sleep (S3 State) = Disabled**。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 10. 安装步骤、GenSMBIOS 与开机验证命令

1. 从 **[GitHub Releases](../../releases)** 下载 **`Dell-Latitude-7410-EFI.zip`** 并解压至 FAT32 EFI 分区。
2. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成您自己的 **`MacBookPro16,2`** 三码（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 已脱敏）。
3. 重启并重置一次 NVRAM，开机后可用以下命令验证：
```bash
kextstat | grep -E "CASyncFix|SharedCacheWire|ForbiddenItlwm|BTLEAdvFixup|IOAudioHDA|VoodooI2C|PS2|SMCDell|Realtek|S0ix|DeepIdle"
nvram boot-args
ioreg -rd1 -c IOPMrootDomain | grep -E "IOSleepSupported|IOPMDeepIdleSupported"
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 11. 常见问题解答 (FAQ)

- **使用美式 ANSI 键盘而非 ISO 键盘：** 在 `VoodooPS2Keyboard.kext/Contents/Info.plist` → `Platform Profile -> Default` 中将 `Use ISO layout keyboard` 改为 `<false/>`。
- **iMessage / iCloud 无法登录：** 请确保已使用 `GenSMBIOS` 替换占位序列号（`C02XXXXXXXXX`）。
- **切回 S3 睡眠：** 在 `config.plist` 中禁用 `SSDT-DEEPIDLE.aml`、`S0ixStandby.kext` 与 `DeepIdleInputWake.kext`。

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 12. 致谢

[Acidanthera](https://github.com/acidanthera) · [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) · [chris1111](https://github.com/chris1111/IOAudioHDA) · [VoodooI2C Team](https://github.com/VoodooI2C) · [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) · [trungkiengrxer](https://github.com/trungkiengrxer) · [labrouss](https://github.com/labrouss/S0ixStandby) · [OpenIntelWireless](https://github.com/OpenIntelWireless)

> [!TIP]
> **v1.0.2 新特性：** 通过精简 RMRR 后的 `SSDT-DMAR.aml`（`104 B`，保留双 DRHD `0xFED90000`/`0xFED91000`，`DisableIoMapper = False`）启用原生 **Intel VT-d（`AppleVTD` / IOMMU）**，为 `IOAudioHDA` 增加 **`AppleVTDDeviceMapper`** 支持（[PR #13](https://github.com/chris1111/IOAudioHDA/pull/13)）与 `ICISBusy` 恢复 + Power Well 2 防护（[PR #9](https://github.com/chris1111/IOAudioHDA/pull/9)），实现 S3/S4 唤醒后音频 100% 正常。

## 实机硬件基准测试 (Benchmarks)

<p align="center"><img src="assets/benchmarks-dashboard.svg" alt="Benchmarks" width="100%" /></p>

> 📊 **CPU (`2,253 MB/s` AES-256 / `4.09×` 8T) · 内存 (`10.35 GB/s` STREAM) · 固态硬盘 (`2,045 MB/s` 读 / `1,537 MB/s` 写) · 核显 (`Metal 3` + QuickSync H.264/HEVC) · Wi-Fi (`401.8 Mbps` 下载) · `AppleVTD` (`0` 错误)：** 完整报告见 **[`BENCHMARKS.md`](BENCHMARKS.md)**。
