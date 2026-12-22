# Verified Delivery

Personal Antigravity plugin bundling always-on communication style, everyday
engineering guardrails, read-only adversarial PR reviews with Validity Reports,
and phased delivery playbooks — usable across both small fixes and multi-phase
projects.

## What's Included

- **`rules/AGENTS.md`** *(always-on while enabled)* — Plain-language
  communication style, understand-first / discuss-first habit, labeled options
  and exact manual test sequences, upfront user-visible impact statements,
  visual sign-off rules, external-docs-only default, everyday security/UI/data
  guardrails, and strict `Branch -> PR -> Audit -> Merge -> Deploy` ordering.
- **`skills/adversarial-review/`** — Read-only pre-merge adversarial audit
  workflow (Tier 1 single cross-model auditor or Tier 2 parallel specialists +
  Judge), mandatory Validity Report pause before editing, dedicated remediation
  commits, and Round 2 re-verification.
- **`skills/phased-delivery/`** — Seven-stage loop for multi-phase builds,
  read-only unknown-API probes (with public-doc cross-checks and exact capture
  sequences), parallel isolated worktrees, offline regression testing, and
  hard-stop approval gates for production migrations and secrets.

## Publishing to GitHub (Once Reviewed)

```bash
cd ~/.gemini/config/plugins/verified-delivery
gh repo create aadithya93/verified-delivery --private --source=. --push
```

## Installing on Remote Machines

### Option A — Antigravity CLI (recommended)

```bash
agy plugin install https://github.com/aadithya93/verified-delivery
agy plugin list
```

### Option B — Direct Git Clone (any remote machine)

```bash
git clone https://github.com/aadithya93/verified-delivery.git ~/.gemini/config/plugins/verified-delivery
```

### Updating on Remote Machines

```bash
git -C ~/.gemini/config/plugins/verified-delivery pull
```

### Local Strict Validation

```bash
agy plugin validate --strict ~/.gemini/config/plugins/verified-delivery
```
