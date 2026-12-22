<!-- Pull request template for humoge7502/q-trust.
     The PR title must follow conventional commits (see CONTRIBUTING.md), e.g.
     "fix(inspector): dedupe AST+regex findings". Label the PR with exactly one of:
     feat / fix / security / perf / docs / chore / deps (+ major / minor for
     version bumps, or skip-changelog). Labels feed .github/release-drafter.yml. -->

## Overview

1. This PR fixes #<issue> / refs #<issue> / audit finding `QT-<nn>` (issue "Backend production-readiness audit").
2. This PR does the following: <!-- what changed and why, in one or two sentences -->
3. (For bug-fixing PRs only) The original bug occurred because: <!-- root cause -->

## Type of change

<!-- Check exactly one primary type; it should match the PR label. -->

- [ ] Bug fix (`fix`)
- [ ] New feature (`feat`)
- [ ] Security hardening (`security`) (reference the advisory; no exploit details here)
- [ ] Performance improvement (`perf`) (measured win)
- [ ] Documentation (`docs`)
- [ ] Maintenance (`chore` / `deps`)
- [ ] **Breaking change**: API, ABI, env var, on-chain schema, or storage layout change that needs migration (also apply the `major` label)

## Affected subsystems

- [ ] `contracts/` (Solidity, Foundry)
- [ ] `backend/` (Fastify API, relayer, indexer)
- [ ] `frontend/` (Next.js dashboard)
- [ ] `inspector/` (Python)
- [ ] `sdk/` (Python)
- [ ] `planner/` (GNN + RL, Python)
- [ ] `docs/` (mkdocs)
- [ ] `infra` (CI workflows, Docker, ops, deployment config)

## Essential Checklist

Please follow the [Workflow section of CONTRIBUTING.md](https://github.com/humoge7502/q-trust/blob/main/CONTRIBUTING.md#workflow-branches-commits-prs).

- [ ] I have referenced the issue(s) or audit finding this PR fixes on line 1 above, using `Closes #N` / `Refs #N`.
- [ ] I have checked the "Files changed" tab and confirmed the changes are what I want to make.
- [ ] The **PR title** follows conventional commits (`feat:`, `fix:`, `docs:`, `perf:`, `chore:`, ...), with a short, clear summary.
- [ ] I have applied one primary type label and declared the affected subsystems above.
- [ ] I have written tests for my code. Bug fixes include a regression test that fails on the old code.
- [ ] I have run the suites for every subsystem I touched (`./scripts/verify_all.sh` runs the full stack).
- [ ] Docs are updated for user-visible changes (`docs/`, README, docstrings), or N/A with a reason.
- [ ] Any measured claims (latency, throughput, tau, gas) cite a source: benchmark script/JSON, CI run, or notebook.
- [ ] I have assigned reviewers (or will comment "@reviewer PTAL"). See `.github/CODEOWNERS` and `.github/REVIEW_CHECKLIST.md`.
- [ ] (Contracts only) Storage layout is compatible: `contracts/scripts/check-storage-layout.sh` passes.
- [ ] (Contracts only) ABIs are regenerated with `scripts/generate_abis.py` and committed.

## Security

- [ ] No secrets, private keys, or API tokens committed (CI runs gitleaks and dev-key-guard).
- [ ] Auth, key handling, access control, rate limiting, input validation, and data exposure considered.

Security impact: <!-- describe, or "None" -->

## Breaking changes & migration

<!-- "None", or the migration path: env vars, API consumers, SDK users, contract upgrade/timelock steps. -->

## Proof that changes are correct

<!-- Paste test output and/or screenshots/videos. Delete sections that do not apply. -->

#### Test output

<!-- `cd contracts && forge test` / `cd backend && npm test` / `cd inspector && pytest` / etc. -->

#### Before the change

<!-- Output, screenshot, or video reproducing the bug or old behavior. N/A for new features. -->

#### After the change

<!-- Output, screenshot, or video showing the fixed or new behavior. -->

#### UI changes (desktop and mobile)

<!-- Screenshots for frontend changes, or N/A. -->

## PR Pointers

- Never force push once review has started. Add commits instead; they are squashed on merge.
- Branch from `main` and name the branch `feat/`, `fix/`, `docs/` or `chore/<short-slug>`.
- Keep the PR small and focused. Split large mixed changes.
- CI must be green before merge. If a check fails for a reason unrelated to your PR, say so in a comment and re-run it.
- Reviewers work through [`.github/REVIEW_CHECKLIST.md`](https://github.com/humoge7502/q-trust/blob/main/.github/REVIEW_CHECKLIST.md). Expect those items to be checked.
