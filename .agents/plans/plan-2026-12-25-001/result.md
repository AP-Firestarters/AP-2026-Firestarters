# Result

## Changes
- `src/islands/mod.rs` (was empty): module doc, `mod island; mod prng;`, re-export of `FirestartersIsland`.
- `src/islands/island.rs` (new):
  - `ShipRecord`: private per-ship memory (wait start, required wait, weakened clues given,
    full clue received, ascending mooring rounds).
  - `FirestartersIsland`: clue, params, PRNG, current round, berth capacity, moored ships
    (`BTreeSet`), per-ship records (`BTreeMap`). Ordered collections keep iteration deterministic.
  - `impl islandtrait::island::Island`: all 11 methods (including the optional `repair_hull`
    and `ask_history`) with `todo!()` bodies.
  - Private helpers: `record`, `record_mut`, `required_wait_for`, `wait_satisfied`, `weakened_clue`.
- `src/islands/prng.rs` (new): `Prng` (`SplitMix64`, seeded from `IslandInit::seed`) with
  `new`, `next_u64`, `below`; needed because no RNG crate is in `Cargo.toml`.
- Every item has a doc comment with its guarantee, a `# Panics` section (todo!) and the
  AI declaration with the prompt.

## Validation
- `cargo clippy --lib` and `cargo clippy --bin main`: 0 errors (pedantic is denied, so it passes);
  warnings are only unused variables/fields/helpers, expected with `todo!()` bodies.
- `rustfmt --check` passes on the island files. `cargo fmt --all --check` still reports a diff
  in `src/ship/mod.rs` (untouched by this task).
- No commit made (the user handles git).

## Questions and answers
- None asked during this task.

## Notes
- `src/islands/mod.rs` was created (empty) by another git user (Bianca); it held no code.
- The previous plan treated `src/lib.rs`/`src/main.rs` as other users' code; git shows they
  were committed by the current user (same email).
