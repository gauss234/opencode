# opencode 原理详解：从启动到工具调用

> 面向源码阅读者的中文导览。重点放在 **工具系统 (Tool System)** 上：opencode 如何把内置工具、插件工具和 MCP 工具统一暴露给大模型，再如何安全地执行它们。

---

## 1. 仓库总览

opencode 是一个 monorepo (Bun + Turborepo)，所有运行时核心位于：

```
packages/opencode/src/
├── agent/        # Agent (build/plan/explore/title 等) 定义与加载
├── auth/         # 各 Provider 的鉴权 (api key / oauth)
├── bus/          # 进程内事件总线
├── cli/          # 命令行入口 (opencode run / tui …)
├── command/      # 用户自定义 slash command
├── config/       # 解析 opencode.json / AGENTS.md / 环境变量
├── mcp/          # Model Context Protocol 客户端
├── permission/   # 工具调用的 allow/deny/ask 策略
├── plugin/       # 插件加载与 hook 触发
├── provider/     # 模型供应商封装 (anthropic / openai / opencode-zen …)
├── server/       # 与 TUI / IDE / Web 通信的 HTTP/WS 服务
├── session/      # 会话、消息、LLM 调用编排（核心循环在这里）
│   ├── session.ts        # Session/Message/Part 的 CRUD 与持久化
│   ├── llm.ts            # 把消息流交给 ai-sdk 的 streamText
│   ├── processor.ts      # 处理 streamText 返回的事件流
│   ├── prompt.ts         # 主循环 (run loop)、resolveTools、组合 system prompt
│   ├── compaction.ts     # 上下文压缩
│   └── message-v2.ts     # 消息/Part schema
├── tool/         # 内置工具实现 (read/edit/bash/grep/…) 与 registry
│   ├── tool.ts           # Tool.define / Tool.Context 定义
│   ├── registry.ts       # 工具注册表 (内置 + 自定义 + 插件)
│   ├── bash.ts read.ts edit.ts grep.ts glob.ts ...
│   └── *.txt             # 每个工具的 LLM 描述 (prompt)
└── ...
```

整套代码用 [`effect`](https://effect.website) 来组织：所有的服务都是 `Context.Service`，通过 `Layer` 拼接，最后由 CLI 入口 `provide` 到一起。**理解一个模块时，先找它的 `Service` / `layer` / `defaultLayer` 三件套**。

---

## 2. 启动到一次对话的整体流程

```
CLI (opencode run "...") 
  └─ 创建 / 加载 Session (sql 持久化)
       └─ SessionPrompt.prompt(input)              ← 入口 (session/prompt.ts)
            ├─ 构造 user message + parts
            ├─ runLoop(sessionID)                  ← step 循环
            │     ├─ 解析 agent / model
            │     ├─ resolveTools()                ← 把所有工具拼成 ai-sdk 的 Record<string, Tool>
            │     ├─ SystemPrompt(agent, model)    ← 拼装 system prompt
            │     ├─ SessionProcessor.create(...)
            │     └─ handle.process({ tools, ... })← 启动一次 streamText
            │           └─ LLM.stream(input)       ← session/llm.ts ：streamText
            │                 └─ AI SDK 流式事件
            │                       ├─ text-delta  → updatePart
            │                       ├─ tool-input-* → 创建 ToolPart (pending → running)
            │                       ├─ tool-call    → 实际触发 ai-sdk 调用 execute
            │                       ├─ tool-result  → completeToolCall
            │                       └─ finish-step  → 计费/usage/snapshot
            └─ 直到 finishReason ≠ "tool-calls" 或 step 上限
```

`runLoop` 是一个 **多轮 step 循环**：模型每发一组 tool-call，opencode 就在本进程里执行这些工具，把结果写回消息历史，然后再发下一轮——这就是“agent loop”。

---

## 3. Tool 抽象 (`packages/opencode/src/tool/tool.ts`)

opencode 把“工具”抽象成一个统一 schema，**对 LLM 暴露的形式与执行形式解耦**：

```ts
export interface Def<Parameters extends Schema.Decoder<unknown>, M extends Metadata> {
  id: string                        // 工具名，模型 tool-call 用它
  description: string               // LLM 看到的描述（来自同名 .txt）
  parameters: Parameters            // 用 effect/Schema 描述的入参，转 JSON Schema 给 LLM
  execute(args, ctx: Tool.Context): Effect.Effect<ExecuteResult<M>>
  formatValidationError?(error): string
}
```

`Tool.Context` 是工具拿到的“运行时上下文”，注意几个关键字段：

```ts
type Context = {
  sessionID, messageID, agent, callID
  abort: AbortSignal                // 取消信号，session 取消时一并 abort
  messages: MessageV2.WithParts[]   // 当前会话历史（read-only 视角）
  metadata({title, metadata}) → Effect      // 工具运行时刷新 UI 显示
  ask(req) → Effect                          // 请求权限：允许/拒绝/询问
}
```

### 3.1 `Tool.define`：注册一个新工具

```ts
export const ReadTool = Tool.define("read", Effect.gen(function* () {
  const fs = yield* AppFileSystem.Service
  // ... 拿到所需依赖
  return {
    description: DESCRIPTION,         // 来自 read.txt
    parameters: Parameters,           // Schema.Struct({ filePath, offset, limit })
    execute: (params, ctx) => run(params, ctx).pipe(Effect.orDie),
  }
}))
```

`define` 内部用 `wrap` 做了三件事，对每个工具自动加上：

1. **入参校验**：先把 LLM 传来的 `args` 用 `Schema.decodeUnknownEffect` 校验一次，失败时返回一段“请重写参数以满足 schema”的人类可读错误，让模型自我修复。
2. **OpenTelemetry span**：每次工具执行起一个 `Tool.execute` span，挂上 `tool.name / session.id / tool.call_id`。
3. **输出截断**：如果工具的 metadata 没显式给 `truncated`，就调用 `Truncate.Service` 把过长的 output 写到磁盘，返回一个 `outputPath` 让模型按需读取——避免一次工具结果就塞爆上下文窗口。

### 3.2 工具描述 (`*.txt`)

每个工具的 prompt 单独放一个 `.txt`，编译进二进制：

```
src/tool/read.ts  ← Schema、execute、ID
src/tool/read.txt ← LLM 看到的 description
```

这样写法的好处是：**修改“给模型看的话”不需要碰逻辑代码**，prompt 工程师可以独立维护文案。

---

## 4. 工具注册表 ToolRegistry (`tool/registry.ts`)

`ToolRegistry` 是把“所有可用工具”汇总起来，决定**当前这次调用具体暴露哪些工具**的中心。

```ts
export interface Interface {
  ids():     Effect.Effect<string[]>
  all():     Effect.Effect<Tool.Def[]>
  named():   Effect.Effect<{ task: TaskDef; read: ReadDef }>
  tools(model: { providerID, modelID, agent }): Effect.Effect<Tool.Def[]>  // ★ 真正给一次 LLM 请求用的
}
```

### 4.1 三类工具的来源

`State` 持有：

```ts
type State = {
  builtin: Tool.Def[]   // 编译进二进制
  custom:  Tool.Def[]   // 用户磁盘 / 插件
  task: TaskDef         // 命名引用（subagent）
  read: ReadDef         // 命名引用（在很多地方手动调用 read）
}
```

构建时按以下顺序注入：

1. **内置工具**（builtin）：`bash / read / glob / grep / edit / write / task / fetch / todo / search / code / skill / patch / question / lsp / plan / invalid`，按 `Tool.init(...)` 实例化。
2. **磁盘工具**：扫描 `config.directories()` 下的 `tool/*.{js,ts}` 与 `tools/*.{js,ts}`，动态 `import()` 后调用 `fromPlugin(...)` 包装。命名规则：默认导出 = `<filename>`，命名导出 = `<filename>_<exportName>`。
3. **插件工具**：遍历 `plugin.list()`，把每个 plugin 的 `tool` 字段也走 `fromPlugin(...)`。
4. **MCP 工具**：在 `session/prompt.ts` 的 `resolveTools()` 里**单独**接入（见下文 §6）。MCP 工具不进 registry，因为它们要在每次会话动态加载。

### 4.2 `tools(model)`：根据模型/agent 过滤

`tools()` 在每次发请求前调用，会再做一层过滤：

- **模型相关**：GPT-5 系开启 `apply_patch`、关闭 `edit/write`；其它模型相反。
- **`code` / `search`**：只在 `opencode` 自家 provider 或开启 `OPENCODE_ENABLE_EXA` 时启用（背后是 Exa）。
- **flag**：实验性的 `lsp` / `plan` 仅在 flag 打开时暴露。
- **plugin hook**：`tool.definition` 钩子允许插件改写 description / schema。
- **`task` / `skill`** 工具的 description 会动态拼接：列出当前 agent 可用的子 agent / skill（这就是为什么模型能“看到”可调用的子 agent）。

注意：`Permission.disabled` 是在 `LLM.stream` 的 `resolveTools` 里再做一层裁剪——把 `*` 全局 deny 的工具直接从交给模型的 `tools` 里删掉，模型看不到 ⇒ 不会去调用。

---

## 5. 一次 LLM 调用的完整链路

### 5.1 `SessionPrompt.resolveTools` (`session/prompt.ts`)

把 `Tool.Def` 转换为 `ai`（Vercel AI SDK）能消费的 `Tool` 对象：

```ts
for (const item of yield* registry.tools({ modelID, providerID, agent })) {
  const schema = ProviderTransform.schema(model, EffectZod.toJsonSchema(item.parameters))
  tools[item.id] = tool({
    description: item.description,
    inputSchema: jsonSchema(schema),
    execute(args, options) {
      return run.promise(Effect.gen(function* () {
        const ctx = context(args, options)            // ← 注入 Tool.Context
        yield* plugin.trigger("tool.execute.before", ...)
        const result = yield* item.execute(args, ctx)
        yield* plugin.trigger("tool.execute.after", ...)
        return { ...result, attachments: ... }
      }))
    },
  })
}
```

要点：

- `EffectZod.toJsonSchema(item.parameters)` 把 effect/Schema 转成 JSON Schema；不同 provider（Anthropic / OpenAI / Bedrock…）的 JSON Schema dialect 由 `ProviderTransform.schema` 再做兼容化。
- `context(args, options)` 把工具运行所需的取消信号、messageID、callID、刷新 UI 用的 `metadata`、请求权限用的 `ask` 全部封进 `Tool.Context`。
- `EffectBridge` (`run.promise(...)`) 是 effect ↔ Promise 的桥：AI SDK 的 `execute` 是 `Promise`，但工具用 `Effect`，桥负责把当前 fiber 的 InstanceState（项目目录、worktree 等）带过去。

### 5.2 `LLM.stream` (`session/llm.ts`)

包成的 tools dict 传到 `streamText`（AI SDK）：

```ts
streamText({
  tools,
  toolChoice: input.toolChoice,
  activeTools: Object.keys(tools).filter(x => x !== "invalid"),
  experimental_repairToolCall(failed) {
    // 大小写错 → 修正；解析失败 → 改成调用 invalid 工具
  },
  ...
})
```

几个有意思的细节：

- `experimental_repairToolCall`：模型瞎编工具名（大小写、不存在）时，opencode 会把它**重定向到 `invalid` 工具**，这样还是一次合法的 tool-call → 模型能看到错误并自我修正，而不是整轮失败重试。
- LiteLLM / GitHub Copilot proxy 兼容：当历史里有 tool-call 但本轮没工具时（例如压缩阶段），注入一个 `_noop` 占位工具，绕过这些代理对“有 tool-call 必须有 tools 字段”的强制检查。
- GitLab Workflow 模型走的是“反向工具执行”：模型在外部 WS 服务调度，opencode 提供一个 `toolExecutor` 回调让远端来调本地工具。

### 5.3 `SessionProcessor` (`session/processor.ts`)

`processor` 消费 `streamText` 的 fullStream，把事件落库为 `MessageV2.Part`。和工具相关的事件：

| AI SDK 事件 | processor 行为 |
|---|---|
| `tool-input-start` | 创建 `ToolPart { state: "pending" }`，写库；记录 callID → partID |
| `tool-input-delta` | 当前未处理（schema 已经在 ai-sdk 内部 stream JSON） |
| `tool-call`        | 切换到 `state: "running"`，记录 input 与开始时间；并做 **doom-loop 检测**（最近 3 次同 tool 同 input → 主动 `permission.ask("doom_loop")` 让用户中断） |
| `tool-result`      | `completeToolCall` → `state: "completed"`，写入 output / metadata / 结束时间 |
| `tool-error`       | `failToolCall`，写入 error；若是 `Permission.RejectedError`，根据 `experimental.continue_loop_on_deny` 决定是否终止 loop |

`finish-step` 时会：
- 累加 token / cost；
- 拍一张 `Snapshot.patch(...)` 快照（git-like），把这一步改了哪些文件存进 `patch` part；
- 若上下文超阈值则置 `needsCompaction = true`，外层 loop 会进入 `compaction.create(...)` 压缩历史。

---

## 6. MCP 工具的接入 (`mcp/index.ts`)

MCP（Model Context Protocol）让 opencode 可以连任意第三方工具服务器。流程：

1. 配置（`opencode.json` 的 `mcp` 字段）声明 stdio / remote / sse 三种 transport。
2. `MCP.layer` 启动时 `connectTransport` 建立连接，调 `client.listTools()` 拿到 `MCPToolDef[]` 缓存到 `state.defs`。
3. `convertMcpTool` 把每个 MCP tool 转成 ai-sdk `dynamicTool`：

```ts
return dynamicTool({
  description: mcpTool.description,
  inputSchema: jsonSchema(schema),
  execute: async (args) => client.callTool({ name, arguments: args }, ..., { timeout })
})
```

4. **不进 registry**，而是在 `SessionPrompt.resolveTools` 中遍历 `mcp.tools()` 单独拼进 `tools` dict（key 形如 `<sanitizedClient>:<sanitizedToolName>`）。
5. 执行前一律先 `ctx.ask({ permission: <key>, ... })` 走权限询问；之后把 MCP 返回的 `text/image/resource` 三种 content 拆成 opencode 的 text + attachments。
6. 工具列表会因 server `tools/list_changed` 通知而**热刷新**，Bus 上 emit `mcp.tools.changed`。

---

## 7. Permission：每次工具调用的“看门人”

权限系统在 `permission/index.ts` 与 `permission/evaluate.ts`。

### 7.1 数据模型

```ts
type Action = "allow" | "deny" | "ask"
class Rule { permission, pattern, action }   // permission≈工具名，pattern≈实参
type Ruleset = Rule[]
```

规则可来源：
- 全局 / 项目 `opencode.json` 的 `permission`（`Permission.fromConfig`）
- `Agent.Info.permission`（agent 内联）
- 用户在 TUI/Desktop 中“总是允许”后写入 sqlite 的 `approved` 集合
- `session.permission`（会话级覆盖）

`evaluate(permission, pattern, ...rulesets)` 用 `findLast + Wildcard.match` 拿到最匹配的规则。`fromConfig` 排序时**通配符优先**于具体值，最终再用 `findLast` ⇒ 形成“具体覆盖通配”的语义。

### 7.2 `ask` 流程

工具内部调用 `ctx.ask({ permission, patterns, always, metadata })`：

```
1. 对 patterns 逐个 evaluate(permission, pattern, ruleset, approved)
   - 任一 deny → 抛 DeniedError（模型会看到一段“管理员禁用”错误）
   - 全部 allow → 直接通过
   - 否则 needsAsk = true
2. needsAsk → 创建 PermissionRequest，pending.set(id, deferred)
3. Bus.publish("permission.asked", request) → TUI/Desktop 弹框
4. 用户回复 once / always / reject：
   - reject → fail Deferred (RejectedError 或带 feedback 的 CorrectedError)
   - once   → 仅本次通过
   - always → 把 always[] patterns 写进 approved，并放行其它待中
```

### 7.3 工具内典型用法

`bash.ts`：
```ts
yield* ctx.ask({
  permission: "bash",
  patterns: Array.from(scan.patterns),     // 完整命令行
  always:   Array.from(scan.always),        // 用 BashArity 抽出来的 prefix（git status *）
  metadata: {},
})
```
opencode 还会用 tree-sitter 解析 bash/PowerShell AST，**把可能写到工程外目录的命令额外归类到 `external_directory` 权限**——比 grep 命令字符串严谨得多。

`read.ts`：
```ts
yield* ctx.ask({ permission: "read", patterns: [filepath], always: ["*"], metadata: {} })
```

任何工具想触发权限询问只需调 `ctx.ask`，**这是唯一规范入口**。

---

## 8. 事件总线、UI 与持久化

- `bus/`：进程内 pub/sub，`session.event.error`、`permission.asked/replied`、`mcp.tools.changed` 等都在这里广播。Server 把 Bus 转发成 SSE/WS 给 TUI / Web。
- `session.sql.ts`：`SessionTable / MessageTable / PartTable / PermissionTable`（Drizzle ORM + SQLite）。每个 `MessageV2.Part`（text / reasoning / tool / step-start / step-finish / patch / file …）独立行，`updatePart` 触发 Bus 事件，让前端实时更新。
- `snapshot/`：git-like 文件快照。每个 step 起止打一张 snapshot，diff 出本步修改的文件，组成 `patch` part 用于审计与 “revert message”。

---

## 9. 把工具调用串起来：一次 `read foo.ts` 的全过程

模型决定调用 `read({ filePath: "foo.ts" })` 时会发生：

```
streamText 解析 SSE
 → tool-input-start (id=call_123, name=read)
     processor: 创建 ToolPart(state=pending)
 → tool-input-delta(...)
 → tool-call (input={ filePath: "foo.ts" })
     processor: ToolPart.state = running
     ai-sdk 调用 tools["read"].execute(args, options)
       │
       ├─ Tool.define 里 wrap 的 decode：Schema 校验 args
       ├─ ReadTool.run:
       │     ├─ 解析为绝对路径
       │     ├─ assertExternalDirectoryEffect (必要时 ctx.ask "external_directory")
       │     ├─ ctx.ask({ permission: "read", patterns: [filepath], always: ["*"] })
       │     │     - 命中 allow → 立即通过
       │     │     - 命中 deny  → DeniedError 抛回模型
       │     │     - 否则 ask  → Bus 通知 UI，await Deferred
       │     ├─ fs.stat / lines() 读取文件，套上 <path><type><content>
       │     ├─ lsp.touchFile (后台 LSP warm-up)
       │     └─ return { title, output, metadata }
       └─ wrap 后处理：Truncate.output → 若超阈值则落盘并返回 outputPath
 → tool-result（ai-sdk 把上面的 return 包进事件）
     processor.completeToolCall：ToolPart.state = completed
 → finish-step：snapshot.patch / token usage
 → 下一轮 streamText（携带新的 tool-result 历史）
```

**模型从来没有直接读文件**——它只是发起 `tool-call`，本机进程做权限校验、真正读取，再把结果作为下一轮的输入塞回去。

---

## 10. 自定义工具的两种姿势

### 10.1 项目级磁盘工具

在工程根的 `tool/foo.ts`（或 `tools/foo.ts`）里：

```ts
import { z } from "zod"
import type { ToolDefinition } from "@opencode-ai/plugin"

export default {
  description: "Roll an N-sided die",
  args: { sides: z.number().int().positive() },
  async execute({ sides }, ctx) {
    return { output: String(1 + Math.floor(Math.random() * sides)) }
  },
} satisfies ToolDefinition
```

`registry.ts` 的 `Glob.scanSync("{tool,tools}/*.{js,ts}")` 会自动发现并装载，工具名为 `foo`。命名导出会得到 `foo_<name>`。

### 10.2 插件工具

实现 `@opencode-ai/plugin` 接口，从 plugin 暴露 `tool: { myTool: { description, args, execute } }`。`Plugin.Service.list()` 会被 registry 用来注入到 `custom`。

两种自定义工具都会经过同一个 `fromPlugin` 包装：把 zod 转成 effect/Schema、拼接 `ToolContext`（额外加 `directory` / `worktree`）、走同样的 truncate 逻辑——和内置工具享受同一套基础设施。

---

## 11. 关键设计点速记

1. **抽象统一**：内置工具 / 磁盘工具 / 插件工具 / MCP 工具 → 最终都变成同一个 `ai.Tool` 对象交给 `streamText`。模型对来源无感。
2. **Schema 一次写，多处用**：effect/Schema 既是运行时校验，又被 `EffectZod.toJsonSchema` 转成 LLM 的 JSON Schema。
3. **取消传播**：session 级 AbortController → 注入到 `Tool.Context.abort`。任何工具的子进程、HTTP 请求都接这个信号，CTRL+C 一键终止整条调用链。
4. **截断与外溢**：单次工具输出 / 单条历史一旦超阈值，要么尾部裁剪、要么落盘 + 给 LLM 一个 `outputPath`。这是 opencode 在“小窗口模型”上仍能跑长任务的关键。
5. **快照 + 还原**：每 step 拍一张 worktree 快照，工具修改文件后能 diff 出 `patch` part；用户可以 “revert to message” 一键回滚。
6. **权限作为一等公民**：每个会改变环境的工具都必须 `ctx.ask`，配合通配规则集和“总是允许”的持久化，做到既安全又不烦人。
7. **Doom-loop 防御**：模型连续 3 次相同 tool + input → 主动让用户裁决。
8. **Repair tool call**：模型瞎调时不直接报错，而是路由到 `invalid` 工具或修正大小写，让模型感知错误自我修复。
9. **可组合的服务层**：每个模块都以 `Service / layer / defaultLayer` 暴露，既方便单测注入 mock，又能在不同部署形态（CLI / TUI / server）下复用。

---

## 12. 阅读源码的推荐路径

1. `tool/tool.ts` → 30 行看懂 `Tool.Def` 与 `Tool.Context` 的形状。
2. `tool/read.ts` 或 `tool/bash.ts` → 看一个真实工具怎么用 effect 写完整执行 + 权限询问。
3. `tool/registry.ts` → 看“从内置/磁盘/插件”的工具是怎么聚合的。
4. `session/llm.ts` → 看 ai-sdk `streamText` 和 opencode 之间的接缝。
5. `session/processor.ts` → 看“事件流 → 数据库 Part”是怎么落地的，特别是工具相关的几个 case。
6. `session/prompt.ts` 的 `resolveTools` 与 `runLoop` → 看主循环。
7. `permission/index.ts` + `permission/evaluate.ts` → 看权限模型。
8. `mcp/index.ts` → 看外部工具如何被对接进同一框架。

读完这条线，opencode 工具调用相关的全部原理就基本通了。
