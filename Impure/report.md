# Code Explanation: `module_11/report.rs`

**Source file:** `src-tauri/src/modules/module_11/report.rs` (153 lines; logic lines 1–59, integration tests lines 61–153)  
**Purity:** **Impure (Thin Orchestrator)** — `write_report` runs the pipeline: **Impure Read → Pure Transform → Pure Render → Impure Write**. All pure rendering helpers live in `report_render.rs` and are re-exported here.

---

## Line-by-Line Walkthrough

### Lines 20–21 — Compatibility Re-exports
- **What it does:** Re-exports `PlotIndicatorRow` (from `models`) and `html_escape`, `render_bar_chart`, `render_report_html`, `report_payload` (from `report_render`) so callers importing from `module_11::report::*` continue working unchanged.

### Lines 25–28 — Report Limits
- **What it does:** Named constants `REPORT_COMPARISON_LIMIT = 10` and `REPORT_RESULT_LIMIT = 200`, replacing inline magic numbers.

### Lines 30–59 — `write_report` & `generate_report`
- **What it does:**
  1. **Read (Impure):** Uses `DashboardRepository::new(conn)` + `build_project_dashboard` + `list_plugin_results` to load the dashboard, up to 10 temporal comparisons, plot indicators, up to 200 plugin result rows, and the project name (reusing Module 9's `project_name` lookup).
  2. **Transform (Pure):** Maps plugin result rows into display tuples via `.iter().map(to_explorer_display_row).collect()`.
  3. **Render (Pure):** Calls `render_report_html(&repository.project_name(project_id), &dashboard, &comparisons, &indicators, &explorer_rows, &now_iso_utc())`.
  4. **Write (Impure):** Writes the HTML via `write_timestamped_file(dir, "dashboard_report", "html", &html)`.
- **Rust & Course Concepts:**
  - **Week 1 (Functional Core, Imperative Shell):** `report.rs` shrank from 482 lines to 59 lines of production code by pushing all HTML/SVG rendering into `report_render.rs`, all SQL into `repository.rs`, and file/clock I/O into `io.rs`.
  - **Week 9 (`iter`, `map`, `collect`) / Rust Book Ch. 13.2:** `to_explorer_display_row` is passed by name into `.map(...)` — replacing a 24-line inline closure that previously duplicated `format_metric_value`.
  - **Week 10 (`Result`, `Module11Error`, `?`, `map_err`):** Clean single-point error conversion to `String` at `write_report`.

### Lines 61–153 — `#[cfg(test)] mod tests`
- **What it does:** Integration tests with a seeded in-memory SQLite database (`seeded_db()`) verifying that `write_report` writes a complete, asset-free HTML report with an escaped project title (`Demo &amp; &lt;Test&gt;`), and that `report_payload` carries the expected dashboard counts and project name.
