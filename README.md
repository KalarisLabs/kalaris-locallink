# kalaris-locallink

[![test](https://github.com/KalarisLabs/kalaris-locallink/actions/workflows/test.yml/badge.svg)](https://github.com/KalarisLabs/kalaris-locallink/actions/workflows/test.yml)

**LocalLink (`v0.2`)** is a minimal, zero-dependency protocol that lets any website use AI models running on the visitor's own computer — Ollama, LM Studio, llama.cpp, Jan, vLLM, or any OpenAI-compatible local server — with explicit per-site consent.

Prompts, inputs, embeddings, and replies travel directly between the browser tab and `127.0.0.1` on the visitor's machine, never through a third-party server.

- **Protocol spec:** [`SPEC.md`](./SPEC.md) (`v0.2`)
- **Technical whitepaper:** [`WHITEPAPER.md`](./WHITEPAPER.md)
- **Live web app using LocalLink:** [Derivative](https://mcnoob12.github.io/derivative/)

## How it works

```text
Browser tab (https://site.example)
   │  LocalLink SDK (CORS + Private Network Access + Bearer token)
   ▼
LocalLink Bridge (http://127.0.0.1:7465)
   │  Per-origin consent, model allow-list, chat & embeddings proxy
   ▼
Local Model Backends (Ollama :11434, LM Studio :1234, llama.cpp :8080, Jan :1337)
```

1. **Discovery** — The site probes `http://127.0.0.1:7465` (with fallbacks `7466`, `7467`) at `/.well-known/locallink`. Unpaired sites learn only that a bridge is installed and its protocol version/capabilities — never which models or hardware are present.
2. **Pairing** — On a user click, the site requests pairing and displays a 6-digit verification code. The bridge opens an approval tab on its own origin showing the site's `Origin`, the code, and a checklist of local models.
3. **Grant** — Clicking **Allow** issues an origin-bound bearer token stored hashed in `~/.locallink/grants.json`. Returning visitors reconnect silently via `LocalLink.resume()`.

## Repository layout

| Path | Description |
| --- | --- |
| [`SPEC.md`](./SPEC.md) | LocalLink protocol specification (`v0.2`) |
| [`WHITEPAPER.md`](./WHITEPAPER.md) | Architecture, threat model, case study, and ecosystem whitepaper |
| [`bridge/locallink-bridge.mjs`](./bridge/locallink-bridge.mjs) | Reference loopback bridge (zero dependencies, Node 18+) |
| [`sdk/locallink.js`](./sdk/locallink.js) | Zero-dependency browser ES module SDK (`v0.2`) |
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
# Terminal 1 — mock OpenAI-compatible server on 127.0.0.1:9911 (chat + embeddings)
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
| `--allow-origin <origin>` | **Dev/test only:** auto-approve pairing requests from one explicit secure origin without opening an approval tab. |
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

// List granted models with v0.2 metadata:
// [{ id, backend, name, capabilities: ['chat'|'embeddings'|'vision'], context_length, max_parallel }]
const models = await link.models();
const chatModel = models.find(m => m.capabilities.includes('chat'));
const embedModel = models.find(m => m.capabilities.includes('embeddings'));

// Streaming chat completion (supports AbortSignal and timeout ms)
const controller = new AbortController();
for await (const chunk of link.chat(
  { model: chatModel.id, messages: [{ role: 'user', content: 'Hello!' }] },
  { signal: controller.signal, timeout: 60_000 }
)) {
  appendToUI(chunk);
}

// Non-streaming completion (full OpenAI-compatible response object)
const res = await link.complete(
  { model: chatModel.id, temperature: 0.2, messages },
  { signal: controller.signal, timeout: 60_000 }
);

// Vector embeddings (OpenAI Embeddings API format, new in v0.2)
if (embedModel) {
  const emb = await link.embed({
    model: embedModel.id,
    input: ['First concept', 'Second concept'],
  });
  console.log(emb.data[0].embedding);
}

// Revoke this site's own grant
await link.disconnect();
```

### Methods & exports

- `PROTOCOL_VERSION` — `'0.2'`.
- `LocalLink.discover({ ports = [7465, 7466, 7467], timeout = 1500 })` — Probes ports in parallel and resolves to the first responding bridge URL (in port order), or `null`.
- `LocalLink.probe({ ports, timeout })` — Like `discover()`, returning `{ base, protocol, version, capabilities, bridge }` or `null`.
- `LocalLink.resume(discoverOptions)` — Reuses a stored token from `localStorage` if still valid; returns `LocalLink | null`.
- `LocalLink.connect({ appName, onCode, signal, ...discoverOptions })` — Resumes or starts interactive pairing; resolves to `LocalLink`.
- `link.models()` — Returns granted models with `capabilities`, `context_length`, and `max_parallel`.
- `link.chat(request, { signal, timeout })` — Async generator yielding streamed text deltas.
- `link.complete(request, { signal, timeout })` — Resolves to the OpenAI-style chat completion JSON response.
- `link.embed(request, { signal, timeout })` — Resolves to the OpenAI-style embeddings JSON response.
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

## Test

```bash
npm test
```

## License

MIT
