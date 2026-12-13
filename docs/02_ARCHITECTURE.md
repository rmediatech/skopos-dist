# Skopos (`skopos` / Σκοπός) — Architecture (`v0.4.0`)

- **Zero-Cloud Custody**: 100% offline execution, SQLite WAL state (`skopos_ledger.db`), and embedded 32,811-prefix IEEE OUI hardware vendor table.
- **Bounded Sweep Safety**: Enforces `MAX_SWEEP_HOSTS = 4096` to reject `/8` or `/16` memory/socket exhaustion sweeps before allocation.
- **Read-First Banner Fingerprinting**: Captures server-initiated banners (SSH, FTP, SMTP) within a 50ms read window before falling back to HTTP `HEAD` probes.
- **Cryptographic Non-Repudiation**: Rolling SHA-256 blockchain ledger verified via `skopos audit`, plus strict Zero-CDN CSP HTML5 dossiers and RFC 4180 formula-sanitized CSV exports.
