# 插件与生命周期

这是整个框架的核心：一个组件只要实现五个方法，就能被同一套状态机启动、检查、排空和释放。本文描述契约与状态机本身；HTTP / gRPC / 基础设施这些具体插件见[传输层插件](tech-transport)与[基础设施插件](tech-infra-plugins)。

## 契约

```go
type Plugin interface {
	Name() string
	Start(ctx context.Context) error
	Ready(ctx context.Context) error
	Drain(ctx context.Context) error
	Close(ctx context.Context) error
}
```

五个方法对应四个阶段加一个标识：

| 方法 | 何时被调用 | 必须做到 |
|---|---|---|
| `Start` | 启动时，全部插件**并发** | 阻塞到插件停止；返回即代表已停止 |
| `Ready` | 启动期，每 100 ms 轮询一次 | 便宜、可重复、并发安全、无副作用 |
| `Drain` | 退出时，**逆序串行** | 停止接收新工作，等在途工作结束 |
| `Close` | Drain 之后，**逆序串行** | 释放资源（连接池、文件、客户端） |
| `Name` | 仅用于日志与错误信息 | 稳定、可读；**不作为查找键** |

### Start 必须阻塞

`Start` 的语义不是「初始化完成后返回」，而是「一直运行到收到停止信号」。lifecycle 依靠它是否返回来判断插件是否还活着：启动过程中任何 `Start` 提前返回，都会被当成故障。

```go
func (p *Consumer) Start(ctx context.Context) error {
	p.loop()          // 后台工作
	<-ctx.Done()      // 必须：把生命周期交给状态机
	return nil
}
```

覆盖 `Start` 却忘了 `<-ctx.Done()`，会立刻触发 `ezboot: plugin "consumer" stopped unexpectedly`。

### 构造函数不做 I/O

构造函数可以**创建对象**（`redis.NewClient`、`xorm.NewEngine`、`grpc.NewServer`），但不得拨号、不得 `net.Listen`、不得跑后台循环。原因有三：

- 构造发生在 wire 阶段，此时应用还没决定要启动；
- 失败只能用 `panic` 或返回 error 表达，没有回滚语义；
- 启动耗时与就绪判断应该由 `Start` 与 `Ready` 分别承担。

连接是否真的可用，由 `Ready` 证明。

### Ready 只在启动期调用

`Ready` 回答的是「这个实例现在能不能接流量」。它在启动阶段被反复轮询，之后**再也不被调用**——运行期的 `/readyz` 只读 `State`，不碰任何插件。

因此 `Ready` 里不要写重试循环，不要等长连接稳定，也不要有副作用。框架已经在外层做了重试（每 100 ms 一次，单次上限 2 秒）。

### Drain 与 Close 不可合并

两者拿到的都是 lifecycle **新建**的、带超时的 `context.Background()` 派生 ctx，不是 `Start` 时那个。所以不要用它判断进程是否要退出。

- `Drain`：停新活、等在途活（HTTP `Shutdown`、gRPC `GracefulStop`）。
- `Close`：放资源（关连接池、关客户端）。

## PluginBase

只需要实现一部分阶段时，嵌入 `PluginBase`：

```go
type Consumer struct {
	ezboot.PluginBase
}

func (c *Consumer) Name() string { return "consumer" }

func (c *Consumer) Start(ctx context.Context) error {
	c.loop()
	<-ctx.Done()
	return nil
}
```

`PluginBase` 的默认实现是：`Start` 阻塞在 ctx 上，`Ready` 恒为 nil，`Drain` / `Close` 空操作。注意它**没有**默认的 `Name`，这是唯一必须自己写的方法。

## State：就绪状态的唯一来源

```go
func (s *State) Ready() error {
	if s == nil || !s.started.Load() {
		return ErrNotStarted   // "ezboot: not started"
	}
	if s.draining.Load() {
		return ErrDraining     // "ezboot: draining"
	}
	return nil
}
```

`State` 只有两个原子 bool：`started` 与 `draining`。lifecycle 在全部插件 Ready 之后写 `started`，在开始退出时写 `draining`。HTTP 插件通过 `http.WithReadyChecker(state)` 把它接到 `/readyz`。

运行期不探测依赖是一个明确决定，理由见 [ADR-0003](adr-0003-readiness-state)：共享依赖故障时，若所有实例同时探活失败，局部降级会被放大成全局不可用。

## 状态机

```
Start（并发）
  → 轮询 Ready          全部通过，或 ready_timeout 耗尽
  → started            /readyz 开始返回 200
  → 等待退出信号         ctx.Done 或任一 Start 提前返回
  → draining           /readyz 立即返回 503
  → Drain（逆序串行）    停新活，等在途活
  → cancel Start ctx
  → Close（逆序串行）    释放资源
```

启动失败会回滚：取消仍在运行的插件，并按逆序关闭所有已启动的插件，然后返回聚合错误。

### 超时预算

| 阶段 | 单次超时 | 总预算 | 失败后果 |
|---|---|---|---|
| Start | 无（由 Ready 兜底） | — | 回滚并返回错误 |
| Ready | 每次调用 2 秒 | 每插件 `ready_timeout` | 回滚并返回错误 |
| Drain | 每插件 `drain_timeout` | 串行累加 | 记录错误，继续下一个 |
| Close | 每插件 `close_timeout` | 串行累加 | 记录错误，继续下一个 |

默认值：`ready_timeout=10s`、`drain_timeout=10s`、`close_timeout=5s`。等待所有 `Start` 返回的兜底时间也复用 `drain_timeout`，超时报 `ezboot: plugins did not stop within the drain timeout`。

```yaml
app:
  lifecycle:
    ready_timeout: 10s
    drain_timeout: 10s
    close_timeout: 5s
```

对应 `conf_type.Lifecycle`，由 `ezboot.WithLifecycleConfig(cfg)` 读取；零值回落默认。也可以直接用代码覆盖：`ezboot.WithPluginTimeouts(ready, drain, close)`。

### 顺序规则

- **启动并发，关闭逆序。** 启动耗时等于最慢的插件，而不是总和；关闭按注册顺序的逆序执行。
- **列表顺序 = 关闭顺序的依据。** 基础设施放前面（最后关闭），入口放后面（最先关闭）。
- **OTEL 放最前。** 它必须在其他插件都停下之后才 `Shutdown`，才能冲刷剩余 span。
- **需要局部顺序时，插件互相持有引用自行等待**，不引入全局依赖图。

## 接入一个应用

```go
func main() {
	app, err := InitApp()   // wire 生成
	if err != nil {
		panic(err)
	}

	ctx, cancel := signal.WithExit(context.Background())
	defer cancel()

	if err := app.Start(ctx); err != nil {
		panic(err)
	}
}
```

`app.Start(ctx)` 会一直阻塞到 Drain 与 Close 都完成。`Application` 的构造选项：

| 选项 | 作用 |
|---|---|
| `WithAppName(name)` | 应用名，用于日志 |
| `WithPlugins(...)` | 注册插件；顺序决定关闭逆序 |
| `WithState(state)` | 注入就绪状态对象 |
| `WithLifecycleConfig(cfg)` | 从配置读取三阶段预算 |
| `WithPluginTimeouts(r, d, c)` | 代码里直接指定预算 |
| `WithStartPreHook(fn)` | 插件启动前执行（迁移等） |
| `WithCmdline(cmds...)` | 追加 cobra 子命令 |

`WithStartPreHook` 在插件启动前串行执行；框架自己的自动迁移（`boot.Migrate()`）也在这个位置。

## 常见错误

| 症状 | 原因 |
|---|---|
| `plugin "x" stopped unexpectedly` | `Start` 没有阻塞，或逻辑上提前 return |
| 启动卡住到 `ready_timeout` 然后整体失败 | 某插件 `Ready` 一直返回 error（看错误里带的具体插件名） |
| 退出时日志顺序反了 | 插件在 `[]Plugin` 里的顺序与文档约定相反 |
| `Drain` 里判断 ctx 是否取消来决定要不要收尾 | Drain 拿到的是新建的 ctx，永远不是「取消」状态 |
| 构造函数里连库、绑端口 | 启动失败无法回滚，且拖慢 wire 阶段 |

## 相关页面

- [装配](tech-assembly)：这些插件怎么被 wire 组织起来
- [框架总览](tech-overview)：放进一个进程后整体的运转顺序
- [ADR-0001](adr-0001-plugin-lifecycle) / [ADR-0004](adr-0004-drain-close)：这套契约背后的取舍
