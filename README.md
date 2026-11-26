# kalaris-locallink

[![test](https://github.com/KalarisLabs/kalaris-locallink/actions/workflows/test.yml/badge.svg)](https://github.com/KalarisLabs/kalaris-locallink/actions/workflows/test.yml)

**LocalLink** is a minimal, zero-dependency protocol (`v0.1`) that lets any website use AI models running on the visitor's own computer — Ollama, LM Studio, llama.cpp, Jan, or any OpenAI-compatible local server — with explicit per-site consent.

Prompts and replies travel directly between the browser tab and `127.0.0.1` on the visitor's machine, never through a third-party server.

> **Live web app using LocalLink:** [Derivative](https://mcnoob12.github.io/derivative/)

## How it works

```text
Browser tab (https://site.example)
   │  LocalLink SDK (CORS + Private Network Access + Bearer token)
   ▼
LocalLink Bridge (http://127.0.0.1:7465)
   │  Per-origin consent & model allow-list
   ▼
Local Model Backends (Ollama :11434, LM Studio :1234, llama.cpp :8080, Jan :1337)
```

1. **Discovery** — The site probes `http://127.0.0.1:7465` (with fallbacks `7466`, `7467`) at `/.well-known/locallink`. Unpaired sites learn only that a bridge is installed — never which models or hardware are present.
2. **Pairing** — On a user click, the site requests pairing and displays a 6-digit verification code. The bridge opens an approval tab on its own origin showing the site's `Origin`, the code, and a checklist of local models.
3. **Grant** — Clicking **Allow** issues an origin-bound bearer token stored hashed in `~/.locallink/grants.json`. Returning visitors reconnect silently via `LocalLink.resume()`.

## Repository layout

| Path | Description |
| --- | --- |
| [`SPEC.md`](./SPEC.md) | LocalLink protocol specification (`v0.1`) |
| [`bridge/locallink-bridge.mjs`](./bridge/locallink-bridge.mjs) | Reference loopback bridge (zero dependencies, Node 18+) |
| [`sdk/locallink.js`](./sdk/locallink.js) | Zero-dependency browser ES module SDK |
| [`demo/`](./demo/) | Standalone local demo chat site (`node demo/serve.mjs`) |
| [`test/`](./test/) | End-to-end protocol test suite and mock OpenAI-compatible backend |

## Quickstart

Requires **Node 18+**. No `npm install` needed.

### With Ollama, LM Studio, llama.cpp, or Jan

1. Start your local model server (the bridge auto-detects default ports: Ollama `11434`, LM Studio `1234`, llama.cpp `8080`, Jan `1337`).
2. Start the bridge:
   ```bash
   node bridge/locallink-bridge.mjs
   ```
3. Open any LocalLink-enabled site (such as the local demo `node demo/serve.mjs` at `http://localhost:8787`, or [Derivative](https://mcnoob12.github.io/derivative/)), choose **Local model on this computer**, match the 6-digit code, and click **Allow**.

### Without a local model server (mock backend)

```bash
# Terminal 1 — mock OpenAI-compatible server on 127.0.0.1:9911
node test/mock-backend.mjs

# Terminal 2 — bridge pointed at the mock server
node bridge/locallink-bridge.mjs --backend mock=http://127.0.0.1:9911

# Terminal 3 — demo chat site on http://localhost:8787
node demo/serve.mjs
```

## Bridge CLI reference

```bash
node bridge/locallink-bridge.mjs [options]
node bridge/locallink-bridge.mjs grants
node bridge/locallink-bridge.mjs revoke <origin>
```

| Flag / Command | Description |
| --- | --- |
| `--port <n>` | Bind to a specific loopback port (`1–65535`). Default probes `7465`, `7466`, `7467`. |
| `--backend <name>=<url>` | Add a custom OpenAI-compatible backend (repeatable). Overrides default backends when specified. |
| `--no-open` | Print the approval URL to stdout instead of opening a browser tab automatically. |
| `--data-dir <path>` | Directory for `grants.json`. Defaults to `~/.locallink`. |
| `grants` | List all origins currently granted access and their allowed models. |
| `revoke <origin>` | Revoke a site's access immediately (e.g. `revoke https://example.com`). |

## Website SDK reference (`sdk/locallink.js`)

Copy `sdk/locallink.js` into your site (zero dependencies, standard ES module):

```js
import { LocalLink, LocalLinkError, PROTOCOL_VERSION } from './locallink.js';

// Reconnect quietly on page load if previously approved (never prompts)
let link = await LocalLink.resume();

// Or pair from a user click
if (!link) {
  link = await LocalLink.connect({
    appName: 'My App',
    onCode: code => showCodeToUser(code), // show 6-digit code to match approval tab
  });
}

// List granted models: [{ id: 'ollama/llama3.2:3b', backend: 'ollama', name: 'llama3.2:3b' }]
const models = await link.models();

// Streaming chat completion (supports AbortSignal)
const controller = new AbortController();
for await (const chunk of link.chat(
  { model: models[0].id, messages: [{ role: 'user', content: 'Hello!' }] },
  { signal: controller.signal }
)) {
  appendToUI(chunk);
}

// Non-streaming completion (full OpenAI-compatible response object)
const res = await link.complete(
  { model: models[0].id, temperature: 0.2, messages },
  { signal: controller.signal }
);

// Revoke this site's own grant
await link.disconnect();
```

### Methods & exports

- `PROTOCOL_VERSION` — `'0.1'`.
- `LocalLink.discover({ ports = [7465, 7466, 7467], timeout = 1500 })` — Probes ports in parallel and resolves to the first responding bridge URL (in port order), or `null`.
- `LocalLink.resume(discoverOptions)` — Reuses a stored token from `localStorage` if still valid; returns `LocalLink | null`.
- `LocalLink.connect({ appName, onCode, signal, ...discoverOptions })` — Resumes or starts interactive pairing; resolves to `LocalLink`.
- `link.models()` — Returns the array of granted models (`{ id, backend, name }`).
- `link.chat(request, { signal })` — Async generator yielding streamed text deltas.
- `link.complete(request, { signal })` — Resolves to the OpenAI-style chat completion JSON response.
- `link.disconnect()` — Revokes the grant on the bridge and clears `localStorage`.

### Common `LocalLinkError.code` values

| Code | Meaning |
| --- | --- |
| `no_bridge` | No bridge responded on ports `7465–7467`. Prompt the user to start `locallink-bridge.mjs`. |
| `denied` | User clicked **Deny** on the approval screen (30s cooldown applies). |
| `expired` | Approval request timed out after 120 seconds. |
| `pair_pending` | An approval request from this origin is already waiting. |
| `pair_cooldown` | Retried within 30 seconds after a denial. |
| `invalid_token` | Grant was revoked or used from the wrong origin. Token is cleared automatically. |
| `model_not_allowed` | Requested model is outside the site's grant. |
| `backend_unavailable` | The local model server behind the bridge is not reachable. |

## Browser & HTTPS notes

- Browsers treat `http://127.0.0.1` as a potentially trustworthy origin, allowing public `https://` sites (such as GitHub Pages) to fetch the local bridge without mixed-content blocking.
- The bridge sends `Access-Control-Allow-Private-Network: true` on `OPTIONS` preflights. Chromium-based browsers may show a one-time local-network permission prompt before the LocalLink approval tab.
- Grants are scoped strictly to the exact `Origin` (`https://example.com`, `http://localhost:8000`, etc.).

## Security model

- **Per-origin grants** — Tokens are bound to the browser-enforced `Origin` header and stored as SHA-256 hashes.
- **No self-approval** — The approval page is served on the bridge's own origin with `X-Frame-Options: DENY`, strict CSP, no CORS headers, and same-origin `POST` enforcement.
- **DNS rebinding defense** — Requests with unexpected `Host` headers are rejected with `403 bad_host`.
- **No fingerprinting** — `/.well-known/locallink` reveals no model or hardware details before consent.

See [`SPEC.md`](./SPEC.md) for the full protocol specification.

## Test

```bash
npm test
```

## License

MIT
