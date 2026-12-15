# Gallery for Android

**Looking for a gallery app for Google Pixel, Motorola, or another Android phone?** Privacy Republic Gallery lets you browse and organize local photos and videos, edit media, and keep selected files in an encrypted SafeBox. It can be used alongside your existing gallery or Google Photos.

[Download the latest Android APK](https://github.com/PrivacyRepublic/Gallery/releases/latest) · [Device requirements](#requirements)

**A private photo gallery, video player, album organizer, editor, and encrypted vault.** Published by Privacy Republic.

[![Latest release](https://img.shields.io/github/v/release/PrivacyRepublic/Gallery?label=latest%20release)](https://github.com/PrivacyRepublic/Gallery/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PrivacyRepublic/Gallery/total)](https://github.com/PrivacyRepublic/Gallery/releases)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#requirements)

## Download

[**Download Gallery 3.2.10.11 (Build 9)**](https://github.com/PrivacyRepublic/Gallery/releases/tag/v3.2.10.11) · [All releases](https://github.com/PrivacyRepublic/Gallery/releases)

The current universal APK is **62.56 MB**. The release page includes its SHA-256 digest, a checksum file, and update metadata.

Gallery organizes photos and videos already on your device. It has no Gallery account, Vivo account, or Gallery cloud sync.

## Features

- **Photo and video library:** Browse by date, album, and collection; search media; organize albums; mark favorites.
- **Photo viewer:** Pinch or double-tap to zoom, pan, swipe between items, and view image details.
- **Photo editing:** Crop, adjust, apply filters, add markup and frames, and create collages and ID photos.
- **Video playback and tools:** Play videos and use supported editing tools. Format support can vary by Android device and media decoder.
- **Memories and cleanup:** On-device highlights and tools to find duplicate, similar, blurry, or large media.
- **Private SafeBox:** Keep selected media in a locally encrypted vault, protected by a PIN/password and optional biometric unlock.
- **SafeBox backup and export:** Create, restore, and verify encrypted backups, or export a standard ZIP. ZIP exports are unencrypted; Gallery warns before creating one.
- **Personalization:** Themes, app icons, and grid/timeline options.

## Latest release

**Gallery 3.2.10.11 · Build 9 · 14 December 2026**

This release includes security updates, improved SafeBox backup reliability, dedicated settings, and verified OTA update support.

- **Package:** `com.privacyrepublic.gallery`
- **Minimum Android:** 8.0 (API 26)
- **Supported ABIs:** arm64-v8a and armeabi-v7a
- **APK size:** 62.56 MB
- **APK SHA-256:** `4ae315deb719c5b1fd3348f9710354a0c64000c51b173ec25ea36dda7b644af7`
- **Signing certificate SHA-256:** `8eff96600004dc7a202c6aed0595b0d9173f897e6621a31f68745f036d9fac6f`

## Install

1. Download `Gallery.apk` from the [latest release](https://github.com/PrivacyRepublic/Gallery/releases/latest).
2. Open the APK on your Android device.
3. If Android asks, allow your browser or file manager to install apps from that source, then return and finish installation.
4. Open Gallery and grant the media permissions you want it to use.

This is a sideloaded app. Android may show its normal confirmation screens; you do not need to disable Android security protections.

### Requirements

- Android **8.0 (API 26)** or newer.
- ARM64 or ARMv7 Android device.

### Updates

The GitHub Edition can check GitHub for updates and download a newer signed APK. Android asks you to confirm before installing. You can also update manually from the Releases page.

## Privacy

Gallery processes your library and SafeBox content on your device. It does not upload your photos, videos, edits, or SafeBox contents to Privacy Republic. The app does not require an account and does not include advertising or analytics SDKs.

The GitHub Edition uses the network to check for and download updates. GitHub receives the connection information needed to serve those requests. SafeBox backups and ZIP exports are written only to a destination you choose; ZIP exports contain readable, unencrypted media.

Read the full [Privacy Notice](PRIVACY.md).

## Permissions

- **Photos and videos:** Browse and manage media you select or allow.
- **Media location:** Read embedded location metadata for location-related features.
- **Biometrics:** Optional system biometric prompt for SafeBox.
- **Internet and network state (GitHub Edition):** Check for and download updates.
- **Install packages (GitHub Edition):** Send a verified update to Android’s installer after you choose to install it. Android remains in control.
- **Set wallpaper:** Apply an image as your wallpaper when you choose that action.

## Verify your download

On Windows PowerShell, calculate the APK checksum:

```powershell
Get-FileHash .\Gallery.apk -Algorithm SHA256
```

Compare it with the SHA-256 shown on the [release page](https://github.com/PrivacyRepublic/Gallery/releases/latest) or in `SHA256SUMS.txt`.

## Support

- [Report a bug or request a feature](https://github.com/PrivacyRepublic/Gallery/issues/new). This opens the issue submission form. Please do not include private photos, passwords, recovery codes, or SafeBox backups.
- For a security vulnerability, follow [SECURITY.md](SECURITY.md).
- For privacy details, read [PRIVACY.md](PRIVACY.md).

## About this repository

This repository distributes the signed GitHub Edition APK and release information. The app source code is not published here.

**Publisher:** Privacy Republic  
**Package:** `com.privacyrepublic.gallery`  
**Current release:** [Gallery 3.2.10.11 (Build 9)](https://github.com/PrivacyRepublic/Gallery/releases/tag/v3.2.10.11)
