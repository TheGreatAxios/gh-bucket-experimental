# git-bucket and gh-bucket (Experimental)

> **Experimental:** Active prototype. CLI flags and token formats may evolve before `1.0`.

Combine parallel pull requests and branches into one order-independent tree without stacking every branch.

Both CLIs fold changes in memory with `git merge-tree --write-tree`. Your working tree never changes. Editing or dropping a branch refolds in milliseconds with zero rebases and zero orphan commits.

## Quickstart

Fetch PR head commits into your local Git store, fold any mix of PRs and native GitHub Stacks, and share the `gb1_` seed token:

```sh
# Fetch open PR heads into local Git storage
git fetch origin '+refs/pull/*/head:refs/remotes/origin/pr/*'

# Fold specific PRs and native GitHub Stacks (fails closed on conflict)
gh bucket create --pr 12,15 --stack 72 --exclude 71

# Or paginate all open PRs and emit the clean subset when stale PRs conflict
gh bucket create --base main --force
```

Share the `gb1_...` token with a teammate or QA on the same repository:

```sh
# Decode PRs, SHAs, stack edges, and tree SHA offline
gh bucket inspect gb1_...

# Reconstruct a byte-identical tree and verify disk_tree_sha == token.tree_sha
gh bucket checkout gb1_... --out ./qa-build

# Prove order independence, run tests, and bisect any failure
gh bucket check gb1_... --cmd "cargo test" --bisect

# Preview or enqueue Wave 1 in GitHub Merge Queue with --match-head-commit
gh bucket land gb1_... --method squash
gh bucket land gb1_... --method squash --apply
```

## How It Works

1. **In-memory folding:** Applies each branch onto `base_sha` using `git merge-tree --write-tree`. No branches are rewritten and no integration commits are created.
2. **Fail-closed conflict attribution:** Isolates the exact colliding partner and files, skips blocked dependents, and prints a `gh stack link <partner_pr> <pr>` (or `git bucket create --after`) suggestion. `create` exits non-zero on conflicts unless `--force` is passed.
3. **Reverse-order SHA proof:** Folds the clean set twice: forward topological order (`[A, B, C]`) and reverse independent-root order (`[C, B, A]`) while keeping mini-stack edges locked. `forward_tree_sha == reverse_tree_sha` proves merge order cannot change the build.
4. **Deterministic seed tokens:** Packs `repo`, `base_sha`, member heads, mini-stack edges, and `tree_sha` into one deflate-compressed `gb1_` string (`ghb1_` is also accepted when decoding).

## Two CLIs, One Token Format

Both binaries share the exact same `gb1_` token format. Create a token with `gh-bucket` and hand it to `git-bucket` with zero `gh` dependency.

- **`git-bucket` (`git bucket`)**: Pure Git CLI with no GitHub CLI dependency. Works on GitHub, GitLab, Bitbucket, Gitea, self-hosted remotes, and offline repositories.
- **`gh-bucket` (`gh bucket`)**: Thin GitHub CLI extension built on `git-bucket`. Adds paginated open PR discovery, native GitHub Stacks selection (`--stack`), fork-safe branch naming, `--pr` shorthand, and Merge Queue wave landing (`land`).

## Output Modes and Agent Discovery

Both CLIs use [`squelch`](https://github.com/thegreataxios/squelch) for output formatting:

- **Interactive terminal (TTY):** human-readable summary.
- **Piped stdout:** compact [TOON](https://github.com/toon-format/toon) by default.
- **Global flags:** `--format toon`, `--format json`, `--json`, `--llms` (Markdown command table), and `<subcommand> --schema` (JSON Schema).

## Requirements

- **Git >= 2.40** (for `git merge-tree --write-tree --merge-base=<oid> --name-only --no-messages -z`)
- **Rust 1.91+** to build from source
- **GitHub CLI (`gh`)** only for `gh-bucket` live GitHub queries

## Install

Build from source:

```sh
cargo install --path crates/git-bucket
cargo install --path crates/gh-bucket
```

Once `git-bucket` is on your `PATH`, Git exposes it as `git bucket`.

For `gh-bucket` as a GitHub CLI extension:

```sh
gh extension install TheGreatAxios/gh-bucket-experimental
```

When installed as `gh-bucket-experimental`, invoke it as `gh bucket-experimental` (or build `gh-bucket` locally with `cargo install` above).

## Command Overview

| Subcommand | Available in | What it does |
| --- | --- | --- |
| `create` | `git bucket`, `gh bucket` | Fold branches or PRs onto `base_sha`, attribute conflicts, prove order independence, and emit a `gb1_` token. |
| `inspect` (`decode`) | `git bucket`, `gh bucket` | Decode a `gb1_` token offline and show members, head SHAs, stack edges, and `tree_sha`. |
| `add` | `git bucket`, `gh bucket` | Add a branch or PR to an existing token, refold immediately, and emit a new `gb1_` token. |
| `drop` | `git bucket`, `gh bucket` | Drop a branch or PR (plus stacked dependents) with zero rebases. |
| `checkout` | `git bucket`, `gh bucket` | Materialize a byte-identical tree into an empty folder and verify `disk_tree_sha == token.tree_sha`. |
| `check` | `git bucket`, `gh bucket` | Verify order independence, run `--cmd` in an isolated checkout, and bisect failures (`--bisect`). |
| `pin` | `git bucket`, `gh bucket` | Save a named bucket token into `git-bucket.pins.json`. |
| `pins` | `git bucket`, `gh bucket` | List saved pins or diff two named buckets (`--diff <from> <to>`). |
| `push` | `git bucket`, `gh bucket` | Plan (default) or run batched `git push --force-with-lease` in topological order (max 3 branches per push). |
| `land` | `gh bucket` | Plan (default) or enqueue Wave 1 (or `--wave <N>`) in GitHub Merge Queue with `--match-head-commit`. |

### `create` Flags

Common to both `git bucket create` and `gh bucket create`:

- `--repo <owner/repo>`: repository identifier (inferred from `origin` when omitted)
- `--repo-dir <path>`: path to local repository or bare clone (default `.`)
- `--base <branch>`: base branch name (default `main`)
- `--base-sha <sha>`: explicit 40-char base commit SHA
- `--no-drafts`: exclude draft PRs or draft specs
- `--after <CHILD:PARENT>`: explicit mini-stack edge (repeatable)
- `--force`: emit a partial clean bucket even when conflicts make the selected set non-composable

`git bucket create` only:

- `--branches <b1,b2>`: local branches to fold (repeatable or comma-separated; defaults to all local branches except `--base`)
- `--specs-json <file>`: read candidate `MemberSpec` JSON array from a file

`gh bucket create` only:

- `--prs <N,N>` (alias `--pr`): select specific PR numbers (repeatable or comma-separated)
- `--stacks <N,N>` (alias `--stack`): select native GitHub Stack numbers (combines with `--prs`)
- `--exclude <N|branch>`: exclude PR numbers or branch names (repeatable or comma-separated)
- `--label <name>`: filter open PRs by label (repeatable)
- `--author <login>`: filter open PRs by author login
- `--search <query>`: filter open PRs with a GitHub search query
- `--limit <N>`: optional cap on open PRs fetched (paginates all open PRs when omitted)
- `--prs-json <file>`: read open PRs from a `gh pr list --json` file offline

### Common Lifecycle Examples

```sh
# Add or drop members with zero rebases
gh bucket add --token gb1_... --branch feat/d --pr 42 --after 12
gh bucket drop --token gb1_... --pr 15

# Pin and diff named buckets
git bucket pin release-rc1 gb1_...
git bucket pins --diff release-rc1 release-rc2

# Push branches in batches of <=3 with --force-with-lease
git bucket push gb1_... --dry-run
git bucket push gb1_... --apply
```

> **Local commit objects:** Folding never fetches from the network automatically. If any commit referenced by `create`, `add`, `drop`, `checkout`, or `check` is missing locally, the CLI exits with the exact `git fetch origin refs/pull/<N>/head` command to run.

## Architecture

A workspace test (`crates/gh-bucket/tests/workspace_boundaries.rs`) enforces a three-crate DAG:

1. **`crates/bucket-core`**: Pure Sans-I/O library (`wasm32-unknown-unknown` compatible, zero OS or CLI dependencies). Holds domain types, DAG planning, `gb1_` codec, generic folding, conflict attribution, bisection state machine, and pin helpers.
2. **`crates/git-bucket`**: Pure Git library and `git-bucket` binary depending only on `bucket-core`, `git` plumbing, and `squelch`.
3. **`crates/gh-bucket`**: Thin GitHub CLI extension depending on `bucket-core`, `git-bucket`, and `squelch`.

See [docs/IDEOLOGY_AND_PRIOR_ART.md](docs/IDEOLOGY_AND_PRIOR_ART.md) for the design rationale and prior-art comparison.

## License

Dual-licensed under either [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
