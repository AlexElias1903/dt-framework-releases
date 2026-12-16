# DT Framework — Releases

Installers and auto-update metadata for the **DT Framework**, a Digital Twin platform for industrial IoT research built at PUCRS.

This repository only hosts binary release artifacts (`.dmg`, `.exe`, `.AppImage`, `.deb`, `latest-*.yml`, etc.). Its purpose is to make the published installers reachable to the Electron auto-updater so existing installations can detect and download new versions.

## Downloads

Grab the installer for your platform from the [latest release](../../releases/latest).

| Platform | File |
|---|---|
| macOS (Apple Silicon) | `dt-framework-<version>-mac-arm64.dmg` |
| Windows (x64) | `dt-framework-<version>-win-x64.exe` |
| Linux (x64) | `dt-framework-<version>-linux-x64.AppImage` / `.deb` |

## Install

Requirements: Docker (Docker Desktop on macOS and Windows, Docker Engine with Compose v2 on Linux), about 4 GB of free RAM and 10 GB of disk, and internet access on the first start.

* **macOS (Apple silicon):** open the `.dmg` and drag the app to Applications. The app is not notarized, so macOS says it "is damaged and can't be opened". The file is not damaged: run `xattr -cr /Applications/dt-framework.app` once, then open the app.
* **Linux:** `chmod +x dt-framework-<version>-linux-x86_64.AppImage` and run it, or `sudo apt install ./dt-framework-<version>-linux-amd64.deb`.
* **Windows:** run the `.exe`. It is not signed: if SmartScreen appears, choose **More info** and then **Run anyway**.

In the launcher press **Start**, and when the services are healthy press **Open** (web interface at http://localhost:3001). Each release lists its sha256 sums in `SHA256SUMS.txt`, and its notes repeat these steps.

## Documentation

Full framework documentation: [framework-documentation.md](./framework-documentation.md).

## Auto-update

`electron-updater` polls `latest-mac.yml` / `latest.yml` / `latest-linux.yml` attached to each release and prompts the user when a newer version is available.
