# Privacy Notice — Gallery for Android

**Effective date:** 14 December 2026  
**Publisher:** Privacy Republic  
**App:** Gallery GitHub Edition (com.privacyrepublic.gallery)

This notice describes the Gallery GitHub Edition distributed from this repository. Another edition may have different network behavior.

## In brief

- Gallery does not require an account.
- Photos, videos, albums, edits, local discovery features, and SafeBox content are processed on your device.
- Gallery does not upload your personal media or SafeBox contents to Privacy Republic.
- The GitHub Edition connects to GitHub when you check for or download an app update. GitHub receives the connection information needed to provide that service.
- Gallery does not include advertising or analytics SDKs.

## Information Gallery accesses

### Photos, videos, and metadata

When you grant media access, Gallery reads media on your device so it can display, search, organize, edit, and share it. If you allow media-location access and use a location-related feature, Gallery can read location information embedded in supported media metadata. This processing happens on your device.

Gallery does not send your photos, videos, edits, or embedded media metadata to Privacy Republic.

### SafeBox and credentials

SafeBox stores selected media in the app’s private storage in encrypted form. SafeBox credentials and cryptographic material are handled locally and protected using Android security facilities. Biometric unlock uses Android’s system prompt; Gallery does not receive your fingerprint or face data.

SafeBox content and app settings are excluded from Android cloud backup. If you uninstall Gallery or lose access to the device, local SafeBox data may not be recoverable. Create and safely store an encrypted backup before changing devices or uninstalling.

### Sharing and exports

- Android’s share sheet passes media to the app you select. That app’s privacy practices then apply.
- An encrypted SafeBox backup is written to the location you choose.
- A SafeBox ZIP export is **not encrypted**. Gallery displays a warning before export; anyone who can access the ZIP may view its contents.
- Optional GPS metadata removal for ZIP export is off by default, preserving originals unless you enable it.

## Network access and third parties

The GitHub Edition uses HTTPS to check GitHub release information and download update files from the Privacy Republic Gallery releases. It does not send your gallery contents, SafeBox files, or editing activity in those update requests. GitHub may process standard request information such as IP address, request details, and request time under its own policies.

Read [GitHub’s General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Gallery does not operate a Gallery cloud, photo-sync service, or user account service.

## Your choices

You can manage media and optional permissions in Android Settings. You can decline location-metadata access and still use core gallery features. You can stop using the updater and download updates manually from the [Releases page](https://github.com/PrivacyRepublic/Gallery/releases).

You choose whether to share media or export it, and the destination. Keep encrypted backup passphrases and recovery information private. Treat ZIP exports as ordinary unprotected files.

## Children

Gallery does not ask for age, account, or profile information. Parents or guardians should manage the device’s media permissions and app installation.

## Changes to this notice

If Gallery’s data practices change, this notice should be updated alongside the affected app release. The effective date above indicates the date of this version.

## Contact

For privacy questions, contact Privacy Republic at [harsh639n@zohomail.in](mailto:harsh639n@zohomail.in). Do not email photos, SafeBox files, passwords, recovery codes, or private keys.
