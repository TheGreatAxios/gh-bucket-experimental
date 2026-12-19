# gh-bucket-experimental

> Experimental. Expect breaking changes before `1.0`.

Combine parallel Git branches or GitHub pull requests into one tree without stacking every branch.

Uses `git merge-tree --write-tree` in memory. Your working tree stays untouched, conflicts point to the exact PRs and files, and clean sets fold into a shareable `gb1_` token.

Requires Git >= 2.40 (and `gh` for `gh-bucket`).

## Install

```sh
gh extension install TheGreatAxios/gh-bucket-experimental
```

Or build from source (Rust 1.91+):

```sh
cargo install --path crates/git-bucket
cargo install --path crates/gh-bucket
```

## Usage

```sh
# Fetch open PR heads locally
git fetch origin '+refs/pull/*/head:refs/remotes/origin/pr/*'

# Fold PRs and GitHub Stacks into a gb1_ token (exits non-zero on conflict unless --force)
gh bucket-experimental create --pr 12,15 --stack 72 --exclude 71

# Materialize the exact combined tree into a clean folder
gh bucket-experimental checkout gb1_... --out ./qa-build

# Drop a PR with zero rebases
gh bucket-experimental drop --token gb1_... --pr 15

# Verify merge order and bisect a failing test command
gh bucket-experimental check gb1_... --cmd "cargo test" --bisect

# Enqueue Wave 1 in GitHub Merge Queue
gh bucket-experimental land gb1_... --method squash --apply
```

For non-GitHub repos, use `git bucket` with the same `gb1_` tokens. Run `--help` or `--llms` on either CLI for all subcommands and flags.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
