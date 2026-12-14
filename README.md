### KoraVex

Building native macOS (Apple Silicon) software focused on **fail-closed networking**, **system-level security**, and **fast, low-overhead SwiftUI interfaces**.

---

#### Featured Project

**[VPNGuard](https://github.com/KoraVex/vpnguard)** · [Landing Page](https://koravex.github.io/vpnguard/) · [Latest Release](https://github.com/KoraVex/vpnguard/releases/latest)

Fail-closed VPN kill-switch and split-tunneling system for macOS (`arm64`, macOS 14+):
- **Kernel-enforced isolation**: XNU `PF` anchor + Triple-GID separation (`888` sandbox, `889` upstream proxy, `890` TUN daemon) prevents IPv4/IPv6/DNS leaks during reconnects, sleep/wake, and network switches.
- **Dual upstream engines**: supports VLESS / Trojan / VMess / Shadowsocks (`Xray-core`) and WireGuard / AmneziaWG 3.1 (custom Go userspace engine, no `utun` conflicts), with headless automatic failover.
- **Native macOS experience**: SwiftUI app + Menu Bar control, live Clash API traffic monitor, captive portal Wi-Fi pause, Ed25519-verified updates, and zero runtime dependencies (no Python, no Homebrew).

---

#### Stack & Domains

| Area | Technologies |
|---|---|
| **macOS & UI** | Swift, SwiftUI, AppKit, SwiftPM, `launchd`, `SCDynamicStore`, `IOKit` |
| **Networking & Security** | XNU `pf` (Packet Filter), `sing-box` TUN, `Xray-core`, `AmneziaWG`, Ed25519 signing |
| **Systems & Tooling** | Go, C (`posix_spawn`, privilege-drop helpers), Bash, GitHub Actions |

---

<p align="left">
  <a href="https://github.com/KoraVex/vpnguard/releases/latest">
    <img src="https://img.shields.io/github/v/release/KoraVex/vpnguard?style=flat-square&label=VPNGuard&color=0f766e" alt="VPNGuard latest release" />
  </a>
  <a href="https://github.com/KoraVex/vpnguard/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/KoraVex/vpnguard/ci.yml?branch=main&style=flat-square&label=CI" alt="VPNGuard CI" />
  </a>
  <a href="https://koravex.github.io/vpnguard/">
    <img src="https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-111827?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+ Apple Silicon" />
  </a>
</p>
