# Code Explanation: `module_11/io.rs`

**Source file:** `src-tauri/src/modules/module_11/io.rs` (63 lines; production code lines 1–44, tests lines 46–63)  
**Folder classification:** **100% Impure** — isolates system clock reads and filesystem writes at the outer edge of Module 11.

---

## Per-Function Breakdown

### `now_iso_utc` (Lines 17–19)
- **Purity:** Function `now_iso_utc` is **IMPURE** because it reads the operating system's wall clock (`Utc::now()`): calling it twice with identical inputs (no arguments) returns two different strings, violating referential transparency.
- **Side Effects:** Reads external system clock state.
- **Ownership & Borrowing:** Takes no parameters; allocates and returns an owned `String` (e.g. `"2026-12-03T10:30:00.123Z"`).
- **Lifetime:** N/A (returns owned `String`).
- **Concepts:** Week 1 (Pure vs Impure — why time is impure).
- **Pseudocode:**
  ```text
  FUNCTION now_iso_utc() -> String:   // IMPURE (system clock)
    RETURN format_rfc3339_millis(SYSTEM_CLOCK_UTC_NOW())
  ```

### `now_file_stamp` (Lines 22–24)
- **Purity:** Function `now_file_stamp` is **IMPURE** because it reads the external system clock (`Utc::now()`), returning a different timestamp every second.
- **Side Effects:** Reads external system clock state.
- **Ownership & Borrowing:** Takes no parameters; returns an owned `String` (`YYYYMMDD-HHMMSS`).
- **Lifetime:** N/A (returns owned `String`).
- **Concepts:** Week 1 (Pure vs Impure).
- **Pseudocode:**
  ```text
  FUNCTION now_file_stamp() -> String:   // IMPURE (system clock)
    RETURN format_YYYYMMDD_HHMMSS(SYSTEM_CLOCK_UTC_NOW())
  ```

### `write_timestamped_file` (Lines 28–44)
- **Purity:** Function `write_timestamped_file` is **IMPURE** because it creates directories on disk, reads the system clock (`now_file_stamp()`), and writes a file to the filesystem — all external side effects that can fail with I/O errors.
- **Side Effects:**
  1. Mutates the filesystem (`fs::create_dir_all(dir)`).
  2. Reads the system clock (`now_file_stamp()`).
  3. Creates/overwrites a file on disk (`fs::write(&path, content)`).
- **Ownership & Borrowing:** Borrows `dir: &Path`, `stem: &str`, `extension: &str`, `content: &str` immutably (zero cloning of inputs); returns an owned `Result<PathBuf, Module11Error>`.
- **Lifetime:** All 4 borrowed slices end on return; returned `PathBuf` is owned on the heap.
- **Concepts:** Week 7 (`&Path` vs `PathBuf` borrowing), Week 10 (`Result`, `map_err`, `?`, `Module11Error::Io`); Rust Book Ch. 4.2 & Ch. 9.2.
- **Pseudocode:**
  ```text
  FUNCTION write_timestamped_file(BORROW dir, BORROW stem, BORROW ext, BORROW content) -> Result<PathBuf, Module11Error>:
    // IMPURE: filesystem + clock
    create_dir_all(dir)      OR RETURN Err(Io("cannot create export dir"))
    filename = build_export_filename(stem, now_file_stamp(), ext)
    path = dir.join(filename)
    write_file(path, content) OR RETURN Err(Io("cannot write export file"))
    RETURN Ok(path)
  ```


---

## Added Impure File Writer (Custom Save-As Path)

### `write_text_file`
- **Purity:** **IMPURE (Filesystem I/O)** — creates parent directories if needed (`fs::create_dir_all`) and writes UTF-8 text to an arbitrary user-chosen `path: &Path`, returning `Result<PathBuf, Module11Error>`.
- **Side Effects:** Creates directories and writes a file on disk.
- **Ownership & Borrowing:** Borrows `path: &Path` and `content: &str`; returns owned `PathBuf` on success.
- **Reuse:** `write_timestamped_file` now delegates directly to `write_text_file`, keeping all file-write error handling in one place.
