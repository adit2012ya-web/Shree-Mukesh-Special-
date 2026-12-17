# Shree Mukesh Special — Website + Android-installable PWA

## Included
- Premium maroon-and-gold responsive website
- Android installable PWA (Add to Home Screen in Chrome)
- English/Hindi language switch
- Jhal Mixture and Hing Mixture product sections
- Call and WhatsApp ordering for 9334068022
- Google Maps link supplied for the business
- Basic offline shell caching

## Add your product photos
Put your existing images in the `images/` folder using these exact names:
- `jhal-mixture-poster.png`
- `hing-mixture-promo.png`

Optional third image: `hing-mixture-pack-back.jpg` (not currently displayed).

## Publish the website with GitHub Pages
1. Open your repository: https://github.com/adit2012ya-web/Shree-Mukesh-Special-
2. Choose **Add file → Upload files**.
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and the `images` folder.
4. Commit the upload to the `main` branch.
5. Open **Settings → Pages**.
6. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your expected address is:
   https://adit2012ya-web.github.io/Shree-Mukesh-Special-/

## Install on Android
1. Open the published website in Google Chrome on Android.
2. Tap Chrome's three-dot menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. The app icon will appear on your phone.

This creates an installable web app (PWA), not a Play Store APK. A signed native Android package and Play Store release require a separate Android build and signing/release steps.

## Before launch
- Check that the Maps link opens the correct business location.
- Add product photos to the images folder.
- Add confirmed product descriptions, prices, pack sizes, business address and opening hours if you want them shown. No prices or reviews have been invented.
