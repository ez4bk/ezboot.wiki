---
title: "ADR-0002: 用 wire 装配，且只把通用依赖放进默认集合"
status: "Accepted"
date: "2026-10-28"
authors: "ez4bk"
tags: ["architecture", "wire", "dependency-injection"]
supersedes: ""
superseded_by: ""
---

# ADR-0002: 用 wire 装配，且只把通用依赖放进默认集合

## 状态

**Accepted**（v0.5.0 起）

## 背景

依赖注入这件事，框架早就选了 wire，但边界一直含糊：哪些东西该进公共 `ProviderSet`、哪些必须由应用自己构造，没有明确规则。

含糊的代价在 v0.5.0 前夜集中出现：`State`、OTEL、gRPC 客户端池这些"每个应用都要"的东西散落在各处，而 `http.New`、`grpc.New` 又想顺手把基础设施也初始化了。结果是同一份装配逻辑在不同项目里长得不一样，官方模板和用户项目走的不是同一条路。

另外还有一个硬限制：wire 不支持同一个类型有多个绑定。公共集合里只要放了 `grpc.New`，应用自己再提供 `grpc.New` 就会撞车。

## 决定

**只用 wire，不引入运行期容器；公共集合只放"每个服务都要、且没人会定制"的依赖。**

```go
// 框架的 ProviderSet
var ProviderSet = wire.NewSet(
	ProvideConfig,
	ProvideLogger,
	NewState,
	tracing.NewOTEL,
	grpcclient.NewGRPCClient,
)
```

配套三条规则：

- `http`、`grpc` 与六个 infra 插件**不进**公共集合。它们需要路由、service 注册、网关等应用特有参数；需要的服务自己把 `infra.DatabasesProviderSet` 之类放进去。
- `[]ezboot.Plugin` 必须由一个显式函数（`NewPlugins`）收口。wire 不会替你拼切片，这个函数顺便成了"关闭顺序"的唯一来源。
- 没有 `init()` 自动注册。插件跑起来，唯一原因是它在列表里。

## 影响

### 好处

- **POS-001**：缺 provider 是编译错误。不会出现"线上某个字段是 nil，翻半天代码才发现构造函数没传"。
- **POS-002**：构造顺序由类型依赖决定。OTEL 必须先于 gRPC server 构造（拦截器在 driver 构造时读取），把它写成参数就自动保证了，不需要额外的初始化约定。
- **POS-003**：`NewPlugins` 的签名变化会出现在 diff 里。加一个组件就是要改签名、重新生成，review 时一眼能看到"这个服务多起了什么"。
- **POS-004**：官方模板和用户项目用同一套 `wire.Build` 写法，没有第二条路。

### 代价

- **NEG-001**：改签名 + 重新生成，比 `container.Register("x", ...)` 麻烦。这是刻意保留的摩擦。
- **NEG-002**：忘了重新生成 `wire_gen.go` 时，编译仍能过，但新插件不会生效，问题要到运行期才暴露。
- **NEG-003**：条件化装配（"测试环境不要 Redis"）只能靠配置开关（`_startup`），不能靠 wire 分支。
- **NEG-004**：wire 的报错信息对不熟的人不友好，尤其是同类型多绑定和循环依赖。

## 备选方案

### 手写构造函数

- **ALT-001**：**Description**：不要 wire，`main` 里一个个 `New`，手动传参。
- **ALT-002**：**Rejection Reason**：几十个依赖之后，`main` 会变成一堵墙；增删参数靠人肉同步，且无法在编译期发现漏传（只能等 nil panic）。

### 运行期 DI 容器（fx / dig 这类）

- **ALT-003**：**Description**：用反射在运行期解析依赖，需要什么就注入什么。
- **ALT-004**：**Rejection Reason**：依赖关系从编译期挪到运行期，拼错只能 panic；且容器本身会成为新的全局状态，和"应用自己掌控启动"的方向相反。

### 把所有插件都塞进公共 `ProviderSet`

- **ALT-005**：**Description**：公共集合里直接放 `http.New`、`grpc.New` 和六个 infra 插件，应用什么都不用管。
- **ALT-006**：**Rejection Reason**：wire 不支持同类型多绑定，应用一旦要定制（比如加网关参数）就会撞车；而且只用 HTTP 的服务会被迫打开 Redis。

### 用 `init()` 自动注册插件

- **ALT-007**：**Description**：插件在自己的包里 `init()` 时注册到一个全局表，框架启动时遍历。
- **ALT-008**：**Rejection Reason**：启动内容变成隐式的，读代码看不出来；还会把顺序、开关、测试隔离全部变成玄学。

## 落地细节

- **IMP-001**：模板项目的 `wire.Build` 里，`ezboot.ProviderSet` 与 `infra.*ProviderSet` 并列，业务包的 `ProviderSet` 放后面。
- **IMP-002**：`wire_gen.go` 提交进仓库，CI 不需要装 wire。
- **IMP-003**：生成在固定 Docker 镜像里跑（模板 `make wire`），避免本地 wire 版本不同导致生成结果不一致。
- **IMP-004**：`ProviderSet` 只做"暴露"，不做"初始化"——真正的连接动作仍在插件 `Start` 里。

## 参考

- [装配](tech-assembly)
- [ADR-0001：把启动流程交还给调用方](adr-0001-plugin-lifecycle)
- 提交：`436655f`（公共集合只留不定制的插件）、`315ab45`（State 与默认插件并入）
