# Code Explanation: `module_11/models.rs`

**Source file:** `src-tauri/src/modules/module_11/models.rs` (135 lines)  
**Purity:** **Pure** — immutable data definitions, one pure trait conversion (`From<PlotError>`), and one pure method (`PlotIndicatorRow::display`).

---

## Line-by-Line Walkthrough

### Lines 8–13 — Imports (`use`)
- **What it does:** Imports `Serialize`/`Deserialize` from `serde` (for Tauri IPC JSON), `Error` derive macro from `thiserror`, our pure `format_metric_value`, plus `PlotError` (Module 9) and `ComparisonRecord` (Module 10).
- **Rust & Course Concepts:**
  - **Rust Book Ch. 7.3 (`super::` vs `crate::`):** `super::transform` navigates up one module (`module_11`), while `crate::modules::...` starts from the crate root.

### Lines 15–33 — `pub enum Module11Error`
- **What it does:** Defines a single typed error enum representing all four failure categories in Module 11:
  - `Database(rusqlite::Error)` — SQLite query failures
  - `Plot(String)` — errors coming from Module 9's `PlotError`
  - `Serialization(serde_json::Error)` — JSON encoding failures
  - `Io { context: &'static str, source: std::io::Error }` — directory creation / file writing failures
- **Rust & Course Concepts:**
  - **Week 10 (`enum` & Functional Error Handling) / Rust Book Ch. 6.1 & Ch. 9.2:** Uses a sum type (`enum`) with `Result<T, Module11Error>` instead of raw strings or exceptions.
  - **`#[from]` (`thiserror`):** Automatically generates `impl From<rusqlite::Error> for Module11Error` and `impl From<serde_json::Error> for Module11Error`, enabling the `?` operator to convert errors automatically.
  - **Week 11 (Lifetimes) / Rust Book Ch. 10.3 (`'static` lifetime):** `context: &'static str` holds a string slice baked directly into the compiled binary. It lives for the entire program duration and costs **zero heap allocation**.
  - **`#[error(transparent)]`:** Forwards `Display` directly to the inner error so error messages stay identical to the underlying library errors.

### Lines 35–39 — `impl From<PlotError> for Module11Error`
- **What it does:** Converts Module 9's `PlotError(String)` into `Module11Error::Plot(error.0)` so `repository.rs` can use `?` directly on `plots::list_plots(...)`.
- **Rust & Course Concepts:**
  - **Week 11 (Traits) / Rust Book Ch. 10.2 & `std::convert::From`:** Implementing the standard `From<T>` trait hooks into Rust's `?` operator (Rust Book Ch. 9.2: *The `?` operator calls `From::from` on errors*).
  - **Week 7 (Ownership):** `error.0` *moves* the inner `String` out of `PlotError` into `Module11Error::Plot` without cloning.

### Lines 41–76 — `IndicatorAggregate`, `PluginUsage`, `ProjectDashboard`
- **What it does:** Immutable domain structs serialized over Tauri IPC to the React frontend (`#[serde(rename_all = "camelCase")]` converts Rust `snake_case` fields like `plot_area_ha` into JS `camelCase` `plotAreaHa`).
- **Rust & Course Concepts:**
  - **Week 7 (Data Types & Immutability) / Rust Book Ch. 5.1:** Struct fields are immutable unless the whole binding is declared `mut`.
  - **Week 10 (`Option<T>`) / Rust Book Ch. 6.1:** Nullable columns (`unit`, `last_run_at`, `latest_comparison`) are modeled explicitly with `Option<T>` — Rust has no `null` pointer!
  - **Week 11 (Traits — `#[derive(...)]`) / Rust Book Ch. 5.2 & Appendix C:** Auto-implements `Debug`, `Clone`, `PartialEq`, `Serialize`, and `Deserialize`.

### Lines 78–91 — `pub struct DashboardCounts`
- **What it does:** Groups the 6 numeric dashboard counters (`sessions`, `images`, `geotagged_images`, `plots`, `plugin_results`, `plot_area_m2`) into one lightweight struct passed to `build_dashboard_from_parts`.
- **Rust & Course Concepts:**
  - **Week 7 (Ownership, Stack vs Heap, `Copy` trait) / Rust Book Ch. 4.1:** Every field is a fixed-size stack primitive (`usize` or `f64`), so `DashboardCounts` derives `Copy`! Passing it by value copies a few bytes on the stack with **zero heap allocation** and never invalidates the caller's variable.

### Lines 93–127 — `PluginResultRow`, `RawPluginRun`, `PlotIndicatorRow`
- **What it does:**
  - `PluginResultRow`: one flattened metric row sent to the frontend explorer.
  - `RawPluginRun`: raw row from `plugin_image_result JOIN image` *before* JSON flattening (keeps DB shape separate from explorer shape).
  - `PlotIndicatorRow`: shared representation of one `plot_indicator JOIN plot` row used by BOTH CSV export and HTML report.
- **Rust & Course Concepts:**
  - **Week 7 (Ownership):** Every field is an *owned* type (`String`, `Option<String>`, `Option<f64>`) rather than a borrowed `&str`, so these structs can outlive the SQLite query that created them.

### Lines 129–135 — `impl PlotIndicatorRow { pub fn display(&self) -> String }`
- **What it does:** Formats the indicator's value (number + unit, or text fallback) by delegating to the pure helper `format_metric_value`.
- **Rust & Course Concepts:**
  - **Week 1 (Pure Function & Composition):** Delegates to a single pure source of truth instead of duplicating formatting logic.
  - **Week 7 (Borrowing — `&self`) / Rust Book Ch. 5.3:** Borrows `self` immutably; does not consume or mutate the row.
  - **Week 10 (`Option::as_deref`) / Rust stdlib docs:** `self.unit.as_deref()` converts `&Option<String>` into `Option<&str>` without allocating or cloning a `String`!
