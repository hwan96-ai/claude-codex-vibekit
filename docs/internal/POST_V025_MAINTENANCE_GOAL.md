# Post-v0.2.5 Optional Maintenance Goal

**Repository:** https://github.com/hwan96-ai/claude-codex-vibekit

## Context

v0.2.5 is released and public-ready. Latest tag should be `v0.2.5`. GitHub Release
`v0.2.5` should exist with `SHA256SUMS` attached. This is a **post-release optional
maintenance cycle**, not a release cycle.

## Global Rules

- No new tags.
- No new GitHub Releases.
- No force push.
- Use small, focused PRs.
- Do not mix unrelated changes in one PR.
- Use isolated `HOME` and `CLAUDE_HOME` for smoke/install tests — never mutate the
  real user `~/.claude`.
- If CI fails, stop and report the failed job and root cause only.
- If unexpected files change, stop and report.
- Prefer squash merge for focused PRs.
- After each merge, update local `main` before starting the next branch.
- If release-relevant files change (install/uninstall/doctor scripts, hooks under
  `.claude/`, anything referenced by `SHA256SUMS`), regenerate and verify
  `SHA256SUMS` in the same PR.
- Use superpowers skills for careful verification and small safe iterations.
- End the cycle with a compound-engineering-plugin review:
  https://github.com/EveryInc/compound-engineering-plugin

---

## Phase 0 — State Verification

Start from latest `main`:

```bash
git checkout main
git pull --ff-only origin main
git status --short
git log -5 --oneline
git tag --sort=-creatordate | head -10
gh release view v0.2.5 --json tagName,name,isDraft,isPrerelease,publishedAt,assets,url
```

Confirm:

- working tree is clean
- latest tag is `v0.2.5`
- GitHub Release `v0.2.5` exists, is **not** draft, **not** prerelease
- `SHA256SUMS` is attached as a release asset

If any check fails, **stop and report**.

---

## Phase 1 — Public-Facing Audit (No Edits)

Read-only verification that the published surface matches reality:

- README renders correctly on GitHub (badges, sections, code fences).
- Release page (`v0.2.5`) shows correct title, notes, assets.
- Install command in README is copy-pasteable and resolves to the right ref.
- All badges and links resolve; no 404s.
- Scan for stale wording (e.g. "release candidate", "v0.2.5-rc", commit-SHA pins
  that drift past the tag).
- Local checksum and smoke tests pass against current `main`:
  ```bash
  bash scripts/generate-checksums.sh --check
  bash tests/test-checksums.sh
  bash tests/smoke.sh
  bash tests/smoke-install.sh
  bash tests/test-auto-save.sh
  python3 tests/test-block-dangerous-git.py
  ```

No edits in Phase 1. Findings feed Phase 2 classification.

---

## Phase 2 — Backlog Classification

Inspect relevant files **before editing**. Classify each item as one of:

- **do now** — safe, scoped, validation path is clear
- **defer** — risky or unclear; report why
- **already covered** — no action needed
- **needs investigation** — requires a read-only probe PR-or-spike first

### Backlog

| # | Item                                          | Inspect                                                                 |
|---|-----------------------------------------------|-------------------------------------------------------------------------|
| 1 | Uninstall path anchoring                      | `uninstall.sh`, `uninstall.ps1` — how hook entries are matched/removed  |
| 2 | PowerShell helper DRY                         | `install.ps1`, `doctor.ps1` — `Get-BashPathCandidates`, `Test-BashSyntax` |
| 3 | CRLF-tolerant checksum test                   | `tests/test-checksums.sh`, `scripts/generate-checksums.sh`              |
| 4 | Hook tests as first-class CI jobs             | `.github/workflows/smoke-tests.yml`                                     |
| 5 | Release process / CLAUDE.md guardrails       | `CLAUDE.md`, `CONTRIBUTING.md`, `docs/internal/`                        |

Output the classification table (item / decision / branch / expected files /
validation commands / SHA256SUMS-required?) **before** opening any branch.

---

## Phase 3 — Execute Do-Now Items as Focused PRs

For each item classified **do now**, run the same loop:

1. Branch from fresh `main`.
2. Inspect target files.
3. Edit only expected files.
4. Validate locally (commands below per item).
5. Commit with `HWAN_AUTOSAVE_DISABLE=1` scoped to the commit invocation if
   autosave would otherwise produce noise during PR prep.
6. Push and open PR.
7. Wait for CI.
8. Squash merge **only if** CI passes and `mergeStateStatus` is `CLEAN` and
   changed files match the plan.
9. Delete the remote branch.
10. `git checkout main && git pull --ff-only origin main` before the next branch.

### Recommended Branches

| Item                                | Branch                                    | Commit Title                                                          |
|-------------------------------------|-------------------------------------------|-----------------------------------------------------------------------|
| Uninstall path anchoring            | `fix/uninstall-hook-removal-anchoring`    | `fix(uninstall): anchor hook cleanup to project script paths`        |
| PowerShell helper DRY               | `refactor/powershell-helper-dry`          | `refactor(powershell): deduplicate bash runtime helper logic`        |
| CRLF-tolerant checksum test         | `test/checksums-crlf-tolerance`           | `test(checksums): make checksum verification tolerant of CRLF checkouts` |
| Hook tests as first-class CI jobs   | `ci/hook-tests-first-class`               | `ci: run hook safety tests as first-class checks`                    |
| Release process guardrails          | `docs/release-process-guardrails`         | `docs: add release process guardrails from v0.2.5`                   |

### Per-Item Rules

**PR A — uninstall path anchoring**
- Match this project's hook entries by expected script path or parsed command
  structure, not broad substring needles.
- Preserve removal of this project's own hooks; never delete unrelated
  user-authored hooks.
- Keep Bash/PowerShell parity (`uninstall.sh`, `uninstall.ps1`).
- Release-relevant → regenerate and verify `SHA256SUMS` in the same PR.

**PR B — PowerShell helper DRY**
- No behavior change. Preserve Windows compatibility.
- Defer if extraction requires a new shared file that complicates install.
- If `install.ps1` / `doctor.ps1` change → update `SHA256SUMS`.

**PR C — CRLF-tolerant checksum test**
- Prefer hashing committed git blob contents over working-tree files for
  release-checksum verification; or detect CRLF checkout mismatch and print a
  clear diagnostic.
- Do not weaken release integrity. Linux behavior stays strict.

**PR D — hook tests as first-class CI jobs**
- Add explicit CI steps for `tests/test-auto-save.sh` and
  `tests/test-block-dangerous-git.py`. Add `tests/test-checksums.sh` only if
  stable across platforms (gate by Phase 1/PR C outcome).

**PR E — release process / CLAUDE.md guardrails**
- Concise process notes. No code changes. No unsupported claims. Capture:
  - start release / PR-prep from clean `main`
  - disable autosave during PR prep or scope `HWAN_AUTOSAVE_DISABLE` carefully
  - recover accidental autosave commits via `git reset --soft` + clean recommit
  - beware worktree behavior with `gh pr merge --delete-branch`
  - regenerate `SHA256SUMS` when release-relevant files change
  - verify README and CHANGELOG after tag creation
  - avoid commit-SHA pins that drift before tagging
  - treat Windows CRLF checksum mismatch as a known diagnostic, not a defect

---

## Phase 4 — Final Verification

After all selected PRs merge:

```bash
git checkout main
git pull --ff-only origin main
git status --short
git log -5 --oneline
git tag --sort=-creatordate | head -5
gh release view v0.2.5 --json tagName,name,isDraft,isPrerelease,publishedAt,assets,url
bash scripts/generate-checksums.sh --check
sha256sum -c SHA256SUMS    # unless CRLF-tolerant test supersedes on Windows
bash tests/test-checksums.sh
bash tests/smoke.sh
bash tests/smoke-install.sh
bash tests/test-auto-save.sh
python3 tests/test-block-dangerous-git.py
```

Confirm:

- latest tag is still `v0.2.5`
- no new tag was created
- no new GitHub Release was created
- `v0.2.5` release remains intact (assets unchanged, not draft, not prerelease)
- working tree is clean
- repository remains public-ready

---

## Phase 5 — Compound Review

Use the compound-engineering-plugin process
(https://github.com/EveryInc/compound-engineering-plugin) to produce:

1. What changed
2. What was deferred and why
3. Mistakes or near misses
4. Root causes
5. New guardrails
6. Next-cycle checklist
7. Automation opportunities
8. Remaining backlog

---

## Final Report

1. Initial state verification
2. Phase 2 classification table
3. PRs created and merged
4. Files changed by each PR
5. Validation results
6. Final `main` HEAD
7. Tag / release status
8. Public-ready verdict
9. Compound lessons learned
10. Remaining optional backlog
