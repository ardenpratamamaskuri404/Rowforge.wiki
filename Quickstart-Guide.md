# Quickstart Guide (1-Page)

**Clean, filter, split, and merge spreadsheets safely on your own computer—zero cloud uploads.**

## 1. Launch Rowforge Desktop

- Double-click the **Rowforge** desktop app (or run `rowforge gui` in a terminal).
- On first launch, Rowforge automatically provisions `~/RowforgeWorkspace/`:
  - `input/` — place input `.csv`, `.xlsx`, `.tsv`, or `.parquet` files here
  - `output/` — clean processed files are written atomically here
  - `recipes/` — saved signed `.rfr` workflow recipes live here
  - `policy.toml` — safe default workspace security rules

## 2. Clean a File in 4 Steps

1. **Choose a file**: Drag and drop a dataset onto the home screen, click **Choose File**, or click **Try Sample Messy Dataset** (500 synthetic rows).
2. **Type or build a command**: Type plain English or Indonesian—or click **`+ Add step`** or any **`Try examples`** chip.
   ```text
   remove duplicates by id, clean trim name, clean normalize date join_date from "staff.csv" save to "clean_staff.xlsx"
   ```
3. **Verify `"I understand"` & 20-row masked preview**: Sensitive columns (`nik`, `phone`, `email`) show masked values (`3201****`). If a column name is ambiguous, click the exact candidate button.
4. **Click `▶ Run`** *(or `Ctrl+Enter`)*: One formatted output file is saved in `output/`, and a hash-chained record is appended to `audit.log`.

## 3. Verify Downloads & Offline Docker Option (`v1.0.1`)

- Verify release downloads: `sha256sum -c SHA256SUMS.txt` and `gh attestation verify <file> --repo ardenpratamamaskuri404/Rowforge`
- Or run via isolated offline container:
  ```bash
  gh attestation verify oci://ghcr.io/ardenpratamamaskuri404/rowforge:1.0.1 --owner ardenpratamamaskuri404
  docker run --rm --network=none -v "$PWD:/workspace" ghcr.io/ardenpratamamaskuri404/rowforge:1.0.1 --help
  ```
