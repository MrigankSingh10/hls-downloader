# HLS Video Downloader for macOS

A small macOS GUI utility for downloading **authorized, non-DRM HLS videos** from copied Network-tab links.

It is useful when a video is delivered as HLS chunks and playlists, for example:

```text
master.m3u8
rendition.m3u8
segment123.ts
segment123.vtt
```

Instead of manually finding the correct playlist URL and running `ffmpeg` repeatedly, this app lets you paste messy copied links and handles the useful parts automatically.

> **Important:** This tool does not bypass DRM, encryption, login, payment, or access controls. Use it only for content you are authorized to access and only where offline use is allowed by the platform/course terms.

---

## Supported video types

This app is **not a universal video downloader**.

It is designed for **non-DRM HLS streams** where the browser can access playlist URLs such as:

```text
master.m3u8
rendition.m3u8
segment123.ts
```

It should generally work for:

- HLS streams with accessible `.m3u8` playlists
- Brightcove-style HLS streams
- tokenized HLS URLs while the token is still valid
- chunked `.ts` media delivered through HLS
- authorized course videos where you can view the stream in your browser

It will generally **not** work for:

- DRM-protected streams
- Widevine, FairPlay, or PlayReady protected video
- encrypted streams requiring a license server
- browser-only decrypted video
- expired signed URLs
- streams that do not expose `.m3u8` playlists
- MPD/DASH streams unless support is added separately later

Quick rule:

```text
If DevTools Network shows master.m3u8 or rendition.m3u8, this app may work.
If DevTools Network shows license, widevine, keysystem, DRM, or encrypted MPD flows, this app will not work.
```

---

## What it does

- Lets you paste messy copied Network-tab output.
- Detects `master.m3u8` playlist URLs automatically.
- Converts `rendition.m3u8` URLs into likely `master.m3u8` URLs when possible.
- Ignores `.vtt` subtitle chunks and `.ts` media chunks.
- Downloads one or multiple videos using `ffmpeg`.
- Shows current video progress and overall queue progress.
- Shows a completion popup and macOS notification.
- Supports an editable optional `Referer` header field.

---

## Prerequisites

### 1. Install Homebrew

If you do not have Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install ffmpeg

```bash
brew install ffmpeg
```

Verify:

```bash
ffmpeg -version
ffprobe -version
```

---

## Run from source

```bash
git clone https://github.com/YOUR_USERNAME/hls-video-downloader.git
cd hls-video-downloader
chmod +x scripts/run_dev.sh
./scripts/run_dev.sh
```

Or:

```bash
python3 src/hls_video_downloader.py
```

---

## Build a standalone macOS app

This creates:

```text
dist/HLS Video Downloader.app
```

Run:

```bash
chmod +x scripts/build_macos_app.sh
./scripts/build_macos_app.sh
```

The build script:

- checks for `ffmpeg`
- checks for `ffprobe`
- creates a local virtual environment
- installs PyInstaller inside that local venv
- bundles `ffmpeg` and `ffprobe` into the app
- avoids modifying your system Python

Open the app:

```bash
open "dist/HLS Video Downloader.app"
```

---

## How to use the app

1. Open the authorized video in Chrome or Edge.
2. Open DevTools:
   ```text
   Cmd + Option + I
   ```
3. Go to the **Network** tab.
4. Play the video for a few seconds.
5. Search/filter for:
   ```text
   m3u8
   ```
6. Copy links containing:
   ```text
   master.m3u8
   ```
   or:
   ```text
   rendition.m3u8
   ```
7. Paste the whole messy block into the app.
8. Click **Extract Videos**.
9. Choose output folder if needed.
10. Click **Download All**.

### Referer header

Some platforms require a `Referer` header for the HLS request to work. The app includes an editable **Optional Referer header** field.

For UpGrad/Brightcove-style links, this may be:

```text
https://www.upgrad.com/
```

For other websites, either leave it blank or use the original website domain if the stream requires it.

---

## Common issues and fixes

### 1. `ModuleNotFoundError: No module named '_tkinter'`

Your Python installation does not include Tkinter.

Fix:

```bash
brew install python-tk
```

If you use a specific Python version:

```bash
brew install python-tk@3.12
```

Test:

```bash
python3 -m tkinter
```

A small test window should open.

---

### 2. `ffmpeg not found`

Install it:

```bash
brew install ffmpeg
```

Verify:

```bash
which ffmpeg
ffmpeg -version
```

On Apple Silicon Macs, Homebrew usually installs it at:

```text
/opt/homebrew/bin/ffmpeg
```

On Intel Macs:

```text
/usr/local/bin/ffmpeg
```

The app checks both locations.

---

### 3. App opens but cannot find ffmpeg

macOS GUI apps do not always inherit the same `PATH` as Terminal.

If you build the standalone app using:

```bash
./scripts/build_macos_app.sh
```

then `ffmpeg` and `ffprobe` are bundled into the `.app`.

---

### 4. `externally-managed-environment`

Newer Homebrew Python versions block system-wide `pip install`.

Do **not** use `--break-system-packages`.

This project avoids that by creating a local build environment:

```bash
python3 -m venv .venv-build
source .venv-build/bin/activate
python -m pip install pyinstaller
```

The build script does this automatically.

---

### 5. `chmod: build_standalone_mac_app.sh: No such file or directory`

You are probably in the wrong folder.

Correct flow:

```bash
cd hls-video-downloader
ls scripts
chmod +x scripts/build_macos_app.sh
./scripts/build_macos_app.sh
```

---

### 6. macOS says the app is damaged or cannot be opened

If Gatekeeper blocks the unsigned app:

```bash
xattr -dr com.apple.quarantine "dist/HLS Video Downloader.app"
```

Then:

```bash
open "dist/HLS Video Downloader.app"
```

You can also right-click the app, click **Open**, then confirm **Open**.

---

### 7. Download fails with `403 Forbidden`

Most HLS URLs contain temporary signed tokens.

If a URL expires:

1. Refresh the video page.
2. Play the video again.
3. Copy a fresh `master.m3u8` URL.
4. Retry.

---

### 8. Only one video downloads

Each lecture/video usually has its own `master.m3u8`.

To download multiple videos:

1. Open video 1, play, copy the link.
2. Open video 2, play, copy the link.
3. Repeat.
4. Paste all links together.
5. Click **Extract Videos**.

---

### 9. You only see `.ts` or `.vtt` links

`.ts` files are video chunks.

`.vtt` files are subtitle chunks.

The app needs either:

```text
master.m3u8
```

or:

```text
rendition.m3u8
```

In the Network tab, filter by:

```text
m3u8
```

If you still do not see it, reload the page with DevTools already open and play the video again.

---

## Publishing this to GitHub

Create a new empty GitHub repository, then from this project folder run:

```bash
git init
git add .
git commit -m "Initial commit: generic macOS HLS downloader"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hls-video-downloader.git
git push -u origin main
```

---

## Optional: create a release with the `.app`

After building:

```bash
./scripts/build_macos_app.sh
```

Zip the app:

```bash
cd dist
zip -r "HLS-Video-Downloader-macOS.zip" "HLS Video Downloader.app"
```

Upload the zip to a GitHub Release.

Note: unsigned apps may still show a Gatekeeper warning on other Macs.

---

## Limitations

- The app does not discover all videos automatically.
- It only downloads URLs that you paste.
- It does not bypass DRM or protected streams.
- Pause/resume is not included in this GUI version.
- If tokens expire, fresh links are required.
- Some platforms may forbid offline downloading in their terms.

---

## Disclaimer

This project is intended only for personal archival/offline access to content you are authorized to view and where such use is permitted. The author is not responsible for misuse.
