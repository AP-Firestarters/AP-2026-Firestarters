## Spyglass
* group name: Firestarters
* components: Chart, Admirality, Islands, Ship


## Guidelines 

* Always use
```
cargo fmt --check
cargo clippy --all-targets -- -W clippy::pedantic
```

* When working on Chart create a branch named as "member+number" (e.g. member3) based on the workflow we agreed upon 


* Commit messages shall be based on Conventional Commits:
```
type(scope): short description
```

type is the kind of change. scope is the part of the project it touches, such as chart or island, and is optional.

|Type       | When to use it                                                                     |
|-----------|------------------------------------------------------------------------------------|
|feat       |A new feature or function                                                           |
|fix        |A bug fix                                                                           |
|test       |Adding or changing tests                                                           |
|refactor   |Reorganising code without changing what it does docs Only documentation or comments |
|style      |Only formatting                                                                     |
|chore      |Everything else, such as dependencies or configuration                              |


• Start with an imperative verb: "add", not "added" or "adds".
• Keep the line under about 50 to 70 characters, with no full stop.
• Say what changes, not "fix stuff" or "update chart".
• If the reason is not obvious, explain it in the body, with a second -m.

Example
```
feat(chart): implement can_see
fix(chart): reject maps with separate lakes
test(chart): check that the same seed gives the same map
style: run cargo fmt
```

## Getting Started

When initializing a library or binary crate, you must add the following crate-level attributes to the crate root:

- For a library crate, add them to `src/lib.rs`.
- For a binary crate, add them to `src/main.rs`.

```
#![deny(unsafe_code)]
#![deny(clippy::pedantic)]
```

These rules are part of the project's coding standards and must be present from the beginning of development.

## README Requirements

You may modify this `README.md` to document your project.
At a minimum, clearly specify:

* Who **contributed to which component(s)**.

Feel free to add any additional information that helps explain the project, its structure, or how to use it.

## AGENTS.md

You can modify `AGENTS.md`, but the current content must be kept as is.

## CLAUDE.md

`CLAUDE.md` must import `@AGENTS.md` at the top.
Do not remove it.

## Rules for code in this repository

These are the project's coding principles, and here they are enforced rather than encouraged.

- **No `unsafe`.**
- **No undocumented panics.** If a function can panic, say so in its doc comment and say when. Most things in here should not panic at all.
- **rustfmt.** Configure your editor.
- Before committing, `cargo fmt --all` must pass. If it does not pass, and the latest commit is not authored by the current user, make a single commit: `style: format code`.
