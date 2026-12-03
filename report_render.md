# Code Explanation: `module_11/report_render.rs`

**Source file:** `src-tauri/src/modules/module_11/report_render.rs` (318 lines; logic lines 1–245, unit tests lines 247–318)  
**Purity:** **100% Pure** — turns already-loaded domain structs into HTML/SVG strings or JSON values with zero `mut` variables and zero I/O.

---

## Line-by-Line Walkthrough

### Lines 14–22 — `pub fn html_escape(value: &str) -> String`
- **What it does:** Escapes HTML metacharacters (`&`, `<`, `>`, `"`, `'`) to prevent HTML injection/XSS in the generated report.
- **Rust & Course Concepts:**
  - **Week 1 (Immutability & Pure Function):** Each `.replace(...)` returns a new `String` without mutating `value`. `&` is replaced first so later entities (`&lt;`) are not double-escaped.

### Lines 24–31 — `pub fn render_table_row(cells: &[String]) -> String`
- **What it does:** Escapes every cell in `cells`, wraps each in `<td>...</td>`, and wraps the row in `<tr>...</tr>`. Eliminates 5 duplicated `<tr><td>...</td></tr>` loops.
- **Rust & Course Concepts:**
  - **Week 7 (Slice Borrowing `&[String]`) / Rust Book Ch. 4.3:** Borrows a slice of strings (works for `&Vec<String>` and fixed arrays `&[...]`).
  - **Week 9 (`iter`, `map`, `collect`) / Rust Book Ch. 13.2:** `.collect()` builds the concatenated `String` directly from the iterator without a `mut` accumulator.

### Lines 33–61 — `pub fn render_bar_chart(items: &[(String, f64)]) -> String`
- **What it does:** Renders inline SVG horizontal bars for indicator aggregates. If `items` is empty, returns a muted fallback paragraph. Otherwise computes `max` across all values (clamped to `f64::EPSILON` to avoid division by zero) and scales each bar width into `1.0..=240.0` px.
- **Rust & Course Concepts:**
  - **Week 9 (`map`, `fold`, `collect`) / Rust Book Ch. 13.2:**
    `items.iter().map(|(_, value)| *value).fold(0.0_f64, f64::max)` finds the maximum value **immutably** using `fold` instead of a `let mut max = 0.0; for ...` loop!
  - **Week 10 (Pattern Destructuring in Closures):** `|(_, value)|` ignores the label tuple element cleanly.

### Lines 63–117 — Typed Row Renderers
- `render_aggregate_row(&IndicatorAggregate)` (lines 64–73)
- `render_plugin_usage_row(&PluginUsage)` (lines 76–85)
- `render_plot_indicator_row(&PlotIndicatorRow)` (lines 88–96)
- `render_comparison_row(&ComparisonRecord)` (lines 99–111)
- `render_explorer_row(&(String, String, String, String))` (lines 114–117)
- **What they do:** Each converts one domain struct into a slice of cell strings and delegates to `render_table_row`, guaranteeing consistent HTML escaping across all 5 report tables.
- **Rust & Course Concepts:**
  - **Week 1 (Modularity & Function Composition):** Each row renderer is a tiny, focused pure function.
  - **Week 10 (`Option` handling):** `unwrap_or_default()` and `unwrap_or_else(|| "—".to_string())` handle missing units and timestamps lazily (the closure in `unwrap_or_else` only allocates `"—"` when `None`!).

### Lines 119–133 — `pub fn latest_comparison_summary(comparison: Option<&ComparisonRecord>) -> String`
- **What it does:** Formats the one-line summary for the top summary card, or `"no comparison yet"` when `None`.
- **Rust & Course Concepts:**
  - **Week 10 (`Option::map` + `Option::unwrap_or_else`) / Rust Book Ch. 6.1:** Pure functional branching without `if comparison.is_some()`.

### Lines 135–138 — `fn render_rows<T>(items: &[T], render: impl Fn(&T) -> String) -> String`
- **What it does:** Generic higher-order helper that renders any slice `&[T]` using any row-rendering function `render` and joins the HTML rows into one `String`.
- **Rust & Course Concepts:**
  - **Week 9 (Higher-Order Functions & `Fn` Trait) / Rust Book Ch. 13.1:** Accepts a function/closure parameter via `impl Fn(&T) -> String`.
  - **Week 11 (Generics & Trait Bounds) / Rust Book Ch. 10.1 & 10.2:** Works for all 5 row types (`IndicatorAggregate`, `PlotIndicatorRow`, `PluginUsage`, `ComparisonRecord`, and explorer tuples) without writing the `.iter().map(...).collect()` boilerplate 5 times!

### Lines 140–217 — `pub fn render_report_html(...) -> String`
- **What it does:** Composes the bar chart, summary cards, and all 5 tables into a self-contained printable HTML5 document with inline CSS and zero external assets or JavaScript.
- **Rust & Course Concepts:**
  - **Week 1 (Pure Function):** Takes `generated_at: &str` as an explicit input so the HTML is 100% deterministic.
  - **Week 7 (Borrowing):** Every input is borrowed (`&str`, `&ProjectDashboard`, `&[...]`), never taking ownership.

### Lines 219–245 — `pub fn report_payload(...) -> Value`
- **What it does:** Produces a JSON mirror of the report data for automated pipelines, using `.iter().map(...).collect::<Vec<_>>()` on `plot_indicators`.
- **Rust & Course Concepts:**
  - **Week 9 (`iter`, `map`, `collect`)** & **Week 1 (Pure Function)**.

### Lines 247–318 — `#[cfg(test)] mod tests`
- **What it does:** 5 pure unit tests checking HTML escaping, table-row cell escaping, SVG bar chart rendering, signed comparison deltas, and missing-comparison summary fallback.
