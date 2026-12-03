# Code Explanation: `module_11/repository.rs`

**Source file:** `src-tauri/src/modules/module_11/repository.rs` (286 lines; logic lines 1–252, tests lines 254–286)  
**Purity:** **Mixed (Impure DB Boundary + 1 Pure Helper + 4 Boundary Row Mappers)**
- `non_negative_count`: **100% Pure**
- `FromRow::from_row` implementations: **Boundary-pure** (no side effects, deterministic for a given `Row`, but takes `&Row<'_>` tied to an active SQLite query)
- `DashboardRepository<'conn>` methods: **Impure (read-only SQLite I/O)**

---

## Why This File Exists (Zero-Dependency ORM Pattern)

`Cargo.toml` does not install `diesel`, `sea-orm`, or `sqlx` — only `rusqlite`. Instead of repeating raw `conn.prepare(...).query_map(..., |row| Ok((row.get::<_, String>(0)?, ...)))` across `dashboard.rs`, `exports.rs`, and `report.rs`, this module acts as a lightweight **ORM-style Repository Layer**:
1. Every SQL string lives in one place as a named `const`.
2. Every entity has one `FromRow` mapper.
3. One generic `query_all<T: FromRow, P: Params>` executes any list query.
4. Queries that already exist in Modules 9 and 10 are delegated instead of duplicated.

---

## Line-by-Line Walkthrough

### Lines 25–31 — `pub trait FromRow: Sized`
- **What it does:** Defines the row-to-struct mapping contract (`fn from_row(row: &Row<'_>) -> rusqlite::Result<Self>`).
- **Rust & Course Concepts:**
  - **Week 11 (Traits) / Rust Book Ch. 10.2:** Shared interface implemented by multiple structs.
  - **Rust Book Ch. 19.4 / Ch. 10.2 (`Sized` supertrait):** Returning `Result<Self>` requires `Self` to have a known compile-time size on the stack (`Sized`).
  - **Week 11 (Lifetimes) / Rust Book Ch. 10.3:** `Row<'_>` uses an anonymous lifetime bound to the active SQLite statement cursor; the mapper extracts owned values (`String`, `f64`, `Option<_>`) so the returned `Self` outlives the query.

### Lines 33–37 — `pub fn non_negative_count(value: i64) -> usize` (Pure)
- **What it does:** Clamps a signed SQLite `i64` count to `>= 0` and safely converts it to `usize` via `usize::try_from(...)` (replaces 4 repeated `.max(0) as usize` casts).
- **Rust & Course Concepts:**
  - **Week 1 (Pure Function)** & **Week 7 (Data Types / Rust Book Ch. 3.2):** Avoids unchecked `as` casts; `try_from` returns `Result<usize, TryFromIntError>` and `.unwrap_or(usize::MAX)` guarantees no panic even on 32-bit platforms.

### Lines 39–86 — `impl FromRow` for `IndicatorAggregate`, `PluginUsage`, `RawPluginRun`, `PlotIndicatorRow`
- **What it does:** Maps SQLite columns by index (`row.get(0)?`, `row.get(1)?`, ...) directly into named struct fields. Because each field already has a declared type on the struct, Rust infers the type for `row.get(i)` automatically — eliminating all `row.get::<_, String>(0)?` turbofish noise!
- **Rust & Course Concepts:**
  - **Week 11 (Traits & Type Inference)** & **Week 10 (`?` operator on `Result` / Rust Book Ch. 9.2):** Each `?` propagates any column-type mismatch error immediately.

### Lines 88–133 — SQL Query Constants
- **What it does:** Declares all 9 SQL `SELECT` statements as `&'static str` constants, including `PLOT_INDICATOR_ROWS_SQL` (previously copy-pasted identically in both `exports.rs` and `report.rs`).

### Lines 135–146 — `pub struct DashboardRepository<'conn>` & `new`
- **What it does:** Wraps a borrowed `&'conn Connection` without taking ownership of it (the `AppState` mutex guard still owns the `Connection`).
- **Rust & Course Concepts:**
  - **Week 7 (Borrowing) / Rust Book Ch. 4.2:** Holds an immutable reference `&Connection`.
  - **Week 11 (Conceptual Lifetimes) / Rust Book Ch. 10.3 (Lifetime Annotations in Struct Definitions):** `<'conn>` tells the compiler: *"a `DashboardRepository` cannot outlive the `Connection` it borrows from."*

### Lines 148–161 — `pub fn query_all<T: FromRow, P: Params>(&self, sql: &str, params: P) -> Result<Vec<T>, Module11Error>`
- **What it does:** Generic query executor: prepares `sql`, runs `query_map(params, T::from_row)`, and collects all rows into `Result<Vec<T>, _>` (stopping at the first error).
- **Rust & Course Concepts:**
  - **Week 11 (Generics & Trait Bounds) / Rust Book Ch. 10.1 & 10.2:** Works for *any* entity `T` implementing `FromRow` and *any* parameter tuple `P` implementing `rusqlite::Params`.
  - **Week 9 (Higher-Order Functions & `collect`) / Rust Book Ch. 13.2:** Passes `T::from_row` directly as a function pointer into `query_map`.
  - **Week 10 (`collect::<Result<Vec<T>, _>>()`):** Turns an iterator of `Result<T, E>` into a single `Result<Vec<T>, E>` (short-circuiting on the first `Err`).
  - **Note on `let mut statement` (line 156):** Required because `rusqlite::Statement::query_map` takes `&mut self`; the mutation is strictly local to this call.

### Lines 163–195 — Scalar Queries (`query_count`, `count_*`, `plot_totals`)
- **What it does:** Runs single-row `COUNT(*)` and `(COUNT(*), COALESCE(SUM(area_m2), 0))` queries, normalizing every count through `non_negative_count`.

### Lines 197–224 — Entity List Queries (`list_indicator_aggregates`, `list_plugin_usage`, `list_raw_plugin_runs`, `list_plot_indicator_rows`)
- **What it does:** One-liner typed wrappers around `self.query_all(...)`. `list_raw_plugin_runs` calls the pure `clamp_result_limit(limit)` before converting to `i64`.

### Lines 226–251 — Cross-Module Delegation (`list_plots`, `project_name`, `list_comparisons`)
- **What it does:**
  - `list_plots`: delegates to `module_09::plots::list_plots(self.conn, Some(project_id))?` (eliminating `exports.rs`'s duplicate `SELECT ... FROM plot`).
  - `project_name`: delegates to `module_09::plots::project_name(self.conn, Some(project_id))`, using `.ok().flatten().unwrap_or_else(|| project_id.to_string())` to fall back to the ID on missing/unreadable projects.
  - `list_comparisons`: delegates to `module_10::comparisons::list_comparisons(...)`.
- **Rust & Course Concepts:**
  - **Week 10 (`Result::ok`, `Option::flatten`, `Option::unwrap_or_else`):** Converts `Result<Option<String>, PlotError>` → `Option<Option<String>>` → `Option<String>` → `String` cleanly in one expression!

### Lines 254–286 — `#[cfg(test)] mod tests`
- **What it does:** Tests `non_negative_count` (pure), `project_name` fallback on an empty in-memory DB, and `query_all` with `FromRow` on `PluginUsage`.
