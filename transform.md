# Code Explanation: `module_11/transform.rs`

**Source file:** `src-tauri/src/modules/module_11/transform.rs` (275 lines; logic lines 1–147, unit tests lines 149–275)  
**Purity:** **100% Pure** — every function is deterministic, has zero side effects, uses zero `mut` variables, and never touches the database, filesystem, or clock.

---

## Line-by-Line Walkthrough

### Lines 18–23 — Module Constants
- **What it does:** Defines `SQUARE_METRES_PER_HECTARE = 10_000.0`, `MIN_RESULT_LIMIT = 1`, and `MAX_RESULT_LIMIT = 500`.
- **Rust & Course Concepts:**
  - **Rust Book Ch. 3.1 (Constants):** `const` values are always immutable, must have explicit types, and are inlined at compile time (zero runtime memory overhead).

### Lines 25–28 — `pub fn m2_to_hectares(area_m2: f64) -> f64`
- **What it does:** Converts square metres to hectares (`area_m2 / 10_000.0`).
- **Rust & Course Concepts:**
  - **Week 1 (Pure Function & Referential Transparency):** Same `f64` input always yields the same `f64` output.
  - **Week 7 (`Copy` types / Rust Book Ch. 3.3):** Expression-based return (no semicolon, no `return` keyword). `f64` is `Copy` on the stack.

### Lines 30–33 — `pub fn clamp_result_limit(limit: usize) -> usize`
- **What it does:** Forces any requested row limit into `1..=500` using `usize::clamp`.
- **Rust & Course Concepts:**
  - **Week 1 (Immutability):** Returns a new clamped `usize` without mutating the caller's variable.

### Lines 35–41 — `pub fn extract_filename(path: &str) -> &str`
- **What it does:** Splits `path` from the right on either `'/'` (Linux/macOS) or `'\\'` (Windows) via `rsplit`, takes the first piece (`.next()`), and falls back to `path` if empty.
- **Rust & Course Concepts:**
  - **Week 7 (String Slices & Borrowing) / Rust Book Ch. 4.3:** Takes `&str` and returns a sub-slice `&str` pointing into the **exact same bytes** — zero heap allocation!
  - **Week 11 (Conceptual Lifetimes) / Rust Book Ch. 10.3 (Lifetime Elision Rule 2):** The compiler automatically infers `fn extract_filename<'a>(path: &'a str) -> &'a str`. This guarantees the returned filename slice cannot outlive `path` (no dangling pointer possible).
  - **Week 10 (`Option`) / Rust Book Ch. 6.1:** `.next()` returns `Option<&str>`; `.unwrap_or(path)` safely handles `None` without panicking.

### Lines 43–58 — `pub fn format_metric_value(value: Option<f64>, unit: Option<&str>, text_value: Option<&str>) -> String`
- **What it does:** Single source of truth for displaying a metric:
  - `(Some(number), _)` → `"{number:.4}"` if unit is empty/None, or `"{number:.4} {unit}"` if unit is present.
  - `(None, Some(text))` → `text.to_string()`.
  - `(None, None)` → empty `String::new()`.
- **Rust & Course Concepts:**
  - **Week 10 (Pattern Matching on Tuples & `Option`) / Rust Book Ch. 6.2:** Exhaustive `match (value, text_value)` guarantees every combination is handled at compile time.
  - **Week 7 (Borrowing):** Accepts `Option<&str>` instead of `Option<String>` so callers don't have to clone strings just to format them.

### Lines 60–64 — `pub fn format_signed_delta(delta: f64) -> String`
- **What it does:** Formats a delta with an explicit `+` for `delta >= 0.0` and two decimal places (`+12.35`, `-5.60`).
- **Rust & Course Concepts:**
  - **Rust Book Ch. 3.5 (`if` as an Expression):** `let sign = if delta >= 0.0 { "+" } else { "" };` binds an immutable `&'static str`.

### Lines 66–75 — `pub fn parse_metric_value(value: &Value) -> Option<(Option<f64>, Option<String>)>`
- **What it does:** Converts a `serde_json::Value` into `(numeric_value, text_value)` for numbers, strings, and booleans (`true` → `(Some(1.0), Some("true"))`), and returns `None` for unsupported JSON types (arrays, objects, null).
- **Rust & Course Concepts:**
  - **Week 10 (`match` & `Option`) / Rust Book Ch. 6.2:** Replacing an imperative `continue` in a loop with `Option` lets this function plug directly into `.filter_map()`.
  - **Week 7 (Borrowing):** Borrows `&Value` immutably; `*flag` dereferences `&bool` (`bool` is `Copy`), and `f64::from(u8::from(*flag))` avoids lossy `as` casts.

### Lines 77–102 — `pub fn flatten_plugin_run(run: &RawPluginRun) -> Vec<PluginResultRow>`
- **What it does:** Parses `run.metrics_json` into a JSON object and transforms each supported `(metric, value)` entry into a `PluginResultRow`, attaching its `default_unit(metric)`. Malformed JSON safely yields an empty `Vec`.
- **Rust & Course Concepts:**
  - **Week 9 (Closures & Iterators: `iter`, `filter_map`, `map`, `collect`) / Rust Book Ch. 13.1 & 13.2:** Replaces the old nested `for` loop + `let mut rows = Vec::new(); rows.push(...)` with a pure declarative pipeline.
  - **Week 10 (Functional `Option`/`Result` Combinators):** `.ok()` converts `Result<Value, Error>` to `Option<Value>`; `.as_ref().and_then(Value::as_object)` chains fallible steps without nested `if let` pyramids; `.unwrap_or_default()` returns an empty `Vec` on `None`.
  - **Week 7 (Ownership & Cloning):** Because one `RawPluginRun` produces *multiple* `PluginResultRow`s, each row needs its own owned `image_id`, `file_path`, `plugin_id`, and `created_at` (`.clone()`).

### Lines 104–112 — `pub fn flatten_plugin_runs(runs: &[RawPluginRun]) -> Vec<PluginResultRow>`
- **What it does:** Flattens a slice of runs into one flat `Vec<PluginResultRow>` via `runs.iter().flat_map(flatten_plugin_run).collect()`.
- **Rust & Course Concepts:**
  - **Week 9 (Higher-Order Functions):** Passes `flatten_plugin_run` directly by name into `flat_map`.
  - **Week 11 (Iterator Adapters) / Rust Book Ch. 13.2:** `flat_map` is lazy — it avoids allocating an intermediate `Vec<Vec<PluginResultRow>>`.
  - **Week 12 (Rayon / Functional Concurrency):** As documented in lines 106–109, because `flatten_plugin_run` is pure and `RawPluginRun` is immutable (`Sync`), this is a clean seam for `rayon`'s `.par_iter()` if datasets ever grow huge; for ≤ 500 rows, sequential `.iter()` avoids thread-pool overhead.

### Lines 114–122 — `pub fn to_explorer_display_row(row: &PluginResultRow) -> (String, String, String, String)`
- **What it does:** Converts a `PluginResultRow` into a 4-tuple `(filename, plugin_id, metric, formatted_value)` for the HTML report table.
- **Rust & Course Concepts:**
  - **Week 1 (Function Composition):** Composes `extract_filename` and `format_metric_value`.

### Lines 124–147 — `pub fn build_dashboard_from_parts(...) -> ProjectDashboard`
- **What it does:** Assembles a `ProjectDashboard` from pre-fetched counts, aggregates, plugin usage, and latest comparison, converting `plot_area_m2` via `m2_to_hectares`.
- **Rust & Course Concepts:**
  - **Week 7 (Ownership & Move Semantics) / Rust Book Ch. 4.1:** `indicator_aggregates` and `plugins` are passed **by value (moved)**, so the `Vec` heap buffers move directly into `ProjectDashboard` with **zero deep copying**.

### Lines 149–275 — `#[cfg(test)] mod tests`
- **What it does:** 11 pure unit tests that run in milliseconds with **no SQLite and no filesystem** (testing conversions, clamping, Unix/Windows paths, formatting, JSON parsing, malformed JSON, flattening, and dashboard assembly).
- **Rust Book Ch. 11.1 & 11.3:** `#[cfg(test)]` ensures test code is excluded from production release builds.
