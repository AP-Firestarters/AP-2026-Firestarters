# Plan: fix the format check on chart.rs

Goal: `cargo fmt --all -- --check` reports no diff in `src/chart/chart.rs`.

## Steps
1. Run `rustfmt --edition 2024 src/chart/chart.rs` (uses the repo's `rustfmt.toml`, `max_width = 120`).
   Only this file: `chart.rs` declares no submodules, so no other file is touched.
2. Check: `rustfmt --edition 2024 --check src/chart/chart.rs` is clean, `cargo build --lib` and
   `cargo clippy --lib` still pass, and `git diff` shows only whitespace/layout changes.
3. Write `result.md`. No git operations (the user handles git).
