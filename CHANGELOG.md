# 🏛️ SKOPOS — ENGINEER-TO-ENGINEER CHANGELOG (`SOVEREIGN-CHANGELOG-E2E-01`)

All notable architectural, cryptographic, and protocol changes to `skopos` are documented in this file from engineers to engineers.

---


## [0.5.1] - 2026-12-17

- **Sovereign PAL Integration:** Replaced OS shell-outs and /proc reads with zero-libc sovereign-pal kernel ABI; dual-signed musl Linux & Windows x86_64 binaries.

## [0.5.0] — 2026-12-13

### 1. `[Core/Targets]` Flexible Multi-Target & Port-Spec Engine (`skopos-core/src/targets.rs`)
- Added `parse_port_spec` supporting random order, backwards ranges (e.g. `85-80` normalized to `80..=85`), duplicates, and mixed singles + ranges, with `MAX_PORTS_PER_SPEC = 4096` ceiling and `0`/malformed rejection.
- Added `parse_target_hosts` supporting mixed CIDRs and independent IPs (positional or comma-separated) plus `--exclude` IP/CIDR filtering and `MAX_SWEEP_HOSTS = 4096` allocation-bomb protection.

### 2. `[Protocol/Fingerprinting]` TLS, HTTP, WinRM & UDP Fast-Probe (`skopos-scanner`)
- Added zero-dep TLS 1.2 `ClientHello` certificate CN peek (`tcp.rs`), HTTP `Server:`/`<title>` extraction with ANSI sanitization, Redis `PING` probe, and `WinRM-HTTP`/`WinRM-HTTPS`/`RDP`/`SMB`/`WireGuard` service signatures (`fingerprint.rs`).
- Added zero-raw-socket UDP fast-probe (`--udp`) for `53` (DNS), `123` (NTP), `161` (SNMP), and `5353` (mDNS).
- Added Windows `arp -a` neighbor harvesting and zero-dep RFC 1035 reverse PTR + `/etc/hosts` hostname resolution.

---

## [0.4.0] — 2026-12-13

### 1. `[Consolidation]` Unified Sovereign Network Scanner (`skopos` / Σκοπός)
- Consolidated the unified `skopos` binary (`core`, `telemetry`, `scanner`, `ledger`, `reports`, `cli`) into a single standalone executable.
- Embedded the full 32,811-prefix IEEE OUI database offline directly into the binary.
- Added `skopos netcheck` for non-privileged local IP, CIDR auto-detection, and gateway reachability diagnostics.
- Added `--passive` (kernel ARP inspection) and `--fast` (73-port preset) flags to `sweep` and `scan`.
- Fixed read-first banner grabbing (50ms window before HTTP `HEAD` probe) so SSH, FTP, and SMTP banners are captured accurately without stalling.
- Verified live across static Linux (`x86_64`), Debian/Rolling Linux, and Windows Server 2022 (`.exe`), including `/8` allocation-bomb and malformed CIDR rejection.

---

## [0.2.0] — 2026-11-07

### 1. `[Hardware/Kernel]` Live Kernel ARP Neighbor Harvester & Expanded IEEE OUI Intelligence
- **Root Cause Dissection**: In `v0.1.0`, active sweeps relied solely on TCP connect responses and left `mac` and `vendor` fields empty unless populated via synthetic simulation. Silent firewalled hosts that answered ARP Layer-2 queries on the local broadcast domain were invisible if all probed TCP ports were filtered.
- **Architectural & Mathematical Resolution**:
  - Engineered `/proc/net/arp` harvesting in the core discovery engine immediately following active TCP socket connect bursts, filtering out incomplete (`Flags == 0x0`), zeroed (`00:00:00:00:00:00`), and broadcast (`ff:ff:ff:ff:ff:ff`) records.
  - Added IEEE 802.3 first-octet bit-flag classification (Global Unicast, Locally Administered Unicast where `(octet[0] & 0x02) != 0`, and Multicast/Broadcast where `(octet[0] & 0x01) != 0`), enabling automatic detection of iOS/Android randomized privacy MACs.
  - Expanded the zero-cloud offline OUI database to 70+ prefixes covering Proxmox, QEMU/KVM, VMware, Docker, Ubiquiti, MikroTik, Cisco, Enterprise NAS, Synology, Espressif, Smart Cameras/IoT, Raspberry Pi, and Supermicro.
  - Added a hard CIDR boundary ceiling (`MAX_SWEEP_HOSTS = 4096`, rejecting prefixes broader than `/20` IPv4 or `/116` IPv6) to neutralize memory/socket exhaustion bombs.
- **Empirical Verification**: Verified by the adversarial security test suite against `/proc/net/arp` poisoning, MAC classification edge cases, and oversized CIDR allocation bombs.

### 2. `[State/SST]` Chronological Join/Leave Presence Timeline & Flapping Beacon Detection
- **Root Cause Dissection**: Pairwise snapshot diffing only compared two adjacent points in time ($t_{n-1}$ vs $t_n$), allowing intermittent C2 beacons or unstable IoT devices that cycle online and offline across multiple sweeps to blend into single-step diffs.
- **Architectural & Mathematical Resolution**:
  - Engineered chronological presence timeline reconstruction across `SubnetAuditSnapshot` records to emit the complete sequence of `Joined`, `Left`, `PortOpened`, `PortClosed`, and `StatusTransition` events.
  - Computed per-IP `join_count` and `leave_count` counters and deterministic flapping anomaly detection (`is_flapping = (join_count >= 2 && leave_count >= 1) || leave_count >= 2`).
  - Exposed via the `skopos timeline` CLI subcommand.
- **Empirical Verification**: Verified by the adversarial test suite covering join/leave sequences and flapping beacon detection.

### 3. `[Protocol]` Hierarchical ASCII/Unicode & Zero-CDN Radial SVG Network Topology Engine
- **Root Cause Dissection**: Operators needed immediate visual situational awareness of subnet hierarchy (Gateway/DNS vs. Trusted Core vs. Active Workstations vs. Rogue Anomalies) both in headless SSH terminals and air-gapped HTML5 compliance dossiers without external JavaScript charting libraries.
- **Architectural & Mathematical Resolution**:
  - Implemented host role classification and hierarchical ASCII tree rendering with service port fingerprinting.
  - Engineered terminal text sanitization to strip raw ANSI CSI (`\x1b[...`) and OSC (`\x1b]...`) escape sequences and control characters from untrusted hostnames and vendor banners before rendering to terminal or Markdown outputs.
  - Engineered a radial SVG topology renderer using pure polar-to-Cartesian trigonometry ($x = c_x + r \cos\theta$, $y = c_y + r \sin\theta$) to embed a self-contained radial SVG map directly into the HTML5 Dossier and Dashboard while maintaining strict `Content-Security-Policy: default-src 'none'` compliance and zero inline HTML body styles.
- **Empirical Verification**: Verified by the adversarial test suite against ANSI log poisoning in topology trees and SVG output.
