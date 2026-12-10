# DJ Deck - build the APK

## Option A: Android Studio (easiest)
1. Install Android Studio: https://developer.android.com/studio
2. File > Open and pick this DJDeck folder. Wait for the Gradle sync to finish (internet needed the first time).
3. Build > Build Bundle(s) / APK(s) > Build APK(s), then click "locate".
4. The file is app/build/outputs/apk/debug/app-debug.apk

## Option B: command line
With the Android SDK installed and ANDROID_HOME set:
    ./gradlew assembleDebug        (Windows: gradlew.bat assembleDebug)

## Install
Copy app-debug.apk to your phone and open it. Allow installs from that source when asked.

The app is fully offline (the BENNI font is built in), runs full screen in landscape, and LOAD opens your phone's file picker for MP3s.
The whole controller lives in app/src/main/assets/index.html.

## Option C: build in the cloud with GitHub (no Android Studio)
Push this folder to a new GitHub repository. The included workflow (.github/workflows/build.yml) builds the APK automatically.
Then open the repo > Actions > the latest "Build APK" run > Artifacts > DJ-Deck-APK.
