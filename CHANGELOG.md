# 🏛️ SKOPOS — ENGINEER-TO-ENGINEER CHANGELOG (`SOVEREIGN-CHANGELOG-E2E-01`)

All notable architectural, cryptographic, and protocol changes to `skopos` are documented in this file from engineers to engineers.

---

## [0.5.0] — 2026-12-13

### 1. `[Core/Targets]` Flexible Multi-Target & Port-Spec Engine (`skopos-core/src/targets.rs`)
- Added `parse_port_spec` supporting random order, backwards ranges (e.g. `85-80` normalized to `80..=85`), duplicates, and mixed singles + ranges, with `MAX_PORTS_PER_SPEC = 4096` ceiling and `0`/malformed rejection.
- Added `parse_target_hosts` supporting mixed CIDRs and independent IPs (positional or comma-separated) plus `--exclude` IP/CIDR filtering and `MAX_SWEEP_HOSTS = 4096` allocation-bomb protection.

### 2. `[Protocol/Fingerprinting]` TLS, HTTP, WinRM & UDP Fast-Probe (`skopos-scanner`)
- Added zero-dep TLS 1.2 `ClientHello` certificate CN peek (`tcp.rs`), HTTP `Server:`/`<title>` extraction with ANSI sanitization, Redis `PING` probe, and `WinRM-HTTP`/`WinRM-HTTPS`/`RDP`/`SMB`/`WireGuard` service signatures (`fingerprint.rs`).
- Added zero-raw-socket UDP fast-probe (`--udp`) for `53` (DNS), `123` (NTP), `161` (SNMP), and `5353` (mDNS).
- Added Windows `arp -a` neighbor harvesting (`OuiDatabase::parse_windows_arp_a`) and zero-dep RFC 1035 reverse PTR + `/etc/hosts` hostname resolution (`dns.rs`).

---

## [0.4.0] — 2026-12-13

### 1. `[Consolidation]` Unified Sovereign Network Scanner (`skopos` / Σκοπός)
- Renamed `nexus-recon` to `skopos` (`skopos-core`, `skopos-telemetry`, `skopos-scanner`, `skopos-ledger`, `skopos-reports`, `skopos-cli`) and consolidated the best features from the retired `network_scanner` suite.
- Embedded the full 32,811-prefix IEEE OUI database (`crates/skopos-core/data/oui.csv`) offline via `include_str!`.
- Added `skopos netcheck` for non-privileged local IP, CIDR auto-detection, and gateway reachability diagnostics.
- Added `--passive` (kernel ARP inspection) and `--fast` (73-port preset) flags to `sweep` and `scan`.
- Fixed `PortScanner` read-first banner grabbing (50ms window before HTTP `HEAD` probe) so SSH, FTP, and SMTP banners are captured accurately without stalling.
- Verified live across `citadel-alpine` (musl), `citadel-kali`, and `citadel-win1` (Windows Server 2022 `.exe`), including `/8` allocation-bomb and malformed CIDR rejection.

---

## [0.2.0] — 2026-11-07

### 1. `[Hardware/Kernel]` Live Kernel ARP Neighbor Harvester & Expanded IEEE OUI Intelligence
- **Root Cause Dissection**: In `v0.1.0`, `SubnetSweeper::execute_sweep` relied solely on TCP connect responses (`PortScanner::scan_ports`) and left `mac` and `vendor` fields as `None` unless populated via synthetic simulation. Silent firewalled hosts that answered ARP Layer-2 queries on the local broadcast domain were invisible if all probed TCP ports were filtered.
- **Architectural & Mathematical Resolution**:
  - Engineered `OuiDatabase::parse_proc_net_arp` and `read_system_arp_cache` in `crates/skopos-core/src/oui.rs` to harvest the kernel neighbor cache (`/proc/net/arp`) immediately following active TCP socket connect bursts, filtering out incomplete (`Flags == 0x0`), zeroed (`00:00:00:00:00:00`), and broadcast (`ff:ff:ff:ff:ff:ff`) records.
  - Added IEEE 802.3 first-octet bit-flag classification (`MacClassification::GlobalUnicast`, `LocallyAdministeredUnicast` where `(octet[0] & 0x02) != 0`, and `MulticastOrBroadcast` where `(octet[0] & 0x01) != 0`), enabling automatic detection of iOS/Android randomized privacy MACs.
  - Expanded the zero-cloud offline OUI database to 70+ prefixes covering Proxmox, QEMU/KVM, VMware, Docker, Ubiquiti, MikroTik, Cisco, Buffalo LinkStation NAS, Synology, Espressif, Blink/Amazon, Raspberry Pi, and Supermicro.
  - Added a hard CIDR boundary ceiling (`MAX_SWEEP_HOSTS = 4096`, rejecting prefixes broader than `/20` IPv4 or `/116` IPv6) in `SubnetSweeper::execute_sweep` to neutralize memory/socket exhaustion bombs.
- **Empirical Verification**: Verified in `crates/skopos-core/tests/adversarial_topology_and_presence_tdd.rs` (`test_adversarial_proc_net_arp_poisoning_and_classification`) and `crates/skopos-scanner/tests/scanner_tcp_and_sweep_tdd.rs` (`test_attack_oversized_cidr_allocation_bomb_rejected`).

### 2. `[State/SST]` Chronological Join/Leave Presence Timeline & Flapping Beacon Detection
- **Root Cause Dissection**: Pairwise snapshot diffing (`SnapshotDiffEngine::compute_diff`) only compared two adjacent points in time ($t_{n-1}$ vs $t_n$), allowing intermittent C2 beacons or unstable IoT devices that cycle online and offline across multiple sweeps to blend into single-step diffs.
- **Architectural & Mathematical Resolution**:
  - Engineered `SnapshotDiffEngine::build_presence_timeline` in `crates/skopos-core/src/diff.rs` to sort arbitrary slices of `SubnetAuditSnapshot` chronologically and reconstruct the complete sequence of `PresenceEventKind::{Joined, Left, PortOpened, PortClosed, StatusTransition}` events.
  - Computed per-IP `HostPresenceStat` counters (`join_count`, `leave_count`) and deterministic flapping anomaly detection (`is_flapping = (join_count >= 2 && leave_count >= 1) || leave_count >= 2`).
  - Exposed via the `skopos timeline` CLI subcommand.
- **Empirical Verification**: Verified in `crates/skopos-core/tests/adversarial_topology_and_presence_tdd.rs` (`test_presence_timeline_join_leave_and_flapping_beacon_detection`).

### 3. `[Protocol]` Hierarchical ASCII/Unicode & Zero-CDN Radial SVG Network Topology Engine
- **Root Cause Dissection**: Operators needed immediate visual situational awareness of subnet hierarchy (Gateway/DNS vs. Trusted Core vs. Active Workstations vs. Rogue Anomalies) both in headless SSH terminals and air-gapped HTML5 compliance dossiers without external JavaScript charting libraries.
- **Architectural & Mathematical Resolution**:
  - Created `crates/skopos-core/src/topology.rs` implementing `classify_host_role` and `SubnetTopologyGraph::render_ascii_tree` with service port fingerprinting (`ServiceFingerprintMatcher::lookup_by_port`).
  - Engineered `sanitize_terminal_text` to strip raw ANSI CSI (`\x1b[...`) and OSC (`\x1b]...`) escape sequences and control characters from untrusted hostnames and vendor banners before rendering to terminal or Markdown outputs.
  - Engineered `render_topology_radial_svg` in `crates/skopos-reports/src/svg.rs` using pure polar-to-Cartesian trigonometry ($x = c_x + r \cos\theta$, $y = c_y + r \sin\theta$) to embed a self-contained radial SVG map directly into the HTML5 Dossier and Dashboard while maintaining strict `Content-Security-Policy: default-src 'none'` compliance and zero inline HTML body styles.
- **Empirical Verification**: Verified in `crates/skopos-core/tests/adversarial_topology_and_presence_tdd.rs` (`test_adversarial_ansi_log_poisoning_in_topology_tree`) and `crates/skopos-reports/tests/report_attack_security_tdd.rs`.
