# Code Explanation: `module_11/report.rs`

**Source file:** `src-tauri/src/modules/module_11/report.rs` (153 lines; production code lines 1–59, integration tests lines 61–153)  
**Folder classification:** **Impure (Thin Orchestrator)** — production code is only lines 1–59 (*read → transform → render → write*); lines 61–153 are `#[cfg(test)]` integration tests.

---

## Constants (Lines 26–28)
- `REPORT_COMPARISON_LIMIT = 10` and `REPORT_RESULT_LIMIT = 200` — compile-time immutable limits.

---

## Per-Function Breakdown

### `write_report` (Lines 31–33)
- **Purity:** Function `write_report` is **IMPURE** because it delegates to `generate_report` (DB reads + clock + HTML file write) and maps `Module11Error` to `String` for Tauri commands.
- **Side Effects:** Read-only DB queries + clock read + filesystem write.
- **Ownership & Borrowing:** Borrows `conn: &Connection`, `project_id: &str`, `dir: &Path`; returns owned `Result<PathBuf, String>`.
- **Lifetime:** All borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION write_report(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, String>:
    RETURN generate_report(conn, project_id, dir).map_err(to_string)
  ```

### `generate_report` (Lines 35–59)
- **Purity:** Function `generate_report` is **IMPURE** because it reads data from SQLite, calls `now_iso_utc()` (system clock), and writes the rendered HTML file to disk. Every transformation and HTML rendering step inside it is delegated to pure functions (`to_explorer_display_row`, `render_report_html`).
- **Side Effects:** Read-only SQLite queries + system clock read + filesystem write.
- **Ownership & Borrowing:** Borrows `conn`, `project_id`, `dir`. Creates a temporary `DashboardRepository<'conn>`, borrows `&dashboard`, `&comparisons`, `&indicators`, `&explorer_rows` into `render_report_html`, and returns an owned `PathBuf`.
- **Lifetime:** `repository`'s `'conn` borrow ends when `generate_report` returns; returned `PathBuf` is owned.
- **Concepts:** Week 1 (Functional Core, Imperative Shell), Week 9 (`iter`, `map(to_explorer_display_row)`, `collect`), Week 10 (`Result` & `?`); Rust Book Ch. 9.2 & Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION generate_report(BORROW conn, BORROW project_id, BORROW dir) -> Result<PathBuf, Module11Error>:
    repo = DashboardRepository::new(conn)
    // 1. IMPURE READS
    dashboard   = build_project_dashboard(conn, project_id)?
    comparisons = repo.list_comparisons(project_id, 10)?
    indicators  = repo.list_plot_indicator_rows(project_id)?
    raw_results = list_plugin_results(conn, project_id, 200)?
    // 2. PURE TRANSFORM
    explorer_rows = raw_results.iter().map(to_explorer_display_row).collect()
    // 3. PURE RENDER (with impure project_name & clock injected at the edge)
    html = render_report_html(repo.project_name(project_id), dashboard, comparisons, indicators, explorer_rows, now_iso_utc())
    // 4. IMPURE WRITE
    RETURN write_timestamped_file(dir, "dashboard_report", "html", BORROW html)
  ```

---

## Test-Only Code (`#[cfg(test)]`, Lines 61–153 — Excluded from Production Binary)

### `tests::seeded_db` (Lines 72–126)
- **Purity:** Function `seeded_db` is **IMPURE** (test fixture) because it creates an in-memory SQLite DB and executes `CREATE TABLE` + `INSERT` statements (including a project named `'Demo & <Test>'` to verify HTML escaping).
- **Side Effects:** Mutates an isolated in-memory SQLite database.
- **Ownership & Borrowing:** Returns an owned `Connection` moved into each integration test.
- **Lifetime:** N/A (returns owned `Connection`).
- **Pseudocode:**
  ```text
  TEST_HELPER seeded_db() -> Connection:   // IMPURE (test-only in-memory DB)
    conn = open_in_memory_sqlite()
    run schema migrations
    INSERT project ('p1', 'Demo & <Test>'), 1 session, 1 image, 1 plot, 1 indicator
    RETURN MOVE conn
  ```


---

## Added Preview Renderer, Custom-Path Writer & Plot Map Integration

### `render_report_string`
- **Purity:** **IMPURE (DB reads + UTC clock)** — returns the rendered Indonesian HTML report as `Result<String, String>` without writing to disk (used by the live `<iframe>` preview in `Pratinjau ekspor`).

### `write_report_to`
- **Purity:** **IMPURE (DB reads + UTC clock + filesystem write)** — accepts `output_path: Option<&Path>` so the report can be written to either a user-chosen Save-As path (`write_text_file`) or a timestamped file in Downloads (`write_timestamped_file`). Original `write_report` delegates here with `None`.

### `build_report_html` (Updated)
- Now also loads `plots = repository.list_plots(project_id)?` and passes `&plots` into pure `render_report_html`, embedding the inline SVG **Peta batas plot** inside the generated HTML report.
