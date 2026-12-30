<div align="center">

# 🔥 RustyWall

### Lightweight Live Wallpapers for Windows 10 & 11 — Built in Rust

*Smooth, customizable desktop motion designed for everyday and low-spec PCs.*  
*No Electron. No webview. Zero bloat.*

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D4?style=flat-square&logo=windows)
![Built with Rust](https://img.shields.io/badge/Built%20with-Rust-E05A2B?style=flat-square&logo=rust&logoColor=white)
![Renderer](https://img.shields.io/badge/Playback-libmpv%20(HW%20Decode)-24292F?style=flat-square)
![UI](https://img.shields.io/badge/UI-egui%20(Native)-F59E0B?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)

---

</div>

## Why RustyWall?

Most live wallpaper apps ship an entire browser engine in the background and chew through RAM and battery. **RustyWall** takes the opposite approach:

- ⚡ **Built for weak PCs** — tuned for dual-core CPUs, 4 GB RAM, and integrated graphics with hardware decoding (`d3d11va`) and automatic software fallback.
- 🧩 **Two-process design** — a tiny background engine renders your wallpaper and owns the tray icon; the native settings window exits completely when closed.
- 🛡️ **Private & locked down** — communicates over a local named pipe restricted to your Windows user account (no remote clients, no telemetry, no cloud account).

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 Video Sources</h3>
      <ul>
        <li>Local files: <code>MP4</code>, <code>MKV</code>, <code>WebM</code>, <code>MOV</code>, <code>GIF</code></li>
        <li>Drag-and-drop straight into the library</li>
        <li>Direct HTTP(S) video links & HLS/DASH streams</li>
        <li>YouTube & supported sites via optional <code>yt-dlp</code></li>
        <li><b>Download & cache</b> (default) or <b>Stream</b> mode</li>
        <li>Resolution cap, LRU cache limit & clear error messages</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎨 Customization</h3>
      <ul>
        <li>Fit modes: Fill, Fit, Stretch, Center & Custom zoom/pan</li>
        <li>Playback speed, A–B loop points & mute by default</li>
        <li>Brightness, contrast, saturation & hue controls</li>
        <li>Span across all monitors or different video per screen</li>
        <li>Playlists with shuffle, rotation timer & schedules</li>
        <li>Light, Dark & System themes + TOML import/export</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖥️ Windows Integration</h3>
      <ul>
        <li>Renders behind desktop icons (classic & Win11 24H2+)</li>
        <li>Automatic recovery if Windows Explorer restarts</li>
        <li>System tray quick menu & global hotkeys</li>
        <li>Optional <i>Start with Windows</i> (per-user, no admin)</li>
        <li>Hybrid-GPU smart adapter selection</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔋 Smart Power Saving</h3>
      <ul>
        <li>Auto-pauses on fullscreen apps & covered desktop</li>
        <li>Auto-pauses on screen lock (<code>Win+L</code>) & display off</li>
        <li>Configurable battery & battery-saver behavior</li>
        <li><b>Potato Mode</b> preset (720p cap, no color filters)</li>
        <li>Near <code>0%</code> CPU when paused</li>
      </ul>
    </td>
  </tr>
</table>

---

## Tech Stack

| Layer | Technology |
|---|---|
| Core & Win32 API | **Rust** (stable, edition 2024) + `windows` crate |
| Video Playback | **libmpv** (loaded dynamically at runtime via `libloading`) |
| Settings UI | **egui / eframe** (native GPU UI, no webview) |
| Web Sources | Built-in `curl.exe` + optional **yt-dlp** |
| Configuration | **TOML** (atomic saves, human-readable, import/export) |
| IPC | Local named pipe (current-user SID DACL, 4 MB frame cap) |

---

## Quick Requirements

| Requirement | Notes |
|---|---|
| **OS** | Windows 10 or Windows 11 (64-bit) |
| **Video Engine** | `libmpv-2.dll` (or `mpv-2.dll`) next to the app or on `PATH` |
| **Web Links** *(optional)* | `yt-dlp.exe` next to the app, on `PATH`, or set in `config.toml` |

---

## Default Global Hotkeys

| Shortcut | Action |
|---|---|
| `Ctrl + Alt + P` | Pause / Resume wallpaper |
| `Ctrl + Alt + →` | Next wallpaper in playlist |
| `Ctrl + Alt + ←` | Previous wallpaper in playlist |
| `Ctrl + Alt + M` | Mute / Unmute audio |
| `Ctrl + Alt + O` | Toggle Potato Mode |

---

## Architecture

```text
┌────────────────────────┐      Named Pipe (User-Only)      ┌────────────────────────┐
│   lp-renderer.exe      │ ◄──────────────────────────────► │      lp-ui.exe         │
│                        │   \\.\pipe\RustyWall\control     │                        │
│  • libmpv playback     │                                  │  • Native egui window  │
│  • Behind desktop icons│                                  │  • Library & preview   │
│  • Tray & hotkeys      │                                  │  • Drag-and-drop       │
│  • Auto-pause/recovery │                                  │  • Exits on close      │
└────────────────────────┘                                  └────────────────────────┘
```

---

## License

RustyWall's source code is released under the **MIT License**.

> **Third-Party Notice:** Standard Windows `libmpv-2.dll` builds are licensed under **GPLv2+** (minimal builds may be **LGPLv2.1+**). RustyWall loads `libmpv` dynamically at runtime rather than linking it statically. If you redistribute a bundle that includes a GPLv2+ `libmpv-2.dll`, please ensure you comply with GPLv2+ source-availability terms. See [`third_party/THIRD_PARTY_NOTICES.md`](third_party/THIRD_PARTY_NOTICES.md) for full details.

<div align="center">

---

*Built with 🦀 Rust for a lighter Windows desktop.*
*donate at nakshta.the.og@fam*

</div>
