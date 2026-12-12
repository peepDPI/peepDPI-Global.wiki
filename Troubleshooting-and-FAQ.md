# Troubleshooting & FAQ

### Is peepDPI a VPN? Will it slow down my internet or raise my ping?
**No.** peepDPI doesn't send your traffic through any other server. Everything happens on your own computer, so your speed and ping stay the same.

### My antivirus or Windows Defender warns about peepDPI.
peepDPI uses **WinDivert**, a well-known, digitally signed, open-source network driver. Because it works with network traffic, some antivirus programs flag it by mistake.
- All of peepDPI's files and source code can be checked on GitHub.
- In **Diagnostics → Recovery & Security**, the **Windows Defender Exclusion Helper** can add peepDPI's folder to Defender's exclusions (and remove it again). It always asks you first.

### Nothing changes when I connect, and I have Kaspersky.
Kaspersky can block the network driver peepDPI uses, even when Kaspersky is paused. **Diagnostics** detects Kaspersky and shows a warning at the top of the screen.

### It stops working after my PC wakes from sleep or I switch networks.
Make sure **Auto-Refresh After Sleep & Network Switches** is on under **Settings → Startup & Hotkey**. peepDPI will then reconnect by itself.

### Some sites got slower.
Try **Balanced Mode** or **Safe Minimal**, or run **Auto Benchmark**. See [Choosing a Profile](Profiles-and-ISP-Guide).

### Discord says "Update failed" or voice is stuck on "RTC Connecting".
Open **Diagnostics → Discord & Browser**. There's a one-click Discord repair and a Discord voice check.

### An update says it couldn't be verified.
For your safety, the update was cancelled and nothing was installed. Download the latest version manually from the [Releases page](https://github.com/peepDPI/peepDPI-Global/releases/latest).

---

## My internet stopped working: Emergency Network Recovery

If your internet seems stuck after trying different settings:

1. Open **Diagnostics** and go to the **Recovery & Security** tab.
2. Click **Start Emergency Network Recovery** and confirm.
3. peepDPI undoes everything it changed, in 5 steps:
   - stops peepDPI
   - removes the peepDPI Windows Service, if installed
   - unloads the network driver
   - turns off encrypted DNS and sets your connection back to automatic DNS
   - clears Windows' DNS cache

---

## Language, shortcut and backups

- **Language (English / Turkish):** click the globe button at the top right, or go to **Settings → Appearance & Language**.
- **Keyboard shortcut:** change the connect/disconnect shortcut (default `Ctrl+Alt+P`) under **Settings → Startup & Hotkey**.
- **Backup, restore or reset:** save all your settings, custom profiles and lists to one file, load them back, or reset to defaults under **Settings → General & Backup**.

---

## Still stuck?

Use **Report Bug** inside the app. It fills in the technical details for you and only attaches logs if you allow it.
