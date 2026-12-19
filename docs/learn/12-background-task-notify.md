# 12. 后台任务主动唤醒：bash 转后台后，对话怎么"自动续上"

> 本课回答：**opencode V2 调用的 bash 后台程序完成后，能主动发起对话吗？**
> 结论：能——**agent 自己发起的后台任务**（`shell` 工具 `background: true`）完成时，会把一条
> synthetic 消息写进持久化收件箱并 **wake 会话**：会话空闲就新起一轮执行，运行中就在下一个
> 安全边界注入。模型因此敢承诺 *"DO NOT poll, you will be resumed automatically"*。
> 对照：**用户自己提交的后台命令**只入队通知、不唤醒。
>
> 承接第 3 课（steer/queue 输入并发）与第 9 课（v2 执行链路）；本课以当前实现
> （`SessionInbox` + `Job` + `SessionExecution`）为准。
> 整个投送与唤醒都在 **server 进程**内完成，**不需要 TUI/WebUI 客户端在线，也不是由 SSE 驱动的**（见 §12.6）。

## 12.1 两种后台 shell，两种唤醒策略

| 发起者 | 入口 | 完成通知 | 是否唤醒模型 |
|---|---|---|---|
| **agent**（模型调工具） | `shell` 工具 `background: true` | `sessions.synthetic(...)` 默认参数 | **会**（wake） |
| **用户**（TUI/API 提交命令） | `Session.shell` | `synthetic(..., { resume: false })` | **不会**（admit-only） |
| 重启恢复中的 shell 通知 | `restart.ts` `recoverToolJob` | 同上 `resume: false` | 不会（同理） |
| **subagent** 完成 | `SubagentReport` / `SubagentCompletion.deliver` | 写父会话 synthetic 后 `wake(parentID)` | **会**（父会话） |
| Code Mode worker 的 shell 通知 | `tool/plugin/shell.ts` | `resume: false` | 不会（worker 由 Code Mode 自己管理） |

设计动机：agent 发起后台任务是在"等结果继续干活"，完成即新工作到达，应该自动续上；
用户自己跑的命令完成了，不该让模型自己转起来。

## 12.2 建立：`shell` 工具的 background 模式

`packages/core/src/tool/plugin/shell.ts`：

1. `shell.create(...)` 起真实子进程；`background: true` 时 `timeout = input.timeout ?? 0`（不限时）
2. `startJob` 调 `jobs.start({ id, type: "shell", recovery: { kind: "shell", sessionID, shellID, command }, run })`
   注册成 **Job**——可恢复任务：
   - `jobs.start` 先建进程内 `Active` 记录；真正转后台时（`jobs.background(job.id)`）才分配
     `notificationID`（`packages/core/src/job.ts` 的 `markBackground`）
   - `persistBackground` 把记录写入 **SQLite `job` 表**（`packages/core/src/job/sql.ts`，主键
     `notification_id`，含 `session_id` / `child_session_id` / `kind` / `status` /
     `output` / `error` / `recovery` JSON）——**跨 server 重启存在**
3. `jobs.background(job.id)` 标记转后台；fork `notifyWhenDone` 观察者；
   工具**立即返回**：

   ```
   Command moved to the background (shell ID: xxx).
   Output is streaming to: <file>
   ```

4. 返回内容附带 `BACKGROUND_INSTRUCTION`（shell.ts），这是**给模型的协议**：

   > You will be notified automatically when the command finishes... **DO NOT poll**...
   > If you have nothing else to do, end your response; **you will be resumed automatically**
   > when the command finishes.

   前台命令被打断/转后台（`jobs.block` 返回 `backgrounded`）走同一条路（shell.ts）。

## 12.3 完成时：`notifyWhenDone` → `sessions.synthetic`

观察者 fiber（shell.ts 的 `notify`）：

```
jobs.wait({ id })                       # 等 Job 终态：completed / error / cancelled
  → 收集输出（shell 捕获结果经 Deferred 送达；error 取 info.error；cancelled 取 "Cancelled"）
  → ShellResult.notification({...})     # packages/core/src/shell/result.ts
      文本形如:
      <background-result kind="shell" id="<jobID>" state="completed" command="bun run build">
      ...命令输出...
      </background-result>
      （非零退出附 "Exit code: N"，超时附 notice 等，由 shell/result.ts 生成）
  → sessions.synthetic({
        id: info.notificationID,        # 幂等键：重试不产生重复消息
        sessionID,
        description: command,
        ...notification,
      })                                # 注意：没传 resume → 默认唤醒
  → jobs.completeBackground(notificationID)   # 删除 job 表行并清理内存记录
```

异常分支：会话被删除（`Session.NotFoundError`）时吞掉；worker 正在停止/已关闭时只调用
`completeBackground` 确认，不再投递。

`Session.synthetic` 实际由 `SessionSynthetic.make` 实现
（`packages/core/src/session/synthetic.ts`；`session.ts` 只是绑定了 `sessionID`）：

```ts
const admitted = yield* inbox.admit({
  id,
  sessionID,
  item: {
    type: "synthetic",
    delivery: input.delivery ?? "steer",   // ← 默认 steer（插队投递）
    payload: { text, description, metadata },
  },
})                                          // ① 写持久化 session_inbox 行
if (input.resume !== false && !(yield* get).revert)
  yield* wake(sessionID)                    // ② 主动唤醒（本课的核心）
return admitted
```

注意 `wake` 在 `!(yield* get).revert` 时触发；`revert` 中的会话只准入不唤醒。
`resume: false` 仍然会写入 inbox 并留下未读通知，只是不响门铃。

## 12.4 wake 语义：空闲起新执行，运行中合并

`SessionRunCoordinator.wake`（`packages/core/src/session/run-coordinator.ts`）：

```
wake(sessionID):
  ├─ 该 Session 有活跃执行 → pendingWake = 合并（scope 取更宽的 "input"）
  │   （当前 drain 结束时 settle() 读到 pendingWake → 起 successor drain）
  └─ 空闲 → start() 新 execution（durable claim 同事务写入，见第 11 课 §11.7）
```

多次 wake **coalesce 成一次**：同一时刻无论多少后台任务完成，会话至多被"门铃"响一次。

## 12.5 投递：synthetic 消息如何进入模型上下文

新执行（或 successor drain）在 `SessionRunner.drain` 里推进（`runner/llm.ts`）：

```
advanceToStep 循环:
  nextPromotable(db, sessionID, 边界scope)
    ├─ 有 pending steer → 优先取（任何边界 steer 都赢）
    └─ scope="input"（入口/空闲边界）才轮到一条 queue
  SessionInbox.promote(db, bus, sessionID, scope)   # inbox.ts
    ├─ steers 按入队顺序整批提升；遇到控制项（compaction/move）停下不越过
    ├─ publish → bus.publish(session.inbox.delivered, ...)
    │    ★ 同一个事务：消费 session_inbox 行 + 插入可见消息（投影）
    └─ promoted > 0 → 步数配额重置 step = 1
  → 准备上下文 → 发起一次 llm.stream（消息历史里已含完成通知）
```

两种时序：

- **会话空闲**（agent 已结束回答）：wake 直接新起一轮执行——通知作为新的输入被提升，
  模型带着命令输出继续干活。这就是"后台程序完成后主动发起对话"。
- **会话运行中**：wake 合并进当前执行；在每个 step 之间的安全边界
  （`runner/llm.ts`，scope 收窄为 `"steer"`）通知被提升，同一轮执行的下一次
  `llm.stream` 就能看到它——不打断正在流的调用。

投递语义与第 3 课的 steer/queue 完全一致；synthetic 完成通知走的就是 steer 通道。
模型看到的是一条 **user-role 的 `<background-result>` 消息**（不是用户发言）。

## 12.6 投送与唤醒在 server，不依赖客户端或 SSE

一个常见误解是：后台 shell 跑完后，得有个 TUI/WebUI 客户端连着、由客户端来"投递 inbox"
或"响应 SSE 完成事件"才会唤醒会话。实际上两件事都在 **server 进程**里发生，客户端只是观察者：

```
后台进程结束
  └─ server: notify 观察者 jobs.wait 醒来
       └─ server: sessions.synthetic
            ├─ SessionInbox.admit  写 SQLite session_inbox（server 内部）
            └─ SessionExecution.wake
                 └─ SessionRunCoordinator 在 server 进程内起/续跑 drain fiber
                      └─ SessionRunner 提升 inbox → 调模型 → 执行工具 → 落库
```

- **inbox 准入与投送**：`SessionInbox.admit` / `SessionInbox.promote` 直接读写 server 的
  全局 SQLite；`promote` 的事务自己消费 inbox 行并插入可见消息，不经过任何客户端 API。
- **唤醒**：`SessionExecution.wake` 修改的是本进程 `SessionRunCoordinator` 的 doorbell，
  起的是 server 进程里的执行 fiber（托管 daemon 是共享后台服务）。
- **零客户端也在跑**：即使没有任何 TUI/CLI/Web 连接，server 仍会跑完一轮并落库结果；
  客户端之后连上只是把历史/状态读出来。唯一前提是 **server（托管 daemon 或
  `opencode serve`）本身在运行**。
- **server 挂了也不依赖客户端恢复**：`session_inbox`、write-ahead claim、`job` 表都在
  SQLite；server 重启时由 `restart.ts` / `reattach` / `pendingBackground` 补投通知并
  恢复带 claim 的 Session（第 11 课）。恢复动作同样发生在服务端启动流程里。

### SSE 是单向观察，不是执行或唤醒机制

- server 把状态变化发布到 `Bus`（如 `session.execution.started` / `succeeded` / `failed` /
  `interrupted`、`session.inbox.enqueued` / `delivered`、`job.updated`、消息/part 事件等）。
- `packages/server/src/event-feed.ts` 的 `EventFeed` 监听 `Bus`，把事件编码成
  `data: <JSON>\n\n` 帧，通过 `GET /api/event` 的 SSE 流扇出给已连接客户端。
- 这条流是 **live-only / volatile**：不重放、断线期间事件会丢、慢消费者（4096 队列满）
  会被断流；客户端断线重连后靠读持久化快照 + durable 事件日志
  （`GET /api/experimental/session/:id/log`）补齐。
- SSE 方向是 **server → client 的通知**，客户端不需要回 ACK 来推进流程；没有订阅者在听，
  `EventFeed` 直接丢弃该事件，server 端的 admit / wake / runner 照常进行。
- 事件发布与唤醒是两条独立路径：`Session.synthetic` 先完成 inbox 准入并调用 `wake`，
  projector / Bus 再负责记录与扇出事件；唤醒不会等待任何 SSE 客户端。

一句话：**后台完成 → server 自己写 inbox + 自己 wake 跑下一轮 → 同时把事件经 SSE 推给
在线客户端供显示。客户端在线与否只影响"能不能实时看到"，不影响任务会不会被唤醒和投送。**

## 12.7 可靠性设计

| 关注点 | 机制 | 位置 |
|---|---|---|
| 通知不重复 | `notificationID` 复用为 inbox 条目 ID，admit 幂等 | `job.ts`、`synthetic.ts` |
| 客户端断开不影响 | 观察者 fork 在 server scope；注释明确 "The server owns completion recording even if the submitting client disconnects" | `session.ts`、`tool/plugin/shell.ts` |
| server 重启不丢 | `job` 表持久化恢复记录；启动恢复补发通知（shell 可 reattach 或标记 cancelled） | `job.ts`、`restart.ts`、`tool/plugin/shell.ts` |
| subagent 外发不丢 | `recordSubagentReport` 写 outbox 行；`completeBackground(id, parentID)` 把 `wake_on_restart` 转写到父 inbox 行 | `execution.ts`、`job.ts`、`subagent-completion.ts` |
| 输出不再可得 | shell 输出文件被清理时回退 "Shell command output is no longer available." | `shell/result.ts` |
| 通知会话已删 | `Session.NotFoundError` → 静默吞掉 | `tool/plugin/shell.ts` |

## 12.8 完整时序：agent 发起后台构建

```
模型: shell({ command: "bun run build", background: true })
  ├─ server: shell.create → jobs.start(recovery) → jobs.background
  │          （job 表落行）fork notifyWhenDone; 工具立即返回 "moved to the background"
  ├─ 模型: 读到 BACKGROUND_INSTRUCTION → 没有别的可做 → 结束回答（会话空闲）
  │
  ……构建运行中，用户与模型继续聊别的（或什么都不做）……
  │
  构建完成（exit 0）
  ├─ server: notifyWhenDone: jobs.wait → 组装 <background-result kind="shell" ...>
  │   → sessions.synthetic (delivery=steer)
  │      ├─ session_inbox 落行（session.inbox.enqueued）
  │      └─ execution.wake
  ├─ coordinator: 空闲 → start 新 execution（durable claim）
  ├─ runner: promote → session.inbox.delivered（同事务插可见消息）→ step 重置
  ├─ llm.stream: 上下文含完成通知 → 模型检查构建结果、继续任务
  └─ 在线客户端: 通过 SSE 事件流实时渲染新一轮输出（不在线也不影响以上步骤）
```

## 12.9 相关机制：subagent 后台任务

`packages/core/src/tool/plugin/subagent.ts` 与 shell 同构：

- `background: true` → `subagents.background(recovery)`（Job，kind `"subagent"`，
  持久化父子会话 ID）→ 立即返回 *"You will be notified automatically when it finishes"*
- 子会话完成 → `SubagentCompletion.deliver` 向**父会话**注入 synthetic 通知（含子会话结果摘要），
  再调用 `deps.wake(parentID)`（同样检查 `revert` 与 worker 状态）
- 重启恢复时（`restart.ts`）子会话还能续则续跑，否则向父会话补发结果通知

## 12.10 对插件/工具开发的启示

- **工具不要在 step 里无限等待**：长任务应尽快返回，把"完成"作为新输入注入。
  当前后台 Job 是 Core 内部能力，外部插件 Context 没有直接暴露；
  插件应把长任务拆成可轮询的短工具，或通过 `ctx.session.synthetic` 在完成时通知。
- **完成通知 = synthetic 消息**：不要试图直接改历史；走 `synthetic` 才能获得
  准入、持久化、wake 和边界晋升。
- **唤醒策略要克制**：只有"模型确实需要继续工作"时才默认 resume；
  纯提醒/状态同步用 `resume: false`，避免空闲会话被无故拉起。
- **幂等键很重要**：通知用稳定 ID，重试/重启不会产生重复消息。
- **不要依赖客户端在线**：服务端逻辑（投递、唤醒、恢复）必须自洽；客户端事件流只负责展示，
  不能成为任务完成的前置条件。

## 12.11 小结

1. **完成通知 = synthetic steer 消息 + wake**，不是回调、不是轮询——走和用户输入同一条
   持久化收件箱链路。
2. **唤醒策略按发起者区分**：agent 发起的会 wake；用户发起与重启恢复通知 admit-only。
3. **投递时机二分**：空闲起新执行；运行中在安全 step 边界注入（不打断流中的调用）。
4. **投送与唤醒全在 server 进程**：inbox 准入/提升直接操作 SQLite，wake 起的是 server 内
   执行 fiber；零客户端、无 SSE 订阅者也能完成。
5. **SSE 只是单向观察**：`/api/event` 把 Bus 事件 volatile 地扇出给在线客户端，不承载
   投递或唤醒，也没有客户端 ACK。
6. **一切状态在 SQLite**：inbox 行、`job` 表、可见消息投影、durable claim 落库——崩溃、重启、
   多客户端都不会丢通知或重复通知。
7. `BACKGROUND_INSTRUCTION` 是模型侧协议的一半：工具承诺"会叫你"，提示词约束"别轮询"，
   两者配对才省 token。
