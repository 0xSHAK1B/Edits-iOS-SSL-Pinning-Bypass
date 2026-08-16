<div align="center">

# 🔓 Edits iOS SSL Pinning Bypass

**Decrypt and inspect the full HTTPS traffic of Edits (Instagram's video editor) on a non-jailbroken iPhone or iPad — 2026 working build.**

[![Download IPA](https://img.shields.io/badge/⬇_Download_IPA_(v441.0.0)-C13584?style=for-the-badge&logoColor=white)](../../releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

![iOS](https://img.shields.io/badge/iOS_14.0+-000000?style=flat-square&logo=apple&logoColor=white)
![ARM64](https://img.shields.io/badge/arm64-blue?style=flat-square)
![Version](https://img.shields.io/badge/Edits-v441.0.0.33.81-C13584?style=flat-square)
![Updated](https://img.shields.io/badge/Updated-Regularly-brightgreen?style=flat-square)

🔓 Pinning defeated&nbsp;&nbsp;·&nbsp;&nbsp;🔐 Login capture&nbsp;&nbsp;·&nbsp;&nbsp;🎬 Editor API&nbsp;&nbsp;·&nbsp;&nbsp;📱 No jailbreak

<img width="590" height="1280" alt="Edits iOS SSL Pinning Bypass PoC – Traffic Captured" src="https://github.com/user-attachments/assets/450c1b5c-fa2f-4bf9-b19f-6d41069611d0" />

</div>

> [!TIP]
> **Download the patched IPA** from the **[Releases](../../releases/latest)** section — or message me on **[Telegram](https://t.me/MUH4MM4DSH4KIB)** for the newest build or another version.

---

## 📦 Build

| App | Bundle ID | Version | Arch |
|:----|:----------|:-------:|:----:|
| **Edits (by Instagram) for iOS** | `com.burbn.basel` | `441.0.0.33.81` | `arm64` |

---

## 🎯 What You Can Capture

| Surface | Exposed in cleartext |
|:--------|:---------------------|
| 🔐 **Login & auth** | Instagram-account sign-in and session tokens |
| 🗂️ **Project & asset sync** | draft/project data and cloud-stored assets |
| ⬆️ **Upload & export** | clip upload and render/export requests |
| ⚙️ **Config & flags** | feature flags and A/B assignments |
| 🖼️ **Media & CDN** | asset delivery endpoints |
| 📊 **Telemetry** | usage and device telemetry |

---

## ⚙️ Requirements

**iOS 14.0+**, plus a MITM proxy — Burp Suite, mitmproxy, Reqable, or Proxypin.

| Install / signing | Notes |
|:--|:--|
| **TrollStore** | Permanent, no re-sign, no expiration (iOS 14.0 – 16.6.1 / 17.0). Best where supported. |
| **KravaSign** / paid Apple Developer cert | For newer iOS (17.1+, 18, 26) — stable, longer-lived signing. |
| **Sideloadly / AltStore** | Works, but a free Apple ID signature expires after 7 days and must be re-signed. |

---

## 🚀 Setup

1. **Download** the patched IPA from [Releases](../../releases/latest).
2. **Install** it — TrollStore, or sign with Sideloadly/AltStore and trust the profile under **Settings → General → VPN & Device Management**. *(Uninstall the official Edits app first — signatures conflict.)*
3. **Trust your proxy CA** — install the `.crt`/`.pem` via **Settings → General → VPN & Device Management → Install Profile**, then enable it under **Settings → General → About → Certificate Trust Settings**.
4. **Set the Wi-Fi proxy** — **Settings → Wi-Fi → (network) → Configure Proxy → Manual**.
5. **Launch Edits** — decrypted HTTPS streams into your proxy in real time.

> [!WARNING]
> You need **both** the CA installed **and** full trust enabled. Skip either and HTTPS decryption fails silently.

---

<div align="center">

## 💼 Need a Custom Bypass?

**Custom SSL pinning bypass · automated patching scripts · full reverse-engineering projects** — any iOS or Android app.

[![Request Custom Work](https://img.shields.io/badge/Message_me_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

</div>

---

> [!NOTE]
> **Disclaimer** — For educational and security-research purposes only. Not affiliated with, endorsed by, or connected to Meta or Instagram. All trademarks belong to their respective owners. Only analyze traffic on accounts and devices you own or are authorized to test. Provided "as is", without warranty of any kind.

---

## 🔗 Related Projects

| App | Platform | Repository |
|-----|----------|------------|
| Edits | Android | [Edits SSL Pinning Bypass](https://github.com/0xSHAK1B/Edits-SSL-Pinning-Bypass) |
| Instagram | iOS | [Instagram iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Instagram-iOS-SSL-Pinning-Bypass) |
| Threads | iOS | [Threads iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Threads-iOS-SSL-Pinning-Bypass) |
| Instants | iOS | [Instants iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Instants-iOS-SSL-Pinning-Bypass) |
| Facebook | iOS | [Facebook iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Facebook-iOS-SSL-Pinning-Bypass) |
| TikTok | iOS | [TikTok iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/TikTok-iOS-SSL-Pinning-Bypass) |

---

<div align="center">

### 💖 Support This Project

Please **⭐ star the repo** — it helps others find it and keeps the builds coming.

| Currency | Address |
|:---------|:--------|
| **BTC** | `131NaAJooX2XYq5QUFmKsTuLQXcGNayYPJ` |
| **ETH** | `0xea9a566a5123c3a1b8d60f8bdd845835716668f0` |
| **USDT (TRC-20)** | `THssAZhUQEEsw15211rAaRLGRjSWXMX4PW` |

[![Telegram](https://img.shields.io/badge/@MUH4MM4DSH4KIB-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

</div>
