# Changelog

## v1.6.5 (2026-12-27)

- Runtime hardening: statically linked C/C++ runtime in the player and compatibility engine, removing redundant VC++ DLLs from the install root for a smaller installer and reduced DLL hijacking surface.
- Full-package Ed25519 integrity & encrypted model vault: expanded signed manifest covering all executables, critical runtime DLLs, ffmpeg binaries, and sealed AI model assets decrypted strictly in memory with secure zeroization.
- Stronger licensing & trial protection: upgraded asymmetric licensing and challenge-response trial verification. Licensing policy remains unchanged: playback free forever offline, 7-day automatic full-feature free trial, paid thereafter ($19.90/mo or $199 99-year offline).
- Streamlined 100% offline Smart Enhance: removed the optional external VLM advisor UI, prompts, and endpoint settings while keeping the built-in zero-VRAM 14-defect physics quality engine and 4 open-source GPU restoration models.

## v1.6.3 (2026-12-25)

- Unified bilingual (English / Chinese) Windows 10/11 x64 release with bundled VC++ runtime and automatic OpenGL fallback.
- Encrypted and hidden offline AI enhancement model storage (`_internal\.cache_data`).
- Improved direct playback compatibility across proprietary CCTV/DVR/NVR and H.264/HEVC surveillance containers.
- Updated trial & licensing flow:
  - Free forever offline playback (62+ formats, multi-view grid, zoom, A–B marking, frame stepping).
  - Free 1-month trial for MP4 export, batch queue, 9 classic filters, Adaptive Smart Enhance, and GPU Generative Enhancement (online activation + online check on every startup, no 10-second export cap).
  - Paid plans via Creem.io: Monthly Subscription (`$19.90 USD/mo`, online check every startup) or 99-Year License (`$199 USD` one-time, offline forever after one-time activation).
- Signed with Certum OV (`AC36FB061FAAA21F18B40F8CFEFB4633EED9C497`, RFC3161 timestamp).
- Verified SHA-256: `d76491ed66b55887465b9eab2e41257fd05b7c0482e1bbe0e0a6ba7c040a1655` (`252,163,232` bytes).
