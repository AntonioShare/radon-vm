# Changelog

All notable public release changes for **Radon VM (Android)** (`dev.radonos.play`).

## v1.2.12 (Build 33, Direct APK) — 2027-01-02

- **Modern Chromium & Skia-Vulkan Compatibility**: Full `AppZygote` isolation support plus end-to-end Vulkan `VK_KHR_sampler_ycbcr_conversion` and `VK_KHR_external_semaphore_fd` bridging. Verified on both Qualcomm Adreno and Huawei Maleoon GPUs with zero GPU process restarts on latest Chrome / Chromium.
- **Direct APK**: 2.5 MB (`2,618,963` bytes), 100% GMS-free (`SHA-256: 96da06023bd8cc986b36e4e6fed277962792fff26016333a905795216147e398`).

## v1.2.11 (Build 32, Direct APK) — 2027-01-01

- **Checkout & Runtime Hardening**: Added Alipay & WeChat Pay VPN reminder in Direct checkout, hardened host bridge lifecycle and restart stability, and improved `ashmem`/`memfd` sealing compatibility.
- **Direct APK**: `SHA-256: e838a1bf9efa9363225024cfb61471edf099fb8f82ceeadb8359694cc46271c8`.

## v1.2.10 (Build 31) — 2026-12-27

- **Download Reliability**: Moved Android 13 system image staging to `noBackupFilesDir`, added HTTP Range auto-resume with exponential backoff on transient network drops, and added localized low-storage guidance.
- **GPU & Runtime Stability**: Hardened GPU daemon lifecycle checks and Android 12–16 compatibility.
- **Distribution**: Live on Google Play (178 regions) and as a 2.4 MB 100% GMS-free Direct APK (`SHA-256: cd82cac62bf1328133d54c10e2a0d491613aa644232e8cdf3af600044ebf49ea`).
