# Changelog

Newest first. Rerun `curl -fsSL christian-chainalysis.github.io/skills/install.sh | sh` to get these.

## 2026-12-16

- judge: flags noise the change added, such as comments that restate the code, tests that cannot fail, debug leftovers, and dead code, as one finding with the fix.
- judge, approach, explain: use a `pr-context` command to find a PR's stack when one is installed. Without it, they find the stack the same way as before.
- pr: carries its own commit rules, so it no longer needs the commit skill. When a Jira skill is installed for the repo, it files or finds the ticket before opening the PR.
- commit, refine, split: no longer updated. Your installed copies keep working.

## 2026-12-14

- judge: runs in a fresh session and prints the commit it reviewed. A UI bug found only by reading code stays unverified until it is reproduced in a browser or Storybook. It checks the base branch before calling a file deleted, and checks the upstream service before proposing a status code change.
- judge: in a linked GitHub stack, a bug that a later PR in the same stack fixes no longer blocks the earlier PR. It shows up as a note under "Fixed later in stack". Unlinked chains still review each PR on its own.

## 2026-11-18

- judge: when a rebase or stack merge clears your approvals, ask it to re-approve. It checks each PR's commits against the ones you approved, approves the unchanged ones right away, and reviews only what is new.

## 2026-11-02

- judge: security reviews list the attacks tried, or the attack that still works, under one Attacks tried section. They stop inventing extra sections.
- pr: checks every tool the run needs before it starts and asks about all gaps at once. When it has to fall back, it tells you exactly what is left to do by hand.
- pr: after attaching screenshots, it confirms they uploaded and retries if one failed.

## 2026-10-26

- pr: UI changes get before and after screenshots uploaded straight into the PR description with `gh pr edit --attach`. It checks the two images differ and never commits images to the repo.
- pr: every PR body gets a Proof section matched to what the PR claims: screenshots or video for UI, a before and after repro for a fix, numbers for speed. "Tests pass" and "CI is green" no longer count as proof on their own.
- judge: lists each claim in the PR body that has no proof under a new Proof gaps section. Proof that contradicts the code is a finding.

## 2026-10-24

- approach, explain, refine: always check whether a PR is part of a stack, using GitHub's stack list first, and work on the whole stack.
- split: plans a stack as one change. It can merge thin PRs, split thick ones, and gives one RESTACK INTO N PRS plan for the whole stack.
- judge: weighs how likely a race or security failure is against what the fix costs. Rare cases with a costly fix go under Unverified so you decide.

## 2026-10-15 (later)

- split: gives the same verdict on every run. It writes a decision record before the verdict, and KEEP AS IS now lists the big pieces it turned down and anything to fix first, such as a rebase or a migration collision.

## 2026-10-15

- split: new. Checks whether a big PR bundles several PRs. Says KEEP AS IS when it does not. When it does, shows each piece with code and test counts, a tree of PRs off main or stacked, and a prompt to paste into the author's agent.

## 2026-10-12 (later)

- Shorter install URL.
- The installer updates each skill wherever you already keep it, instead of always using `~/.claude/skills`.

## 2026-10-12

- Published as a public repo with a one-line installer.
- judge: finds linked GitHub stacks first and reviews the whole stack. Offers `gh stack link` when the PRs are not linked yet. Local test runs check out the top PR's own branch instead of squashing the stack. Fixes carry up the stack with `gh stack rebase --upstack`.
- pr: reads each repo's changeset and PR title rules from its docs and CI, instead of a fixed list of repos.
- commit: finds the repo's own format and lint commands instead of assuming pnpm.
