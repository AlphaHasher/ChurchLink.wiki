## 🏗️ Getting Started
Welcome to the Flutter setup guide! This documentation will help you set up your development environment and get started with Flutter.

---

## 🚀 1. Prerequisites
Before installing Flutter, ensure you have the following:

- **Operating System**: Windows, macOS, or Linux
- **Git**: Installed and added to system PATH
- **Code Editor**: (Recommended: Visual Studio Code or Android Studio)
- **Android SDK**: (For Android development)
- **Xcode**: (For iOS development - macOS only)

---

## 🛠️ 2. Installation

### 🔹 Windows
1. Download Flutter SDK from the official site: [Flutter SDK](https://flutter.dev/docs/get-started/install)
2. Extract the files and place them in `C:\flutter`
3. Add `C:\flutter\bin` to the **System Environment Variables** → PATH
4. Open **PowerShell** or **Command Prompt** and run:
   ```sh
   flutter doctor
5. Follow the instructions to install missing dependencies.

### 🍏 macOS
1. Install **Homebrew** (if not installed):
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
2. Install Flutter:
   ```sh
   brew install --cask flutter
3. Add Flutter to PATH:
   ```sh
   export PATH="$PATH:`flutter/bin`"
4. Verify installation: 
   ```sh
   flutter doctor
5. Install Xcode:
   ```sh
   xcode-select --install
6. Accept Xcode License:
   ```sh
   sudo xcodebuild -license accept

### 🐧 Linux
1. Download Flutter SDK: [Flutter SDK](https://flutter.dev/docs/get-started/install/linux)
2. Extract the folder:
   ```sh
   tar -xvf flutter_linux_*.tar.xz
3. Move it to /opt/flutter
   ```sh
   sudo mv flutter /opt/
4. Add Flutter to PATH:
   ```sh
   export PATH="$PATH:/opt/flutter/bin"
5. Verify installation:
   ```sh
   flutter doctor

---

## 📲 3. Setting Up Emulators
Before installing Flutter, ensure you have the following:

**Android Emulator**
	1.	Install **Android Studio**
	2.	Open **AVD Manager** → Create an emulator
	3.	Run the emulator:

   ```sh
   flutter emulators --launch <emulator_id>


### **iOS Simulator (Mac Only)**
	1.	Open Xcode → **Preferences** → **Platforms** → Ensure iOS is installed
	2.	Start Simulator:
   ```sh
   open -a Simulator
	3.	Run the app on iOS:
   ```sh
   flutter run

---

## 🏗 4. Creating a Flutter Project

**Create a New Flutter Project**

   ```sh
flutter create my_flutter_app
cd my_flutter_app
flutter run

Using Firebase in Flutter
	1.	Install Firebase CLI: