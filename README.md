# Production Anti-Bot Automation - Architecture & Engineering Decisions

A generalized case study on building RPA that runs reliably in production against systems that
actively try to block automation: WAFs, browser fingerprinting, hCaptcha, reCAPTCHA, and
server-side IP-reputation scoring.

No client names, no specific targets, no proprietary code - only the architecture and the
reasoning behind each decision.

---

## The problem

"Automate a form submission" is trivial. "Automate it against a system engineered to detect and
reject automation, at scale, 24/7, with a legal document as the output" is a different discipline.
Each target uses a *different* anti-bot stack, and the interesting engineering is in the failure
modes - the cases where a solved captcha still gets rejected, or a form that works in a browser
silently fails when scripted.

The architecture below is what survived contact with production.

---

## System architecture (high level)

```
                       ┌─────────────────────────────┐
   Client / caller ───▶│   HTTP API (per-process      │
                       │   endpoints, JSON in/out)     │
                       └──────────────┬───────────────┘
                                      │
                          ┌───────────▼───────────┐
                          │  Orchestrator          │
                          │  · bounded queue       │
                          │  · concurrency lock     │
                          │  · retry / backoff      │
                          └───────────┬───────────┘
                                      │  (one slot per heavy worker)
              ┌───────────────────────┼───────────────────────┐
              ▼                       ▼                       ▼
     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
     │ Automation      │     │ Automation      │     │ Automation      │
     │ worker          │     │ worker (raw     │     │ worker (cert    │
     │ (stealth browser)│    │  HTTP replay)   │     │  auth / A1)     │
     └───────┬────────┘     └───────┬────────┘     └───────┬────────┘
             │                      │                      │
             ▼                      ▼                      ▼
     ┌──────────────────────────────────────────────────────────┐
     │  Shared services                                          │
     │   · Captcha layer (solver A → solver B → AI-vision)       │
     │   · Egress control (residential/clean IP where required)  │
     │   · Artifact store + retention (auto-purge, PII hygiene)  │
     └───────────────────────────┬──────────────────────────────┘
                                 ▼
                     ┌──────────────────────┐
                     │ Target portal          │
                     └──────────────────────┘

     Cross-cutting: structured logging · deterministic error taxonomy ·
                    monitoring panel · real-time failure alerts · webhooks
```

Key structural decisions:

- **One HTTP endpoint per process**, each returning a **deterministic, structured JSON result**
  (never a scraped blob). Downstream systems integrate against a stable contract, not the portal.
- **The orchestrator owns concurrency**, not the workers. A single bounded queue + lock protects
  a shared, memory-heavy resource (browsers) from OOM.
- **Workers are pluggable strategies** - a stealth browser, a raw-HTTP replayer, and a
  certificate-auth flow are interchangeable behind the same interface. The right one is chosen per
  target, not per project.

---

## Core components

### 1. Captcha resolution layer

Captcha is not one problem; it's several, and they fail differently. The layer is built as a
**chain of strategies with fallback**, not a single call.

| Captcha type | Approach | Notes |
|---|---|---|
| **reCAPTCHA v2 (checkbox)** | Solve token via provider → inject into `g-recaptcha-response` → **override `getResponse()`** and **fire the site's registered callback** | Setting only the textarea fails on sites that validate client-side. |
| **reCAPTCHA v3 (score)** | Provider solve for the action/score; treated as reputation-driven | Low score → the site silently degrades; fingerprint + IP matter more than the token. |
| **hCaptcha (visible/invisible)** | Provider solve; token carries a proof-of-work (HSW) and a **trust score** | See the critical lesson below - the token can be *valid* and still rejected. |
| **Image / text (OCR)** | OCR provider with **length/case hints** | Constraints (`minLength`, `maxLength`, case) dramatically improve accuracy on spaced glyphs. |
| **Fallback: AI vision** | A multimodal LLM as a last resort - screenshot the challenge grid, ask for the matching tiles | Useful when specialized solvers refuse a target or return low quality. |

Design principles for this layer:

- **Multi-provider fallback.** Providers have outages, per-type worker shortages, and *domain
  blocklists* (many refuse government or high-sensitivity targets). The layer tries provider A,
  falls back to provider B, and finally to AI vision - each behind one interface.
- **A solved captcha is not a passed captcha.** The token still has to be *accepted* server-side.
  The layer distinguishes "couldn't solve" from "solved but rejected" - they need different fixes.
- **Cost-aware.** Cheap OCR before expensive vision; passive-pass (no solve at all) before any
  paid call.

### 2. Stealth browser configuration (anti-fingerprinting)

For score-based anti-bot, a plain headless browser is detected instantly. The automation runs a
**hardened, anti-detect browser** (Camoufox-class - a stealth Firefox build) configured to look
like a real user:

- **Consistent fingerprint surface** - the browser spoofs a coherent set of signals (navigator,
  screen, fonts, canvas/WebGL, timezone). Coherence matters more than any single value: a mismatch
  (e.g., a US timezone behind a Brazilian IP) is itself a detection signal.
- **WebRTC leak protection** - without it, WebRTC can expose the *real* egress IP even behind a
  proxy, producing a fingerprint/IP contradiction that tanks the trust score. This alone explained
  a whole class of "solved but rejected" failures.
- **Geo/locale alignment with egress** - locale, timezone, and geolocation are pinned to match the
  IP the traffic actually exits from.
- **Humanized interaction** - bezier-curve mouse paths, per-character typing delays, and natural
  dwell times, so timing/behavior signals don't flag the session.
- **Headful when it matters** - for the hardest score gates, a real windowed session scores higher
  than headless; the trade-off is infra cost.

The payoff: on a good-reputation egress, a well-configured stealth browser frequently gets a
**passive pass** - the captcha never even shows a challenge. That's the cheapest, most robust
outcome, so it's the first thing the design optimizes for.

### 3. Certificate-based login (A1 digital certificate)

Some portals authenticate with a client-side **A1 digital certificate** (an in-file `.pfx`), not a
password.

- The certificate is supplied **per request** and loaded as a **client TLS certificate** into an
  ephemeral browser/HTTP context - it authenticates the session and is **never persisted**.
- Where the OS/browser raises a **native certificate-selection dialog** (outside the DOM, so
  unreachable by normal page automation), a dedicated OS-level handler resolves it deterministically
  - waiting for the dialog, selecting the right certificate, and confirming, with retries.
- The identity that *authenticates* is decoupled from the subject the document is *issued for*, so
  one authenticating certificate can drive lookups for many subjects.

### 4. Internal API reverse engineering vs. UI automation

The default instinct is to automate the visible UI. In practice, driving the rendered page is the
*fragile* path. The stronger pattern is to **find what the server actually validates and talk to
that directly.**

- **The rendered DOM lies.** JavaScript hides fields, injects client-side gates, and re-renders on
  failure. Diffing the **raw HTML** (a plain fetch) against the **rendered DOM** repeatedly exposed
  required fields the browser was hiding - including entire secondary captchas.
- **Session-token pattern.** Behind most modern SPAs is a clean JSON API and a **session token
  issued once the human-gate is passed**. Solve the gate a single time, capture the token, and then
  read structured data from the API - no brittle selectors, far less to break, and often the token
  is **not bound to the solving session's IP**, letting the expensive step and the bulk work run in
  different places.
- **Raw-HTTP replay.** Once the request flow is understood, replaying it as raw HTTP requests
  (session cookie → fetch challenge assets → solve → POST) is faster, more reliable, and has no
  headless browser to detect. Several flows that were unwinnable in a browser (client-side
  validation gates) submitted cleanly as raw HTTP.

**Decision heuristic:**

| Situation | Use |
|---|---|
| Stable internal JSON API + token obtainable | **Raw HTTP / API** |
| Client-side JS gate blocks scripted submit | **Raw HTTP** (bypasses the gate; server validates) |
| Heavy anti-detect scoring, needs real browser signals | **Stealth browser** |
| Native OS dialogs / certificate selection | **Browser + OS-level handler** |

### 5. Resilience - concurrency, retry, backoff, alerts

- **Bounded concurrency + queue.** Each browser worker is memory-heavy; unbounded parallelism =
  OOM and a dead API. A single lock caps in-flight work (a small N) and queues the overflow -
  requests wait, they don't fail. Queue-full returns an explicit *retryable* signal.
- **Deterministic error taxonomy.** Every failure maps to a typed code with an HTTP status and a
  `retryable` flag (invalid input, captcha-not-solved, target-unavailable, data-mismatch, timeout,
  internal). Callers get a contract, not a stack trace.
- **Retry with backoff** on transient classes only (provider worker shortage, portal slowness),
  with spacing so retries don't hammer a struggling upstream. Non-transient failures (bad input,
  data mismatch) fail fast - retrying wastes money and time.
- **Global safety net.** Unhandled rejections are logged and swallowed; a corrupted state exits
  non-zero so the process manager restarts cleanly (fail-safe, not fail-silent).
- **Observability.** A monitoring panel records every execution (which automation, input, status,
  timing) with **real-time failure alerts**, plus log rotation and **automatic artifact purge** so
  documents containing personal data don't accumulate on disk (privacy hygiene).

---

## Challenge → Solution (by portal type)

| Portal profile | Primary obstacle | Solution pattern |
|---|---|---|
| Legacy form (classic server-rendered) | Text/OCR captcha, sometimes a hidden second captcha | Raw-HTTP replay + OCR (with length/case hints); diff raw HTML vs DOM |
| Modern SPA + internal API | Fragile DOM, token-gated API | Solve gate once → capture session token → read the JSON API |
| Score-based anti-bot (invisible captcha) | **IP reputation**, not fingerprint | Clean/residential egress + stealth browser → passive pass; solving alone is insufficient |
| Client-side validation gate | JS blocks scripted submit | Bypass the browser: replay as raw HTTP; let the server validate the token |
| Certificate-authenticated portal | A1 cert + native OS dialog | Per-request cert as client TLS + OS-level dialog handler |
| Provider-hostile target | Solver refuses the domain / no workers | Multi-provider fallback → AI-vision fallback |

---

## Lessons learned (generalized real cases)

**1. It's the IP, not the browser.**
Days went into perfecting fingerprint stealth on a score-based gate; the token was still rejected.
The controlled test that settled it: a **human, solving the captcha manually**, was rejected from a
datacenter IP and accepted from a residential one - *same everything else*. For reputation-scored
anti-bot, **IP reputation frequently dominates browser fingerprint.** A perfectly solved captcha
from a flagged IP is worthless. Architectural consequence: egress reputation became a first-class
infrastructure concern, and the design optimizes for a *passive pass* from a clean egress rather
than for ever-better solving.

**2. The rendered DOM lies - read the raw HTTP.**
A form appeared to have a single captcha. Solving it, the submit was silently rejected every time,
with no error. A plain `fetch` of the raw HTML revealed a **second captcha, hidden by the page's
JavaScript**, that the server also required. Fix: stop trusting the browser, replay the flow as raw
HTTP, solve **both** challenges, POST directly. General rule: when a browser flow mysteriously
fails, **diff raw HTML against the rendered DOM** - JS hides what the server actually checks.

**3. Solve once, reuse the session.**
Re-solving a captcha per request is slow and expensive. Behind one SPA, the captcha unlocked a
**session token that was not bound to the solving IP** and worked for the underlying JSON API. That
let the pipeline **separate the human-gate (rare, expensive, needs a clean environment) from the
data fetch (cheap, high-volume, runs anywhere).** Design principle: treat the captcha as a *gate to
a token*, not as a per-call tax - then move the token to wherever the volume is.

---

## Meta-principles

- **There is no permanent bypass.** Anti-bot is an arms race; the deliverable is a *disciplined
  diagnostic loop*, not a magic trick: capture the real request, find what the server truly
  validates, attack that - not what the page shows you.
- **Design for the failure mode, not the happy path.** The happy path is a day of work; the
  failure modes are the architecture.
- **Cheapest correct path first.** Passive pass → OCR → specialized solver → AI vision. Never pay
  for a step you can skip.
- **Stable contracts over scraped output.** Downstream systems should depend on a typed JSON
  result and a deterministic error taxonomy, never on the target's HTML.

---

**Author:** [Pedro Toscano](https://github.com/pedro12u) - Automation & Anti-Bot Engineer

No client names, no proprietary code, no specific portal identities. This documents the
architecture and reasoning only.
