# Skopos (`skopos` / Σκοπός) — Quickstart (`v0.5.0`)

## Verify & Install

### Linux (`x86_64` Static Linux)
```bash
curl -fsSLO https://github.com/rmediatech/skopos-dist/releases/download/v0.5.0/skopos-0.5.0-x86_64-unknown-linux-musl
curl -fsSLO https://github.com/rmediatech/skopos-dist/releases/download/v0.5.0/SHA256SUMS
curl -fsSLO https://github.com/rmediatech/skopos-dist/releases/download/v0.5.0/SHA256SUMS.asc
curl -fsSLO https://github.com/rmediatech/skopos-dist/releases/download/v0.5.0/SOVEREIGN_RELEASE_KEY.asc

gpg --import SOVEREIGN_RELEASE_KEY.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS

chmod +x skopos-0.5.0-x86_64-unknown-linux-musl
sudo mv skopos-0.5.0-x86_64-unknown-linux-musl /usr/local/bin/skopos
```

### Windows (`x86_64`)
Download `skopos-0.5.0-x86_64-pc-windows-gnu.exe` from the `v0.5.0` Release and verify its SHA-256 against `SHA256SUMS`:
```powershell
Get-FileHash .\skopos-0.5.0-x86_64-pc-windows-gnu.exe -Algorithm SHA256
```

## Common Commands
```bash
skopos netcheck
skopos sweep --passive
skopos sweep 192.0.2.0/24 --fast
skopos scan 192.0.2.0/24 --fast --export-html dossier.html --export-json dossier.json
skopos topology --format ascii
skopos timeline --limit 20
skopos audit
```
