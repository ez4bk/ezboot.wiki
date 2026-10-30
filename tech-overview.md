# 框架总览

这个页面回答三个问题：一个 ezboot 进程里都有什么、它从启动到退出经历了什么、还有哪些页面值得接着看。

## 进程里有什么

一个业务进程由四类东西组成：

| 东西 | 谁提供 | 说明 |
|---|---|---|
| 配置与日志 | `ProvideConfig` / `ProvideLogger` | 读 `<mode>.yml`、初始化 tracing，然后交给 wire |
| 插件 | `NewPlugins`（应用自己写） | HTTP、gRPC、MySQL、Redis、OTEL……每个都实现五个方法 |
| 就绪状态 | `NewState`（框架默认提供） | 两个原子布尔，`/readyz` 只读它 |
| 应用对象 | `ezboot.NewApp` | 把插件列表和超时预算装进去，`Start(ctx)` 跑完整个生命周期 |

框架本身不决定"要启动哪些插件"。这件事由应用在 wire 里写死，见[装配](tech-assembly)。

## 从启动到退出

```
进程启动
  │  ProvideConfig：加载配置 + 初始化 OTEL（幂等）
  │  wire：构造所有依赖，包括你的路由、service、DAO
  ▼
app.Start(ctx)
  │  跑前置钩子（WithStartPreHook）
  │  执行数据库自动迁移（app.db_migration.auto_migrate 为真时）
  │  lifecycle：
  │    并发 Start 所有插件 → 每 100ms 轮询 Ready
  │    全部就绪 → state.started = true，/readyz 返回 200
  ▼
运行中（HTTP / gRPC 处理请求）
  │  收到 SIGINT / SIGTERM（由调用方 signal.WithExit 提供）
  │  state.draining = true，/readyz 立刻返回 503
  │  逆序 Drain：HTTP 先停新请求 → gRPC 优雅停
  │  取消 Start 的 ctx
  │  逆序 Close：关数据库、Redis、消息队列 → 最后 flush OTEL
  ▼
app.Start 返回
```

几个容易混淆的点：

- **`Start` 是阻塞的**，不是"初始化完就返回"。插件在 `Start` 里跑起来，然后等 ctx 结束。
- **启动是并发的，关闭是串行的**。前者让启动时间等于最慢的那个插件，后者保证顺序可控。
- **`/readyz` 不看依赖**。它只回答"这个实例该不该接流量"，依赖故障交给超时、重试和熔断。
- **信号不属于框架**。`app.Start(ctx)` 用的是调用方传进来的 ctx，框架不抢 `os.Signal`。

## 一次请求经过什么

以模板项目为例：

```
HTTP :8899
  → gin 中间件：otelgin → GinLogger → GinRecovery → sentrygin
  → 你的 handler / gRPC 网关
  → service → DAO（*xorm.Engine、*redis.Client，直接是原生类型）
  → 需要调下游时：grpc/client 的连接池
```

gRPC 走同一套 service，只是入口换成 gRPC server 或 gateway。两条路径共享中间件、tracing 和就绪状态。

## 和"自己用 gin + wire 拼"的差别

自己拼也能跑，区别在于这些事有没有人替你定死：

| 事情 | 自己拼 | ezboot |
|---|---|---|
| 启动顺序 | 手写 `main` 里一串调用，失败了自己回滚 | 并发启动 + 就绪轮询 + 自动回滚 |
| 优雅退出 | 记得写 `Shutdown`，容易漏关数据库 | 逆序 Drain + 逆序 Close，阶段与超时固定 |
| 就绪判定 | 每个服务自己拍脑袋 | `State` 一处写入，`/readyz` 一处读取 |
| 加组件 | 改 `main` | 改 `NewPlugins` 签名 + 重新生成 |

代价是你必须接受插件的五方法契约。不接受的话，这个框架的价值就不大了。

## 代码地图

| 路径 | 内容 |
|---|---|
| `app.go` | `Application`、`NewApp`、各种 `With*` 选项 |
| `plugin.go` | `Plugin` 接口、`PluginBase` |
| `state.go` | `State`、`ErrNotStarted`、`ErrDraining` |
| `lifecycle.go` | 状态机（未导出） |
| `http/` | HTTP 插件与 gin 引擎构造 |
| `grpc/` | gRPC 插件、网关、websocket |
| `infra/` | 六个基础设施插件与各自的 `ProviderSet` |
| `tracing/` | OTEL 插件 |
| `grpc/client/` | gRPC 客户端连接池插件 |
| `wire.go` | 框架自己的 `ProviderSet` |

## 接下来

- 想知道每个方法的约束：[插件与生命周期](tech-plugin-lifecycle)
- 想知道插件怎么被组织起来：[装配](tech-assembly)
- 想知道为什么是这套设计：[时间线](evolution-timeline) 与 [ADR 索引](evolution-adr-index)
