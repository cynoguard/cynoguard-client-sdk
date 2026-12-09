# CynoGuard Client SDK

A dependency-free browser snippet that adds bot detection to a customer website. It collects non-invasive browser signals, asks the CynoGuard API to score the session, and shows a challenge only when the score warrants it.

## What this repository does

- Builds a single IIFE script from `src/v1/bot-management.ts`.
- Reads the project API key from the script tag's `data-api-key` attribute.
- Keeps a long-lived anonymous session identifier in the `cg_sid` cookie.
- Collects user-agent, headless-browser, canvas, WebGL, platform, and hardware signals.
- Calls the CynoGuard verification API and stores a verified-session cookie.
- Renders an in-page challenge dialog when the API returns a challenge.
- Falls back to a hosted verification page after repeated failures.

## Architecture

```mermaid
sequenceDiagram
  participant Page as Customer page
  participant SDK as CynoGuard snippet
  participant API as CynoGuard API
  participant Verify as verify.cynoguard.com

  Page->>SDK: load script with data-api-key
  SDK->>SDK: read or create cg_sid
  SDK->>SDK: collect browser signals
  SDK->>API: POST /api/v1/bot-detection/verify
  alt low risk
    API-->>SDK: allow + session JWT
    SDK->>Page: set cg_human_verified cookie
  else challenge
    API-->>SDK: challenge + token
    SDK->>Page: show challenge dialog
    SDK->>API: POST /api/v1/verify-challenge
    alt solved
      API-->>SDK: verified + session JWT
    else failed twice
      SDK->>Verify: redirect to hosted verification
    end
  end
```

See [docs/architecture.md](docs/architecture.md) for the full signal list, cookie behaviour, endpoints, and build details.

## Integration

Build the snippet, host it, and include it on the pages you want to protect:

```html
<script
  src="https://cdn.cynoguard.com/v1/cyno-shield.js"
  data-api-key="YOUR_PROJECT_API_KEY"
  async
></script>
```

The script is designed to fail quietly: a network error must not break the host page.

## Tech stack

| Area | Choice |
| --- | --- |
| Language | TypeScript |
| Bundler | Vite (library mode, IIFE) |
| Styling | Inline CSS injected by the snippet |
| Output | `dist/v1/bot-management.js` |
| Hosting | Static hosting; `vercel.json` maps `/v1/cyno-shield.js` to the built file |

## Development

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-client-sdk.git
cd cynoguard-client-sdk
npm install
npm run dev      # Vite demo playground
npm run build    # build dist/v1/bot-management.js
npm run preview  # preview the production build
```

`index.html` and `src/main.ts` are the default Vite demo page. They are useful for manual testing but are not part of the library bundle.

### Testing the snippet

1. Run `npm run build`.
2. Serve `dist/v1/bot-management.js` or open the Vite preview.
3. Embed the script on a page with a valid `data-api-key` and a reachable CynoGuard API.
4. Check the browser console and the network calls to confirm the expected allow or challenge path.

## Project layout

```text
src/
  main.ts                Vite demo entry (not shipped)
  style.css              demo styles (not shipped)
  counter.ts             demo counter (not shipped)
  types/bot-management.ts signal types
  v1/bot-management.ts   the shipped snippet
vite.config.ts           library build configuration
vercel.json              caching, CORS, and rewrite rules
```

## Documentation

- [Architecture](docs/architecture.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)

## Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet (this repo) |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |

## License

[MIT](LICENSE) © CynoGuard
