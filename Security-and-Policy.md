# Security, Policy (`policy.toml`) & Release Verification

## Core Defenses

1. **Zero Network & Zero Unsafe Rust**: Enforced via `#![forbid(unsafe_code)]`, `cargo-deny`, `cargo-audit`, and CI regex hygiene checks (`security.yml`).
2. **Workspace Sandbox (`PathGuard`)**: Reads are confined to `workspace.input_dirs`; writes are confined to `workspace.output_dir`; recipes are confined to `workspace.recipe_dir`. Symlinks, NTFS junctions, Windows UNC paths (`\\server\share`), and reserved device names (`CON`, `NUL`, etc.) are rejected.
3. **File Hardening**: `.xlsm`/`.xlsb`/legacy `.xls` macro extensions and disguised `vbaProject.bin` payloads are blocked by default; ZIP/XML decompression ratios and entry counts are strictly capped (`limits`).
4. **Formula-Injection Sanitization**: Leading `=`, `+`, `-`, `@`, tab, and carriage return characters are neutralized with `'` on exported outputs and `<output>-issues.csv`.
5. **RBAC, Masking, Watermarks & Encryption**:
   - `viewer` (preview only), `operator` (capped masked export), `admin` (unmasked / full export & policy edits).
   - Hidden XLSX `_rowforge_meta` watermark and optional `age` encryption (`rowforge security keygen`).
6. **Tamper-Evident Audit Log**: SHA-256 hash chain over redacted command metadata (`rowforge audit verify`).

## Verifying Official Release Artifacts (`v1.0.0`)

Every tagged release includes:
- `SHA256SUMS.txt` (`sha256sum -c SHA256SUMS.txt`)
- `*.cdx.json` (CycloneDX 1.5 SBOM) & `*.spdx.json` (SPDX 2.3 SBOM)
- SLSA Build Provenance attestations (`gh attestation verify <artifact> --repo ardenpratamamaskuri404/Rowforge`)
