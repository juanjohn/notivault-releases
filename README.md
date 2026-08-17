# NotiVault — releases

Downloadable APK builds of **NotiVault**, an Android notification archive and
system-tweak tool. The source lives in a private repository; this repo exists only to
host the signed APKs.

## Install

Grab the newest APK from [Releases](../../releases) and sideload it.

From 1.2.0 onward the app updates itself: **hamburger menu → Updates**. It reads this
repository's release feed, downloads the APK, verifies it, and hands it to the system
installer. Android still shows its own confirmation dialog — no ordinary app can install
itself silently.

## Why the APKs live apart from the source

Two reasons, both mechanical:

- The updater's check is **unauthenticated**, so it cannot see a private repository at
  all — it would only ever get a 404.
- It reads **`/releases/latest`**, which is a single pointer per repository. Two apps
  sharing one release host would each be offered the other's build as their newest
  version.

So: one release repo per app.

## Verifying a download

Every APK here is signed with the same key, whose SHA-256 certificate digest is:

```
0414123f045a39ea1c204722e0ae3e71c3bdc4c360270740eb47deb97b89bca4
```

```bash
apksigner verify --print-certs notivault-v1.2.0.apk
```

This matters more than usual. Android will only replace an installed app in place if the
new APK carries the **same signing key** and a **higher versionCode**; fail either and the
only way to install is to uninstall first — which destroys the notification database and
the one-time `WRITE_SECURE_SETTINGS` adb grant.

The app checks all three itself, reading them out of the downloaded archive rather than
trusting this page, and refuses to install on a mismatch.
