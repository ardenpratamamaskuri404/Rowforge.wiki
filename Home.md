# Rowforge Wiki (`v1.0.1`)

**Describe the job. Get clean data. Entirely offline.**

Rowforge is a local-first, deterministic, **non-AI** data processing workbench built with a **Rust** core (`Apache Arrow / arrow-rs`, `parquet`, `calamine`, `rust_xlsxwriter`) and a thin **Python** interface (`PyO3`, `Typer`, `PySide6`).

## Navigation

| Page | Description |
|------|-------------|
| [[Quickstart-Guide]] | Start cleaning files in 4 clicks or 1 plain command (< 2 minutes) |
| [[Desktop-GUI-Guide]] | Using the PySide6 desktop app, themes, shortcuts, and drag-and-drop |
| [[Command-Reference-EN]] | Complete English command grammar, operators, and examples |
| [[Command-Reference-ID]] | Panduan lengkap perintah Bahasa Indonesia dan contohnya |
| [[Signed-Recipes-and-CLI]] | Ed25519 / HMAC-SHA256 `.rfr` signed recipes and Typer CLI |
| [[Security-and-Policy]] | `policy.toml`, RBAC roles, masking, `age` encryption, audit logs & SBOM |
| [[Contributing-and-Architecture]] | Crate architecture, dev environment setup, and PR quality gates |

## Key Guarantees

- **Zero network**: Zero networking crates in `Cargo.lock` and no network calls in `python/`.
- **Deterministic**: Same dataset + same command = identical byte-for-byte output every time.
- **No AI hallucinations**: Ambiguous or fuzzy columns prompt confirmation (`"Which column did you mean?"`) instead of silent guessing.
- **Safe by default**: `.xlsm`/`.xlsb`/`.xls` macros blocked, formula prefixes (`=`, `+`, `-`, `@`) neutralized, and sensitive columns masked in previews.
