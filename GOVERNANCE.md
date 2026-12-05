# Governance

## Project and commercial entity

Protocol Bank is an open-source project maintained by Protocol Banks
Contributors and sponsored by **Everest Holdings Group Co., Limited**. The
server is GPL-3.0-only; the SDK and examples are MIT. The hosted service,
support, compliance operations and enterprise features are the commercial
product. The open-source code is the same enforcement layer the hosted service
runs; there is no "community edition" that weakens the mandate.

## Roles

- **Contributor** — anyone who opens an issue, PR, example or docs change.
- **Reviewer** — a contributor trusted to review a defined area (payments,
  commerce, SDK/MCP, frontend, docs). Reviewers can approve; they cannot merge.
- **Maintainer** — merge rights, release rights, security response, and the
  final call on scope. The current lead maintainer is
  [@everest-an](https://github.com/everest-an).

## Decisions

- **Lazy consensus** for normal changes: a PR with the required approvals and a
  green CI merges. Silence is not a block after 5 working days.
- **RFC** for a breaking API change, a new payment rail, a license change, a
  security-policy change, or a change to the mandate semantics. Open a
  Discussion with the problem, the options, the migration path and the risks.
- **Maintainer vote** if consensus fails. One vote per maintainer; the lead
  maintainer breaks a tie. Security fixes can ship before an RFC.
- **Security** decisions follow [SECURITY.md](SECURITY.md), not public
  consensus. Do not discuss an unpatched vulnerability in a public issue.

## Roadmap

The roadmap lives in GitHub Discussions (the "Roadmap" category) and is reviewed
quarterly. The themes are:

1. **Mandate correctness** — budgets, approvals, revoke, audit, reconciliation.
2. **Commerce** — quotes, delivery proof, disputes, reputation, escrow.
3. **Rails** — x402, EIP-3009, cards via providers, more chains.
4. **Developer surface** — SDK, MCP, framework adapters, examples, sandbox.
5. **Operations** — observability, self-hosting, deployment guides.

A roadmap item is not a promise. A working PR with tests moves it faster than a
comment.

## Releases

- `main` is continuously deployable; tagged releases are cut monthly or when a
  security fix ships.
- The changelog is generated from conventional commits; breaking changes are
  called out at the top.
- The SDK follows semantic versioning. The server API is versioned under
  `/api/v1`; a breaking change gets a new version and a migration note.

## Becoming a maintainer

Sustained, high-quality contributions over at least three months, good review
judgment, and a clear understanding of the security model. A current maintainer
nominates; the other maintainers decide by lazy consensus. Maintainers who are
inactive for six months move to emeritus.

## Trademark

The Protocol Bank name and logo are trademarks of Everest Holdings Group Co.,
Limited. Forks may use the code under the license but must not imply endorsement
or use the marks in a way that confuses users. A "Powered by Protocol Bank" badge
is allowed for compatible integrations; ask first for a logo license.
