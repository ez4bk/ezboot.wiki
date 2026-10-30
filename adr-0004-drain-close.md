---
title: "ADR-0004: 排空和关闭拆成两个阶段"
status: "Accepted"
date: "2026-10-28"
authors: "ez4bk"
tags: ["architecture", "lifecycle", "shutdown"]
supersedes: ""
superseded_by: ""
---

# ADR-0004: 排空和关闭拆成两个阶段

## 状态

**Accepted**

## 背景

进程退出时要干两件不同的事：

1. **停止接新活，等在途活干完。** HTTP 要 `Shutdown`，gRPC 要 `GracefulStop`。这时候数据库连接还得留着——在途请求正在用它。
2. **释放资源。** 关连接池、关客户端、flush tracing。这时候不能再有人在用它们。

v0.5 之前，真实启动路径（`Application.serve`）只有第 1 步的一半：并发起了 HTTP 和 gRPC，退出时什么都不做。另一套没人调用的 `Server.Run()` 里倒是有 `OnShutdown`，会关 gRPC client 和 infra——但它从没被执行过。

如果只保留一个"关闭"动作，插件作者会面临一个二选一：要么关早了（在途请求拿到已关闭的连接），要么关晚了（连接泄漏）。这两件事的时机本来就不一样。

## 决定

**拆成 `Drain` 和 `Close` 两个阶段，各自独立超时，都按注册逆序串行执行。**

顺序：

```
draining 置位（/readyz → 503）
  → 逆序 Drain：停新活、等在途活
  → 取消 Start 的 ctx
  → 逆序 Close：释放资源
```

规则：

- 每个插件拿到的 ctx 都是 **lifecycle 新建的** `context.Background()` 派生，不是 `Start` 的那个。所以不能靠它判断"进程是不是要退出"。
- 每个阶段有独立的预算：`drain_timeout`、`close_timeout`，都按插件计。
- 两个阶段都串行，任何一个插件失败只记录错误，继续下一个。
- 顺序是注册顺序的逆序：HTTP 先排空（它的在途请求还要发给 gRPC），gRPC 后停；基础设施在最后释放。

## 影响

### 好处

- **POS-001**：在途请求能正常跑完。数据库在 HTTP 排空之后才关，不会出现"请求还在跑、连接已经关了"。
- **POS-002**：超时是分开的。排空慢（等待长请求）和释放慢（连接池关闭）不会互相挤占预算。
- **POS-003**：插件作者能明确回答两个问题：我的"停新活"是什么、我的"释放"是什么。写不出来通常意味着这个组件本来就没有生命周期。
- **POS-004**：`Drain` 的超时可以独立于 `Close` 调整，运维可以直接在配置里改。

### 代价

- **NEG-001**：退出变慢，最坏情况是 Σdrain + Σclose。必须同步调大 K8s 的 `terminationGracePeriodSeconds`，否则排空做到一半被 SIGKILL。
- **NEG-002**：每个插件要实现两个方法，即使其中一个只是空操作。
- **NEG-003**：顺序靠 `[]Plugin` 的书写顺序，写反了会先关基础设施，编译器不会提醒。
- **NEG-004**：`Drain` 拿到的新 ctx 容易被误用来判断退出信号，导致逻辑诡异。

## 备选方案

### 只保留一个 `Close`，在里面对付

- **ALT-001**：**Description**：插件只实现 `Close`，自己决定先排空再释放。
- **ALT-002**：**Rejection Reason**：把顺序责任推给每个插件，写错一次就是线上事故；而且没法给"等待"和"释放"设不同的超时。

### 直接取消 `Start` 的 ctx，让插件自己收尾

- **ALT-003**：**Description**：退出时 cancel 掉 `Start` 的 ctx，插件在 `Start` 返回前自己完成排空。
- **ALT-004**：**Rejection Reason**：`Start` 的 ctx 一取消，所有插件同时收到信号，顺序失控；HTTP 可能在 gRPC 还在处理请求时就把连接关了。

### 不等待，进程退出时由内核清理

- **ALT-005**：**Description**：收到信号直接 `os.Exit`，让操作系统回收连接。
- **ALT-006**：**Rejection Reason**：在途请求被硬切，用户看到 502；滚动发布时每次都会有错误，不可接受。

### 由框架接管进程信号

- **ALT-007**：**Description**：框架自己 `signal.Notify`，调用方什么都不用管。
- **ALT-008**：**Rejection Reason**：可嵌入的库不应该独占进程级信号；测试时也没法优雅地跑完整生命周期。信号由调用方的 `signal.WithExit` 提供。

## 落地细节

- **IMP-001**：`Drain` / `Close` 每个插件单独派生带超时的 ctx，互不影响。
- **IMP-002**：`HTTP.Drain` 依次 `Shutdown` pprof、metrics、业务 listener；`GRPC.Drain` 先 `GracefulStop`，超时再 `Stop`。
- **IMP-003**：`Close` 失败不会中断后续插件，最终用 `errors.Join` 聚合返回。
- **IMP-004**：等待所有 `Start` 返回也复用 `drain_timeout`，超时报 `plugins did not stop within the drain timeout`。
- **IMP-005**：OTEL 必须排在列表最前，才能在最后执行 `Shutdown`，冲刷剩余 span。

## 参考

- [插件与生命周期](tech-plugin-lifecycle)
- [传输层插件](tech-transport)
- [ADR-0001](adr-0001-plugin-lifecycle)
- 提交：`f76791a`（HTTP/gRPC 接入生命周期）、`0847b2a`（诊断 listener 显式化）
