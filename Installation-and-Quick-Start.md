# Installation & Quick Start

## What you need

- **Windows 10 (version 1809 or newer) or Windows 11, 64-bit**
- **Microsoft Edge WebView2**, which is already included in Windows 11 and up-to-date Windows 10
- **Administrator permission.** Windows will ask for it when peepDPI starts, because peepDPI needs it to work with your network connection.

---

## Which file should I download?

Go to the **[latest release](https://github.com/peepDPI/peepDPI-Global/releases/latest)**.

1. **`peepDPI-Global_<version>_x64-setup.exe`** (recommended)
   - Installs peepDPI into `Program Files\peepDPI Global` and adds Start Menu and desktop shortcuts.
   - Can update itself later and keeps all your settings.
2. **`peepDPI-Global_<version>_x64_portable.zip`**
   - No installation: extract it to any folder and run `peepdpi.exe` as administrator.

Your settings are saved in `%APPDATA%\peepDPI` in both cases.

> Only download peepDPI from the official GitHub page or [peepdpi.com/en](https://peepdpi.com/en).

### Optional: check that your download is genuine

Each release includes a `SHA256SUMS.txt` file. Open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\peepDPI-Global_1.1.1_x64-setup.exe -Algorithm SHA256
```

The code it prints should match the line for that file in `SHA256SUMS.txt`.

---

## First start: the 3-step welcome wizard

The first time you open peepDPI, a short wizard helps you get connected:

1. **Permissions & theme:** checks that peepDPI has administrator permission and lets you pick a light, dark or system theme.
2. **Choose a profile:** pick one yourself, or click **Find Best Profile** to test them and let the app choose.
3. **Final preferences:** optionally start peepDPI with Windows, connect automatically when it opens, and turn on encrypted DNS (Windows 11). Then click **Finish & Connect**.

You can open the wizard again any time from **Settings → General & Backup**.

After that, you can connect any time with **Connect** on the Dashboard.

---

## Two ways to run peepDPI

| | Normal mode (recommended) | Windows Service |
| :--- | :--- | :--- |
| **How it runs** | Runs in the system tray; the icon shows whether you're connected | Keeps running in the background even after you close the app |
| **Recovers on its own** | ✅ Restarts if it stops, reconnects after sleep or a network change | Handled by Windows |
| **Switching profiles** | Instant, one click | Takes a few seconds (the service restarts) |
| **Keyboard shortcut (`Ctrl+Alt+P`)** | ✅ Connect/disconnect from any app | — |

If you're not sure, use normal mode.
