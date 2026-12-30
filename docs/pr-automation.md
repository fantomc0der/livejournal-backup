# PR Automation

Solo-dev workflow where Claude reviews every PR and the merge gate handles squash-merging into `main` once both the review and CI Build agree. Optimized for the case where you are the only committer and don't want to manually click "Approve" / "Merge" on work that has already been verified.

## The happy path

1. Create a branch locally, commit your changes, push.
2. Open a pull request against `main`. `enforce-draft.yml` runs on `pull_request: opened`. If the PR was opened as a draft, the workflow's `if: github.event.pull_request.draft == false` guard causes it to skip — the PR is already in the desired state. If the PR was opened non-draft, the workflow converts it to a draft via the GraphQL `convertPullRequestToDraft` mutation and posts an explanatory comment. Either way, every PR ends up as a draft before any review runs.
3. While the PR is a draft: CI Build runs on every push (it triggers on `push` regardless of PR draft state). Claude does not review (it guards on `draft == false`), and the auto-merge gate also skips draft PRs.
4. When you're ready, click **"Ready for review"**. That fires a `ready_for_review` event, which triggers `Claude PR Review`. CI Build does **not** re-run at this point — it already ran when you pushed, and its results are in the status check rollup. Both CI Build and Claude PR Review must pass for the gate to open.
5. Claude posts inline comments on the diff and a summary comment that ends with either `REVIEW: PASS` or `REVIEW: FAIL`. The summary comment is **sticky** — `claude-review.yml` is configured with `use_sticky_comment: true`, so re-reviews on subsequent pushes update the existing comment in place rather than creating a new one. After Claude finishes, a follow-up step in the workflow reads the latest verdict and exits non-zero on `REVIEW: FAIL`, so the PR's check rollup turns red on FAIL and green on PASS — don't rely on the comment looking "new" to know whether Claude re-reviewed; check the comment's updated timestamp and the workflow's check status.
6. Whenever either workflow finishes (whichever one is last), `Auto Merge` runs and re-evaluates the full gate:
   - PR is still open.
   - PR is not a draft.
   - The SHA that triggered this run is still the PR's head (i.e. you haven't pushed a newer commit in the meantime). If you have, the newer commit's workflow completions will retrigger the gate.
   - The most recent Claude verdict comment is `REVIEW: PASS`.
   - Every status check on the PR head SHA completed successfully (none pending, none failed).
7. If all gates pass, the workflow calls `gh pr merge --squash --delete-branch`. Done. (An approving review step exists in the workflow but is currently disabled — GitHub forbids a PAT from approving a PR opened by the same account. Revisit if `PR_AUTOMATION_PAT` is replaced with a GitHub App token.)

If any gate fails, nothing happens and the PR stays open. Push more commits, Claude re-reviews the new head, and the gate re-evaluates.

If you decide mid-review that a PR needs more work, **convert it back to a draft**. The gate will skip while it's a draft, even if checks later complete. Mark it ready again when you're done.

## Files

- `.github/workflows/ci-build.yml` — existing typecheck + test + build workflow.
- `.github/workflows/enforce-draft.yml` — on `pull_request: opened`, if the PR was opened non-draft, converts it to a draft via the GraphQL `convertPullRequestToDraft` mutation and posts an explanatory comment. Enforces that all PRs start as drafts so the gate never fires on in-progress work.
- `.github/workflows/claude-review.yml` — runs the Anthropic action when a PR is synchronized or marked ready for review. Skipped while the PR is a draft. Does not trigger on `opened`: `enforce-draft.yml` converts new PRs to drafts in parallel, but both workflows see the same frozen event payload, so a Claude run triggered by `opened` would proceed before the draft conversion is visible. Triggering only on `ready_for_review` / `synchronize` sidesteps that race.
- `.github/workflows/auto-merge.yml` — the gate. Triggered by `workflow_run` completion of either `CI Build` or `Claude PR Review`.
- `.github/workflows/claude-fix.yml` — on-demand. Fires when a PR comment contains `@claude`; runs `claude-code-action` to push code changes directly to the branch.
- `.github/workflows/dependabot-fix.yml`: monthly, and on manual dispatch. When Dependabot security alerts are open, Claude opens one pull request that resolves them, and the workflow marks it ready for review. See [Scheduled Dependabot fix](#scheduled-dependabot-fix).

## Required secrets

Both stored as repo-level Actions secrets.

| Secret | What it is | Used by |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Token for a Claude subscription, made by running `claude setup-token` | `claude-review.yml`, `claude-fix.yml`, `dependabot-fix.yml` |
| `PR_AUTOMATION_PAT` | Fine-grained PAT scoped to this repo with `Contents: write`, `Pull requests: write` and `Dependabot alerts: read` | `enforce-draft.yml`, `auto-merge.yml`, `claude-fix.yml`, `dependabot-fix.yml` |

The Claude token is a subscription token and not an API key on purpose. The action runs Claude Code, and the API credits that come with a Claude subscription do not pay for Claude Code, so an API key spends purchased credits only and every run fails with "Credit balance is too low" once those are gone. With the token, runs count against the usage limits of the plan of whoever ran `claude setup-token`, which they share with that person's own sessions.

`Dependabot alerts: read` is there for `dependabot-fix.yml`, which lists the open alerts with the PAT. When you rotate the PAT, keep that permission, or the scheduled run fails at its first step.

The PAT is shared by both PR-automation workflows. `enforce-draft.yml` needs it because the default `GITHUB_TOKEN` is not permitted to call the `convertPullRequestToDraft` GraphQL mutation — it returns `Resource not accessible by integration` even with `pull-requests: write`. `auto-merge.yml` needs it so that any downstream workflows triggered by a push to `main` will still fire (the default token does not trigger downstream workflows — that is deliberate in GitHub to prevent loops). For this repo right now, the default token would also work for the auto-merge step itself because nothing runs on push to `main` that isn't already running on the PR; reusing the same PAT is both future-proofing and simpler than juggling two secrets.

## Verdict format

Claude is prompted to end its summary comment with exactly one of these lines:

```
REVIEW: PASS
REVIEW: FAIL
```

The auto-merge gate pulls the *last* comment on the PR containing that pattern and checks the verdict. So if Claude initially voted FAIL and then re-reviewed after you pushed a fix and voted PASS, the latest one wins.

## How the race is handled

CI Build runs when you push commits; Claude PR Review runs when you click "Ready for review". They complete at different times, but `Auto Merge` is triggered by the completion of either one. When the first one finishes, `Auto Merge` runs and checks whether both gates have passed — if not, it logs and exits. When the second one finishes, `Auto Merge` runs again with both signals available and merges.

The `concurrency` block in `auto-merge.yml` groups by head SHA, so two runs for the same commit won't race each other.

## Scheduled Dependabot fix

`dependabot-fix.yml` produces the one pull request in this setup that no person opens. It runs on the first day of each month, and on manual dispatch (`gh workflow run dependabot-fix.yml`):

1. It counts the open Dependabot security alerts. With none open, the run ends there in a few seconds without calling the model.
2. With alerts open, it closes any earlier pull request whose title ends in `[SCHEDULED]`, checks out `main`, installs the Bun version pinned in the workflow's `BUN_VERSION`, and creates a branch named `dependabot-fix/scheduled-<date>-<run id>-<attempt>`.
3. Claude reads the alerts, bumps the affected dependencies, and runs `bun run check` and `bun run build`, fixing any code that a bump breaks. It commits `package.json`, `bun.lock` and whatever source or test files that fix needed, pushes the branch, and opens one draft pull request titled `chore: resolve N Dependabot security alert(s) [SCHEDULED]`.
4. The last step fails the run if no pull request is open from that branch. Otherwise it marks the pull request ready for review.

That puts the pull request at step 4 of the happy path above, with the workflow in place of the person who clicks "Ready for review": `ready_for_review` starts `Claude PR Review`, and `Auto Merge` squash-merges it on a `REVIEW: PASS` with green checks. Nobody has to act unless a gate fails. A pull request that fails review or CI stays open until you deal with it, or until the next monthly run closes it as superseded and opens a fresh one from current `main`.

Things to know about it:

- **The workflow marks its own pull request ready.** Every other pull request waits as a draft for you to click "Ready for review". Nobody is present at a scheduled run, so without this step the fix would sit as a draft until the next run replaced it. The step uses `PR_AUTOMATION_PAT` because an event caused by the default `GITHUB_TOKEN` does not start other workflows, and `ready_for_review` is the event that starts the review. Claude is asked to open the pull request as a draft, so `enforce-draft.yml` has nothing to convert. If it is opened ready anyway, the step waits up to five minutes for `enforce-draft.yml` to convert it and only then marks it ready, since marking a pull request ready before it has become a draft fires no event.
- **Dependabot's own updates are off by choice.** The repository has no `.github/dependabot.yml`, and Dependabot security updates are disabled in the repository settings, so Dependabot opens no pull requests here. Dependabot alerts are on. They are the only input, and this workflow is the only automation that acts on them.
- **The Bun version is pinned.** `claude-code-action` would otherwise bring its own, older Bun, so the workflow installs the version in `BUN_VERSION`, checks that it is the one on `PATH`, and passes it to the action. If `bun.lock` is ever regenerated with a newer Bun in a format the pinned one cannot read, the run fails at `bun install --frozen-lockfile`. Raise `BUN_VERSION` to fix it.
- **GitHub disables the schedule after 60 days without repository activity.** In a public repository GitHub turns off a scheduled workflow once the repository has seen no activity for 60 days. The workflow's own monthly runs do not count: after the last push in April 2026 it ran on schedule three more times and was then disabled. New commits do count, so the schedule survives for as long as work lands here at least every two months, and stops when the repository goes quiet. GitHub sends a warning email shortly before it disables the workflow. While disabled, the workflow shows as `disabled_inactivity` in `gh workflow list --all` and does not run on schedule or on manual dispatch. To turn it back on, run `gh workflow enable dependabot-fix.yml` (or use "Enable workflow" on its page in the Actions tab), then `gh workflow run dependabot-fix.yml` to catch up on alerts that arrived in the meantime. The practical routine: when GitHub notifies you of a new Dependabot alert on a repository you have not touched for a while, run those two commands.
- **The workflow does not keep itself enabled.** A run could re-enable its own workflow through the API to restart the 60 days, which is what the `gautamkrishnar/keepalive-workflow` action did. GitHub disabled that action's repository in April 2025 as a Terms of Service violation for circumventing the inactivity policy, so this repository does not do the same thing by hand.

## Overriding the automation

If you need to merge without going through Claude (e.g. Anthropic API is down, or Claude keeps incorrectly failing a PR), just use the GitHub UI or `gh pr merge` directly — the auto-merge workflow is additive, not blocking. There is no branch protection requiring Claude's approval.  

## Pros and cons of this setup

### Pros

- Zero friction for small, self-contained work. Push branch, open PR, walk away.
- Forces an actual review pass on every change instead of "I'll push straight to main, it's fine." The review step gives you a second pair of eyes (albeit an LLM's) that catches the dumb stuff — typos in error messages, forgotten tests, type leaks, obvious regressions.
- The squash-merge pattern keeps `main`'s history clean and linear.
- Completely bypassable. If the automation gets in your way you ignore it and do the merge yourself.

### Cons and risks

- **False PASS is the big one.** LLMs miss subtle logic bugs, performance regressions, and anything that requires runtime verification (e.g. "does this scraper selector actually match the LJ 2005-era theme?"). CI Build catches what the tests cover; Claude catches what's visible in the diff; neither catches what nobody thought to check. If Claude gets sycophantic and starts rubber-stamping everything, you will not notice until something breaks in production.
- **Single gate.** With a human reviewer you get a second mental model. Here you get one LLM's read plus whatever your tests happen to cover. If either has a blind spot in a given area, you merge broken code.
- **Dependency on Anthropic availability.** If the API is down or rate-limited, no PRs merge automatically. Recoverable (manual merge), but worth knowing.
- **Cost scales with PR churn.** Every open/synchronize triggers a full review. Pushing ten fixups to a PR triggers ten reviews. Typical review is well under $0.10 but it adds up if you use the repo heavily.
- **PAT blast radius.** If the PAT leaks, an attacker can merge arbitrary code to `main`. Mitigated by the fine-grained scope (only this repo, only two permissions) and an expiration date. Rotate it when the PAT expires instead of extending indefinitely.
- **"Passing CI Build" is necessary but not sufficient.** CI Build only runs the tests that exist. New code without tests can pass CI Build and a Claude review and still be broken. This is the same risk as any CI Build-gated workflow but it's worth saying out loud since there's no human stopgap here.

### When this works well

- Solo hobby projects where you want friction-free shipping and downside of a bad merge is "revert and move on."
- Repos with strong test coverage — the tests become the load-bearing safety net, the LLM is the tiebreaker on style/obvious-bug stuff.
- Anything where you can easily roll back (small, fast-moving, no database migrations, no published package).

### When to reconsider

- Repos that ship to users or production where a bad merge is expensive to recover from.
- Multi-contributor repos. At that point branch protection + required human approval is worth more than the convenience of automatic merging.
- Areas of the code where the tests are thin. Claude doesn't compensate for missing test coverage; it just reads the diff.

### Practical mitigations

- Keep tests comprehensive. The LLM gate is a complement to tests, not a substitute.
- Read Claude's comments even when they say PASS. Calibrate your trust over time — if you notice it missing real issues, tighten the prompt or add a "when in doubt, FAIL" clause.
- Rotate the PAT on a schedule. Fine-grained PATs expire by default, so this is mostly automatic.
- If you ever merge a bad PR that the automation approved, examine what the review missed and consider whether to add test coverage, tighten the prompt, or add a specific rule to `CLAUDE.md` that the review prompt references.
