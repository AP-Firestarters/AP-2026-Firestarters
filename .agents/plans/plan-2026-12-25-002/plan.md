# Plan: drop the Island's own PRNG

The random generator is implemented elsewhere; the Island only receives the seed through
`Island::new(init: IslandInit)` (`init.seed`), whose signature is fixed by the shared trait.

1. Delete `src/islands/prng.rs` and its `mod prng;` in `src/islands/mod.rs`.
2. In `src/islands/island.rs`: replace the `rng: Prng` field with `seed: Seed`, drop the
   `use super::prng::Prng;`, import `Seed`, update docs that mention the PRNG.
3. `cargo clippy --lib`, `rustfmt --check`; write `result.md`.
