# BC's Rickshaw Adventure — Android APK Builder

This is a starter Android WebView project that packages your HTML game as an Android APK.

## App settings
- App name: BC's Rickshaw Adventure
- Package name: `com.bcs.rickshawadventure`
- Orientation: Landscape
- Minimum Android version: Android 6.0 (API 23)

## 1. Add your actual game
1. Open `app/src/main/assets/`.
2. Replace the sample `index.html` with your real game `index.html`.
3. Copy every local file/folder used by the game into this same `assets` folder.
   Keep paths and folder names exactly the same as in your HTML (for example `assets/`,
   `js/`, `css/`, `models/`, `sounds/`).
4. Make sure the main file is named exactly `index.html`.

If your game loads libraries, textures, audio, or models from external websites, those
may require internet access and may not work offline. For a fully offline game, include
all required files locally.

## 2. Upload to GitHub
1. Create/open your GitHub repository.
2. Upload the contents of this ZIP (not the ZIP file itself) to the repository root.
3. Commit the files to the `main` branch.

## 3. Build the APK
1. Open your repository on GitHub.
2. Open the **Actions** tab.
3. Select **Build Android APK**.
4. Tap **Run workflow** if it has not started automatically.
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run and find **Artifacts**.
7. Download `BCs-Rickshaw-Adventure-debug-apk`.
8. Extract the downloaded artifact ZIP. The APK inside is `app-debug.apk`.

## Important notes
- This workflow creates a **debug APK** for testing, not a Play Store release.
- Keep your signing key private. Do not upload passwords or keystore files to a public repository.
- If your game needs special Android permissions, native plugins, or a custom launcher icon,
  configure those separately.
- If you already have an existing project, back it up before replacing files.
