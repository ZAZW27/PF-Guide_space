# Code Explanation: `module_11/export_format.rs`

**Source file:** `src-tauri/src/modules/module_11/export_format.rs` (201 lines; production code lines 1–94, unit tests lines 96–201)  
**Folder classification:** **100% Pure** — deterministic serialization builders with zero DB, filesystem, or clock access.

---

## Constants (Lines 14–15)
- `PLOT_INDICATOR_CSV_HEADER`: compile-time `&'static str` header line.

---

## Per-Function Breakdown

### `csv_cell` (Lines 18–24)
- **Purity:** Function `csv_cell` is **PURE** because it only inspects `value` for `,`, `"`, or `\n` and returns the escaped `String`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `value: &str` immutably; returns an owned `String`.
- **Lifetime:** `&str` borrow ends on return.
- **Concepts:** Week 1 (Pure Function, Immutability), Week 7 (Borrowing); Rust Book Ch. 4.2 & Ch. 4.3.
- **Pseudocode:**
  ```text
  FUNCTION csv_cell(BORROW value) -> String:
    IF value contains ',' OR '"' OR '\n':
      RETURN '"' + replace('"', '""', value) + '"'
    ELSE:
      RETURN copy of value
  ```

### `format_plot_indicator_csv_row` (Lines 27–38)
- **Purity:** Function `format_plot_indicator_csv_row` is **PURE** because it formats one immutable `PlotIndicatorRow` into one CSV line without mutating any shared buffer.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &PlotIndicatorRow` immutably; borrows string fields via `&row.plot` and `Option::as_deref()` without cloning. Returns an owned `String`.
- **Lifetime:** `&PlotIndicatorRow` borrow ends on return.
- **Concepts:** Week 1 (Pure Function), Week 7 (Borrowing), Week 10 (`Option::as_deref`, `Option::map`, `unwrap_or_default`); Rust Book Ch. 4.2 & Ch. 6.1.
- **Pseudocode:**
  ```text
  FUNCTION format_plot_indicator_csv_row(BORROW row) -> String:
    RETURN join_with_commas(
      csv_cell(row.plot),
      csv_cell(row.plugin),
      csv_cell(row.indicator),
      csv_cell(row.unit OR ""),
      to_string(row.value) OR "",
      csv_cell(row.text_value OR ""),
      csv_cell(row.created_at)
    ) + "\n"
  ```

### `format_plot_indicators_csv` (Lines 41–45)
- **Purity:** Function `format_plot_indicators_csv` is **PURE** because it builds the full CSV string by chaining the header with mapped rows — zero `mut` variables, zero side effects.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `rows: &[PlotIndicatorRow]` immutably; returns one owned `String`.
- **Lifetime:** Slice borrow `&[PlotIndicatorRow]` ends on return.
- **Concepts:** Week 1 (Immutability), Week 9 (`iter`, `map`, `collect`, Higher-Order Functions), Week 11 (Iterator Adapters — `std::iter::once`, `Iterator::chain`); Rust Book Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION format_plot_indicators_csv(BORROW rows) -> String:
    header_iter = iterator_of_one(PLOT_INDICATOR_CSV_HEADER)
    row_iter    = rows.iter().map(format_plot_indicator_csv_row)
    RETURN header_iter.chain(row_iter).collect_into_string()
  ```

### `sort_plots_by_name` (Lines 52–56)
- **Purity:** Function `sort_plots_by_name` is **OBSERVATIONALLY PURE (Pure from the outside)** — even though it has a local `let mut sorted = plots;` inside, Rust's ownership rules guarantee **nobody else can hold a reference to `plots`** once moved in. No external state is modified, and the same input list always returns the same sorted list.
- **Side Effects:** None externally observable.
- **Ownership & Borrowing:** Takes `plots: Vec<PlotRecord>` **by move (ownership transfer)**, sorts it in place, and **moves** the sorted `Vec` back to the caller — zero extra vector allocation!
- **Lifetime:** N/A (owned input → owned output).
- **Concepts:** Week 1 (Pure Function), Week 7 (Ownership & Move Semantics), Week 9 (Closures — `|left, right| left.name.cmp(&right.name)`); Rust Book Ch. 4.1 & Ch. 13.1.
- **Pseudocode:**
  ```text
  FUNCTION sort_plots_by_name(MOVE plots) -> List<PlotRecord>:
    // Caller no longer owns `plots`; safe local sort with zero extra copy
    local_sorted = plots
    sort local_sorted by (left, right) => compare(left.name, right.name)
    RETURN MOVE local_sorted
  ```

### `plot_to_geojson_feature` (Lines 59–70)
- **Purity:** Function `plot_to_geojson_feature` is **PURE** because it reads fields from one `PlotRecord` and constructs a new GeoJSON `Feature` `Value`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `plot: &PlotRecord` immutably; returns an owned `serde_json::Value`.
- **Lifetime:** `&PlotRecord` borrow ends on return.
- **Concepts:** Week 1 (Pure Function), Week 7 (Borrowing); Rust Book Ch. 4.2.
- **Pseudocode:**
  ```text
  FUNCTION plot_to_geojson_feature(BORROW plot) -> JsonValue:
    RETURN {
      type: "Feature",
      geometry: plot.geometry,
      properties: { name: plot.name, area_m2: plot.area_m2, area_ha: plot.area_ha, perimeter_m: plot.perimeter_m }
    }
  ```

### `build_plots_geojson` (Lines 73–76)
- **Purity:** Function `build_plots_geojson` is **PURE** because it maps a slice of plots into a GeoJSON `FeatureCollection` using `plot_to_geojson_feature`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `plots: &[PlotRecord]` immutably; returns an owned `Value`.
- **Lifetime:** Slice borrow ends on return.
- **Concepts:** Week 9 (`iter`, `map`, `collect`); Rust Book Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION build_plots_geojson(BORROW plots) -> JsonValue:
    features = plots.iter().map(plot_to_geojson_feature).collect()
    RETURN { type: "FeatureCollection", features: features }
  ```

### `build_dashboard_snapshot` (Lines 79–89)
- **Purity:** Function `build_dashboard_snapshot` is **PURE** because the timestamp (`exported_at`) is passed in as an argument instead of reading `Utc::now()` internally, making the output 100% deterministic.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `&ProjectDashboard`, `&[PluginResultRow]`, and `&str`; returns an owned `Value`.
- **Lifetime:** All input borrows end on return.
- **Concepts:** Week 1 (Pure Function via Dependency Injection of Time), Week 7 (Borrowing); Rust Book Ch. 4.2.
- **Pseudocode:**
  ```text
  FUNCTION build_dashboard_snapshot(BORROW dashboard, BORROW results, BORROW exported_at) -> JsonValue:
    RETURN { exported_at: exported_at, dashboard: dashboard, plugin_results: results }
  ```

### `build_export_filename` (Lines 92–94)
- **Purity:** Function `build_export_filename` is **PURE** because it only formats three strings into `{stem}_{stamp}.{extension}`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows three `&str` slices; returns an owned `String`.
- **Lifetime:** All three `&str` borrows end on return.
- **Concepts:** Week 1 (Pure Function), Week 7 (Borrowing); Rust Book Ch. 4.2.
- **Pseudocode:**
  ```text
  FUNCTION build_export_filename(BORROW stem, BORROW stamp, BORROW extension) -> String:
    RETURN "{stem}_{stamp}.{extension}"
  ```
