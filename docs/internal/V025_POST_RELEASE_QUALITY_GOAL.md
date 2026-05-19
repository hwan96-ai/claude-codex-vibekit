# v0.2.5 Post-Release Quality Goal

## Context

Repository:
https://github.com/hwan96-ai/claude-codex-vibekit

v0.2.5 has been released.

Known expected state:
- main HEAD should be around d5873bd or later.
- latest tag should be v0.2.5.
- GitHub Release should exist:
  https://github.com/hwan96-ai/claude-codex-vibekit/releases/tag/v0.2.5
- SHA256SUMS should be attached to the release.
- README, README.ko, CHANGELOG, INSTALLATION, and SECURITY should reflect v0.2.5 as the current release.
- CI was green after release cleanup.

Do not assume the state. Verify it.

## Global Rules

- Do not create a new tag.
- Do not create a GitHub Release.
- Do not force push.
- Do not make broad rewrites.
- Do not mix unrelated changes in one commit.
- Use small branches and PRs.
- Prefer squash merge for focused PRs.
- Always verify changed files before committing.
- Keep HWAN_AUTOSAVE_DISABLE=1 scoped only to git commit commands if needed.
- Use isolated HOME and CLAUDE_HOME for install and smoke tests.
- Never mutate the real user ~/.claude during tests.
- If CI fails, stop and report the root cause only.
- If unexpected files change, stop and report.
- If GitHub CLI or network operations fail, report clearly and do not invent results.

## External Review Methods

Use superpowers where appropriate:
https://github.com/obra/superpowers

Use superpowers for:
- careful verification before edits
- test-first thinking
- small safe iterations
- final review discipline

At the very end, use the compound-engineering-plugin review process:
https://github.com/EveryInc/compound-engineering-plugin

The compound step is required. Use it to prevent repeated mistakes from this release cycle.

## Phase 0 — State Verification

Start from clean main.

Run:
- git checkout main
- git pull --ff-only origin main
- git status --short
- git log -5 --oneline
- git tag --sort=-creatordate | head -10
- gh release view v0.2.5 --json tagName,name,isDraft,isPrerelease,publishedAt,assets,url

Confirm:
- working tree is clean
- latest tag is v0.2.5
- v0.2.5 tag exists remotely
- GitHub Release exists
- release is not draft
- SHA256SUMS is attached
- main is up to date

If any check fails, stop and report.

## Phase 1 — Public-Facing Verification Only

Do not edit anything in this phase.

Verify public-facing repository state after v0.2.5.

Check:

1. README rendering
- rendered README looks correct
- headings render correctly
- badges are valid
- local links work
- README.ko link works
- LICENSE link works
- CHANGELOG and docs links work
- command examples render correctly
- no live release-candidate wording remains

2. Release page
- v0.2.5 release exists
- not draft
- not prerelease unless intentionally configured
- release notes do not say tag not yet cut
- SHA256SUMS asset exists
- tag points to the intended release commit
- no production-readiness overclaim

3. Install command copy-paste check
- clone URL is exactly:
  https://github.com/hwan96-ai/claude-codex-vibekit.git
- Bash install examples are valid
- PowerShell install examples are valid
- ./script.sh examples point to executable files
- --mode examples match install.sh and install.ps1
- --scope examples match install.sh and install.ps1
- Codex prompt scope behavior is accurately documented

4. Badge, link, and asset check
- badges
- local docs links
- release URL
- SHA256SUMS release asset
- docs/assets references if any
- README.ko link
- LICENSE reference
- external credit links if feasible:
  - gstack
  - BMAD
  - superpowers
  - compound-engineering-plugin
  - andrej-karpathy-skills

5. Stale wording scan

Search README.md, README.ko.md, CHANGELOG.md, docs, CONTRIBUTING.md, and ROADMAP.md for:
- tag not yet cut
- not tagged yet
- latest tagged release is still v0.2.4
- Release candidate verification
- git checkout v0.2.4
- git checkout v0.2.1
- YOUR-USERNAME
- production-ready
- secure by default
- ready to use
- v0.1.x is stabilizing
- new in v0.1.1

Classify remaining matches as:
- OK historical
- OK anti-overclaim guidance
- needs fix
- broken public wording

6. Validation commands

Run:
- bash scripts/generate-checksums.sh --check
- sha256sum -c SHA256SUMS
- bash tests/test-checksums.sh
- bash tests/smoke.sh
- bash tests/smoke-install.sh
- bash tests/test-auto-save.sh
- python3 tests/test-block-dangerous-git.py

If Phase 1 finds issues, stop and report:
- issue
- evidence
- severity
- recommended PR split

If Phase 1 is clean, proceed to Phase 2.

## Phase 2 — P2 Improvement Planning

Plan first. Do not edit yet.

Known P2 candidates:
1. Add or confirm test coverage for HWAN_AUTOSAVE_MAX_FILES.
2. Add or confirm test coverage for HWAN_AUTOSAVE_ALLOW_DELETIONS.
3. Add malformed payload JSON test coverage for auto-save-payload.py.
4. Add or confirm push --mirror and push --prune tests.
5. Path-anchor uninstall settings.json hook removal.
6. DRY duplicated PowerShell helpers:
   - Get-BashPathCandidates
   - Test-BashSyntax
7. Docs sweep for stale or confusing examples.

For each item classify:
- do now
- defer
- already covered
- needs separate investigation

Recommended PR split:
- PR A: tests-only coverage improvements
- PR B: uninstall needle path anchoring
- PR C: PowerShell helper DRY
- PR D: docs sweep if public wording issues remain

Do not combine unrelated changes.

## Phase 3 — PR A: P2 Test Coverage

Only proceed if Phase 2 says it is safe.

Branch:
test/p2-hook-coverage

Goal:
Add focused regression tests only. Avoid behavior changes unless a test reveals a real bug.

Candidate tests:
- HWAN_AUTOSAVE_MAX_FILES default and override behavior
- HWAN_AUTOSAVE_ALLOW_DELETIONS deletion refusal and opt-in behavior
- malformed payload JSON handling in auto-save-payload.py
- confirm push --mirror and push --prune coverage
- confirm normal non-destructive push remains allowed
- confirm malformed git -c coverage

Validation:
- bash tests/test-auto-save.sh
- python3 tests/test-block-dangerous-git.py
- bash tests/smoke.sh
- bash tests/smoke-install.sh
- python3 -m py_compile .claude/hooks/block-dangerous-git.py .claude/hooks/auto-save-payload.py tests/test-block-dangerous-git.py

If a real bug is found, stop and report before fixing.

If tests-only and clean:
- commit
- push branch
- create PR
- wait for CI
- if CI passes and mergeStateStatus is CLEAN, squash merge
- delete branch
- update local main

Commit title:
test(hooks): add P2 regression coverage for autosave and git safety

## Phase 4 — PR B: Uninstall Needle Path Anchoring

Branch:
fix/uninstall-hook-removal-anchoring

Goal:
Make uninstall cleanup safer by matching this project’s hook entries by expected script path or parsed command structure instead of broad substring needles.

Rules:
- Preserve removal of this project’s own hook entries.
- Do not delete user-authored hooks that merely contain similar filenames elsewhere.
- Keep Bash and PowerShell parity:
  - uninstall.sh
  - uninstall.ps1
- Add tests if practical.
- If uninstall.sh or uninstall.ps1 changes, SHA256SUMS must be regenerated and verified before merge.

Validation:
- bash -n uninstall.sh
- PowerShell parse check if pwsh works
- bash tests/smoke-install.sh
- bash tests/smoke.sh
- bash scripts/generate-checksums.sh --check or regenerate SHA256SUMS if release-relevant files changed
- sha256sum -c SHA256SUMS if SHA256SUMS changes

If clean:
- commit
- push branch
- create PR
- wait for CI
- squash merge only if clean

Commit title:
fix(uninstall): anchor hook cleanup to project script paths

## Phase 5 — PR C: PowerShell Helper DRY

Branch:
refactor/powershell-helper-dry

Goal:
Reduce duplication for PowerShell helper logic only if safe.

Targets:
- Get-BashPathCandidates
- Test-BashSyntax
- duplicated helper logic between install.ps1 and doctor.ps1

Rules:
- No behavior change.
- Preserve Windows compatibility.
- If extracting a shared helper file increases installation complexity or changes runtime assumptions, stop and recommend deferring.
- If install.ps1 or doctor.ps1 changes, update and verify SHA256SUMS.

Validation:
- PowerShell parse check if pwsh works
- Windows CI must pass
- bash scripts/generate-checksums.sh --check or regenerate SHA256SUMS if release-relevant files changed
- smoke tests

If clean:
- commit
- push branch
- create PR
- wait for CI
- squash merge only if clean

Commit title:
refactor(powershell): deduplicate bash runtime helper logic

## Phase 6 — PR D: Docs Sweep

Branch:
docs/post-v025-sweep

Goal:
Fix only clear documentation issues found in Phase 1 or Phase 2.

Allowed:
- stale examples
- broken links
- unclear install wording
- outdated version references
- overclaiming language
- missing limitations

Not allowed:
- broad marketing rewrite
- unsupported claims
- production-ready claims
- code behavior changes

Validation:
- stale phrase scan
- link/path existence checks
- smoke tests if docs mention commands

If clean:
- commit
- push branch
- create PR
- wait for CI
- squash merge only if clean

Commit title:
docs: clean up post-v0.2.5 release wording

## Phase 7 — Final Public-Ready Verification

After all selected PRs merge, run no-edit verification:

- git checkout main
- git pull --ff-only origin main
- git status --short
- latest tag is still v0.2.5 unless intentionally changed
- GitHub Release v0.2.5 still exists
- SHA256SUMS verifies
- README renders accurately
- release page is accurate
- install commands are copy-pasteable
- badges, links, and assets are valid
- tests pass

Output:
- Public-ready: yes/no
- Remaining optional follow-ups
- Any risks before sharing externally

## Phase 8 — Compound Review and Lessons Learned

Use the compound-engineering-plugin process:
https://github.com/EveryInc/compound-engineering-plugin

Review the full execution-review cycle, including:
- worktree state confusion
- uncommitted patch lost across session or worktree cleanup
- autosave commits firing during edits
- README candidate commit pin drift
- SHA256SUMS lag after release-relevant file changes
- executable bit mismatch causing Ubuntu CI failure
- release notes containing stale tag-not-cut wording
- CI passing locally but failing remotely
- wording becoming stale after subsequent merges

Produce:
1. mistakes and near-misses
2. root causes
3. preventive guardrails
4. checklist for the next release
5. suggested repository automation improvements
6. suggested CLAUDE.md or command prompt improvements
7. what should be done differently next time

Do not just summarize. Convert lessons into actionable process changes.

## Final Overall Report

Report:
1. initial public-facing audit result
2. PRs created and merged
3. final validation result
4. release status
5. public-ready verdict
6. compound lessons learned
7. remaining optional backlog
8. whether any tag or release was created during this task
