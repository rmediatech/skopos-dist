# Skopos CLI Manual (`v0.5.0`)

Simple enough for a quick check on your home Wi-Fi, sharp enough for a 3 AM network audit.

---

## 1. Everyday Quickstart (No-Param, Single-Param, Multi-Param)

| Goal | Command |
| :--- | :--- |
| **See all commands & examples** | `skopos` |
| **Auto-detect subnet & sweep default ports** | `skopos sweep` |
| **Sweep a specific subnet (single param)** | `skopos sweep 192.168.1.0/24` |
| **Sweep custom mixed IPs/CIDRs + custom ports** | `skopos sweep 192.168.1.10,192.168.1.0/28 -p 22,50022,9000 --udp` |
| **Look up what a "known port" normally runs** | `skopos ports` or `skopos ports 6379` or `skopos ports ssh` |

---

## 2. Custom Ports & Explicit Probes (`--probes`)

- **By default**, Skopos connects **once** per open TCP port: it reads any passive greeting (`SSH`, `FTP`, `SMTP`, `VNC`, `POP3`, `IMAP`) and, if quiet, sends **one** known-port probe. It **never bombards** a TCP port with every probe type (`--probes all` is intentionally blocked).
- **Moved a service off its default port?** Point any probe(s) at any port you want:
  ```bash
  # Check if port 9000 is speaking HTTPS/TLS
  skopos sweep 192.168.1.10 -p 9000 --probes tls

  # Check if port 16379 is Redis or HTTP
  skopos sweep 192.168.1.10 -p 16379 --probes redis,http
  ```
- **Available TCP `--probes` (18):** `tls`, `http`, `redis`, `socks5`, `postgres`, `smtp`, `ftp`, `imap`, `pop3`, `rtsp`, `mqtt`, `memcached`, `mongodb`, `smb`, `rdp`, `ldap`, `vnc`, `ssh`.
- **Available UDP `--udp-probes` (14 + `all`):** `dns`, `ntp`, `snmp`, `ssdp`, `netbios`, `tftp`, `sip`, `stun`, `coap`, `ike`, `rpcbind`, `wsd`, `memcached`, `natpmp`, or `all` ("first stick wins").
- **UDP (`--udp` / `--udp-ports`):** Fast preset probes `53, 123, 161, 5353` plus any custom ports passed via `--udp-ports`.

---

## 3. 7-Format Reports & Carriable HTML Assets (`skopos report`)

Export any snapshot in **7 formats** (`html`, `ascii`, `markdown`, `csv`, `json`, `jsonl`, `svg`):

```bash
skopos report --format html --output ./audit/report.html
skopos report --format csv --output ./audit/hosts.csv
skopos report --format svg --output ./audit/map.svg
```

- **Carriable HTML Bundle:** Writing `--format html` automatically creates (or refreshes) `sovereign_report_assets/` (`css/`, `js/`, `svg/`) alongside your `.html` file. There is **zero inline CSS, JS, or SVG** inside the HTML—zip the folder, move it to any air-gapped machine, and it opens cleanly under strict CSP (`default-src 'self'`).
- **CSV Safety:** Formula triggers (`=`, `+`, `-`, `@`) are neutralized automatically.

---

## 4. Live TUI & Automatic Headless Fallback (`skopos monitor`)

Run `skopos monitor` in an interactive terminal to open the full-screen TUI (`Up`/`Down` or `j`/`k` to scroll, `q`/`Esc` to quit).

**When does `skopos monitor` automatically switch to headless single-frame mode?**
1. **Piped stdout:** `skopos monitor | grep 192.168` or `skopos monitor | tee out.txt`.
2. **Redirected to a file:** `skopos monitor > snapshot.txt`.
3. **Non-interactive SSH / cron / systemd / CI:** `ssh host "skopos monitor"` (without `-t`) or automated scripts.
4. **Minimal terminal or explicit flag:** `TERM=dumb skopos monitor`, `skopos monitor --headless`, or any restricted container where raw terminal mode is unavailable.

Instead of crashing on missing TTY/raw-mode support, Skopos renders a clean single-frame ASCII HUD table to stdout and exits `0`.
