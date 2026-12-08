# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-12-08

- Raised the image limits to match the Decisions API docs as updated by
  SubQ on 2026-12-07: images may now total **23 MiB** decoded per request
  (was 8 MiB) and the request body may be up to **32 MiB** (was 13 MiB).
  The server's local validation, tool descriptions, and README now
  enforce and document 23 MiB / 32 MiB, so requests totalling 9–23 MiB of
  images — valid at the API since the change — no longer fail fast
  locally. Per-image limit (4 MiB) and image count (16) are unchanged.
- The new `413` `request_too_large` error (request body over 32 MiB) is
  now mapped to a clear message, with the API's `error_type` and detail
  surfaced as for the other statuses.
- The MCP server now reports version 0.5.0.

## [0.4.0] - 2026-12-05

- Choice-question limit corrected to **2–2,500 options**. SubQ revised
  the Snap 1.3 limit a day after launch: the Decisions API docs and
  release notes now state 2,500 options per choice question, not the
  10,000 documented on 2026-12-04 (and recorded in the 0.3.0 entry
  below). The server's local validation, tool descriptions, and README
  now enforce and document 2–2,500, so requests with more than 2,500
  options fail fast locally instead of being rejected by the API with
  422. Nothing else changes: 16 images, 256 questions, 384K context,
  pricing, and the Snap 1.3 default are unchanged.
- The MCP server now reports version 0.4.0.

## [0.3.0] - 2026-12-04

- Default Snap model is now `subq-snap-1.3`. SubQ released Snap 1.3 on
  2026-12-04 and retired `subq-snap-1.2` the same day (requests to 1.2,
  1.1, and `subq-snap-preview` are now routed to 1.3), so the server's
  default (and the `SUBQ_SNAP_MODEL` default, the tool descriptions, and
  the examples) now point at 1.3. Anyone who pinned `subq-snap-1.2`
  explicitly should move to `subq-snap-1.3` (or the `subq-snap-latest`
  alias). Per SubQ, 1.3 is more accurate, better calibrated, and faster
  than 1.2, and thresholds should be retested as decisions and
  probabilities may differ.
- Raised the request limits to match the 1.3 docs: up to **16 images**
  (was 4), **256 questions** (was 128), and **10,000 options** per choice
  question (was 255). Per-image (4 MiB), total-image (8 MiB), body
  (13 MiB), and context-window (384K tokens) limits are unchanged, as
  are the question types, the score levels (2–10), and the error codes.
- Image input now bills at $0.08 per 1M tokens (twice the text input
  rate); text input stays at $0.04 per 1M tokens and output is free.
  The README pricing note now says so.
- Also corrected the 0.2.0 entry below: `subq-snap-1.1` actually retired
  on 2026-11-11, not 2026-11-25 as that entry stated.
- The MCP server now reports version 0.3.0 (the `McpServer` version
  string was still 0.1.0).

## [0.2.0] - 2026-11-11

- Default Snap model is now `subq-snap-1.2`. SubQ deprecated
  `subq-snap-1.1` on 2026-11-11 and retired it on 2026-11-11 (the
  2026-11-25 date in this entry as first published was wrong), so the
  server's default (and the `SUBQ_SNAP_MODEL` default, the tool
  descriptions, and the examples) now point at 1.2. Anyone who pinned
  `subq-snap-1.1` explicitly should move to `subq-snap-1.2` (or the
  `subq-snap-latest` alias) before the retirement date. No tool, schema,
  or behaviour changes: the Decisions API contract — endpoints, question
  types, limits, pricing ($0.04/1M input, output free), and error codes —
  is unchanged in the 1.2 docs.
- Corrected the README's image-token note: each image costs 66 to about
  1,600 input tokens by resolution (previously stated as roughly 64–256),
  per the live Decisions API documentation.

## [0.1.2] - 2026-10-25

- Updated `zod` to 4.x (major dependency upgrade, adopted deliberately
  after a trial against a copy of the package). No tool, schema, or
  behaviour changes: typecheck, build, and all 18 tests pass, and
  validation error messages are unchanged.

## [0.1.1] - 2026-10-23

- Updated `@modelcontextprotocol/sdk` to 1.32.2 (patch release within the declared range). No tool, schema, or behaviour changes.

## [0.1.0] - 2026-10-23

### Added

- Initial release of `subq-snap-mcp`, a Model Context Protocol (stdio)
  server wrapping SubQ's Snap decision model (`subq-snap-1.1`, Decisions
  API at `POST /v1/systemone`).
- Tools: `snap_decide` (up to 128 typed questions in one call),
  `snap_choice`, `snap_score` (2–10 levels, probability-weighted score
  with legend), `snap_noul`, and `snap_list_models` (`GET /v1/models`,
  OpenAI-compatible list shape).
- Image inputs on every decision tool: up to 4 PNG/JPEG/WebP images as
  `{mediaType, base64}`, with the documented limits (4 MiB each, 8 MiB
  total) checked locally before sending.
- Structured `instructions` and `criteria` (strings, JSON objects/arrays,
  or null), per the Decisions API documentation.
- Typed TypeScript Snap client with clear, credential-free error mapping,
  including the API's `{detail: {error_type, message}}` error bodies and
  the 402 insufficient-credits and 403 model-access statuses.
- Configuration via `SUBQ_API_KEY`, `SUBQ_BASE_URL`, and `SUBQ_SNAP_MODEL`
  environment variables. The server starts without a key; tools return a
  clear error naming the missing variable.
- Unit tests (vitest) using an injected fake fetch — no live network calls.
- GitHub Actions: CI on Node 20/22 plus a Bun build smoke job, and a
  publish workflow that releases to npm with provenance when a GitHub
  Release is published.
