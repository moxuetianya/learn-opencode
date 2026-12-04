# 15. 会话历史的尺度与形态：Step / Turn / Epoch、revert 与 fork

> 本课回答一组读 `packages/core/src/session/` 时最容易混淆的问题：
>
> - ReAct 循环里的 step、turn、epoch 分别是什么？除了它们还有哪些概念？
> - agent 的 step 预算是怎么来的，是模型算的吗？
> - 多次 undo / redo 之后，SQLite 里的会话会变成树吗？历史会丢吗？
> - fork 是"引用父会话"还是"复制一份"？子会话能用父会话的 prompt cache 吗？
>
> 结论先放这里：
>
> 1. **step** 是一次逻辑 LLM 调用，**turn** 是"从 prompt 提升到会话将空闲"的一整段 step，**epoch** 是指令基线的纪元。三者是三种不同的尺度，循环本身还依赖准入、调度、投递、续跑等一整套概念（15.3）。
> 2. step 预算是 **agent 配置** `agents.<name>.steps`，不配置就没有上限，模型不参与计算（15.4）。
> 3. 每个 session 的消息是**按 `seq` 排序的线性日志**。undo 只是 `session_v2.revert` 上的一个标记，redo 是清标记，**只有 commit 才物理截断**；不会形成树，被截断的历史也不会保留（15.7、15.8）。
> 4. fork 是**到边界为止的物理全量复制**，不是 COW；复制完父子只剩元数据关联。一级 fork 沿用父会话的 cache affinity，前缀一致时有机会命中父会话的 prompt cache（15.9、15.10）。

前序：第 2 课（一次对话）、第 3 课（并发边界）、第 4 课（术语表）、第 10 课（存储）。
附录 [instruction-delta-and-cache.md](./instruction-delta-and-cache.md) 讲 epoch 的完整账本，本课只做回顾。

---

## 15.1 三种尺度

| 术语 | 含义 | 时间跨度 | 代码 |
|---|---|---|---|
| **Step** | 一次**逻辑 LLM 调用**，durable 记录只覆盖模型可见区间 | 一次 `llm.stream`（可含多次 Physical Attempt） | `runner/step.ts` 的 `SessionStep.attempt` |
| **Turn** | 从 **prompt 提升**到**会话将空闲**之间的全部 step | 若干 step | `runner/index.ts` 的 `Position`、`runner/llm.ts` 的 `drain` |
| **Epoch** | **指令基线**的纪元：`seq < epoch_start` 的指令增量已折叠进基线 | 跨越多个 turn，直到下一次 compaction | `instruction-state.ts` |

一句话：**step 管"一次模型调用"，turn 管"这一整段助理工作从哪到哪"，epoch 管"指令的哪一部分算稳定基线"。**

---

## 15.2 循环的完整概念地图

step / turn / epoch 只是三种尺度，循环本身靠下面这张网运转：

```
输入层    admit(收件箱) → wake(门铃) → delivery(steer/queue) → promote/deliver
调度层    execution(busy period) → drain → coordinator(pendingWake/claim) → interrupt
控制层    safe step boundary → 控制项(compaction/move) → Position → step 配额
调用层    step → Physical Attempt → llm.stream → tool calls → needsContinuation / retry
上下文层  select(session/agent/instructions/tools) → load(model/history) → instruction epoch
持久层    Bus 事件 → 投影(inbox/message/claim) → SQLite
```

| 层 | 概念 | 一句话 |
|---|---|---|
| 输入 | **Admit** | 把 prompt 写成 durable `session_inbox` 行，不阻塞、同 ID 幂等 |
| 输入 | **Wake** | advisory 门铃；运行中合并成 `pendingWake` |
| 输入 | **Delivery** | `steer`（step 边界插队）/ `queue`（空闲边界一次一条） |
| 输入 | **Promote / Deliver** | 同事务删除 inbox 行并插入可见消息 |
| 调度 | **Execution / Busy period** | 一个 Session 一个执行 fiber，从第一次 wake 到真正空闲 |
| 调度 | **Drain** | 一次 `SessionRunner.drain` 的边界循环 |
| 调度 | **Claim / Release** | write-ahead 执行声明，崩溃后可恢复（`session_v2.time_suspended`） |
| 调度 | **Interrupt** | 唯一真正打断在途 `llm.stream` 的手段 |
| 控制 | **Safe Step Boundary** | 只有 step 之间才处理输入和控制项 |
| 控制 | **Position** | `Fresh` / `Continue` / `BetweenTurns` |
| 控制 | **Control item** | `compaction`、`move`，优先且不可被 steer 越过 |
| 调用 | **Physical Attempt** | 一次真实 provider 请求，恰一次 `llm.stream` |
| 调用 | **Continuation** | 本 step 有本地工具调用就需要下一步，否则 turn 结束 |
| 调用 | **Step allowance** | agent 的步数预算；promote 时重置 |
| 上下文 | **Selection / Load** | 每个 step 重选 session/agent/instructions/tools，再解析 model/history |
| 持久 | **Event / Projection** | 只记不可约新事实，投影出读模型 |

---

## 15.3 Step 与 step 预算

### Step 的边界

- 一个 step = 一次逻辑 LLM 调用；通用重试、续流、overflow 压缩重建都是**同一个 step 的新 Physical Attempt**，不消耗新的 step 配额。
- 同一 step 的多个 tool call **并发执行**；跨 step **串行**——当前 step 的所有工具结算完，才会进入下一次 `llm.stream`。
- 一个 step 是否需要下一步由 `SessionStep.attempt` 的 `needsContinuation` 决定：有本地工具被调用或结算、且没有触发 `endsTurnTool`、也没有 `toolChoice: "none"` 时才续跑。

### 预算来自配置，不是模型

```jsonc
// opencode.json
{
  "agents": {
    "build": { "steps": 4 }
  }
}
```

| 环节 | 位置 |
|---|---|
| 配置字段 `ConfigAgent.Info.steps`（`PositiveInt`，可选） | `packages/schema/src/config/agent.ts` |
| 写入 `Agent.Info.steps` | `packages/core/src/config/plugin/agent.ts` |
| 判定 `stepLimitReached = steps !== undefined && step >= steps` | `runner/llm.ts` 的 `drain` |
| 到限后追加 `MAX_STEPS_PROMPT` 并设 `toolChoice: "none"` | `runner/max-steps.ts`、`runner/llm.ts` |
| 到限后工具再被调用直接拒绝 | `runner/step.ts`（`"Tools are disabled after the maximum agent steps"`） |

- **不配置就没有上限**：`stepLimitReached` 恒为 false。
- **预算按 turn 计**：每次 promote（新 prompt 或一批 steer）都把 `step` 重置为 1；重置的是预算计数，不是历史序号。
- V1 的 `maxSteps` 已废弃，只是 `steps` 的别名。

---

## 15.4 Turn：从 prompt 提升到会话将空闲

### 定义

> **Turn（assistant-turn）= 从一条 prompt 被 promote（变成可见消息）开始，到会话"将要空闲"为止，所包含的全部 step。**

- turn **不是数据库字段**，没有 `turn_id`。durable 记录是 step 级的。
- runner 用 `Position` 表达"我在 turn 的哪个位置"：`Fresh`（新工作）/ `Continue`（turn 中，还有 step）/ `BetweenTurns`（最后一步做完）。
- `drain` 的注释直接写着 "Each drain is one turn"。
- 边界能吃多少输入由 `reach` 决定：`Continue` 时只吃 steer（或 entering 时的 control）；进入/空闲边界可以吃一条 queue。

### 例子 1：steer 折进同一个 turn

```
t0  用户 U1：「修复登录 bug」 delivery=steer
    → inbox 写一行 → wake → execution 开始
    → 入口边界 reach="input" → promote U1 → step=1

t1  Step 1：llm.stream
    模型调用 read(a.ts)、read(b.ts)（并发）
    step 结束 needsContinuation=true

t2  （Step 1 还在跑）用户 U2：「顺手加个测试」 delivery=steer
    → 只写 inbox + pendingWake，不打断当前流

t3  边界 Continue reach="steer"
    → promote U2（属于同一个 turn）→ step 配额重置为 1

t4  Step 2：历史 = U1 + 工具结果 + U2 → 调 edit、bash

t5  Step 3：模型给出最终回答，不再调工具
    needsContinuation=false → at = BetweenTurns

t6  空闲边界：没有可 promote 的输入 → idle hook → drain 返回 Complete
    → execution 终态 → 投影出一条 idle 消息
```

这个 turn 包含 **3 个 step**、2 条用户消息、1 条 idle 标记。

### 例子 2：queue 开启新 turn

如果 U2 用的是 `delivery=queue`：

```
t3  边界 Continue reach="steer" → queue 是 Parked，不 promote
t5  Step 3 结束，needsContinuation=false
t6  边界 BetweenTurns reach="input" → promote 这条 queued prompt → step 重置为 1
    → 这是新 turn 的 Step 1
```

| | steer | queue |
|---|---|---|
| 何时生效 | 下一个 step 边界 | 当前 turn 将空闲时 |
| 属于哪个 turn | **当前 turn** | **下一个 turn** |
| 会打断当前流吗 | 不会 | 不会 |
| step 配额 | 重置 | 重置（发生在新 turn） |

### 可观测的 turn 边界

- `MessageUpdater` 在 `session.execution.succeeded / failed / interrupted` 时追加一条 `type: "idle"` 的消息。
- `SessionDiff.turn`（`session/diff.ts`）就是用 `user` 消息和 `idle` 标记切分的：**一个 turn 从上一次空闲之后的第一条 prompt 开始，到下一个 idle 标记为止**，期间 steer 进来的 prompt 属于同一个 turn。
- 注意 `idle` 是**每个 execution（busy period）一条**：在空闲边界直接被晋升的 queue 不会让 execution 结束，所以两个 prompt 之间不一定有 idle 标记。

### 易混点

- **"一次回车 = 一个 turn"不成立**：steer 会折进当前 turn。
- **step 预算是 per-turn 的**：新 turn 从 1 重新开始。

---

## 15.5 Epoch：指令基线的纪元

系统提示里的指令源（built-ins、MCP、references、skills、AGENTS.md、会话级 entries…）被拆成两部分：

```
基线（baseline / initial_values）  → 每次请求都放在 system 里，保持稳定
增量（chronological update）       → 变化时追加一条 system 消息，只描述"变了什么"
```

`instruction_state`（每个 session 一行）：

```
epoch_start     本纪元起点 seq；seq < epoch_start 的指令增量已被折叠进基线
through_seq     已应用到哪个 seq
initial_values  基线 { key → hash }
current_values  最新值 { key → hash }
```

### 时间线例子

```
seq 1    第一次请求前
         InstructionState.prepare 读取所有指令源、算 hash
         → 提交 initial delta（不带 text）
         → initial_values = current_values，epoch_start = 1

seq 41   用户改了 AGENTS.md
         下一个 step 前观察到 hash 变化
         → 提交 session.instructions.updated { delta, text: "AGENTS.md changed: ..." }
         → current_values 更新；initial_values 与 epoch_start 不动
         → 模型看到：基线仍是旧值 + 一条"变更说明"消息（缓存前缀不变）

seq 100  自动 compaction 完成
         projector 调用 InstructionState.advanceEpoch
         → epoch_start = 100，initial_values := current_values
         → seq < 100 的指令增量消息不再发给模型，基线直接就是新值
```

### 其他操作

| 操作 | epoch 行为 |
|---|---|
| **revert 提交** | 若截断删掉了某条指令增量或 epoch 起点 → `InstructionState.rewind` 清掉状态行，下次重建基线；否则保留以保住缓存 |
| **move** | 保留状态；目标 Location 的指令差异作为时序增量出现 |
| **fork** | 子会话用父会话**当前**的 `current_values` 作基线，不重放增量 |

细节见 [instruction-delta-and-cache.md](./instruction-delta-and-cache.md)。

---

## 15.6 存储形态：线性日志与表结构

### 消息是一条按 seq 排序的线性日志

```ts
// packages/core/src/session/sql.ts
session_message (
  id          text primary key,
  session_id  text references session_v2(id) on delete cascade,
  type        text,
  seq         integer,
  data        json
)
uniqueIndex (session_id, seq)
```

- `seq` 就是该 Session 聚合的 durable event 序号：projector 写消息时用 `seq: event.durable.seq`。
- `Bus` 把"分配 seq → 跑 projector → 插入 event 行 → 提交"放在**同一个 SQLite 事务**里，所以投影和事件不会出现一半。
- **线性 ≠ 只追加**：
  - 正常对话追加新行；
  - 流式输出**原地更新** `session_part`；
  - **revert commit 截断** `seq >= boundary` 的行；
  - **fork 复制**父会话的前缀到新 session。

### 会话域的表

| 表 | 作用 |
|---|---|
| `session_v2` | 会话元数据：project/workspace、`parent_id`（subagent）、`fork_session_id` / `fork_boundary`、directory、agent、model、permissions、cost/tokens、`revert`（staged revert）、claim 时间、resume 次数 |
| `session_message` | 可见消息投影：`(session_id, seq)`，内容是 `data` JSON |
| `session_part` | assistant 消息的内容分段：主键 `(message_id, ordinal)`，`type`、`call_id`、`data` JSON；随 message 级联删除 |
| `session_inbox` | 未消费工作：`type` ∈ user/synthetic/compaction/move，`delivery` ∈ steer/queue，`enqueued_seq` |
| `instruction_entry` | 会话级 instruction 的增量条目 |
| `instruction_blob` | 指令值的单份存储（按 hash） |
| `instruction_state` | 指令纪元基线 |
| `blob` | 媒体字节，内容寻址（`hash` 主键） |
| `blob_ref` | 谁引用了哪个 blob：`(session_id, message_id, hash)`，带 `seq`；用于 fork 共享与 revert 回收 |

`blob` 用 `onConflictDoNothing` 写入，相同内容在不同会话间只有一份字节；`blob_ref` 是引用计数，删除消息时只回收**没有任何引用**的 blob（`SessionBlob.release`）。

### 模型看到的是"投影后的历史"

`SessionHistory.entriesForRunner` 读的是：

```
instruction baseline
+ session_message 投影（按 seq）
+ 过滤（compaction 窗口 / instruction epoch / 未结算的 assistant）
```

它**不重放 `event` 表**，也不会把被 revert 掉的消息拼回来。

---

## 15.7 Revert：undo / redo / commit

opencode 的 undo 不是编辑器的文本撤销栈，而是 **revert（回退到某条用户消息之前）**，分三种操作：

| 操作 | API | 实际行为 | 是否删数据 |
|---|---|---|---|
| **stage**（undo） | `session.revert.stage` | 写 `session_v2.revert` JSON，并把工作区文件恢复到该消息对应的快照 | **不删** |
| **clear**（redo） | `session.revert.clear` | 清掉 `revert` 字段、恢复文件，然后 `execution.wake` | **不删** |
| **commit** | `session.revert.commit` | 真正截断 | **删除** |

三者都在会话忙碌时返回 `BusyError`（`Session.revert.*` 先检查 `execution.isActive`）。

### undo 不是"追加一条反向消息"

- `session.revert.staged / cleared / committed` 是 durable event，会进 `event` 表，但它们在 `MessageUpdater` 里的投影是 **`Effect.void`**，不会产生任何 transcript 消息。
- `SessionMessage.Type` 里也没有 revert 类型。
- `session_v2.revert` 主要给客户端用：UI 据此把边界之后的消息**隐藏**；模型永远看不到"撤销"这件事。
- 有 staged revert 时执行不会继续：`Session.prompt` 在准入新工作**之前**先 `SessionRevert.commit`，`Session.compact` 同理。

App 侧（`packages/app/src/session/revert.ts`）：

- **rewind**：`interrupt` → `wait` 空闲 → `revert.stage`；被回退的那条 prompt 还原到输入框草稿。
- **redo**：`revert.clear`，只在 commit 之前有效。
- **takeBack**（Stop 之后收回未被回答的 prompt）：`stage({ files: false })` 后立刻 `commit`。

### commit 具体删了什么

`projector` 的 `RevertEvent.Committed` 分支：

```sql
DELETE FROM session_message WHERE session_id = ? AND seq >= boundary.seq;   -- parts 级联
DELETE FROM session_inbox   WHERE session_id = ? AND enqueued_seq >= boundary.seq;
UPDATE session_v2 SET revert = NULL WHERE id = ?;
-- InstructionState.rewind(boundary.seq)
-- SessionBlob.releaseFrom(boundary.seq)
```

注意是 `>=`：**回退到的那条用户消息本身也会被删**（它已经回到输入框里了）。

### 会变成树吗？历史会丢吗？

- **不会变成树。** `session_message` 始终是 `(session_id, seq)` 的线性日志；反复 stage / clear 只是反复改写 `session_v2.revert`。
- **commit 是破坏性的。** 边界之后的消息、parts、未消费 inbox 行都会被删除，相关 blob 会被回收。commit 之后没有 redo。
- `RevertEvent.Committed` 的投影**不删除 `event` 行**，但这不是可恢复的备份：从 `event` 重放会再次执行 `revert.committed`，得到的仍是截断后的状态；blob 也可能已经被回收。
- 想保留"回退前的分支"，**先 fork 再 commit**（15.9）。

真正的"树"只存在于 **session 层**：fork 会新建一个 session 行，用 `fork_session_id` / `fork_boundary` 指向来源，形成会话树；每个 session 内部永远是线性日志。

---

## 15.8 Fork：到边界为止的物理复制

`Session.fork`（`packages/core/src/session.ts`）发布 `SessionEvent.Forked`，`projectFork`（`session/projector.ts`）在**一个事务**里完成复制：

| 内容 | 处理方式 |
|---|---|
| **session 行** | 新建一行：`parent_id = null`、`fork_session_id = 父ID`、`fork_boundary = { type, messageID }`；复制 project/workspace/directory/path/agent/model/metadata/permission/version；cost/tokens 归零；标题加 `(fork #N)` |
| **消息行** | 逐行复制 `session_message`，`session_id = 子ID`，**新 message id**（`${fork事件ID}_${seq}`），**seq 保留原值** |
| **assistant parts** | 复制 `session_part`，`message_id` 换成新 ID，`ordinal` / `type` / `call_id` 保留 |
| **媒体** | 父 Location 启用 blob（`ForkMedia`）时，把子行里的 inline 媒体抽到 `blob` 并给子会话写 `blob_ref`；否则原样复制 |
| **instructions** | `InstructionEntry.snapshot` + 用父会话**当前** `current_values` 初始化子会话的 `instruction_state` |
| **seq 空间** | `Bus.reserveSequence(childID, copiedSeq)`，子会话后续事件从复制位置之后继续 |

边界语义：

- `fork({ before: messageID })` → `boundary.type = "before"`，复制 `seq < 边界`；
- `fork()` 省略 `before` → `boundary.type = "through"`，复制 `seq <= 最后一条`（全量）。

### 不复制什么

- **事件日志**（`event` 行）——子会话只有消息投影。
- **未结算的内容**：进行中的 assistant、running 的 shell / compaction 会被跳过。
- **subagent 子树**（`parent_id` 保持 null）、**后台任务**（compaction 元数据里的 `subagents` / `background` 会被剥掉）。
- **pending inbox**、**staged revert**、**usage / cost**、**execution claim**。

### 父子关系只剩元数据

```ts
// session_v2
parent_id        -- subagent 用，fork 时为 null
fork_session_id  -- 指向来源会话
fork_boundary    -- { type: "before" | "through", messageID }
```

这两列**没有外键约束**，只用于 UI / 统计（`SessionSchema.Info.fork`）。复制完成后：

- 改子会话 → 父会话不动；父会话 revert commit → 子会话不动。
- 删除父会话 → 子会话保留（只有删除 Project 才级联）。
- `fork_boundary` 指向的父消息后来被 revert 删掉 → 只是子会话上的指针悬空，不影响子会话自己的消息。

### 为什么不是 COW

- 每一行 `session_message` / `session_part` 都是新插入的物理行，只是 id 新、seq 和内容一样。
- 没有共享页，也没有"消息块"级的引用计数。
- 唯一的共享是**内容寻址的 blob**（相同图片/附件共用一份字节），这是去重，不是 COW。
- 成本是 **O(历史长度)**：fork 一个长会话要写入 N 条 message + M 条 part。

### 与 revert 同时发生会怎样

`Bus` 的每个 durable event 都在一个 SQLite 事务里投影，fork 和 revert commit 是两个事件，**串行执行**，不存在"复制到一半父行被删"的中间态。先后顺序决定子会话拿到哪一段：

```
顺序 A：fork 先提交
  父：U1 U2 U3 U4
  fork(before=U3)        → 子：U1' U2'      （独立副本）
  父 revert commit(U2)   → 父：U1
  子会话完好，甚至保留了父会话已经删掉的 U2

顺序 B：revert commit 先提交
  父：U1 U2 U3 U4
  父 revert commit(U2)   → 父：U1
  fork(before=U3)        → 找不到 U3，MessageNotFoundError
  fork()                 → 子：U1'           （只能复制剩下的前缀）
```

两种顺序都不会"丢失子会话已有的历史"；区别只是子会话能否拿到 commit 之前的那一段。
另外 `Session.fork` **不检查 `session_v2.revert`**，按原始行复制，所以在 staged revert 期间 fork，子会话可能包含父 UI 当前隐藏的消息——是"多"，不是"少"。

---

## 15.9 Fork 与 prompt cache

opencode 自己不保存 KV cache；它做的是让 provider 有机会命中自己的前缀缓存。

### 路由键：一级 fork 沿用父会话

```ts
// packages/core/src/session/affinity.ts
/** The Session ID that groups model requests for provider cache routing:
 *  children share the parent's, forks the fork source's. */
export const get = (session) => session.parentID ?? session.fork?.sessionID ?? session.id
```

- 普通会话：affinity = 自己的 ID
- **一级 fork**：affinity = 来源会话的 ID
- **subagent**：affinity = 父会话的 ID

`SessionModelRequest.prepare`（`session/model-request.ts`）把它同时用于：

- 请求头 `x-session-affinity` / `X-Session-Id` / `x-opencode-session`（`x-opencode-session-id` 仍是会话自己的 ID）；
- 请求体的 `affinity`，对 OpenAI Chat / Responses 就是 `prompt_cache_key`。

### 内容前缀：复制出来的历史是一致的

- **message id 不进入 provider 请求体**，所以新 id 不影响缓存；
- **tool call id 保留**（`session_part.call_id` 原样复制）；
- directory / project 相同，环境指令来源相同；model / agent 从父会话当前行复制。

### 但不保证命中

| 影响因素 | 说明 |
|---|---|
| **system 前缀可能变** | fork 用父会话**当前**的 instruction 值，而不是 boundary 时刻的值；boundary 之后改过 AGENTS.md / skills / agent instructions 就对不上 |
| **tools 前缀可能变** | 子会话复制的是父会话**当前**的 agent / permission；之后改过权限或工具集就不同 |
| **model 可能变** | 复制的是父会话当前 `model` |
| **provider 策略不同** | OpenAI 是自动前缀缓存（`prompt_cache_key` 只影响路由）；Anthropic 依赖显式 `cache_control` 断点；Gemini 是隐式 + 独立 CachedContent（见 `packages/ai/src/cache-policy.ts`） |
| **断点位置** | 显式断点策略下，子会话第一次请求的尾部是新 prompt，对话正文部分未必能命中；tools / system 断点仍可命中 |
| **TTL** | prompt cache 通常只活几分钟 |
| **嵌套 fork** | `model-request.ts` 里有 TODO："Persist cache lineage so nested forks reuse the root session's cache key"。二级 fork 的 `fork.sessionID` 指向一级 fork，而一级 fork 当时的请求用的是根会话的 affinity，所以二级 fork 通常不复用根缓存 |

子会话命中时，usage 里会出现 `tokens_cache_read`；子会话的统计从 0 开始，不继承父会话的累计值。

---

## 15.10 速查与常见误区

| 你看到的现象 | 对应的概念 |
|---|---|
| 模型被调用了一次（内部重试多次） | **Step** / 多个 **Physical Attempt** |
| 调了 3 个工具又想了 2 轮 | 同一个 **Turn** 里的若干 **Step** |
| 模型干活时插话，下一轮被看到 | **steer**，属于当前 **Turn** |
| 排队的话等前面答完才被看到 | **queue**，开启下一个 **Turn** |
| 改了 AGENTS.md，模型收到一条"变更说明" | **指令增量**，基线未变 |
| compaction 后那条"变更说明"消失 | **Epoch 前移** |
| Esc 连按两次，流被打断 | **Interrupt** |
| 进程崩溃后会话还能续上 | **Claim** + **Inbox** |
| undo 后消息变灰、文件被还原 | `session_v2.revert`（stage），行还在 |
| redo 后消息回来 | `revert.clear` |
| undo 后发送新消息，旧消息消失 | `revert.commit`，物理截断 |
| `/fork` 出现一个新会话 | 物理复制到边界，新 ID、保留 seq |

| 误解 | 事实 |
|---|---|
| step 预算是模型估的 | 是配置 `agents.<name>.steps`，默认无上限 |
| 一次回车就是一个 turn | steer 会折进当前 turn |
| undo 会追加一条反向消息 | 只是 `session_v2.revert` 标记，transcript 里没有 |
| 多次 undo / redo 会形成分支树 | 消息始终线性；commit 是截断 |
| commit 之后还能 redo | 不能，被删的行没有保留 |
| fork 共享父会话历史（COW） | 物理复制，只有 blob 按内容去重 |
| fork 后继承父会话的用量和缓存统计 | 不继承；只有 affinity 共享，影响路由 |
| `event` 表还在就能还原被 revert 的消息 | 重放会再次执行 `revert.committed`，结果仍是截断 |

---

## 15.11 相关阅读

- [02-conversation-agent-loop.md](./02-conversation-agent-loop.md)：Step 内部、请求组装、hook 链路
- [03-input-concurrency.md](./03-input-concurrency.md)：inbox、steer/queue、协调器与中断
- [04-v2-session-core-map.md](./04-v2-session-core-map.md)：术语表与不变式
- [10-storage-sqlite.md](./10-storage-sqlite.md)：事件溯源、表结构、迁移
- [instruction-delta-and-cache.md](./instruction-delta-and-cache.md)：epoch 的完整账本与缓存账
- [question-rewind-plan.md](./question-rewind-plan.md)：fork / revert 以任意消息为边界的可行性
