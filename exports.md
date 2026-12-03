# Code Explanation: `module_11/exports.rs`

**Source file:** `src-tauri/src/modules/module_11/exports.rs` (130 lines; logic lines 1–89, integration tests lines 91–130)  
**Purity:** **Impure (Thin Orchestrator)** — each exporter follows the 3-step pipeline: **Impure Read (`DashboardRepository`) → Pure Format (`export_format`) → Impure Write (`io::write_timestamped_file`)**.

---

## Why Each Writer Has a Public Wrapper + Private `Result<_, Module11Error>` Helper

The Tauri commands in `commands/dashboard.rs` and `reporting/commands.rs` expect `Result<PathBuf, String>`. Rather than repeating `.map_err(|e| e.to_string())` on every `?` inside each writer, each private helper (`export_*`) uses typed `Result<PathBuf, Module11Error>` so every `?` works seamlessly, and the public wrapper (`write_*`) converts the error to `String` **once** at the boundary!

---

## Line-by-Line Walkthrough

### Line 18 — `pub use super::export_format::csv_cell;`
- **What it does:** Re-exports `csv_cell` at its original path `module_11::exports::csv_cell` for backwards compatibility.

### Lines 27–48 — `write_plot_indicators_csv` & `export_plot_indicators_csv`
- **What it does:**
  1. **Read:** `DashboardRepository::new(conn).list_plot_indicator_rows(project_id)?` (the single shared query!).
  2. **Format (Pure):** `format_plot_indicators_csv(&rows)`.
  3. **Write:** `write_timestamped_file(dir, "plot_indicators", "csv", ...)`.
- **Rust & Course Concepts:**
  - **Week 1 (Functional Core, Imperative Shell):** Replaced a 48-line function mixing SQL, a mutable `csv` string loop, and `std::fs` with a 2-line pipeline.
  - **Week 10 (`Result::map_err` & `?`) / Rust Book Ch. 9.2.**

### Lines 50–68 — `write_plots_geojson` & `export_plots_geojson`
- **What it does:**
  1. **Read + Sort:** `sort_plots_by_name(DashboardRepository::new(conn).list_plots(project_id)?)` — reuses Module 9's `list_plots` and sorts by name purely.
  2. **Format (Pure):** `serde_json::to_string_pretty(&build_plots_geojson(&plots))?`.
  3. **Write:** `write_timestamped_file(dir, "plots", "geojson", &text)`.
- **Rust & Course Concepts:**
  - **Week 7 (Ownership):** `list_plots(...)` returns an owned `Vec<PlotRecord>`, which moves directly into `sort_plots_by_name` and moves back out into `plots` without copying.
  - **Week 10 (`?` with `From<serde_json::Error>`):** `serde_json::to_string_pretty(...)?` automatically converts into `Module11Error::Serialization`.

### Lines 70–89 — `write_dashboard_json` & `export_dashboard_json`
- **What it does:**
  1. **Read:** `build_project_dashboard` + `list_plugin_results(..., MAX_RESULT_LIMIT)`.
  2. **Format (Pure):** `build_dashboard_snapshot(&dashboard, &results, &now_iso_utc())` → `serde_json::to_string_pretty(...)`.
  3. **Write:** `write_timestamped_file(dir, "dashboard", "json", &text)`.

### Lines 91–130 — `#[cfg(test)] mod tests`
- **What it does:** Integration test (`writers_produce_files`) verifying all 3 writers against an in-memory SQLite DB and a `tempfile::tempdir()` directory.
