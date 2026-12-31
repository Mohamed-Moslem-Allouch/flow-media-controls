<div align="center">

<img src="icons/icon-128.png" alt="Flow Media Controls Extension Logo" width="96" height="96" />

# 🎞️ Flow — Media Controls for Instagram & Facebook (Chrome Extension)

**Precise in-video timeline scrubbers, Instagram Reels playback speed controls, Facebook Stories vertical volume slider, and a floating playback HUD — natively styled for Meta's dark and light themes.**

<p>
  <a href="https://github.com/Mohamed-Moslem-Allouch/flow-media-controls/releases/latest"><img src="https://img.shields.io/github/v/release/Mohamed-Moslem-Allouch/flow-media-controls?style=for-the-badge&color=6366f1" alt="Latest Release" /></a>
  <a href="https://github.com/Mohamed-Moslem-Allouch/flow-media-controls/releases"><img src="https://img.shields.io/github/downloads/Mohamed-Moslem-Allouch/flow-media-controls/total?style=for-the-badge&color=3b82f6" alt="Downloads" /></a>
  <a href="https://developer.chrome.com/docs/extensions/mv3/"><img src="https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Manifest V3" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License" /></a>
  <a href="https://github.com/Mohamed-Moslem-Allouch/flow-media-controls/pulls"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome" /></a>
</p>

<p>
  <a href="https://github.com/Mohamed-Moslem-Allouch/flow-media-controls/releases/latest"><strong>⬇ Download v1.1.0</strong></a>
  &nbsp;·&nbsp;
  <a href="#-features">Features</a>
  &nbsp;·&nbsp;
  <a href="#-screenshots--demos">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#-installation-chrome--edge--brave">Installation</a>
  &nbsp;·&nbsp;
  <a href="#-usage-guide">Usage</a>
  &nbsp;·&nbsp;
  <a href="#-faq">FAQ</a>
</p>

</div>

---

## ⚡ Overview

**Flow** is a lightweight, zero-bloat **Chrome / Chromium Manifest V3 extension** built in vanilla JavaScript that adds missing native media controls to **Instagram** (Reels, Stories, Feed) and **Facebook** (Stories, Feed, Watch).

Instead of ugly floating bars that fight Meta's player, Flow injects native-feeling controls directly into the page with an **Anti-Reset Playback Engine** (so Meta never resets your playback speed on buffering or story swaps) and real-time **Auto Light/Dark theme matching**.

---

## ✨ Features

| Feature | Supported Surfaces | Details |
| :--- | :--- | :--- |
| 🎞️ **Interactive Timeline Scrubber** | Instagram Reels, Stories, Feed & Facebook Stories | Click-to-seek and horizontal drag scrubbing with live hover timestamp bubble (`0:14 / 0:45`). |
| ⚡ **Native Reels Speed Button** | Instagram Reels (`/reels`, `/reel/...`) | Injected right above the Heart icon — click to cycle `1.0x → 2.0x` or scroll mouse wheel for `±0.25x` fine tuning. |
| 🔊 **Vertical Sound Capsule** | Facebook Stories | Instagram-style hover vertical volume slider (`0%–100%`), scroll support, and 1-click mute/unmute. |
| 🎛️ **Floating Playback HUD** | Instagram & Facebook | Draggable on-screen mini controller with `−`/`+` steppers, speed badge, minimize-to-pill, and persistent coordinates. |
| 🔒 **Meta Anti-Reset Engine** | All Meta HTML5 `<video>` players | Locks custom speed across buffering, quality shifts, and story transitions with pitch preservation (`preservesPitch = true`). |
| 🌓 **Adaptive Theme System** | Auto / Light / Dark | `MutationObserver` tracks Instagram & Facebook theme toggles in real time for crisp contrast. |

---

## 📸 Screenshots & Demos

| Extension Dashboard | In-Video Timeline Scrubbers | Instagram Reels Speed Control |
| :---: | :---: | :---: |
| <img src="icons/screenshots-and-demos/dashboard_preview.png" width="210" alt="Flow Extension Dashboard Preview"> | <img src="icons/screenshots-and-demos/scrubber_instagram.png" width="200" alt="Instagram Timeline Scrubber"> <img src="icons/screenshots-and-demos/scrubber_facebook_story.png" width="200" alt="Facebook Story Scrubber"> | <img src="icons/screenshots-and-demos/reels_speed_control.png" width="210" alt="Instagram Reels Speed Control"> |
| *Segmented controls & Auto/Light/Dark themes* | *Hover-to-seek scrub bar on IG & FB* | *Adaptive action-column speed button* |

---

## 🚀 Installation (Chrome / Edge / Brave)

1. Download the [**Latest Release (`v1.1.0`)**](https://github.com/Mohamed-Moslem-Allouch/flow-media-controls/releases/latest) or clone this repository:
   ```bash
   git clone https://github.com/Mohamed-Moslem-Allouch/flow-media-controls.git
   ```
2. Open your Chromium browser and navigate to **`chrome://extensions`** (or `edge://extensions` / `brave://extensions`).
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the folder containing `manifest.json`.
5. Open [Instagram](https://www.instagram.com) or [Facebook](https://www.facebook.com) — Flow activates automatically!

---

## 💡 Usage Guide

- **Instagram Reels (`/reels`, `/reel/...`):** Click the speed badge above the Like (Heart) button to cycle `1.0x / 1.25x / 1.5x / 1.75x / 2.0x`, or scroll your mouse wheel over it for `±0.25x` increments. Hover the bottom edge to scrub.
- **Instagram Stories (`/stories/*`):** Hover any story video to reveal the seek bar and exact elapsed/total timestamp.
- **Facebook Stories:** Hover the speaker capsule beside the timestamp to expand the vertical volume slider; click to mute/unmute.
- **Toolbar Popup:** Click the Flow icon in Chrome's toolbar to toggle features independently for Instagram, Facebook, and theme preferences.

---

## 📂 Project Structure

```text
flow-media-controls/
├── manifest.json              # Chrome Manifest V3 configuration
├── background/
│   └── service-worker.js      # Background service worker & storage defaults
├── content/
│   ├── core-speed-engine.js   # Anti-reset playback engine & live theme observer
│   ├── in-video-scrubber.js   # Interactive timeline scrubber & drag-seek handler
│   ├── instagram-features.js  # Reels speed control & Instagram Stories hooks
│   ├── facebook-features.js   # Facebook Stories vertical volume capsule
│   ├── movable-widget.js      # Draggable floating HUD controller
│   ├── page-bridge.js         # Main-world page execution bridge
│   └── overlay.css            # Adaptive Light/Dark design tokens
├── popup/
│   └── popup.{html,css,js}    # Extension settings dashboard
├── icons/                     # 16/48/128px icons & demo screenshots
└── docs/ARCHITECTURE.md       # Technical architecture notes
```

---

## 🛠️ Development & Testing

```bash
npm run lint
```
After editing scripts or CSS, click **Reload** on `chrome://extensions` and refresh your Instagram/Facebook tab (`F5`).

---

## ❓ FAQ

<details>
<summary><strong>Does Flow work on Edge, Brave, Opera, and Arc?</strong></summary>

Yes — Flow uses standard **Chrome Manifest V3** and works on any Chromium-based desktop browser.

</details>

<details>
<summary><strong>Does Flow collect any user data or require login credentials?</strong></summary>

No. Flow runs 100% locally in your browser with zero external analytics, tracking, or servers.

</details>

---

## 🤝 Contributing & License

Contributions and PRs are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

- **Author:** [**Mohamed Moslem Allouch**](https://github.com/Mohamed-Moslem-Allouch)
- **License:** [MIT License](LICENSE)
