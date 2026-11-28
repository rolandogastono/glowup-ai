# GlowUp AI (Android PWA)

This is a free, installable web app starter. It stores routine checkmarks, journal notes, and photos locally in the browser on the device.

## Important limitations
- The in-app helper is an offline rule-based guide, not live ChatGPT or a medical professional.
- The "Chat with ChatGPT" button opens ChatGPT separately. Embedding live ChatGPT requires a secure server and API billing; never put an API key in a phone app.
- Photos and notes stay in this browser's local storage. Clearing browser data can erase them. Export a backup if needed.
- This app does not diagnose skin conditions or rate appearance.

## Put it online for free
A Progressive Web App must be served over HTTPS to install and use offline features. You can use a free static host such as GitHub Pages:
1. Create a GitHub account with help from a parent/guardian if needed.
2. Create a new public repository named `glowup-ai`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
4. In repository Settings -> Pages, choose deploy from the `main` branch and `/ (root)`.
5. Wait for the HTTPS Pages URL to appear.

## Install on Android
1. Open the HTTPS site in Chrome on your Android phone.
2. Tap Chrome's three-dot menu.
3. Choose "Install app" or "Add to Home screen".
4. Confirm. GlowUp AI will appear with your other apps.

## Run locally for a preview
Open `index.html` in a browser. Installation/offline caching require HTTPS hosting.
