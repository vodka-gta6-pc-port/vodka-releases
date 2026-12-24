# VODKA Releases

Release notes, checksums and package index for **VODKA 0.9.1** (reload of 23.12.2026).

<p align="center"><a href="https://buildledger.dev/vodka_gta_6_pc_port"><b>⬇️ Download VODKA 0.9.1 — Reload for Windows</b></a></p>

## Releases

| Version | Date | Notes |
|---|---|---|
| [v0.9.1](releases/v0.9.1.md) | 23.12.2026 | Reload: streaming, Raw Reflections, PS5 Pro preset, low-RAM protection |
| [v0.9.0](releases/v0.9.0.md) | 22.12.2026 | Frame Pacing, 6 s freeze fix, Benchmark page |
| [v0.8.1](releases/v0.8.1.md) | 19.12.2026 | New launcher, PS5 Pro profile, 25,904 shaders, Linux GUI |

## Packages (0.9.1)

| File | What it is |
|---|---|
| `VODKA-Setup.exe` | Per-user Windows installer (~20 MB) |
| `vodka-win64.zip` | Portable Windows package (~26 MB) |
| `vodka-linux-x86_64.tar.gz` | Experimental Linux GUI |
| `SHA256SUMS.txt` | SHA-256 hashes for all three packages |

Download: [buildledger.dev/vodka_gta_6_pc_port](https://buildledger.dev/vodka_gta_6_pc_port)

## Verify

```powershell
Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe
Get-FileHash -Algorithm SHA256 .\vodka-win64.zip
```

Compare the output with [SHA256SUMS.txt](SHA256SUMS.txt).

## Notes

- VODKA ships no game files. Use your own extracted **Xbox Series GTA VI build 1.0.2.1**.
- Keep your shader cache when upgrading from 0.9.0.
- Project page and full technical README: [vodka-gta6-pc-port/vodka](https://github.com/vodka-gta6-pc-port/vodka).
- Documentation: [vodka-gta6-pc-port/vodka-docs](https://github.com/vodka-gta6-pc-port/vodka-docs).
