# AGENTS.md — rune-boilerplate

Rune desktop app boilerplate: `rune`, `rune-kit`, and `rune-theme-opencode`, all pinned to git rev `ff611433`. Rust 1.99.1 via `rust-toolchain.toml`. UI is built from `rune-kit` components on the OpenCode theme. See `ARCHITECTURE.md` for the dependency stack, the which-file-do-I-touch table, and the view pattern.

## Verification (run before every commit)

Every command below has been run and works. Run them in order:

```sh
cargo test                                                       # headless interaction tests, no window
cargo build
./target/debug/rune-boilerplate --snap target/snap.png --settle                # default state
./target/debug/rune-boilerplate --snap target/snap.png --scene on --settle     # named scene
./target/debug/rune-boilerplate --tree target/tree.json --settle               # roles + labels
rune check --pins-only                                           # after any dependency change
```

Done means: tests pass, both snapshots render, and the tree shows every focusable element with both a role and an accessible name.

## Upstream boundary

`rune`, `rune-kit`, and `rune-theme-opencode` are git pins — no local copies exist to edit. A framework or component bug is filed on `anomalyco/rune`, never patched here. App code never hardcodes what a token or kit builder already provides.

## Conventions (judgment calls — the conversion queue)

- Build standard controls from `rune-kit` components; use raw `el()`/`col()` only for custom pieces.
- Give every interactive element a `.key("...")` and an accessible name (`.label(..)` or `.help(..)`).
- Add a scene to `AppSpec::scenes` for every user-visible state worth screenshotting.
- Conversion queue: the accessible-name rule becomes a `cargo test` that walks `Runtime::accessibility_json()` and fails on any focusable element without a name.

## Corrections become checks

When the same review correction repeats, convert it into a lint rule, test, API constraint, or architecture change first. Add prose here only when no check can express it. The Conventions list above is the conversion queue: entries leave it as checks land.
