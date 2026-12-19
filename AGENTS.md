# workflow-sdk

TypeScript Agent & Workflow SDK with dual execution kernels: Antigravity (`engine: "antigravity"`, default) and pure-TS Vercel AI SDK (`engine: "ts"`).
Docs: [README](README.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Activate local hooks once with `git config core.hooksPath .githooks`.
- Run `bun run verify` for full local verification (`check`: `fmt --check` + `lint --max-warnings=0` + `bun check`, `test:coverage`, `build`).
- `build` uses `bun build --no-bundle --dts --target=node --root=src --outdir=dist` rather than `--library` because `--library` bundles into `dist/index.js` (breaking `defaultBridgePath()` resolving `../../python/bridge.py` from `dist/engines/antigravity.js`) and emits a redundant `dist/package.json` omitting `python/`.
- Manual live E2E requires local Magpie (`http://127.0.0.1:3425/v1`) to verify both `antigravity` and `ts` kernels end to end.

## Invariants

- Maintain parity across both kernels: `antigravity` (PEP 723 `python/bridge.py` via `uv` stdio JSON-RPC) and `ts` (`ai` + `@ai-sdk/openai`, no OS sandbox).
- Published tarball must ship both `dist/` (ESM + `.d.ts`) and `python/` (`bridge.py`), verified by `P1 Package` consumer import smoke tests.
- CI runs quality gates only (no automated CD workflow); releases use local `npm publish` only after verified CI.
- Never commit secrets, credentials, `.local/` artifacts, `dist/`, or `coverage/`.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)).

- `L1 Unit` uses `bun test --coverage` with aggregate LCOV thresholds of 90% lines and 90% functions on `src/**/*.ts` excluding `src/index.ts` via `base-ci` `bun-test` (`lcov_gate.ts`). Bun 1.5 LCOV omits `BRF/BRH` branch records and ignores statements/branches thresholds; branch coverage is not gated in `L1`.
- `bun lint` replaces Biome without CSS/HTML rules (no CSS/HTML in this repo), `performance/noDelete`, or `security/noSecrets` (covered by G1 `gitleaks`).
- `L2 Runtime`: `N/A` (no runtime bindings); `L3 Integration`: `N/A` (in `L1 Unit` Bun test suite); `L4 E2E`: `manual` (live Magpie dual-kernel check).
