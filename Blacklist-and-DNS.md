# Blacklist & DNS

## Blacklist: use peepDPI only for certain sites

Normally peepDPI works on all your connections. If you'd rather it only handles specific sites, and leaves banking, government and local sites completely alone, use the **Blacklist**:

1. Go to **Profiles & DNS → Blacklist**.
2. Turn the Blacklist on.
3. Add ready-made lists (Discord, Roblox, Pastebin, media sites, Steam & Epic, YouTube & Twitch, Spotify, Telegram, Reddit) or type your own sites, one per line.
4. That's it: peepDPI now only works for the sites on your list.

You can also save your list to a `.txt` file, load one from a file, or keep it in sync with a list published online.

---

## DNS speed test

*DNS* is how your computer finds a website's address. Your provider's DNS can be slow, or used to block sites. peepDPI can find a faster one for you:

1. Open **Adapter DNS**, go to the **DNS Benchmark** tab and click **Run DNS Benchmark**.
2. peepDPI measures Cloudflare, Google, AdGuard, Quad9 and Yandex and lists them fastest first.
3. Next to each one, choose how to use it:
   - **Apply DoH**: use it as encrypted DNS in Windows 11 (recommended)
   - **Set Adapter**: use it as normal DNS on your Wi-Fi or Ethernet connection
   - **Use Built-in DNS**: use it inside peepDPI only

---

## Encrypted DNS (DoH) on Windows 11

With encrypted DNS, your provider can't see which sites you look up. peepDPI turns on Windows 11's own built-in encrypted DNS; nothing extra is installed. You can choose:

- **Cloudflare** (`1.1.1.1` / `1.0.0.1`)
- **Google** (`8.8.8.8` / `8.8.4.4`)
- **AdGuard** (`94.140.14.14` / `94.140.15.15`)
- **Quad9** (`9.9.9.9` / `149.112.112.112`)

> **Tip:** When encrypted DNS is on, use the **Global Standard (-9, System DNS)** profile so peepDPI doesn't redirect DNS a second time.
