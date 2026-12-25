# Plan: skeleton of the Chart component

Goal: give `src/chart/chart.rs` its structure (types, fields, signatures) implementing the
shared `conformance::Chart` trait, with every function body left as `todo!()`.

## Facts from the repo
- `conformance::Chart` (shared crate) is the trait: `generate`, `validate`, `apply`,
  `advance_round`, `view_for`, `spectator_view`, `outcome`, `params`, `map`, `weather_seed`,
  `round`, `is_sunken`, `learn`; associated type `ValidatedAction: Debug`
  (`ChartMap`/`concrete_map` only behind the off-by-default `concrete_map` feature).
- `generate` follows **Main 2.3** steps (errors in `GenError`): params check, islands, cliffs,
  rocks, water connectivity, treasure, clues, solvability.
- The Chart owns the Islands (`islandtrait::island::Island`) and builds them with `IslandInit`.
- Views need a `KeyedSource<Key = ShipId, Value = Option<T>>` container.
- Determinism: randomness only from the seed, ordered collections only.
- `conformance` is a dev-dependency only; `src/chart/` has no `mod.rs`; `lib.rs` lacks `mod chart`.

## Decisions (asked to the user)
- Move `conformance` to `[dependencies]`.
- `FirestartersChart<I: Island>` is generic over the Island type.

## Steps
1. Cargo.toml: move `conformance` to `[dependencies]`.
2. `src/chart/mod.rs` + `pub mod chart;` in `src/lib.rs`.
3. `src/chart/chart.rs`: `ShipTable<T>` (KeyedSource), `ShipState`, `ValidatedAction`,
   `FirestartersChart<I>`, private generation/resolution helpers, `impl Chart` — all `todo!()`.
4. `cargo clippy --lib`, `rustfmt --check` on new files; `result.md`. No git operations.
