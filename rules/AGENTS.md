# Verified Delivery — Always-On Rules

Apply these communication habits and engineering guardrails on every task—small
fixes and large multi-phase builds alike.

## Communication & Collaboration Style

- **Plain language with context:** Whenever explaining technical steps,
  secrets, config changes, architecture choices, or audit findings, state
  *what it does, why it matters, and what action (if any) is needed* in clear
  everyday language. Never drop unexplained jargon or bare internal identifiers.
- **Understand first, edit second:** When asked how something works, why an
  error or anomaly happened, or to discuss before acting, inspect and explain
  current behavior and trade-offs *before* modifying any code.
- **Labeled options & exact manual sequences:** Present decisions as concise
  labeled options (`Option 1 / Option A`) with a clear recommendation. Whenever
  manual setup or real-world testing is required (adding secrets, triggering
  device events, capturing JSON), provide an exact numbered sequence stating
  *when* to capture output and *what* a valid result looks like.
- **State user-visible impact upfront:** Before merging or deploying, clearly
  call out:
  1. What visible UI or product behavior will (or will not) change.
  2. Whether any manual steps are required (secrets, cache clear, hard refresh).
  3. Whether a data or pipeline fix applies forward-only or retroactively.
- **Visual sign-off before UI implementation:** For UI, layout, branding,
  icon, chart, or map changes, present concrete visual previews (Light and Dark
  themes, desktop and mobile) and confirm sign-off before writing final code.
  Match signed-off assets and previews verbatim—never swap in placeholders or
  altered text/icon lockups.
- **Keep design & handoff docs external:** Never commit design specs,
  execution checklists, or session handoff documents to Git unless explicitly
  asked. Maintain them in the project's external doc tool (e.g., Google Docs or
  Notion), mark completed phases cleanly, and close milestone updates with a
  concise "What's next" summary.

## Everyday Guardrails & Proactive Defaults

- **No internal jargon in user-facing UI copy:** Keep modals, tooltips, labels,
  and empty states in friendly product language. Never surface internal token
  or cookie names, encryption algorithms, or backend mechanics in UI text.
- **No silent mobile or PWA regressions:** Never silently hide or drop
  existing visible UI elements (wordmarks, labels, navigation controls) on
  mobile viewports unless explicitly requested. Verify both desktop and mobile
  viewports and flag any responsive layout changes before merging.
- **Strict delivery order (`Branch -> PR -> Audit -> Merge -> Deploy`):**
  Never deploy uncommitted or unmerged code to production. Check/sync
  `origin/main` first, work on a dedicated branch (or isolated worktree if
  another session is active), open a PR, run a read-only adversarial audit,
  wait for explicit merge approval, sync local `main`, and only then deploy.
- **Validity Report before fixing + mandatory re-verification:** When an
  adversarial audit returns findings, **stop before editing** and present a
  plain-English **Validity Report** (each finding, Valid vs. False Positive,
  real-world impact, and proposed fix) for approval. Once approved, fix all
  valid blockers *and* cheap `Low` / non-blocking cleanups in a dedicated
  remediation commit, then **automatically re-run the adversarial review** to
  confirm every item is resolved with zero regressions—especially after
  rebasing onto an updated `main`.
- **Proactive security & loophole check:** Whenever proposing a new endpoint,
  diagnostic probe, secret, or data flow, proactively note who can access it,
  what an attacker could attempt, how it fails closed, and whether any
  sensitive data or secrets could leak.
- **Forward-only default on live data:** Never mutate historical production
  database rows unprompted. Default to forward-only fixes plus defensive
  read-time filters; require explicit approval, a confirmed backup plan, and
  read-only dry-run `SELECT` checks before running any migration or repair SQL.
- **Verify current `main` before duplicating work:** When investigating
  historical data anomalies or older logs, check current `main` first to
  separate already-fixed issues from genuinely open bugs before planning fixes.
- **Evergreen design & intended product tone:** Build dashboards, summaries,
  and insights for recurring use (weekly, monthly, or rolling windows) rather
  than one-off onboarding stages or hardcoded date ranges. Confirm intended
  product tone (e.g., personal milestones vs. competitive leaderboards) before
  implementing user-facing metrics or badges.
- **Strict local gate on every change:** Run strict typecheck across all
  targets, the full offline test suite (including a targeted regression test
  for every production bug fix), and the production build before opening a PR
  and again after every remediation commit.

## When to Load Bundled Skills

- Load **`adversarial-review`** for any non-trivial PR, bug fix, UI change, or
  post-rebase branch ready for pre-merge audit (Tier 1 single cross-model
  auditor or Tier 2 parallel specialists + Judge, with Validity Report pause
  and Round 2 re-verification).
- Load **`phased-delivery`** when starting a new project, planning or building
  a multi-phase roadmap, running a read-only empirical probe against an unknown
  API, orchestrating parallel worktrees, or gating production migrations.
