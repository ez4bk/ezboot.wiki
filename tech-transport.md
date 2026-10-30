# 传输层插件

HTTP 与 gRPC 都是普通插件，只是它们的 `Start` 会占住端口。这页讲它们各自的构造选项、生命周期行为和配置键。

## HTTP 插件（`http`）

### 构造

```go
hs, err := http.New(cfg,
	http.WithHealthy(),                 // 挂 /_healthy
	http.WithReadyChecker(state),       // 挂 /readyz，读 ezboot.State
	http.WithAdditionHandler(http.MethodAny, "/api/*any", gs), // 把 gRPC 网关挂进来
)
```

`http.New` 只做构造期的事：建 gin 引擎、装中间件、决定 pprof / metrics 挂哪、注册路由。它**不**绑定端口。

常用选项：

| 选项 | 作用 |
|---|---|
| `WithEngine(engine)` | 换掉默认创建的 gin 引擎 |
| `WithMiddleware(ms...)` | 追加自定义中间件 |
| `WithAdditionHandler(method, pattern, h)` | 挂一个 `http.Handler`（模板用它挂 gRPC 网关） |
| `WithAdditionGinHandler(method, pattern, fn)` | 挂一个 gin handler |
| `WithExcludeLogger(paths...)` | 这些路径不打访问日志 |
| `WithHealthy(endpoint...)` | 存活探针，默认 `/_healthy` |
| `WithReady(fn, endpoint...)` | 自定义就绪判断，默认路径 `/readyz` |
| `WithReadyChecker(rc)` | 传 `*ezboot.State`，内部转成 `WithReady` |

### 中间件

`NewEngine` 按固定顺序装四个：

```
otelgin → GinLogger → GinRecovery → sentrygin
```

tracing 默认排除 `/metrics` 与 `/debug`；访问日志默认排除 `/metrics` 与 `/debug/pprof/cmdline`。`/_healthy` 由 `WithHealthy` 追加到日志排除列表，`/readyz` 目前没有默认排除。

### 启动与退出

- `Start`：监听 `app.host:app.port`；如果 pprof 或 metrics 配了独立端口，再各起一个 listener；任一 listener 出错就整体失败。
- `Ready`：业务 listener 是否已绑定。仅此而已，不 ping 任何依赖。
- `Drain`：依次 `Shutdown` pprof、metrics、业务 listener，用的是 lifecycle 给的超时 ctx。
- `Close`：空操作，连接已经在 Drain 里关掉了。

### pprof

判定逻辑只有一句：`pprof_host`/`pprof_port` 与业务地址相同，或者两者都为空 → 注册到业务引擎（`/debug/pprof`）；否则在 `Start` 里单独监听。

> 这是 v0.5 的行为变化。之前 `ensurePprofHandlers()` 只在没人调用的 `Run()` 里，从未生效；现在默认就会在业务端口暴露 `/debug/pprof`。上线前确认 `pprof_host` / `pprof_port`。

### metrics

由 `app.middleware.monitor` 控制，默认关闭：

```yaml
app:
  middleware:
    monitor:
      _startup: true        # 不填 = 关闭
      listen: ""            # 空 = 挂在业务端口；非空 = 独立端口
      metric: "/metrics"    # 路径，默认 /metrics
```

抓取时才读 Prometheus 注册表，所以 handler 和注册动作之间没有依赖顺序。

## gRPC 插件（`grpc`）

### 构造

```go
gs, err := grpc.New(cfg,
	grpc.WithGRPCServerRegister(api.RegisterEchoServiceServer, echo),
	grpc.WithGatewayHandler(gh),   // 可选：HTTP/JSON 网关
)
```

`grpc.New` 创建 driver、把 service 注册函数存起来（`monitor._startup` 打开时还会注册 Prometheus 指标）；`net.Listen` 留到 `Start`。

### 启动与退出

- `Start`：监听 `app.middleware.grpc.server.default.addr`；调用注册函数把 service 挂上；如果有网关，`Setup(ctx)` 建好 handler；注册 reflection；然后 `Serve`。
- `Ready`：listener 已绑定，且网关（如果配了）已经就绪。
- `Drain`：`GracefulStop` 等在途 RPC 结束；超时则 `Stop` 强制断开，并返回 ctx 的错误。
- `Close`：空操作。

### 网关

`grpc.Server` 实现了 `http.Handler`，所以网关可以直接挂到 HTTP 路由上（模板挂在 `/api/*any`）。这样同一个端口既能接 REST，也能接 gRPC。

网关没就绪时，`ServeHTTP` 返回 503。配合 `/readyz`，正常情况下请求不会打到这里。

```yaml
app:
  middleware:
    grpc:
      server:
        default:
          _startup: true
          addr: ":11211"
```

## 两个插件的关系

- 关闭顺序：HTTP 先 `Drain`（在途请求可能还要调 gRPC），gRPC 后 `Drain`。因此 `NewPlugins` 里 `gs` 在 `hs` 前面。
- 端口：HTTP 用 `app.host`/`app.port`，gRPC 用 `app.middleware.grpc.server.default.addr`，两者互不影响。
- 探针：`/_healthy` 是进程级存活，永远只由 HTTP 回答；`/readyz` 读 `State`，也不经过 gRPC。

## 相关页面

- [配置与运维](tech-config-ops)：所有配置键与 K8s 探针建议
- [插件与生命周期](tech-plugin-lifecycle)：为什么 `Drain` 和 `Close` 要分开
- [ADR-0004](adr-0004-drain-close)：排空与释放的取舍
