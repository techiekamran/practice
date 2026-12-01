# Android keystore: create it and build a signed APK

A keystore is the file that signs your Android app. Keep it **outside every git repo**, back it up, and never
share the file or its password.

> The old release keystore (`android/matrimonial-release.keystore`) was committed to the app repo, so treat it
> as exposed. Do not use it for production. Use a new one made with the steps below.

---

## Before you start

- **JDK 17** (React Native needs 17; `keytool` comes with it).
- Pick a **strong password** and keep it in a password manager. Never write it in a file in a repo, or in chat.
- You will need the **alias** (a name for the key). This guide uses `shiaahumsafar`.

---

## Windows (PowerShell)

### 1. Make a safe folder (outside all repos)
```powershell
New-Item -ItemType Directory -Force "C:\Users\308674\keystores"
```

### 2. Create the keystore
```powershell
keytool -genkeypair -v -storetype PKCS12 -keystore "C:\Users\308674\keystores\shiaahumsafar-release.keystore" -alias shiaahumsafar -keyalg RSA -keysize 2048 -validity 10000
```
It asks, one at a time: keystore password, your name / organisation / country, `yes` to confirm, then the key
password (press Enter to use the same one; PKCS12 uses one password for both).

If `keytool` is not found, use the full path of your JDK, or Android Studio's `jbr\bin\keytool.exe`.

### 3. Back it up now
Copy the `.keystore` file and the password to two safe places (a password manager and a private backup).
**If you lose either, you can never update the same app on the Play Store with this key.**

### 4. Check it and note the fingerprints
```powershell
keytool -list -v -keystore "C:\Users\308674\keystores\shiaahumsafar-release.keystore" -alias shiaahumsafar
```
This shows the SHA-1 and SHA-256 fingerprints. Add them in Firebase (Project settings, your Android app) if you
use sign-in or phone features there.

### 5. Give the build the key (same PowerShell window you will build in)
```powershell
$env:ANDROID_KEYSTORE_FILE = "C:\Users\308674\keystores\shiaahumsafar-release.keystore"
$env:ANDROID_KEY_ALIAS = "shiaahumsafar"
```
```powershell
$secure = Read-Host "Keystore password" -AsSecureString
$env:ANDROID_KEYSTORE_PASSWORD = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure))
$env:ANDROID_KEY_PASSWORD = $env:ANDROID_KEYSTORE_PASSWORD
```
The password is not left in your command history. The variables disappear when you close the window.

### 6. Build
```powershell
cd "C:\Users\308674\OneDrive - UST\Desktop\projects\personal\matrimonial-mobile\android"
.\gradlew assembleRelease
```
- APK for testers: `app\build\outputs\apk\release\app-release.apk`
- Play Store: run `.\gradlew bundleRelease` instead. File: `app\build\outputs\bundle\release\app-release.aab`

---

## Mac (Terminal, zsh)

### 0. Install JDK 17 (once) and use it
```zsh
brew install --cask temurin@17
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```
Check with `java -version` (it should say 17).

### 1. Make a safe folder (outside all repos)
```zsh
mkdir -p ~/keystores
chmod 700 ~/keystores
```

### 2. Create the keystore
```zsh
keytool -genkeypair -v -storetype PKCS12 -keystore ~/keystores/shiaahumsafar-release.keystore -alias shiaahumsafar -keyalg RSA -keysize 2048 -validity 10000
```
Answer the same questions as on Windows. Then make it readable only by you:
```zsh
chmod 600 ~/keystores/shiaahumsafar-release.keystore
```

### 3. Back it up now
Same as Windows: two safe places for the file and the password.

### 4. Check it and note the fingerprints
```zsh
keytool -list -v -keystore ~/keystores/shiaahumsafar-release.keystore -alias shiaahumsafar
```

### 5. Give the build the key (same Terminal window you will build in)
```zsh
export ANDROID_KEYSTORE_FILE="$HOME/keystores/shiaahumsafar-release.keystore"
export ANDROID_KEY_ALIAS="shiaahumsafar"
```
```zsh
read -s "ANDROID_KEYSTORE_PASSWORD?Keystore password: "; echo
export ANDROID_KEYSTORE_PASSWORD
export ANDROID_KEY_PASSWORD="$ANDROID_KEYSTORE_PASSWORD"
```
The password is typed without showing on screen and is not saved in your history.

### 6. Build
Set the Android SDK location if it is not set already (Android Studio's default is shown):
```zsh
export ANDROID_HOME="$HOME/Library/Android/sdk"
```
```zsh
cd /path/to/personal/matrimonial-mobile/android
chmod +x gradlew
./gradlew assembleRelease
```
- APK for testers: `app/build/outputs/apk/release/app-release.apk`
- Play Store: `./gradlew bundleRelease`. File: `app/build/outputs/bundle/release/app-release.aab`

Note: this keystore is for **Android only**. The iPhone app is signed with Apple certificates in Xcode, not a keystore.

---

## After creating it

1. **Remove the old keystore from git** (in the app repo), then add `*.keystore` to `.gitignore` (keep `debug.keystore`):
   ```
   git rm --cached android/matrimonial-release.keystore
   ```
   The old file stays in git history, which is why that old key should not be used for production.
2. **Reinstalling:** an app signed with the new key will not install over one signed with the old key.
   Testers must uninstall the old app first.
3. **Play Store:** turn on **Play App Signing** when you upload. Your keystore then becomes only the *upload key*,
   and Google keeps the real signing key. If you lose the upload key, Google can reset it.
4. **Staging only:** you can keep using the old key for staging builds if you want to avoid the reinstall. Never
   use it for production.
5. **Never commit** the keystore, never paste its password into a file in a repo, and keep a backup.
