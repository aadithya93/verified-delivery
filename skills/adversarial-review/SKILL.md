---
name: adversarial-review
description: >-
  Run a mandatory read-only pre-merge adversarial audit (Tier 1 single
  cross-model Carbon auditor or Tier 2 parallel specialists + judge), stop to
  present a plain-English Validity Report before editing, fix approved blockers
  and clean Low issues in a dedicated remediation commit, and automatically
  re-verify to APPROVE. Use on any non-trivial PR, bug fix, UI change, or
  post-rebase branch before merging.
---

# Adversarial Review Workflow

Run an independent, **read-only** adversarial audit before merging any
non-trivial PR, bug fix, UI/asset change, or post-rebase branch. Detailed
prompts, severity definitions, and templates live in
[references/audit-prompts.md](./references/audit-prompts.md).

## Step 1 — Pick Audit Tier

| Tier | When to Use | Setup |
| :--- | :--- | :--- |
| **Skip** | Typo, comment, or trivial copy-only change with zero logic, header, config, or asset impact | Run local build/tests only |
| **Tier 1** | Standard single-domain feature PR, bug fix, passive probe, or narrow refactor | 1 read-only cross-model auditor (`Gemini Carbon (High)` or distinct high-reasoning model) |
| **Tier 2** | High-risk PR touching auth/crypto, state machines, ingestion pipelines, migrations, Service Workers, CSP/security headers, UI redesigns/brand assets, or multi-domain changes | 3 parallel read-only specialists (`Security & Privacy`, `Correctness & State`, `Architecture & Visual`) + 1 `Judge` verdict |

**Execution mode:**
- If the user explicitly invoked `/swarm`, run the read-only auditor(s) as
  swarm worker(s) pinned to `Carbon` (never edit code from reviewer roles).
- Otherwise, invoke read-only `research` subagent(s) via `invoke_subagent` on
  `Gemini Carbon (High)` (or another high-reasoning model distinct from the
  implementation model). Do not start a swarm unprompted.

## Step 2 — Enforce the Read-Only Boundary

- Auditors inspect `git diff origin/main...HEAD`, touched files, directly
  affected callers/tests, and (for UI/brand PRs) signed-off visual assets.
- Auditors **never edit files**, run mutating commands, or commit changes.
- Require concrete `file:line` references, failure modes, and verdict
  (`APPROVE` or `REQUEST CHANGES`).

## Step 3 — Present Validity Report & Pause Before Editing

When an audit returns findings (especially `REQUEST CHANGES`), **STOP before
editing any code** (unless the user already explicitly pre-approved fixing the
findings in this turn) and present a concise, plain-English **Validity Report**:

- Group by severity (`C-*`, `H-*`, `M-*`, `L-*`).
- For each finding, state:
  - **ID & location** (`file:line`)
  - **Validity:** `Valid` or `False Positive` (with brief code evidence)
  - **Real-world impact** in everyday language (no unexplained jargon)
  - **Proposed fix & regression test** (flag cheap `L-*` cleanups worth doing
    now vs. deferring)
- Ask for explicit approval to proceed with the fixes.

## Step 4 — Remediate in a Dedicated Commit

After user approval:

1. Apply all approved blocker fixes (`C-*`, `H-*`, `M-*`) **plus** approved
   cheap `L-*` / non-blocking cleanups in **one dedicated commit**:
   `fix(<scope>): address PR #<N> audit findings (M-1..M-k, L-1..L-j)`
   (or `fix(<scope>): resolve adversarial audit findings (...)` pre-PR).
2. Re-run the full local verification gate (`typecheck && test && build`) with
   `0` errors and `0` failures.
3. For UI/asset changes, re-verify the built production bundle with real CSP
   headers across Light/Dark themes and desktop/mobile viewports.

## Step 5 — Mandatory Round 2 Re-Verification

- **Never merge directly after a remediation commit.** Re-run the read-only
  auditor (or Judge + affected specialists for Tier 2) against `git show HEAD`
  and `git diff origin/main...HEAD`.
- Also re-verify after rebasing onto an updated `main` if any conflict or
  behavior-touching overlap occurred.
- Every prior finding must be explicitly marked `FIXED` or `OPEN`, and the
  remediation diff itself must be checked for newly introduced regressions.
- Require **`Verdict: APPROVE`** with zero open `C-*`, `H-*`, or `M-*` findings
  before asking for final merge approval. Record any intentionally deferred
  `L-*` items in the PR body and fold them into the next planned PR.
