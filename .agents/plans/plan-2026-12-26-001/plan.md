# Plan: link IslandId to Islands before they exist

Goal: the Chart chooses each `IslandId` at placement time (Main 2.3 step 3) and reuses the same
id as key when it builds the Islands (after clues), without needing an Island instance early.

## Facts
- `IslandInit` (clue, seed, params) carries no id: the id is only a key in the Chart's maps.
- `shape()` and `Island::new` are associated functions (no `self`): usable as `fn` pointers.
- `Island` is dyn-compatible (`new` has `where Self: Sized`), but not `Debug`; the Chart derives `Debug`.
- `IslandId(u8)`, `Params::island_count: u8`, `Seed = u64`, `Cell { q, r }` axial coordinates.
- `island02..04.rs` are still empty: only `Island01` can be registered for now.

## Decisions (asked to the user)
- Drop the generic `I`: store `Box<dyn ChartIsland>` so all teammates' Islands can coexist.
- `cells_at(anchor) -> Vec<Cell>` returns the Island's cells with the shape anchored at `anchor`
  (user's design); it lives on the island kind, since no instance exists at placement.

## Steps
1. `src/islands/mod.rs`: `pub(crate) mod island01;` so the Chart can name `Island01`.
2. `src/chart/chart.rs`:
   - `ChartIsland: Island + Debug` (blanket impl) for the boxed Islands.
   - `IslandKind { shape, build }` + `cells_at`; `ISLAND_KINDS` registry (`Island01` only).
   - `FirestartersChart` without `I`; `islands: BTreeMap<IslandId, Box<dyn ChartIsland>>`.
   - `place_island(candidates, &IslandKind, rng) -> Result<BTreeSet<Cell>, GenError>`: body stays
     `todo!()`, the user's in-progress line kept as a comment.
   - `place_islands`: assigns `IslandId(0..island_count)`, cycling through `ISLAND_KINDS`,
     returns cells and kind per id.
   - `build_islands`: builds each Island under the same id, with its Clue and a derived seed.
3. `cargo build --lib`, `rustfmt --check` on touched files; `result.md`. No git operations.
