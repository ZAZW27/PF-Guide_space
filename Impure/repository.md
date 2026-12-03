# Code Explanation: `module_11/repository.rs`

**Source file:** `src-tauri/src/modules/module_11/repository.rs` (286 lines; production code lines 1–252, tests lines 254–286)  
**Folder classification:** **Impure (Database Shell)** — contains 1 pure helper (`non_negative_count`), 4 boundary-pure `FromRow` mappers, and impure read-only SQLite query methods on `DashboardRepository<'conn>`.

---

## Trait & Struct Definitions

### `trait FromRow: Sized` (Lines 29–31)
- **Role:** Zero-dependency ORM contract mapping `&Row<'_>` → `rusqlite::Result<Self>`.
- **Lifetime:** `Row<'_>` borrows from the active SQLite statement cursor and cannot escape the callback.
- **Concepts:** Week 11 (Traits, `Sized` bound, Conceptual Lifetimes); Rust Book Ch. 10.2 & Ch. 10.3.

### `struct DashboardRepository<'conn>` (Lines 139–141)
- **Role:** Holds `conn: &'conn Connection` — borrows the SQLite connection without taking ownership.
- **Lifetime:** Explicit `'conn` lifetime guarantees `DashboardRepository` cannot outlive the borrowed `Connection` (e.g. the `MutexGuard` in `AppState`).
- **Concepts:** Week 7 (Borrowing), Week 11 (Struct Lifetimes); Rust Book Ch. 4.2 & Ch. 10.3.

---

## Per-Function Breakdown

### `non_negative_count` (Lines 35–37)
- **Purity:** Function `non_negative_count` is **PURE** because it only clamps an `i64` to `>= 0` and converts it to `usize` with zero side effects.
- **Side Effects:** None.
- **Ownership & Borrowing:** `value: i64` is `Copy` on the stack; returns `usize` (`Copy`).
- **Lifetime:** N/A (stack primitives).
- **Concepts:** Week 1 (Pure Function), Week 7 (Data Types), Week 10 (`Result::unwrap_or`); Rust Book Ch. 3.2.
- **Pseudocode:**
  ```text
  FUNCTION non_negative_count(value: i64) -> usize:
    clamped = max(value, 0)
    RETURN try_convert_to_usize(clamped) OR usize::MAX
  ```

### `IndicatorAggregate::from_row` (Lines 39–50)
- **Purity:** Function `IndicatorAggregate::from_row` is **BOUNDARY-PURE** — it performs **no SQL or I/O itself** and always produces the same struct for the same `Row`, but its input `&Row<'_>` only exists inside an impure SQLite query.
- **Side Effects:** None (reads columns already fetched into memory by SQLite).
- **Ownership & Borrowing:** Borrows `row: &Row<'_>`; copies columns into owned struct fields (`String`, `Option<String>`, `usize`, `f64`).
- **Lifetime:** `&Row<'_>` borrow ends when `from_row` returns; returned `IndicatorAggregate` is fully owned and outlives the query.
- **Concepts:** Week 11 (Traits — `FromRow`, Lifetimes), Week 10 (`Result` & `?`); Rust Book Ch. 9.2, Ch. 10.2, Ch. 10.3.
- **Pseudocode:**
  ```text
  FUNCTION from_row(BORROW row) -> Result<IndicatorAggregate>:
    RETURN Ok(IndicatorAggregate {
      indicator: row[0], unit: row[1], plots: non_negative_count(row[2]),
      mean: row[3], min: row[4], max: row[5]
    })
  ```

### `PluginUsage::from_row` (Lines 52–60)
- **Purity:** Function `PluginUsage::from_row` is **BOUNDARY-PURE** (no I/O, deterministic column extraction, borrows `&Row<'_>` from SQLite).
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &Row<'_>`; returns owned `PluginUsage`.
- **Lifetime:** `&Row<'_>` borrow ends on return.
- **Pseudocode:**
  ```text
  FUNCTION from_row(BORROW row) -> Result<PluginUsage>:
    RETURN Ok(PluginUsage { plugin_id: row[0], images: non_negative_count(row[1]), last_run_at: row[2] })
  ```

### `RawPluginRun::from_row` (Lines 62–72)
- **Purity:** Function `RawPluginRun::from_row` is **BOUNDARY-PURE** (no I/O, deterministic column extraction, borrows `&Row<'_>`).
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &Row<'_>`; returns owned `RawPluginRun`.
- **Lifetime:** `&Row<'_>` borrow ends on return.
- **Pseudocode:**
  ```text
  FUNCTION from_row(BORROW row) -> Result<RawPluginRun>:
    RETURN Ok(RawPluginRun { image_id: row[0], file_path: row[1], plugin_id: row[2], metrics_json: row[3], created_at: row[4] })
  ```

### `PlotIndicatorRow::from_row` (Lines 74–86)
- **Purity:** Function `PlotIndicatorRow::from_row` is **BOUNDARY-PURE** (replaces BOTH the 7-tuple in old `exports.rs` and the inline closure in old `report.rs`).
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &Row<'_>`; returns owned `PlotIndicatorRow` (struct field types drive Rust's type inference on `row.get(i)?`).
- **Lifetime:** `&Row<'_>` borrow ends on return.
- **Pseudocode:**
  ```text
  FUNCTION from_row(BORROW row) -> Result<PlotIndicatorRow>:
    RETURN Ok(PlotIndicatorRow {
      plot: row[0], plugin: row[1], indicator: row[2],
      unit: row[3], value: row[4], text_value: row[5], created_at: row[6]
    })
  ```

### `DashboardRepository::new` (Lines 144–146)
- **Purity:** Function `new` is **PURE** (pure constructor — simply wraps a borrowed `&'conn Connection` with zero I/O).
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `conn: &'conn Connection` immutably.
- **Lifetime:** Ties `Self`'s `'conn` lifetime to the input `conn` reference.
- **Pseudocode:**
  ```text
  FUNCTION new(BORROW conn) -> DashboardRepository:
    RETURN DashboardRepository { conn }
  ```

### `DashboardRepository::query_all` (Lines 150–161)
- **Purity:** Function `query_all` is **IMPURE** because it executes a SQL `SELECT` against external SQLite database state (output depends on what rows currently exist in the DB).
- **Side Effects:** Read-only database I/O (`conn.prepare`, `statement.query_map`). Local `mut statement` is required by `rusqlite::Statement::query_map(&mut self, ...)`.
- **Ownership & Borrowing:** Borrows `&self` and `sql: &str`; takes `params: P` by value; returns owned `Result<Vec<T>, Module11Error>`.
- **Lifetime:** `&self` and `sql` borrows end on return; `Vec<T>` is owned.
- **Concepts:** Week 11 (Generics `<T: FromRow, P: Params>`), Week 9 (Higher-Order Function `T::from_row`, `collect`), Week 10 (`collect::<Result<Vec<T>, _>>()?`); Rust Book Ch. 10.1, Ch. 10.2, Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION query_all<T: FromRow>(BORROW self, BORROW sql, params) -> Result<List<T>, Module11Error>:
    stmt = self.conn.prepare(sql)?
    rows = stmt.query_map(params, T::from_row)?.collect_or_stop_on_error()?
    RETURN Ok(rows)
  ```

### `DashboardRepository::query_count` (Lines 164–169)
- **Purity:** Function `query_count` is **IMPURE** because it reads external SQLite state via `conn.query_row`.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `sql: &str`, `project_id: &str`; returns `Result<usize, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION query_count(BORROW self, BORROW sql, BORROW project_id) -> Result<usize, Module11Error>:
    raw_i64 = self.conn.query_row(sql, [project_id], row => row[0])?
    RETURN Ok(non_negative_count(raw_i64))
  ```

### `count_sessions` (Lines 171–173), `count_images` (Lines 175–177), `count_geotagged_images` (Lines 179–181), `count_plugin_results` (Lines 183–185)
- **Purity:** Each of `count_sessions`, `count_images`, `count_geotagged_images`, and `count_plugin_results` is **IMPURE** because it calls `self.query_count(...)` to read external SQLite tables (`session`, `image`, `plugin_image_result`).
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self` and `project_id: &str`; returns `Result<usize, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode (same shape for all 4):**
  ```text
  FUNCTION count_sessions(BORROW self, BORROW project_id)         -> self.query_count(COUNT_SESSIONS_SQL, project_id)
  FUNCTION count_images(BORROW self, BORROW project_id)           -> self.query_count(COUNT_IMAGES_SQL, project_id)
  FUNCTION count_geotagged_images(BORROW self, BORROW project_id) -> self.query_count(COUNT_GEOTAGGED_IMAGES_SQL, project_id)
  FUNCTION count_plugin_results(BORROW self, BORROW project_id)   -> self.query_count(COUNT_PLUGIN_RESULTS_SQL, project_id)
  ```

### `DashboardRepository::plot_totals` (Lines 188–195)
- **Purity:** Function `plot_totals` is **IMPURE** because it queries the external SQLite `plot` table.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self` and `project_id: &str`; returns `Result<(usize, f64), Module11Error>` (stack tuple, `Copy`).
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION plot_totals(BORROW self, BORROW project_id) -> Result<(usize, f64), Module11Error>:
    (raw_count, area_m2) = self.conn.query_row(PLOT_TOTALS_SQL, [project_id], row => (row[0], row[1]))?
    RETURN Ok((non_negative_count(raw_count), area_m2))
  ```

### `list_indicator_aggregates` (Lines 197–202)
- **Purity:** Function `list_indicator_aggregates` is **IMPURE** because it reads `plot_indicator JOIN plot` via `self.query_all`.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; returns owned `Result<Vec<IndicatorAggregate>, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_indicator_aggregates(BORROW self, BORROW project_id) -> Result<List<IndicatorAggregate>, Module11Error>:
    RETURN self.query_all(INDICATOR_AGGREGATES_SQL, [project_id])
  ```

### `list_plugin_usage` (Lines 204–206)
- **Purity:** Function `list_plugin_usage` is **IMPURE** because it reads `plugin_image_result` via `self.query_all`.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; returns owned `Result<Vec<PluginUsage>, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_plugin_usage(BORROW self, BORROW project_id) -> Result<List<PluginUsage>, Module11Error>:
    RETURN self.query_all(PLUGIN_USAGE_SQL, [project_id])
  ```

### `list_raw_plugin_runs` (Lines 209–216)
- **Purity:** Function `list_raw_plugin_runs` is **IMPURE** because it reads `plugin_image_result JOIN image JOIN session` via `self.query_all` (after clamping `limit` with pure `clamp_result_limit`).
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; `limit: usize` is `Copy`; returns owned `Result<Vec<RawPluginRun>, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_raw_plugin_runs(BORROW self, BORROW project_id, limit) -> Result<List<RawPluginRun>, Module11Error>:
    bounded = clamp_result_limit(limit) as i64
    RETURN self.query_all(RAW_PLUGIN_RUNS_SQL, [project_id, bounded])
  ```

### `list_plot_indicator_rows` (Lines 219–224)
- **Purity:** Function `list_plot_indicator_rows` is **IMPURE** because it reads `plot_indicator JOIN plot` via `self.query_all`. (Single query shared by both CSV export and HTML report!)
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; returns owned `Result<Vec<PlotIndicatorRow>, Module11Error>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_plot_indicator_rows(BORROW self, BORROW project_id) -> Result<List<PlotIndicatorRow>, Module11Error>:
    RETURN self.query_all(PLOT_INDICATOR_ROWS_SQL, [project_id])
  ```

### `list_plots` (Lines 227–229)
- **Purity:** Function `list_plots` is **IMPURE** because it delegates to `module_09::plots::list_plots`, which queries the SQLite `plot` table.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; `?` converts `PlotError` → `Module11Error` via `From<PlotError>`; returns owned `Vec<PlotRecord>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_plots(BORROW self, BORROW project_id) -> Result<List<PlotRecord>, Module11Error>:
    RETURN Ok(module_09::plots::list_plots(self.conn, Some(project_id))?)
  ```

### `project_name` (Lines 233–238)
- **Purity:** Function `project_name` is **IMPURE** because it delegates to `module_09::plots::project_name`, which queries the SQLite `project` table.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; returns an owned `String` (falls back to `project_id.to_string()` if missing or error).
- **Lifetime:** Borrows end on return.
- **Concepts:** Week 10 (`Result::ok`, `Option::flatten`, `Option::unwrap_or_else`).
- **Pseudocode:**
  ```text
  FUNCTION project_name(BORROW self, BORROW project_id) -> String:
    maybe_name = module_09::plots::project_name(self.conn, Some(project_id)).ok().flatten()
    RETURN maybe_name OR copy of project_id
  ```

### `list_comparisons` (Lines 241–251)
- **Purity:** Function `list_comparisons` is **IMPURE** because it delegates to `module_10::comparisons::list_comparisons`, which queries `temporal_comparison`.
- **Side Effects:** Read-only database I/O.
- **Ownership & Borrowing:** Borrows `&self`, `project_id: &str`; `limit: usize` is `Copy`; returns owned `Vec<ComparisonRecord>`.
- **Lifetime:** Borrows end on return.
- **Pseudocode:**
  ```text
  FUNCTION list_comparisons(BORROW self, BORROW project_id, limit) -> Result<List<ComparisonRecord>, Module11Error>:
    RETURN Ok(module_10::comparisons::list_comparisons(self.conn, Some(project_id), limit)?)
  ```


---

## Added Impure Queries & Row Mapper

### `FromRow for SessionStat` (Pure mapper inside repository)
- **Purity:** **PURE** mapper converting one borrowed SQLite `Row<'_>` into an owned `SessionStat` (`session_id`, `session_name`, `images`, `geotagged_images`, `date_start`).
- **Concepts:** Week 11 (Traits — `FromRow`).

### `count_plot_plugin_runs`, `list_plot_plugin_usage`, `list_session_stats`
- **Purity:** **IMPURE (DB reads)** — execute read-only SQLite queries against `plot_indicator`, `plot`, `session`, and `image` via `self.query_count` / `self.query_all`.
- **Why added:**
  - `count_plot_plugin_runs` & `list_plot_plugin_usage`: include Module 9 plot/AOI plugin executions alongside image runs in dashboard counts and charts.
  - `list_session_stats`: provides per-session image and GPS coordinate counts for the `Citra per sesi` stacked bar chart.
- **Note:** `RAW_PLUGIN_RUNS_SQL` and `PLOT_INDICATOR_ROWS_SQL` also now select `execution_id` for CSV `execution_no` grouping.
