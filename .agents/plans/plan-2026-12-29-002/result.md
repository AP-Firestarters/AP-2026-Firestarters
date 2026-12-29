# Result

## Changes (`src/chart/chart.rs`, `try_generate` only)
- The step comments use `//` instead of `///`. Doc comments attach only to items,
  so on statements they cause the `unused_doc_comments` warning.
- Grammar, capitalisation and punctuation fixed. Code names are in backticks
  (`'rock_count'` became `` `rock_count` ``, `['Island01::new']` became `` `Island01::new` ``).
  No technical content added, as AI-policy section 2 requires.
- rustfmt: added the missing space after a comma in the `place_islands` call. The blank
  line after the step 9 comment is valid once it is a `//` comment.

## Validation
`cargo fmt` cannot parse the file while `check_water_connected` is unfinished.
A scratch copy with that body stubbed passes `rustfmt --edition 2024` with no diff.

## Not changed (for the user)
- The unfinished body of `check_water_connected` (user's code in progress).
- `random_clue`: its comment says it is AI generated but gives no prompt (AI-policy 2.2).
- `position_treasure`, `generate_clues`, `check_solvable`: their docs still say
  "Panics: always, the body is `todo!()`", which is no longer true.
- AI-policy 2.1: the declaration in `main` should mention AI use for comment grammar and clarity in `chart.rs`.

## Questions and answers
None.
