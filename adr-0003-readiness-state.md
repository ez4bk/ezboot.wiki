---
title: "ADR-0003: 就绪只看进程状态，不在运行期探测依赖"
status: "Accepted"
date: "2026-10-28"
authors: "ez4bk"
tags: ["architecture", "readiness", "kubernetes", "observability"]
supersedes: ""
superseded_by: ""
---

# ADR-0003: 就绪只看进程状态，不在运行期探测依赖

## 状态

**Accepted**

## 背景

`/readyz` 要回答一个问题：这个实例现在该不该接流量。有两种做法。

**做法一**：每次请求都去 ping 数据库、Redis、消息队列，任何一个不通就返回 503。

**做法二**：只记录进程自己的状态——启动完成了没有、是不是正在退出——不去碰依赖。

做法一看起来很负责任，实际上是运维事故的常见来源。最典型的场景：数据库抖动了一下，所有实例同时探测失败，K8s 把全部 Pod 摘掉，于是服务从"部分降级"变成"全站不可用"。数据库恢复后，还要等所有 Pod 重新通过探针。

另外，运行期探测要在请求路径里做并发检查，还得给每个依赖设预算，成本比收益高。

## 决定

**`/readyz` 只反映 `started && !draining`，不查询任何插件。**

```go
func (s *State) Ready() error {
	if !s.started.Load()  { return ErrNotStarted }
	if s.draining.Load()  { return ErrDraining }
	return nil
}
```

- `started`：所有插件的 `Ready` 都通过之后由 lifecycle 置位。
- `draining`：开始退出时置位，`/readyz` 立即变成 503，早于排空开始。
- 依赖故障交给超时、重试、熔断和告警处理，不交给探针。

`/_healthy` 是另一回事：进程级存活，永远返回 200，不经过插件。

## 影响

### 好处

- **POS-001**：数据库抖动不会让整个服务瞬间 NotReady。某个依赖坏了，请求会失败或变慢，但实例仍在服务，降级范围可控。
- **POS-002**：`/readyz` 是 O(1) 内存读，不会因为探针本身打满数据库连接。
- **POS-003**：就绪语义只有一处定义（`State`），不会出现"HTTP 说就绪、gRPC 说没就绪"的分裂。
- **POS-004**：排空开始时能立刻返回 503，K8s 停止转发新流量，给在途请求留出时间。

### 代价

- **NEG-001**：依赖真的挂了，`/readyz` 依然是 200。运维要靠指标和日志发现问题，不能指望探针。
- **NEG-002**：启动期与运行期的判断标准不一致——启动时插件必须就绪，运行时不检查。理解这一点需要读文档。
- **NEG-003**：如果想临时摘掉一个实例排查问题，不能靠"断开依赖"来实现，需要另有开关。

## 备选方案

### 运行期探测所有依赖

- **ALT-001**：**Description**：`/readyz` 每次请求都并发 ping 全部依赖，全通才 200。
- **ALT-002**：**Rejection Reason**：共享依赖故障会同时摘掉所有实例，把局部问题放大成全局不可用；探测本身也给依赖增加额外压力。

### 只探测关键依赖

- **ALT-003**：**Description**：只 ping 数据库这类"没有它就不能服务"的依赖。
- **ALT-004**：**Rejection Reason**："关键"的边界随业务变化，最终还是要维护一张清单；而且共享数据库仍然会同时影响所有实例，问题本质没变。

### 永远返回 200，让调用方自己重试

- **ALT-005**：**Description**：就绪端点只做形式上的存在，不做任何判断。
- **ALT-006**：**Rejection Reason**：滚动发布时新实例会在迁移、建连完成前就接到流量，错误直接打给用户；排空阶段也无法让 K8s 提前停止转发。

### 拆成 `Ready` 和 `Health` 两个插件方法

- **ALT-007**：**Description**：插件同时回答"能否接流量"和"是否存活"。
- **ALT-008**：**Rejection Reason**：两者实现几乎一样，作者每次都要判断该写哪个；存活本来就是进程级问题，不该由插件回答。

## 落地细节

- **IMP-001**：`State` 先于所有插件创建（`NewState` 在 `ProviderSet` 里），由 lifecycle 写、HTTP 插件读。
- **IMP-002**：HTTP 插件通过 `http.WithReadyChecker(state)` 接上，不直接依赖根包，避免循环引用。
- **IMP-003**：`draining` 在 `Drain` 之前置位，保证 K8s 先停止转发，再开始等在途请求。
- **IMP-004**：探针建议 `timeoutSeconds: 3`——正常是微秒级，留余量只为抗网络抖动。

## 参考

- [插件与生命周期](tech-plugin-lifecycle)
- [配置与运维](tech-config-ops)
- 提交：`d938032`（infra 就绪检查，前置工作）
