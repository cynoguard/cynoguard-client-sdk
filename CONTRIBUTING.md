# Contributing to CynoGuard Client SDK

Thanks for your interest in improving CynoGuard. This guide explains how to set up the project, propose changes, and get them merged.

## Before you start

- Read the [README](README.md) and [architecture notes](docs/architecture.md).
- For anything larger than a small fix, open an issue first so the approach can be discussed.
- Never commit credentials, tokens, private keys, or customer data. The snippet is public code and is served to end users.

## Development setup

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-client-sdk.git
cd cynoguard-client-sdk
npm install
npm run dev
```

`npm run dev` serves the Vite demo page used for manual testing. The distributable snippet is built from `src/v1/bot-management.ts`:

```bash
npm run build    # writes dist/v1/bot-management.js
npm run preview  # preview the production build
```

To test the snippet end to end, load the built script on a page with a `data-api-key` attribute and point it at a backend you control.

## Branching

- Branch from `main`.
- Use a descriptive prefix: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, or `test/`.
- Keep one logical change per branch and pull request.

## Commits

- Write the subject in the imperative mood: `handle expired session cookie`.
- Keep the subject short; put context and reasoning in the body when it helps.
- Do not add generated attribution trailers.

## Pull requests

Before opening a PR:

- Rebase or merge the latest `main`.
- Run `npm run build` and confirm the output still works as an IIFE in a browser.
- Test the affected path with JavaScript enabled and with network requests blocked or slow.
- Keep the snippet dependency-free: it is injected into customer pages.
- Avoid breaking changes to the `data-*` attributes without a versioned migration path.
- Describe what changed, why, and how you tested it.

Pull requests need review from a maintainer before merging.

## Code style

- Keep the runtime bundle small and dependency-free.
- Do not throw uncaught errors into the host page; fail quietly and log to the console only when useful.
- Preserve the existing cookie names (`cg_sid`, `cg_human_verified`) unless a migration is documented.
- Do not add a dependency without discussing it in an issue first.

## Reporting bugs

Open an issue with:

- Browser and version
- The page or framework where the snippet is embedded
- Expected and actual behaviour
- Console output and network responses (with API keys removed)

## Security

Do not report security vulnerabilities in a public issue. Use the repository's **Security** tab and open a private advisory. If a credential has been exposed, rotate it immediately and tell the maintainers.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
