# 📡 Skopos (`skopos` / Σκοπός) — v0.5.0
### *Sovereign Air-Gapped Network Recon, Presence Timeline & Topology Radar*

[![Release](https://img.shields.io/badge/Release-v0.5.0-green.svg)](https://github.com/rmediatech/skopos-dist/releases/tag/v0.5.0)
[![Binary](https://img.shields.io/badge/Binary-Static%20Musl%20%7C%20Win64-informational.svg)](#)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)
[![Rust: 1.75+](https://img.shields.io/badge/rust-1.75%2B-orange.svg)](https://www.rust-lang.org)
[![Platform: Linux | Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-informational.svg)]()

> **Platform Scope:** Pre-compiled binaries are provided for **Linux (`x86_64` static musl)** and **Windows (`x86_64` `.exe`)**. **No pre-compiled macOS / OS X binaries exist.**
[![Security: Zero-CDN](https://img.shields.io/badge/security-Zero--CDN%20Air--Gapped-brightgreen.svg)]()
[![Ledger: SQLite WAL](https://img.shields.io/badge/database-SQLite%20WAL-informational.svg)]()
[![Audit: SHA--256 Blockchain](https://img.shields.io/badge/audit-SHA--256%20Blockchain-purple.svg)]()

> *"From the wire to the RAM / 'Til the kernel drops that spam! / All them botnets crash and slam / Got that sovereign shield, GOD DAMN!"*

---

## 🧭 Overview

**Skopos** (`skopos` / Σκοπός) is an autonomous, inside-out network reconnaissance engine, Layer-2/Layer-4 asset scout, and incident response cockpit written in 100% pure Rust. It empowers homelab operators, SREs, and SOC engineers to map subnets, harvest kernel ARP tables, resolve 32,811+ hardware vendors offline, track device Join/Leave presence timelines, visualize radial and hierarchical network topologies, and export cryptographic compliance dossiers—with **zero cloud dependencies, zero external telemetry, and zero inbound open ports**.

```text
┌────────────────────────────────────┐       ┌────────────────────────────────────┐
│   Inside-Out TCP + L2 ARP Sweeper  │ ═════ │    Bitwise Radix IP Trie & OUI     │
│  (Bounded Semaphore + /proc/net/arp│       │  (70+ Vendors & Randomized MACs)   │
└─────────────────┬──────────────────┘       └─────────────────┬──────────────────┘
                  │                                            │
                  ▼                                            ▼
┌────────────────────────────────────┐       ┌────────────────────────────────────┐
│   Join/Leave Presence Timeline     │ ═════ │   ASCII Tree & Radial SVG Radar    │
│  (Flapping Beacon & Port Deltas)   │       │  (6-Format Zero-CDN SST Reports)   │
└─────────────────┬──────────────────┘       └────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────┐
│    SHA-256 Blockchain WAL Ledger   │
│   (Tamper-Evident Non-Repudiation) │
└────────────────────────────────────┘
```

---

## ✨ Key Capabilities (`v0.2.0`)

1. **Hybrid TCP + Kernel ARP Neighbor Discovery**: High-concurrency async TCP connect sweep combined with live `/proc/net/arp` Layer-2 MAC harvesting—unmasking silent, firewalled hosts on the local broadcast domain without requiring `libpcap` or external C libraries.
2. **Offline IEEE OUI & Randomized MAC Intelligence**: Instant zero-cloud vendor lookup across 70+ enterprise, homelab, virtualization, and IoT prefixes (Ubiquiti, Proxmox, QEMU/KVM, VMware, Cisco, MikroTik, Buffalo LinkStation NAS, Synology, Espressif, Blink/Amazon, Raspberry Pi) plus IEEE 802.3 U/L bit detection for randomized mobile privacy MACs.
3. **Chronological Join/Leave Presence Timeline (`timeline`)**: Reconstructs full historical device arrival (`Joined`), departure (`Left`), port delta (`PortOpened`/`PortClosed`), and posture transition sequences across snapshots, automatically flagging intermittent/flapping C2 beacons.
4. **Hierarchical ASCII Tree & Radial SVG Topology Engine (`topology`)**: Renders ANSI-sanitized Unicode tree graphs in the terminal and zero-CDN polar-coordinate radial SVG maps inside HTML5 dashboards.
5. **Bitwise Radix IP Trie ($O(k)$ Routing)**: Longest Prefix Match (LPM) IPv4 host record indexing.
6. **Rolling SHA-256 Blockchain Audit (`audit`)**: Cryptographic tamper-evident hash-chain stored in SQLite WAL guaranteeing forensic non-repudiation.
7. **Decoupled 6-Format SST Reports (`report`)**: Single Source of Truth generation of HTML5 Dossier (Zero-Inline Body Styles, Strict `default-src 'none'` CSP), ANSI-Scrubbed ASCII, GitHub Markdown, RFC 4180 CSV (Formula Injection Sanitized), JSON, and JSONL.
8. **Static Standalone Musl Binary**: Single self-contained executable ready for air-gapped incident response jumpbags.

---

## 🚀 Quickstart

### 1. Build Static Musl Release Binary
```bash
cargo build --release --target x86_64-unknown-linux-musl
```

### 2. Run Adversarial TDD Battery
```bash
cargo test --workspace
```

### 3. Sweep Local Subnet (TCP + Kernel ARP)
```bash
skopos sweep 192.0.2.0/24 --ports 22,53,80,443,3000,8080,11434 --concurrency 64
```

### 4. Render Network Topology Graph (ASCII Tree or Radial SVG)
```bash
skopos topology --format ascii
skopos topology --format svg --output topology.svg
```

### 5. Inspect Chronological Join/Leave Presence Timeline
```bash
skopos timeline --limit 20
```

### 6. Run Differential Anomaly Detection & Blockchain Verification
```bash
skopos diff
skopos audit
```

### 7. Export Decoupled 6-Format Reports
```bash
skopos report --format html --output nexus_report.html
skopos report --format ascii --output nexus_report.txt
skopos report --format md --output nexus_report.md
skopos report --format csv --output nexus_report.csv
skopos report --format json --output nexus_report.json
skopos report --format jsonl --output nexus_report.jsonl
```

---

## 🏗️ Workspace Crate Topology (Strict OJP)

| Crate | Responsibility |
| :--- | :--- |
| **`skopos-core`** | Radix IP Trie, Offline OUI & ARP Parser, Topology Graph, Presence Timeline, Safety Matrix |
| **`skopos-telemetry`** | Picosecond Timer, 5W1H Micro-Provenance, SHA-256 Blockchain Engine |
| **`skopos-scanner`** | Async TCP Connect Scanner, Bounded CIDR Guard, Hybrid ARP+TCP Subnet Sweeper |
| **`skopos-ledger`** | SQLite WAL Storage, Snapshot History, Blockchain Non-Repudiation Verifier |
| **`skopos-reports`** | 6-Format SST Report Formatters, Radial SVG Topology Renderer, CSV Formula Defense, Strict CSP |
| **`skopos-cli`** | Operator CLI (`sweep`, `scan`, `hosts`, `diff`, `topology`, `timeline`, `report`, `audit`, `monitor`, `ingest`) |

---

## 📚 Documentation & Provenance

- [🏛️ Engineer-to-Engineer Changelog (`CHANGELOG.md`)](CHANGELOG.md)
- [📖 Operator Guide (`NEXUS-DOC-OP-01`)](docs/OPERATOR_GUIDE.md)
- [📦 Installation & Uninstallation Guide (`NEXUS-DOC-INST-01`)](docs/INSTALLATION_AND_UNINSTALLATION.md)
- [🛡️ Architecture & Security Manual (`NEXUS-DOC-ARCH-01`)](docs/ARCHITECTURE_AND_SECURITY.md)

## 🛡️ License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE).
