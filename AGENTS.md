# workflow-sdk

TypeScript Agent & Workflow SDK with dual execution kernels: Antigravity (`engine: "antigravity"`, default) and pure-TS Vercel AI SDK (`engine: "ts"`).
Docs: [README](README.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Activate local hooks once with `bun run prepare` (`.githooks/`).
- Run `bun run verify` for full local verification (`typecheck`, `lint`, `test:coverage`, `build`).
- Manual live E2E requires local Magpie (`http://127.0.0.1:3425/v1`) to verify both `antigravity` and `ts` kernels end to end.

## Invariants

- Maintain parity across both kernels: `antigravity` (PEP 723 `python/bridge.py` via `uv` stdio JSON-RPC) and `ts` (`ai` + `@ai-sdk/openai`, no OS sandbox).
- Published tarball must ship both `dist/` (ESM + `.d.ts`) and `python/` (`bridge.py`), verified by `P1 Package` consumer import smoke tests.
- CI runs quality gates only (no automated CD workflow); releases use local `npm publish` only after verified CI.
- Never commit secrets, credentials, `.local/` artifacts, `dist/`, or `coverage/`.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)).

- `L1 Unit` enforces 90% statements/functions/lines and 85% branches on `src/**/*.ts` excluding `src/index.ts` ([vitest.config.ts](vitest.config.ts)).
- `L2 Runtime`: `N/A` (no runtime bindings); `L3 Integration`: `N/A` (in `L1 Unit` Vitest suite); `L4 E2E`: `manual` (live Magpie dual-kernel check).
