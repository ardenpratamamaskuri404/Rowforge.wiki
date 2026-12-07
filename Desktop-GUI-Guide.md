# Desktop GUI Guide (`PySide6`)

Launch with `rowforge gui` (or double-clicking the desktop bundle).

## Workspace Layout

- **Top Bar**: Switch between `Workspace`, `Recipes`, `History`, and `Settings`, alongside the persistent `🔒 Offline` indicator.
- **Left Panel**: Active source metadata (rows, columns), data quality warnings (nulls & duplicates), and clickable column list (`🔒` indicates columns masked by policy).
- **CommandBox**: Multi-line editor with EN/ID keyword + column autocomplete, syntax highlighting, `Up`/`Down` command history, `+ Add step` click-to-build helper, and context-aware example chips.
- **UnderstandCard**: Translates your command into `"I understand: ..."` / `"Saya paham: ..."` and shows inline candidate picker buttons if a column name is ambiguous.
- **PreviewTable**: Virtualized 20-row masked preview running in background `QThreadPool` workers so large files never freeze the UI.

## Themes & Keyboard Shortcuts

- **Appearance**: Switch **Light**, **Dark**, or **System** theme, scale fonts (`100%`–`150%`), and toggle **EN** / **ID** in Settings.
- **Shortcuts**:
  - `Ctrl+O`: Open file (`stage_input_file` offers safe workspace copy if outside `input_dirs`)
  - `Ctrl+Enter`: Run command
  - `Ctrl+L`: Focus CommandBox
  - `Ctrl+S`: Save as signed `.rfr` recipe
  - `Ctrl+Z`: Undo last run (safely deletes unconsumed output inside `output_dir`)
  - `Ctrl+H`: Open Audit History
  - `F1`: Open Command Dictionary
  - `Esc`: Cancel running task / close dialog
