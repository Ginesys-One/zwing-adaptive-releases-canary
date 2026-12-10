# Zwing Adaptive POS Canary – Releases

Canary builds of **Zwing Adaptive POS**, the desktop point-of-sale app for Zwing Web POS, for **Windows**, **macOS** and **Linux**.

This is a **release-only repository**. Source code is maintained separately.

> ⚠️ **Canary builds are early-access builds, not stable releases.** They get new features and fixes before the stable channel and may contain bugs. Use them only on stores that are part of the canary rollout. For production stores, use the stable builds from [zwing-adaptive-releases](https://github.com/Ginesys-One/zwing-adaptive-releases/releases/latest).

**[⬇ Download the latest release](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest)**

---

## Contents

- [About canary builds](#about-canary-builds)
- [Which file should I download?](#which-file-should-i-download)
- [Installation](#installation)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
- [System requirements](#system-requirements)
- [Updates](#updates)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Reporting issues](#reporting-issues)
- [Release assets reference](#release-assets-reference)
- [License](#license)

---

## About canary builds

| | Canary (this repository) | Stable |
| --- | --- | --- |
| **Purpose** | Early access and testing before a stable release | Production use |
| **Release frequency** | Often, sometimes several builds a day | After canary builds have been tested |
| **Tag format** | `v<version>-canary.<build>`, for example `v1.6.15-canary.47` | `v<version>`, for example `v1.7.2` |
| **Repository** | [zwing-adaptive-releases-canary](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases) | [zwing-adaptive-releases](https://github.com/Ginesys-One/zwing-adaptive-releases/releases) |

**Update channel:** the app gets automatic updates from the canary or the stable channel depending on how your store is set up in Zwing, not on which installer you used. To move a store on or off the canary channel, contact your Zwing support team.

---

## Which file should I download?

| Your computer | File | Direct link (latest) |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | `Zwing-POS-Setup.exe` | [Download](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest/download/Zwing-POS-Setup.exe) |
| Mac with Apple silicon (M1, M2, M3, M4 …) | `Zwing.POS-arm64.dmg` | [Download](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest/download/Zwing.POS-arm64.dmg) |
| Mac with Intel processor | `Zwing.POS-x64.dmg` | [Download](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest/download/Zwing.POS-x64.dmg) |
| Linux (64-bit x86) | `Zwing.POS-<version>-x64.AppImage` | From the [latest release page](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest) |

**Not sure which Mac you have?** Open the Apple menu  → **About This Mac**.

- **Chip:** Apple M1 / M2 / M3 / M4 → download **`arm64`**
- **Processor:** Intel … → download **`x64`**

> The other files in each release (`RELEASES`, `*.nupkg`, `Zwing.POS-darwin-*.zip`) are used by the in-app auto-updater. You don't need to download them.

---

## Installation

### Windows

1. Download **`Zwing-POS-Setup.exe`**.
2. Double-click it to run the installer.
3. The installer runs without further prompts. It installs Zwing POS for the current Windows user and opens the app when it finishes.
4. Later, open **Zwing POS** from the Start menu or the desktop shortcut.

**"Windows protected your PC" message:** Windows SmartScreen may show this for new downloads. Click **More info** → **Run anyway** to continue.

> Administrator rights are not required. The app installs for the current Windows user only.

### macOS

1. Download the `.dmg` for your Mac: **`Zwing.POS-arm64.dmg`** (Apple silicon) or **`Zwing.POS-x64.dmg`** (Intel).
2. Double-click the `.dmg` to open it.
3. Drag **Zwing POS** into the **Applications** folder.
4. Eject the disk image (right-click it on the desktop or in Finder → **Eject**).
5. Open **Zwing POS** from **Applications** or **Launchpad**.

> ⚠️ **Always run the app from the Applications folder.** Don't run it from inside the disk image or from Downloads. Automatic updates on macOS only work when the app is in Applications.

The macOS builds are **signed and notarized by Apple**, so they should open without security warnings. If macOS still blocks the app, go to **System Settings → Privacy & Security** and click **Open Anyway**.

### Linux

1. Download **`Zwing.POS-<version>-x64.AppImage`** from the [latest release](https://github.com/Ginesys-One/zwing-adaptive-releases-canary/releases/latest).
2. Move it to a permanent location **before** the first launch, for example `~/Applications`. The app menu entry it creates points to this location.
3. Make it executable and run it:

```bash
mkdir -p ~/Applications
mv ~/Downloads/Zwing.POS-*-x64.AppImage ~/Applications/
chmod +x ~/Applications/Zwing.POS-*-x64.AppImage
~/Applications/Zwing.POS-*-x64.AppImage
```

You can also right-click the file → **Properties** → **Permissions** → enable **Allow executing file as program**, then double-click it.

On first launch the app adds a **Zwing POS** entry to your applications menu (`~/.local/share/applications/zwing-pos.desktop`). After that you can start it from the menu.

**FUSE requirement:** AppImages need FUSE 2. Ubuntu 22.04 and newer don't include it by default:

```bash
# Ubuntu 22.04
sudo apt install libfuse2

# Ubuntu 24.04 and newer
sudo apt install libfuse2t64
```

---

## System requirements

| | Windows | macOS | Linux |
| --- | --- | --- | --- |
| **OS version** | Windows 10 or later | macOS 11 (Big Sur) or later | Ubuntu 20.04 or later, or any distro with **glibc 2.31+** |
| **Architecture** | 64-bit (x64) | Apple silicon (arm64) or Intel (x64) | 64-bit (x86_64) |
| **Package** | Installer (`.exe`) | Disk image (`.dmg`) | AppImage |
| **Admin rights** | Not required | Not required | Not required (installing FUSE needs `sudo`) |

**All platforms:** an internet connection is needed for the first sign-in, data sync and updates. Billing continues offline once the store's data has synced.

> Ubuntu 18.04, RHEL/CentOS 8 and other distributions older than glibc 2.31 are **not supported**. The app fails to start with a `GLIBC_2.xx not found` error on these systems.

---

## Updates

| Platform | How updates work |
| --- | --- |
| **Windows** | Automatic |
| **macOS** | Automatic (the app must be in **Applications**) |
| **Linux** | Manual: download the new AppImage and replace the old file |

**How automatic updates work (Windows and macOS):**

1. The app checks for a new version when it starts and every few minutes while it runs.
2. New versions download in the background without interrupting your work.
3. When the download finishes, the app asks you to restart:
   - **Optional updates:** choose **Update now**, or **Remind me later** to be asked again after 24 hours.
   - **Mandatory updates:** critical fixes must be installed before you continue. Restart when prompted.
4. The update is installed on restart. Your data and settings are kept.

**Updating on Linux:**

1. Close Zwing POS.
2. Download the new `Zwing.POS-<version>-x64.AppImage`.
3. Replace the old file in the same location, and make the new file executable (`chmod +x`).
4. Start the app. Your settings and data are kept.

**Staying informed:**

- Click **Watch → Custom → Releases** on this repository to get notified about new canary builds.
- Read the release notes on each release for changes and fixes.

---

## Uninstalling

**Windows:** go to **Settings → Apps → Installed apps**, find **Zwing POS**, and click **Uninstall**.

**macOS:** quit Zwing POS, then drag **Zwing POS** from **Applications** to the **Trash**.

**Linux:** delete the AppImage file and the menu entry:

```bash
rm ~/Applications/Zwing.POS-*-x64.AppImage
rm ~/.local/share/applications/zwing-pos.desktop
```

> ⚠️ Before uninstalling, make sure all transactions have synced to the server.

---

## Troubleshooting

<details>
<summary><b>Windows: "Windows protected your PC" when running the installer</b></summary>

Click **More info** → **Run anyway**. This is Windows SmartScreen's standard prompt for newly downloaded apps.
</details>

<details>
<summary><b>macOS: "Zwing POS can't be opened" or the app is blocked</b></summary>

1. Make sure you downloaded the `.dmg` from this repository's Releases page.
2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
3. Make sure you downloaded the right build for your Mac (`arm64` for Apple silicon, `x64` for Intel).
</details>

<details>
<summary><b>macOS: updates never install</b></summary>

The app must run from the **Applications** folder. If you opened it from the disk image or from Downloads, quit it, drag it into **Applications**, and open it from there.
</details>

<details>
<summary><b>Linux: the AppImage does nothing when double-clicked</b></summary>

- Make sure the file is executable: `chmod +x Zwing.POS-*-x64.AppImage`
- Install FUSE 2 (`libfuse2` or `libfuse2t64`, see [Linux installation](#linux)).
- Run it from a terminal to see the error message.
</details>

<details>
<summary><b>Linux: "GLIBC_2.xx not found" error</b></summary>

Your distribution is too old. Zwing POS needs glibc 2.31 or newer (Ubuntu 20.04+). Check your version with `ldd --version`.
</details>

<details>
<summary><b>Linux: sandbox error when starting from a terminal</b></summary>

If you see an error about `chrome-sandbox` or the SUID sandbox, start the app with the same flag the menu entry uses:

```bash
./Zwing.POS-*-x64.AppImage --no-sandbox
```
</details>

<details>
<summary><b>The app doesn't open a second window</b></summary>

Only one copy of Zwing POS can run at a time. If you start it again, the existing window is brought to the front. If no window is visible, check the taskbar or Dock, or close the app from Task Manager or Activity Monitor and start it again.
</details>

---

## Reporting issues

Open an issue in this repository using the **Bug Report** template. Report problems with canary builds here, not in the stable repository. Please include:

- **Operating system and version** (for example, Windows 11, macOS 14 on Apple silicon, Ubuntu 22.04)
- **App version and canary tag** (shown in the app, or the release you installed, for example `v1.6.15-canary.47`)
- **Steps to reproduce** the problem
- **What you expected** and **what actually happened**
- **Screenshots** or error messages, if any
- **Log files**, if the support team asks for them

For feature requests or feedback, use the **Feature Request / Feedback** template.

---

## Release assets reference

Each release contains these files:

| File | Platform | Purpose |
| --- | --- | --- |
| `Zwing-POS-Setup.exe` | Windows x64 | Installer (**download this**) |
| `zwing_pos-<version>-full.nupkg` | Windows x64 | Update package used by the auto-updater |
| `RELEASES` | Windows x64 | Update manifest used by the auto-updater |
| `Zwing.POS-arm64.dmg` | macOS Apple silicon | Disk image (**download this**) |
| `Zwing.POS-x64.dmg` | macOS Intel | Disk image (**download this**) |
| `Zwing.POS-darwin-arm64-<version>.zip` | macOS Apple silicon | Update package used by the auto-updater |
| `Zwing.POS-darwin-x64-<version>.zip` | macOS Intel | Update package used by the auto-updater |
| `Zwing.POS-<version>-x64.AppImage` | Linux x86_64 | Portable app (**download this**) |

Releases are tagged `v<major>.<minor>.<patch>-canary.<build>` (for example `v1.6.15-canary.47`), and the release title is the version (for example `v1.6.15`). The newest one is marked **Latest**.

---

## License

License information is provided with the application. Please refer to the license documentation included in your installation package.

© Ginni System Ltd
