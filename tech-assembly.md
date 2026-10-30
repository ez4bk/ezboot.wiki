# 装配

ezboot 假定你用 [wire](https://github.com/google/wire) 做依赖注入，并把这个假定写进了设计里：注入关系在编译期确定，插件清单就是一个函数参数列表。

## 为什么是 wire

- **缺依赖就编译不过。** 忘写一个 provider，是构建错误，不是上线后某个 nil panic。
- **构造顺序自动正确。** 谁被依赖，谁就先构造。OTEL 必须先于 gRPC server（拦截器在 driver 构造时读取），把 OTEL 写成 `grpc.New` 的参数，顺序就被类型系统保证了。
- **没有隐式注册。** 插件运行是因为你在列表里写了它，不是某个 `init()` 或 blank import 顺手做了事。

替代方案（手写构造函数、运行期 DI 容器、`init()` 自动注册）为什么被否，见 [ADR-0002](adr-0002-wire-assembly)。

## 框架的 ProviderSet

```go
var ProviderSet = wire.NewSet(
	ProvideConfig,             // 读配置 + 初始化 telemetry
	ProvideLogger,
	NewState,
	tracing.NewOTEL,
	grpcclient.NewGRPCClient,
)
```

只放"每个服务都要、且没人会定制"的东西。刻意**不放**：

| 不放 | 原因 |
|---|---|
| `http.New` / `grpc.New` | 需要路由、service 注册、网关等应用特有参数 |
| `infra.*` 六个插件 | 只用 HTTP 的服务不该因为引了框架就打开 Redis |
| pprof / metrics | 不是插件，并进 HTTP / gRPC 插件内部 |

还有一个硬约束：wire 不支持同类型多绑定。如果 `grpc.New` 进了公共集合，应用自己的 `grpc.New` 就会和它撞车（`wire: multiple bindings`）。

## `[]ezboot.Plugin` 必须由一个函数收口

wire 没法直接构造 `[]Plugin`，所以要有一个显式函数，它的参数顺序**就是关闭顺序**：

```go
// internal/server/plugins.go（模板项目）
func NewPlugins(
	otel *tracing.OTEL,
	db *infra.Databases,
	redis *infra.Redis,
	gc *grpcclient.GRPCClient,
	ex *example.Plugin,
	gs *grpc.Server,
	hs *http.Server,
) []ezboot.Plugin {
	return []ezboot.Plugin{otel, db, redis, gc, ex, gs, hs}
}
```

规则：**基础设施在前，入口在后**。关闭时按逆序执行，所以 HTTP 最先停、OTEL 最后 flush。

模板里还有一个业务方自己写的插件 `example.Plugin`，排在入口之前、基础设施之后，正好演示了"中间层"该放哪。

## 一个应用的 wire.go

```go
//go:build wireinject

func InitApp() (*ezboot.Application, error) {
	panic(wire.Build(
		NewApp,
		cli.ProviderSet,
		ezboot.ProviderSet,
		example.ProviderSet,
		infra.DatabasesProviderSet,
		infra.RedisProviderSet,
		config.ProviderSet,
		server.ProviderSet,
		service.ProviderSet,
		world.ProviderSet,
		dao.ProviderSet,
	))
}
```

读法：

- `ezboot.ProviderSet` 提供配置、日志、`State`、OTEL、gRPC 客户端池。
- `infra.*ProviderSet` 各自提供"插件对象 + 一个原生默认句柄"。所以业务代码可以直接依赖 `*xorm.Engine`、`*redis.Client`。
- `server.ProviderSet` 里是 `http.New` / `grpc.New` / `NewPlugins` 这些需要应用参数的东西。
- 文件带 `//go:build wireinject`，正常构建时被排除；生成出来的 `wire_gen.go` 才是真正参与编译的实现。

## 加一个插件要改什么

1. 实现五个方法（大多数情况嵌入 `ezboot.PluginBase`，只写 `Name` 和 `Start`）。
2. 在 `NewPlugins` 的参数列表和返回值里加上它——位置决定关闭顺序。
3. 重新生成：`wire ./...`，模板项目封装成 `make wire`（跑在固定 Docker 镜像里，避免本地 wire 版本漂移）。

改签名这一步是故意的：它让"这个服务到底启动了哪些组件"永远能在一个函数的 diff 里看到。

## 生成与提交

- `wire_gen.go` 是提交进仓库的。CI 不需要装 wire，构建也不依赖它。
- 生成命令在模板的 `Makefile` 里：`RT_GOOGLE_WIRE_IMAGE` 指向固定镜像，`make wire` 把仓库拷进容器、执行 `wire ./...`、再把 `cmd/` 拷回来。
- 忘了重新生成时，编译通常还能过（旧的 `wire_gen.go` 仍然有效），但新插件不会出现在列表里——这类问题只能靠 review 或启动后看插件是否真的在跑。

## 常见坑

| 现象 | 原因 |
|---|---|
| `wire: multiple bindings` | 同一个类型被两个 provider 提供，常见于把 `grpc.New` 塞进公共 `ProviderSet` |
| `wire: no provider found` | 加了新类型但没加 provider，或 `ProviderSet` 没进 `wire.Build` |
| 编译过了但插件没生效 | 改了 `wire.go` 没重新生成 `wire_gen.go` |
| 关闭时先关了数据库 | `NewPlugins` 里把 `db` 放到了 `http` 后面 |

## 相关页面

- [插件与生命周期](tech-plugin-lifecycle)：五个方法各自的约束
- [基础设施插件](tech-infra-plugins)：`ProviderSet` 与 default provider 的对应关系
- [ADR-0002](adr-0002-wire-assembly)：为什么只用 wire、不做运行期容器
