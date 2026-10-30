# 时间线

仓库从 2026-10-09 的第一个提交到现在，一共 70 个提交、三段明显的分界。这页按时间讲"什么时候变了什么、为什么变"，具体的取舍理由见对应 ADR。

## 一张表

| 时间 | 版本 | 发生了什么 |
|---|---|---|
| 10-09 | — | 仓库初始化 |
| 10-10 | v0.2.5 | MySQL `POINT` 类型支持；protobuf 生成镜像修好 |
| 10-12 | v0.2.6 | 换掉迁移实现；升级到 casbin v3 |
| 10-13 | — | `ezboot new` 支持 `--with-db`，并会提示要不要数据库 |
| 10-19 | v0.3.0 | token 分页；`ezboot new` 增加数据库选择；镜像里从 main 装 protoc 插件 |
| 10-20 | v0.4.0 | 自定义 token 的分页（破坏性变更）；reflect 模块修 xorm tag |
| 10-23 | — | **中间件从框架里拆出来**：`infra` 包成形、就绪检查落地、gRPC 客户端池 |
| 10-28 | v0.5.0 | **插件化一天**：契约、状态机、infra/HTTP/gRPC/OTEL 全部变插件，删掉旧启动路径 |
| 10-29 | v0.5.1 | infra 收口：ProviderSet 与资源同文件、数据库统一 xorm、单方言约束 |
| 10-30 | — | README 重写；设计文档迁入 wiki（就是这里） |

## 阶段一：先把架子搭起来（10-09 → 10-20）

这一段的主题是"能跑、能生成、能发版"，架构上还没有大动作。

- **10-09** 初始提交，`ezboot` 命令、模板、protobuf 生成链路同时进来。
- **10-10 → 10-12** 修的是地基：MySQL 特殊类型、迁移实现整体替换、casbin 升到 v3。
- **10-13 → 10-20** 开始加开发者体验：`ezboot new --with-db`、token 分页、reflect 模块独立发版。

到 v0.4.0 为止，框架的问题还没有暴露：一切都能跑，只是启动流程写死在 `boot.Default()` 里，中间件藏在 `middleware` 包内部。

## 阶段二：把中间件拆出来（10-23）

一天之内做了五件事，方向一致——**让资源离开框架内部**：

| 提交 | 做了什么 |
|---|---|
| `6607285` | 把基础设施资源从 `middleware` 里抽成独立包 |
| `d938032` | 给 infra 加上就绪检查 |
| `730d05b` | gRPC 客户端连接池，可复用、可刷新 |
| `31c2340` | 删掉废弃的 gRPC 客户端访问器 |
| `d212f6d` | DES 换 AES-GCM，随机 ID 用安全随机源 |

这一步是后面插件化的前提：资源已经不在 `middleware` 里了，才有可能给它们各自加上生命周期。

## 阶段三：插件化一天（10-28）

v0.5.0 的核心改动全部发生在这一天，顺序很讲究：

```
92e61b2  契约与状态机（plugin.go / state.go / lifecycle.go）
53ce764  把配置加载从 bootstrap 里拆出来
f5fb874  infra 六个资源变成插件
f76791a  HTTP 与 gRPC 变成插件
10ba4c7  OTEL 与 gRPC 客户端池变成插件，删掉旧 bootstrap
dfe075b  metrics 并进 HTTP / gRPC 插件
0847b2a  pprof / metrics 的 listener 改成显式字段
8c331fb  生命周期超时进配置
436655f  ProviderSet 只留不用定制的插件
315ab45  State 与默认插件并进 ProviderSet
20bb249  去掉 `--with-db`（生成方式变了）
```

为什么是这个顺序：

1. 先有契约和状态机，后面的组件才有统一的目标形态。
2. 配置加载必须先拆——否则每个插件构造时都还会顺手触发一遍全量初始化。
3. infra 先于 HTTP/gRPC：入口插件依赖 infra，反过来会形成循环。

这一天结束时，`boot.Default()`、`Server`、`Run` 全部删除，`boot.go` 从 469 行降到 225 行。

## 阶段四：收口（10-29 → 10-30）

v0.5.1 没有再动模型，全是把 v0.5.0 的毛边修平：

- `7e8bf8b` 插件与资源同文件，`ProviderSet` 就地暴露
- `5e945b8` 插件类型就是资源容器，去掉中间层
- `d90db28` 数据库插件改名，按方言拆 provider
- `2ddc0a8` PostgreSQL 也走 xorm，并强制单方言
- `dff2a66` / `0724d10` reflect 生成的 DAO 支持 `with` 默认句柄
- 10-30 文档补齐：README 重写，设计文档迁进 wiki

## 看这段历史时的几个提醒

- **v0.5.0 是一次真正的破坏性变更。** `WithHttpServer` / `WithGrpcServer` 被标记废弃，`Healthy`、`ProvideRedis`、`boot.Default` 全部删除。升级时按 [ADR-0001](adr-0001-plugin-lifecycle) 的迁移顺序看。
- **工具模块单独发版。** `cmd/ezboot`、`tools/reflect`、`cmd/protoc-gen-*` 各有各的 tag，主模块版本号不代表工具也是这个版本。
- **10-23 那批提交不属于 v0.5.0。** 它们没有发版，是 v0.5.0 的准备工作；在 tag 之间看提交时容易误判。

## 相关页面

- [决策索引](evolution-adr-index)：五篇 ADR 的状态与影响面
- [ADR-0001](adr-0001-plugin-lifecycle)：为什么必须把启动流程交出去
- [ADR-0005](adr-0005-infra-plugins)：为什么中间件最终按资源拆
