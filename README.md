# Karate Scoreboard

Kumite scoreboard, match maker and kata scoring for karate tournaments, as an Android app.

**© 2026 Dhiraj Shingade. All rights reserved.** See [LICENSE](LICENSE).

---

## What it does

### Kumite
- Match clock with − / + buttons, **HAJIME / YAME** button, sound and vibration when time is up
- AKA (red) and AO (blue) with a name for each player
- Yuko, Waza-ari, Ippon, Undo, Senshu and penalties (CH1, CH2, CH3, HC, H)
- The winner comes from the match: higher score, then senshu, then hansoku. Only a true tie lets the judges choose
- A match stops by itself at an 8-point lead
- **New match** gives blank slots in one tap
- Works in portrait and landscape

### Match maker (Matches tab)
- **Several lists**, for example one per weight or age group. Each list keeps its own players and bracket, so the next list is ready when the first one finishes
- Everyone is paired in round 1. Only one bye per round, and nobody gets two byes in a row
- Bracket chart with AKA (red) on top and AO (blue) below, Start button on every match
- **Add a player** later into a free place, or rebuild the bracket
- Winner, silver and bronze are shown when the final is finished
- Results list with a PDF button for every match and **Clear results**

### Kata
- **Scoring mode:** 7 judges (or 5). Technical 70% and athletic 30%. Highest and lowest scores are dropped. Ranking, average out of 10, bar chart and winner. Ties go to the higher technical score
- **Referee votes mode:** each judge votes AKA or AO. The most votes wins the bout. Bouts, next rounds and a winner
- Several lists, **New competitor** in one tap, and a box to paste many names at once

### Referee phones (Android app only)
Every judge scores or votes on their own phone and the main referee sees it live.
1. Main phone: Kata tab, **Start judge connection**. It shows an address and a 4-digit PIN
2. Put all phones on the same Wi-Fi, or on the main phone's hotspot. No internet is needed
3. Judges open the address in their phone browser, choose their seat (J1 to J7) and enter the PIN
4. The main referee can still type scores for a judge who has no phone

### PDF files
PDFs are made only when you tap a PDF button (a result, the bracket, kata results, a vote result). On Android 10 and newer they are saved in `Downloads/KarateScoreboard`. The tournament name you type is printed on every PDF.

### Your data
Everything is stored on the phone, inside the app. Nothing is sent to any server. Uninstalling the app or clearing its data removes it.

---

## Build the APK

### Option 1: GitHub (no computer tools needed)
1. Create a **private** repository on GitHub
2. Upload `KarateScoreboard.zip` (do not unzip it)
3. Create the file `.github/workflows/build.yml` and paste the workflow below
4. Actions tab, **Build APK**, **Run workflow**
5. When it shows a green tick, open the run and download **KarateScoreboard-apk** from Artifacts. Unzip it and install `app-debug.apk`

```yaml
name: Build APK

on:
  workflow_dispatch:

jobs:
  build:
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
        working-directory: KarateScoreboard
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: KarateScoreboard-apk
          path: KarateScoreboard/app/build/outputs/apk/debug/app-debug.apk
```

### Option 2: Android Studio
Open the `KarateScoreboard` folder, wait for Gradle to finish, then **Build > Generate Signed App Bundle / APK > APK**.

### Updating the app
Upload the new `KarateScoreboard.zip` with the **same file name**, run **Build APK** again and install the new APK over the old one. Every APK is signed with the same key (`app/karate-signing.p12`), so saved data is kept. Keep the repository private because the key is inside it.

---

## Project layout

| Path | What it is |
|---|---|
| `app/src/main/assets/index.html` | The scoreboard, match maker and kata screens |
| `app/src/main/assets/judge.html` | The page judges open on their own phones |
| `app/src/main/java/com/karate/scoreboard/MainActivity.java` | Android shell, PDF saving, bridge to the page |
| `app/src/main/java/com/karate/scoreboard/JudgeServer.java` | Small server on the main phone for referee phones |
| `app/src/main/res/` | App icon and theme |
| `app/karate-signing.p12` | Signing key used for every build |

---

## Notes
- Kata scoring follows the WKF system as publicly described (7 judges, technical 70% and athletic 30%, two highest and two lowest dropped). **Always check it against the rules of your own tournament or federation.**
- This app is not made by, or connected to, the World Karate Federation or any other federation. Their names and logos belong to them.
- The software is provided "as is", without warranty of any kind.

## Copyright and license
Copyright (c) 2026 Dhiraj Shingade. All rights reserved.

The application, its source code, its logo and this documentation are the property of Dhiraj Shingade. They may not be copied, modified, distributed, sold or used to make other software without written permission. Using the installed app to run karate kumite and kata events is allowed. Full text: [LICENSE](LICENSE).
