# Banda Playlist - Github to APK

Banda Playlist - Musician App. 1ST Set / 2nd Set, All Songs A-Z sa main page, 20px title sa setlist, vertical 3-dot, checkbox Add Song, dialog English.

## Paano mag-build ng .APK sa Github (libre, walang Android Studio)

1. Gumawa ng bagong repo sa Github, hal. `banda-playlist-apk`
2. I-unzip mo tong .zip, i-upload lahat ng files (www/, capacitor.config.json, package.json, .github/)
3. Pumunta sa repo > Actions tab > hanapin "Build APK" > Run workflow > Run
4. Hintayin matapos (2-5 min). Punta sa Actions > latest run > Artifacts > i-download `banda-playlist-apk`
5. Yung .apk na yun, i-install mo sa Android phone mo.

## Paano mag-update
Pag may bagong edit dito sa Meta AI, hingi ka lang ulit ng bagong .zip, palitan mo lang yung www/index.html sa Github, tapos Run workflow ulit.

## Note
- Hindi makakapagpakita ng pictures galing sa link - blocked.
- Yung Github version ay hiwalay sa Meta AI app, hindi auto-sync.
