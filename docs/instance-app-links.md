# Instance App Links (per-instance opt-in)

This document explains how instance owners can opt their domain into deep-linking with the Immich mobile app, and what the app change in this branch provides.

TL;DR
- The official Immich app currently auto-verifies only `my.immich.app`.
- This branch adds a generic, non-verified `https` intent-filter so instance domains can offer links that open the app without rebuilding the APK. This is a fallback (non-autoVerify) and does not provide the same security/automatic behavior as Android App Links.
- For true auto-verified App Links, the domain must host a Digital Asset Links file (`/.well-known/assetlinks.json`) AND be declared in the app's AndroidManifest (which requires an updated APK including that host).

What changed in this branch
- Android: Added a scheme-only https intent-filter to the app's main activity. This permits the app to receive https links from any host, letting instance-hosted links be offered to open the app.
  - File changed: `mobile/android/app/src/main/AndroidManifest.xml`
- Docs: Added this file with guidance for instance admins and maintainers.

How Mastodon-style opt-in works (reminder)
1. The app declares intent-filters for https links in its APK (and typically uses `android:autoVerify="true"` for specific hosts).
2. Instance owners that want to opt in host `/.well-known/assetlinks.json` on their domain with a statement that points to the official app (package name and signing key).
3. Android verifies the domain (Digital Asset Links) and will then open links directly in the app for verified hosts.

Why we still need a manifest change
- Android will only auto-verify the hosts that are declared in the app's intent-filters in the APK. There is no supported mechanism for an installed app to request verification for arbitrary new hosts at runtime without changing the manifest (i.e., shipping a new APK that declares the host).

What instance owners can do now (with this branch / custom APK)
Option A — No rebuild (using this branch's APK):
- Host deep links on your instance (e.g. `https://your.instance.example/photos/123`).
- The app will be offered as an option to open the link in many contexts (browsers may show an "Open with" chooser). This is NOT auto-verified.
- Recommended: in the app, validate incoming link parameters server-side (tokens, path formats) to avoid accidental opening or link spoofing.

Option B — True auto-verified App Links (recommended for the best UX):
1. Instance admin hosts `https://your.instance.example/.well-known/assetlinks.json` with an entry pointing to the Immich Android app package and the app signing certificate fingerprint.
2. The app APK must declare `android:host="your.instance.example"` in the intent-filter (i.e., the host must be in the manifest). That requires shipping an APK that includes that host in AndroidManifest.xml and is signed with the same key referenced in the assetlinks.json.
3. Once the domain is declared and the assetlinks.json matches the app's signing key and package name, Android will auto-verify and open links directly.

Sample assetlinks.json (replace PACKAGE_NAME and SHA256_FINGERPRINT):

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "app.alextran.immich",
      "sha256_cert_fingerprints": [
        "YOUR:APP:SHA256:FINGERPRINT:HERE"
      ]
    }
  }
]
```

Notes on iOS
- iOS Associated Domains are controlled by entitlements embedded in the app binary. Like Android, iOS requires the domain to be listed in the app entitlements to be fully associated. There is no runtime way for a distributed app to accept arbitrary domains as associated domains without a rebuild and re-sign.

Security considerations
- Scheme-only (non-verified) intent-filters are susceptible to less secure handling: other apps or malicious pages can craft links that may be offered to open the app. Always validate the incoming URL and any parameters in-app and server-side.
- Prefer encouraging instance owners to host `/.well-known/assetlinks.json` and work with the upstream app team to include (or periodically ship) the most common instance hosts in the app manifest if wide auto-verify support is desired.

Next steps for upstream maintainers (proposal)
- Keep the `my.immich.app` auto-verified filter as the default centralized experience.
- Merge this non-verified https intent-filter as a fallback for immediate per-instance deep link support.
- Optionally maintain a curated list of additional popular instance hosts in the manifest and update it in new releases to allow auto-verify when instance admins host assetlinks.json.
- Document the assetlinks.json example and provide a short guide for instance admins (this doc).

If you want, I can open a PR with this branch against the upstream repo proposing the change and the security notes, or I can open an issue instead. For now this is pushed to your fork on branch `feature/dynamic-app-links`.
