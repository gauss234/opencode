# opencode 原理详解（面向小白）

> 本文基于仓库 `packages/opencode/src` 中的源码逐层剖析 opencode 的运行原理，重点说明 **工具调用（Tool Calling）** 是如何把"大模型生成的 JSON"变成"实际执行的本地动作"的。
>
> 阅读建议：从第 1 章开始顺序看；如果只关心工具调用，可直接跳到第 4–7 章。文中所有路径都相对仓库根目录。

---

## 目录

1. [opencode 是什么](#1-opencode-是什么)
2. [整体架构鸟瞰](#2-整体架构鸟瞰)
3. [一个请求的生命周期](#3-一个请求的生命周期)
4. [工具的定义与抽象](#4-工具的定义与抽象)
5. [工具注册表（ToolRegistry）](#5-工具注册表toolregistry)
6. [LLM 流式调用与 AI SDK 桥接](#6-llm-流式调用与-ai-sdk-桥接)
7. [Processor：把 LLM 流事件映射到会话状态](#7-processor把-llm-流事件映射到会话状态)
8. [权限系统（Permission）](#8-权限系统permission)
9. [典型工具源码解读](#9-典型工具源码解读)
10. [MCP 与插件工具](#10-mcp-与插件工具)
11. [关键设计要点总结](#11-关键设计要点总结)

---

## 1. opencode 是什么

opencode 是一个 **基于大语言模型（LLM）的命令行编码代理（coding agent）**。它会：

1. 接收用户的自然语言指令；
2. 把用户指令、系统提示、可调用的工具描述一起发送给 LLM；
3. 监听 LLM 的 **流式响应（streaming）**，当模型决定调用工具（比如读文件、运行 bash 命令）时，opencode 在本地真实地执行这些工具；
4. 把工具执行结果再喂回给 LLM，模型继续推理下一步，直到任务完成。

它对外有多种入口（CLI、TUI、Web、桌面端、IDE 插件、Slack 等），但核心都在 `packages/opencode` 这个包里。整个进程从 `packages/opencode/src/index.ts` 启动：

```ts
// packages/opencode/src/index.ts:69
const cli = yargs(args)
  .scriptName("opencode")
  ...
  .command(RunCommand)
  .command(ServeCommand)
  .command(...) // 各种子命令
```

它使用：

- **TypeScript + Bun**：运行时与构建。
- **Effect-TS**：贯穿全代码库的"代数效应/服务"框架，几乎每一段业务都是 `Effect.gen(function*(){ ... })`，靠 `Layer` 注入依赖。
- **Vercel AI SDK（`ai` 包）**：统一所有 LLM 提供商的接口（OpenAI、Anthropic、Google、本地模型……）。
- **MCP（Model Context Protocol）**：用来对接外部工具服务器。
- **SQLite + drizzle-orm**：保存会话、消息、权限规则等。

---

## 2. 整体架构鸟瞰

```
┌──────────────────────────────────────────────────────────────────┐
│                      用户入口（CLI / TUI / Web / IDE）              │
└──────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────┐
│                  SessionPrompt（会话编排层）                        │
│   - 解析用户输入 → 组装 messages、system prompt、工具集               │
│   - 调用 LLM.stream(...) 拿到事件流                                 │
│   - 用 Processor 把事件流转成会话状态（消息、工具结果、快照…）          │
└──────────────────────────────────────────────────────────────────┘
                                  │
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
        ┌───────────────┐  ┌─────────────┐  ┌──────────────┐
        │ ToolRegistry  │  │   LLM       │  │ Permission    │
        │ (工具元数据)   │  │ (AI SDK)   │  │ (权限审批)    │
        └───────────────┘  └─────────────┘  └──────────────┘
                │                                  │
                ▼                                  ▼
   ┌────────────────────────┐         ┌──────────────────────┐
   │ 内置工具 / MCP / 插件   │         │ 数据库规则 + 用户交互  │
   │ bash, read, edit, ...  │         │ (allow/ask/deny)     │
   └────────────────────────┘         └──────────────────────┘
```

涉及的关键源码目录：

| 目录 | 职责 |
| ---- | ---- |
| `src/session/` | 会话/消息/Processor/LLM 桥接/系统提示 |
| `src/tool/` | 工具定义抽象 + 所有内置工具 + 注册表 |
| `src/agent/` | Agent（"plan"、"build"、"explore"…）配置 |
| `src/permission/` | 权限规则评估与人工审批 |
| `src/provider/` | LLM 提供商适配、消息/参数转换 |
| `src/mcp/` | MCP 客户端，把外部 MCP 服务器的工具拉进来 |
| `src/plugin/` | 插件加载，允许外部 JS/TS 注册自定义工具 |
| `src/bus/` | 进程内事件总线，UI 通过它实时更新 |

---

## 3. 一个请求的生命周期

把"用户输入 → 模型回答（含工具执行）"切成 8 步：

1. **CLI 入口**：例如 `opencode run "把 README 翻译成英文"`，进入 `RunCommand`。
2. **建立 Session**：`Session.create` 在 SQLite 中建一条会话记录；并准备一条 user 消息。
3. **组装 prompt**：`SessionPrompt.prompt(input)` 在 `src/session/prompt.ts` 中负责：
   - 加载当前 Agent 信息（`build`/`plan`/...）；
   - 选择模型；
   - 收集系统提示（按模型选择 `prompt/anthropic.txt`、`prompt/gpt.txt`…）；
   - 调 `resolveTools(...)` 把所有可用工具组装成 AI SDK 的 `Tool` 字典；
   - 调 `Processor.create({...})` 创建一个事件处理器；
   - 调 `processor.process(streamInput)` 进入主循环。
4. **LLM 流**：`LLM.stream(input)` 通过 `streamText({...})` 得到一个异步事件流（`text-delta`、`tool-call`、`tool-result`、`finish-step`…）。
5. **事件分发**：`Processor` 监听流事件，每收到一种事件就更新会话里的"消息部分（part）"，并通过 `Bus` 广播出去给前端。
6. **工具执行**：当模型决定调用工具时，AI SDK 会以 `execute(args, options)` 同步回调 opencode 注册的工具实现。这一步会触发权限询问、执行真实操作（读写文件、跑命令）、再把输出返回。
7. **Loop 控制**：一轮 step 结束后，`finish-step` 会让 Processor 决定下一步是 `continue`、`compact`（上下文压缩）、还是 `stop`。`SessionPrompt.loop` 据此可能再发起新一轮流。
8. **结束**：保存最终 assistant 消息、token 统计、token 成本，关闭 stream。

下面我们聚焦在第 3–6 步。

---

## 4. 工具的定义与抽象

### 4.1 一个工具到底是什么

opencode 用一个统一的接口表示工具，定义在 `packages/opencode/src/tool/tool.ts`：

```ts
// src/tool/tool.ts:34
export interface Def<
  Parameters extends Schema.Decoder<unknown> = Schema.Decoder<unknown>,
  M extends Metadata = Metadata,
> {
  id: string
  description: string
  parameters: Parameters                          // ① 用 Effect Schema 描述参数
  execute(
    args: Schema.Schema.Type<Parameters>,
    ctx: Context,                                  // ② 真正执行
  ): Effect.Effect<ExecuteResult<M>>
  formatValidationError?(error: unknown): string
}
```

每个工具有三件套：

- **id**：工具名字（`"bash"`、`"read"`、`"edit"`…）。LLM 看到的就是这个名字。
- **description**：纯文本描述。会作为 JSON Schema 的"工具说明"发给模型；模型据此决定要不要、怎么调用它。大量内置工具的描述存在 `src/tool/*.txt`，里面甚至会嵌入安全协议、行为约束（参见 `bash.txt` 里的 *Git Safety Protocol*）。
- **parameters**：用 `effect/Schema` 定义的参数 schema，会被转成 JSON Schema 给 LLM 当作 function 入参。

> 在 OpenAI / Anthropic 的 *function calling* 协议里，每个工具就是一个 `{ name, description, parameters: JSONSchema }`。opencode 的 `Def` 几乎就是这个东西的内部表示。

`Tool.define(id, init)`（`tool.ts:130`）把"原始定义"包成可注入到 Effect 系统里的 `Info`。它做了一件特别重要的事：**自动包裹参数解码 + 输出截断**：

```ts
// src/tool/tool.ts:91
toolInfo.execute = (args, ctx) => Effect.gen(function* () {
  // 1) 用 schema 严格解码 args；解码失败时给模型一段可读错误
  const decoded = yield* decode(args).pipe(...)
  // 2) 调原始 execute
  const result = yield* execute(decoded, ctx)
  // 3) 如果输出过长，自动截断并把全文写进临时文件
  const truncated = yield* truncate.output(result.output, {}, agent)
  return { ...result, output: truncated.content, metadata: {...} }
})
```

这意味着：**所有工具的输入校验和输出截断逻辑都集中在一处**，单个工具实现者只需要写真正的业务代码。

### 4.2 工具的执行上下文 `Context`

```ts
// src/tool/tool.ts:15
export type Context<M extends Metadata = Metadata> = {
  sessionID: SessionID
  messageID: MessageID
  agent: string
  abort: AbortSignal
  callID?: string
  messages: MessageV2.WithParts[]
  metadata(input: { title?: string; metadata?: M }): Effect.Effect<void>
  ask(input: Omit<Permission.Request, "id" | "sessionID" | "tool">): Effect.Effect<void>
}
```

`Context` 提供给工具的能力：

- **abort**：中断信号，用户按 ESC 或换页时所有正在跑的工具都能立即停。
- **metadata(...)**：把"实时进度"（比如 bash 的 stdout）写进当前 ToolPart，供前端流式显示。
- **ask(...)**：申请权限。例如 `bash` 在真正执行前会 `ctx.ask({ permission: "bash", patterns: ["git status"] })`。
- **messages**：当前会话的全部历史，部分工具（比如 `task`）需要它做子代理上下文。

### 4.3 工具的输出 `ExecuteResult`

```ts
// src/tool/tool.ts:27
export interface ExecuteResult<M> {
  title: string                  // 一句话标题，前端列表显示
  metadata: M                    // 任意元数据，会进 Bus 让 UI 用
  output: string                 // 真正喂回给 LLM 的文本
  attachments?: ...              // 可选：图片/PDF 等给多模态模型用
}
```

只有 `output` 会作为 *tool result* 进入下一轮 LLM 上下文，其它字段都只是为前端服务。

---

## 5. 工具注册表（ToolRegistry）

### 5.1 注册表的来源

`src/tool/registry.ts` 是工具的"中央仓库"。它在初始化时把三类工具汇总进 `state`：

```ts
// src/tool/registry.ts:189
const tool = yield* Effect.all({
  invalid: Tool.init(invalid),
  bash: Tool.init(bash),
  read: Tool.init(read),
  glob: Tool.init(globtool),
  grep: Tool.init(greptool),
  edit: Tool.init(edit),
  write: Tool.init(writetool),
  task: Tool.init(task),
  fetch: Tool.init(webfetch),
  todo: Tool.init(todo),
  search: Tool.init(websearch),
  code: Tool.init(codesearch),
  skill: Tool.init(skilltool),
  patch: Tool.init(patchtool),
  question: Tool.init(question),
  lsp: Tool.init(lsptool),
  plan: Tool.init(plan),
})
```

三类工具：

1. **builtin（内置）**：上面那一串。
2. **custom（项目级自定义）**：扫描项目里 `tool/*.{js,ts}` 或 `tools/*.{js,ts}`，每个文件被 `import()` 加载（见 `registry.ts:163-176`），文件里 `export` 出的对象会被 `fromPlugin` 适配成 `Tool.Def`。
3. **plugin（插件提供）**：通过 opencode 的插件 API 加载（`src/plugin/`）。插件用 Zod 而非 Effect Schema 描述参数，`fromPlugin` 帮做兼容。

### 5.2 按模型/Agent 过滤

不是所有工具都对所有 Agent / 模型都开放：

```ts
// src/tool/registry.ts:279
const tools = ... yield* registry.tools({ providerID, modelID, agent })

// 逻辑：
// - codesearch / websearch：只有 opencode 自家 provider 或开了 OPENCODE_ENABLE_EXA
// - GPT-5 等较新 OpenAI 模型用 apply_patch；其它模型用 edit/write
// - LSP 工具仅在实验开关 OPENCODE_EXPERIMENTAL_LSP_TOOL 打开时启用
```

随后会触发插件钩子 `tool.definition`，允许插件运行时修改某个工具的描述或参数（甚至替换整个 schema）。

### 5.3 动态描述

部分工具的"描述"是 **运行时计算出来的**：

- `task` 工具的描述里要枚举可调用的子 agent 列表（`describeTask`）；
- `skill` 工具的描述里要枚举可加载的 skill 列表（`describeSkill`）。

这就是为什么 `task` 工具能让模型动态选择 `subagent_type` —— 因为模型在系统提示里就看到了所有可选项的清单。

---

## 6. LLM 流式调用与 AI SDK 桥接

### 6.1 入口：`LLM.stream`

`src/session/llm.ts` 把 opencode 自己的工具集 + 系统提示 + 会话历史交给 Vercel AI SDK 的 `streamText`：

```ts
// src/session/llm.ts:333
return streamText({
  ...,
  activeTools: Object.keys(tools).filter((x) => x !== "invalid"),
  tools,                                  // ← 关键
  toolChoice: input.toolChoice,
  abortSignal: input.abort,
  messages,
  model: wrapLanguageModel({ model: language, middleware: [...] }),
  experimental_repairToolCall: async (failed) => {...},
  ...
})
```

这里发生了 *function calling* 的真正连接。`tools` 字典里的每个值是 AI SDK 的 `Tool`，由 `SessionPrompt.resolveTools` 构造。

### 6.2 把 opencode 工具转成 AI SDK 工具

`src/session/prompt.ts:404` 是核心：

```ts
for (const item of yield* registry.tools({ modelID, providerID, agent })) {
  const schema = ProviderTransform.schema(input.model, EffectZod.toJsonSchema(item.parameters))
  tools[item.id] = tool({
    description: item.description,
    inputSchema: jsonSchema(schema),                // ① 喂给模型的 JSON Schema
    execute(args, options) {                         // ② 模型一旦决定调用，AI SDK 会回调它
      return run.promise(
        Effect.gen(function* () {
          const ctx = context(args, options)
          yield* plugin.trigger("tool.execute.before", ...)
          const result = yield* item.execute(args, ctx)
          yield* plugin.trigger("tool.execute.after", ...)
          return { ...result, attachments: ... }
        }),
      )
    },
  })
}
```

要点：

- **schema 转换**：opencode 内部用 Effect 的 `Schema`，发给模型时要先转成 JSON Schema (`EffectZod.toJsonSchema`)；不同 provider 还会做 patch（`ProviderTransform.schema`），比如剔除 OpenAI 不支持的字段、给 Anthropic 加 `additionalProperties: false` 之类。
- **execute 回调**：当 LLM 在流中产出 `tool-call` 事件时，AI SDK 会调用这里的 `execute`。它把 Effect 返回的工具结果转成 Promise，AI SDK 再把它当成 `tool-result` 事件继续吐给我们。
- **EffectBridge.run.promise**：因为 AI SDK 期望 `execute` 返回 `Promise`，而 opencode 整个用 Effect。`run.promise(eff)` 会在当前 Scope 下把 `Effect` 跑起来，并把它的成功/失败拷贝给一个 Promise。

### 6.3 工具修复 & 兼容

`experimental_repairToolCall` (`llm.ts:339`)：

- 模型用了大写工具名（如 `Read`）而注册的是小写？把 `toolName` 改成小写重试。
- 模型瞎编了一个不存在的工具？把它转成 `invalid` 工具，让 `invalid` 的 execute 返回一段"你调了不存在的工具"的报错给模型，模型自然会在下一步纠正。

`_noop` 工具 (`llm.ts:218`)：LiteLLM、Bedrock、GitHub Copilot 等代理在历史里有 tool_call 但本轮没工具时会报错，opencode 在这种条件下注入一个永不被调用的占位工具来满足校验。

### 6.4 system prompt 拼装

`llm.ts:99` 体现了 system 拼装顺序：

```
[ Agent 自定义 prompt 或 按模型匹配的 provider prompt,
  调用方传入的额外 system 段（环境信息、工具说明、todos 等）,
  最后一条 user 消息携带的 system 段（少见） ]
```

并且专门保持 "header + 其它" 的两段结构，便于触发 Anthropic / OpenAI 的 prompt cache。

---

## 7. Processor：把 LLM 流事件映射到会话状态

`src/session/processor.ts` 是 LLM 事件 → 数据库 + 总线 的转换器。它在 `process()` 里订阅 `llm.stream(...)` 的事件流：

```ts
// src/session/processor.ts:548
const stream = llm.stream(streamInput)
yield* stream.pipe(
  Stream.tap((event) => handleEvent(event)),
  Stream.takeUntil(() => ctx.needsCompaction),
  Stream.runDrain,
)
```

`handleEvent` 是个大 switch（`processor.ts:216`），按事件类型更新：

| 事件 | 动作 |
| --- | --- |
| `start` | 设状态 busy |
| `text-start/delta/end` | 维护一个 `TextPart`，每个 delta 都写进 DB 并通过 Bus 广播 |
| `reasoning-start/delta/end` | 同上，针对 thinking/reasoning 内容 |
| `tool-input-start` | 创建一个 `ToolPart`，状态设为 `pending` |
| `tool-call` | 把 `ToolPart` 状态置为 `running`，写入 input |
| `tool-result` | `completeToolCall(...)`：把状态写成 `completed` |
| `tool-error` | `failToolCall(...)`：写成 `error`；如果是 PermissionRejected 则可能停止整轮 |
| `start-step` / `finish-step` | 维护 step 边界、token 统计、生成快照（snapshot）和 patch（用户能看到这一步改了哪些文件） |

### 7.1 Doom Loop 检测

```ts
// src/session/processor.ts:308
if ( recentParts.length === 3 &&
     recentParts.every(p => p.tool === value.toolName &&
                            JSON.stringify(p.state.input) === JSON.stringify(value.input)) ) {
  // 同样工具同样参数连续 3 次 → 询问用户
  yield* permission.ask({ permission: "doom_loop", ... })
}
```

防止模型卡住反复调相同工具。

### 7.2 快照（Snapshot）

每个 step 开始之前，`snapshot.track()` 拍一张工作区快照，step 结束时再 `snapshot.patch(...)` 算 diff，存到一个 `PatchPart`。这就是为什么前端能看到"这一步修改了哪些文件"。

### 7.3 process 的返回值

```ts
// src/session/processor.ts:584
if (ctx.needsCompaction) return "compact"
if (ctx.blocked || ctx.assistantMessage.error) return "stop"
return "continue"
```

`SessionPrompt.loop` 根据返回值决定：触发上下文压缩（`compaction`）、终止、或继续下一轮（极少数情况下需要二次发起，比如压缩后重新发请求）。

---

## 8. 权限系统（Permission）

任何"对外副作用"都要先过 `Permission.ask`，所以这套系统是 opencode 安全模型的核心。

### 8.1 规则模型

```ts
// src/permission/index.ts:25
class Rule {
  permission: string  // 如 "bash" / "edit" / "read" / "external_directory" / "doom_loop" ...
  pattern: string     // 如 "git status" / "git push *" / "*.env" / "*"
  action: "allow" | "deny" | "ask"
}
```

规则集 = `Rule[]`。每个 Agent 自带一份默认规则（`src/agent/agent.ts:87`），用户可以在配置里追加。

`Permission.evaluate(permission, target, ruleset)` 会按通配符 `Wildcard.match` 找最后一条匹配，决定 `allow/ask/deny`。

### 8.2 ask 流程

工具调用 `ctx.ask({ permission: "bash", patterns: [...], always: [...], metadata })`：

1. 用 `evaluate` 算出 action：
   - `allow` → 直接通过；
   - `deny` → 抛 `RejectedError`，工具立刻失败；
   - `ask` → 创建 `PermissionRequest` 写入 SQLite，再用 Bus 发 `permission.asked`。
2. UI（CLI/TUI/Web）监听 `permission.asked` 事件，弹出审批界面。
3. 用户选择 `once` / `always` / `reject`，事件 `permission.replied` 被 ask 函数 await 到。
4. 如果是 `always`，会把当前 `patterns` 写入持久化"批准列表"（`Approval`），下次相同模式直接放行。

### 8.3 谁会触发 ask

- `bash` 工具：把整条命令解析成 AST，提取被影响的命令名 + 路径，分别针对 `bash` 与 `external_directory` 两种权限请求审批（`src/tool/bash.ts:257`）。
- `read` 工具：每次读文件都 `ask({ permission: "read", patterns: [filepath], always: ["*"] })`，所以默认看到的是 "always allow"，但 `*.env` 之类被规则降级为 `ask`。
- `edit` / `write` / `apply_patch`：写之前都 ask。
- `task`：基于子 agent 名字做 `permission: "task"` 评估。

---

## 9. 典型工具源码解读

### 9.1 `read`（最简单的工具）

`src/tool/read.ts`：

```ts
export const Parameters = Schema.Struct({
  filePath: Schema.String,
  offset: Schema.optional(Schema.Number),
  limit: Schema.optional(Schema.Number),
})

export const ReadTool = Tool.define("read", Effect.gen(function*() {
  const fs = yield* AppFileSystem.Service
  ...
  return {
    description: DESCRIPTION,
    parameters: Parameters,
    execute: (params, ctx) => Effect.gen(function*() {
      // 1. 路径标准化
      let filepath = path.resolve(Instance.directory, params.filePath)
      // 2. 工作区外的目录要走 external_directory 权限
      yield* assertExternalDirectoryEffect(ctx, filepath, {...})
      // 3. read 权限
      yield* ctx.ask({ permission: "read", patterns: [filepath], always: ["*"], metadata: {} })
      // 4. 真正读文件，按 offset/limit 截行
      const file = yield* Effect.promise(() => lines(filepath, {...}))
      // 5. 触发 LSP 预热（异步），并返回带行号的输出
      yield* warm(filepath)
      return { title, output, metadata: {...} }
    }),
  }
}))
```

要点：

- 输出里加了 `<path>...<content>...` 这种伪标签，是为了让 LLM 解析更稳定。
- `instruction.resolve` 会把 *Cursor rules / AGENTS.md* 等"附带规则"塞进 `<system-reminder>` 块返回给模型，所以模型读完文件还能"顺便"看到该项目的指令。

### 9.2 `bash`（最复杂的工具）

`src/tool/bash.ts` 比较长，主线：

1. **解析命令**：用 `tree-sitter-bash` / `tree-sitter-powershell` 把命令解析成 AST。
2. **提取要审批的内容**：
   - 命令前缀（`git push`、`rm -rf`…）→ `bash` 权限的 patterns；
   - 命令里出现的文件/目录 → 如果在工作区外，加到 `external_directory` 权限。
3. **`ctx.ask` 一次性把两类权限请求发出去**。
4. **派生子进程**：`spawner.spawn(cmd(...))`，stdout/stderr 合流。
5. **流式回写元数据**：每收到一段输出都 `ctx.metadata({ metadata: { output: last, description }})`，前端就能像 `tail -f` 一样看到。
6. **截断 + 落盘**：超过 `limits.maxBytes` 时把全部输出写进 `Truncate` 服务管理的临时文件，模型上下文里只放尾部 N 行 + "完整输出已保存到 …"。
7. **超时 / 中断**：用 `Effect.raceAll([handle.exitCode, abort, timeout])` 做三方竞速，谁先发生就杀进程。

这是 opencode 工具实现里最值得读的一份"工业代码"，把 *安全、流式、可中断、可截断* 同时做出来了。

### 9.3 `edit`

```ts
// src/tool/edit.ts:47
export const Parameters = Schema.Struct({
  filePath: Schema.String,
  oldString: Schema.String,
  newString: Schema.String,
  replaceAll: Schema.optional(Schema.Boolean),
})
```

execute 主流程：

1. 用文件级 `Semaphore` 对 `filePath` 加锁（同一文件并发 edit 串行化）；
2. 读旧文件、保留 BOM、规范化换行；
3. 在内容里查找 `oldString` 的唯一匹配（如果不唯一且 `replaceAll=false` 就报错）；
4. 用 `diff` 库生成 patch，写回；
5. 触发格式化 (`Format.Service`) + LSP 重新分析。

`apply_patch` 是另一个文件级编辑工具，专给 OpenAI 较新模型用（它们更擅长生成 patch 文本而非 oldString/newString 对）。

### 9.4 `task`（子代理）

`task` 是真正能体现"代理调用代理"的工具：调用时 opencode 会启动一次 **子会话**，使用指定的 subagent，把它的最终回答作为 tool 输出返回给主代理。`src/session/prompt.ts:528 handleSubtask` 显示了它如何创建子 assistant message、如何把流转回主会话。

---

## 10. MCP 与插件工具

### 10.1 MCP

`src/mcp/index.ts` 用官方 `@modelcontextprotocol/sdk` 跟 MCP 服务器握手（stdio / SSE / streamable HTTP 三种 transport），然后把服务器声明的工具抓回来。每个 MCP 工具最终也会被适配成 AI SDK 的 `tool({...})`：

```ts
// src/session/prompt.ts:447
for (const [key, item] of Object.entries(yield* mcp.tools())) {
  // ...
  item.execute = (args, opts) => run.promise(Effect.gen(function*() {
    yield* ctx.ask({ permission: key, metadata: {}, patterns: ["*"], always: ["*"] }) // 默认会询问
    const result = yield* Effect.promise(() => execute(args, opts))
    // 把 MCP 的 content[] 拆成 text + 附件
    ...
  }))
  tools[key] = item
}
```

注意：MCP 工具默认走"问一次"的权限策略，更安全。

### 10.2 插件工具

插件可以在 `tool` 字段里 `export` 自己的工具：

```ts
// 插件示例
export default {
  description: "Send a Slack message",
  args: { channel: z.string(), text: z.string() },
  execute: async (args, ctx) => {
    // ctx.ask, ctx.directory 等都能用
    return { output: "ok" }
  },
}
```

加载逻辑见 `registry.ts:124 fromPlugin`：把 Zod object 包成 Effect Schema，统一接入 `Tool.Def`。

---

## 11. 关键设计要点总结

把上面的内容浓缩成一张"为什么这么设计"的清单：

1. **统一的工具抽象**：`Tool.Def` 是核心数据类型；所有内置/自定义/插件/MCP 工具最终都通过它进入注册表。这让"按模型筛选工具"、"插件 Hook"、"输出截断"这些横切逻辑只写一次。
2. **AI SDK 是唯一的 LLM 接口层**：opencode 不直接对接 OpenAI/Anthropic 的 HTTP，而是把所有 provider 都套进 `streamText`，靠 `wrapLanguageModel` + middleware 注入 provider 专属 prompt 改写、参数转换。
3. **Effect-TS 让"服务"和"中断"成为一等公民**：`Service / Layer` 用来做依赖注入；`AbortController` + Effect 的中断模型让用户取消时所有进行中的工具执行都能干净地停止。
4. **Processor 模式**：把"流事件"和"持久化状态"解耦；UI 不直接看流，而是订阅 Bus 上的 part 更新事件，所以 CLI/TUI/Web 多端共用同一份会话状态。
5. **权限是行为安全的护城河**：任何对外副作用都强制走 `ctx.ask`，规则按 Agent + 用户配置合并。`*.env` 默认 ask、`bash` 默认 ask 都是这套机制的产物。
6. **工具描述也是"代码"**：`bash.txt`、`read.txt` 这些 .txt 文件被 `replaceAll` 注入运行时变量（OS、shell、限额）、当作 system 提示一部分发给模型。说明书写得越严谨，模型行为越稳。
7. **修复与降级**：`experimental_repairToolCall`、`invalid` 工具、`_noop` 占位工具 —— 这三处显示 opencode 接住了模型与各种代理网关在 function calling 上的边角行为。
8. **观测与调试**：每个 Effect 都有 `Effect.withSpan(...)`；启用 `experimental.openTelemetry` 后整条工具链会进入 span，方便排查"为什么 bash 跑了 30 秒"。

---

## 进阶阅读路径（建议顺序）

1. `src/tool/tool.ts` —— 看清"工具是什么"。
2. `src/tool/read.ts` —— 最短的真实工具，验证你的理解。
3. `src/tool/registry.ts` —— 注册表如何把内置/自定义/插件统一。
4. `src/session/llm.ts` —— 工具如何变成给 AI SDK 的 `tools` 字典。
5. `src/session/processor.ts` —— LLM 事件如何变成会话状态。
6. `src/session/prompt.ts` —— 从用户输入到 stream 的完整编排（很长，但值得逐块读）。
7. `src/tool/bash.ts` —— 一个完整的工业级工具实现。
8. `src/permission/*` —— 把权限模型彻底搞清楚。
9. `src/mcp/index.ts` —— 看 MCP 如何接进来。

读完这条线，你应该能：
- 自己加一个新内置工具；
- 知道用户审批弹窗到底是怎么触发的；
- 知道一次 `bash git status` 在 opencode 内部要走多少层抽象。
