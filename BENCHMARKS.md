# Dell Latitude 7410 — Live Benchmarks & Hardware Verification Report

<p align="center">
  <img src="assets/benchmarks-dashboard.svg" alt="Dell Latitude 7410 Live Benchmarks Dashboard" width="100%" />
</p>

All measurements below were collected live on the real **Dell Latitude 7410** running **macOS Tahoe 26.7.5 (`Build 25G450`)** with **OpenCore 1.0.9 (`REL-109-2026-12-03`)**, **Native Intel VT-d (`AppleVTD`) enabled**, and the EFI published in [GitHub Releases](../../releases).

---

## 1. Test Environment

| Component | Exact Verified Hardware / Software |
| :--- | :--- |
| **Laptop** | Dell Latitude 7410 (`MacBookPro16,2` SMBIOS) |
| **CPU** | Intel Core i7-10610U @ 2.30 GHz Base / 4.90 GHz Turbo (Comet Lake-U, 4 Cores / 8 Threads, XCPM native) |
| **Memory (RAM)** | 16 GB DDR4 @ 2667 MT/s (`2 × 8 GB` Dual-Channel) |
| **NVMe SSD** | ADATA LEGEND 710 — `1.02 TB` (`PCIe Gen3 x4`, `8.0 GT/s`, unified single `APFS` container, TRIM enabled) |
| **GPU / Display** | Intel UHD Graphics 630 (`0x3E9B`, `24 CUs @ 1150 MHz`, **`2048 MB` Dynamic VRAM**, **Metal 3**, `igfxfw=2` Apple GuC, `rps-control`, `enable-hdmi20`, `Skalea v1.0.46`, `CASyncFix 0.9.1`, `WhateverGreen 1.7.2 + PR #131`) · **Native `1:1` Fractional HiDPI (`1.125×`–`1.875×`) + Retina `2.00x` EDID** |
| **macOS / OpenCore** | **macOS Tahoe 26.7.5** (`25G450`) · **OpenCore 1.0.9** (`REL-109-2026-12-03`) · `boot-args: revpatch=sbvmm darkwake=0 casyncflush=0 casyncfreeze=2` |
| **Wi-Fi / BT** | Intel Wi-Fi 6 AX201 (`8086:02f0` / `0x4070`, `ForbiddenItlwm 0.8.0-alpha.2`) + Intel BT 5.1 (`8087:0026`, `BTLEAdvFixup 0.9.15`) |
| **Audio** | Intel Comet Lake-U HDA (`8086:02c8`) + Realtek ALC295 (`0x10ec0295`, `0x1028:09be`) + Intel HDMI (`8086:280b`) via `IOAudioHDA 2.0.0` |
| **Thunderbolt 3** | Intel JHL7540 Titan Ridge 4C (`8086:15EA`/`15EB`) · `SSDT-TB3-TitanRidge.aml` (`601 B`) + `RP05`/`PXSX` `DeviceProperties` + `AppleThunderboltNHIType3` |
| **IOMMU / VT-d** | **Native `AppleVTD` Active** (`SSDT-DMAR.aml` `136 B`, iGPU `RMRR #1` 72 MB preserved, `Flags=0x01`, `DisableIoMapper = False`, `DisableIoMapperMapping = True`) |

---

## 2. Official Geekbench 7.1.2 Benchmarks (Verified Online Results)

All three official **Geekbench 7.1.2 for macOS AVX2** runs were uploaded directly from this **Dell Latitude 7410** running **macOS Tahoe 26.7.5 (`25G450`)** on December 26, 2026:

| Benchmark | Score | Hardware / API | Official Verified Link |
| :--- | :---: | :--- | :--- |
| **Geekbench 7 CPU — Single-Core** | **`1,354`** | Intel Core i7-10610U (4C/8T, AVX2/FMA3/AES-NI) | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **Geekbench 7 CPU — Multi-Core** | **`3,389`** | Intel Core i7-10610U (`2.50×` 15W U-series scaling) | [browser.geekbench.com/v7/cpu/1182548](https://browser.geekbench.com/v7/cpu/1182548) |
| **Geekbench 7 GPU — Metal** | **`4,514`** | Intel UHD Graphics 630 (`2.00 GB` VRAM, Metal 3) | [browser.geekbench.com/v7/gpu/547188](https://browser.geekbench.com/v7/gpu/547188) |
| **Geekbench 7 GPU — OpenCL** | **`3,413`** | Intel UHD Graphics 630 (`24 CUs @ 1150 MHz`, `2.00 GB`) | [browser.geekbench.com/v7/gpu/547209](https://browser.geekbench.com/v7/gpu/547209) |

### Geekbench 7.1.2 — CPU Sub-Scores (`#1182548`)

| Workload | Single-Core | Multi-Core |
| :--- | ---: | ---: |
| **Navigation** | `1,863` (`10.3 routes/sec`) | — |
| **Ray Tracer** | `1,563` (`438.9 Ksamples/sec`) | **`5,056`** (`1.42 Msamples/sec`) |
| **Structure from Motion** | `1,559` (`28.2 Kpixels/sec`) | — |
| **Video Player** | `1,478` (`156.2 FPS`) | — |
| **Audio Encoder** | `1,460` (`2.03 Msamples/sec`) | — |
| **PDF Viewer** | `1,435` (`64.4 Mpixels/sec`) | — |
| **Video Encoder** | `1,391` (`50.6 FPS`) | — |
| **Photo Editor** | `1,380` (`25.4 images/sec`) | `2,868` (`52.7 images/sec`) |
| **Game Physics** | `1,374` (`55.6 FPS`) | — |
| **Clang** | `1,312` (`7.10 Klines/sec`) | **`3,820`** (`20.7 Klines/sec`) |
| **File Compression** | `1,228` (`174.7 MB/sec`) | `3,374` (`480.1 MB/sec`) |
| **Text Processing** | `1,210` (`71.4 pages/sec`) | `3,277` (`193.4 pages/sec`) |
| **HDR** | `1,185` (`71.6 Mpixels/sec`) | `2,501` (`151.1 Mpixels/sec`) |
| **Asset Compression** | `1,169` (`26.0 MB/sec`) | `3,031` (`67.3 MB/sec`) |
| **HTML5 Browser** | `1,167` (`14.6 pages/sec`) | — |
| **Photo Library** | `1,092` (`3.74 images/sec`) | **`3,745`** (`12.8 images/sec`) |

### Geekbench 7.1.2 — GPU Sub-Scores (`Metal #547188` vs. `OpenCL #547209`)

| Workload | Metal (`4,514`) | OpenCL (`3,413`) |
| :--- | ---: | ---: |
| **Super Resolution** | **`9,002`** (`16.6 Kimages/sec`) | `4,282` (`7.90 Kimages/sec`) |
| **Background Blur** | **`7,073`** (`18.3 images/sec`) | `3,866` (`9.98 images/sec`) |
| **Face Tracking** | **`7,062`** (`8.76 images/sec`) | `2,999` (`3.72 images/sec`) |
| **Photo Filter** | **`6,203`** (`101.8 pixels/sec`) | `3,078` (`50.5 pixels/sec`) |
| **RAW** | **`5,678`** (`229.5 Mpixels/sec`) | `3,943` (`159.4 Mpixels/sec`) |
| **Horizon Detection** | **`5,131`** (`197.8 Mpixels/sec`) | `4,311` (`166.2 Mpixels/sec`) |
| **Path Tracer** | `3,637` (`6.51 Mpixels/sec`) | **`3,995`** (`7.16 Mpixels/sec`) |
| **Video Filter** | `3,412` (`924.8 Mpixels/sec`) | `3,159` (`856.4 Mpixels/sec`) |
| **Feature Matching** | `3,390` (`6.40 Mpixels/sec`) | `2,854` (`5.39 Mpixels/sec`) |
| **Particle Physics** | `2,237` (`401.1 FPS`) | **`3,127`** (`560.6 FPS`) |
| **Fluid Simulation** | `2,072` (`30.5 FPS`) | **`2,500`** (`36.8 FPS`) |

> **Key Takeaway:** On Intel UHD 630 (`24 CUs @ 1150 MHz`, `2048 MB` VRAM), **Metal 3 outperforms OpenCL by +32.3%** (`4,514` vs `3,413`), with more than **2× throughput** in *Super Resolution*, *Face Tracking*, and *Photo Filter*.

---

## 3. Low-Level CPU Benchmarks (`Intel Core i7-10610U`, 4C / 8T)

### OpenSSL 3.6.5 Hardware-Accelerated Crypto (`openssl speed -seconds 2 -multi 8`)

| Algorithm | 16 B | 64 B | 256 B | 1 KB | 8 KB | 16 KB |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **AES-256-CBC (8 threads, AES-NI)** | 1,526.6 MB/s | **2,516.2 MB/s** | 2,375.4 MB/s | 1,494.6 MB/s | 731.5 MB/s | **2,253.0 MB/s** |
| **SHA-256 (8 threads)** | 50.6 MB/s | 114.5 MB/s | 357.8 MB/s | 660.0 MB/s | 820.8 MB/s | **942.7 MB/s** |

### Scalar Double-Precision FPU Scaling (`clang -O3 -pthread`, 250M iters/thread)

| Test | Elapsed Time | Throughput | Multi-Core Scaling |
| :--- | ---: | ---: | ---: |
| **Single-Core (1 thread)** | `1.210 s` | `1.03 GFLOPS` | `1.00×` |
| **Multi-Core (8 threads)** | `2.364 s` | `4.23 GFLOPS` | **`4.09×`** |

### Sustained 30-Second All-Core CPU Thermal & Power-Limit Stress Test (8 Threads, `-O3 -march=native` AVX/FMA)

| Time Window | Throughput (`M iters/s`) | Intel XCPM Power / Thermal Phase |
| :--- | ---: | :--- |
| **0–5 s** | `1,164.7 M/s` | PL2 Turbo Boost ramp |
| **5–10 s** | `1,277.6 M/s` | PL2 Turbo Boost sustained |
| **10–15 s** | **`1,493.6 M/s`** | Peak PL2 all-core Turbo |
| **15–20 s** | `1,005.2 M/s` | Smooth PL2 → PL1 TDP handoff |
| **20–25 s** | `694.0 M/s` | PL1 15 W sustained floor (fan ramping) |
| **25–30 s** | **`934.4 M/s`** | Fan cooled & stabilized above PL1 floor |

- **Post-Stress `pmset -g therm`:** `CPU_Speed_Limit = 100`, `CPU_Scheduler_Limit = 100`, `CPU_Available_CPUs = 8`, **zero thermal warnings / zero performance warnings**.
- **Battery Pack Temperature (`AppleSmartBattery`):** **`29.3 °C`** before and after full 30 s all-core AVX/FMA stress (`0` panics, `0` `AppleVTD` faults).

---

## 3. Memory (RAM) Benchmarks (`16 GB` — `2 × 8 GB DDR4 @ 2667 MHz`)

Measured using a compiled C STREAM kernel (`clang -O3`, `384 MB` working set — 48× larger than the 8 MB L3 cache — to guarantee true DDR4 DRAM bandwidth, best of 5 passes, single-threaded):

| STREAM Kernel | Single-Thread (384 MB) | 8-Thread Dual-Channel Peak (768 MB) |
| :--- | ---: | ---: |
| **Triad** (`a[i] = b[i] + s * c[i]`) | `8.91 GB/s` | **`15.47 GB/s`** |
| **Copy** (`c[i] = a[i]`) | `10.35 GB/s` | **`14.25 GB/s`** |
| **Scale** (`b[i] = s * c[i]`) | `8.10 GB/s` | — |
| **Idle Memory Free** | **`81%`** | Verified via `memory_pressure` (`SharedCacheWire` PR #1 active) |

---

## 4. NVMe SSD Benchmarks (`ADATA LEGEND 710` 1.02 TB, Unified APFS)

Measured on the live `1.0 TB` unified APFS container (`/dev/disk0s2`, `PCIe Gen3 x4` `8.0 GT/s`) with **`F_NOCACHE`** enabled (bypassing the macOS Unified Buffer Cache) and **`F_FULLFSYNC`** on writes:

| Workload | Block Size / Payload | Measured Performance |
| :--- | :--- | ---: |
| **Sequential Read** (`F_NOCACHE`) | `4 MiB` × 256 (`1,024 MiB`) | **`2,045.3 MB/s`** |
| **Sequential Write** (`F_NOCACHE + F_FULLFSYNC`) | `4 MiB` × 256 (`1,024 MiB`) | **`1,536.8 MB/s`** |
| **4K Random Read (QD1, `F_NOCACHE`)** | `4 KiB` × 8,000 random `pread()` | **`7,352 IOPS`** (`28.7 MB/s`) |
| **4K Random Read (QD8, 8 threads, `F_NOCACHE`)** | `4 KiB` × 8 concurrent threads (3 s) | **`52,118 IOPS`** (`203.6 MB/s`) |
| **APFS Integrity (`fsck_apfs`)** | All 6 APFS volumes + Sealed System Snapshot | **Exit code `0` (100% OK)** |

---

## 5. GPU & Hardware Video Acceleration (`Intel UHD Graphics 630`, `Metal 3`)

Measured via native Objective-C **Metal 3** compute shader (`1,048,576` threads × 64 FMA ops × 20 dispatches) and **Apple VideoToolbox** hardware encoder sessions (`1920 × 1080`, `kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange`):

| Metric | Verified Result |
| :--- | :--- |
| **Metal Device** | `Intel(R) UHD Graphics 630` (**Metal 3**, Unified Memory = `YES`, **`2048 MB`** Max Working Set, **`igfxfw=2`** Apple GuC + **`rps-control`**) |
| **Metal 3 FP32 Compute (`saxpy` FMA64)** | **`96.4 GFLOPS`** (`1.39 ms` per 1M-thread dispatch — **3.60×** faster than `26.8 GFLOPS` baseline) |
| **4K Retina Blit (`60× 3840×2160 BGRA8`, `1.85 GB`)** | **`8.26 ms/frame`** (`3.74 GB/s`, 0 GPU recoveries, 0 bit errors across 512 MB IOMMU DMA) |
| **VideoToolbox QuickSync H.264 (1080p)** | **`hw_quicksync = YES`** (Hardware Accelerated) |
| **VideoToolbox QuickSync HEVC / H.265 (1080p)** | **`hw_quicksync = YES`** (Hardware Accelerated) |
| **Internal eDP Panel** | `1920 × 1080` FHD + native `PNLF` brightness + `CASyncFix` Liquid Glass smoothness |

---

## 6. Wi-Fi & Network Benchmarks (`Intel AX201` — `ForbiddenItlwm` + `AppleVTD`)

Measured via `SPAirPortDataType`, ICMP ping (10 packets), and Apple's native **`networkQuality -s`**:

| Metric | Verified Result |
| :--- | :--- |
| **PHY / Channel** | **`802.11ac`** · Channel `149` (`5 GHz`, `80 MHz`) · **`867 Mbps`** TX Rate |
| **DMA Mapper (`AppleVTD`)** | `ItlwmDMAMapper = "device"` (`ItlwmDMARevision = "tahoe-vtd-1"`) |
| **Downlink Capacity (`networkQuality -s`)** | **`401.792 Mbps`** (`585 RPM` Downlink Responsiveness) |
| **Uplink Capacity (`networkQuality -s`)** | **`89.878 Mbps`** (`96 RPM` Uplink Responsiveness) |
| **Internet Latency (`1.1.1.1`, 10 pkts)** | **`19.454 ms` avg** (`17.225` min / `22.564` max / **`1.433 ms` stddev**, **`0.0%` loss**) |
| **Local Gateway Ping (10 pkts)** | `3.059 ms` min / **`0.0%` packet loss** |

---

## 7. Audio, `AppleVTD`, Sleep/Wake & Peripherals Verification

### `IOAudioHDA 2.0.0+` — Boot vs. Post-S3 Wake Register Proof
Verified across **2 consecutive S3 sleep/wake cycles** (`16:44:29` and `16:45:58`) with **`AppleVTD`** active:

```text
IOAudioHDABootRegs = pci=0406 tc=00 cg=ff devc=2000 gctl=01 icis=02 sd=040000 lpib=0 | afg=00 dac(p=00 a=57 s=00 f=0031) pin14(p=00 c=40 e=02 a=00)
IOAudioHDAWakeRegs = pci=0406 tc=00 cg=ff devc=2000 gctl=01 icis=02 sd=040000 lpib=0 | afg=00 dac(p=00 a=57 s=00 f=0031) pin14(p=00 c=40 e=02 a=00)
```

| Subsystem | Live Verification Status |
| :--- | :--- |
| **Intel VT-d (`AppleVTD`)** | ✅ Active (`id 0x100000138`, 2× DRHD in MSI, **0 kernel faults**) |
| **HD Audio (`IOAudioHDA`)** | ✅ `IOAudioHDADMAMapper = "device"`, `MSI (IOC)`, `SampleOffset = 256`, 24-bit 48 kHz, **bit-for-bit identical after S3 wake**, `afplay` clean |
| **Bluetooth (`BTLEAdvFixup` + `SharedCacheWire` PR #1)** | ✅ `bluetoothd` stable (`0` crashes across sleep/wake), AirDrop / Handoff working |
| **Thunderbolt 3 (`AppleThunderboltNHIType3`)** | ✅ Active under native `AppleVTD` IOMMU DMA protection |
| **SD Card Reader (`RealtekRTS525AController`)** | ✅ Active with `IODMACommandPool` (IOMMU-safe) & Package C8/C10 unlocked |
| **Touchpad (`TPD1`) & Touchscreen (`TPL0`)** | ✅ Direct hardware APIC (`0x33` / `0x5F`) without `-vi2c-force-apic`, native direct touch |
| **Sleep / Wake (S3 + S4 Safe Sleep)** | ✅ `~1.08 s` battery S3 wake, S4 Safe Sleep verified (`HibernateMode = Auto`) |
| **Battery Telemetry** | `528` cycles · `3,159 mAh` full charge capacity · `100%` charged |
