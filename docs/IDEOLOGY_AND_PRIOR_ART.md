# Ideology and Prior Art for `git-bucket` and `gh-bucket`

*Verified primary-source audit (every URL checked live on 2026-12-17).*

## 1. Executive Verdict

No industry system or open-source tool combines all six mechanisms of `git-bucket` and `gh-bucket` on stock Git and GitHub:

1. Unordered PR and branch sets ("buckets") as the default unit of composition.
2. Pure in-memory tree folding via `git merge-tree --write-tree` (zero working-tree mutation, zero rebase ceremony on drop or edit).
3. Automatic mini-stack edge detection only where textual conflicts actually require ordering.
4. Reversible, compact, shareable checkout tokens (`gb1_...`, inspired by AnomalyCo `tear`'s `tpbt1_` tokens) for QA, CI, and peer reproduction.
5. Deterministic bucket bisection with flake confirmation to isolate breaking PRs before landing.
6. Two-level separation: pure-Git `git-bucket` (works on GitHub, GitLab, Bitbucket, Gitea, and offline repos) plus thin GitHub CLI extension `gh-bucket` bridging directly into stock GitHub Merge Queue (`merge_group`).

Closest partial neighbors live in separate silos:
- **Local unordered workspaces:** Jujutsu (`jj`) megamerges + `jj absorb` and GitButler virtual branches (`gitbutler/workspace`) fold parallel local branches, but neither operates on remote PR buckets, emits portable checkout tokens, detects PR mini-stack edges, or bridges to GitHub Merge Queue.
- **Integration-branch rebuilders:** Junio Hamano's `git.git` `Reintegrate` script, `linux-next`, `lesfurets/git-octopus` (archived), and `felipec/git-reintegrate` rebuild integration branches from topic lists, but mutate branches/working trees and lack PR awareness, compact shareable tokens, and Merge Queue integration.
- **GitHub PR combiners:** `github/gh-combine` and `rnorth/gh-combine-prs` (archived) merge multiple PRs into one replacement PR, destroying individual review and landing boundaries.
- **Hosted/monorepo merge queues:** Uber SubmitQueue, Meta Landcastle, GitHub Merge Queue, Mergify, Trunk, Aviator, Graphite, and Shopify Shipit operate at land time on server-managed queues. None gives engineers or QA a lightweight local CLI to assemble, test, bisect, share, and refine unordered PR sets before landing.

## 2. Core Ideology

Stacked PR tools assume a strict linear chain (`PR1 -> PR2 -> PR3`) even when most concurrent changes touch disjoint files. Forcing independent changes into a stack creates artificial dependencies: dropping or amending an early PR triggers cascading rebases, force-pushes, stale reviews, and wasted CI runs.

`git-bucket` / `gh-bucket` inverts the default:
- **Sets before stacks:** Treat concurrent branches and PRs as an unordered set by default. Independent changes commute.
- **Edges only on proof of conflict:** Compute fold-time merges in memory with `git merge-tree --write-tree`. Introduce an explicit ordering edge (a mini-stack) only when two changes actually conflict textually.
- **Zero-rebase membership edits:** Adding, dropping, or updating a PR recomputes the folded tree in milliseconds without rewriting any sibling branch history.
- **Deterministic portable state:** Encode the base OID, member heads, minimal conflict-order edges, and verified tree SHA into a compact, reversible token (`gb1_...`) so QA, CI, or another developer can materialize the exact folded tree on any machine.
- **Pre-queue verification and bisection:** Test the combined bucket locally or in CI, bisect failing buckets down to the exact culprit PR, and hand clean PRs (plus any detected mini-stacks) straight to stock GitHub Merge Queue.

## 3. Verified Prior-Art Matrix

### Big Tech Internal Systems

| Organization | System | Verified Sources | Mechanism | Gap vs. `git-bucket` / `gh-bucket` |
| :--- | :--- | :--- | :--- | :--- |
| **Uber** | **SubmitQueue** | EuroSys '19 (`https://doi.org/10.1145/3302424.3303970`), 2025 paper (`https://arxiv.org/html/2501.03440v1`), Blog (`https://www.uber.com/us/en/blog/bypassing-large-diffs-in-submitqueue/`), OSS (`https://github.com/uber/submitqueue`) | Speculative execution tree over pending diffs; build-target Conflict Analyzer builds a conflict graph so disjoint diffs land concurrently and small diffs bypass large diffs. | Server-side monorepo queue requiring Bazel target graph and dedicated service; no local PR-bucket workbench or portable QA tokens. |
| **Meta** | **Sapling (`sl`), Phabricator, Landcastle** | Repo (`https://github.com/meta/sapling`), Blog (`https://engineering.fb.com/2022/11/15/open-source/sapling-source-control-scalable/`), Branching (`https://engineering.fb.com/2025/10/16/developer-tools/branching-in-a-sapling-monorepo/`) | Stacked-commit client paired with Phabricator Differential and internal Landcastle pre-merge gatekeeper. | Stack-centric monorepo workflow with bespoke server infrastructure; does not fold unordered GitHub PR buckets or emit portable tokens. |
| **Google** | **Piper, CitC, Critique, TAP, FACF** | CACM 2016 (`https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/`), ICST 2023 FACF (`https://research.google/pubs/flake-aware-culprit-finding/`) | Centralized monorepo + TAP post-submit batch testing + Flake-Aware Culprit Finding (Bayesian noisy binary search with flake priors). | Proprietary VCS and cloud workspace stack; inspires flake-tolerant bisection, but operates post-submit on linear revisions. |
| **Stripe** | **Selective CI & Minions** | Selective CI (`https://stripe.dev/blog/selective-test-execution-at-stripe-fast-ci-for-a-50m-line-ruby-monorepo`), Minions (`https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents`) | Sub-5-minute selective tests across 50M-line Ruby monorepo plus autonomous coding agents opening 1,000+ PRs/week. | Agent PR volume amplifies the exact need for pre-land unordered PR testing and conflict bucketing. |
| **Lyft** | **Continuous Deployment & Onebox** | CD (`https://eng.lyft.com/continuous-deployment-at-lyft-9b457314771a`), Microservices (`https://eng.lyft.com/scaling-productivity-on-microservices-at-lyft-part-1-a2f5d9a77813`) | Automated CD across ~1,000 microservices paired with Onebox ephemeral integration environments. | Service-level deployment isolation rather than Git-level multi-PR tree composition. |
| **Atlassian** | **Landkid & Bitbucket Merge Queues** | Landkid (`https://github.com/atlassian-archive/landkid`), Bitbucket Merge Queues (`https://www.atlassian.com/blog/bitbucket/unlocking-efficiency-with-merge-queues-in-bitbucket-cloud-now-ga`), `merge-tree` adoption (`https://jira.atlassian.com/browse/BSERV-14066`) | Serialized merges + Bitbucket Server adopting `git merge-tree --write-tree` in bare repos for fast conflict checks. | Proves `merge-tree --write-tree` at enterprise scale, but no client-side unordered PR bucket or token sharing. |
| **Shopify & GitLab** | **Shipit Merge Queue & Merge Trains** | Shopify (`https://shopify.engineering/introducing-the-merge-queue`), 1000+ Devs (`https://shopify.engineering/successfully-merging-work-1000-developers`), GitLab (`https://docs.gitlab.com/ci/pipelines/merge_trains/`) | Speculative linear queue testing each queued PR on top of predecessors ahead of it. | Linear land-time queue only; no pre-land unordered bucket exploration or QA checkout tokens. |

### GitHub Native & Open-Source Ecosystem

| Tool | Verified Sources | Mechanism | Gap vs. `git-bucket` / `gh-bucket` |
| :--- | :--- | :--- | :--- |
| **`github/gh-stack` & Native Stacked PRs** | Repo (`https://github.com/github/gh-stack`), Docs (`https://docs.github.com/en/pull-requests/reference/stacked-pull-requests`) | Explicit linear PR chains with bottom-up cascading rebases and Merge Queue integration. | Strictly ordered stacks; `gh-bucket` complements it by emitting mini-stacks only where conflicts exist. |
| **GitHub Merge Queue (`merge_group`)** | Docs (`https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue`) | Server-side queue generating temporary `gh-readonly-queue/*` branches before landing batches. | Land-time gate only; cannot preview, QA, or bisect arbitrary open/draft PR sets locally. |
| **`github/gh-combine` / `gh-combine-prs`** | `https://github.com/github/gh-combine`, `https://github.com/rnorth/gh-combine-prs` | Merges multiple PRs into one replacement PR on GitHub. | Destroys individual PR review and merge boundaries. |
| **Jujutsu (`jj`)** | Repo (`https://github.com/jj-vcs/jj`), Docs (`https://docs.jj-vcs.dev/latest/`) | Octopus megamerge working copy (`jj new a b c`) with first-class conflict objects and `jj absorb`. | Local VCS commit graph only; no GitHub PR bucket abstraction, shareable tokens, or Merge Queue bridge. |
| **GitButler** | Repo (`https://github.com/gitbutlerapp/gitbutler`), Docs (`https://docs.gitbutler.com/workspace-branch`) | Virtual branch lanes combined into local `gitbutler/workspace` merge commit. | Authoring-time workspace manager owning local checkout; no stateless remote PR folding or portable tokens. |
| **`git.git` `seen`/`next` + `Reintegrate`** | `https://git-scm.com/docs/gitworkflows`, `https://github.com/git/git/blob/todo/Reintegrate`, `https://git-scm.com/docs/git-merge-tree` | Maintainer workflow rebuilding `next` and `seen` from topic lists. | Manual maintainer scripts mutating working trees; no PR awareness or portable tokens. |
| **Stack CLIs (`git-branchless`, `git-spice`, `git-town`, Graphite)** | `https://github.com/arxanas/git-branchless`, `https://github.com/abhinav/git-spice`, `https://github.com/git-town/git-town`, `https://graphite.com/docs/graphite-merge-queue` | Automate creating and restacking ordered linear chains. | Assume explicit linear parent-child ordering up front. |
| **Hosted Queues (`bors-ng`, Mergify, Trunk, Aviator)** | `https://github.com/bors-ng/bors-ng`, `https://docs.mergify.com/merge-queue/batches/`, `https://docs.trunk.io/merge-queue/merge-queue`, `https://docs.aviator.co/mergequeue` | Speculative/parallel queues with batching and bisection at land time. | Hosted SaaS/bot infrastructure operating only after PRs enter the queue. |
| **Pijul & Darcs** | `https://pijul.org/`, `https://darcs.net/` | Commutative algebraic patches where independent changes reorder without hash churn. | Requires leaving Git and GitHub completely. |
| **AnomalyCo `tear`** | `https://github.com/anomalyco/tear`, `https://github.com/anomalyco/tear/blob/dev/crates/tear-cli/src/pin_cmd.rs` | Compact self-contained replay tokens (`tpbt1_`/`tpbt2_`) and `tear.pins.json` for deterministic reproduction. | Built for simulation testing; directly inspires `gb1_` reversible bucket tokens and `git-bucket.pins.json`. |

## 4. Exact Open White Space

Industry tooling splits into **authoring-time local workspaces** (`jj`, GitButler, `gh-stack`, `git-spice`) and **land-time server queues** (SubmitQueue, GitHub Merge Queue, Mergify, Trunk). `git-bucket` and `gh-bucket` bridge the uncontested middle: Pijul/JJ unordered commutation on stock Git via `git merge-tree --write-tree`, minimal conflict-driven mini-stack detection, zero-infra reversible `gb1_` tokens for QA and CI, pre-queue bisection, and direct landing into stock GitHub Merge Queue.
