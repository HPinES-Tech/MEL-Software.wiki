This guide will walk you through installing and setting up MEL Software on your device. Follow the steps for your platform below. Note that these OSes are the only thing that we have tested on, and that there's two versions of this software CLI and GUI, CLI is not available for now.

---

## 📋 Table of Contents
- [Windows](#windows)
- [macOS (Intel)](#macos-intel)
- [Linux](#linux-gnome--mint--ubuntu)

---

## Windows

### Step 1 — Download MEL Software
1. Download the [latest release](https://github.com/HPinES-Tech/MEL-Software/releases/latest) for MEL Software.
2. Extract it anywhere, even in your Music folder.

### Step 2 — Download ADB
1. Go to [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools)
2. Click **Download SDK Platform-Tools for Windows** and extract the .ZIP file.
3. Copy these files into a 'tools' folder anywhere, you can configure it later in the app.

### Step 3 — Download scrcpy
1. Go to the [latest scrcpy release](https://github.com/Genymobile/scrcpy/releases/latest)
2. Download the latest version of scrcpy.
3. Extract and copy **all files** into the same `tools` folder

Your folder should look like this:
└── tools/
├── adb.exe
├── AdbWinApi.dll
├── AdbWinUsbApi.dll
├── scrcpy.exe
├── scrcpy-server
├── SDL2.dll
└── (other scrcpy files)

### Step 4 — Install Visual C++ Redistributable
1. Search **"Visual C++ Redistributable"** on [microsoft.com](https://microsoft.com)
2. Download and install both **x64** and **x86** versions

### Step 6 — Run MEL Software
1. Double-click `MEL-Software.exe`
2. On first launch it will ask for your **tools folder**
3. Click **Browse** and select your `tools` folder
4. Click **Set folder & Continue**
5. Press **Refresh** — your phone should appear when it's plugged in.
6. Click **Launch**

---

## macOS (Intel)

### Step 1 — Download MEL Software
1. Go to the [latest release](https://github.com/HPinES-Tech/MEL-Software/releases/latest) and download it.

### Step 2 — Install Homebrew
Open **Terminal** and run:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Step 3 — Install ADB and scrcpy
```bash
brew install android-platform-tools
brew install scrcpy
```

### Step 5 — Run MEL Software
```bash
python3 MEL-Software.py
```
> MEL Software will detect adb and scrcpy automatically.

---

## Linux (GNOME / Mint / Ubuntu)

### Step 1 — Download MEL Software
1. Go to the [latest release](https://github.com/HPinES-Tech/MEL-Software/releases/latest) and download it.

### Step 2 — Install Python and Tkinter
```bash
sudo apt install python3 python3-tk -y
```

### Step 3 — Install flatpak
```bash
sudo apt install flatpak -y
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### Step 4 - Install adb & scrcpy
- For scrcpy, we can either download the GUI version of scrcpy with flatpak or the tradiational scrcpy from apt (outdated)
```bash
sudo flatpak install flathub in.srev.guiscrcpy
```
- And for adb, we just need to install it from [here!](https://developer.android.com/tools/releases/platform-tools)
- There will be alternatives that will be supported in the future.

### Step 5 — Run the installer for MEL Software
```bash
bash '/home/youruser/somehwere/MEL-Software/'
```
> MEL Software will automatically detect missing tools and offer to install ADB and scrcpy via flatpak on first launch.
> You can look up MEL Software on your computer and it'll be there as a application now.

> [!NOTE]
> If you run into an issue not listed here, please [open an issue](https://github.com/HPinES-Tech/MEL-Software/issues) on GitHub.