# RustyWall

**RustyWall** is a lightweight, customizable live wallpaper app for **Windows 10 and 11**, built in **Rust**.

It's designed to run smoothly on everyday and older PCs (dual-core CPUs, 4 GB RAM, integrated graphics) — with no Electron, no browser engine, and minimal background overhead.

## What It Does

- **Plays live wallpapers behind your desktop icons** — supports both the classic Windows desktop layout and Windows 11 24H2+, and recovers automatically when Explorer restarts.
- **Stays out of your way** — pauses playback when you're in a fullscreen app, when the desktop is covered, when your PC is locked, or when the display turns off.
- **Two lightweight processes** — a tiny background engine handles playback and the tray icon, while the native settings window exits completely when you close it.
- **Supports local and web videos** — play `MP4`, `MKV`, `WebM`, `MOV`, and `GIF` files (with drag-and-drop), direct video links, and websites supported by `yt-dlp`, with optional download-and-cache or streaming.
- **Fully customizable** — fit modes (fill, fit, stretch, center, custom zoom/position), playback speed, A–B loops, volume (muted by default), color adjustments, multi-monitor layouts (span or per monitor), playlists with shuffle/timer/schedules, global hotkeys, light & dark themes, and a **Potato Mode** preset for weaker hardware.

## Built With

- **Rust** & the `windows` crate (native Win32)
- **libmpv** (loaded dynamically at runtime, hardware decoding with software fallback)
- **egui / eframe** (native settings UI)
- **yt-dlp** (optional external tool for web links)
- **TOML** (simple config file with import/export)

## Requirements

- Windows 10 or 11 (64-bit)
- `libmpv-2.dll` (or `mpv-2.dll`) placed next to the app or on your `PATH`
- *(Optional)* `yt-dlp.exe` for YouTube and other supported sites

## License

RustyWall's source code is licensed under the **MIT License**.  
Note: standard Windows `libmpv-2.dll` builds are GPLv2+ and are loaded dynamically at runtime rather than statically linked. See `third_party/THIRD_PARTY_NOTICES.md` for details.
