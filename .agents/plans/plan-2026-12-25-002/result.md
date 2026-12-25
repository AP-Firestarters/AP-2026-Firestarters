# Result

## Changes
- Deleted `src/islands/prng.rs` and `mod prng;` from `src/islands/mod.rs`.
- `src/islands/island.rs`: field `rng: Prng` replaced by `seed: Seed` (taken from `IslandInit::seed`
  in `new`); `Seed` imported; docs no longer mention an Island-owned PRNG.

## Validation
- `cargo clippy --lib`: 0 errors. `rustfmt --check` on the island files passes.
- No commit made (the user handles git).

## Questions and answers
- User: "actually the seed will be implemented elsewhere and will be passed to the constructor of the island"
  → Interpreted as: the generator lives elsewhere; the Island keeps only the seed it receives
  in `Island::new` through `IslandInit` (the trait fixes that signature).
