# Tracewind Player (Multi-Format Security Video Player)

Official binary release notes, SHA-256 checksums, and Windows Package Manager (`winget`) manifests for **Tracewind Player** (`Multi-Format Security Video Player` / `多格式安防视频播放器`) — Windows 10/11 x64 desktop software that opens proprietary CCTV/DVR/NVR exports, SVAC video, mislabelled `.mp4` files, and damaged recordings.

> This repository hosts **release documentation, checksums, and WinGet manifests only** (proprietary closed-source desktop application).

## Official Downloads

| Build | Version | Size | Download URL | SHA-256 |
|---|---|---|---|---|
| **Full offline installer (recommended for Store / WinGet / air-gapped PCs)** | `1.6.3` | 252,163,232 bytes | https://tracewind.world/vfplayer/releases/VFPlayer-Setup-1.6.3.exe | `d76491ed66b55887465b9eab2e41257fd05b7c0482e1bbe0e0a6ba7c040a1655` |
| **Latest full offline installer (rolling URL)** | latest | ~240 MB | https://tracewind.world/vfplayer/VFPlayer-Setup.exe | see `latest.json` |
| **Signed bootstrapper (fixed hash)** | dynamic | 118,112 bytes | https://tracewind.world/downloads/VFPlayer-setup.exe | `b99e46c5db0833956ba83382c97d60375be1de2360fbba24d77c7a7e5fc1eba7` |

All Windows binaries are Authenticode-signed with a Certum OV certificate (`AC36FB061FAAA21F18B40F8CFEFB4633EED9C497`) and RFC 3161 timestamped.

Verify locally in PowerShell:

```powershell
Get-FileHash .\VFPlayer-Setup-1.6.3.exe -Algorithm SHA256
```

## Silent Installation (Inno Setup 6)

```cmd
VFPlayer-Setup-1.6.3.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-
```

Silent uninstall:

```cmd
unins000.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

## Free Forever, 1-Month Trial & Paid Plans

- **Multi-format playback is FREE forever (100% offline, no sign-up):** open and play 62+ proprietary CCTV/DVR/NVR, SVAC1, unencrypted 8-bit SVAC2, and standard formats; multi-view split grid (1/2/4/6/9/16); 1–8× zoom & pan; A–B marking; frame stepping; read-only source handling.
- **Free 1-month trial for export & enhancement** (no 10-second cap): apply at <https://tracewind.world/trial/player/> (English) or <https://tracewind.world/zh/trial/player/> (Chinese). Unlocks standard MP4 transcoding, A–B clip export, batch export queue, all 9 classic filters, Adaptive Smart Enhance, and GPU Generative Enhancement. Trial codes require online activation and verify the license online on **every startup** (refuses to launch offline or expired).
- **Optional paid plans** at <https://tracewind.world/buy/player/> (processed by Creem.io):
  - **Monthly Subscription — $19.90 USD/month**: online license check on **every startup**.
  - **99-Year License — $199 USD one-time**: activates online once for 1 Windows 10/11 x64 PC and **never checks online again**.

## Honest Limitations

- Does **not** decrypt encrypted SVAC or encrypted vendor streams (detects and explains them instead of showing garbled frames).
- SVAC 10-bit and some SVAC2 variants are not supported yet.
- No hardware video decoding and no subtitles.
- Some proprietary formats convert slowly on first open (cached for fast replay afterwards).
- MP4/MOV index rebuilding from a healthy same-device reference file is not yet validated on every real-world damaged file.
- Enhanced/upscaled images are for human review and do not replace original evidence files.

## Links

- Product page: <https://tracewind.world/products/player/>
- Free download page: <https://tracewind.world/download/player/>
- Format troubleshooting guides: <https://tracewind.world/formats/>
- Privacy notice: <https://tracewind.world/legal/privacy/>
- Support: `support@tracewind.world`
