# Wallink

<div align="center">

**Wallpaper बाटो होइन — दुई जनाको shared space हो।**  
*One note, two lock screens — a private living wall shared with your favorite person.*

[![Release](https://img.shields.io/github/v/release/Liv-Coder/wallink?label=Latest%20Release&color=blue)](https://github.com/Liv-Coder/wallink/releases)
[![Build Status](https://img.shields.io/github/actions/workflow/status/Liv-Coder/wallink/ci.yml?branch=main&label=CI)](https://github.com/Liv-Coder/wallink/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Organization](https://img.shields.io/badge/Celora-Liv--Coder-purple)](https://github.com/Liv-Coder)

[📥 Download](#-download--install) • [✨ Core Features](#-core-features) • [🔄 How It Works](#-how-it-works) • [📋 Changelog](CHANGELOG.md) • [💬 Community](#-feedback--issues)

---

</div>

## 💡 What is Wallink?

Traditional messaging hides your conversations behind notifications and app inboxes. **Wallink** brings a quiet, private space directly to where you look hundreds of times a day — **your phone's lock screen**.

Write a short note, sketch a quick doodle, place it where you want below the clock, and send it straight to your partner's wall.

---

## ✨ Core Features

### 🖼️ 1. Two Wallpaper Modes

| Feature | 🎨 Personal Wall | 🤝 Our Wall (Shared / Partner Sync) |
|---|---|---|
| **Background** | **Your own photo** picked from your phone | **Set each other's wall** or lock both phones to **one shared photo** |
| **Sync Philosophy** | "Your photo, their notes" | "A shared canvas between two phones" |
| **Content** | Notes up to 120 chars, doodles, custom placement, heart reactions | Notes, doodles, and synced photos (up to 680 KB) |

### ⚡ 2. Lock Screen Updates (Even When Closed)
- **Android Lock Screen Composition:** Wallink renders your wall photo + your partner's latest note off-screen and updates your lock screen cleanly without ever overwriting a wallpaper you set outside the app.
- **Instant + Reliable Fallback:** Sends a silent data-only wake push when a note arrives, backed by a 15-minute WorkManager sync when offline or throttled.

### 🔐 3. Private & Built for Two
- Pair with a 6-character code, QR code, or invite link — one active connection at a time.
- Notes can be sent anonymously on the lock screen or as "just a note" (kept in the Notes tab without changing the wall).
- Disconnect anytime while keeping past notes as read-only history, or delete your account and data permanently.

---

## 📥 Download & Install

- **Download the APK:** [wallink.apk](https://github.com/Liv-Coder/wallink/releases/latest/download/wallink.apk) (always the newest version) · [all releases](https://github.com/Liv-Coder/wallink/releases)
- **Install:** open the downloaded file on your Android phone and allow installs from your browser when asked. Installing a newer version updates Wallink and keeps your notes.
- **Website & Invite Links:** [wallink.pages.dev](https://wallink.pages.dev)
- **Privacy & Account Deletion:** [Privacy Policy](https://wallink.pages.dev/privacy) · [Delete Account](https://wallink.pages.dev/delete-account)

> 📱 **Compatibility:** Android 7.0 (API 24) and above supported (targeting Android 16 / API 36). iOS companion support is planned.

---

## 🔄 How It Works

```
[Device A: Partner 1] ── (Note / Doodle / Wall) ──► [Firebase + Wake Push]
                                                            │
                                                            ▼
[Device B: Partner 2] ◄── (Lock Screen Refresh) ────────────┘
```

1. **Sign in** with email or Google.
2. **Pair** with a 6-character code, QR code, or invite link (skippable during setup — pair anytime from **You → Connection**).
3. **Pick your wallpaper photo** from your phone so Wallink has your permission and photo to draw on.
4. **Leave notes or doodles** and drag where they appear on the wall.

Private app source lives in a separate repository; this repo holds public docs, CI, and release artifacts.

---

## 🛠 CI/CD & Public Releases

This public repository orchestrates:
- **Continuous Integration:** Verifies public assets, documentation, and release metadata.
- **Release Automation:** Every app version is built and signed automatically, then published here as a tagged release with `wallink.apk`. Release notes come from this repo's `CHANGELOG.md` — add a `## [x.y.z]` section before bumping the version.

---

## 📋 Changelog

All version changes, bug fixes, and feature additions are logged in [CHANGELOG.md](CHANGELOG.md).

---

## 💬 Feedback & Issues

Found a bug or have a suggestion to make Wallink better?
- 🐛 [Report a Bug](https://github.com/Liv-Coder/wallink/issues/new?template=bug_report.md)
- 💡 [Request a Feature](https://github.com/Liv-Coder/wallink/issues/new?template=feature_request.md)

---

<div align="center">

Crafted with care by [Celora](https://github.com/Liv-Coder).

</div>
