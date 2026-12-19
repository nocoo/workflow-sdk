<p align="center"><img src="assets/brand/icon.png" alt="@nocoo/workflow-sdk" width="160" /></p>
<h1 align="center">@nocoo/workflow-sdk</h1>
<p align="center">支持 Antigravity 与纯 TypeScript Vercel AI SDK 双内核的编排与智能体开发套件。</p>
<p align="center"><a href="docs/README.en.md">English</a></p>

## 这是什么

`@nocoo/workflow-sdk` 是与 `google-antigravity` Python SDK 对齐的 TypeScript Agent & Workflow SDK，在统一的强类型 API 背后提供两个可切换的执行内核：

1. **Antigravity 内核（`engine: "antigravity"`，默认）**：通过隔离的 `uv` stdio NDJSON 桥接（`python/bridge.py`）委托给官方 `google-antigravity` Python SDK（`localharness`），完整保留 `BuiltinTools`、`policies`、`saveDir` 与双向 TypeScript 工具回调。
2. **纯 TS 内核（`engine: "ts"`）**：基于 Vercel AI SDK（`ai` + `@ai-sdk/openai`）的轻量 OpenAI 兼容运行时，无 OS 级沙箱依赖，支持多轮对话历史、可选 `saveDir` 持久化、自定义/只读工具、`policy` 校验与 Zod / JSON Schema 结构化输出。

## 功能

- **双内核切换**：同一份 `LocalOpenAIAgentConfig` 只需切换 `engine` 即可在 Antigravity 沙箱内核与纯 TypeScript 内核之间切换。
- **类型安全工具与策略**：内置 `defineTool`、`CapabilitiesConfig`、`BuiltinTools` 与 `policy` 规则约束。
- **结构化输出与用量统计**：支持传入 Zod Schema，通过 `response.structuredOutput()` 获取强类型结果并读取 `response.usageMetadata`。

## 使用

```sh
bun add @nocoo/workflow-sdk zod
```

运行前提：

- Node.js `>= 22.0.0`
- `uv` 与 Python `>= 3.11`（仅使用 `engine: "antigravity"` 时需要）

最小示例：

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
  engine: "antigravity", // 切换为 "ts" 可使用零外部二进制的纯 TS 运行时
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

## 开发

```sh
bun install --frozen-lockfile
bun run build           # 编译 TypeScript 产物到 dist/
bun run verify          # 运行完整本地检查流水线
```

## 测试

```sh
bun run typecheck       # bun check --no-script
bun run lint            # bun lint --no-script --max-warnings=0
bun run format          # bun fmt --check --no-script
bun run test            # bun test
bun run test:coverage   # bun test --coverage (text + lcov)
```

## 技术栈

| 技术 | 用途 |
| --- | --- |
| TypeScript / Zod | 强类型 Agent、工具、策略与结构化输出契约 |
| Antigravity Bridge（Python / `uv`） | 默认执行内核，通过 stdio NDJSON 桥接内置工具与沙箱 |
| Vercel AI SDK（`ai` + `@ai-sdk/openai`） | 零外部二进制依赖的纯 TS OpenAI 兼容执行内核 |
| Bun 1.5 原生工具链 | 类型检查、Lint、格式化、单元测试、覆盖率与 `.d.ts` 构建 |

## 文档

- [AGENTS.md](AGENTS.md) — 仓库布局、质量槽位与工程规范

## 许可证

[MIT](LICENSE)
