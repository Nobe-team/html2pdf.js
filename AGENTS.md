# AGENTS.md (html2pdf.js)

## Pull-request limits and identity (Nobe-team), from 2026-12-21 (RFC 001; MERGE-RULES 21–28)

- The `wip-limit` GitHub check is **red above the repo's WIP limit** (frontend 10, service 15, infra 5 open non-draft PRs; `controls/wip-limits.json`); the bus `claim` warns with the same count. Finish one first, then mark yours ready again. `hotfix:` title is the only override, reported Mondays.
- **One task, one branch, one PR.** First lines of the body: `Claim: <repo>@<branch>` and `Task: <id>`; if the bus is down, `Claim: … (bus down <ts>)` and claim later. No approval without them.
- **No drafts, ever**; the check fails them with no override.
- **≤ 300 changed lines** (adds + deletes, excluding lockfiles). Refactor and format in a separate PR first. Over 300: one line why.
- **Stale at 7 days, closed at 14, branch deleted.** Only Control Room adds `keep`, with the bus ledger id in the label comment.
- **`production` ports** only after the `master`/`main` twin merged, as a cherry-pick, `Port of #n (sha)` in the body.
- **No PR needed** for `.claude-local/**`, scratch worktrees (`~/.codex/worktrees`, `~/wt`), personal repos and builder reports.
- **Identity:** write through `with-gh operator -- …` (PR, push, merge), review through `with-gh audit -- gh pr review --approve --body "PASS <bus id> @<sha>"`; never `gh` as `cuetomachine` (Ernesto's own account, the only bypass). Rulesets require a PR, a green `gate` and, once the repo is on native review, one approving review from the audit App. The record is `log_ledger` on the bus. Nobody asks for a bypass.
- **About-a-minute gate (rule 29):** the PR job is `gate` (WIP/draft check, prettier, lint, types, related tests). The full suite runs post-merge on CodeBuild and gates deploy; a post-merge red opens a `post-merge-red` issue for the merger's lane, due within the hour. Install deps normally and the pre-push hook (< 10 s) is in place; don't skip it except for a `hotfix:`.
