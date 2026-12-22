# Adversarial Audit Prompts & Templates

Reference material for the `adversarial-review` skill: tier selection, severity
rubric, Validity Report format, Tier 1 and Tier 2 read-only prompt templates,
and Round 2 re-verification rules.

## Severity Rubric & Merge Policy

| Prefix | Severity | Examples | Merge Policy |
| :--- | :--- | :--- | :--- |
| `C-*` | **Critical** | Auth/RBAC bypass, secret/credential leak, remote code execution, irreversible data loss | **Blocker** — must fix and re-verify before merge |
| `H-*` | **High** | SSRF, XSS/CSP break, unencrypted sensitive data at rest, race causing state corruption | **Blocker** — must fix and re-verify before merge |
| `M-*` | **Medium** | Missing `405`/`413`/`400` guard, cache-invalidation gap, missing edge-case clamp, incomplete wipe on lock/logout, mobile/PWA UI regression | **Blocker** — must fix and re-verify before merge |
| `L-*` | **Low** | Non-security polish, minor dead code, test assertion hardening, copy clarity | Fix in remediation commit when cheap; otherwise log explicitly in PR body and fold into next planned PR |

Every finding must cite:

- Exact file path and line range (`file:line`).
- Concrete failure mode or exploit path.
- Minimal recommended fix and matching regression test.

## Plain-English Validity Report Template

Present this after Round 1 returns findings, and wait for approval before
editing code:

```markdown
### Adversarial Audit — Validity Report (`<branch / PR #N>`)
**Verdict:** `REQUEST CHANGES` | **Auditors:** `<tier & model(s)>`

| ID | Severity | Location | Valid? | Plain-English Impact | Proposed Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `M-1` | Medium | `path/file.ts:42` | Valid | What breaks for a user or attacker | Concise fix + test |
| `L-1` | Low | `path/file.ts:98` | Valid | Minor issue / cleanup | Include now (cheap) |
| `M-2` | Medium | `path/other.ts:15` | False Positive | Why the cited path cannot happen | No change (evidence) |

**Will any user-visible behavior change from these fixes?**
- State clearly what changes (or confirm zero visible change).

Reply to approve fixing the valid items (and confirm whether to include `L-*`
cleanups), after which I will commit them separately and re-run the review.
```

## Tier 1 Subagent Invocation Template

Invoke a single read-only `research` subagent:

- **`TypeName`:** `"research"`
- **`Model`:** `"Gemini Carbon (High)"` (or another high-reasoning model distinct
  from the implementation model)
- **`Role`:** `"Adversarial Security & Correctness Auditor"`

### Prompt Template

```text
Perform a read-only adversarial audit of the current branch against origin/main.
Do NOT edit any files.

Scope:
- Run `git diff origin/main...HEAD` and inspect all modified/added files plus
  directly affected callers, tests, and config.

Audit Checklist:
1. Auth & API Surface: Fail-closed auth/RBAC, HTTP 405 + Allow guards, body size
   limits (413), strict input validation (400), Cache-Control: no-store on
   private routes, constant-time secret comparisons.
2. Outbound & SSRF Safety: Explicit origin allowlists, redirect: "manual" with
   fail-closed 3xx/opaque-redirect checks, timeouts, safe fetch binding, no
   leaked Location headers or raw upstream error bodies.
3. Privacy & Data Minimization: Zero secrets, personal UUIDs, credentials, or
   raw sensitive coordinates in Git, logs, public APIs, exports, or persistent
   storage. Deterministic TTL expiry and wipe on logout/lock/error.
4. Client Security, CSP & Copy: Zero inline <script>, zero inline style={{}},
   zero raw HTML injection, safe URL sanitization, cross-tab lock/cache
   invalidation, and zero internal technical jargon in user-facing UI copy.
5. Responsive UI & Signed-Off Assets (if UI changed): Zero silent mobile/PWA
   regressions (hidden wordmarks, labels, or nav items), exact match to
   signed-off assets/previews, Light & Dark WCAG AA contrast (>= 4.5:1), and
   >= 44px touch targets.
6. Correctness & State-Machine Edges: Restart/hibernation persistence, clock
   skew, NaN/zero/negative/out-of-range inputs, race conditions, stale cache
   responses (abort/epoch guards), error rollback and circuit-breakers.
7. Schema & Migration Safety: Idempotency, destructive rebuild risks, legacy
   row compatibility, query bounds (LIMIT/indexed filters), forward-only safety.
8. Test Coverage: Verify every new behavior and bug fix has a deterministic
   offline regression test covering the failure mode, not just the happy path.

Output Format:
- Group findings by severity using IDs: C-1, H-1, M-1, L-1.
- For each finding include: file:line, failure mode, concrete fix, and suggested
  test.
- Explicitly note anything verified clean.
- End with a single verdict line: `Verdict: APPROVE` or `Verdict: REQUEST CHANGES`.
```

## Tier 2 Parallel Multi-Angle + Judge Protocol

Launch three read-only `research` subagents **in parallel**:

1. **Security & Privacy Auditor** (`Role: "Security & Privacy Auditor"`)
   - Auth/RBAC, crypto/AAD, SSRF/redirects, headers/CSP, Service Worker cache
     boundaries, PII/log/export leakage, logout/lock wipes, rate/size bounds.
2. **Correctness & State-Machine Auditor** (`Role: "Correctness & State Auditor"`)
   - Invariants, restarts/persistence, concurrency/races, retry/backoff/circuit
     breakers, numeric/unit edge cases, DST/timezone math, SQL/query bounds,
     transaction/batch chunking, regression-test fidelity.
3. **Architecture & Visual Auditor** (`Role: "Architecture & Visual Auditor"`)
   - Modularity, bundle/asset weight, asset-to-dist parity, memory/worker/chart
     disposal, exact match to signed-off brand/UI assets, Light & Dark themes,
     desktop + mobile PWA parity, accessibility (ARIA, contrast, `>= 44px` tap
     targets), dead code, UI copy hygiene, removal of temporary probes.

### Judge Synthesis Pass

After all three specialists report back, invoke a read-only **Judge** (`research`
subagent on `Gemini Carbon (High)`, `Role: "Audit Judge"`) with the verbatim
findings from all three auditors:

- Deduplicate overlapping findings into canonical IDs (`C-*`, `H-*`, `M-*`, `L-*`).
- Reject false positives with concrete evidence from the codebase.
- Produce a single ordered remediation list and issue Round 1 verdict:
  `APPROVE` or `REQUEST CHANGES`.

### Round 2 Re-Verification Prompt Check

After the remediation commit (and/or rebase onto `main`), re-invoke the auditor
or Judge with:

- The canonical Round 1 finding list.
- Instructions to inspect `git show HEAD` and `git diff origin/main...HEAD`.
- Required output: a status table marking every prior finding `FIXED` or
  `OPEN`, any newly introduced regressions in the remediation diff, and a final
  `Verdict: APPROVE` or `Verdict: REQUEST CHANGES`.

## Remediation Commit Convention

```text
fix(<scope>): address PR #<N> audit findings (M-1..M-k, L-1..L-j)
```

Pre-PR (before a PR number exists):

```text
fix(<scope>): resolve adversarial audit findings (M-1..M-k, L-1..L-j)
```

Always re-run strict typecheck, the full offline test suite, and the production
build **after** committing the remediation changes, then run Round 2
re-verification.
