<p align="center"><img src="../assets/brand/icon.png" alt="@nocoo/workflow-sdk" width="160" /></p>
<h1 align="center">@nocoo/workflow-sdk</h1>
<p align="center">TypeScript Workflow &amp; Agent SDK with dual kernels: Antigravity (primary) and pure-TS Vercel AI SDK.</p>
<p align="center"><a href="../README.md">简体中文</a></p>

## What it does

`@nocoo/workflow-sdk` is a TypeScript Agent & Workflow SDK aligned with the `google-antigravity` Python SDK, supporting two swappable execution kernels behind one typed API:

1. **Antigravity kernel (`engine: "antigravity"`, default)** — delegates to the official `google-antigravity` Python SDK (`localharness`) via an isolated `uv` stdio NDJSON bridge (`python/bridge.py`), preserving full capabilities, `BuiltinTools`, `policies`, `saveDir`, and bidirectional TypeScript tool callbacks.
2. **Pure-TS kernel (`engine: "ts"`)** — lightweight OpenAI-compatible runtime powered by Vercel AI SDK (`ai` + `@ai-sdk/openai`), without OS-level sandboxing. Supports multi-turn history, optional `saveDir` persistence, custom/read-only tools, `policy` checks, and Zod / JSON Schema structured outputs.

## Features

- **Dual swappable kernels**: Switch `engine` on the same `LocalOpenAIAgentConfig` between the sandboxed Antigravity bridge and the pure TypeScript runtime.
- **Typed tools and policies**: Built-in `defineTool`, `CapabilitiesConfig`, `BuiltinTools`, and composable `policy` guards.
- **Structured outputs and usage metadata**: Pass a Zod schema and read strongly typed results via `response.structuredOutput()` alongside `response.usageMetadata`.

## Usage

```sh
bun add @nocoo/workflow-sdk zod
```

Requirements:

- Node.js `>= 22.0.0`
- `uv` + Python `>= 3.11` (required only when running `engine: "antigravity"`)

Quick start:

```ts
import {
  Agent,
  BuiltinTools,
  CapabilitiesConfig,
  LocalOpenAIAgentConfig,
  defineTool,
  policy,
} from "@nocoo/workflow-sdk";
import { z } from "zod";

const ReportSchema = z.object({
  summary: z.string(),
  highlights: z.array(z.string()),
});

const getStats = defineTool({
  name: "get_stats",
  description: "Fetch daily metrics",
  inputSchema: z.object({ day: z.string() }),
  execute: async ({ day }) => ({ day, count: 42 }),
});

const config = new LocalOpenAIAgentConfig({
  engine: "antigravity", // Switch to "ts" for zero-binary pure-TS runtime
  baseUrl: "http://127.0.0.1:3425/v1",
  model: "group/workflow",
  apiKey: "magpie",
  systemInstructions: "Summarize the metrics concisely.",
  capabilities: new CapabilitiesConfig({
    enabledTools: [BuiltinTools.FINISH],
    enableSubagents: false,
  }),
  policies: [policy.allowAll()],
  tools: [getStats],
  responseSchema: ReportSchema,
});

await using agent = await Agent.create(config);
const response = await agent.chat("Analyze today's metrics.");
const data = await response.structuredOutput();
console.log(data, response.usageMetadata);
```

## Development

```sh
bun install --frozen-lockfile
bun run build           # Compile TypeScript output into dist/
bun run verify          # Run the full local verification pipeline
```

## Tests

```sh
bun run typecheck       # bun check --no-script
bun run lint            # bun lint --no-script --max-warnings=0
bun run format          # bun fmt --check --no-script
bun run test            # bun test
bun run test:coverage   # bun test --coverage (text + lcov)
```

## Stack

| Technology | Role |
| --- | --- |
| TypeScript / Zod | Typed agent, tool, policy, and structured-output contracts |
| Antigravity Bridge (Python / `uv`) | Primary execution kernel over stdio NDJSON with built-in tools and sandboxing |
| Vercel AI SDK (`ai` + `@ai-sdk/openai`) | Zero-binary pure-TS OpenAI-compatible execution kernel |
| Bun 1.5 native toolchain | Typechecking, linting, formatting, unit tests, coverage, and `.d.ts` build |

## Documentation

- [AGENTS.md](../AGENTS.md) — Repository layout, quality slots, and engineering conventions

## License

[MIT](../LICENSE)
