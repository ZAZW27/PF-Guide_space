# Code Explanation: `module_11/dashboard.rs`

**Source file:** `src-tauri/src/modules/module_11/dashboard.rs` (187 lines; production code lines 1–57, integration tests lines 59–187)  
**Folder classification:** **Impure (Thin Orchestrator)** — production code is only lines 1–57 (2 thin *read → transform* functions); lines 59–187 are `#[cfg(test)]` integration tests (not compiled into the app).

---

## Per-Function Breakdown

### `build_project_dashboard` (Lines 22–46)
- **Purity:** Function `build_project_dashboard` is **IMPURE** because it reads live data from SQLite through `DashboardRepository`. The actual assembly (`build_dashboard_from_parts`) is pure, but because this function depends on external database state, the function as a whole is impure.
- **Side Effects:** Read-only SQLite queries (`plot_totals`, `count_sessions`, `count_images`, `count_geotagged_images`, `count_plugin_results`, `list_indicator_aggregates`, `list_plugin_usage`, `list_comparisons`). Never writes to the DB.
- **Ownership & Borrowing:** Borrows `conn: &Connection` and `project_id: &str`. Moves the owned `Vec`s (`indicator_aggregates`, `plugins`) straight into `build_dashboard_from_parts` without cloning. `.into_iter().next()` moves the first `ComparisonRecord` out of the 1-element `Vec` into `Option<ComparisonRecord>`.
- **Lifetime:** `repository`'s `'conn` borrow lives only inside this function; returned `ProjectDashboard` is fully owned.
- **Concepts:** Week 1 (Functional Core, Imperative Shell), Week 7 (Borrowing & Move Semantics), Week 9 (`into_iter().next()`), Week 10 (`Result` & `?`); Rust Book Ch. 4.1, Ch. 9.2, Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION build_project_dashboard(BORROW conn, BORROW project_id) -> Result<ProjectDashboard, Module11Error>:
    repo = DashboardRepository::new(conn)
    // 1. IMPURE READS
    (plots, area_m2) = repo.plot_totals(project_id)?
    counts = DashboardCounts {
      sessions:         repo.count_sessions(project_id)?,
      images:           repo.count_images(project_id)?,
      geotagged_images: repo.count_geotagged_images(project_id)?,
      plots,
      plugin_results:   repo.count_plugin_results(project_id)?,
      plot_area_m2:     area_m2
    }
    aggregates  = repo.list_indicator_aggregates(project_id)?
    plugins     = repo.list_plugin_usage(project_id)?
    latest_cmp  = first_element_or_none(repo.list_comparisons(project_id, 1)?)
    // 2. PURE ASSEMBLY
    RETURN Ok(build_dashboard_from_parts(project_id, counts, MOVE aggregates, MOVE plugins, MOVE latest_cmp))
  ```

### `list_plugin_results` (Lines 50–57)
- **Purity:** Function `list_plugin_results` is **IMPURE** because it reads `plugin_image_result` rows from SQLite before passing them to the pure `flatten_plugin_runs`.
- **Side Effects:** Read-only SQLite query (`list_raw_plugin_runs`).
- **Ownership & Borrowing:** Borrows `conn: &Connection` and `project_id: &str`; `limit: usize` is `Copy`; borrows `&runs` into `flatten_plugin_runs`; returns owned `Result<Vec<PluginResultRow>, Module11Error>`.
- **Lifetime:** `conn` and `project_id` borrows end on return; `runs` is dropped after `flatten_plugin_runs` finishes.
- **Concepts:** Week 1 (Read → Transform separation), Week 7 (Borrowing), Week 10 (`Result` & `?`).
- **Pseudocode:**
  ```text
  FUNCTION list_plugin_results(BORROW conn, BORROW project_id, limit) -> Result<List<PluginResultRow>, Module11Error>:
    runs = DashboardRepository::new(conn).list_raw_plugin_runs(project_id, limit)?   // IMPURE READ
    RETURN Ok(flatten_plugin_runs(BORROW runs))                                      // PURE TRANSFORM
  ```

---

## Test-Only Code (`#[cfg(test)]`, Lines 59–187 — Excluded from Production Binary)

### `tests::memory_db` (Lines 65–146)
- **Purity:** Function `memory_db` is **IMPURE** (test fixture) because it opens an in-memory SQLite database and executes `CREATE TABLE` and `INSERT` statements to seed dummy rows for integration tests. **It cannot be pure** because mutating database tables is inherently a side effect.
- **Side Effects:** Creates and mutates an isolated in-memory SQLite `Connection` (disappears when dropped at the end of each test).
- **Ownership & Borrowing:** Returns an owned `Connection` moved to each test function.
- **Lifetime:** N/A (returns owned `Connection`).
- **Pseudocode:**
  ```text
  TEST_HELPER memory_db() -> Connection:   // IMPURE (test-only in-memory DB)
    conn = open_in_memory_sqlite()
    run schema migrations (Module 1, 9, 10, plugin_manager)
    INSERT 1 project ('p1'), 1 session ('s1'), 1 geotagged image ('img1'),
           1 plot ('Plot A'), 2 indicators, 1 plugin result
    RETURN MOVE conn
  ```


---

## Updates to Impure Pipelines

### `build_project_dashboard` (Updated)
- **Purity:** **IMPURE (DB reads)** — thin *read -> pure transform* pipeline.
- **What changed:**
  - Sums both `count_plugin_results` (image runs) and `count_plot_plugin_runs` (plot/AOI runs) into `plugin_results`.
  - Combines image and plot plugin usage via pure `merge_plugin_usage`.
  - Loads up to 50 temporal comparisons (`list_comparisons(project_id, 50)`), per-session stats (`list_session_stats`), and per-plot indicators (`list_plot_indicator_rows`), then attaches them via pure `with_dashboard_details`.

### `list_plugin_results` (Updated)
- **Purity:** **IMPURE (DB reads)** — fetches both `list_raw_plugin_runs` and `list_plot_indicator_rows`, transforms each via pure `flatten_plugin_runs` / `plot_indicator_to_result_row`, and merges + sorts them via pure `merge_plugin_result_rows`.
