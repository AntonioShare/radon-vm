# Radon VM — Local Android 13 Virtual Phone (No Root, 2.4 MB)

[![Google Play](https://img.shields.io/badge/Google%20Play-v1.2.10-01875F?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=dev.radonos.play)
[![Direct APK](https://img.shields.io/badge/Direct%20APK-2.4%20MB%20(GMS--Free)-7C3AED)](https://radonos.online/download/android)
[![Android](https://img.shields.io/badge/Host-Android%2010–16%20(arm64)-3DDC84?logo=android&logoColor=white)](https://radonos.online/android/)
[![Guest](https://img.shields.io/badge/Guest-Android%2013-09090B)](https://radonos.online/)

> Run a complete, isolated **Android 13** virtual phone **100% locally** on your Android 10–16 (64-bit `arm64-v8a`) device from a **2.4 MB** ad-free installer — **zero root, zero bootloader unlock, zero Shizuku, zero wireless ADB/PC setup**.

*中文用户请参见下方 [中文说明](#中文说明)。*

## Official Links

- **Website**: https://radonos.online/ (EN) · https://radonos.online/zh/ (ZH)
- **Google Play Store (178 regions)**: https://play.google.com/store/apps/details?id=dev.radonos.play
- **Direct APK Download (2.4 MB, GMS-free)**: https://radonos.online/download/android
- **Verified SHA-256 (`v1.2.10`)**: `cd82cac62bf1328133d54c10e2a0d491613aa644232e8cdf3af600044ebf49ea`
- **2026 Comparison (vs VMOS Pro / Virtual Master / Cloud Phones)**: https://radonos.online/compare/
- **Complete FAQ (14 Q&As)**: https://radonos.online/faq/
- **Product Hunt**: https://www.producthunt.com/products/radon-vm
- **XDA Forums Thread**: https://xdaforums.com/t/4813604/
- **iOS / iPadOS Private Beta Waitlist (no jailbreak, no JIT)**: https://radonos.online/ios/#waitlist

## Key Specifications (`v1.2.10`, Build 31)

| Spec | Value |
| --- | --- |
| Package Name | `dev.radonos.play` |
| Host Requirements | Android 10–16 (64-bit `arm64-v8a`), ≥ 2.0 GB free storage per space |
| Guest OS | Isolated Android 13 desktop (on-demand encrypted image, HTTP Range resume + SHA-256 verified) |
| Installer Size | 2.4 MB (Direct GMS-free APK) / ~3.2 MB (Google Play) |
| Root / PC / ADB | Not required |
| Graphics | Hardware Vulkan pass-through (up to 120Hz) + OpenGL ES compatibility mode |
| App Cloning | Built-in host app cloner (native Split APKs support) + local `.apk` import |
| Multitasking | Draggable floating Picture-in-Picture (PiP) window |
| Ads / Account | Zero ads · No account required · Zero third-party ad-tracking SDKs |

## Radon VM vs Traditional Local VMs vs Cloud Phones

| Dimension | Radon VM (v1.2.10) | Traditional VMs (VMOS Pro / Virtual Master) | Cloud Phones |
| --- | --- | --- | --- |
| APK Size | **2.4 MB** (Direct) | Typically 50–150+ MB | 20–60 MB client |
| Guest Android | **Android 13** | Often Android 7–12 | Remote Android 10–14 |
| Root / ADB Setup | **None** | Often requires Wireless ADB on Android 12+ | None |
| Execution & Privacy | **100% local** | Local on-device | Remote server stream |
| Graphics | **Hardware Vulkan up to 120Hz** | Commonly 60Hz | Video bitrate limited |
| Ads & Account | **Zero ads · No login** | Login / ad tiers common | Account & monthly rental |

## Feedback & Bug Reports

Please open a [GitHub Issue](../../issues) with your device model, Host Android version, edition (`Google Play` or `Direct APK`), and reproduction steps.

---

## 中文说明

**Radon VM** 是一款免 Root、零广告的轻量级本地 **Android 13** 虚拟手机应用（官网免 GMS 直装包仅 **2.4 MB**），支持 **Android 10–16（64 位 `arm64-v8a`）** 手机。

- **官网首页**：https://radonos.online/zh/
- **Google Play 商店下载**：https://play.google.com/store/apps/details?id=dev.radonos.play
- **官网直装 APK（2.4 MB，100% 免 GMS）**：https://radonos.online/download/android
- **SHA-256 校验值 (`v1.2.10`)**：`cd82cac62bf1328133d54c10e2a0d491613aa644232e8cdf3af600044ebf49ea`
- **2026 客观横评（对比 VMOS Pro / Virtual Master / 云手机）**：https://radonos.online/zh/compare/
- **完整常见问题（14 问详答）**：https://radonos.online/zh/faq/
- **iOS 封闭内测预约（免越狱、免 JIT）**：https://radonos.online/zh/ios/#waitlist

> 说明：本仓库仅用于官方文档、参数对比、版本说明与用户反馈收集，不包含应用源码。
