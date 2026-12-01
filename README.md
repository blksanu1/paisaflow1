# PaisaFlow PWA starter

This is a phone-friendly, installable web-app starter for PaisaFlow.

## Files
- `index.html` — the app interface and transaction logic
- `manifest.webmanifest` — install/PWA metadata
- `sw.js` — basic offline app-shell caching
- `icon.svg` — app icon

## Publish with GitHub Pages (phone-friendly)
1. Create a **public** GitHub repository named `paisaflow`.
2. Upload all four files from this folder to the repository root (not inside another folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your address will look like:
   `https://YOUR-USERNAME.github.io/paisaflow/`
7. Open that HTTPS address in Chrome on Android and check that the app loads.

## Package as an Android APK
1. Open https://www.pwabuilder.com/ in Chrome.
2. Paste the published GitHub Pages URL and start.
3. Fix any manifest/PWA warnings shown by the checker.
4. Choose **Package for Stores → Android** and follow the signing/package steps.
5. Save the generated ZIP and signing key safely. The test APK is generally inside the generated ZIP; follow PWABuilder's current instructions.

## Important data note
This starter stores transactions in browser local storage on this device. It has no login, cloud sync, server backup, encryption-at-rest guarantee, or multi-device sync. Export a JSON backup regularly. Do not use it as a secure bank account or store highly sensitive financial details.

## Scope note
This is a working starter project with income/expense tracking, local persistence, CSV export, and JSON backup/restore. It is not a direct export of the earlier in-chat prototype's full feature set (such as debts, savings goals, budgets, and reports); those need to be added and tested before treating this as the complete PaisaFlow app.
