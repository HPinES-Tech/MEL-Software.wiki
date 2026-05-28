## Usage

### Launching MEL Software

**Windows:**
Double-click `MEL-Software.exe`

**Linux / macOS:**
```bash
python3 MEL-Software.py
```

---

### First Launch (Windows only)
On your first launch, MEL Software will ask you to set your **tools folder** — the folder where you placed your ADB and scrcpy files.

1. Click **Browse** and navigate to your tools folder
2. Click **Set folder & Continue**

> [!NOTE]
> If your tools folder is missing ADB or scrcpy, MEL Software will warn you and provide download links.

---

### Connecting your phone

**Via USB:**
1. Plug your phone into your PC
2. Tap **Allow** on the USB Debugging popup on your phone
3. Click **Refresh** in MEL Software — your device should appear

**Via Wi-Fi:**
1. Make sure your phone and PC are on the same Wi-Fi network
2. Run the following in your terminal or command prompt:
```bash
adb tcpip 5555
adb connect <phone-ip>:5555
```
3. Click **Refresh** in MEL Software — your device should appear

---

### Options

| Option | Description |
|---|---|
| **Fullscreen** | Launches scrcpy in fullscreen mode |
| **Keep screen awake** | Keeps your phone screen on while mirroring |
| **Input mode** | `uhid` for newer phones, `sdk` for older phones, `aoa` for USB |
| **Bitrate** | Controls the video quality of the mirror. Higher = better quality but more bandwidth |

---

### Launching Minecraft

1. Select your device from the **Device** dropdown
2. Configure your options
3. Click **Launch**

MEL Software will:
- Save your phone's current display settings
- Launch Minecraft on your phone
- Adjust your phone's resolution to match your monitor
- Start scrcpy and mirror your screen fullscreen
- Map your keyboard and mouse to your phone

---

### Closing the session

Simply **close the scrcpy window** or press `Alt + F4` on it.

MEL Software will automatically:
- Stop mirroring
- Restore your phone's original resolution
- Restore your phone's original DPI
- Restore your phone's original rotation and auto-rotate setting

---

### Reverting phone settings manually

If something goes wrong and your phone's resolution or rotation is stuck, click **Revert Phone Settings** in MEL Software to restore everything back to normal.

---

### Keyboard shortcuts (inside the scrcpy window)

| Shortcut | Action |
|---|---|
| `Alt + H` | Home button |
| `Alt + B` | Back button |
| `Alt + S` | App switcher |
| `Alt + P` | Power button |
| `Alt + F` | Toggle fullscreen |
| `Alt + ↑` | Volume up |
| `Alt + ↓` | Volume down |
| `Ctrl + C` | Copy to phone clipboard |
| `Ctrl + V` | Paste from phone clipboard |