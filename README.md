# TwinDeck DJ (Android)

## Get the APK

**Android Studio (computer):** open this folder, wait for the sync to finish, then
Build > Build App Bundle(s) / APK(s) > Build APK(s).
The file is in `app/build/outputs/apk/debug/app-debug.apk`.

**GitHub (no Android Studio):** create a repository and upload everything in this folder,
including the hidden `.github` folder. Open the Actions tab, run "Build APK", and download
`TwinDeck-apk` when it finishes.

Copy the APK to your phone, open it, and allow "Install unknown apps" when asked.
Needs Android 10 or newer.

## What it does not do
- "Parts" (vocal, melody, bass, drums) uses tone and stereo filters. It reduces parts, it does not
  cleanly separate them.
- Changing tempo also changes pitch (no key lock).
- No streaming services, video decks or DJ controller (MIDI) support.
- Headphone preview needs a splitter cable: left is headphones, right is speakers.
- BPM and key are estimates. Use Tap BPM, BPM x2 / half and Set grid to correct them.

The whole app is `app/src/main/assets/index.html`.
