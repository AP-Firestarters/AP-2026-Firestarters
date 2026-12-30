# Plan

Scope: `src/chart/chart.rs`, the comments the user wrote in `try_generate` (uncommitted work).

AI-policy limits (AI-policy.pdf, section 2): improve grammar, spelling, clarity and
formatting of the student's comments, rephrase them without adding new technical content.
Do not write code for the user.

1. Change `///` to `//` inside the function body: doc comments attach only to items,
   so on statements they trigger the `unused_doc_comments` warning.
2. Fix capitalisation, grammar and spacing of each comment; quote code names with backticks.
3. Fix rustfmt issues: missing space after a comma in the `place_islands` call,
   blank line after the step 9 comment.
4. Leave the unfinished body of `check_water_connected` untouched (it is the user's
   code in progress; it stops `cargo fmt` from parsing the file).
