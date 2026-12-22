---
name: phased-delivery
description: >-
  End-to-end phased software delivery workflow combining upfront design alignment,
  read-only empirical probes before building against unknown APIs, isolated branch
  or parallel worktree execution, fail-closed security/privacy and offline
  regression testing, adversarial review delegation, production-bundle browser
  verification, external doc handoffs, and explicit approval gates before
  migrations or deploys. Use when starting a new project, planning or building
  a multi-phase feature, or gating production data changes.
---

# Phased Delivery Workflow

Execute multi-phase engineering work through a repeatable seven-stage loop that
surfaces unknowns empirically, enforces fail-closed security and privacy defaults,
and requires independent adversarial verification before merge and deploy.

```text
1. Align & Decompose
   -> 2. Probe Unknowns First
   -> 3. Isolate & Parallelize Safely
   -> 4. Build Fail-Closed & Test Offline
   -> 5. Adversarial Review & Re-Verify (delegates to adversarial-review)
   -> 6. Verify Production Bundle (UI & Mobile PWA)
   -> 7. Gate Release, Deploy & Update External Docs
```

## Stage 1 — Align & Decompose Before Coding

- **Align upfront:** Before writing code for a new phase, visual redesign, or
  architectural change, confirm scope, non-goals, privacy/cost constraints,
  intended product tone (e.g., personal milestones vs. competitive metrics),
  and UX trade-offs via focused Q&A (or suggest `/grill-me`).
- **Verify current `main` first:** When starting a fix or follow-up phase from
  logs or older reports, check `origin/main` first to separate already-fixed
  issues from genuinely open ones.
- **Vertical phase slicing:** Break large efforts into small, independently
  deployable phases rather than monolithic branches:
  - `Stage 00`: minimal scaffold, split strict typechecks, CSP headers, offline
    test harness, and deploy config.
  - `Phase 0`: read-only empirical probe against unknown external systems.
  - `Phase 1..N`: focused vertical PRs. When a phase grows large, split it into
    separate PRs (e.g., hygiene/data fixes, core backend + API, UI/charts).
- **Track deferred polish:** Record non-blocking `Low` items from prior PRs and
  fold them into the next planned PR so small debts do not linger.

## Stage 2 — Probe Unknowns First

- **Never build production schemas on guesses:** When integrating undocumented
  third-party APIs, streaming protocols, binary payloads, or hardware feeds,
  verify real behavior before designing decoders, migrations, or UI.
- **Ship a read-only, fail-closed probe first:**
  - Prefer a local interactive CLI script or a temporary admin-only diagnostic
    endpoint (see [references/pr-and-release-checklist.md](./references/pr-and-release-checklist.md)
    for the full Passive Probe Checklist).
  - Restrict outbound calls to an explicit read-only operation allowlist and
    assert safety preconditions before reading payloads.
  - Hold observed data strictly in bounded RAM with a short TTL and multi-layer
    PII/secret redaction. Never write probe data to logs or persistent tables.
- **Cross-verify with public docs & forums:** While waiting on live probe
  observations, check public API docs or community references in parallel so
  you can cross-check observed fields against documented behavior.
- **Give an exact live capture sequence:** When the user needs to trigger a
  real-world test (e.g., toggling state, switching profiles, triggering a
  device event), write out a numbered sequence specifying *when* to capture the
  output and *what* confirms success.
- **Mandatory cleanup:** Delete temporary probe endpoints, diagnostic flags,
  and probe-only test hooks in the same PR that ships the production feature.

## Stage 3 — Isolate & Parallelize Safely

- **Branch or worktree isolation:** Cut a dedicated branch off `origin/main`
  (`feat/<phase>-<topic>`, `fix/<scope>-<topic>`, or `chore/<topic>`).
- **Parallel PRs via separate worktrees:** When running concurrent efforts
  (e.g., PR A hygiene/bugfixes alongside PR B feature work), place each in its
  own isolated git worktree so edits and builds cannot collide. Sequence merges
  cleanly: merge PR A -> rebase PR B onto updated `main` -> re-run full local
  gate and adversarial re-verification before merging PR B.
- **Two-commit rhythm:** Keep core implementation + tests in the first commit
  and audit remediation in a dedicated follow-up commit
  (`fix(<scope>): address PR #<N> audit findings (M-1..M-k, L-1..L-j)`).

## Stage 4 — Build Fail-Closed & Test Offline

### Fail-Closed Defaults

- Enforce auth and RBAC on every non-public route; return explicit HTTP `405`
  with `Allow` for unsupported methods.
- Enforce bounded request body sizes (`413`), strict input validation (`400`),
  and `Cache-Control: no-store` on authenticated API responses.
- Keep Content-Security-Policy strict: zero inline `<script>`, zero inline
  `style={{}}`, and zero raw HTML injection. Set explicit
  `default-src 'none'; frame-ancestors 'none'` on JSON API responses where
  applicable.
- For outbound HTTP calls, validate origins against explicit SSRF allowlists,
  use `redirect: "manual"` with a fail-closed `3xx`/opaque-redirect check
  (cancelling response bodies without echoing `Location`), and enforce request
  timeouts. Bind global `fetch` safely on runtimes that require receiver binding.

### Privacy & Data Minimization

- Never commit secrets, personal identifiers, credentials, or raw sensitive
  coordinates to Git, logs, or unencrypted persistent storage.
- Store transient sensitive state encrypted (with explicit AAD/context binding)
  or in bounded RAM with explicit TTLs. Wipe sensitive in-memory and local
  client state deterministically on logout, lock, expiry, rotation, or error
  circuit-breaks.
- Sync lock/logout wipes across open tabs and return `Clear-Site-Data` on
  explicit logout endpoints where supported.

### Offline-First Testing & Asset Hygiene

- **Deterministic offline tests:** Use in-memory DB/runtime shims and local
  loopback servers so the full suite runs cleanly offline.
- **Bug-fix regression rule:** Every production bug fix MUST include a
  targeted regression test reproducing the exact runtime, protocol, state, or
  bundler failure contract before merging.
- **Asset & build hygiene:** Keep source masters outside served public
  directories, generate derived static/brand assets via a deterministic script,
  and verify build-output parity (matching hashes, zero leaked master files).

### Local Verification Gate

Run all three gates before opening a PR **and** again after every remediation
commit or rebase:

1. Strict typecheck across every project target/tsconfig (`0` errors).
2. Full automated test suite (`0` failures).
3. Production build (`0` errors; inspect emitted bundle/assets when relevant).

## Stage 5 — Adversarial Review & Re-Verify

Delegate pre-merge review directly to the bundled **`adversarial-review`**
skill (`../adversarial-review/SKILL.md`), preserving both mandatory gates:

1. **Read-only audit** (Tier 1 single cross-model auditor or Tier 2 parallel
   specialists + Judge).
2. **Validity Report pause** before editing any code (explain findings and
   real-world impact in plain English; wait for approval).
3. **Dedicated remediation commit** + full local gate re-run + **mandatory
   Round 2 re-verification** to `Verdict: APPROVE`.

## Stage 6 — Verify Production Bundle (UI & Mobile PWA)

For any change touching UI, CSS, icons, workers, charts, maps, or caching:

- Serve the **built production bundle** with production security headers/CSP.
- Inspect in a real browser across **Light and Dark themes** and **desktop and
  mobile viewports** (confirm zero silent mobile/PWA regressions such as
  dropped wordmarks, labels, or nav controls).
- Confirm signed-off visual assets/previews match verbatim, zero console/worker
  errors, zero CSP violations, zero unexpected failed requests, WCAG AA contrast
  (`>= 4.5:1`), and `>= 44px` interactive touch targets.

## Stage 7 — Gate Release, Deploy & Update External Docs

Follow [references/pr-and-release-checklist.md](./references/pr-and-release-checklist.md)
for the PR template and release checklist.

- **Strict sequence:** `Open PR -> Audit -> Approve -> Merge -> Sync local main -> Deploy`.
  Never deploy uncommitted or unmerged code to production.
- **Upfront impact summary:** State what visible UI changes the user will (or
  will not) notice, any manual steps (secrets, cache clear, hard refresh), and
  whether data fixes are forward-only or retroactive.
- **External docs only:** Never commit design specs, execution checklists, or
  handoff docs to Git unless explicitly requested. Update the project's
  external doc checklist/handoff tab after shipping and close with concise
  "What's next" options.
- **Hard-stop human approval gates** (never auto-execute):
  - Production DB migrations or data repairs (backup plan + read-only dry-run
    `SELECT` checks first; ship manual idempotent repair scripts only).
  - Merging PRs requiring out-of-band secret or configuration bindings.
  - Historical data mutation (default to forward-only fixes + read filters).
