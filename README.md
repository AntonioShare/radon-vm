# Radon VM — Local Android 13 Virtual Phone (No Root, 2.5 MB)

[![Direct APK](https://img.shields.io/badge/Direct%20APK-v1.2.12%20(2.5%20MB%2C%20GMS--Free)-7C3AED)](https://radonos.online/download/android)
[![Google Play](https://img.shields.io/badge/Google%20Play-v1.2.10-01875F?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=dev.radonos.play)
[![Android](https://img.shields.io/badge/Host-Android%2010–16%20(arm64)-3DDC84?logo=android&logoColor=white)](https://radonos.online/android/)
[![Guest](https://img.shields.io/badge/Guest-Android%2013-09090B)](https://radonos.online/)

> Run a complete, isolated **Android 13** virtual phone **100% locally** on your Android 10–16 (64-bit `arm64-v8a`) device from a **2.5 MB** ad-free installer — **zero root, zero bootloader unlock, zero Shizuku, zero wireless ADB/PC setup**.

*中文用户请参见下方 [中文说明](#中文说明)。*

## Official Links

- **Website**: https://radonos.online/ (EN) · https://radonos.online/zh/ (ZH)
- **Direct APK Download (`v1.2.12`, 2.5 MB, GMS-free)**: https://radonos.online/download/android
- **Verified SHA-256 (`v1.2.12`, Build 33)**: `96da06023bd8cc986b36e4e6fed277962792fff26016333a905795216147e398`
- **Google Play Store (178 regions, `v1.2.10`)**: https://play.google.com/store/apps/details?id=dev.radonos.play
- **2026 Comparison (vs VMOS Pro / Virtual Master / Cloud Phones)**: https://radonos.online/compare/
- **Complete FAQ (14 Q&As)**: https://radonos.online/faq/
- **Product Hunt**: https://www.producthunt.com/products/radon-vm
- **XDA Forums Thread**: https://xdaforums.com/t/4813604/
- **iOS / iPadOS Private Beta Waitlist (no jailbreak, no JIT)**: https://radonos.online/ios/#waitlist

## What's New in `v1.2.12` (Build 33, Direct APK)

- **Modern Chromium & Skia-Vulkan Compatibility**: Full `AppZygote` isolation support plus end-to-end Vulkan `VK_KHR_sampler_ycbcr_conversion` and `VK_KHR_external_semaphore_fd` bridging — fixes crashes in latest Chrome / Chromium and modern Skia-Vulkan apps across both Qualcomm **Adreno** and Huawei **Maleoon** GPUs.
- **Checkout & Runtime Hardening**: Clearer Alipay & WeChat Pay VPN reminder on Direct checkout, hardened host bridge lifecycle, and improved `ashmem`/`memfd` sealing compatibility.

## Key Specifications (`v1.2.12`, Build 33)

| Spec | Value |
| --- | --- |
| Package Name | `dev.radonos.play` |
| Host Requirements | Android 10–16 (64-bit `arm64-v8a`), ≥ 2.0 GB free storage per space |
| Guest OS | Isolated Android 13 desktop (on-demand encrypted image, HTTP Range resume + SHA-256 verified) |
| Installer Size | 2.5 MB (`2,618,963` bytes, Direct GMS-free APK) / ~3.2 MB (Google Play) |
| Root / PC / ADB | Not required |
| Graphics | Hardware Vulkan pass-through (up to 120Hz) + OpenGL ES compatibility mode |
| App Cloning | Built-in host app cloner (native Split APKs support) + local `.apk` import |
| Multitasking | Draggable floating Picture-in-Picture (PiP) window |
| Ads / Account | Zero ads · No account required · Zero third-party ad-tracking SDKs |

## Radon VM vs Traditional Local VMs vs Cloud Phones

| Dimension | Radon VM (v1.2.12) | Traditional VMs (VMOS Pro / Virtual Master) | Cloud Phones |
| --- | --- | --- | --- |
| APK Size | **2.5 MB** (Direct) | Typically 50–150+ MB | 20–60 MB client |
| Guest Android | **Android 13** | Often Android 7–12 | Remote Android 10–14 |
| Root / ADB Setup | **None** | Often requires Wireless ADB on Android 12+ | None |
| Execution & Privacy | **100% local** | Local on-device | Remote server stream |
| Graphics | **Hardware Vulkan up to 120Hz** | Commonly 60Hz | Video bitrate limited |
| Ads & Account | **Zero ads · No login** | Login / ad tiers common | Account & monthly rental |

## Feedback & Bug Reports

Please open a [GitHub Issue](../../issues) with your device model, Host Android version, edition (`Google Play` or `Direct APK`), and reproduction steps.

---

## 中文说明

**Radon VM** 是一款免 Root、零广告的轻量级本地 **Android 13** 虚拟手机应用（官网免 GMS 直装包仅 **2.5 MB**），支持 **Android 10–16（64 位 `arm64-v8a`）** 手机。

### `v1.2.12`（Build 33，官网直装版）更新日志

- **现代 Chrome / Chromium 与 Skia-Vulkan 完整兼容**：补齐 `AppZygote` 隔离进程兼容与 Vulkan `VK_KHR_sampler_ycbcr_conversion`、`VK_KHR_external_semaphore_fd` 全链路桥接，已在骁龙 **Adreno** 与华为 **Maleoon** GPU 上实机验证通过。
- **稳定性与支付体验优化**：优化直装版收银台支付宝 / 微信支付 VPN 提醒、加固宿主机桥接生命周期并提升 `ashmem`/`memfd` 兼容性。

### 官方链接

- **官网首页**：https://radonos.online/zh/
- **官网直装 APK（`v1.2.12`，2.5 MB，100% 免 GMS）**：https://radonos.online/download/android
- **SHA-256 校验值 (`v1.2.12`, Build 33)**：`96da06023bd8cc986b36e4e6fed277962792fff26016333a905795216147e398`
- **Google Play 商店下载（全球 178 个地区）**：https://play.google.com/store/apps/details?id=dev.radonos.play
- **2026 客观横评（对比 VMOS Pro / Virtual Master / 云手机）**：https://radonos.online/zh/compare/
- **完整常见问题（14 问详答）**：https://radonos.online/zh/faq/
- **iOS 封闭内测预约（免越狱、免 JIT）**：https://radonos.online/zh/ios/#waitlist

> 说明：本仓库仅用于官方文档、参数对比、版本说明与用户反馈收集，不包含应用源码。
