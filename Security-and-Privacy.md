# Security & Privacy

## No tracking

- peepDPI has no analytics, tracking, ads or background "phone home" connections.
- Your settings, profiles and lists are stored only on your computer, in `%APPDATA%\peepDPI`.
- **Detect My ISP** and the **DNS speed test** only connect to the internet when you click them. Your IP address is never saved.

---

## Updates you can trust

When peepDPI checks for or installs an update:

1. It only asks the official peepDPI Global release page on GitHub.
2. It only downloads files from `github.com/peepDPI/peepDPI-Global/releases/download/…`.
3. Before installing, it compares the downloaded file with the official `SHA256SUMS.txt` published with the release. **Since v1.1.0**, if that file is missing, can't be read, or doesn't match, the update is cancelled and nothing is installed.

---

## Bug reports stay private

- Reports are created from **Report Bug** inside the app and open as a pre-filled form in your browser; nothing is sent until you submit it.
- Diagnostic details and logs are **off by default** and only added if you choose to.
- Your Windows username in file paths (`C:\Users\<Name>\…`) is replaced with `C:\Users\<USER>\…` automatically.

---

## Open-source parts

peepDPI Global includes these open-source components, unmodified and under their own licenses:
- **GoodbyeDPI**: Apache License 2.0
- **WinDivert 2.2**: GNU LGPL v3.0
- **uthash / getline**: BSD / permissive licenses

See [THIRD_PARTY_LICENSES.md](https://github.com/peepDPI/peepDPI-Global/blob/main/THIRD_PARTY_LICENSES.md) and [SECURITY.md](https://github.com/peepDPI/peepDPI-Global/blob/main/SECURITY.md) for details. To report a security problem privately, use [this form](https://github.com/peepDPI/peepDPI-Global/security/advisories/new).
