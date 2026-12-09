# CynoGuard Client SDK Architecture

This document describes the browser snippet as it exists in this repository.

## 1. Purpose

The client SDK adds bot detection to a customer website with a single script tag. It collects browser signals, asks the CynoGuard API to score the session, and challenges only sessions that look automated or high risk.

The snippet is intentionally small and dependency-free: it runs inside third-party pages and must never break them.

## 2. System context

```mermaid
flowchart LR
  Host[Customer page] -->|script tag| SDK[bot-management.js]
  SDK -->|x-api-key| API[CynoGuard Server]
  SDK -->|challenge fallback| Verify[verify.cynoguard.com]
  CDN[Static host / Vercel] -->|serves| SDK
  Console[CynoGuard Console] -->|shows API key| Host
```

## 3. Build and packaging

Source: `src/v1/bot-management.ts`.

`vite.config.ts` uses library mode:

| Setting | Value |
| --- | --- |
| Entry | `src/v1/bot-management.ts` |
| Format | `iife` |
| Global name | `CynoShield` |
| Output file | `dist/v1/bot-management.js` |
| Output directory | `dist` |

`vercel.json` adds serving behaviour:

- `/v1/cyno-shield.js` rewrites to `/v1/bot-management.js`.
- Files under `/v1/` are cached for one year as immutable.
- `Access-Control-Allow-Origin: *`.
- `Content-Type: application/javascript`.
- `X-Content-Type-Options: nosniff`.

`index.html`, `src/main.ts`, `src/counter.ts`, and `src/style.css` are the default Vite demo playground. They are not part of the shipped bundle.

## 4. Initialisation

The snippet runs immediately when loaded.

1. Read `document.currentScript`.
2. Read `data-api-key` from the script tag.
3. If the key is missing, return without doing anything.
4. Register a DOM-ready callback (or run immediately if the document is already parsed).
5. Start the session check.

There is no configuration object and no global API. Configuration is limited to script-tag attributes; currently only `data-api-key` is read.

## 5. Cookies

| Cookie | Lifetime | Purpose |
| --- | --- | --- |
| `cg_sid` | 30 days (720 hours) | Anonymous session identifier, created client-side |
| `cg_human_verified` | Server-directed, default 72 hours in the dialog flow | Signed proof that the session passed verification |

Both cookies use `path=/` and `SameSite=Strict`. They are not `HttpOnly`, because the snippet must read and write them.

## 6. Signals collected

`collectSignals()` returns the `BotSignals` object defined in `src/types/bot-management.ts`:

| Signal | Source |
| --- | --- |
| `ua` | `navigator.userAgent` |
| `sessionId` | `cg_sid` cookie, created if absent |
| `webdriver` | `navigator.webdriver` |
| `languages` | `navigator.languages` |
| `platform` | `navigator.platform` |
| `isHeadless` | Headless Chrome user-agent match or WebDriver flag |
| `hardwareConcurrency` | `navigator.hardwareConcurrency` |
| `canvas` | Whether a 2D context is available |
| `canvasFp` | Last 50 characters of a canvas data URL |
| `webgl` | Whether a WebGL context is available |
| `webglFp` | Unmasked WebGL vendor and renderer when available |
| `mem` | `navigator.deviceMemory` when available |
| `ts` | Collection timestamp |

## 7. Verification flow

```mermaid
sequenceDiagram
  participant Page
  participant SDK
  participant API

  Page->>SDK: script loads
  SDK->>SDK: read data-api-key
  alt cg_human_verified exists
    SDK->>API: GET /api/v1/verify-session
    alt session-verified
      SDK-->>Page: do nothing
    else invalid
      SDK->>API: POST /api/v1/bot-detection/verify
    end
  else no cookie
    SDK->>API: POST /api/v1/bot-detection/verify
  end
  alt action = allow
    API-->>SDK: session token
    SDK->>Page: set cg_human_verified (72h)
  else challenge
    API-->>SDK: challenge context and JWT
    SDK->>Page: render challenge dialog
    SDK->>API: POST /api/v1/verify-challenge
    alt solved
      API-->>SDK: verified + session token
      SDK->>Page: set cg_human_verified
    else first failure
      SDK->>API: GET /api/v1/retake-challenge
      SDK->>Page: render replacement challenge
      SDK->>API: POST /api/v1/verify-challenge
      alt still failed
        SDK->>Page: redirect to verify.cynoguard.com/h/verify
      end
    end
  end
```

### Endpoints used

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `https://api.cynoguard.com/api/v1/bot-detection/verify` | POST | Score the session |
| `https://api.cynoguard.com/api/v1/verify-challenge` | POST | Submit a challenge answer |
| `https://api.cynoguard.com/api/v1/retake-challenge` | GET | Request a replacement challenge |
| `https://api.cynoguard.com/api/v1/verify-session` | GET | Validate an existing session cookie |
| `https://verify.cynoguard.com/h/verify` | GET | Hosted fallback after repeated failures |

All API calls send `x-api-key`. Challenge calls also send the challenge JWT as a Bearer token.

## 8. Challenge dialog

The dialog is injected as a DOM subtree with scoped CSS and removed on success. It:

- displays the challenge context string and the position of the required word;
- accepts an answer;
- submits the answer with the challenge token;
- shows a success state for about 2.2 seconds;
- offers one retake after a failure;
- redirects to the hosted verification page if the retake also fails.

The dialog is only rendered when the API returns a challenge. A low-risk session receives a cookie silently.

## 9. Failure behaviour

The main entry point wraps the flow in `try/catch` and logs errors to the console. It never throws into the host page. If the API is unreachable, the customer site continues to work without verification.

## 10. Security and privacy considerations

- The snippet performs client-side fingerprinting (canvas, WebGL, hardware) to support bot scoring. This has privacy implications; disclose it in the customer-facing privacy policy.
- `cg_sid` is an anonymous identifier, not an authentication credential.
- `cg_human_verified` is a signed JWT issued by the server. The server remains responsible for validating it.
- The script is public code. It must not contain secrets beyond the project API key that the customer intentionally embeds.
- Because the script is served cross-origin, keep the CORS and `nosniff` headers in `vercel.json` intact.

## 11. Known limitations and refactor targets

- Backend URLs are hardcoded in `config`; they should be derived from one deployment setting.
- In the session-refresh branch of `sync()`, the verify request sends the literal API key `"my-api"` instead of the configured key. This is a bug.
- `showSuccess` accepts a persistence argument, but callers pass only the token, so the dialog flow always uses the 72-hour default.
- The retake flow replaces `btn_complete.onclick` with a new handler; repeated failures rely on the redirect rather than a clean state machine.
- The snippet has no automated tests. Add browser-level tests for allow, challenge, retake, and failure paths.
- The inline CSS imports Google Fonts from the customer page. Self-host or remove it if third-party font requests are not acceptable.
- Consider a versioned configuration object (`data-*` attributes) before changing endpoint or cookie behaviour.

## 12. Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet (this repo) |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |
