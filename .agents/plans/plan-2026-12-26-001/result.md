# Result

## Changes
- `src/islands/mod.rs`: `mod island01;` -> `pub(crate) mod island01;` so the Chart can name `Island01`.
- `src/chart/chart.rs`:
  - New `pub trait ChartIsland: Island + Debug` with a blanket impl, for `Box<dyn ChartIsland>`.
  - New `IslandKind { shape, build }` (function pointers: footprint + constructor), with a
    manual `Debug` and `cells_at(anchor) -> Vec<Cell>` (the user's design: the shape's offsets
    added to the anchor chosen by the Chart).
  - New `ISLAND_KINDS` registry; only `Island01` for now (`island02..04.rs` are empty).
  - `FirestartersChart` is no longer generic: `islands: BTreeMap<IslandId, Box<dyn ChartIsland>>`;
    `impl FirestartersChart` / `impl Chart for FirestartersChart` updated.
  - `place_islands(params, candidates, rng)` (implemented): gives `IslandId(i)` to the `i`-th
    Island, kind `ISLAND_KINDS[i % len]`, returns cells by id and kinds by id.
  - `place_island(candidates, &IslandKind, rng) -> Result<BTreeSet<Cell>, GenError>`: now takes a
    kind instead of an instance and returns one Island's cells; body `todo!()`, the user's
    in-progress line kept as a comment.
  - `build_islands(seed, params, kinds, clues)` (implemented): builds each Island under the same id
    with its Clue and `island_seed(seed, id)`.
  - `island_seed` (implemented): `SplitMix64`-style mix of the game seed and the id.
  - Imports: `IslandInit`, `crate::islands::island01::Island01`.
- Not changed: `Island01::id()` (now unused; the Chart assigns ids), `generate` (still `todo!()`:
  it should call `place_islands`, write `Terrain::Island(id)` for the cells, then `build_islands`).

## Validation
- `cargo build --lib`: compiles (only unused-variable/dead-code warnings from `todo!()` bodies).
- `cargo clippy --lib`: no error in the chart; the two pre-existing `default_trait_access`
  errors in `src/islands/island01.rs` (`Default::default()` in `Island01::new`) remain, not touched.
- `rustfmt --check src/chart/chart.rs`: passes (formatted; only lines added in this task changed).
  `src/islands/*` still have pre-existing format diffs, not touched.
- No git operations (user handles git).

## Questions and answers
- Q: switch the generic `FirestartersChart<I>` to `Box<dyn ...>` so all teammates' Islands can
  coexist, or keep generic `I`? A: Switch to `Box<dyn>`.
- Q: what to do with the in-progress `place_island` body that calls a missing `cells_at`?
  A: "i was thinking cells_at(anchor:Cell)->Vec<Cell> takes the anchor cell chosen by chart at
  random and return all cells of the island placed with the shape of the island" -> implemented
  as `IslandKind::cells_at`; the original line is kept as a comment.
