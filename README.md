# 📡 Skopos (`skopos` / Σκοπός) — v0.5.0
### *Sovereign Air-Gapped Network Recon, Presence Timeline & Topology Radar*

[![Release](https://img.shields.io/badge/Release-v0.5.0-green.svg)](https://github.com/rmediatech/skopos-dist/releases/tag/v0.5.0)
[![Binary](https://img.shields.io/badge/Binary-Static%20Musl%20%7C%20Win64-informational.svg)](#)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)
[![Platform: Linux | Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-informational.svg)]()

> **Platform Scope:** Pre-compiled binaries are provided for **Linux (`x86_64` static static-linux)** and **Windows (`x86_64` `.exe`)**. **No pre-compiled macOS / OS X binaries exist.**
[![Security: Zero-CDN](https://img.shields.io/badge/security-Zero--CDN%20Air--Gapped-brightgreen.svg)]()
[![Ledger: SQLite WAL](https://img.shields.io/badge/database-SQLite%20WAL-informational.svg)]()
[![Audit: SHA--256 Blockchain](https://img.shields.io/badge/audit-SHA--256%20Blockchain-purple.svg)]()

> *"From the wire to the RAM / 'Til the kernel drops that spam! / All them botnets crash and slam / Got that sovereign shield, GOD DAMN!"*

---

## 🧭 Overview

**Skopos** (`skopos` / Σκοπός) is an autonomous, inside-out network reconnaissance engine, Layer-2/Layer-4 asset scout, and incident response cockpit built as a 100% native compiled systems engine. It empowers homelab operators, SREs, and SOC engineers to map subnets, harvest kernel ARP tables, resolve 32,811+ hardware vendors offline, track device Join/Leave presence timelines, visualize radial and hierarchical network topologies, and export cryptographic compliance dossiers—with **zero cloud dependencies, zero external telemetry, and zero inbound open ports**.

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
2. **Offline IEEE OUI & Randomized MAC Intelligence**: Instant zero-cloud vendor lookup across 70+ enterprise, homelab, virtualization, and IoT prefixes (Ubiquiti, Proxmox, QEMU/KVM, VMware, Cisco, MikroTik, Enterprise NAS, Synology, Espressif, Smart Cameras/IoT, Raspberry Pi) plus IEEE 802.3 U/L bit detection for randomized mobile privacy MACs.
3. **Chronological Join/Leave Presence Timeline (`timeline`)**: Reconstructs full historical device arrival (`Joined`), departure (`Left`), port delta (`PortOpened`/`PortClosed`), and posture transition sequences across snapshots, automatically flagging intermittent/flapping C2 beacons.
4. **Hierarchical ASCII Tree & Radial SVG Topology Engine (`topology`)**: Renders ANSI-sanitized Unicode tree graphs in the terminal and zero-CDN polar-coordinate radial SVG maps inside HTML5 dashboards.
5. **Bitwise Radix IP Trie ($O(k)$ Routing)**: Longest Prefix Match (LPM) IPv4 host record indexing.
6. **Rolling SHA-256 Blockchain Audit (`audit`)**: Cryptographic tamper-evident hash-chain stored in SQLite WAL guaranteeing forensic non-repudiation.
7. **Decoupled 6-Format SST Reports (`report`)**: Single Source of Truth generation of HTML5 Dossier (Zero-Inline Body Styles, Strict `default-src 'none'` CSP), ANSI-Scrubbed ASCII, GitHub Markdown, RFC 4180 CSV (Formula Injection Sanitized), JSON, and JSONL.
8. **Static Standalone Linux Binary**: Single self-contained executable ready for air-gapped incident response jumpbags.

---

## 🚀 Quickstart

### 1. Download Static Linux Release Binary
```bash
curl -fsSL https://rmediatech.com/static/bin/skopos -o skopos && chmod +x skopos
```

### 2. Verify SHA-256 & GPG Provenance (`4E428019A109578B`)
```bash
curl -fsSL https://rmediatech.com/static/bin/skopos.sha256 | sha256sum -c -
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

### 7. Export Decoupled 7-Format Reports
```bash
skopos sweep 192.0.2.0/24 --report html,json,csv --report-dir ./skopos-reports
skopos report --format svg --output topology_report.svg
```

---

## 🏗️ Capabilities & Command Surface

| Module | Responsibility |
| :--- | :--- |
| **Core & Identity** | Radix IP Trie, Offline + Dynamic IEEE OUI (`oui-update`), MAC-First Device UID, Dual-Stack IPv4+IPv6 Correlation |
| **Discovery & Scanners** | Async TCP/UDP Scanner, Auto-Scoped `fe80::` IPv6 Targets, Bounded CIDR Guard, Hybrid ARP+TCP Sweeper |
| **Egress & Containment** | Bare-Metal Kernel Egress + Passive mDNS/SSDP Beacon Watch (`beacon`), Advisory Firewall & `[containment]` Hooks |
| **Forensic Ledger** | SQLite WAL Storage, Snapshot History, SHA-256 Blockchain Non-Repudiation Verifier |
| **7-Format Reporting** | `html`, `ascii`, `markdown`, `csv`, `json`, `jsonl`, `svg` + Carriable Zero-CDN Assets & CSV Formula Defense |
| **Operator CLI** | `sweep`, `scan`, `beacon`, `netcheck`, `ports`, `hosts`, `diff`, `topology`, `timeline`, `report`, `audit`, `monitor`, `ingest`, `oui-update` |

---

## 📚 Documentation & Provenance

- [🏛️ Engineer-to-Engineer Changelog (`CHANGELOG.md`)](CHANGELOG.md)
- [📖 Operator Guide (`NEXUS-DOC-OP-01`)](docs/OPERATOR_GUIDE.md)
- [📦 Installation & Uninstallation Guide (`NEXUS-DOC-INST-01`)](docs/INSTALLATION_AND_UNINSTALLATION.md)
- [🛡️ Architecture & Security Manual (`NEXUS-DOC-ARCH-01`)](docs/ARCHITECTURE_AND_SECURITY.md)

## 🛡️ License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE).
