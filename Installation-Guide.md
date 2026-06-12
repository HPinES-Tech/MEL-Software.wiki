This guide will walk you through installing and setting up MEL Software on your device. Follow the steps for your platform below. Note that these OSes are the only thing that we have tested on, and that there's two versions of this software CLI and GUI, CLI is not available for now.
If you don't wanna read all of this, make sure you have Visual C++ on Windows, python on MacOS 12.3 or higher, and adb and scrcpy.

Please note that this installation guide is meant for v1.0.0-alpha.3!

---

## Table of Contents
- [Windows](#windows)
- [macOS (Intel)](#macos-intel)
- [Linux](#linux-gnome--mint--ubuntu)

---

## Windows
### Step 1: Download MEL-Software (obv part)
1. Go to the [tags](https://github.com/HPinES-Tech/MEL-Software/tags) and click on the latest release that we uploaded.
2. Scroll down and download the .ZIP file.
3. Once it's done downloaded, extract it onto a folder.

### Step 2: Download ADB
1. Go to [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools)
2. Click **Download SDK Platform-Tools for Windows** and extract the .ZIP file.
3. Copy these files into a 'tools' folder anywhere, you can configure it later in the software.

### Step 3: Download scrcpy
1. Go to the [latest scrcpy release](https://github.com/Genymobile/scrcpy/releases/latest)
2. Download the latest version of scrcpy.
3. Extract and copy **all files** into the same 'tools' folder

### Step 4: Install Visual C++ Redistributable
1. For all the versions, you can go to [Ninite](https://ninite.com) and download the necessary tools there.
	- Select the apps you want and download them, Ninite will do it for you in the moments of matter.

### Step 5: Run MEL Software
1. Now, go to the MEL Software folder that you have extracted
2. Launch 'MEL-Software.exe'. And then on the first launch, it will ask for your 'tools' folder
3. Click **browse** and select your 'tools' folder and then click **set folder & continue**
. Press **refresh**, your phone's serial number should appear when it's plugged in, and then click **launch** whenever you're ready to play.

---

## macOS (Intel)
### Step 1: Download Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Step 2: Download ADB and scrcpy
```bash
brew install android-platform-tools
brew install scrcpy
```

### Step 3: Install MEL-Software via Homebrew (coming soon)
```bash
brew install ███████████
```

---

## Linux (four of the most used enviroment)
### Step 1: Update your repos!
```bash
# Update for GNOME/Cinnamon/XFCE
sudo apt update && sudo apt upgrade -y

# For Fedora
sudo dnf upgrade --refresh

# For KDE Plasma (SteamOS/Arch/Manjaro):
sudo pacman -Syu

# ...and also openSUSE:
sudo zypper refresh && sudo zypper update
```

### Step 2: Download adb and scrcpy
```bash
# For GNOME/Cinnamon/XFCE
sudo apt install adb scrcpy -y

# For Fedora 
sudo dnf install android-tools scrcpy

# For Arch Linux/Manjaro
sudo pacman -S android-tools scrcpy
```

### Step 3: Download flatpak and the hub (pause)
```bash
# For GNOME/Cinnamon/XFCE
sudo apt install flatpak

# For Fedora
sudo dnf install flatpak

# Arch Linux/Manjaro
sudo pacman -S flatpak

# openSUSE
sudo zypper install flatpak

# then add the repo for flathub.
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

### Step 4: Download MEL-Software via flatpak (coming soon)
```bash
flatpak install flathub █████████████████████████████
```

> [!NOTE]
> If you run into an issue during the downloads, please [open an issue](https://github.com/HPinES-Tech/MEL-Software/issues) on our GitHub page for help.