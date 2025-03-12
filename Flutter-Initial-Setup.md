# 🚀 Setting Up Flutter Project (For New Users)

## 📥 1. Cloning the Repository
 * To get started, clone the repository using **Git**:

   ```sh
   git clone https://github.com/your-username/your-repo.git

 * Replace your-username and your-repo with your actual GitHub username and repository name.

 * Navigate into the project directory:
   ```sh
   cd your-repo


***

## 🛠 2. Install Dependencies
* Before running the app, install the necessary Flutter dependencies:
   ```sh
   flutter pub get

***

## 🔧 3. Setting Up Firebase (If Required)

* If the project uses Firebase, ensure you have Firebase CLI installed:
   ```sh
   npm install -g firebase-tools

* Log in to Firebase:
   ```sh
   firebase login

* Initialize Firebase:
   ```sh
   firebase init

 Ensure that your Firebase configuration files (google-services.json for Android, GoogleService-Info.plist for iOS) are placed in the appropriate directories.

***

## 🔧 4. Update Android Settings (If Required)

### Increase minSdkVersion to 23
* Modify _android/app/build.gradle_ and update the _defaultConfig_:

   ```sh
   android {
    defaultConfig {
        minSdkVersion 23
        targetSdkVersion 34
    }
   }

***

## 🔧 5. Fix Android NDK Issue (If Required)

* If you encounter an error related to the **NDK source.properties file**, follow these steps:

1. **Check Installed NDK Versions**
   ```sh
   ls -la ~/Library/Android/sdk/ndk/

2. **Reinstall the Correct NDK Version**
   ```sh
   sdkmanager --install "ndk;27.0.12077973"

* If _sdkmanager_ is not found, install Android Command Line Tools:
   ```sh
   brew install --cask android-commandlinetools

* Then run:
   ```sh
   sdkmanager --install "ndk;27.0.12077973"

***

## 🏗 6. Running the App

* To run the app on a connected device or emulator:
   ```sh
   flutter run

***

## ✅ 7. Additional Commands
* To Check for Issues:
   ```sh
   flutter doctor

* To Clear Cache:
   ```sh
   flutter clean

* To Upgrade Flutter:
   ```sh
   flutter upgrade

## 📜 Need Help?

* For more details, check out:
• [Flutter Documentation](https://flutter.dev/docs)
• [Dart Language Guide](https://dart.dev/guides)
• [GitHub Docs](https://docs.github.com/en)