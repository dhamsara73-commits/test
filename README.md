# NYRO
## Build on GitHub
1. Create a repository and push everything in this folder (include the hidden .github folder).
2. Open the Actions tab and wait for "Build APK".
3. Download the NYRO-apk artifact, unzip it, install app-debug.apk.
Uninstall older NYRO builds first. Each CI debug build may use a different key.
## Build on a computer
npm install && npx cap sync android && npx cap open android
## Files
- www/index.html: the interface (colours are --a and --b)
- MusicPlugin.java: phone music scanning
