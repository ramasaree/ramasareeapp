# Rama Saree Showroom — Android App

This is a ready-made Android Studio project that wraps your website
(https://gentle-druid-75a1b0.netlify.app/) as a real app, with WhatsApp
ordering links opening directly in the WhatsApp app.

Everything below is 100% free.

## 1. Install Android Studio (free)
Download from https://developer.android.com/studio and install it (Windows/Mac/Linux).

## 2. Open this project
- Unzip the folder you downloaded.
- Open Android Studio → "Open" → select the `RamaSareeApp` folder.
- Wait for Gradle to sync (first time takes a few minutes, needs internet — it
  downloads the Gradle build tool automatically).

## 3. Run it on your phone (to test)
- Enable Developer Options + USB Debugging on your Android phone
  (Settings → About phone → tap "Build number" 7 times → Developer Options appears).
- Plug your phone in via USB, click the green ▶ Run button in Android Studio.
- The app installs and opens on your phone.

## 4. Build an installable file (APK) — no Play Store needed
- In Android Studio: Build → Build Bundle(s)/APK(s) → Build APK(s).
- It creates a file at `app/build/outputs/apk/debug/app-debug.apk`.
- Send that `.apk` file to anyone (WhatsApp, Google Drive, email, USB).
- On their phone, they tap the file, allow "Install unknown apps" when
  prompted, and it installs — no Play Store, no cost, no account needed.
  This is called "sideloading" and is completely legal and free.

## 4b. Don't want to install Android Studio at all? Build in the cloud (free, browser-only)

This project includes a `.github/workflows/build.yml` file that builds the
APK for you automatically using GitHub's free servers. All you do is upload
the folder — no software installed on your computer.

1. Go to https://github.com and make a free account (if you don't have one).
2. Click the "+" (top right) → "New repository". Name it e.g. `rama-saree-app`.
   Keep it Public (public repos get free unlimited build minutes). Create it.
3. On the new repo page, click "uploading an existing file" (or Add file →
   Upload files). Drag in the **entire unzipped `RamaSareeApp` folder contents**
   (all files, including the hidden `.github` folder — if your browser hides
   it, unzip on a computer first and make sure "show hidden files" is on, or
   use GitHub Desktop instead, also free).
4. Commit the files. Go to the "Actions" tab of your repo — a build will
   start automatically (or click "Build APK" workflow → "Run workflow" if it
   doesn't).
5. Wait 2-3 minutes for it to finish (green checkmark).
6. Click the finished run → scroll down to "Artifacts" → download
   `RamaSareeShowroom-app.zip`. Unzip it — that's your `app-debug.apk`.
7. Send that APK to any Android phone and tap to install (sideload), exactly
   as described in step 4 above. No Play Store, no Android Studio, no cost.

## 5. If you DO want it on the Play Store later
- Google charges a one-time $25 registration fee for a Play Console account
  (https://play.google.com/console) — this is Google's fee, not optional,
  and there's no free workaround for it.
- You'd then need a signed "release" build instead of the debug APK:
  Build → Generate Signed Bundle/APK → follow the wizard to create a keystore
  (keep this file and its password safe forever — you need it for every future update).
- Upload the resulting `.aab` file, fill in the store listing (I can help
  write the description, and you'll need 2-8 screenshots of the app plus a
  simple privacy policy page, which I can also draft for you), and submit
  for review (Google usually takes a few days to ~2 weeks for a new app).

## Notes
- The app currently points at your live Netlify URL, so any changes you make
  to the website show up in the app automatically — you don't need to rebuild
  the app when you update your site content.
- If you ever change your website's URL, update `SITE_URL` in
  `app/src/main/java/com/ramasaree/showroom/MainActivity.java`.
