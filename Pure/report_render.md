# Code Explanation: `module_11/report_render.rs`

**Source file:** `src-tauri/src/modules/module_11/report_render.rs` (318 lines; production code lines 1–245, unit tests lines 247–318)  
**Folder classification:** **100% Pure** — every function is deterministic, uses zero `mut` variables, and performs zero I/O.

---

## Per-Function Breakdown

### `html_escape` (Lines 15–22)
- **Purity:** Function `html_escape` is **PURE** because it deterministically replaces HTML metacharacters (`&`, `<`, `>`, `"`, `'`) with entities and returns a new `String`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `value: &str` immutably; returns an owned `String`.
- **Lifetime:** `&str` borrow ends on return.
- **Concepts:** Week 1 (Pure Function, Immutability); Rust Book Ch. 4.2 & Ch. 8.2.
- **Pseudocode:**
  ```text
  FUNCTION html_escape(BORROW value) -> String:
    RETURN value
      .replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
      .replace('"', "&quot;").replace("'", "&#39;")
  ```

### `render_table_row` (Lines 25–31)
- **Purity:** Function `render_table_row` is **PURE** because it maps each cell through `html_escape` and wraps them in `<tr><td>...</td></tr>`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `cells: &[String]` immutably; returns an owned `String`.
- **Lifetime:** Slice borrow ends on return.
- **Concepts:** Week 7 (Slice Borrowing), Week 9 (`iter`, `map`, `collect`); Rust Book Ch. 4.3 & Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION render_table_row(BORROW cells) -> String:
    tds = cells.iter().map(cell => "<td>" + html_escape(cell) + "</td>").collect()
    RETURN "<tr>" + tds + "</tr>"
  ```

### `render_bar_chart` (Lines 34–61)
- **Purity:** Function `render_bar_chart` is **PURE** because it computes the maximum value with `fold` and renders an SVG string solely from `items`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `items: &[(String, f64)]` immutably; returns an owned `String`.
- **Lifetime:** Slice borrow ends on return.
- **Concepts:** Week 9 (`iter`, `map`, `fold`, `collect`), Week 1 (Immutability — `fold` replaces a `mut max` loop); Rust Book Ch. 13.2.
- **Pseudocode:**
  ```text
  FUNCTION render_bar_chart(BORROW items) -> String:
    IF items is empty -> RETURN "<p class='muted'>No indicator data.</p>"
    max_val = items.iter().map((_, v) => v).fold(0.0, max).max(EPSILON)
    rows = items.iter().map((label, v) =>
      width = clamp(round((v / max_val) * 240.0), 1.0, 240.0)
      RETURN "<div class='bar-row'>" + html_escape(label) + SVG_RECT(width) + format(v) + "</div>"
    ).collect()
    RETURN "<div class='bar-chart'>" + rows + "</div>"
  ```

### `render_aggregate_row` (Lines 64–73)
- **Purity:** Function `render_aggregate_row` is **PURE** because it converts one `IndicatorAggregate` into 6 strings and delegates to `render_table_row`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `aggregate: &IndicatorAggregate` immutably; returns an owned `String`.
- **Lifetime:** Borrow ends on return.
- **Concepts:** Week 1 (Composition), Week 10 (`Option::unwrap_or_default`).
- **Pseudocode:**
  ```text
  FUNCTION render_aggregate_row(BORROW agg) -> String:
    RETURN render_table_row([agg.indicator, agg.unit OR "", agg.plots, "{agg.min:.2}", "{agg.mean:.2}", "{agg.max:.2}"])
  ```

### `render_plugin_usage_row` (Lines 76–85)
- **Purity:** Function `render_plugin_usage_row` is **PURE** because it formats one `PluginUsage` into 3 escaped cells.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `plugin: &PluginUsage` immutably; returns an owned `String`.
- **Lifetime:** Borrow ends on return.
- **Concepts:** Week 10 (`Option::unwrap_or_else` — lazy fallback `"—"` only allocates on `None`).
- **Pseudocode:**
  ```text
  FUNCTION render_plugin_usage_row(BORROW plugin) -> String:
    RETURN render_table_row([plugin.plugin_id, plugin.images, plugin.last_run_at OR "—"])
  ```

### `render_plot_indicator_row` (Lines 88–96)
- **Purity:** Function `render_plot_indicator_row` is **PURE** because it formats one `PlotIndicatorRow` (calling pure `row.display()`) into 5 escaped cells.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &PlotIndicatorRow` immutably; returns an owned `String`.
- **Lifetime:** Borrow ends on return.
- **Concepts:** Week 1 (Pure Composition).
- **Pseudocode:**
  ```text
  FUNCTION render_plot_indicator_row(BORROW row) -> String:
    RETURN render_table_row([row.plot, row.plugin, row.indicator, row.display(), row.created_at])
  ```

### `render_comparison_row` (Lines 99–111)
- **Purity:** Function `render_comparison_row` is **PURE** because it formats one `ComparisonRecord` using pure `format_signed_delta` and `render_table_row`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `comparison: &ComparisonRecord` immutably; returns an owned `String`.
- **Lifetime:** Borrow ends on return.
- **Concepts:** Week 1 (Pure Composition).
- **Pseudocode:**
  ```text
  FUNCTION render_comparison_row(BORROW cmp) -> String:
    RETURN render_table_row([
      "{cmp.before_date} → {cmp.after_date}",
      "{cmp.interval_days} d",
      "{cmp.before_value:.2} → {cmp.after_value:.2}",
      format_signed_delta(cmp.delta),
      cmp.magnitude_level,
      cmp.metric
    ])
  ```

### `render_explorer_row` (Lines 114–117)
- **Purity:** Function `render_explorer_row` is **PURE** because it destructures one 4-tuple and delegates to `render_table_row`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `row: &(String, String, String, String)` immutably; returns an owned `String`.
- **Lifetime:** Borrow ends on return.
- **Concepts:** Week 7 (Tuple Destructuring & Borrowing).
- **Pseudocode:**
  ```text
  FUNCTION render_explorer_row(BORROW (image, plugin, metric, value)) -> String:
    RETURN render_table_row([image, plugin, metric, value])
  ```

### `latest_comparison_summary` (Lines 121–133)
- **Purity:** Function `latest_comparison_summary` is **PURE** because it maps `Option<&ComparisonRecord>` to an escaped summary string or `"no comparison yet"`.
- **Side Effects:** None.
- **Ownership & Borrowing:** Takes `Option<&ComparisonRecord>` (borrowed reference inside `Option`); returns an owned `String`.
- **Lifetime:** Inner `&ComparisonRecord` borrow ends on return.
- **Concepts:** Week 10 (`Option::map`, `Option::unwrap_or_else`); Rust Book Ch. 6.1.
- **Pseudocode:**
  ```text
  FUNCTION latest_comparison_summary(BORROW maybe_cmp) -> String:
    IF maybe_cmp is Some(cmp):
      RETURN "{escape(cmp.before_date)} → {escape(cmp.after_date)} ({format_signed_delta(cmp.delta)} pp, {escape(cmp.magnitude_level)})"
    ELSE:
      RETURN "no comparison yet"
  ```

### `render_rows` (Lines 136–138)
- **Purity:** Function `render_rows` is **PURE** whenever the passed `render` function is pure (which all 5 row renderers here are).
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `items: &[T]` immutably; passes `&T` to `render`; returns an owned `String`.
- **Lifetime:** Slice borrow `&[T]` ends on return.
- **Concepts:** Week 9 (Higher-Order Functions, `Fn` trait), Week 11 (Generics `<T>` & `impl Fn(&T) -> String`); Rust Book Ch. 10.1, Ch. 10.2, Ch. 13.1.
- **Pseudocode:**
  ```text
  FUNCTION render_rows<T>(BORROW items: List<T>, render_fn: (BORROW T) -> String) -> String:
    RETURN items.iter().map(render_fn).collect_into_string()
  ```

### `render_report_html` (Lines 141–217)
- **Purity:** Function `render_report_html` is **PURE** because every input (including `generated_at: &str`) is passed in explicitly; it only composes pure renderers into an HTML string.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows all 6 parameters immutably (`&str`, `&ProjectDashboard`, slices); returns one owned `String`.
- **Lifetime:** All borrows end on return.
- **Concepts:** Week 1 (Pure Function, Composition), Week 7 (Borrowing), Week 9 (`render_rows`).
- **Pseudocode:**
  ```text
  FUNCTION render_report_html(BORROW project_name, BORROW dashboard, BORROW comparisons, BORROW indicators, BORROW result_rows, BORROW generated_at) -> String:
    chart_items = dashboard.indicator_aggregates.map(a => (a.indicator, a.mean))
    RETURN HTML_TEMPLATE(
      title = html_escape(project_name),
      chart = render_bar_chart(chart_items),
      tables = render_rows(...) for all 5 tables,
      latest = latest_comparison_summary(dashboard.latest_comparison)
    )
  ```

### `report_payload` (Lines 221–245)
- **Purity:** Function `report_payload` is **PURE** because it builds a JSON `Value` solely from its borrowed arguments.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows all 4 arguments immutably; returns an owned `serde_json::Value`.
- **Lifetime:** All borrows end on return.
- **Concepts:** Week 9 (`iter`, `map`, `collect`), Week 1 (Pure Function).
- **Pseudocode:**
  ```text
  FUNCTION report_payload(BORROW project_name, BORROW dashboard, BORROW comparisons, BORROW plot_indicators) -> JsonValue:
    RETURN {
      project: project_name,
      dashboard: dashboard,
      comparisons: comparisons,
      plot_indicators: plot_indicators.iter().map(row => row fields + display: row.display()).collect()
    }
  ```


---

## Added Pure Functions (Inline SVG Plot Map & Indonesian Report)

### `extract_polygon_rings`
- **Purity:** Function `extract_polygon_rings` is **PURE** because it parses GeoJSON `Polygon` / `MultiPolygon` exterior rings from a borrowed `serde_json::Value` into `Vec<Ring>` (`type Ring = Vec<(f64, f64)>`) with zero I/O.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `geometry: &Value`; returns owned `Vec<Ring>`.
- **Concepts:** Week 9 (`filter_map`, `filter`, `flatten`, `collect`), Week 10 (`match` on GeoJSON `"type"`).

### `render_plots_map_svg`
- **Purity:** Function `render_plots_map_svg` is **PURE** because it computes the bounding box with `fold`, projects `(lon, lat)` coordinates into a normalized `640x240` SVG viewport, and renders escaped `<polygon>` + `<text>` labels without external tiles or JS.
- **Side Effects:** None.
- **Ownership & Borrowing:** Borrows `plots: &[PlotRecord]`; returns an owned SVG `String` (or Indonesian empty-state `<p>` when no valid rings exist).
- **Concepts:** Week 9 (Closures `project`, `fold` for bounding box, `enumerate`, `map`, `collect`), Week 1 (Pure rendering).
- **Pseudocode:**
  ```text
  FUNCTION render_plots_map_svg(BORROW plots: &[PlotRecord]) -> String:
    EXTRACT valid polygon rings for each plot
    IF empty: RETURN "<p>Belum ada batas plot untuk dipetakan.</p>"
    COMPUTE (min_lon, max_lon, min_lat, max_lat) via fold()
    DEFINE pure closure project(lon, lat) -> (svg_x, svg_y)
    MAP each plot to SVG <polygon> + centroid <text> with html_escape(plot.name)
    RETURN "<svg viewBox='0 0 640 240'>...</svg>"
  ```

### `render_report_html` (Updated)
- Now accepts `plots: &[PlotRecord]` alongside `dashboard`, `comparisons`, `plot_indicators`, `result_rows`, and `generated_at`.
- Renders the full report in **Indonesian** (`lang="id"`, zero em dashes) with an inline **Peta batas plot** SVG section before **Agregat indikator**.
