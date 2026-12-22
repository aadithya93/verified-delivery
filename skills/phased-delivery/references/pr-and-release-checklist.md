# PR, Probe & Release Checklist

Use these checklists when running empirical probes, packaging PRs, and gating
production database migrations or deployments.

## Passive Probe Checklist (Phase 0 / Discovery)

Verify every item before running a probe against an undocumented or live API:

- [ ] **Read-only allowlist:** Only explicitly allowlisted read operations can
  execute (no mutating commands or write endpoints).
- [ ] **Safety precondition gate:** Fail closed before reading telemetry or
  opening streams if unexpected privileges, owner roles, or control keys are
  detected.
- [ ] **No credentials in CLI flags or Git:** Prompt interactively (masked) for
  secrets locally, reject credential CLI flags, and hold tokens strictly in RAM.
- [ ] **Session revocation:** Revoke temporary sessions in a `finally` block
  where the upstream API supports logout/revocation.
- [ ] **Bounded state:** Store diagnostic observations in a capped RAM ring
  buffer (or short-TTL encrypted store) with explicit expiry and deterministic
  scrub on expiry, circuit-break, or re-auth.
- [ ] **Multi-layer redaction:** Strip PII, emails, UUIDs, account IDs, raw
  coordinates, tokens, and raw upstream error strings from stdout, stderr, and
  logs.
- [ ] **Zero permanent writes:** Never persist probe payloads to production
  tables.
- [ ] **Doc cross-check & capture sequence:** Cross-verify observed fields
  against public docs/forums and provide an exact numbered capture sequence for
  live validation.
- [ ] **Removal plan:** Record the exact endpoint/flag to delete once the real
  feature PR lands.

## Pre-PR Verification Checklist

Complete before marking a PR ready for merge:

- [ ] **Scope clean:** Diff contains only changes for this phase/fix; any
  temporary probe code superseded by this PR is deleted; no design/handoff docs
  committed to Git unless explicitly requested.
- [ ] **No secrets or personal IDs:** Confirmed zero credentials, tokens,
  personal UUIDs, or raw sensitive coordinates in tracked files.
- [ ] **Strict typecheck green:** Every tsconfig/target passes with `0` errors.
- [ ] **Offline tests green:** Full test suite passes deterministically offline;
  every bug fix includes a targeted regression test reproducing the original
  failure mode.
- [ ] **Production build green:** Build succeeds cleanly; generated assets
  (if any) match source generator output and raw source masters are excluded
  from the served output directory.
- [ ] **Security headers, CSP & UI copy:** Verified API responses carry
  appropriate headers (`Cache-Control: no-store`, strict CSP), UI uses zero
  inline `<script>`, inline `style={{}}`, or raw HTML injection, and user-facing
  copy exposes zero internal jargon.
- [ ] **Browser & mobile PWA check (UI changes):** Production build served with
  real headers/CSP inspected in both Light and Dark themes on desktop and
  mobile viewports: zero console/worker/CSP/network errors, zero silent mobile
  regressions, signed-off assets matched verbatim, WCAG AA contrast (`>= 4.5:1`),
  and `>= 44px` tap targets.
- [ ] **Adversarial review closed:** Completed via `adversarial-review` —
  Validity Report approved, valid blockers (and cheap `L-*` cleanups) fixed in
  a dedicated remediation commit, and Round 2 re-verification returned `APPROVE`
  (any deferred `L-*` items explicitly logged).

## Structured PR Description Template

```markdown
## Summary
Brief statement of what this PR ships and how it fits into the phased roadmap.

### Changes
- **<Subsystem A> (`path/to/file`, `path/to/other`):** Concrete behavior,
  invariants, and edge-case guards.
- **<Subsystem B> (`path/to/file`):** Concrete behavior, limits, and API/UI
  contract changes.
- **Tests (`tests/<name>.test.ts`):** New unit, integration, and regression
  coverage added.

## Verification
- `<typecheck command>` — `0` errors
- `<test command>` — `X/X` passed across `Y` suites (`0` failed)
- `<build command>` — clean build (note bundle/asset checks if applicable)
- **Browser check (if UI changed):** Production bundle + real CSP checked on
  Light/Dark & desktop/mobile — zero console/worker/CSP errors.
- **Adversarial review:** Tier `<1|2>` (`<model(s)>`) — Verdict: **`APPROVE`**
  (findings remediated in `<short-sha>`, Round 2 re-verified).
- **Deferred follow-ups (if any):** `L-*` items logged for next planned PR.

### Guardrails
- Zero secrets, personal identifiers, or raw sensitive coordinates in Git, logs,
  public APIs, or unencrypted persistent storage.
- Strict CSP (`script-src 'self'`), `Cache-Control: no-store`, and input/method
  guards preserved.
- No mutating SQL or destructive operations executed against live production.

### User-Visible Impact & Deploy Note
- **Visible UI changes:** State clearly what changes (or confirm none).
- **Manual steps:** None / list secrets, cache clear, or hard refresh steps.
- **HOLD MERGE/DEPLOY (when gated):**
  1. Confirm remote DB backup exists.
  2. Review and approve dry-run `SELECT` output for `<migration.sql>`.
  3. Apply out-of-band secret/config bindings: `<VAR_NAMES>`.
```

## Production Migration & Data Repair Protocol

Never run mutating SQL, destructive schema rebuilds, or backfills against a
live production database automatically. Follow these four steps in order:

1. **Backup plan first:** Confirm how the production database will be backed up
   (snapshot/export/time-travel bookmark) before any mutation is attempted.
2. **Read-only dry-run checks:** Write and review read-only `SELECT` queries
   that quantify the exact rows affected and verify preconditions (expected row
   counts, zero unexpected NULLs or constraint violations).
3. **Manual, guarded, idempotent script:** Place data-repair SQL in a dedicated
   script under `scripts/` (never auto-run at deploy/startup) guarded so running
   it twice is a safe no-op.
4. **Explicit human sign-off:** Pause and present the backup step, dry-run
   results, exact migration/script path, and any out-of-band secret bindings.
   Proceed only after explicit user approval.

For bugs discovered in live data pipelines, prefer **forward-only fixes** plus
defensive read-time filters so historical rows remain untouched unless the user
explicitly approves a repair script.
