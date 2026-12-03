# Code Explanation: `module_11/transform.rs`

**Source file:** `src-tauri/src/modules/module_11/transform.rs` (275 lines; production code lines 1–147, unit tests lines 149–275)  
**Folder classification:** **100% Pure** — every single function is pure, has zero `mut` variables, zero side effects, and zero I/O.

---

## Constants (Lines 19–23)
- `SQUARE_METRES_PER_HECTARE = 10_000.0`, `MIN_RESULT_LIMIT = 1`, `MAX_RESULT_LIMIT = 500` — compile-time immutable constants (Rust Book Ch. 3.1).

---

## Per-Function Breakdown

### `m2_to_hectares` (Lines 26–28)
- **Purity:** Function `m2_to_hectares` is **PURE** because it only divides `area_m2` by a constant (`10_000.0`); the same number always gives the same result.
- **Side Effects:** None.
- **Ownership & Borrowing:** `area_m2: f64` is `Copy` (copied on the stack, zero heap allocation).
- **Lifetime:** N/A (stack primitive `f64`).
- **Concepts:** Week 1 (Pure Function, Referential Transparency), Week 7 (`Copy` types); Rust Book Ch. 3.3 & Ch. 4.1.
- **Pseudocode:**
  ```text
  FUNCTION m2_to_hectares(area_m2) -> float:
    RETURN area_m2 / 10000.0
  ```

### `clamp_result_limit` (Lines 31–33)
- **Purity:** Function `clamp_result_limit` is **PURE** because it clamps `limit` into `1..=500` and returns a new `usize` without changing any external state.
- **Side Effects:** None.
- **Ownership & Borrowing:** `limit: usize` is `Copy` on the stack.
- **Lifetime:** N/A (stack primitive `usize`).
- **Concepts:** Week 1 (Pure Function, Immutability); Rust Book Ch. 3.2.
- **Pseudocode:**
  ```text
  FUNCTION clamp_result_limit(limit) -> int:
    IF limit < 1   THEN RETURN 1
    IF limit > 500 THEN RETURN 500
    RETURN limit
  ```

### `extract_filename` (Lines 39–41)
- **Purity:** Function `extract_filename` is **PURE** because it only inspects the characters of `path` and returns a sub-slice; the same path always yields the same filename.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `path: &str` immutably and returns a borrowed `&str` slice pointing inside `path` — **zero heap allocation**.
- **Lifetime:** Implicit elided lifetime `'a`: `fn extract_filename<'a>(path: &'a str) -> &'a str`. The returned `&str` borrows from `path` and cannot outlive `path` (prevents dangling references at compile time).
- **Concepts:** Week 7 (String Slices & Borrowing), Week 10 (`Option::unwrap_or`), Week 11 (Conceptual Lifetimes / Lifetime Elision); Rust Book Ch. 4.3 & Ch. 10.3.
- **Pseudocode:**
  ```text
  FUNCTION extract_filename(BORROW path) -> BORROWED slice of path:
    parts = split path from the right on '/' or '\'
    RETURN first part from the right, OR path if empty
  ```

### `format_metric_value` (Lines 45–58)
- **Purity:** Function `format_metric_value` is **PURE** because it only pattern-matches its 3 inputs and constructs a new formatted `String`.
- **Side Effects:** None.
- **Ownership & Borrowing:** `value: Option<f64>` is `Copy`; `unit: Option<&str>` and `text_value: Option<&str>` are **borrowed** (no cloning needed by caller). Returns a newly owned `String`.
- **Lifetime:** Input borrows live only during this call; returned `String` is owned.
- **Concepts:** Week 10 (Exhaustive `match` on tuples & `Option`), Week 7 (Borrowing); Rust Book Ch. 6.2.
- **Pseudocode:**
  ```text
  FUNCTION format_metric_value(value, BORROW unit, BORROW text_value) -> String:
    MATCH (value, text_value):
      (Some(num), _):
        IF unit is empty or None -> RETURN "{num:.4}"
        ELSE                     -> RETURN "{num:.4} {unit}"
      (None, Some(text)) -> RETURN copy of text
      (None, None)       -> RETURN ""
  ```

### `format_signed_delta` (Lines 61–64)
- **Purity:** Function `format_signed_delta` is **PURE** because it deterministically prepends `"+"` for non-negative deltas and formats to 2 decimal places.
- **Side Effects:** None.
- **Ownership & Borrowing:** `delta: f64` is `Copy`; `sign` is an immutable `&'static str`; returns an owned `String`.
- **Lifetime:** `sign` has `'static` lifetime; returned `String` is owned.
- **Concepts:** Week 1 (Pure Function, Immutability); Rust Book Ch. 3.5 (`if` expression).
- **Pseudocode:**
  ```text
  FUNCTION format_signed_delta(delta) -> String:
    sign = IF delta >= 0.0 THEN "+" ELSE ""
    RETURN "{sign}{delta:.2}"
  ```

### `parse_metric_value` (Lines 68–75)
- **Purity:** Function `parse_metric_value` is **PURE** because it maps one JSON `Value` to `Option<(Option<f64>, Option<String>)>` with no side effects.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `value: &Value` immutably; only clones/allocates a `String` for `Value::String` or `Value::Bool`.
- **Lifetime:** `&Value` borrow ends when the function returns; returned `Option` owns its inner values.
- **Concepts:** Week 10 (`match`, `Option`), Week 7 (Borrowing & Dereferencing `*flag`); Rust Book Ch. 6.1 & Ch. 6.2.
- **Pseudocode:**
  ```text
  FUNCTION parse_metric_value(BORROW json_val) -> Option<(Option<float>, Option<String>)>:
    MATCH json_val:
      Number(n) -> RETURN Some((n as float, None))
      String(s) -> RETURN Some((None, Some(copy of s)))
      Bool(b)   -> RETURN Some((Some(1.0 if b else 0.0), Some("true"/"false")))
      other     -> RETURN None   // skip arrays, objects, null
  ```

### `flatten_plugin_run` (Lines 79–102)
- **Purity:** Function `flatten_plugin_run` is **PURE** because it parses `run.metrics_json` and builds a new `Vec<PluginResultRow>` using immutable iterator combinators; malformed JSON safely returns an empty `Vec`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `run: &RawPluginRun` immutably. Clones `image_id`, `file_path`, `plugin_id`, `created_at` per metric because one run can produce multiple independent owned rows.
- **Lifetime:** `&RawPluginRun` borrow ends on return; returned `Vec<PluginResultRow>` is fully owned.
- **Concepts:** Week 9 (Closures, `iter`, `filter_map`, `map`, `collect`), Week 10 (`Result::ok`, `Option::and_then`, `unwrap_or_default`); Rust Book Ch. 13.1 & Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION flatten_plugin_run(BORROW run) -> List<PluginResultRow>:
    parsed = parse_json(run.metrics_json)   // None if invalid JSON
    IF parsed is a JSON object map:
      RETURN map.entries()
        .filter_map((metric, val) =>
          IF parse_metric_value(val) is Some((num, text)):
            BUILD PluginResultRow(run fields + metric + default_unit(metric) + num + text)
          ELSE:
            SKIP
        )
        .collect()
    ELSE:
      RETURN []
  ```

### `flatten_plugin_runs` (Lines 110–112)
- **Purity:** Function `flatten_plugin_runs` is **PURE** because it composes `flatten_plugin_run` over an immutable slice via `flat_map`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `runs: &[RawPluginRun]` immutably; returns a newly owned flat `Vec<PluginResultRow>`.
- **Lifetime:** `&[RawPluginRun]` slice borrow ends on return.
- **Concepts:** Week 9 (Higher-Order Functions, `flat_map`, `collect`), Week 11 (Lazy Iterator Adapters), Week 12 (Rayon parallelization seam noted in doc comment); Rust Book Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION flatten_plugin_runs(BORROW runs) -> List<PluginResultRow>:
    RETURN runs.iter().flat_map(flatten_plugin_run).collect()
  ```

### `to_explorer_display_row` (Lines 115–122)
- **Purity:** Function `to_explorer_display_row` is **PURE** because it only composes two pure functions (`extract_filename` and `format_metric_value`) on a borrowed row.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &PluginResultRow` immutably; returns an owned 4-tuple of `String`s.
- **Lifetime:** `&PluginResultRow` borrow ends on return.
- **Concepts:** Week 1 (Function Composition), Week 7 (Borrowing); Rust Book Ch. 4.2.
- **Pseudocode:**
  ```text
  FUNCTION to_explorer_display_row(BORROW row) -> (String, String, String, String):
    RETURN (
      extract_filename(row.file_path),
      row.plugin_id,
      row.metric,
      format_metric_value(row.value, row.unit, row.text_value)
    )
  ```

### `build_dashboard_from_parts` (Lines 128–147)
- **Purity:** Function `build_dashboard_from_parts` is **PURE** because it only assembles a `ProjectDashboard` from its arguments and converts `plot_area_m2` via `m2_to_hectares`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `project_id: &str`; `counts: DashboardCounts` is `Copy`; `indicator_aggregates`, `plugins`, and `latest_comparison` are **moved in by value** (zero deep-copying of vectors!).
- **Lifetime:** `&str` borrow ends on return; returned `ProjectDashboard` owns all fields.
- **Concepts:** Week 7 (Ownership & Move Semantics), Week 1 (Pure Core Assembly); Rust Book Ch. 4.1.
- **Pseudocode:**
  ```text
  FUNCTION build_dashboard_from_parts(BORROW project_id, counts, MOVE aggregates, MOVE plugins, MOVE latest_cmp) -> ProjectDashboard:
    RETURN ProjectDashboard {
      project_id: copy of project_id,
      counts fields...,
      plot_area_ha: m2_to_hectares(counts.plot_area_m2),
      indicator_aggregates: MOVE aggregates,
      plugins: MOVE plugins,
      latest_comparison: MOVE latest_cmp
    }
  ```


---

## Added Pure Functions (Unified Plugin Metrics & Dashboard Details)

### `plot_indicator_to_result_row`
- **Purity:** Function `plot_indicator_to_result_row` is **PURE** because it maps one borrowed `PlotIndicatorRow` to one `PluginResultRow` deterministically with zero side effects.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &PlotIndicatorRow` immutably; constructs and returns an owned `PluginResultRow` with `image_id = format!("plot:{}", row.plot)`.
- **Concepts:** Week 1 (Pure Function), Week 7 (Immutable Borrowing), Week 9 (Iterator `map` adapter).
- **Pseudocode:**
  ```text
  FUNCTION plot_indicator_to_result_row(BORROW row: PlotIndicatorRow) -> PluginResultRow:
    RETURN PluginResultRow {
      image_id: "plot:" + row.plot,
      file_path: "Plot: " + row.plot,
      plugin_id: CLONE(row.plugin),
      metric: CLONE(row.indicator),
      unit: CLONE(row.unit),
      value: row.value,
      text_value: CLONE(row.text_value),
      created_at: CLONE(row.created_at)
    }
  ```

### `merge_plugin_usage`
- **Purity:** Function `merge_plugin_usage` is **PURE** because it folds two immutable slices (`image_usage`, `plot_usage`) into a deterministic `BTreeMap`-sorted `Vec<PluginUsage>`.
- **Side Effects:** None (mutates only a local `BTreeMap` owned inside the function).
- **Ownership & Borrowing:** Borrows `&[PluginUsage]` twice; returns a newly owned `Vec<PluginUsage>`.
- **Concepts:** Week 9 (Iterator chaining, accumulation), Week 10 (`Option` max timestamp selection).
- **Pseudocode:**
  ```text
  FUNCTION merge_plugin_usage(BORROW image_usage, BORROW plot_usage) -> Vec<PluginUsage>:
    CREATE local map: BTreeMap<plugin_id, (count, latest_timestamp)>
    FOR entry IN CHAIN(image_usage, plot_usage):
      ADD entry.images TO map[entry.plugin_id].count
      KEEP max(map[entry.plugin_id].latest_timestamp, entry.last_run_at)
    RETURN map.into_iter().map(PluginUsage).collect()
  ```

### `merge_plugin_result_rows`
- **Purity:** Function `merge_plugin_result_rows` is **PURE** because it combines two owned vectors, sorts deterministically by `(created_at DESC, plugin_id ASC, metric ASC)`, and truncates to `clamp_result_limit(limit)`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Moves `image_rows` and `plot_rows` in by value (zero cloning of row strings); returns the merged `Vec<PluginResultRow>`.
- **Concepts:** Week 7 (Move semantics), Week 9 (`into_iter().chain().collect()`).

### `with_dashboard_details`
- **Purity:** Function `with_dashboard_details` is **PURE** because it uses Rust struct update syntax (`..dashboard`) to attach `session_stats`, `plot_indicators`, and `comparisons` without mutating any external state.
- **Side Effects:** None.
- **Ownership & Borrowing:** Moves `dashboard` and the three `Vec`s in by value and returns the enriched `ProjectDashboard` (zero copying).
- **Concepts:** Week 1 (Immutability / functional update), Week 7 (Move semantics, struct update syntax).
