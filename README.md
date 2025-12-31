# instant-apk-runner
**One-Click Android APK Installer & Screen Mirroring Tool for Windows**

No emulators. No heavy installations. Just drag, drop, and play.

## 🚀 Features
- **0 Setup:** No need to install Android Studio, Python, or standard ADB.
- **Portability:** A single 26MB EXE file that works on any Windows PC.
- **Auto-Detection:** Automatically finds your package name and launches it.
- **Screen Mirroring:** Includes a built-in low-latency mirror (Scrcpy) so you can play on your monitor with mouse & keyboard immediately.
- **WSA Support:** Works seamlessly with Windows Subsystem for Android.

## 📥 Usage

### Method 1: The "Lazy" Way (Drag & Drop)
1. Enables **USB Debugging** on your Android phone.
2. Connect your phone via USB.
3. **Drag your `.apk` file** and drop it directly onto `APKRunner.exe`.
4. Wait a few seconds... BOOM! The app installs and your phone screen pops up on your PC.

### Method 2: Command Line
```powershell
.\APKRunner.exe "C:\Path\To\Game.apk"
```

### Controls (In Mirror Window)
| Key | Action |
| :--- | :--- |
| **Right Click** | Back Button |
| **Scroll Click** | Home Button |
| **Ctrl + F** | Toggle Fullscreen |
| **Ctrl + Up/Down** | Volume Control |

## 🛠️ Requirements
- **OS:** Windows 10 or 11
- **Android Device:** Real Phone (USB Debugging ON) or Windows Subsystem for Android (WSA)

## 📦 Building from Source
If you want to modify the code and build your own EXE:
1. Install Python 3.x
2. Install dependencies:
   ```bash
   pip install pyinstaller
   ```
3. Build the executable:
   ```bash
   pyinstaller --noconfirm --onefile --console --name "APKRunner" --add-data "adb_tools;adb_tools" --add-data "scrcpy_tools;scrcpy_tools" apk_runner.py
   ```

---
*Powered by Python, ADB, and Scrcpy.*
