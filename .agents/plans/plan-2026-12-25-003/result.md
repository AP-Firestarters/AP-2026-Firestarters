# Result

## Changes
- `Cargo.toml`: `conformance` moved from `[dev-dependencies]` to `[dependencies]` (the
  `Chart` trait lives there); the now-empty `[dev-dependencies]` section was removed.
- `src/lib.rs`: added `pub mod chart;`.
- `src/chart/mod.rs` (new): module doc, `mod chart;` (with `allow(clippy::module_inception)`),
  re-exports `FirestartersChart` and `ValidatedAction`.
- `src/chart/chart.rs` (was empty), all bodies `todo!()`:
  - `SHIP_COUNT` constant.
  - `ShipTable<T>`: per-Ship array implementing `views::KeyedSource` (backs `ShipInfo<T>`).
  - `ShipState`: position, hull, berth, ally, clues, full-clue count, sunk round.
  - `ValidatedAction`: private fields, so only `validate` can build one.
  - `FirestartersChart<I: Island>`: seed, weather seed, params, `DefaultMap`, treasure, round,
    islands and their cells, ships, alliance proposals, pending reports, history, outcome.
  - Private helpers: generation steps of Main 2.3 (`check_params`, `place_islands`,
    `place_cliffs`, `place_rocks`, `check_water_connected`, `place_treasure`, `generate_clues`,
    `check_solvable`, `build_islands`), lookups (`ship`, `ship_mut`, `can_see`,
    `island_next_to`), resolution (`apply_move`, `apply_moor`, `apply_ask_clue`,
    `apply_bombard`, `apply_alliance`, `apply_declare`, `sink`), and `ranking`, `status_of`.
  - `impl conformance::Chart` with all 13 methods.

## Validation
- `cargo clippy --lib`: no error in the chart; only unused-variable/field warnings expected
  with `todo!()` bodies. The build still fails on two pre-existing `clippy::default_trait_access`
  errors in `src/islands/island01.rs` (`Default::default()` in `Island01::new`), not touched here.
- `rustfmt --check` passes on `src/chart/*` and `src/lib.rs`; `src/islands/*` still has format diffs (not touched).
- No git operations.

## Questions and answers
- Q: conformance is a dev-dependency, so normal code cannot implement `Chart`. Move it to
  `[dependencies]` or mirror the API with a test-only impl? A: Move to `[dependencies]`.
- Q: hold Islands as a generic `I: Island` or the concrete `Island01`? A: Generic over Island.
