# 附录：question 回溯——fork before + 直接弹表单（不经过模型）

> 状态：**已记录，暂不实现**（2026-12-04）——当前维持 hook 改写方案，决策记录见
> [question-rewind-plan.md](./question-rewind-plan.md) §0。讨论中否掉的「直接改 SQLite」记在 §3.3。
>
> 本文接 [question-rewind-plan.md](./question-rewind-plan.md)（下称「hook 改写方案」：fork 保留问答 +
> `context` / `compaction` hook 把 tool result 换成新答案）。那份文档回答的是「保留问题、只换答案，
> 怎么让模型看到新答案」；本文回答另外三个问题：
>
> - 覆写 `question` 工具，能不能实现「回到提问点改答案」？
> - 覆盖 / 重写 `fork`，能不能做到 **fork before → 不经过模型直接弹出提问 → 用户回答 → 直接回到模型请求**？
> - 直接改 SQLite 里的答案，能不能得到「原生形态 + 历史、UI、日志三方一致」？
>
> 结论先放这里：
>
> 1. **覆写 `question` 工具可行，但帮不上 fork**：它只改变「模型实时调用工具」那一刻的行为，fork 不重放任何工具调用；
> 2. **fork 不可覆盖**：它不是扩展点，`fork` hook 只是历史复制完成后的只读通知；插件 server 端的 `ctx.session` 甚至没有 `fork` / `revert`；
> 3. **「回到提问点」「原生 tool call 形态」「0 次多余模型调用」三者目前不可兼得**——边界是消息级、工具只由实时流触发、tool result 没有公开写入路径；
> 4. **但目标流程用公开 API 今天就能拼出来**：fork before → TUI 直接弹表单 → 答案作为一条消息提交 → 一次模型请求继续。弹表单前 0 次模型调用，回答后 1 次；代价是问答以 user 角色消息进入上下文，而不是 tool call / tool result 卡片。
> 5. **直接改 SQLite 物理上可行，但已否掉**：V2 没有给插件暴露数据库接口，绕过去改的是 Core 私有表，会让事件日志与投影分叉（§3.3）。

---

## 1. 三个走不通的思路

### 1.1 覆写 `question` 工具

**能做**：server 插件里 `ctx.tool.transform((editor) => editor.add({ name: "question", … }))`，同名的后注册者生效，
dispose 后内置版自动恢复（`packages/core/src/tool/AGENTS.md`「Registration」）。

**两个代价**：

- **是遮蔽不是包装**：内置定义被覆盖但不可调用，必须完整重实现——`permission.assert({ action: "question" })`、
  表单 metadata 里的 `kind: "question"`、取消时 `Effect.die(CancelledError)` 的 defect 语义、`toModelContent`
  的输出格式、`codemode: false`（全部见 `packages/core/src/tool/plugin/question.ts`）；
- **第三方插件拿不到 `Form.Service`**：插件的 server `Context` 没有 form 域（`packages/plugin/src/effect/plugin.ts`），
  内置工具能直接用是因为它是 core 内部的 built-in。server 端没有创建表单的插件 API，要弹 UI 只能靠
  `ctx.rpc.register(…)` 返回的 `events.emit` 推给 TUI part，由它自己弹对话框再回调 RPC——而且只对装了
  TUI part 的客户端生效。

**对 fork 无效**：见 1.4 的证据 ① ② ④。

### 1.2 覆盖 / 重写 `fork`

- `Session.fork`（`packages/core/src/session.ts`）是一个普通操作：按 `before: SessionMessage.ID` 定位边界，
  发布 `SessionEvent.Forked { boundary: { type: "before" | "through", messageID } }`，由 projector 按 `seq` 复制消息；
- `fork` hook（`packages/plugin/src/effect/session.ts` 的 `SessionHooks.fork`）只在历史复制完之后、fork 返回之前触发，
  入参仅 `{ sessionID }`，改不了边界也改不了历史；
- 插件 server 端的 `ctx.session` 是 `Pick<SessionApi, "list" | "create" | … >`，**不含 `fork` 和 `revert`**——
  fork 只能由客户端调，TUI 插件里是 `ctx.client.session.fork`。

### 1.3 强制模型调 `question`（`toolChoice`）

思路：fork before 之后强制模型立刻发 `question` 调用，省掉「重新生成」。同样不通：

- `context` hook 改不了 `toolChoice`：hook 的 `event.options` 在 `SessionModelRequest.prepare`
  （`packages/core/src/session/model-request.ts`）里按 `GenerationOptions.fields` 切成 generation 与 providerOptions，
  `toolChoice` 不在其中；最终请求用的是 runner 自己的 `input.toolChoice`（只有 `stepLimitReached ? "none" : undefined`）；
- 即使能设，`AI.ToolChoice` 只有 `auto` / `none` / `required` / `{ type: "tool", name }`
  （`packages/ai/src/schema/messages.ts`），**不能强制参数**——模型会重新生成问题，措辞可能不同。

### 1.4 证据表：为什么「原生 tool call 形态」做不到

| # | 事实 | 位置（文件 + 符号） |
|---|---|---|
| ① | 工具只由实时流触发：`llm.stream` 吐出 `tool-call` 事件才 fork 出 `executeTool`，历史里的调用不会重放 | `packages/core/src/session/runner/step.ts`（`providerStream` 里的 `Stream.runForEach`） |
| ② | 每次 drain 开始时先把残留调用**标失败**：未完成的 assistant 消息里 streaming / running 的 tool 全部发布 `Tool.Failed { type: "aborted" }` | `packages/core/src/session/runner/llm.ts`（`SessionRunner.drain` → `settleStaleToolCalls`） |
| ③ | 模型视图里，被截断的消息中「没跑过的调用」直接被丢弃，留给模型重新发起 | `packages/core/src/session/runner/to-llm-message.ts`（`assistant()` 的 `cut` 分支） |
| ④ | 边界是消息级：question 的 call 和 result 是同一条 assistant 消息里的 `AssistantTool` part（`state` 从 running 变成 completed），不存在「已问未答」的可分叉持久状态 | `packages/schema/src/session-message.ts`（`AssistantTool` / `ToolState`）、`runner/publish-stream-event.ts`（`assistantMessageID`） |
| ⑤ | `revert` 同样是消息级，提交时 `delete … seq >= boundary`（含边界消息） | `packages/core/src/session/revert.ts`、`session/projector.ts`（`RevertEvent.Committed`） |
| ⑥ | 表单只存在于进程内存：pending 期间保留，结算后 10 分钟过期，不落库 | `packages/core/src/form.ts`（`Cache.makeWith` / `RETENTION`） |
| ⑦ | tool result 只能经 runner 的内部事件写入；消息 API 全是只读，没有 PATCH，也没有合成 tool result 的端点 | `packages/core/src/session/message-updater.ts`（`session.tool.called/success/failed`）、`packages/protocol/src/groups/session.ts` |

①②③ 合起来是「没有任何重新执行 pending tool 的路径」，④⑤ 是「边界切不进问答中间」，⑥⑦ 是「持久层也补不上」。

> 勘误：讨论中曾说「fork 留下悬空 tool call 会被 provider 拒绝」。更准确的机制是 ②③：OpenCode 自己在 drain
> 开始时把它标失败、在组装请求时把它丢掉，模型根本看不到这次调用，只能重新发起。结论不变——仍然要经过模型。

---

## 2. fork before + TUI 直接弹表单（已记录，暂不实现）

### 2.1 流程

原会话时间线：`u1 → a1(question：问 Q，答 A) → a2 → …`

```text
TUI 插件（/forkq）                                    core
   │
   │ 1. 选决策点：assistant 消息里 type==="tool" && name==="question"
   │    且 state.status==="completed" 的 part → 所在消息 a1
   │
   │ 2. 立即用 state.input.questions 重建表单，预填旧答案
   │    ← 不经过模型；Esc 直接退出，不产生任何会话
   │
   │ 3. 用户确认新答案之后才 fork：
   │    ctx.client.session.fork({ sessionID, before: a1.id })
   │ ───────────────────────────────────────────────▶ 复制 seq < a1 的历史（到 u1 为止）
   │                                                  新会话空闲，问答不在其中
   │ 4. router.navigate 到新会话
   │
   │ 5. session.synthetic / prompt({ sessionID: fork, text })
   │ ───────────────────────────────────────────────▶ 准入 → wake → 模型请求
   │                                                  ← 整个流程唯一一次 LLM 调用
```

先弹表单、后 fork：用户按 Esc 时不留下一个空的分叉会话。`before` 钉在 `a1` 上，父会话在这期间继续产生消息也不影响。
`/forkq` 的 prompt 分支（fork 到某条 user 消息之前、把原文放回输入框改写重发）不受影响。

### 2.2 用到的 API（全部是现有公开接口）

| 步骤 | API | 说明 |
|---|---|---|
| 找决策点 | `ctx.data.session.message.list(sessionID)` | 在 assistant 消息的 `content[]` 里筛 `AssistantTool`；问题是 `state.input.questions`，旧答案是 `state.metadata.answers` |
| fork | `ctx.client.session.fork({ sessionID, before })` | `before` 接受任意消息 ID；成功返回 `{ data: PublicSessionInfo }` |
| 弹表单 | `ctx.ui.dialog.select` / `prompt` / `show` | `Question.Prompt` = `{ question, header, options[{ label, description }], multiple? }`；内置工具把它映射成表单字段的规则见 `question.ts` 的 `toField` |
| 提交 | `ctx.client.session.prompt` 或 `session.synthetic` | 见 2.3 |
| 导航 | `ctx.ui.router.navigate({ type: "session", sessionID })` | 与内置 fork 对话框一致 |

内置的 fork 对话框（`packages/tui/src/routes/session/dialog-fork.tsx`）只列 user 消息，所以 question 点只能由插件自己列出来——
这正是现有 `/forkq` 在做的事。

### 2.3 答案怎么进入上下文：`prompt` 还是 `synthetic`

| | `session.prompt` | `session.synthetic` |
|---|---|---|
| 转录里的样子 | 一条普通的用户消息 | 一条通知，`description` 作为短标签，全文折叠 |
| 模型看到的 | user 角色 | user 角色（`to-llm-message.ts` 的 `case "synthetic"`） |
| 经过 `prompt` hook | 是 | 否 |
| 能带的内容 | `text` + 附件 / agent / skill / `metadata` | 只有 `text` / `description` / `metadata` |
| 唤醒 | 默认启动 agent，`resume: false` 只入队 | 同左；会话有 staged revert 时不启动 |

两者对模型的效果等价。**选 `synthetic` 更贴切**：这条消息的框架语（「你即将提问…」）不是用户敲的，用通知形态更合适，转录也更干净。
`prompt` 更适合「保留问题、让用户顺手补充说明」的场景。

建议文本：

```text
（rewind）在这个分叉里，你还没有提出下面的问题，用户已预先作答。
请把它当作你调用 question 得到的结果，据此继续，不要再问一遍。
问题：Q
回答：A
```

### 2.4 骨架（伪代码，未实现）

```ts
run: async () => {
  const route = ctx.ui.router.current()
  if (route.type !== "session") return
  const point = await pickQuestionPoint(ctx, route.sessionID) // dialog.select：列出决策点
  if (!point) return
  const answer = await ask(ctx, point.questions, point.answers) // 重建表单，预填旧答案；Esc 返回 undefined
  if (answer === undefined) return
  const fork = await ctx.client.session.fork({ sessionID: route.sessionID, before: point.messageID })
  ctx.ui.router.navigate({ type: "session", sessionID: fork.data.id })
  await ctx.client.session.synthetic({
    sessionID: fork.data.id,
    text: rewindText(point.questions, answer),
    description: `重新回答：${point.questions[0].header}`,
  })
}
```

### 2.5 限制

1. **问答形态不是 tool call**：模型把它当 user 消息读。想让转录里看起来像原生问题卡片，需要在 TUI 侧用 slot 自己渲染（纯展示层）。
2. **同一消息里 question 之前的调用一并丢失**：边界是整条 `a1`。如果模型在提问前已经在 `a1` 里读了几份文件，fork 会把这些调用也丢掉，模型需要重做。问答单独占一条「纯提问」消息时没有这个问题；问答之前已有大量工作不想丢时，用 hook 改写方案。
3. **模型可能再问一遍**：提交文本已经要求「不要再问」，个别模型仍可能调 `question`，属于提示词问题，不是机制问题。
4. **多问题 / 多选**：一次 `question` 调用可以含多个问题、`multiple: true`；表单重建与文本拼装要按 `questions` 的顺序对齐。
5. **防重入**：沿用现有 `/forkq` 的 `busy` 做法，表单打开期间再按一次命令不能重复触发。

---

## 3. 其它路线

### 3.1 hook 改写方案（现行）

2026-12-04 决定维持这条路线。fork 保留问答，`context` + `compaction` hook 把 tool result 的文本换成新答案。模型看到的是原生 tool result，
但持久历史、TUI、导出、`session.context` 里仍是旧答案——**历史与模型视图分叉**；UI 这一层可以用 TUI slot 对被 override 的调用
自定义渲染来补。详见 [question-rewind-plan.md](./question-rewind-plan.md) §5，决策记录见其 §0。

### 3.2 改 core：rewind-and-replay（真正的原生形态）

目标：fork 到 question 点之后，由 runner 重新执行那次调用，原生表单弹出，结果写入历史，模型继续。需要动四处：

1. **part 级边界**：`Session.fork` 支持只复制到 assistant 消息里的某个 tool call part，并把该调用标为未结算
   （`state.status: "running"`）、消息标为未完成；
2. **drain 前置执行阶段**：`SessionRunner.drain` 在 `llm.stream` 之前，对「有意重放」的调用复用现成的
   `executeTool` + `publisher.toolExecution`，发布结果之后再进模型请求；
3. **与恢复路径区分**：`settleStaleToolCalls` 现在把所有残留调用标失败，需要能识别重放标记并放行；
4. **模型视图**：`assistant()` 对重放期间的悬空调用保持现有丢弃逻辑即可（执行发生在请求之前）。

量级：动 fork 边界语义和 runner 状态机，属于核心改动，适合作为 upstream feature，不适合做成本地补丁。

### 3.3 直接改 SQLite（已否）

**想法**：V2 用 SQLite 存消息，绕过 API 直接把 question 的 tool result 改成新答案——原生形态，而且历史、UI、模型三方一致。

**没有暴露的接口**：

| 层 | 能碰到的 |
|---|---|
| 插件 API | 只有 `ctx.storage`（KV 表，按插件 ID 隔离），够不到消息表 |
| 插件进程内 | 插件 effect 的 context 被替换成只剩 Scope / Logger / Tracer（`packages/core/src/plugin.ts` 的 `load`），拿不到 `Database.Service`；运行时只把 `effect` 和 `@opencode/plugin` 提供给插件（`packages/plugin/src/runtime-modules.ts`） |
| `@opencode/core/database` | npm 上公开（`"./*"`），但属于内部实现：插件引到的是自己那份拷贝，打开时会跑它自己的迁移（`DatabaseMigration.apply`），对在线库很危险 |
| SDK | 自己 embed 时能拿到 `Database.Service` / `Bus.Service`，但那是在写自己的宿主，不是插件 |

**物理上可行**：库是单个 SQLite 文件，WAL + `busy_timeout`，多进程可读写；读消息时直接查库（`SessionHistory.messageEntries`）。
fork through 之后改 fork 里 `session_part` 表中对应 `call_id` 的那一行——`data` JSON 的 `state.content[0].text`（模型读的）与
`state.metadata.answers`（TUI / mini 渲染的）——模型上下文、`session.context`、compaction、之后的 fork、导出都会读到新答案。

**否掉的原因**：

| # | 风险 | 依据 |
|---|---|---|
| 1 | 事件日志与投影分叉：`event` 表里仍是旧答案的 `session.tool.success`，`experimental.session.log` 重放出来的是旧答案；投影「可从 event 重建」，一旦重建改动就丢 | `packages/core/src/bus.ts`（`readAfter` / `log`）、[10-storage-sqlite.md](./10-storage-sqlite.md) §10.3 |
| 2 | 两套布局并存：part rows 默认开，开关之前的旧消息内容还在 `session_message.data.content`，读取时按 `[...part 行, ...inline]` 拼接；改错地方等于没改 | `session/projector.ts`（`partRowsEnabled`）、`session/history.ts`（`withParts`） |
| 3 | 没有事件扇出：已经打开该会话的 TUI 不会刷新，只能先改后导航 | — |
| 4 | 读时做 Schema 校验：`content` 必须非空、`answers` 必须是 `string[][]`；写坏一行，整段历史加载失败（`entriesForRunner` 外层是 `orDie`） | `session/history.ts`、`packages/schema/src/session-message.ts`（`ToolStateCompleted`） |
| 5 | 表结构是 Core 私有，不保证稳定（已经靠一个实验开关换过一次布局）；库文件按 channel 分，只能放在 server 插件里做，还得自己复刻定位逻辑 | [10-storage-sqlite.md](./10-storage-sqlite.md) §10.8 |

顺序也不能反：改父会话的行等于篡改真实历史，还会被之后所有 fork 带走。

**收益对比**：相比 hook 改写，直接改库唯一多出来的收益是 TUI 也显示新答案。要这个收益，在 TUI 插件里用 slot 对被 override 的调用
自定义渲染即可，不必碰库。

### 3.4 改 core：fork 复制时改写（比 3.2 更轻）

比 rewind-and-replay 轻得多：不动 runner，表单仍由 TUI 先收集（同 §2 的「先弹表单、后 fork」）。

1. `session.fork` 加一个可选参数（`callID → 新答案`）；
2. projector 复制 `session_part` 行时，替换 `state.content[0].text` 与 `state.metadata.answers`；
3. fork 本来就在生成新行，`session.forked` 事件里带上改写内容，事件日志就能完整解释投影，没有 §3.3 的分叉问题。

改动面：`Session.fork`、fork 投影、协议，以及重新生成 client。注意不能复用 `session.message.content.updated`——
它在 `packages/schema/src/session-event.ts` 里标注为「Replay-only: older releases allowed replacing completed assistant content」，
即现行设计已经不允许替换已完成的 assistant 内容。

---

## 4. 方案对比

| 方案 | 弹表单前 LLM | 回答后 LLM | 模型看到的问答形态 | 持久历史 = 模型视图 | 旧答案在该分支 | 改 core |
|---|---|---|---|---|---|---|
| fork before + 消息提交（§2，暂不实现） | 0 | 1 | user 消息 | ✅ | 不存在 | 否 |
| **hook 改写（现行，§3.1）** | 0 | 1 | tool result（新答案） | ❌ 转录仍是旧答案 | 存在，被遮盖 | 否 |
| fork before + 直接续跑 | 1（重新生成 + 重问） | ≥1 | 原生 tool call | ✅ | 不存在 | 否 |
| fork 时改写（§3.4） | 0 | 1 | tool result（新答案） | ✅ | 不存在 | 是（轻） |
| rewind-and-replay（§3.2） | 0 | 1 | 原生 tool call | ✅ | 不存在 | 是 |
| 直接改 SQLite（§3.3，已否） | 0 | 1 | tool result（新答案） | ⚠️ 投影一致，`event` 表仍是旧答案 | 投影中不存在 | 否，但直接改私有表 |

决策：维持 hook 改写，记录见 [question-rewind-plan.md](./question-rewind-plan.md) §0。

---

## 5. 实现时的验证清单

1. 原会话没有任何变化（消息数、`session.context` 一致）；
2. 新会话的 `session.context` 到 `u1` 为止，不含 `a1`；
3. 表单弹出前后没有新的模型请求（看 `session.execution.*` 事件或 usage）；
4. 提交后模型直接按新答案继续，没有再次调用 `question`；
5. Esc 取消不产生新会话；
6. 多问题 + `multiple: true` 的调用能正确重建并按顺序回填；
7. 父会话在表单打开期间继续产生消息，边界仍钉在 `a1`。

---

## 6. 相关阅读

- 现行方案：[question-rewind-plan.md](./question-rewind-plan.md)——fork / revert 边界语义、API 支持度、hook 改写方案（§5）与决策记录（§0）
- 请求组装与 hook 触发位置：[02-conversation-agent-loop.md](./02-conversation-agent-loop.md)、[06-hook-mechanism.md](./06-hook-mechanism.md)
- 命令机制（`/forkq` 这类 TUI 命令与 md 命令的区别）：[14-command-mechanism.md](./14-command-mechanism.md)
- 不变式：[04-v2-session-core-map.md](./04-v2-session-core-map.md)
