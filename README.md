# EvalChess (Beta)

A lightweight Android chess application for playing and evaluating chess positions and games, powered by an optional in-app download of **Stockfish 18 Lite**.

> **Beta Notice:** EvalChess is currently in active **Beta** (`v1000-beta`). Features are still evolving, and bugs or rough edges may occur. Feedback and bug reports are very welcome!
>
> *Legacy note: this project originally started under the name **Chess Review** before evolving into **EvalChess**.*

## 📥 Download

This app is **not on the Play Store yet** — it's only distributed through GitHub Releases, tagged as **Beta**.

👉 **[Download the latest Beta APK](../../releases)** — look for the release tagged `v1000-beta` (marked **Pre-release**) and grab the `.apk` file from its **Assets**.

## Why Is the APK So Small?
* **Base APK (~122 KB):** The initial beta APK is kept ultra-compact because it does not bundle large engine binaries inside the installer.
* **Optional Engine (~7 MB):** After installing the APK, you can download **Stockfish 18 Lite** directly inside the app via the engine menu/installer.
* **Launcher / App Info Note:** Because the engine binary is downloaded separately after installation, the reported app size in your Android launcher or system info may appear minimal before the engine is downloaded.

## Key Features
* **Chessboard & Evaluation:** Interactive chessboard with a real-time evaluation bar and evaluation graph.
* **Game History & Openings:** Manage saved games and explore chess openings.
* **Engine Management:** Download and manage chess engines (**Stockfish 18 Lite**) directly from inside the app.
* **Settings & Multi-language:** Customize app preferences and language options to suit your needs.

## How to Install (Beta APK)
1. Go to the **[Releases](../../releases)** page of this repository.
2. Under the latest release tagged **Beta** (`v1000-beta`), download the `.apk` file from **Assets**.
3. Enable **Install unknown apps** on your Android device if prompted.
4. Install the APK and open **EvalChess**.
5. Open the in-app engine menu to download **Stockfish 18 Lite** (~7 MB).

## Requirements
- Android 7.0 (API 24) or newer

## Reporting Bugs & Feedback
Since this is a beta build, your feedback helps a lot! If you encounter crashes, UI issues, or engine download problems, please open an issue under the **Issues** tab and include:
* Your Android device model & Android version
* Steps to reproduce the issue
* Screenshots (if applicable)

## License & Credits
* **EvalChess** — license not yet decided.
* Powered by **[Stockfish](https://stockfishchess.org/)** (`stockfish-18-lite-single`, downloaded on-demand from a CDN), licensed under **GPLv3**.
