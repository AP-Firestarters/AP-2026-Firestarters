# Plan: skeleton of the Island component

Goal: give the Island component its structure (types, fields, signatures) with every
function body left as `todo!()`. No policy logic is written.

## Facts from the repo
- `islandtrait::island::Island` is the trait to implement: `new`, `moor`, `can_moor`,
  `is_moored`, `leave_berth`, `ask_clue`, `remaining_wait`, `has_more_to_offer`,
  `round_advance`, plus the optional services `repair_hull` and `ask_history`.
- The trait demands determinism: randomness only from `IslandInit::seed`, no
  nondeterministic iteration order (so `BTreeMap`/`BTreeSet`, never `HashMap`).
- Read-only methods (`can_moor`, `remaining_wait`, `has_more_to_offer`, `is_moored`) take
  `&self`, so they cannot consume the PRNG: any random choice is made in `new`/`&mut` methods.
- No RNG crate in `Cargo.toml`: a tiny seeded PRNG type is needed.
- `src/lib.rs` already declares `pub mod islands;`; `src/islands/mod.rs` is an empty file.
- `Clue::weaken(map_radius, times)` exists in the `clues` crate for weakened answers.

## Steps
1. `src/islands/mod.rs`: module doc, `mod island; mod prng;` and re-exports.
2. `src/islands/prng.rs`: `Prng` (seeded, deterministic) with `new`, `next_u64`, `below`.
3. `src/islands/island.rs`:
   - `ShipRecord`: private per-ship state (wait start, required wait, full clue received,
     weakenings given, mooring rounds).
   - `FirestartersIsland`: clue, params, PRNG, current round, berth capacity, moored ships,
     per-ship records.
   - `impl Island for FirestartersIsland` with `todo!()` bodies (all 11 methods).
   - Private helpers: `record`, `record_mut`, `wait_satisfied`, `weakened_clue`,
     `required_wait_for`.
   - Every item: doc comment with its guarantee, `# Panics` (todo!), AI/prompt declaration.
4. `cargo clippy --lib` and `cargo fmt --all`.
5. Write `result.md`. No commits (the user handles git).
