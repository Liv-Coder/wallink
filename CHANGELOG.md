# Changelog

All notable changes to the **Wallink** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- iOS Home Screen & Lock Screen widget companion.
- Encrypted pair backup.

---

## [1.0.0] - 2026-12-14

### Added
- Two-person pairing via 6-character invite code, QR code, and App Links (`https://wallink.pages.dev/pair`).
- Personal wall & shared **Our wall** mode (sync each other's wallpaper or keep one shared photo on both phones).
- Handwritten-style notes (up to 120 characters), full-screen doodles, heart reactions, anonymous/signed lock-screen toggle, and custom drag-and-drop note placement (`Top`, `Middle`, `Bottom`, or anywhere below the clock).
- Android lock-screen rendering (`LockScreenService`) with two-layer background updates: instant data-only push wake (`note-push`) plus a 15-minute WorkManager fallback.
- Safeguard that pauses lock-screen updates whenever no photo is picked or the system wallpaper was changed outside Wallink.
- In-app account deletion (`You → Delete account`) and public Privacy Policy / Account Deletion web pages.
- "New note from …" notifications when a note arrives while Wallink is closed (once per note, without the name if names are hidden).
- "Keep notes arriving" checklist on the lock-screen page: checks notifications and battery settings and opens Autostart on Xiaomi, Oppo, Vivo and Huawei phones.
- Notes fade in smoothly when they change on every wall preview.

### Fixed
- Back on Home no longer returns to the welcome / sign-in pages.
- Messages now say "home screen" or "lock and home screens" when that's where notes go.
- Privacy, account-deletion and invite pages on the website no longer get stuck in a redirect loop.

---

## [0.1.0-alpha] - 2026-11-13

### Added
- Initial public showcase and release repository infrastructure.
- Automated CI/CD release workflow for public APK downloads.
- Community issue reporting and feature request templates.
- Core concept validation documentation and product feature matrix.
