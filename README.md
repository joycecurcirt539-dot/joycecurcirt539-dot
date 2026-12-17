<div align="center">

<img src="assets/banner_mirrlydev.png" alt="MirrlyDev" width="100%" />

<br/><br/>

[![Telegram](https://img.shields.io/badge/Telegram-@WhyOKyHb-1E293B?logo=telegram&logoColor=26A5E4)](https://t.me/WhyOKyHb)
[![Followers](https://img.shields.io/github/followers/joycecurcirt539-dot?label=Followers&color=1E293B&logo=github&logoColor=E2E8F0)](https://github.com/joycecurcirt539-dot?tab=followers)
[![License](https://img.shields.io/badge/License-GPLv3_%2F_MIT-1E293B)](https://github.com/joycecurcirt539-dot)

*Open-source network cores in Rust (`Tokio`, `rustls`, `ring`, `h2`), Android Telegram proxy & client tools, isolated benchmarking utilities, and Windows WinUI 3 desktop apps.*

</div>

---

## Mirrly Ecosystem

| Project | Stack | License | Purpose | Links |
| :--- | :--- | :--- | :--- | :--- |
| **[Mirrly-TG-Proxy](https://github.com/joycecurcirt539-dot/Mirrly-TG-Proxy)** | `Kotlin` · `Compose` · `Rust` | `GPLv3` | Local Telegram gateway (`MTProto` / `SOCKS5`) without system VPN, plus `WARP MASQUE` VPN and AmneziaWG config generator for Android | [Releases](https://github.com/joycecurcirt539-dot/Mirrly-TG-Proxy/releases) · [Site](https://joycecurcirt539-dot.github.io/Mirrly-TG-Proxy-Web/) |
| **[MirrlyGram](https://github.com/joycecurcirt539-dot/MirrlyGram)** | `Java` · `C++` · `Rust` | `GPLv3` | Open-source Android Telegram client (`v13.2.2` base) with embedded `mirrlyengine`, local edit vault, offline notes, and Yandex MapKit | [Releases](https://github.com/joycecurcirt539-dot/MirrlyGram/releases) |
| **[mirrlyengine](https://github.com/joycecurcirt539-dot/mirrlyengine)** | `Rust` · `Tokio` · `C-FFI` · `JNI` | `GPLv3` | Canonical cross-platform proxy core (`Android`, `Windows`, `Linux`, `macOS`, `iOS`): `SOCKS5`, `MTProto FakeTLS`, `HTTP/2 /api`, `AutoPilot` | [Releases](https://github.com/joycecurcirt539-dot/mirrlyengine/releases) |
| **[MirrlyBench](https://github.com/joycecurcirt539-dot/MirrlyBench)** | `Kotlin` · `Rust` · `CLI` | `GPLv3` | Isolated proxy benchmark for Android (`arm64-v8a`) and PC CLI (`Windows`/`Linux`/`macOS`): throughput, `p50`/`p99`, CPU/RSS, thermal/battery, `OFAT Lab` | [Releases](https://github.com/joycecurcirt539-dot/MirrlyBench/releases) |
| **[Mirrly](https://github.com/joycecurcirt539-dot/Mirrly)** | `WinUI 3` · `C++` · `scrcpy` | `GPLv3` | Portable Windows shell for Android screen mirroring and control via USB and Wi-Fi ADB (`QR pairing`, launch profiles) | [Releases](https://github.com/joycecurcirt539-dot/Mirrly/releases) · [Site](https://joycecurcirt539-dot.github.io/Mirrly/) |
| **[zapret-mirrly-gui](https://github.com/joycecurcirt539-dot/zapret-mirrly-gui)** | `.NET 10` · `WinUI 3` | `MIT` | Windows service GUI for `zapret-discord-youtube` (`winws.exe`, Flowseal presets, host lists, diagnostics, tray) | [Releases](https://github.com/joycecurcirt539-dot/zapret-mirrly-gui/releases) |

---

## Architecture & Shared Core

All Telegram proxy tools in this account share a single canonical Rust core — **[mirrlyengine](https://github.com/joycecurcirt539-dot/mirrlyengine)** (`101` C-FFI exports + `65` Android JNI exports):
* **Android clients** (`Mirrly-TG-Proxy`, `MirrlyGram`) consume prebuilt `libmirrlyengine.so` artifacts with `16 KiB` ELF alignment.
* **Windows desktop client** (`Mirrly Proxy`) links `mirrlyengine` directly as a Rust `rlib` dependency.
* **Benchmarking** (`MirrlyBench` Android APK + PC CLI) spawns each tested engine or binary in an isolated child OS process (`GetProcessTimes` / `getrusage`) for reproducible A/B and OFAT comparisons.

---

## Support Development

All projects are free and open-source. You can support ongoing work via bank card, SBP, Mir Pay, or Yandex Pay:

[![CloudTips](https://img.shields.io/badge/CloudTips-SBP_%C2%B7_Mir_Pay-1E293B?style=for-the-badge&labelColor=0F172A&logo=contactlesspayment&logoColor=00E676)](https://pay.cloudtips.ru/p/e8c24aee)
&nbsp;
[![Yandex Tips](https://img.shields.io/badge/Yandex_Tips-SBP_%C2%B7_Yandex_Pay-1E293B?style=for-the-badge&labelColor=0F172A&logo=lightning&logoColor=FFCC00)](https://tips.yandex.ru/guest/payment/3754149)
&nbsp;
[![DaLink](https://img.shields.io/badge/DaLink-Cards_%C2%B7_Wallets-1E293B?style=for-the-badge&labelColor=0F172A&logo=githubsponsors&logoColor=26A5E4)](https://dalink.to/cartneyzix)
