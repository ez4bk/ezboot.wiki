---
title: "ADR-0005: 基础设施按资源拆插件，数据库统一走 xorm"
status: "Accepted"
date: "2026-10-29"
authors: "ez4bk"
tags: ["architecture", "infra", "database", "plugin"]
supersedes: ""
superseded_by: ""
---

# ADR-0005: 基础设施按资源拆插件，数据库统一走 xorm

## 状态

**Accepted**（v0.5.1 收尾）

## 背景

v0.5.0 之前，中间件资源集中在一个叫 `infra.Set` 的对象里，由 `boot.Default()` 在构造期一次性打开：数据库、Redis、Kafka 全在里面。带来的问题：

- **一个连不上，全都起不来。** 没有分资源的回滚，Redis 挂了会连累整个进程启动失败。
- **没有各自的就绪判断。** 只能整体"就绪"或"没就绪"。
- **`with` 的默认句柄语义含糊。** 三种数据库方言（MySQL / SQLite / PostgreSQL）各自用不同驱动、不同类型，`with.SetDefault` 到底该注册哪个类型，取决于配置，调用方无从判断。

10-23 先把资源从 `middleware` 包里抽出来（`6607285`），但此时还只是一个资源袋。v0.5.0 把它拆成插件，v0.5.1 又收敛了方言问题。

## 决定

**一个插件只管一类资源；插件类型就是资源容器；每个 ProviderSet 带一个原生类型的 default provider；数据库统一走 xorm，且同一时刻只允许一种方言。**

- `Databases`、`Redis`、`Kafka`、`RabbitMQ`、`Elasticsearch`、`Etcd` 各自实现五方法，各自有 `Ready` 语义。
- ProviderSet 与插件同文件，例如 `RedisProviderSet = wire.NewSet(NewRedis, ProvideDefaultRedis)`，业务代码直接依赖 `*redis.Client`。
- 数据库三种方言统一 `*xorm.Engine`，所以只需要一个 `ProvideDefaultEngine`；`NewDatabases` 校验"恰好一种方言"，零种或多种直接报错。
- 同一方言可以有多个命名实例（主库、报表库），用 `d.Engine("report")` 取。

## 影响

### 好处

- **POS-001**：失败范围变小。Redis 连不上只影响 Redis 插件，启动回滚也只回滚它自己。
- **POS-002**：每个资源有自己的 `Ready`，启动期能精确定位是哪个依赖没起来。
- **POS-003**：业务代码拿到的是原生类型（`*xorm.Engine`、`*redis.Client`），不需要再学一层框架封装。
- **POS-004**：配置错误变显式。"零种方言"和"多种方言"都在启动时报错，而不是运行期某个 DAO 拿到 nil。
- **POS-005**：只用 HTTP 的服务可以不引入任何 infra 插件，框架不会替你打开 Redis。

### 代价

- **NEG-001**：插件数量变多，`NewPlugins` 签名变长，装配顺序要人工维护。
- **NEG-002**：同一时刻只能一种方言，想在一个进程里同时连 MySQL 和 PostgreSQL 做不到。这是刻意的简化。
- **NEG-003**：`with` 的默认句柄只在 `Start` 之后可用；构造期调 `with` 会拿到 `ErrDatabaseUnavailable`。
- **NEG-004**：配置键不统一——Kafka 与 Etcd 用 `startup`，其余用 `_startup`，容易写错。

## 备选方案

### 保留单个 `Infra` 插件

- **ALT-001**：**Description**：所有资源仍放在一个插件里，只给它补上生命周期方法。
- **ALT-002**：**Rejection Reason**：又回到"构造时全连一遍"；一个依赖失败会拖垮整个启动，且没有分资源的就绪判断。

### 每个配置实例一个插件

- **ALT-003**：**Description**：`MySQL("default")`、`MySQL("legacy")` 各算一个插件。
- **ALT-004**：**Rejection Reason**：wire 需要"同类型不同名"的依赖，没有这种机制；而"开哪些实例"已经由配置里的 `_startup` 决定了。

### 每种方言暴露各自的默认类型

- **ALT-005**：**Description**：MySQL 给 `*xorm.Engine`，PostgreSQL 给 `*pgxpool.Pool`，SQLite 给别的类型。
- **ALT-006**：**Rejection Reason**：业务代码要按方言写不同签名，DAO 无法复用；`with.SetDefault` 也无法统一。统一走 xorm 后，三种方言都是 `*xorm.Engine`，代价是失去一部分驱动特有能力的直接访问。

## 落地细节

- **IMP-001**：插件在 `Start` 里把默认实例注册到 `with`，供拿不到注入的代码使用；`Ready` 负责验证连接真的可用。
- **IMP-002**：`detectDialect` 统计启用中的方言，零种报「databases plugin is enabled but no database is configured」，多种报「only one database dialect may be configured」。
- **IMP-003**：连接池参数（`max_idle_connection`、`max_open_connection`、`max_idle_time`）由 `applyPool` 统一设置。
- **IMP-004**：Kafka 的 broker 句柄类型从 `Kafka` 改名为 `KafkaBrokers`，`Kafka` 这个名字留给插件本身。

## 参考

- [基础设施插件](tech-infra-plugins)
- [装配](tech-assembly)
- 提交：`6607285`（资源抽离）、`7e8bf8b`（ProviderSet 同文件）、`d90db28`（按方言拆 provider）、`2ddc0a8`（统一 xorm、单方言）
