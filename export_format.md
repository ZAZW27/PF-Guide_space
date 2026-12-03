# Code Explanation: `module_11/export_format.rs`

**Source file:** `src-tauri/src/modules/module_11/export_format.rs` (201 lines; logic lines 1–94, unit tests lines 96–201)  
**Purity:** **100% Pure** — every function is deterministic with zero DB, filesystem, or clock access. (See note on `sort_plots_by_name` below regarding local ownership mutation.)

---

## Line-by-Line Walkthrough

### Lines 13–15 — `PLOT_INDICATOR_CSV_HEADER`
- **What it does:** Constant CSV header line (`"plot,plugin,indicator,unit,value,text_value,created_at\n"`).
- **Rust Book Ch. 3.1:** Compile-time immutable `&'static str` constant.

### Lines 17–24 — `pub fn csv_cell(value: &str) -> String`
- **What it does:** Escapes one CSV field per RFC 4180: if `value` contains `,`, `"`, or `\n`, doubles internal quotes and wraps in `"..."`; otherwise returns `value.to_string()`.
- **Rust & Course Concepts:**
  - **Week 1 (Pure Function)** & **Week 7 (Borrowing `&str` → owned `String`)**.
  - **Rust stdlib (`Pattern` trait):** `value.contains([',', '"', '\n'])` checks an array of `char`s in a single pass.

### Lines 26–38 — `pub fn format_plot_indicator_csv_row(row: &PlotIndicatorRow) -> String`
- **What it does:** Formats one `PlotIndicatorRow` into one escaped CSV line. Replaces the old imperative `for` loop body that destructured an unnamed 7-tuple.
- **Rust & Course Concepts:**
  - **Week 7 (Borrowing):** Borrows `&PlotIndicatorRow` immutably; reads fields via `&row.plot`, `row.unit.as_deref()`, etc. without moving or cloning fields.
  - **Week 10 (`Option` Combinators):** `row.unit.as_deref().unwrap_or("")` turns `Option<String>` into `&str`; `row.value.map(|v| v.to_string()).unwrap_or_default()` formats an optional `f64` or produces `""`.

### Lines 40–45 — `pub fn format_plot_indicators_csv(rows: &[PlotIndicatorRow]) -> String`
- **What it does:** Builds the entire CSV file content by chaining the header with every formatted row:
  ```rust
  std::iter::once(PLOT_INDICATOR_CSV_HEADER.to_string())
      .chain(rows.iter().map(format_plot_indicator_csv_row))
      .collect()
  ```
- **Rust & Course Concepts:**
  - **Week 1 (Immutability):** Replaces `let mut csv = ...; for row in rows { csv.push_str(...); }` with zero `mut` bindings.
  - **Week 9 (`map`, `collect`, Higher-Order Functions) / Rust Book Ch. 13.2:** Passes `format_plot_indicator_csv_row` directly as a function value to `.map(...)`.
  - **Week 11 (Iterator Adapters — `once`, `chain`) / Rust stdlib `std::iter`:** `once` creates a 1-element iterator for the header; `chain` lazily concatenates the header iterator with the row iterator; `.collect::<String>()` joins all `String` items in one pass.

### Lines 47–56 — `pub fn sort_plots_by_name(plots: Vec<PlotRecord>) -> Vec<PlotRecord>`
- **What it does:** Sorts plots alphabetically by `name` (preserving the original `ORDER BY name` behavior after reusing Module 9's `list_plots`, which sorts by `created_at DESC`).
- **Purity & Rust Ownership Nuance (Great exam/presentation point!):**
  - **Week 7 (Ownership & Move Semantics) / Rust Book Ch. 4.1:** Notice `let mut sorted = plots;` mutates *internally*, yet the function is **observationally pure**! Because `plots: Vec<PlotRecord>` is **moved in by value**, Rust's ownership rules guarantee **no other variable in the program can hold a reference to `plots`**. Mutating a uniquely-owned local value and returning it has zero observable side effects (pure from the outside, zero extra `Vec` copy on the inside).
  - **Week 9 (Closures):** `|left, right| left.name.cmp(&right.name)` is a closure passed to `slice::sort_by`.

### Lines 58–70 — `pub fn plot_to_geojson_feature(plot: &PlotRecord) -> Value`
- **What it does:** Maps one `PlotRecord` (from Module 9) into a GeoJSON `Feature` object, reusing `plot.area_ha` directly instead of recomputing `area_m2 / 10_000.0`.
- **Rust & Course Concepts:**
  - **Week 7 (Borrowing `&PlotRecord`)** & **Week 1 (Pure Function)**.

### Lines 72–76 — `pub fn build_plots_geojson(plots: &[PlotRecord]) -> Value`
- **What it does:** Maps `&[PlotRecord]` into a GeoJSON `FeatureCollection` using `plots.iter().map(plot_to_geojson_feature).collect()`.
- **Rust & Course Concepts:**
  - **Week 9 (`iter`, `map`, `collect`) / Rust Book Ch. 13.2.**

### Lines 78–89 — `pub fn build_dashboard_snapshot(dashboard: &ProjectDashboard, results: &[PluginResultRow], exported_at: &str) -> Value`
- **What it does:** Assembles the JSON snapshot containing `exported_at`, `dashboard`, and `plugin_results`.
- **Rust & Course Concepts:**
  - **Week 1 (Purity via Dependency Injection):** Passing `exported_at: &str` as an explicit argument removes the hidden `Utc::now()` impurity, making the output 100% deterministic and unit-testable.

### Lines 91–94 — `pub fn build_export_filename(stem: &str, stamp: &str, extension: &str) -> String`
- **What it does:** Formats `{stem}_{stamp}.{extension}` purely from three borrowed slices.
- **Rust & Course Concepts:**
  - **Week 7 (Borrowing `&str`):** Borrows inputs without taking ownership.

### Lines 96–201 — `#[cfg(test)] mod tests`
- **What it does:** 7 pure unit tests covering CSV escaping, CSV row/document building, plot sorting, GeoJSON feature collection, deterministic snapshot timestamps, and export filename formatting.
