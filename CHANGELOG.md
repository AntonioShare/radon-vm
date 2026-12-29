# Changelog

All notable public release changes for **Radon VM (Android)** (`dev.radonos.play`).

## v1.2.10 (Build 31) — 2026-12-27

- **Download Reliability**: Moved Android 13 system image staging to `noBackupFilesDir`, added HTTP Range auto-resume with exponential backoff on transient network drops, and added localized low-storage guidance.
- **GPU & Runtime Stability**: Hardened GPU daemon lifecycle checks and Android 12–16 compatibility.
- **Distribution**: Live on Google Play (178 regions) and as a 2.4 MB 100% GMS-free Direct APK (`SHA-256: cd82cac62bf1328133d54c10e2a0d491613aa644232e8cdf3af600044ebf49ea`).
