# ezboot wiki

ezboot 是一个面向分布式服务的 Go 框架。进程里的一切——HTTP、gRPC、数据库、Redis、Kafka、OpenTelemetry——都是实现同一套五方法生命周期的**插件**；框架用一个小状态机负责启动、就绪、排空与释放。

当前版本 **v0.5.1** ｜ 代码仓库 [ez4bk/ezboot](https://github.com/ez4bk/ezboot) ｜ 入门教程见 [README](https://github.com/ez4bk/ezboot#readme)

## 两条主线

| | 讲什么 | 适合什么时候读 |
|---|---|---|
| **技术细节** | 框架现在是怎么运作的：契约、状态机、装配、各插件的能力与配置 | 写业务代码、加插件、排查启动或退出问题 |
| **架构变迁** | 为什么长成现在这样：时间线、被采纳与被否掉的决策 | 想改设计、做 code review、或怀疑某个决定时 |

## 技术细节

1. [框架总览](tech-overview) —— 一个进程里有什么，一次启动到停止发生了什么
2. [插件与生命周期](tech-plugin-lifecycle) —— 五方法契约、`State`、状态机、超时与顺序
3. [装配](tech-assembly) —— wire 是怎么被假设的，`ProviderSet` 的边界在哪
4. [传输层插件](tech-transport) —— HTTP 与 gRPC：中间件、网关、pprof、metrics、优雅停止
5. [基础设施插件](tech-infra-plugins) —— 六个插件、default provider、单方言约束
6. [配置与运维](tech-config-ops) —— 配置文件体系、`app.*` 键、生命周期预算、K8s 探针
7. [工具链](tech-toolchain) —— `ezboot` CLI、protoc 插件、buf、dbgen、`tools/reflect`

## 架构变迁

1. [时间线](evolution-timeline) —— 从 v0.2.5 到 v0.5.1，70 个提交里的四个阶段
2. [决策索引](evolution-adr-index) —— 五篇 ADR 的状态、日期与影响面
3. [ADR-0001 把启动流程交还给调用方](adr-0001-plugin-lifecycle)
4. [ADR-0002 用 wire 装配](adr-0002-wire-assembly)
5. [ADR-0003 就绪只看进程状态](adr-0003-readiness-state)
6. [ADR-0004 排空和关闭不是一回事](adr-0004-drain-close)
7. [ADR-0005 基础设施拆成单个插件](adr-0005-infra-plugins)

## 阅读约定

- 技术页按 **reference / explanation** 写：描述机制与契约，不写入门步骤。想跑起来请回 [README](https://github.com/ez4bk/ezboot#readme)。
- 代码块里的类型与方法签名与仓库 `main` 分支一致；版本升级后若发现不符，直接改页面。
- 页面用英文 slug 作文件名、中文作内容，链接一律用相对路径，便于在 GitHub 与本地编辑器里都能点开。

## English

This wiki is written in Chinese. For an English overview of the framework — plugin contract, lifecycle, wire assembly and plugin inventory — read the [English README](https://github.com/ez4bk/ezboot/blob/main/README.md).
