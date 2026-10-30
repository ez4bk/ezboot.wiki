# 工具链

仓库里有四个可安装的命令行工具，加上模板项目里的 `buf` / `wire` 目标。这页说清各自能干什么、什么时候用。

## `ezboot`：项目与模型生成

```bash
go install github.com/ez4bk/ezboot/cmd/ezboot@latest
```

只有两个子命令：

| 命令 | 作用 | 关键参数 |
|---|---|---|
| `ezboot new <name>` | 从模板仓库拉一个完整项目 | `--repo`（默认 `ez4bk/ezboot-template`）、`--module`（Go module 前缀）、`--timeout`、`--without-git` |
| `ezboot model` | 连数据库，把表结构生成 model 文件 | `--dsn`、`--dir` |

`ezboot new` 会把模板里所有 `myna` 字符串（**包括路径**）替换成项目名，模块前缀写进 import 与 `go.work`。所以生成后的入口是 `cmd/<name>`，配置里的库名也跟着变。

`ezboot model` 是"先有库、后有代码"的路径：给 DSN，读库表结构，按表生成带 xorm tag 的 struct。字段类型映射与 `POINT` 之类的特殊类型处理都在这里。

## protoc 插件

| 工具 | 作用 |
|---|---|
| `protoc-gen-go-ezboot` | 生成 ezboot 的 service 胶水代码 |
| `protoc-gen-go-rbac` | 从 proto 生成 RBAC 定义 |

两者是独立 module（各自有 `go.mod`），按路径安装：

```bash
go install github.com/ez4bk/ezboot/cmd/protoc-gen-go-ezboot@latest
go install github.com/ez4bk/ezboot/cmd/protoc-gen-go-rbac@latest
```

## buf：proto 生成

仓库根目录：

- `buf.yaml`：模块名 `buf.build/ezstudio/ezboot`，排除 `cmd/` 与 `internal/`，依赖 `googleapis`，lint 用 `STANDARD`，breaking 检查用 `FILE`。
- `buf.gen.yaml`：v2 配置，`managed` 模式统一 `go_package_prefix`，插件是远端 `buf.build/protocolbuffers/go` 与 `buf.build/grpc/go`。
- `buf.lock`：依赖版本锁定。

`make protobuf` 把仓库拷进固定镜像（`ghcr.io/ez4bk/devops/protoc-buf`）里执行 `buf generate`，再把生成结果拷回来。这样做的好处是本地不需要装 buf 与 protoc，版本也不会漂。

模板项目里对应的是 `make api`（额外执行 `buf dep update` 与 `buf build`）。

## 模板项目里的生成目标

| 目标 | 做什么 |
|---|---|
| `make wire` | 在固定镜像里跑 `wire ./...`，生成 `wire_gen.go` |
| `make api` | 在固定镜像里跑 buf，生成 gRPC/HTTP 代码 |
| `make dbgen` | `go run <module>/dbgen -dsn=...`，从库表生成 model 与 DAO |

`dbgen` 是模板自带的程序，底层用 `tools/reflect`。

## `tools/reflect`：DAO 生成

`tools/reflect` 是独立 module，输入是 model struct，输出是 DAO 代码：查询条件、分页、游标分页等。模板的 `dbgen` 就是它的一个调用方。

`tools/reflect` 与 `cmd/ezboot`、`cmd/protoc-gen-*` 一样按独立的 tag 发布（`tools/reflect/v0.5.2` 之类），所以升级时注意主模块与工具模块的版本是分开的。

## `cmd/snowflake`

一个独立的小工具：

```bash
go install github.com/ez4bk/ezboot/cmd/snowflake@latest
```

在整数与 Snowflake ID 之间互转，排查 ID 生成问题时比写测试快。

## 什么时候用哪个

- 新项目：`ezboot new`
- 已有数据库、要写 Go 代码：`ezboot model` → 手写 service
- 已有 proto：`make api`（或 `make protobuf`）
- 表结构变了要重生成 DAO：`make dbgen`
- 加了插件、改了构造参数：`make wire`

## 相关页面

- [装配](tech-assembly)：`wire` 为什么必须重新生成
- [配置与运维](tech-config-ops)：生成后的配置文件怎么改
