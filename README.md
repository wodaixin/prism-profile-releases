# PrismProfile Releases

Public binary releases and signed update manifests for **PrismProfile** (Linux x64 & Windows x64).

> Source code is maintained in a private repository. This repository publishes compiled release artifacts, checksums, and update manifests only.

## Published Update Channels

- **Desktop App (Tauri v2 Signed Updater)**:
  `https://github.com/wodaixin/prism-profile-releases/releases/latest/download/latest.json`
- **Standalone CLI / API / MCP Daemon (`prism-server self-update`)**:
  `https://github.com/wodaixin/prism-profile-releases/releases/latest/download/server-latest.json`
- **Fingerprint Asset Pack (Hot-Reloadable)**:
  `https://github.com/wodaixin/prism-profile-releases/releases/download/fingerprint-assets-latest/fingerprint-assets-latest.json`

## Verification

- Desktop updater artifacts (`*.exe`, `*.AppImage`) are signed with Ed25519 (`.sig`) and verified automatically by `prism-desktop` before installation.
- `prism-server` archives and fingerprint asset packs are verified against SHA-256 digests listed in their manifests and `SHA256SUMS.txt`.
