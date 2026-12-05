# Security policy

## Supported versions

The `main` branch and the latest tagged release receive security fixes. Older
releases are supported on a best-effort basis; if you run a fork, cherry-pick the
fix or upgrade.

## Report a vulnerability privately

**Do not open a public issue for a security problem.**

Preferred: open a private advisory via
[GitHub Security Advisories](https://github.com/everest-an/protocol-banks---web3/security/advisories/new).

If you cannot use GitHub, email **everest9812@gmail.com** with the subject
`[SECURITY] Protocol Bank — <short title>`. Include:

- the affected component and version/commit;
- a minimal reproduction (request, payload, account role);
- the impact you believe it has;
- any suggested fix or mitigation.

Do not include real customer data, private keys or production credentials.

## Scope

In scope:

- Mandate or budget bypass (per-call, daily, monthly, vendor allowlist,
  approval threshold, expiry, revoke).
- Authentication/authorization flaws (SIWE/JWT, API keys, IDOR, privilege
  escalation).
- Payment flaws: EIP-3009/x402 replay, signature validation, amount/asset
  confusion, idempotency, double-spend.
- Key custody or agent-wallet permission flaws.
- Audit-chain tampering or missing entries.
- Injection (SQL/NoSQL/command), SSRF, path traversal, unsafe deserialization.
- Webhook signature bypass and replay.
- Secrets exposed in the repository, build output or client bundle.

Out of scope (unless it has a concrete impact):

- Rate-limit or spam reports without a demonstrated effect.
- Missing security headers with no exploit path.
- Vulnerabilities in third-party providers (report them upstream).
- Social engineering, phishing, physical access.
- Automated scanner output without a reproduction.

## Rules for research

- Test against your own local instance or the sandbox. **Do not test against
  production with real funds.**
- Do not access, modify or exfiltrate another user's data. Stop at the first
  proof of access and report it.
- Do not run denial-of-service tests, spam, or automated scans against
  production.
- Give us a reasonable window to fix the issue before public disclosure. We aim
  for 90 days, shorter if the issue is already public.

## What to expect

- Acknowledgement within **48 hours**.
- Triage and a remediation plan within **7 days**.
- A fix or mitigation as fast as the severity requires; we will keep you
  informed.
- Credit in the advisory or release notes if you want it.

We do not run a paid bug bounty yet. We will not pursue legal action for
good-faith research that follows this policy.

## Hardening already in place

- Server-side mandate enforcement; refusals are final for the request.
- Non-custodial payments: the payer signs EIP-3009; the platform does not hold
  the balance.
- Hash-chained audit log with atomic chain heads.
- AES-256-GCM encryption at rest for agent keys; keys never returned to clients.
- Rate limiting, CSRF, replay protection and security headers.
- CI runs unit, property, Postgres integration and Go tests.

Known limitations are documented in
[docs/SECURITY_THREAT_MODEL.md](docs/SECURITY_THREAT_MODEL.md). Read it before
reporting a design-level issue; it may already be a documented trade-off.
