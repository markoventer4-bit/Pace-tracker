PACE — Android-installable PWA starter

Files:
- index.html: PACE tracker
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icons/: app icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost) for installation and service workers.
Opening index.html directly from Downloads will NOT enable PWA installation.

To install on Android:
1. Host the contents of this folder on an HTTPS static host.
2. Open the HTTPS address in Chrome on Android.
3. Use Chrome's menu > Install app (or Add to Home screen, depending on Chrome version).

Before public release:
- Test backup/restore and data persistence on multiple Android devices.
- Add privacy policy and support contact.
- Review data collection and Play Console requirements.
- Do not treat this starter as a Play Store APK/AAB; it is a PWA bundle.
