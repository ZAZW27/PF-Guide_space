# Code Explanation: `module_11/exports.rs`

**Source file:** `src-tauri/src/modules/module_11/exports.rs` (130 lines; production code lines 1–89, integration test lines 91–130)  
**Folder classification:** **Impure (Thin Orchestrator)** — every exporter is a 3-step pipeline: **Impure Read → Pure Format → Impure Write**.

---

## Per-Function Breakdown

### `write_plot_indicators_csv` (Lines 28–34) & `export_plot_indicators_csv` (Lines 36–48)
- **Purity:** Both functions are **IMPURE** because they read from SQLite (`list_plot_indicator_rows`), read the system clock, and write a `.csv` file to disk (`write_timestamped_file`).
- **Side Effects:** Read-only DB query + clock read + filesystem write.
- **Ownership & Borrowing:** Borrow `conn: &Connection`, `project_id: &str`, `dir: &Path`; return owned `Result<PathBuf, String>` (public wrapper) / `Result<PathBuf, Module11Error>` (private helper).
- **Lifetime:** All borrows end on return; returned `PathBuf` is owned.
- **Concepts:** Week 1 (Read → Format → Write pipeline), Week 10 (`Result::map_err` boundary conversion + `?`); Rust Book Ch. 9.2.
- **Pseudocode:**
  ```text
  FUNCTION export_plot_indicators_csv(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, Module11Error>:
    rows = DashboardRepository::new(conn).list_plot_indicator_rows(project_id)?       // 1. IMPURE READ
    csv  = format_plot_indicators_csv(BORROW rows)                                    // 2. PURE FORMAT
    RETURN write_timestamped_file(dir, "plot_indicators", "csv", BORROW csv)          // 3. IMPURE WRITE

  FUNCTION write_plot_indicators_csv(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, String>:
    RETURN export_plot_indicators_csv(conn, project_id, dir).map_err(to_string)
  ```

### `write_plots_geojson` (Lines 52–58) & `export_plots_geojson` (Lines 60–68)
- **Purity:** Both functions are **IMPURE** because they read `plot` rows from SQLite (via Module 9's `list_plots`), read the clock, and write a `.geojson` file to disk.
- **Side Effects:** Read-only DB query + clock read + filesystem write.
- **Ownership & Borrowing:** Borrows `conn`, `project_id`, `dir`. `list_plots(...)` returns an owned `Vec<PlotRecord>` which is **moved** into `sort_plots_by_name` and moved back into `plots` (zero extra vector copy).
- **Lifetime:** All borrows end on return; returned `PathBuf` is owned.
- **Concepts:** Week 7 (Ownership & Move), Week 10 (`?` auto-converting `serde_json::Error` into `Module11Error::Serialization`).
- **Pseudocode:**
  ```text
  FUNCTION export_plots_geojson(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, Module11Error>:
    raw_plots = DashboardRepository::new(conn).list_plots(project_id)?                // 1. IMPURE READ (reuses Module 9)
    plots     = sort_plots_by_name(MOVE raw_plots)                                    // 2a. PURE SORT
    text      = to_pretty_json(build_plots_geojson(BORROW plots))?                    // 2b. PURE FORMAT
    RETURN write_timestamped_file(dir, "plots", "geojson", BORROW text)               // 3. IMPURE WRITE

  FUNCTION write_plots_geojson(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, String>:
    RETURN export_plots_geojson(conn, project_id, dir).map_err(to_string)
  ```

### `write_dashboard_json` (Lines 71–77) & `export_dashboard_json` (Lines 79–89)
- **Purity:** Both functions are **IMPURE** because they read the dashboard and plugin results from SQLite, read the system clock (`now_iso_utc()`), and write a `.json` snapshot file to disk.
- **Side Effects:** Read-only DB queries + clock read + filesystem write.
- **Ownership & Borrowing:** Borrows `conn`, `project_id`, `dir`; borrows `&dashboard`, `&results`, `&now_iso_utc()` into pure `build_dashboard_snapshot`; returns owned `PathBuf`.
- **Lifetime:** All borrows end on return.
- **Concepts:** Week 1 (Clock injected at the edge, keeping `build_dashboard_snapshot` pure), Week 10 (`Result` & `?`).
- **Pseudocode:**
  ```text
  FUNCTION export_dashboard_json(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, Module11Error>:
    dashboard = build_project_dashboard(conn, project_id)?                            // 1a. IMPURE READ
    results   = list_plugin_results(conn, project_id, 500)?                           // 1b. IMPURE READ
    snapshot  = build_dashboard_snapshot(BORROW dashboard, BORROW results, now_iso_utc()) // 2a. PURE FORMAT (clock injected)
    text      = to_pretty_json(BORROW snapshot)?                                      // 2b. PURE SERIALIZE
    RETURN write_timestamped_file(dir, "dashboard", "json", BORROW text)              // 3. IMPURE WRITE

  FUNCTION write_dashboard_json(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, String>:
    RETURN export_dashboard_json(conn, project_id, dir).map_err(to_string)
  ```


---

## Added Preview Renderers & Custom-Path Writers

### `render_plot_indicators_csv`, `render_plots_geojson`, `render_dashboard_json`
- **Purity:** **IMPURE (DB read + clock for JSON)** — return formatted `Result<String, String>` without touching disk, powering the frontend `Pratinjau ekspor` modal.
- **Pure delegation:** `render_plot_indicators_csv` reads both `list_plot_indicator_rows` and `list_raw_plugin_runs`, then delegates 100% of grouping & CSV formatting to pure `group_plugin_results_for_csv` + `format_export_csv`.

### `write_plot_indicators_csv_to`, `write_plots_geojson_to`, `write_dashboard_json_to`
- **Purity:** **IMPURE (DB read + filesystem write)** — accept `output_path: Option<&Path>`. When `Some(path)` (from native Save As dialog), delegates to `io::write_text_file`; when `None` (quick Download), delegates to `io::write_timestamped_file` inside the target directory (OS Downloads folder).
- **Compatibility:** Original `write_plot_indicators_csv`, `write_plots_geojson`, and `write_dashboard_json` remain intact as thin wrappers passing `None`.
