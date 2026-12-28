
# ⬇️ Velocity DM

A free, lightweight download manager for Windows, with multi-connection downloads, video and torrent support, and a Chrome / Brave extension.

**Developed by Kasun**

### [⬇ Download the latest version](https://github.com/tharukakasun1234/velocity-dm/releases/latest)

---

## ✨ Features

**Fast downloads**
- Splits a file into many parts (up to 32 connections)
- Tunes the number of connections by itself
- Reconnects cut connections and renews slowing ones
- Pause and resume, even after restarting the app (the server must support resume)

**Video downloads**
- A "Download video" button on web pages
- YouTube, Facebook, TikTok, Instagram and many more sites, through yt-dlp
- Choose the quality, or save audio / MP3

**Torrents**
- Magnet links and `.torrent` files, through aria2

**Browser extension**
- Catches downloads from Chrome, Brave and Edge

**Easy to control**
- Speed limiter
- Scheduler, with sleep or shut down when everything is done
- Options inside the download window: speed limit, auto close, open file or folder
- Live speedometer, tray icon, dark blue design
- Updates itself from GitHub Releases

## 💻 Requirements
- Windows 10 or 11
- WebView2 Runtime (already included in Windows 11)

## 🚀 Install
1. Download `Velocity-DM-Setup.exe` from [Releases](https://github.com/tharukakasun1234/velocity-dm/releases/latest).
2. Run it. If Windows SmartScreen appears, click **More info → Run anyway** (the installer is not code signed).

## 🧩 Add the browser extension
1. Open `chrome://extensions` (or `brave://extensions`, `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select `C:\Velocity DM Extension`.
4. Keep Velocity DM running. Downloads now open in Velocity DM.

## 🎬 Video and torrent tools
These are not bundled, to keep the installer small. The app offers to download them the first time you need them:
- **yt-dlp** for video sites
- **ffmpeg** (optional) for HD video and MP3
- **aria2** for torrents

## ⚠️ Note
- DRM protected video (Netflix, Disney+ and similar) cannot be downloaded.
- Download only content you have the right to download. Some sites do not allow downloading.

## 🐞 Problems?
Open an [issue](https://github.com/tharukakasun1234/velocity-dm/issues) and attach `native.log` or `engine.log` from `%USERPROFILE%\.velocity-dm`. Check the log first and remove any private links.
