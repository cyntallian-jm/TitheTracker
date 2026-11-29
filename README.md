# Tithe Tracker (Android app)

Your income and expense tracker with automatic envelopes (10% tithe first), money lent, and Dave Ramsey's 7 Baby Steps.

**Your data is stored on your phone.** Nothing is sent online and the app needs no internet.
To keep a safe copy, open **Settings → Back up data**. A backup file is saved to your phone's **Downloads** folder.
Use **Restore backup** to load it on a new phone or after reinstalling.

---

## Turn this into an app on your phone (no computer setup needed)

You'll use GitHub's free build service to make the installable `.apk` file.

1. Create a free account at https://github.com and sign in.
2. Tap **+ → New repository**. Name it `TitheTracker`, choose **Private**, and tap **Create repository**.
3. On the new repository page, tap **uploading an existing file**.
   Unzip `TitheTracker.zip` on a computer first, then drag in **everything inside** the `TitheTracker` folder
   (including the hidden `.github` folder), and tap **Commit changes**.
   *Tip: on a computer, GitHub's upload page keeps folders when you drag the whole set in.*
   *If the `.github` folder didn't upload* (some file managers hide it), tap **Add file → Create new file**,
   type `.github/workflows/build-apk.yml` as the name, paste in the contents of that file from the zip, and commit.
4. Open the **Actions** tab. A job called **Build APK** starts automatically and takes about 3–5 minutes.
   If it doesn't start, choose **Build APK → Run workflow**.
5. When it shows a green tick, open the run and download **TitheTracker-apk** under *Artifacts*.
   It downloads as a zip. Unzip it to get `app-debug.apk`.
6. Send `app-debug.apk` to your phone and open it. Android will ask you to allow installing apps
   from this source. Allow it, then tap **Install**.

## Or build it with Android Studio

1. Install Android Studio from https://developer.android.com/studio
2. **File → Open** and choose the `TitheTracker` folder. Wait for it to finish syncing.
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**, or plug in your phone and press **Run**.

---

## Good to know

- **Updating the app:** install a newer `app-debug.apk` over the old one. Your data stays.
- **Uninstalling the app or tapping "Clear data" deletes your data.** Make a backup first.
- Android's own phone backup (Google backup) also includes this app's data when it's turned on.
- The app's screen lives in `app/src/main/assets/index.html`.
