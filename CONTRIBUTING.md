# Contributing to Protocol Bank

Thanks for helping build the control plane for agent commerce. This guide covers
the local setup, the review process, and the places where a contribution is most
useful.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). For
security issues, **do not open a public issue** — follow [SECURITY.md](SECURITY.md).

## Where help is most useful

- **Framework adapters and examples** — Vercel AI SDK, LangChain, OpenAI Agents
  SDK, Anthropic, Mastra, Pydantic AI. A runnable example beats a paragraph.
- **MCP tools** — new commerce/payment tools, better error messages, host
  compatibility (Claude, Cursor, VS Code, Codex).
- **Tests** — the 403 paths, budget ledger, audit chain, idempotency, replay.
- **Docs** — the Agent API, commerce order model, x402/EIP-3009, deployment.
- **Bug reports** — a minimal reproduction with the request id and the exact
  error body.

Look for issues labelled [`good first issue`](https://github.com/everest-an/protocol-banks---web3/labels/good%20first%20issue)
or [`help wanted`](https://github.com/everest-an/protocol-banks---web3/labels/help%20wanted).

## Development setup

**Requirements:** Node.js 20+, pnpm 9+, PostgreSQL 15+ (or Docker), Go 1.24+ for
the optional services.

```bash
# 1. Install
pnpm install

# 2. Configure
#    Windows: Copy-Item .env.example .env.local
cp .env.example .env.local

# 3. Database
pnpm prisma generate
pnpm prisma db push

# 4. Run
pnpm dev                 # http://localhost:3000
```

Useful commands:

| Command | What it runs |
|---|---|
| `pnpm test` | Jest unit/property tests |
| `pnpm test:watch` | Jest in watch mode |
| `pnpm test:ui` | Playwright E2E (own dev server on :3100) |
| `pnpm lint` | ESLint |
| `npx tsc --noEmit` | TypeScript typecheck |
| `pnpm build` | Production build |
| `pnpm mcp:stdio` | MCP server over stdio |
| `pnpm mcp:test` | MCP smoke test |
| `go test ./...` | Go services (from `services/`) |

The full environment reference is [ENV_SETUP.md](ENV_SETUP.md). Never commit
`.env`, private keys, mnemonics, API keys or customer data.

## Branch and pull request

1. Fork the repository and branch from `main`:
   `feat/<short-name>`, `fix/<short-name>`, `docs/<short-name>`.
2. Keep one logical change per PR. If it touches the mandate engine, the
   payment path or the audit chain, add a test that fails without the change.
3. Write a clear PR title and description: what changed, why, how you tested it,
   and any limitation. Link the issue (`Closes #123`).
4. UI changes need a screenshot or a short recording.
5. Sign off your commits (Developer Certificate of Origin):
   `git commit -s -m "feat: add ..."`.
6. Make sure CI is green: `pnpm lint`, `npx tsc --noEmit`, `pnpm test`,
   `pnpm build`.

Review expectations:

- Docs and examples: one maintainer approval.
- Core paths (mandate, payments, auth, audit, keys): two approvals and a test.
- A maintainer may ask for a smaller PR. That is normal; it is faster to review
  and safer to ship.

## Commit style

Use a conventional prefix: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`,
`chore:`, `security:`. Keep the subject under 72 characters. Explain the "why" in
the body, not the "what".

## License and contributions

The server is **GPL-3.0-only**; the SDK and examples are **MIT**. By contributing
you agree that your contribution is licensed under the license of the files you
touch. You retain copyright; you grant the project the rights needed to
distribute it under those licenses.

We use the DCO, not a CLA. If we ever offer a commercial license for the server,
we will ask contributors for permission before relicensing their work.

## Community

- **GitHub Discussions** — questions, ideas, show-and-tell.
- **Discord** — https://discord.gg/aBeZEsfXkH
- **Telegram** — https://t.me/protocolbanks
- **Office hours** — a 30-minute call every other Thursday; the link is pinned in
  Discord. Bring a concrete integration question, not a pitch.

## What we will not merge

- A change that weakens server-side enforcement or hides a refusal.
- A feature that requires custody of customer funds or private keys.
- A dependency with an incompatible license or an unpatched critical CVE.
- A generated file that the build can produce (commit the source, not the
  output).
- A PR that includes secrets, customer data or a production database dump.
