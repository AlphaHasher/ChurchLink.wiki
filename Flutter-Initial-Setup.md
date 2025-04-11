## Getting Started

This repository contains the SSBC Mobile App. Follow the steps below to set up the project on your local machine.

### **1. Clone the Repository**


### **2. Install Dependencies**
```sh
flutter pub get
```

### **3. Setup Firebase**
Make sure to add your Firebase config files in the appropriate locations for each platform:

- Android: Place `google-services.json` in the following directory:
`/frontend/app/android/app/`

- iOS: `GoogleService-Info.plist` goes somewhere as well, I've haven't got a clue, I don't use apple.

### **4. Update Android Settings**
#### **Increase minSdkVersion to 23**
Modify `android/app/build.gradle` and update the `defaultConfig`:
```gradle
android {
    defaultConfig {
        minSdkVersion 23
        targetSdkVersion 34
    }
}
```

### **5. Fix Android NDK Issue**
If you encounter an error related to the **NDK source.properties file**, follow these steps:
#### **Check Installed NDK Versions**
```sh
ls -la ~/Library/Android/sdk/ndk/
```
#### **Reinstall the Correct NDK Version**
```sh
sdkmanager --install "ndk;27.0.12077973"
```
If `sdkmanager` is not found, install Android Command Line Tools:
```sh
brew install --cask android-commandlinetools
```
Then run:
```sh
sdkmanager --install "ndk;27.0.12077973"
```

### **6. Run the App**
```sh
flutter run
```

### **7. Additional Commands**
#### **Clean Project**
```sh
flutter clean
flutter pub get
```
#### **Check Installed Flutter Version**
```sh
flutter doctor
```

### **8. Troubleshooting**
If you face issues, try running with additional logs:
```sh
flutter run --verbose
```

For more details, check the Flutter documentation: [Flutter Docs](https://flutter.dev/docs).

**9. 🔑 Firebase Authentication Setup: SHA Keys**

To enable Firebase Authentication (Google Sign-In, email, etc.), you need SHA keys.

**⬇️ Get Development SHA Keys:**

1.  Run `./gradlew signingReport` (macOS/Linux) or `.\gradlew signingReport` (Windows) in your project root. 💻
2.  Find the "debug" variant. Copy the SHA1 and SHA256 fingerprints. 🔎

**➕ Add SHA Keys to Firebase:**

1.  Go to Firebase Console > Project Settings > Your Apps > Select your Android app. 🌐
2.  Click "Add fingerprint" and paste the SHA1 (and SHA256) key(s). Save. ✅

**⚠️ Important:**

*   These are *debug* SHA keys. Release keys are different and needed for production. 🚀
*   Never commit keystore files to version control. 🔒



