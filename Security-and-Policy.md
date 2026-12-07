# Security Model, Threat Defenses & Public Verification

Rowforge is designed under a **Fail-Closed, Zero-Trust Input** model so users and security reviewers can audit every guarantee up front.

## 1. Why Rowforge Blocks Certain Files & Actions

| Behavior | Security Reason |
|----------|-----------------|
| **Always Offline (`🔒 Offline`)** | Zero networking crates in `Cargo.lock` and zero HTTP/socket calls in `python/`—verified on every PR by CI (`cargo-deny` + `security.yml`). |
| **Blocks `.xlsm`, `.xlsb`, `.xls`** | Macro workbooks can execute VBA malware. Rowforge uses data-only `calamine` and inspects ZIP payloads for disguised `vbaProject.bin`. Re-save trusted files as `.xlsx`. |
| **Sandboxes paths (`PathGuard`)** | Reads/writes/recipes are confined inside canonical `input_dirs`, `output_dir`, and `recipe_dir`. Rejects `../`, symlinks, NTFS junctions, Windows UNC shares, and reserved device names (`CON`, `NUL`). |
| **Asks `"Which column did you mean?"`** | Refuses AI-style silent guessing on ambiguous or fuzzy columns so automated pipelines never modify the wrong financial/HR column. |
| **Masks PII & redacts `audit.log`** | Columns in `mask_columns` (`nik`, `phone`, `email`) render masked (`3201****`) in previews, unprivileged exports, and `*-issues.csv`; literal predicates on those columns become `[REDACTED]` in `audit.log`. |
| **Neutralizes spreadsheet formulas** | Leading `=`, `+`, `-`, `@`, `\t`, and `\r` are prefixed with `'` on export so Excel never executes injected formulas. |
| **Requires signed `.rfr` recipes** | Canonical AST SHA-256 + Ed25519 / constant-time HMAC-SHA256 prevents silent modification of saved workflows. |

## 2. Verify Everything Locally & Before Installing (`v1.0.1`)

All official `v1.0.1` releases pass **fail-closed ClamAV antivirus scanning**, **Trivy vulnerability & secret scanning**, **CycloneDX 1.5 / SPDX 2.3 SBOM generation**, and **SLSA Build Provenance** attestation on both archives and the GHCR OCI container image.

```bash
# Repository & security gate audit
cargo deny check && cargo audit
cargo test --workspace
ruff check python/ packaging/ tests/ && mypy python/ packaging/
QT_QPA_PLATFORM=offscreen pytest -v
pip-audit --local

# Local runtime audit verification
rowforge security check --policy policy.toml --audit-log audit.log
rowforge audit verify audit.log

# Release artifact & OCI container integrity verification
sha256sum -c SHA256SUMS.txt
gh attestation verify rowforge-desktop-*.tar.gz --repo ardenpratamamaskuri404/Rowforge
gh attestation verify oci://ghcr.io/ardenpratamamaskuri404/rowforge:1.0.1 --owner ardenpratamamaskuri404
```
