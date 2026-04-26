# Earthling-releases

Public release artifacts for the **Earthling engine** — signed Windows binaries, checksums, and a machine-readable `latest.json` manifest consumed by the on-client updater.

## What this is

Each tagged release on this repository contains:

- `engine.exe` — the runtime binary (CLI + HTTP API).
- `earthling.exe` — the bootstrapper / installer.
- `SHA256SUMS` — lowercase hex SHA256 checksums of the signed binaries.
- `latest.json` — a small JSON manifest describing the release for automated consumers.

Binaries are Authenticode-signed with EarthlingAI's EV code-signing certificate; verify on Windows with `Get-AuthenticodeSignature engine.exe` (expect `Status: Valid` and a `SignerCertificate.Subject` containing `EARTHLINGAI PTY LTD`).

## Where the source lives

This repository contains release artifacts only. The source code, build pipeline, and issue tracker live at [EarthlingAI/Earthling](https://github.com/EarthlingAI/Earthling). Tags here mirror the `engine.version` published from that repository's `production` branch.
