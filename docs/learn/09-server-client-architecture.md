# 9. Server / Client 架构：职责边界与执行位置

> 本课回答三个问题：
> 1. server 和 client 各负责什么？
> 2. **tool-use 到底是谁执行的**？
> 3. 同一目录开多个客户端，为什么"看起来共享"？
>
> 所有客户端（TUI/CLI/Web/Desktop）都是同一个协议上的普通客户端。

---

## 9.1 一张图

```
┌─ Client 进程 ─────────────────────────┐      ┌─ Client 进程 ────────────────────┐
│ @opencode/cli + @opencode/tui         │      │ @opencode/app / desktop          │
│  · 命令、输入、渲染                    │      │  · Solid UI、编辑器集成           │
│  · client store、本地偏好/历史         │      └───────────────┬──────────────────┘
└───────────────┬───────────────────────┘                      │
                │ HTTP JSON + SSE（/api/*）                     │
                ▼                                              ▼
┌─ Server 进程（daemon / standalone / 远端）────────────────────────────────────┐
│ @opencode/server                                                              │
│  · HTTP 路由、认证、CORS、Location 中间件                                      │
│  · Core 服务图：Config、Plugin、Provider、Model、Agent、Tool、Skill、MCP…      │
│  · SessionInbox / SessionExecution / SessionRunner                             │
│  · LLMClient.stream（每个 Physical Attempt 一次）                              │
│  · Tool.Snapshot.execute（bash 是 server 的子进程）                           │
│  · Bus：事件持久化 + 投影 + SSE 扇出                                          │
│  · SQLite：会话、事件、收件箱、Job 恢复记录（全局库）                           │
└───────────────────────────────────────────────────────────────────────────────┘
```

**核心不变式：client 永远不执行工具、不调用模型。**
client 的全部工作 = 组装请求 + 渲染事件 + 本地偏好/历史。

---

## 9.2 包拓扑与依赖方向

```
schema ──▶ protocol ──▶ server
   │            ▲          ▲
   │            │          │
   └──▶ core ───┘──────────┘
          ▲
          ├── client（只依赖 schema / protocol）
          ├── cli / tui / app / desktop
          └── sdk（client + core + server，供嵌入）
```

| 包 | 角色 | 关键内容 |
|---|---|---|
| `packages/schema` | 契约 | 事件、消息、Inbox、Config、Tool、Model |
| `packages/protocol` | 线协议 | Effect `HttpApi` 组 |
| `packages/core` | 领域运行时 | SQLite、Bus、Session、Runner、Tool、Plugin |
| `packages/server` | HTTP 绑定 | `createRoutes()`，handler + 中间件 |
| `packages/client` | 客户端运行时 | Promise / Effect / Solid 三套入口 |
| `packages/cli` | 命令与 TUI 宿主 | 命令树、非交互 run、服务连接 |
| `packages/tui` | 终端 UI | Solid + OpenTUI 组件与 store |
| `packages/sdk` | 组合包 | 嵌入式使用 |

规则（根 `AGENTS.md`）：**client 不得依赖 core / server**。
这不是风格建议，而是包依赖与生成代码共同保证的边界。

---

## 9.3 tool-use 在哪执行

### 9.3.1 执行链

```
SessionRunner.drain
  → SessionStep.attempt
       ├─ llm.stream(request)
       └─ 对每个本地 tool-call：
            Effect.forkScoped(
              prepared.executeTool({ sessionID, agent, messageID, call })
                → Tool.Snapshot.execute
                     → tool.execute.before hook
                     → tool.execute
                     → tool.execute.after hook
                     → 输出归一化 / 截断
            )
```

- `providerExecuted: true` 的事件（宿主 provider 已代跑的工具，如某些服务端搜索）
  不会在本地执行；
- 所有本地工具都在 **server 进程**；
- `shell` 工具通过 `Shell.Service` spawn 子进程，输出落到 server 的文件，
  返回有界预览 + 完整输出路径；
- 工具执行前会先发布 `session.tool.called` durable 事件，
  崩在中途也能看出"哪些工具正在执行"。

### 9.3.2 client 看到什么

client 只收到：

- `session.tool.input.*`
- `session.tool.called`
- `session.tool.progress`（ephemeral）
- `session.tool.success` / `session.tool.failed`

它不持有工具实现，也不执行权限判断（权限询问由 server 发起，client 只回复）。

### 9.3.3 权限在哪

- `Permission.assert` 在工具叶子内调用，**server 进程**；
- 需要询问时发布 `permission.asked` 事件；
- client 弹窗，`permission.replied` 回到 server；
- server 恢复等待中的工具或抛出拒绝。

因此同一套工具在 TUI、Web、Desktop、CLI 上行为一致。

---

## 9.4 会话执行链路

```
POST /api/session/:id/prompt
  → Session.prompt
       ├─ SessionPrompt.prepare
       ├─ SessionInbox.admit（durable）
       └─ execution.wake
  → SessionExecution（进程级，按 Session ID）
  → SessionRunCoordinator（同 Session 单 drain，跨 Session 并行）
       drain:
         store.get(id)
         → SessionRunner.Service.use(...).provide(instance of session.location)
  → SessionRunner.drain
       ├─ advanceToStep：move/compaction/晋升输入
       ├─ SessionContext.select/load
       ├─ SessionModelRequest.prepare
       ├─ SessionStep.attempt：一次 llm.stream + 工具 fiber
       └─ 继续直到没有工作
```

关键点：

- **执行是 Location 范围**：runner、模型解析、工具、权限、文件系统都从
  `LocationServiceMap.get(session.location)` 借用；
- **协调是进程级**：一个进程内同一 Session 只有一个 drain，集群化之前不跨进程协调；
- **状态全在数据库**：inbox、claim、消息投影、`job` 表；进程崩了可以恢复；
- **投递与唤醒不依赖客户端/SSE**：后台任务完成时，server 自己写 inbox 并调用
  `SessionExecution.wake`，由本进程的协调器启动/续跑 drain；客户端（即使一个都没连）
  只是通过 SSE 观察事件，客户端不会投递 inbox，也不会 ACK 完成事件（第 12 课 §12.6）。

---

## 9.5 多客户端为什么共享

### 9.5.1 daemon 模型

默认所有 CLI/TUI 都连接**同一个后台 daemon**：

```bash
opencode service status
# 读取 ~/.local/state/opencode/service.json
# { id, version, url, pid, password }
```

- 读注册文件 + `GET /api/info` 探活；
- 健康且版本匹配 → 复用；
- 版本不匹配 → 按 `mismatch` 策略替换/忽略/报错；
- 不存在/假死 → 由客户端 spawn 一个 contender（第 11 课）。

```
TUI #1 ─┐
TUI #2 ─┼─→ http://127.0.0.1:<port> → 同一 daemon
CLI run ┘                         │
                                   ├─ 同一全局 SQLite（WAL）
                                   └─ 同一事件流
```

### 9.5.2 共享状态 ≠ 共享进程

- 默认是共享进程（daemon）；
- 但不是必须：`--standalone` 或多个独立 server 仍然会"看到彼此的会话"，
  因为数据在同一个全局 SQLite；
- 这正是为什么"打开的 opencode 看不到另一个 opencode 的会话"通常不是进程问题，
  而是 **channel 不同导致库文件不同**（第 10 课）。

### 9.5.3 一个 server 服务多个目录

`LocationMiddleware` 从请求解析目录：

```
?location[directory]=/path
或 header x-opencode-directory: /path
否则 process.cwd()
```

然后 `LocationServiceMap.get(ref)` 取该目录的服务图。
SDK/client 会自动带目录信息。

---

## 9.6 通信协议

### 9.6.1 HTTP

- 所有 API 在 `/api/*`（`packages/protocol/src/api.ts`）；
- 认证：Basic Auth（`opencode` + service password）；
- Schema 解码失败 → 400；
- 路径参数 / 查询参数 / body 都由 Effect Schema 定义。

### 9.6.2 SSE

| 端点 | 用途 |
|---|---|
| `GET /api/event` | 全局事件流（含插件 RPC 事件），客户端主入口 |
| `GET /api/experimental/session/:id/log` | durable 事件重放（`after` 序号） |

- **服务端**（`packages/server/src/handlers/event.ts`）：返回 `text/event-stream`，
  帧格式 `data: <JSON>\n\n`，可选 `?types=a,b` 在服务端按类型过滤；连接首帧是
  `server.connected`（带 `data.stream` 流 ID）；每 15s 一行 `: heartbeat` 保活；
  响应头 `Cache-Control: no-cache, no-transform`、`X-Accel-Buffering: no`。
- **扇出**（`packages/server/src/event-feed.ts`）：`EventFeed` 听 Bus，每个订阅者一个
  有界 dropping queue（默认 4096）。队列满 → 该流以 `SubscriberOverflow` 失败并关闭
  （慢消费者断流，不无限堆积）。事件是 ephemeral：**不重放、断线期间丢失**。
- **客户端**：生成客户端的 `sse()` 用 `fetch` + `response.body.getReader()` 手写解析
  `\n\n` 分帧 / `data:` 行 / `JSON.parse`（不用 `EventSource`，以便带 header 和
  `AbortSignal`）。Promise 与 Effect client 都用 `SharedEvents`
  （`packages/client/src/shared-events.ts`）把同一 client 实例的订阅**多路复用到一条
  SSE 连接**：首个订阅者建连、最后一个退订才 abort；所有事件都进这条连接，订阅者本地按
  `types` 过滤；`server.connected` 总是广播给每个订阅者；每个本地订阅者也有 4096 队列上限。
  客户端 45s 无字节判定 stall 并重连。
- **插件 RPC 事件走同一条流**：`ctx.rpc.register` 的 `events.emit("changed", data)` 向 Bus 发
  `rpc.<id>.changed`，`isOpenCodeEvent` 把 `rpc.*` 列为公开事件；
  `client.rpc(Def).events.on/subscribe` 就在这条共享 SSE 流上按 `rpc.<id>.<name>` 本地过滤
  （Effect 版还会按 event schema 解码 `data`）。
- 因为 live-only，典型用法是 **snapshot + subscribe**：先 `get` 拉状态再订阅 `changed`，
  收到 `server.connected`（重连）时重新 `get`；需要不丢事件的内部消费应走 durable 事件表/重放端点。
- **SSE 只是观察通道**：它把 Bus 上的 `session.execution.*` / `session.inbox.*` / 消息事件等
  扇出给在线客户端；后台任务的 inbox 投送与 wake 在 server 内部完成，没有订阅者时事件直接丢弃，
  执行照常推进（第 12 课 §12.6）。

### 9.6.3 WebSocket

只用于 PTY：

- `/api/pty/...`：临时终端；
- `/api/persistent-pty/...`：持久终端。

会话执行**不使用** WebSocket；模型传输可能使用 provider 级 WebSocket，
但那发生在 server 的 `SessionModelTransport` 内，对 client 不可见。

---

## 9.7 Location / Workspace / Project

| 概念 | 定义 | 用途 |
|---|---|---|
| **Project** | 一个仓库/工作区身份 | 数据归属、worktree、项目事件 |
| **Workspace** | 显式 workspace ID（当前多为空） | 预留给远程/集群放置 |
| **Location** | `{ directory, workspaceID? }` | 服务图、runner、工具、权限、FS 的放置单元 |

- 省略 `workspaceID` = 隐式本地放置；
- `LocationServiceMap` 以 Location 为 key 编译整套服务；
- Session 创建时固定 Location；`session.move` 会换 Location 并在新图里重入；
- 同一项目不同子目录 = 不同 Location = 不同配置/工具图。

---

## 9.8 扩展点：server 端还是 client 端

| 你想做 | 放哪 | 用什么 |
|---|---|---|
| 新工具 / 改工具 | server | `ctx.tool.transform` |
| 改模型请求 | server | `session.context` / `session.model.request` |
| 拦截工具执行 | server | `tool.execute.before/after` |
| 自定义 provider/auth | server | `ctx.provider.transform` / `ctx.integration.*` |
| 自定义方法/事件（RPC） | server | `ctx.rpc.register`（`POST /api/rpc/<id>/<method>` + `rpc.*` 事件走 `/api/event` SSE） |
| 订阅/持久化自身状态 | server | `ctx.event.subscribe` / `ctx.storage` |
| 会话将空闲时续跑 | server | `session.hook("experimental.idle")`（`/goal` 的 stop-hook 循环，第 06 课 §6.10.4） |
| 新命令、面板、slot | client | `@opencode/plugin/tui` |
| 改主题/keymap | client | `cli.json`（不建议插件写） |

一个经验法则：**只要涉及模型、工具、权限、会话状态，就在 server 插件里做**；
纯展示与交互放 TUI 插件。

---

## 9.9 小结

1. **server 拥有一切有状态执行**：DB、事件、会话编排、模型、工具、权限、PTY。
2. **client 只发请求、收事件、渲染**；不执行工具、不调用模型。
3. **tool-use 在 server**：`SessionStep → Tool.Snapshot.execute`；bash 是 server 子进程。
4. **默认共享 daemon**：service.json 发现 + 探活 + 版本策略；数据在全局 SQLite。
5. **一个 server 多目录**：Location 中间件 + 按目录服务图。
6. **协议只有 HTTP + SSE**；WebSocket 只给 PTY。
7. **插件 RPC 不新开传输**：方法走 `POST /api/rpc/<id>/<method>`，事件是 `/api/event`
   SSE 上的 `rpc.*` 帧，live-only；客户端一条共享 SSE 连接本地过滤类型。

