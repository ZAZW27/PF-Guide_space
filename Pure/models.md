# Code Explanation: `module_11/models.rs`

**Source file:** `src-tauri/src/modules/module_11/models.rs` (135 lines)  
**Folder classification:** **Pure** — immutable data types, 1 pure trait conversion, and 1 pure method.

---

## Data Types (Lines 15–127)

### `enum Module11Error` (Lines 19–33)
- **What it is:** Sum type representing every possible error in Module 11 (`Database`, `Plot`, `Serialization`, `Io`).
- **Ownership & Borrowing:** Owns its inner error values (`rusqlite::Error`, `String`, `serde_json::Error`, `std::io::Error`), except `Io.context` which is a `&'static str`.
- **Lifetime:** `context: &'static str` lives for the entire program duration (baked into the binary, zero heap allocation).
- **Concepts:** Week 10 (`enum`, `Result`, `?`); Rust Book Ch. 6.1, Ch. 9.2, Ch. 10.3 (`'static`).

### Structs: `IndicatorAggregate`, `PluginUsage`, `SessionStat`, `ProjectDashboard`, `PluginResultRow`, `RawPluginRun`, `PlotIndicatorRow`, `ExportMetricRow`
- **What they are:** Immutable domain records. Fields use owned types (`String`, `Vec`, `Option<String>`, `Option<f64>`) so they can live independently after a SQLite query finishes.
  - `SessionStat`: per-session image & GPS counts (`session_id`, `session_name`, `images`, `geotagged_images`, `date_start`) for session statistics charts.
  - `ProjectDashboard`: now also carries `session_stats: Vec<SessionStat>`, `plot_indicators: Vec<PlotIndicatorRow>`, and `comparisons: Vec<ComparisonRecord>` (with `#[serde(default)]`) so the frontend can render plot comparisons, session charts, and temporal summaries without extra commands.
  - `RawPluginRun` & `PlotIndicatorRow`: include `execution_id: Option<String>` so CSV exports can group metrics from the same plugin execution. `PlotIndicatorRow` also derives `Serialize`/`Deserialize` (`camelCase`).
  - `ExportMetricRow`: unified CSV row combining both plot indicators and image plugin runs, tagged with a 1-based `execution_no: usize`.
- **Ownership & Lifetimes:** Zero borrowed references inside these structs -> no lifetime parameter needed; each struct owns its heap data.
- **Concepts:** Week 7 (Immutability, Ownership, Data Types); Week 10 (`Option<T>`); Rust Book Ch. 4.1, Ch. 5.1, Ch. 6.1.

### `struct DashboardCounts` (Lines 83–91)
- **What it is:** Bundles the 6 scalar counts (`sessions`, `images`, `geotagged_images`, `plots`, `plugin_results`, `plot_area_m2`).
- **Ownership & Memory:** Derives `Copy` — all 6 fields live on the **stack** (`usize` + `f64`). Passing it by value copies a few stack bytes with zero heap allocation.
- **Concepts:** Week 7 (`Copy` vs Move, Stack vs Heap); Rust Book Ch. 4.1.

---

## Per-Function Breakdown

### `From<PlotError>::from` (Lines 35–39)
- **Purity:** Function `from` is **PURE** because given the same `PlotError`, it always returns the exact same `Module11Error::Plot` with zero side effects.
- **Side Effects:** None.
- **Ownership & Borrowing:** Takes `error: PlotError` **by value (moved)** and moves `error.0` (the inner `String`) directly into `Module11Error::Plot` — zero cloning.
- **Lifetime:** N/A (takes owned value, returns owned value).
- **Concepts:** Week 11 (Traits — `std::convert::From`), Week 10 (`?` operator auto-conversion), Week 7 (Move semantics); Rust Book Ch. 9.2 & Ch. 10.2.
- **Pseudocode:**
  ```text
  FUNCTION from(error: PlotError) -> Module11Error:
    MOVE error.message INTO Module11Error.Plot
    RETURN that Module11Error
  ```

### `PlotIndicatorRow::display` (Lines 132–134)
- **Purity:** Function `display` is **PURE** because it only reads `self`'s fields and delegates to the pure function `format_metric_value`, always producing the same `String` for the same row.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `&self` immutably (does not mutate or consume the row). Calls `.as_deref()` to borrow `Option<&str>` from `Option<String>` without cloning. Returns a newly owned `String`.
- **Lifetime:** `&self` is borrowed only for the duration of the call; the returned `String` is owned (no lifetime tie to `self`).
- **Concepts:** Week 1 (Pure Function & Composition), Week 7 (Immutable Borrowing), Week 10 (`Option::as_deref`); Rust Book Ch. 5.3.
- **Pseudocode:**
  ```text
  METHOD display(BORROW self) -> String:
    RETURN format_metric_value(
      self.value,
      BORROW_STR(self.unit),
      BORROW_STR(self.text_value)
    )
  ```
