# Gallery for Android

**A private photo gallery, video player, album organizer, editor, and encrypted vault.** Published by Privacy Republic.

[![Latest release](https://img.shields.io/github/v/release/PrivacyRepublic/Gallery?label=latest%20release)](https://github.com/PrivacyRepublic/Gallery/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PrivacyRepublic/Gallery/total)](https://github.com/PrivacyRepublic/Gallery/releases)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#requirements)

## Download

[**Download the latest Gallery APK**](https://github.com/PrivacyRepublic/Gallery/releases/latest)

Gallery organizes photos and videos already on your device. Albums, editing, discovery, and SafeBox encryption are handled locally. There is no Gallery account, Vivo account, or Gallery cloud sync.

## Features

- **Photo and video library:** Browse by date, album, and collection; search and organize albums; mark favorites.
- **Photo viewer:** Pinch and double-tap zoom, pan, swipe between items, and view image details.
- **Video playback and tools:** Play videos, use supported editing tools, and share or save results. Format support can vary by Android device and media decoder.
- **Photo editing:** Crop, adjust, apply filters, add markup and frames, and create collages and ID photos.
- **Memories and cleanup:** On-device highlights and tools for finding duplicate, similar, blurry, or large media.
- **Private SafeBox:** Keep selected media in a locally encrypted vault, with PIN/password and optional biometric unlock.
- **SafeBox backup and export:** Create encrypted backups, restore and verify them, or export a standard ZIP. ZIP exports are unencrypted and the app warns before creating one.
- **Personalization:** Themes, app icons, and grid/timeline options.

## Screenshots

Screenshots will be added here.

## Download and install

1. Open [Releases](https://github.com/PrivacyRepublic/Gallery/releases/latest) and download **Gallery.apk**.
2. Open the downloaded APK on your Android device.
3. If Android asks, allow your browser or file manager to install apps from this source, then return and finish installation.
4. Open Gallery and grant only the media permissions you want it to use.

This is a sideloaded Android app. Android may show its standard confirmation screens. You do not need to disable Android security protections.

### Requirements

- Android **8.0 (API 26) or newer**.
- The universal APK includes **arm64-v8a** and **armeabi-v7a** processors.
- The current release APK is about **142 MB**.

### Updating

Gallery’s GitHub Edition can check GitHub for updates and download a newer signed APK. Android requires your confirmation to install it. You can also install updates manually from this repository’s Releases page.

## Privacy

Gallery’s GitHub Edition processes your library and SafeBox content on your device. Gallery does not upload your photos, videos, edits, or SafeBox contents to Privacy Republic. The app has no advertising or analytics SDKs and does not require an account.

The GitHub Edition uses network access to check for and download app updates from GitHub. GitHub receives normal connection information needed to serve those requests, such as your IP address and request details. SafeBox backups and ZIP exports are written only to a destination you choose. ZIP exports contain readable, unencrypted media.

Read the full [Privacy Notice](PRIVACY.md).

## Permissions

- **Photos and videos:** Browse and manage the media you select or allow.
- **Media location:** Read embedded location metadata when you use location-related media features.
- **Biometrics:** Optional system biometric prompt for SafeBox.
- **Internet and network state (GitHub Edition):** Check and download updates from GitHub.
- **Install packages (GitHub Edition):** Hand a verified update to Android’s installer after you choose to install it. Android remains in control.
- **Set wallpaper:** Apply an image as your device wallpaper when you choose that action.

## Verify a download

The release page shows the SHA-256 digest for each asset and includes a checksum file. On Windows PowerShell, run:

    Get-FileHash .\Gallery.apk -Algorithm SHA256

Compare the output with the APK digest on the [release page](https://github.com/PrivacyRepublic/Gallery/releases/latest). The current APK signing-certificate SHA-256 fingerprint is:

    8eff96600004dc7a202c6aed0595b0d9173f897e6621a31f68745f036d9fac6f

## Support

- [Report a bug or request a feature](https://github.com/PrivacyRepublic/Gallery/issues). Do not include private photos, passwords, recovery codes, or vault backups.
- For a security issue, follow [SECURITY.md](SECURITY.md).
- For privacy details, read [PRIVACY.md](PRIVACY.md).

## Release repository

This repository currently distributes the signed GitHub Edition APK and release information; app source code is not published here. No open-source license is provided for the app source.

**Publisher:** Privacy Republic  
**Package:** com.privacyrepublic.gallery  
**Current release:** [Gallery 3.2.10.10 (build 8)](https://github.com/PrivacyRepublic/Gallery/releases/tag/v3.2.10.10)
