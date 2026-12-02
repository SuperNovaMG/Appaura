<p align="center">
  <img src="assets/icon.png" width="120" alt="Appaura icon">
</p>

<h1 align="center">Appaura — Apps Backup & Restore</h1>

<p align="center"><strong>Backup. Restore. Share.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-brightgreen" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-green" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/privacy-offline%20first-brightgreen" alt="Offline first">
  <img src="https://img.shields.io/badge/ads-none-brightgreen" alt="No ads">
</p>

Appaura is a private, offline-first Android app that backs up your installed apps (APKs and split-APK sets) to a folder **you** choose, verifies every backup, and restores them anytime with the official Android installer. No account. No cloud upload. No ads. No tracking.

## 🛠️ Built with

100% native Android — **Kotlin** + **Jetpack Compose** (Material 3), MVVM architecture, Room database, Storage Access Framework. No cross-platform frameworks, no WebView wrappers — a real native app, built for speed and privacy.

## 📥 Download & install

<p align="center">
  <a href="https://github.com/SuperNovaMG/Appaura/releases/latest"><img src="https://img.shields.io/badge/Download-APK%20v1.0.0-brightgreen?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
  &nbsp;
  <a href="https://komistore.app/download/"><img src="https://img.shields.io/badge/Get%20it%20on-Komi%20Store-blue?style=for-the-badge" alt="Get it on Komi Store"></a>
</p>

**Direct APK (easiest):** tap **Download APK** above, open the file, and allow "Install unknown apps" for your browser/file manager when Android asks. Done.

**Via Komi Store (one-tap install + auto-updates):** install [Komi Store](https://komistore.app/download/), open it, search **Appaura**, and tap Install. Komi reads this repository directly, so new releases appear there automatically as updates.

Every release APK is signed with the same developer key, so updates always install cleanly over the previous version.

## 📸 Screenshots

| Apps | Backups | Settings | Pro |
|---|---|---|---|
| ![Apps](screenshots/01-apps.png) | ![Backups](screenshots/02-backups.png) | ![Settings](screenshots/03-settings.png) | ![Pro](screenshots/04-pro.png) |

## ✨ Features (free)

- **Complete APK backups** — single APKs and full split-APK sets (base + config splits + metadata), restored together as one backup
- **Verified backups** — every export is re-read and checked with SHA-256 and manifest validation; a backup is never reported successful unless it truly is
- **Batch backup** — up to 5 apps per run, plus search & filters (All / User / System / Backed Up)
- **Share anywhere** — send backup files through the system share sheet
- **Safe restore** — always through the official Android installer; Appaura never silently installs anything
- **History** — a full on-device record of backups and restores
- **Themes** — two dark modes (Super AMOLED pure black / soft AMOLED) and five accent colours
- **Works fully offline** — the app has no internet permission at all

## 👑 Appaura Pro — Coming Soon

Pro is on the way. It will add:

- Scheduled automatic backups
- Encrypted backups (password protected)
- Unlimited batch backup
- Cloud folder sync
- Premium accent themes

The free version stays fully useful — no ads, no feature traps.

## ⚠️ Honest limits

- An APK backup contains the app's installable files — **not** its private data, accounts or login sessions. No non-root Android app can back up another app's private data, and Appaura will never pretend otherwise.
- Backups are stored in the folder you pick (Storage Access Framework). Uninstalling Appaura does not delete your backup files.

## 🔒 Privacy

Appaura collects **nothing**: no analytics, no ads, no trackers, no account, no servers. Your app list and backups never leave your device except where you explicitly send them (share sheet, or a folder you picked yourself). Full policy: [Privacy Policy](privacy-policy.html)

## 💬 Support & contact

- **Support page:** https://supernovamg-support.pages.dev/
- **Issues & feedback:** open an issue in this repository

## 📄 License

Appaura is **proprietary, closed-source software** — © 2026 SuperNova MG, all rights reserved. You may download and install the official APK from Releases for personal use. Copying, modifying, re-uploading or redistributing the app or any content of this repository is not permitted. See [LICENSE](LICENSE).

---

*Appaura is a closed-source app by SuperNova MG. This repository is the official download page — the app's source code is not published here. If Appaura saved your apps once, consider starring the repo ⭐ — it helps others find it in GitHub Store / Komi Store.*
