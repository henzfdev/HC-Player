<p align="center">
  <img src="docs/assets/hc-player-icon.png" width="180" alt="HC Player">
</p>

<h1 align="center">HC Player</h1>
<p align="center">
  <strong>A modern Windows media player that combines the power of mpv with a native WinUI experience</strong>
</p>


HC Player was created for users who want the playback quality and flexibility of **mpv**, without giving up a polished, native and easy-to-use Windows interface.

Instead of simply wrapping mpv in another generic frontend, HC Player integrates advanced playback features directly into a modern Windows experience.

<p align="center">
  <img src="HC%20Player/Assets/Screenshots/full-bar-thumbnails.png"
       width="100%"
       alt="HC Player full control bar with a video thumbnail above the timeline">
</p>

*Full control bar with a thumbnail preview when hovering over the timeline.*

## Why HC Player?

### Native Windows experience

HC Player is built with **Win32 and WinUI**, with native light/dark themes, Windows media controls, taskbar integration, file associations and a Fluent-style interface designed specifically for modern Windows.

### High-quality mpv playback

Under the interface is a full multimedia stack based on:

- **libmpv**
- **FFmpeg**
- **libplacebo / gpu-next**
- **D3D11**
- **WASAPI**

This provides high-quality video rendering, hardware-accelerated decoding and extensive format support.

### HDR and advanced video processing

HC Player exposes advanced playback features without requiring the user to manually edit configuration files:

- HDR playback and tone mapping
- Hardware decoding
- High-quality scaling
- Dithering and debanding
- Video interpolation
- Custom GLSL shaders
- Anime4K shader support
- Advanced color and presentation controls

### Dedicated Picture-in-Picture

HC Player includes its own **Picture-in-Picture mode**, integrated directly into the player interface, with compact playback controls and seamless return to the main window.

### Cast to TV

Cast local videos to compatible **Google Cast** and **DLNA** devices on the same network. Enable **Cast to TV** in **Settings → Playback**, then open a video and select a device from the Cast menu. In Minimal mode, the Cast menu is under **More controls**.

### 360° video

Open **360° video** from the context menu to explore panoramic footage. Drag the video to look around and use **Ctrl + mouse wheel** to adjust the field of view. Projection options include 360° and 180° equirectangular video.

### Powerful subtitle support

- Primary and secondary subtitles
- Independent timing and positioning
- ASS subtitle support
- Custom subtitle fonts
- Subtitle styling controls
- External subtitle loading

### Audio control built for Windows

- WASAPI output
- Windows audio-device selection
- Optional exclusive mode
- Audio-track switching
- External audio tracks
- Audio delay controls
- Preferred audio languages

### Media information and smart badges

HC Player integrates **MediaInfo** for detailed technical information about the current media.

It can also automatically identify and display media characteristics such as:

- Dolby Vision
- Dolby Atmos
- Dolby Audio
- DTS / DTS:X
- HDR10+
- HDR
- YouTube
- HLS / Live media

Badge artwork can also be customized by the user.

### Playlist and modern playback controls

HC Player includes a complete playback queue with drag-and-drop, shuffle and direct item navigation, along with chapters, frame stepping, A–B looping, playback-speed controls, resume playback and configurable screenshots.

### Advanced without being complicated

Power users can import:

- `mpv.conf`
- GLSL shaders
- subtitle fonts
- playback profiles
- yt-dlp
- Deno

while normal users can control the most important features directly from the native Settings interface.

**yt-dlp and Deno are optional integrations and are not bundled with the HC Player installer.**

## Screenshots and demos

### Native menus

The light theme shows Blu-ray title selection. The dark theme shows audio track selection.

<p align="center">
  <img src="HC%20Player/Assets/Screenshots/menu-light.png"
       width="49%"
       alt="HC Player navigation menu in light theme">
  <img src="HC%20Player/Assets/Screenshots/menu-dark.png"
       width="49%"
       alt="HC Player navigation menu in dark theme">
</p>

### Compact control bar

The compact bar keeps the timeline, playback controls, volume, and subtitles along the bottom edge of the window.

![HC Player compact control bar in the light theme](HC%20Player/Assets/Screenshots/player-light.png)

### Floating control bar

The floating bar overlays the video with playback controls and a timeline segmented by chapter.

![Floating control bar over a video with a segmented chapter timeline](HC%20Player/Assets/Screenshots/floating-bar.png)

### Playback queue

Search the playlist, play an item directly, or drag items to reorder the queue.

![Playback queue with a search field and drag handles](HC%20Player/Assets/Screenshots/playlist.png)

### Picture-in-Picture

Switch to a small playback window with its own controls and return to the main window when you’re ready.

![Animation demonstrating Picture-in-Picture in HC Player](HC%20Player/Assets/Screenshots/picture-in-picture.gif)

### DVD and Blu-ray disc menus

Navigate interactive DVD and Blu-ray menus with the mouse or keyboard. Press **Ctrl+M** to open the DVD menu or restart Blu-ray playback in menu mode. Some Blu-ray discs use BD-J menus that require Java.

![Animation demonstrating navigation in an interactive Blu-ray disc menu](HC%20Player/Assets/Screenshots/blu-ray-menu.gif)

### Media information

Detailed technical information is available directly inside the player through MediaInfo.

<p align="center">
  <img src="HC%20Player/Assets/Screenshots/media-information.png"
       width="100%"
       alt="HC Player Media Information panel">
</p>

### Settings

Advanced mpv features can be configured through HC Player's native Settings interface.

<p align="center">
  <img src="HC%20Player/Assets/Screenshots/settings.png"
       width="100%"
       alt="HC Player Settings interface">
</p>

## Installation

HC Player is distributed as a native **x64 Windows application** through the official installer.

The installer provides:

- Native Windows integration
- Custom file-type icons and associations
- Start Menu integration
- Optional Desktop shortcut
- Clean installation and uninstall behavior
- Required Windows runtime components

Portable distribution is not included in the HC Player 1.0 public release.

## Languages

Choose your interface language in **Settings → Interface → Language**.

- English (United States)
- Português (Brasil)
- Español (España)
- 日本語
- Русский
- 简体中文

## Requirements

- Windows 11 (build 22000 or later)
- x64 processor

## Open Source

HC Player is free and open-source software licensed under the **GNU GPL-3.0-or-later**.

Third-party components remain under their respective licenses.

See `LICENSE`, `THIRD-PARTY-NOTICES.md` and `SOURCE-MANIFEST.md` for details.

Source and compliance materials for each public release are available alongside the installer in the corresponding GitHub Release.

---

**HC Player — native Windows design, serious mpv playback.**
