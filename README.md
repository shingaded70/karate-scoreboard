# Karate Scoreboard

Kumite scoreboard, match maker and kata scoring for karate tournaments. **One project, two apps: Android phones and Windows laptops.**

**© 2026 Dhiraj Shingade. All rights reserved.** See [LICENSE](LICENSE).

## What it does

### Kumite
- Match clock, AKA (red) and AO (blue) names, yuko / waza-ari / ippon, undo, senshu and penalties (CH1, CH2, CH3, HC, H)
- The winner comes from the match: higher score, then senshu, then hansoku. Only a true tie lets the judges choose. A match stops by itself at an 8-point lead
- Winner pop-up after every match, **New match** in one tap, works in portrait and landscape

### Match maker
- Several **lists** (for example one per weight or age group), each with its own players and bracket
- Everybody is paired in round 1, at most one bye per round, nobody gets two byes in a row
- Bracket chart (AKA red on top, AO blue below), late players, results list, PDF for every match and for the bracket

### Kata
- **Scoring (ranking):** 7 or 5 judges, technical 70% and athletic 30%, highest and lowest dropped, one final score out of 10, chart and winner
- **Scoring (bouts):** competitors are paired, the judges score both, the higher average wins (6 players: 3 bouts, then 2, then the final)
- **Referee votes:** each judge votes AKA or AO, most votes wins

### Everywhere
- **Referee phones:** judges score or vote on their own phones through a browser. A random 6-digit PIN protects the connection
- **Big screen:** full-screen display for a TV or projector, by cable or in a TV or laptop browser, following the scoring device live
- **Organization name and logo** on every PDF and on the big screen
- **Backup and restore**, **CSV export** for Excel, PDF results. PDFs are made only when you tap a PDF button

## Folders
| Folder | What it is |
|---|---|
| `web/` | The scoreboard pages (`index.html`, `judge.html`, `display.html`). **One copy, used by both apps** |
| `android/` | The Android app (Java, Gradle) |
| `windows/` | The Windows program (Electron) |
| `docs/` | User guide (English and Hindi), licence agreement draft, logo |
| `tools/` | `build_display.py` rebuilds `web/display.html` after you change the display part of `web/index.html` |

## Get the installers (no tools needed on your computer)
1. Make a **private** repository on GitHub
2. Upload `KarateScoreboard.zip` (do not unzip it)
3. Create the file `.github/workflows/build.yml` (or replace the old one) with this text:

```yaml
name: Build Android and Windows

on:
  workflow_dispatch:

jobs:
  android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Unzip the project
        run: unzip -q KarateScoreboard.zip
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Build APK
        working-directory: KarateScoreboard/android
        run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: Android-APK
          path: KarateScoreboard/android/app/build/outputs/apk/debug/app-debug.apk

  windows:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - name: Unzip the project
        run: Expand-Archive -Path KarateScoreboard.zip -DestinationPath .
        shell: pwsh
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install
        working-directory: KarateScoreboard/windows
        run: npm install
      - name: Build installer
        working-directory: KarateScoreboard/windows
        run: npm run dist
      - uses: actions/upload-artifact@v4
        with:
          name: Windows-Installer
          path: KarateScoreboard/windows/dist/*.exe
```

4. Open **Actions > Build Android and Windows > Run workflow**. After a few minutes both jobs show a green tick. Open the run and download from **Artifacts**:
   - **Android-APK**: unzip it, install `app-debug.apk` on Android phones
   - **Windows-Installer**: unzip it. It holds the installer (`Karate Scoreboard Setup 1.0.0.exe`) and a portable program (no installation)

If you unzip the project and upload its files instead, use the file `.github/workflows/build.yml` that is inside the zip.

To build on your own computer: Android Studio opens the `android` folder. For Windows install Node.js, then in the `windows` folder run `npm install` and `npm run dist`.

## Install
- **Android:** open `app-debug.apk`, allow installing from outside the Play Store. Every APK uses the same signing key (`android/app/karate-signing.p12`), so a new APK installs over the old one and keeps the saved data. The first APK made before this key existed must be uninstalled once
- **Windows:** run the installer. When you tap **Settings > Start connection** for the first time, Windows asks to allow network access: tick **Private networks** and tap **Allow access**. If Windows says "unknown publisher" (the program is not signed), tap **More info > Run anyway**. Files are saved in `Documents\KarateScoreboard`; on Android in `Downloads/KarateScoreboard`

## Referee phones and big screen
1. On the main device (phone or laptop) tap **Settings > Start connection**. It shows an address and a 6-digit PIN
2. Put every device on the same Wi-Fi, or on the hotspot of the main device. No internet is needed
3. Judges open the address in a phone browser, choose their seat and type the PIN
4. For a TV: open the **TV address** (it ends with `/display?pin=...`) in the TV or laptop browser

## Security
Random 6-digit PIN, a device is locked for one minute after 5 wrong PINs, the apps open only their own pages, saved data stays on the device. Keep the repository **private**: it holds the Android signing key. For the Play Store make a new key that is never uploaded. Turn on two-step verification on your GitHub and Google accounts.

## Notes
- Kata scoring follows the WKF system as publicly described. **Always check it against the rules of your own tournament or federation.**
- This app is not made by or connected to the World Karate Federation or any other federation
- The software is provided "as is", without warranty of any kind

## Copyright and licence
Copyright (c) 2026 Dhiraj Shingade. All rights reserved. The apps, their source code, logo and documentation may not be copied, modified, distributed or sold without written permission. Using the apps to run karate events is allowed. Full text: [LICENSE](LICENSE).
