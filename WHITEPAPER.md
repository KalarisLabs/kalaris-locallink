# LocalLink: A Consent-First Loopback Protocol for Browser-to-Local AI Inference

**Version:** 0.2 (Draft)  
**Organization:** KalarisLabs  
**Date:** November 2026  
**Reference Implementation:** [`KalarisLabs/kalaris-locallink`](https://github.com/KalarisLabs/kalaris-locallink)

---

## Abstract

Local AI inference has matured rapidly: modern laptops and workstations routinely run capable language and embedding models locally via Ollama, LM Studio, `llama.cpp`, Jan, and vLLM. Yet web applications remain largely cut off from this compute. Local model servers bind to inconsistent ports, omit Cross-Origin Resource Sharing (CORS) headers, and provide no per-site consent boundary — forcing web developers either to proxy all traffic through paid cloud APIs or to ask users to disable browser security controls and paste API keys.

**LocalLink** is a minimal, zero-dependency loopback protocol (`v0.2`) that bridges any `https://` web application to AI models running on the visitor's own machine. It introduces a lightweight local bridge on `127.0.0.1:7465` that provides three missing primitives: (1) a single, non-fingerprinting discovery address, (2) out-of-band, origin-bound user consent with per-model allow-lists, and (3) a uniform OpenAI-compatible interface for streaming chat completions, vector embeddings, and model capability metadata. Prompts, inputs, and outputs travel strictly between the browser tab and loopback — never through a third-party server.

We present the protocol architecture, formalize its security model against common browser-to-loopback attacks (DNS rebinding, cross-origin self-approval, token theft, and hardware fingerprinting), report lessons from deploying a zero-backend web application (*Derivative*) on GitHub Pages against local models, and outline how bundling LocalLink into desktop and scientific workbenches solves the cold-start distribution problem for privacy-focused power users.

---

## 1. Motivation & Problem Statement

Web applications are the dominant delivery medium for modern software — including research tools, literature explorers, coding assistants, and interactive notebooks. At the same time, a growing cohort of power users, researchers, and privacy-sensitive teams already run local AI models on Apple Silicon workstations, desktop GPUs, or institutional servers.

Today, connecting a public web page (`https://app.example`) to a local model server fails for four structural reasons:

1. **Fragmented local endpoints.** Ollama listens on `:11434`, LM Studio on `:1234`, `llama.cpp` on `:8080`, Jan on `:1337`, and custom vLLM or SSH-tunneled servers on arbitrary ports. Web apps cannot reliably guess where a user's models live.
2. **Missing browser headers.** Local inference servers are built for local CLI tools, not cross-origin browsers. Most reject cross-origin fetches or lack `Access-Control-Allow-Private-Network` preflight handling required by Chromium's Private Network Access (PNA) specification.
3. **Zero consent boundary.** Even if a user manually enables `CORS=*` on Ollama or LM Studio, *every* tab in the user's browser — including untrusted websites and third-party ad scripts — can silently enumerate installed models and burn the user's GPU.
4. **No capability or concurrency signaling.** Local models run on constrained, largely serial hardware (`max_parallel = 1`) and mix chat, embedding, and vision models under one `/v1/models` list. Web apps designed for elastic cloud APIs blindly fan out 20 concurrent requests, wedging the user's machine.

Existing workarounds all fail on at least one axis:
- **Cloud-only APIs** impose recurring per-token costs on developers and force sensitive data (unpublished manuscripts, clinical notes, proprietary code) off the user's machine.
- **In-browser WebGPU / WASM inference** requires downloading multi-gigabyte weights into browser storage per origin, duplicates models the user already installed locally, and lags native runtimes (MLX, CUDA, Metal) in throughput and context length.
- **Browser extensions** fragment across Chrome/Firefox/Safari stores, require broad host permissions, and create a maintenance tax for every vendor.

LocalLink takes a different approach: a single, tiny, auditable loopback daemon speaking an open HTTP protocol that any web page can adopt with one zero-dependency ES module.

---

## 2. Design Principles

LocalLink is governed by five deliberate constraints:

1. **Consent before visibility.** An unpaired website cannot learn which models, backends, or hardware exist on the user's machine. Discovery reveals only that a bridge is present and which protocol version it speaks.
2. **Origin-bound grants.** Every token is cryptographically bound to the browser-enforced `Origin` header (`https://app.example`), stored only as a SHA-256 hash on disk, and scoped to the specific models the user approved.
3. **OpenAI-compatible data plane.** Chat completions and embeddings reuse the standard OpenAI JSON and Server-Sent Events (SSE) wire formats, allowing the bridge to proxy transparently to Ollama, LM Studio, `llama.cpp`, Jan, or vLLM without translating payloads.
4. **Zero-dependency minimalism.** Both the reference bridge (`locallink-bridge.mjs`) and the browser SDK (`locallink.js`) have zero third-party dependencies, making them trivial to audit, bundle, and embed inside desktop applications.
5. **Graceful degradation.** Websites treat LocalLink as an optional compute provider alongside cloud models. When no bridge is detected, the site falls back cleanly or guides power users to start one.

---

## 3. Protocol Architecture (`v0.2`)

LocalLink defines three roles:

```text
┌─────────────────────────────────────────────────────────────┐
│  Site (Browser Tab: https://app.example)                    │
│  Imports sdk/locallink.js (ES module, zero dependencies)    │
└──────────────────────────┬──────────────────────────────────┘
                           │  HTTP/1.1 to 127.0.0.1:7465
                           │  CORS + PNA + Bearer Token
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Bridge (127.0.0.1:7465..7467)                              │
│  • Discovery (/.well-known/locallink)                       │
│  • Out-of-band pairing & approval UI (/approve?k=<secret>)  │
│  • Origin-bound grant enforcement (~/.locallink/grants.json)│
│  • Model capability normalization & proxy                   │
└──────────┬───────────────────────┬──────────────────────────┘
           │                       │
           ▼                       ▼
  Ollama (:11434)          LM Studio (:1234)  ... llama.cpp, Jan, vLLM
```

### 3.1 Loopback Transport & Discovery
The bridge binds exclusively to `127.0.0.1` on port `7465` (falling back to `7466` or `7467`). Because modern browsers treat `http://127.0.0.1` as a potentially trustworthy origin, public `https://` sites (such as GitHub Pages) can fetch it without mixed-content blocking.

The SDK probes all three ports in parallel via `GET /.well-known/locallink`, returning the lowest responding port:

```json
{
  "protocol": "locallink",
  "version": "0.2",
  "capabilities": ["chat", "embeddings"],
  "bridge": { "name": "locallink-bridge", "version": "0.2.0" }
}
```

### 3.2 Out-of-Band Pairing & Consent
When a user clicks "Connect local model", the site calls `POST /locallink/v1/pair` with an optional display `app_name`. The bridge verifies that `Origin` is a secure context (`https://…` or `http://localhost` / `127.0.0.1`), generates a 6-digit verification code (e.g., `482-917`), an opaque `request_id`, and an unguessable approval `secret`.

- The site receives `{ request_id, code, expires_in: 120 }` and displays `code` on the page.
- The bridge opens `http://127.0.0.1:<port>/approve?k=<secret>` in the user's browser.
- The approval page displays the true `Origin` header, the 6-digit code, and checkboxes for every discovered local model (plus an optional *"Also models I add later"* toggle).
- The site polls `GET /locallink/v1/pair/<request_id>`. Once the user clicks **Allow**, the bridge returns the bearer token (`ll_…`) **exactly once**, deletes the pending request, and persists `sha256(token)` alongside the origin and model allow-list.

Returning visitors reconnect silently via `LocalLink.resume()`, which verifies the stored token against `GET /locallink/v1/session` without prompting.

### 3.3 Model Discovery & Capability Metadata (`v0.2`)
Authenticated sites query `GET /locallink/v1/models`. Each model ID is namespaced as `<backend>/<model_name>` and normalized with metadata introduced in `v0.2`:

```json
{
  "id": "lmstudio/nvidia/nemotron-3-nano-4b",
  "object": "model",
  "backend": "lmstudio",
  "name": "nvidia/nemotron-3-nano-4b",
  "capabilities": ["chat"],
  "context_length": 32768,
  "max_parallel": 1
}
```

- `capabilities` distinguishes `"chat"`, `"embeddings"`, and `"vision"` models so apps never accidentally send a chat prompt to an embedding model.
- `context_length` helps web apps budget prompts and document chunks.
- `max_parallel` signals safe concurrency (defaulting to `1` for local single-GPU runtimes) so pipelines avoid queuing dozens of simultaneous requests.

### 3.4 Chat Completions & Embeddings (`v0.2`)
Both data-plane endpoints enforce token validity, exact `Origin` match, and per-model grant membership before stripping `<backend>/` and proxying to the backend:

- **`POST /locallink/v1/chat/completions`** — Supports both non-streaming JSON and streaming SSE (`stream: true`), passes through OpenAI fields such as `temperature`, `max_tokens`, and `response_format` verbatim, and propagates client aborts (`AbortController`) to cancel upstream generation immediately.
- **`POST /locallink/v1/embeddings`** *(new in `v0.2`)* — Proxies OpenAI-format embedding requests (`{ model, input }`) to `${backend}/v1/embeddings`, enabling zero-backend semantic search, RAG, and clustering entirely inside the browser.

---

## 4. Security Analysis & Threat Model

Exposing a local HTTP service to arbitrary browser tabs requires careful defense against well-known loopback attack classes.

| Threat | Mitigation in LocalLink |
| --- | --- |
| **Silent GPU hijacking by any website** | Every data endpoint requires a bearer token issued through explicit out-of-band user approval (`401 invalid_token` otherwise). |
| **Cross-origin self-approval / clickjacking** | The approval secret `k` is never sent to the requesting site; `/approve` sends `X-Frame-Options: DENY`, `frame-ancestors 'none'`, strict CSP, and zero CORS headers; `POST /approve` rejects any `Origin` other than the bridge's own loopback origin. |
| **Token exfiltration & replay from another site** | Every authenticated request checks `grant.origin === req.headers.origin`. Because `Origin` is a forbidden header controlled by the browser, a token stolen from `site-a.example` cannot be used by `site-b.example`. |
| **DNS rebinding** | The bridge strictly allow-lists `Host: 127.0.0.1:<port>` and `Host: localhost:<port>`, rejecting all other `Host` headers with `403 bad_host`. |
| **Approval prompt spam** | Hard rate limits: max 1 pending request per origin (`429 pair_pending`), 30-second cooldown after denial (`429 pair_cooldown`), 120-second TTL, and max 5 concurrent pending requests globally. |
| **Model / hardware fingerprinting** | `/.well-known/locallink` is static per bridge build and reveals zero model or hardware information until after consent. |
| **Credential leakage at rest** | Grants on disk (`~/.locallink/grants.json`, mode `0600`) store only SHA-256 hashes of issued tokens, never plaintext tokens. |

### Explicitly Out of Scope
Local software already executing on the user's machine outside the browser can forge `Origin` headers or connect to Ollama/LM Studio directly; LocalLink protects the user's local models from **untrusted web origins**, not from compromised local binaries.

---

## 5. Case Study: *Derivative* on GitHub Pages

To validate LocalLink beyond a toy chat interface, we built and deployed **Derivative** ([`mcnoob12.github.io/derivative`](https://mcnoob12.github.io/derivative/)), a 100% static cross-domain idea-discovery web application hosted on GitHub Pages with no backend server.

Derivative loads a 420-idea curated research pool in the browser and uses LocalLink to run a multi-stage workflow against local models (tested live on `https://mcnoob12.github.io` against LM Studio running `bonsai-27b-mlx` and `nvidia/nemotron-3-nano-4b`):

1. **Streaming brainstorming** (`link.chat`) to sharpen a user's idea.
2. **Structured JSON extraction** (`link.complete` + client-side schema validation + 1 retry + `<think>` tag stripping).
3. **Multi-lens reframing** ("What else does this mean?") generating 4–6 alternative principles.
4. **Serial candidate judging & derivative synthesis** across retrieved pool ideas with live `AbortController` cancellation.

### Lessons That Drove `v0.2`
Building a real retrieval-and-synthesis app on `v0.1` immediately surfaced four concrete protocol gaps that shaped `v0.2`:

1. **Embeddings are essential for static AI apps.** Without `/locallink/v1/embeddings`, Derivative had to fall back from dense vector search (`bge-small-en-v1.5`) to client-side TF-IDF when moving to static hosting. Adding `/locallink/v1/embeddings` in `v0.2` removes the last reason a retrieval web app needs a server.
2. **Concurrency & cancellation matter.** Local models are typically serial; advertising `max_parallel` and cleanly propagating `AbortSignal` prevents apps from overwhelming the user's GPU or locking the UI.
3. **Model capabilities must be explicit.** Local servers mix chat and embedding models in `/v1/models`; separating them via `capabilities` prevents user confusion and broken calls.
4. **Parallel discovery & SSE robustness.** Probing `7465–7467` in parallel cut worst-case cold discovery from 4.5s to 1.5s, and flushing trailing SSE buffers fixed last-token truncation on servers that omit a final newline.

---

## 6. Deployment & Ecosystem Strategy

A common objection to loopback protocols is the **cold-start friction** of asking end users to run a daemon in a terminal. This friction disappears when LocalLink is positioned accurately:

- **Target audience: power users, researchers, and privacy-first teams.** General consumers are happy to pay for hosted cloud models. Scientists handling unpublished data, clinical/genomic researchers, engineers working on proprietary code, and local-GPU power users *actively want* local execution and already run Ollama, LM Studio, or vLLM.
- **Bundled distribution inside workbenches.** Rather than relying on standalone CLI installs, LocalLink is designed to be bundled directly inside desktop and scientific workbench suites (such as KalarisLabs' workbench tools) as a quiet background service or single toggle. Once installed once, *every* web-based workbench module and third-party LocalLink web app lights up with private local compute at zero marginal cloud cost.

---

## 7. Roadmap (`v0.3+`)

Future iterations of LocalLink will focus on preserving the protocol's minimalism while expanding coverage for scientific and agentic web apps:

- **Multimodal / vision guidance:** Standardized capability advertising for image/PDF-page inputs via OpenAI's vision message content blocks.
- **Custom & SSH-tunneled backend configuration:** Persisted user-managed backend entries (e.g., university or lab vLLM clusters forwarded via `ssh -L`) manageable from a bundled workbench UI.
- **Optional per-site budgets:** Soft rate or token limits configurable on the approval screen for long-running background web tabs.
- **Packaging:** Native lightweight tray/menu-bar binary and `npx kalaris-locallink` distribution alongside workbench bundling.

---

## 8. Conclusion

LocalLink demonstrates that bridging public web applications to local AI models does not require browser extensions, cloud relays, or weakened security. With a ~400-line zero-dependency loopback bridge and a ~170-line browser SDK, `v0.2` gives web apps consent-first access to local chat models, vector embeddings, and model metadata — turning static sites into private, zero-cloud-cost AI tools for power users and scientific workflows.
