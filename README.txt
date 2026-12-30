# PACE — release bundle

This is a Progressive Web App (PWA) release bundle for GitHub Pages.

## Publish the update
1. Open the repository `markoventer4-bit/Pace-tracker` on GitHub.
2. Open the repository's root folder.
3. Upload/replace `index.html`, and upload `manifest.webmanifest` and `sw.js`.
4. Upload the entire `icons` folder (including all files inside it).
5. Commit the changes to the branch/folder currently used by GitHub Pages.
6. Wait for GitHub Pages to finish deploying, then open the live site in Chrome.

## Install on Android
Open the live PACE website in Chrome. If Chrome offers an install option, use the browser menu > Install app / Add to Home screen. The app also displays an Install PACE button when the browser exposes the install prompt.

## Important
- Training data remains stored locally in that browser/device. It is not cloud-synced or shared between devices.
- Export a JSON backup before changing phones or clearing browser data.
- This bundle does not create an Android App Bundle (AAB) or publish to Google Play. A Play Store release needs a separate Android packaging and testing process, plus an eligible adult-managed Play Console account if the developer is under 18.
- Premium payments, user accounts, and subscriptions are not included yet.
