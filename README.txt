BUILD THE APK WITHOUT INSTALLING ANYTHING (GitHub, free):
1. Create a free account at github.com and make a new repository.
2. Upload ALL files from this folder (including the hidden .github folder) to it.
3. Open the repository's "Actions" tab -> "Build APK" -> wait ~5 minutes.
4. Open the finished run, download "my-watchlist-apk" at the bottom, unzip it.
5. Copy app-debug.apk to your phone and install it (allow "install unknown apps").

BUILD ON YOUR OWN COMPUTER (Node.js 18+, Java 17 and Android Studio needed):
  npm install
  npx cap add android
  npx cap sync android
  cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
