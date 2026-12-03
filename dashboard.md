# Code Explanation: `module_11/dashboard.rs`

**Source file:** `src-tauri/src/modules/module_11/dashboard.rs` (187 lines; logic lines 1–57, integration tests lines 59–187)  
**Purity:** **Impure (Thin Orchestrator — Read-Only)** — each function follows the 2-step pipeline: **Impure Read (`DashboardRepository`) → Pure Transform (`transform`)**.

---

## Line-by-Line Walkthrough

### Lines 14–19 — Imports & Re-exports
- **What it does:** Re-exports `IndicatorAggregate`, `Module11Error`, `PluginResultRow`, `PluginUsage`, and `ProjectDashboard` from `models.rs` so existing callers (`commands/dashboard.rs`) keep importing from `module_11::dashboard::*` without breaking.
- **Rust Book Ch. 7.4:** Backwards-compatible facade via `pub use`.

### Lines 21–46 — `pub fn build_project_dashboard(conn: &Connection, project_id: &str) -> Result<ProjectDashboard, Module11Error>`
- **What it does:**
  1. Wraps the borrowed `conn` in `DashboardRepository::new(conn)`.
  2. Reads all scalar counts + `plot_totals` into an immutable `DashboardCounts` struct.
  3. Reads `indicator_aggregates`, `plugins`, and the latest `ComparisonRecord` (`.list_comparisons(project_id, 1)?.into_iter().next()`).
  4. Hands everything to the pure `build_dashboard_from_parts(...)` and returns `Ok(...)`.
- **Rust & Course Concepts:**
  - **Week 1 (Functional Core, Imperative Shell):** Zero SQL, zero math (`area / 10_000.0`), and zero `mut` variables live in this function — it only composes repository reads with a pure assembler.
  - **Week 7 (Ownership & Borrowing):** `conn` is borrowed (`&Connection`), while the `Vec`s returned by the repository are *moved* straight into `build_dashboard_from_parts` without cloning.
  - **Week 9 (Iterators — `into_iter().next()`):** Consumes the 1-element `Vec<ComparisonRecord>` and moves its first element into `Option<ComparisonRecord>` without cloning!
  - **Week 10 (`Result` & `?`):** Any database or plot error short-circuits cleanly via `?`.

### Lines 48–57 — `pub fn list_plugin_results(conn: &Connection, project_id: &str, limit: usize) -> Result<Vec<PluginResultRow>, Module11Error>`
- **What it does:**
  1. Calls `DashboardRepository::new(conn).list_raw_plugin_runs(project_id, limit)?` (impure read).
  2. Calls `flatten_plugin_runs(&runs)` (pure JSON parsing + flattening) and returns `Ok(...)`.
- **Rust & Course Concepts:**
  - **Week 1 (Separation of Concerns):** Previously 54 lines mixing SQL and a nested mutable `for` loop; now 2 lines clearly separating I/O from pure data transformation.

### Lines 59–187 — `#[cfg(test)] mod tests`
- **What it does:** End-to-end integration tests against an in-memory SQLite database (`Connection::open_in_memory()`) verifying `build_project_dashboard` totals/aggregates and `list_plugin_results` flattening with units.
