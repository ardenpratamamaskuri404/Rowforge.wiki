# Architecture & Contributing

## Layered Rust + Python Architecture

| Layer | Crate / Module | Responsibility |
|-------|----------------|----------------|
| **Security** | `crates/rf-security` | `policy.toml` validation, `PathGuard`, masking, `age` + Ed25519/HMAC crypto, hash-chained audit log |
| **Safe I/O** | `crates/rf-io` | CSV/TSV/XLSX/Parquet readers, ZIP bomb & macro guards, quality profiler, formula-safe atomic writers |
| **Core Engine** | `crates/rf-core` | Bilingual EN/ID lexer & AST parser, 3-tier column matcher, Apache Arrow streaming executor, `.rfr` recipes |
| **FFI Bridge** | `crates/rf-py` | PyO3 bindings exported as native `rowforge_core` module |
| **UI Layer** | `python/rowforge` | Thin `Typer` CLI and `PySide6` desktop GUI communicating exclusively via `rowforge_core` |

## Local Development Setup

```bash
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\Activate.ps1 on Windows
pip install ".[dev]"
maturin develop --manifest-path crates/rf-py/Cargo.toml

cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
ruff check python/ packaging/ tests/
mypy python/ packaging/
QT_QPA_PLATFORM=offscreen pytest -v
```

Please open changes via feature branches and Pull Requests targeting `main`. See `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` in the repository root.
