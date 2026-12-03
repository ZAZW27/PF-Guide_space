# Code Explanation: `module_11/io.rs`

**Source file:** `src-tauri/src/modules/module_11/io.rs` (63 lines; logic lines 1–44, tests lines 46–63)  
**Purity:** **100% Impure** — deliberately isolates all non-deterministic clock reads (`Utc::now()`) and filesystem writes (`create_dir_all`, `fs::write`) so the pure core never touches them.

---

## Line-by-Line Walkthrough

### Lines 16–24 — `now_iso_utc()` & `now_file_stamp()`
- **What they do:**
  - `now_iso_utc()`: reads the system UTC clock and formats it as RFC 3339 with milliseconds (e.g. `2026-12-03T10:30:00.123Z`) for JSON snapshots and HTML report headers.
  - `now_file_stamp()`: formats the current UTC clock as `YYYYMMDD-HHMMSS` for export filenames.
- **Rust & Course Concepts:**
  - **Week 1 (Pure vs Impure Functions):** Reading the system clock is **impure** because calling `now_iso_utc()` twice at different times returns different results (breaks referential transparency). Moving it here lets `build_dashboard_snapshot` and `render_report_html` stay 100% pure by accepting the timestamp as `&str`.

### Lines 26–44 — `pub fn write_timestamped_file(dir: &Path, stem: &str, extension: &str, content: &str) -> Result<PathBuf, Module11Error>`
- **What it does:** Replaces 4 duplicated blocks across `exports.rs` (3x) and `report.rs` (1x):
  1. Ensures `dir` exists (`fs::create_dir_all(dir)`).
  2. Computes the filename via the pure `build_export_filename(stem, &now_file_stamp(), extension)` and joins it onto `dir`.
  3. Writes `content` to disk (`fs::write(&path, content)`).
  4. Returns `Ok(path)` with the written file's `PathBuf`.
- **Rust & Course Concepts:**
  - **Week 7 (Ownership & Borrowing: `&Path` vs `PathBuf`) / Rust Book Ch. 4.2:** Just like `&str` vs `String`, `&Path` is a borrowed path slice (zero allocation to pass in) and `PathBuf` is an owned heap-allocated path returned to the caller.
  - **Week 10 (Functional Error Handling: `Result`, `map_err`, `?`) / Rust Book Ch. 9.2:** Each `std::io::Error` is wrapped into `Module11Error::Io { context, source }` with a static context label (`"cannot create export dir"` / `"cannot write export file"`) and propagated with `?`.

### Lines 46–63 — `#[cfg(test)] mod tests`
- **What it does:** Uses `tempfile::tempdir()` to verify that `write_timestamped_file` creates a missing subdirectory, applies the `{stem}_` prefix, and writes the exact content to disk without polluting the repo.
