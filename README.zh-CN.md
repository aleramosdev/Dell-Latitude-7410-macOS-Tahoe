# Dell Latitude 7410 — macOS Tahoe (26.x) OpenCore EFI

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>简体中文</strong>
</p>

> [!IMPORTANT]
> **请仅从 [GitHub Releases](../../releases) 下载可直接使用的 `EFI` 文件夹。**
> `main` 分支仅保留多语言说明文档（无多余文件）。Release 压缩包中**仅包含干净且已脱敏的 `EFI/` 文件夹**。

---

## 硬件配置

| 组件 | 型号 / 详情 | 状态 |
| :--- | :--- | :--- |
| **笔记本** | Dell Latitude 7410 (Comet Lake-U) | 完整支持 |
| **处理器** | Intel Core i7-10610U (4核8线程) | 原生 XCPM + `CPUFriend` |
| **核显** | Intel UHD Graphics (仿冒 `0x3E9B` / UHD 630) | Metal + QuickSync + `CASyncFix` + `SharedCacheWire` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | 原生 `IO80211Family` (`ForbiddenItlwm` + AWDL + Miracast P2P) |
| **蓝牙** | Intel AX201 Bluetooth 5.1 (`8087:0026`) | 正常 + 接力/隔空投送 (`BTLEAdvFixup`) |
| **声卡** | Realtek ALC295 + Intel HDMI 音频 | 原生 `IOAudioHDA` (MSI/IOC, 192 kHz, Dual-ADC, HDMI) |
| **触控板** | ELAN0670 I2C-HID Precision Touchpad (`TPD1`) | 原生多点触控手势 (`VoodooI2C` APIC 模式) |
| **触控屏** | ELAN900C I2C-HID Touchscreen (`TPL0`) | 原生直接触控 (`VoodooI2CHID` 短报告补零修复) |
| **键盘** | 内置 PS/2 键盘 (ABNT2 ISO) | 原生 + Apple `Fn` (`0x3f`) 组合键 (`VoodooPS2`) |
| **读卡器** | Realtek RTS525A PCIe SD 读卡器 | 正常 + PCIe L1.1/L1.2 C-State 修复 (`RealtekCardReader`) |
| **传感器 / 风扇** | Dell SMM 温度与风扇控制 | 正常 + 低 SMI 轮询 (`SMCDellSensors`) |
| **睡眠** | 原生 ACPI S3 & 实验性 S0ix (Deep Idle) | 正常 (`S0ixStandby` + `DeepIdleInputWake`) |
| **测试系统** | **macOS Tahoe 26.7.3** (Build `25G342`) | 稳定 |
| **SMBIOS** | `MacBookPro16,2` | Release 中已清除三码（使用前请重新生成！） |

---

## 极简 `boot-args` 架构

```text
revpatch=sbvmm darkwake=0
```

绝大多数驱动参数已直接编译进自定义 Kext 内部，且均加入**安全模式 (`-x`)** 与 **macOS 安装器 (`root-dmg`)** 保护 (`LiluAPI::AllowNormal`)，确保 OTA 升级不受影响。

---

## 使用的 Kext、自定义分支与上游 Pull Requests

- **Wi-Fi 与蓝牙：** [`ForbiddenItlwm`](https://github.com/aleramosdev/ForbiddenItlwm) ([PR #177](https://github.com/retropineaple/ForbiddenItlwm/pull/177))、`BTLEAdvFixup`、[`IntelBluetoothFirmware`](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)、[`BlueToolFixup`](https://github.com/acidanthera/BrcmPatchRAM)
- **高清音频：** [`IOAudioHDA`](https://github.com/aleramosdev/IOAudioHDA) ([PR #8](https://github.com/chris1111/IOAudioHDA/pull/8)) — MSI/IOC DMA、192 kHz 24-bit、Dell ALC295 Dual-ADC、唤醒后 HDMI 恢复、EAPD 防爆音
- **触控板与触控屏：** [`VoodooI2C`](https://github.com/aleramosdev/VoodooI2C/tree/feat/auto-apic-fallback-zero-bootargs) ([PR #604](https://github.com/VoodooI2C/VoodooI2C/pull/604)) + [`VoodooI2CHID`](https://github.com/aleramosdev/VoodooI2CHID/tree/feat/ptp-wake-and-touchscreen-fixes) ([PR #88](https://github.com/VoodooI2C/VoodooI2CHID/pull/88)) — 无需 `-vi2c-force-apic`、修复 ELAN900C (`TPL0`) 短 HID 报告、`runAction` 与 S3 睡眠修复
- **键盘：** [`VoodooPS2`](https://github.com/aleramosdev/VoodooPS2/tree/feat/dell7410-applefn-and-fixes) ([PR #70](https://github.com/acidanthera/VoodooPS2/pull/70)) — ABNT2 ISO 布局 (`Insert`/`Menu` → Apple `Fn 0x3f`)、`Fn+E`/`Fn+Backspace`/`Fn+方向键`、6 项内核修复
- **图形优化 (macOS Tahoe)：** [`CASyncFix`](https://github.com/aleramosdev/CASyncFix) + [`SharedCacheWire`](https://github.com/aleramosdev/SharedCacheWire)（必须位于 `Kernel -> Add` 最后）+ [`WhateverGreen`](https://github.com/acidanthera/WhateverGreen)
- **电源管理与睡眠：** [`RealtekCardReader`](https://github.com/aleramosdev/RealtekCardReader/tree/feat/rts525a-l1ss-dma-sleep-fixes) ([PR #67](https://github.com/0xFireWolf/RealtekCardReader/pull/67)，修复 L1SS/CLKREQ 解锁 C8/C10)、[`SMCDellSensors`](https://github.com/aleramosdev/VirtualSMC/tree/feat/smcdellsensors-tahoe-smm-fixes) ([PR #86](https://github.com/acidanthera/VirtualSMC/pull/86)，减少约 75% SMI)、[`S0ixStandby`](https://github.com/aleramosdev/S0ixStandby/tree/feat/dell7410-cometlake-s0ix) + `DeepIdleInputWake` + `SSDT-DEEPIDLE.aml`（在 `config.plist` 中禁用即可随时切回经典 S3）
- **Acidanthera 基础驱动：** `Lilu`、`VirtualSMC`、`CPUFriend`、`RestrictEvents`、`FeatureUnlock`、`HibernationFixup`、`NVMeFix`、`BrightnessKeys`、`XHCI-unsupported`

---

## 安装说明

1. 从最新 **[Release](../../releases)** 下载 **`EFI.zip`**。
2. 将 `EFI/` 解压至您的 FAT32 EFI 分区。
3. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成属于您自己的 **`MacBookPro16,2`** 三码（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 已脱敏）并填入 `PlatformInfo -> Generic`。
4. 重启即可使用！
