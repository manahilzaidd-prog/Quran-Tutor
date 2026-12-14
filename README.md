# Quran Tutor (offline) - starter project

## Build
1. Install Android Studio, open this folder (it creates the Gradle wrapper for you), let it sync.
2. Download a Vosk Arabic model from https://alphacephei.com/vosk/models (pick the smallest Arabic one that
   works well on your phone; check its size and licence). Unzip so that app/src/main/assets/model-ar/
   directly contains the model files (am, conf, graph, ...).
3. Add recitations (several qaris): run `python3 tools/get_audio.py <ReciterFolder> 1 112 113 114` on your PC
   (e.g. Alafasy_128kbps, Husary_128kbps; check the folder names and the terms on the source site first).
   Files land in assets/audio/<Reciter>/001001.mp3 and each reciter appears in the app's dropdown.
   No recitation is copyright-free: keep CREDITS.md updated and use them within the source's terms.
4. Build > Build APK(s). Copy app-debug.apk to the vivo, allow "Install unknown apps", install.

## Add more surahs
Download quran-uthmani.txt from tanzil.net/download into tools/, then run
`python3 tools/make_surahs.py 112 113 114` (or no arguments for all 114). Every JSON in assets/quran
appears automatically in the surah dropdown. Each ayah's best score is saved on the phone.
Tip: bundle only the surahs you need, since audio and model dominate the APK size.

## How correction works
Vosk transcribes without harakat. Aligner.kt strips diacritics from the expected text, then aligns it
to the heard words (edit distance). Green = match, red = different word, orange = missed.
Limits: it catches wrong/missing words, NOT tajweed (madd, ghunnah, qalqalah) or harakat mistakes.
Do not use free recognition output as a religious verdict; have a teacher confirm.
