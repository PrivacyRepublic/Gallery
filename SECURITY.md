# Security Policy

Privacy Republic takes reports about Gallery security seriously. This repository distributes the signed GitHub Edition APK for package com.privacyrepublic.gallery.

## Report a vulnerability privately

Please do not publish unpatched vulnerability details, exploit code, SafeBox data, or personal media in a public issue.

Email **[harsh639n@zohomail.in](mailto:harsh639n@zohomail.in)** with the subject **Gallery security report**. Include:

- The affected Gallery version and Android version/device.
- A concise description of the security impact.
- Steps to reproduce, if safe to share.
- Your preferred contact method for follow-up.

Do not attach private photos, SafeBox backups, credentials, recovery codes, or signing-key material. If sensitive reproduction details are needed, first request a secure channel.

If GitHub offers a **Report a vulnerability** option in this repository’s Security tab, you may use that private reporting flow instead.

## Response expectations

We will review the report and coordinate a fix and disclosure with the reporter. There is no paid bug bounty or guaranteed response-time commitment.

## Release verification

- Install APK updates only from the [official Releases page](https://github.com/PrivacyRepublic/Gallery/releases).
- Verify the asset SHA-256 shown on GitHub’s release page.
- The current GitHub Edition signing-certificate SHA-256 is:

    8eff96600004dc7a202c6aed0595b0d9173f897e6621a31f68745f036d9fac6f

The updater validates update metadata, APK size and SHA-256, package/version compatibility, and signing identity before handing an update to Android’s installer. Android still requires user confirmation to install.
