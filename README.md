# Qflix for HarmonyOS NEXT (`com.cex.qflix`)

Native HarmonyOS NEXT / HarmonyOS 6 & 7 1080p Netflix client (Phone / Foldable / Tablet / 2-in-1).

This repository hosts official unsigned `.hap` release packages and SHA-256 checksums for **Qflix**.

> **Subscription & Non-Affiliation Notice**: Using Qflix requires an active Netflix subscription. Qflix does not support account-free usage and has no affiliation with Netflix, Inc.

## Highlights

- **Local 1080p Widevine CDM Playback**: Native C++ NAPI engine with local Widevine decryption, OpenGL ES 3.0 aspect-ratio-accurate YUV rendering, 48 kHz HE-AAC stereo OHAudio output, Bluetooth A/V sync, and live WebVTT subtitles.
- **Native Netflix Catalog**: Authentic Home Hero Billboard, TV Shows & Movies dynamic sub-genres, Top 10, Continue Watching, My List, Instant Search, Title Detail, Netflix Account center, and real profile avatars & switching — 100% direct local access with zero background WebViews.
- **HarmonyOS Native Liquid Glass & Adaptive Multi-Device UI**:
  - **Phone**: 5-tab floating Liquid Glass bottom bar (`首页 / 节目 / 电影 / 搜索 / 我的`).
  - **Tablet / Foldable / PC**: Slim Q-series dual floating Liquid Glass left button groups (Upper: `首页 / 节目 / 电影 / 最热`; Lower: `搜索 / 我的 / 设置`), 3-column wide-screen Settings, customizable tab height (`48 / 56 / 64 vp`), 19 accent colors (default Netflix Red `#E50914`), and graceful frosted fallback on low-end devices.
- **5 Built-In App & Startup Logos**: Selectable **H1 (default)**, **H2**, **H3**, **H4**, and **D** desktop + startup logos in Settings.
- **Q Studio Ecosystem**: First-launch legal & subscription onboarding, QID (`qid_app_qflix`), `@qmart/qcloud-sdk` + QID App-PRF AES-256-GCM E2EE multi-device Cookie sync, `@qmart/bug-sdk v1.1.0`, and Q Push (`qflix://`) deep links.

## Installation

Download the latest unsigned `.hap` from [Releases](https://github.com/llnode/qflix-hap/releases), verify the `.sha256` checksum, and sign/install on your HarmonyOS device via Qmart or DevEco/HDC.
