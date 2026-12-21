# gh-bucket-experimental

Combine parallel Git branches or GitHub pull requests into one tested tree without stacking branches.

> Experimental. Expect breaking changes before 1.0.

[![Release](https://img.shields.io/github/v/release/TheGreatAxios/gh-bucket-experimental)](https://github.com/TheGreatAxios/gh-bucket-experimental/releases)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](LICENSE-MIT)

## Quickstart

```sh
git fetch origin '+refs/pull/*/head:refs/remotes/origin/pr/*'
gh bucket-experimental create --pr 12,15 --stack 72 --exclude 71
gh bucket-experimental checkout gb1_... --out ./qa-build
gh bucket-experimental check gb1_... --cmd "cargo test" --bisect
gh bucket-experimental land gb1_... --method squash --apply
```

```text
╭──────────────────────────────────────────────────────────────╮
│ bucket checkout                                              │
│ verified             PASS  (BYTE-IDENTICAL)                  │
│ out_dir             ./qa-build                               │
│ expected_tree_sha   4b825dc642cb6eb9a060e54bf8d69288fbee4904 │
│ disk_tree_sha       4b825dc642cb6eb9a060e54bf8d69288fbee4904 │
│ elapsed_ms          12.40                                    │
╰──────────────────────────────────────────────────────────────╯
```

## Install

Requires Git 2.40 or newer and the GitHub CLI (or use git bucket for non-GitHub repos).

```sh
gh extension install TheGreatAxios/gh-bucket-experimental
```

Or build from source with Rust 1.91 or newer:

```sh
cargo install --path crates/git-bucket
cargo install --path crates/gh-bucket
```

## Commands

| Command | What it does |
| --- | --- |
| create | Combine branches or PRs onto a base commit and print a shareable token. |
| inspect | Show the members, commits, and stack links inside a token. |
| add / drop | Add a branch or remove a PR and its dependents without rebasing. |
| checkout | Write the combined tree to a folder and verify its exact tree hash. |
| check | Test merge order, run a test command, and bisect failures. |
| pin / pins | Save, list, or compare named tokens locally. |
| push / land | Push branch updates or enqueue ready PRs in GitHub Merge Queue. |

Run gh bucket-experimental --help for all flags, or --llms for agent docs.

## Output and Design

- Shows clean summary cards and tables in a terminal. Outputs compact TOON when piped, or JSON with --json.
- Merges branches in memory so your working tree stays clean. Conflicts name the exact PRs and files.
- Uses zero unsafe Rust code, stops on conflicts unless forced, and checks byte-identical tree hashes on checkout.
- See [docs/IDEOLOGY_AND_PRIOR_ART.md](docs/IDEOLOGY_AND_PRIOR_ART.md) for the design model.

## Development

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## License

Licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.
