# Choosing a Profile

A *profile* is a set of settings that tells peepDPI how to get past your provider's blocking. Different providers block in different ways, so peepDPI comes with **7 ready-made profiles** and lets you make your own.

**The easy way:** use the default profile, and if something still doesn't open, run **Auto Benchmark** (see below) and let the app choose.

---

## Built-in profiles

| Profile | Try it when… |
| :--- | :--- |
| **Global Standard (-9 + Built-in DNS)** *(default)* | First choice for most providers |
| **Global Standard (-9, System DNS)** | You already use encrypted DNS in Windows 11, or your router's own DNS |
| **Balanced Mode (-5 + Built-in DNS)** | Global Standard makes some sites slow or glitchy |
| **SNI Fragmentation** | Secure (HTTPS) sites are still blocked |
| **Fake Packet / Wrong Checksum** | The simpler profiles don't get through |
| **TTL Hop Limit** | None of the above work on your provider |
| **Safe Minimal (-1, System DNS)** | You want the lightest setting; best for online games and banking |

<details>
<summary>Technical details (for advanced users)</summary>

| Profile | GoodbyeDPI flags | Built-in DNS |
| :--- | :--- | :---: |
| Global Standard | `-9` | Yes |
| Global Standard (System DNS) | `-9` | No |
| Balanced Mode | `-5` | Yes |
| SNI Fragmentation | `-e 2 --native-frag` | Yes |
| Fake Packet / Wrong Checksum | `-9 --wrong-checksum` | Yes |
| TTL Hop Limit | `-5 --set-ttl 5` | Yes |
| Safe Minimal | `-1` | No |
</details>

---

## Detect My ISP

On the **Dashboard**, click **Detect My ISP**. peepDPI looks up which internet provider you're using and suggests a good starting profile; click **Apply & Connect** to use it.

This only happens when you click the button. Your IP address is never saved.

---

## Auto Benchmark: let the app choose

1. Open **Auto Benchmark** in the sidebar.
2. Choose the sites you care about (Discord, Roblox, Pastebin, YouTube, GitHub), or add your own.
3. Tick **Include my custom profiles** if you've made any, then start the benchmark.
4. peepDPI tries every profile and ranks them by how many sites opened and how fast. Apply the winner with one click.

---

## Custom profiles

Under **Profiles & DNS → Custom Profiles**, advanced users can create profiles with their own GoodbyeDPI settings and choose whether to use the built-in DNS. peepDPI checks custom settings for safety before using them.
