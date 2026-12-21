[简体中文](README.md) | [English](README_EN.md)

# AutoCard — One-Click Media Offload

**From memory cards to project archives: media ingest, verified backup, transcoding, and review.**

[Download](https://github.com/hehedi/AutoPlay/releases) · [AutoPlay](https://github.com/hehedi/AutoPlay) · [AutoLibrary](https://github.com/hehedi/AutoLibrary) · [License](https://github.com/hehedi/AutoPlay/blob/main/LICENSE)

Free · Windows / Linux / macOS · Multilingual

AutoCard is designed for media management in video production, photography, and audio recording. It detects media across storage devices, organizes files by date, project, camera, and card number, supports simultaneous backup to multiple destinations, and retains checksum verification results alongside task reports.

![AutoCard Main Interface](docs/images/主界面.png)

## Core Features

| Feature | Description |
| --- | --- |
| **Offload & Archiving** | Detects media from cameras, recording devices, and mixed cards; supports selective import by media type or full-drive import, archiving by date, project, camera, and card number. |
| **Verified Backup** | Multi-destination backup, incremental import, duplicate detection, and disk space pre-checks; supports xxHash (default), MD5, and SHA-256 content verification, re-verifying after offload before deleting source files while preserving anomalous items and reporting the cause. |
| **Task Management** | Unified queue for offload and transcoding with concurrency control, pause and retry, resumable offloads, and recovery for eligible transcoding tasks; supports viewing task status across the same local network (LAN). |
| **Transcoding & Proxies** | Hardware acceleration, HDR → SDR, color space conversion, LUT application, and loudness normalization; supports custom presets and parameters to generate and link proxies. |
| **Media Browsing** | Browse, search, and filter on-card media, and inspect shooting parameters and media metadata; hold Space for quick preview, with support for screenshots and media tagging. |
| **Toolbox** | On-set online import, batch format conversion for images, audio, and video, plus frame and audio extraction; supports modular extensions. |
| **Logs & Reports** | Search, filter, and inspect detailed operation logs stored locally or in shared network directories; generates PDF task reports after offload documenting media lists, verification results, archive locations, and deletion operations. |

## Media Browser (Powered by AutoPlay)
Hover over any item in the Media Browser and hold Space to preview; supports keeping the preview window open, taking screenshots, and tagging media.

- **Professional Media Playback**: Supports MXF, ProRes, BRAW, R3D, ARRIRAW / ARRICORE, and other video formats alongside camera RAW photos, with full access to shooting parameters and media metadata.
- **Frame-Accurate Review**: Forward and backward frame stepping, SMPTE timecode, precise seeking, and frame capture; offers native and multiple playback resolutions to inspect fine details or reduce playback load.
- **LUT & HDR Preview**: Load LUTs to preview color-converted looks, with support for HDR display, luminance adaptation, and HDR → SDR mapping; preview adjustments do not modify source files.
- **A/B Visual Comparison**: Supports split-screen wipe, side-by-side comparison, reference stills or videos, frame alignment, and difference maps for comparing camera originals, proxies, and processed versions.
- **Image & Audio Analysis**: Provides luma waveform, RGB histogram, white balance assist, as well as per-channel audio waveforms and spectrum analyzers to help check exposure, color, and sound.

## Download & Installation

1. Download the corresponding version from [Releases](https://github.com/hehedi/AutoPlay/releases). Refer to each version's release notes for supported platforms.
2. For the Windows installer, `Setup.exe` and the accompanying `Setup-1.bin` data file must come from the same release version and be placed in the same directory before running the installer.
3. Select feature components as needed during installation. Certain professional codecs and extended features are offered as optional components so you can tailor the setup and save disk space.

## More Screenshots

<details>
<summary>Offload Completion & Logs</summary>

![Offload Completed Interface](docs/images/完成界面.png)

![Logs](docs/images/日志.png)

After offloading, a PDF task report is generated in the project directory containing an import overview, media thumbnails, media parameters, verification results, and full destination paths, while also recording any subsequent deletion operations.

</details>

<details>
<summary>Transcoding, LUTs & Task Details</summary>

![Transcoding](docs/images/转码.png)

![LUT Application](docs/images/LUT还原.png)

![Transcoding Details](docs/images/转码详情.png)

</details>

<details>
<summary>Media Browser & Quick Preview</summary>

![Media Browser Details](docs/images/素材浏览器详情.png)

![Media Browser Quick Preview](docs/images/素材浏览器快速预览.png)

</details>

<details>
<summary>Toolbox & Online Import</summary>

![Toolbox Interface](docs/images/工具箱界面.png)

![Online Import](docs/images/在线导入.png)

</details>

## Language & License

Chinese and English are built in; place additional language files into the software's `language` folder to add other languages.

This software is **free to use under a proprietary license and does not disclose its source code**. Please refer to [`LICENSE`](https://github.com/hehedi/AutoPlay/blob/main/LICENSE) for usage and distribution restrictions; third-party component license notices can be found on the software's "About" page and in the accompanying license files.

> Please keep independent backups of important media and confirm backup integrity before deleting original files.

Copyright © 2026 **hehedi**. All Rights Reserved.
