# NX Auction Android APK - build notes

Last build: v1.1, 26 December 2026.

## Download
https://nirav-arcade.github.io/nx-auction/NX-Auction-v1.1.apk
759,200 bytes, sha256 c1f2bd2c89304f7caf50763367ec7037644f518d301c01eff5150dd63d5e30b1

## App identity
- App name: NX Auction
- Package: com.nxlegend.nxauction
- versionCode 2, versionName 1.1
- minSdk 24, targetSdk 34, portrait, adaptive gold "N" icon
- Only permission: android.permission.INTERNET

## Signing key
- Signed with APK signature schemes v1 + v2 + v3.
- Signing certificate SHA-256:
  d50773b1f3dcf1170f2562f56996123c675fa421eadeef35f53b6da207898994
- The keystore and its password are deliberately NOT in this repository. They are
  held privately by the app owner. Never commit them, together or separately: with
  both, anyone could sign a modified APK that installs over the real app as an update.
- IMPORTANT: the v1.0 APK from 25 December 2026 was signed with a DIFFERENT key that
  was not kept. v1.1 keeps the same package name but uses the key above, so it will
  not install over an existing v1.0 - Android shows "App not installed". Fix once:
  uninstall the old NX Auction (its data is only local game history), then install
  v1.1. Every later update arrives from the website, with no APK download.
- If a key is ever lost again, the recovery is the same and small: sign with a new key
  and uninstall the old app once. Nothing else breaks.

## How the app works (hybrid)
A thin WebView shell around the live game at https://nirav-arcade.github.io/nx-auction/
- Internet available: loads the live page, so a site deploy reaches the phone at once,
  with no APK download and no install.
- No internet: the WebView cache serves the last page it fetched.
- No cache yet: the copy inside the APK (assets/index.html) runs, so the app is never blank.
- No in-app update button and no in-app downloads. Progress is kept by the page itself.

## Bundled copy
assets/index.html is the live index.html with the Google Fonts <link> replaced by
base64 @font-face blocks (Sora + Bebas Neue), so the offline copy looks like the
online one. Nothing else is changed. All announcer clips are inline data URIs.

## Build recipe (no Gradle)
1. Toolchain
   - build-tools 34: https://dl.google.com/android/repository/build-tools_r34-linux.zip
   - platform android.jar: https://dl.google.com/android/repository/platform-35_r02.zip
   - JDK 17: https://api.adoptium.net/v3/binary/latest/17/ga/linux/x64/jdk/hotspot/normal/eclipse
2. Resources and assets
   - res/: mipmap icons (gold "N", legacy + adaptive), values/strings.xml, values/colors.xml
   - assets/index.html as described above
3. Build
   aapt2 compile --dir res -o build/res.zip
   aapt2 link -o build/base.apk -I android.jar --manifest AndroidManifest.xml \
     build/res.zip -A assets --min-sdk-version 24 --target-sdk-version 34 \
     --version-code 2 --version-name 1.1 --auto-add-overlay
   javac -source 8 -target 8 -bootclasspath android.jar -d build/classes \
     src/com/nxlegend/nxauction/MainActivity.java
   d8 --lib android.jar --min-api 24 --output build/dex build/classes/com/nxlegend/nxauction/*.class
   (cd build/dex && zip -q -u ../base.apk classes.dex)
   zipalign -f -p 4 build/base.apk build/aligned.apk
   apksigner sign --ks <keystore> --ks-key-alias nxauction --min-sdk-version 24 \
     --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true \
     --out NX-Auction-v1.1.apk build/aligned.apk
4. Publish: commit the APK to this repository (GitHub Pages serves it under /nx-auction/),
   then verify with curl that the URL returns 200 and the expected byte size.

## Known, pre-existing (not caused by the APK)
The page tries to fetch assets/audio/pname/<n>.mp3 for player-name clips. Those files
are not in the repository and return 404 on the live site as well; the code catches the
failure and uses the inline clips. Offline therefore behaves exactly like online.
