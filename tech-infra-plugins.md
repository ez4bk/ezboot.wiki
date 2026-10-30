# 基础设施插件

`infra` 包把外部依赖各自封装成一个插件：数据库、Redis、Kafka、RabbitMQ、Elasticsearch、Etcd。每个插件只管自己那一类资源，互不感知。

## 一条原则：一个插件管一类资源

插件类型**就是资源容器本身**——`infra.Databases` 直接持有各命名实例的 `*xorm.Engine`，`infra.Redis` 直接持有各实例的客户端，没有再套一层"资源袋"。

好处很直接：

- 一个依赖连不上，只影响它自己的启动结果，回滚范围小；
- 每个插件可以有自己的 `Ready` 语义；
- 只用 HTTP 的服务可以不引入任何 infra 插件，框架不会替你打开 Redis。

## 六个插件一览

| 插件 | 构造函数 | `ProviderSet` | default provider | `Ready` 做什么 |
|---|---|---|---|---|
| 数据库 | `NewDatabases` | `DatabasesProviderSet` | `*xorm.Engine` | Ping 所有已配置连接池 |
| Redis | `NewRedis` | `RedisProviderSet` | `*redis.Client` | Ping 所有实例 |
| Kafka | `NewKafka` | `KafkaProviderSet` | 无 | 探 broker |
| RabbitMQ | `NewRabbitMQ` | `RabbitMQProviderSet` | 无 | 检查 channel 是否可用 |
| Elasticsearch | `NewElasticsearch` | `ElasticsearchProviderSet` | `*elasticsearch.Client` | Ping |
| Etcd | `NewEtcd` | `EtcdProviderSet` | `*clientv3.Client` | 探 endpoint |

Kafka 与 RabbitMQ 没有 default provider，因为它们的资源是按 topic / 名字取用的，不存在"一个默认句柄"。

## 单方言约束

数据库插件要求**同一时刻只配置一种方言**（MySQL / SQLite / PostgreSQL 三选一）。零种或多于一种都会在构造时直接报错：

```
infra: databases plugin is enabled but no database is configured
infra: only one database dialect may be configured, got mysql, postgres
```

三种方言统一走 xorm，默认实例都是 `*xorm.Engine`，所以只需要一个 `ProvideDefaultEngine`。同一种方言可以配多个命名实例，用 `d.Engine("report")` 取。

## 配置

### 数据库

```yaml
app:
  middleware:
    mysql:
      default:
        _startup: true
        dsn: "user:password@tcp(127.0.0.1:3306)/demo?charset=utf8mb4&parseTime=true&loc=Local"
        hidden_sql: false          # true 时不打印 SQL
        max_idle_connection: 10
        max_open_connection: 100
        max_idle_time: 1h
```

SQLite 与 PostgreSQL 的键分别是 `sqlite` 与 `pgsql`，结构相同，`dsn` 换成对应的连接串。

### Redis

```yaml
app:
  middleware:
    redis:
      default:
        _startup: true
        addr: "127.0.0.1:6379"
```

可以配多个命名实例，插件会把它们都建好、都 Ping 一遍。

### Kafka

```yaml
app:
  middleware:
    kafka:
      startup: true
      cluster_addr:
        - "127.0.0.1:9092"
```

注意这里的键是 `startup`，**没有下划线**；`etcd` 也是 `startup`，其余四个是 `_startup`。

### RabbitMQ

```yaml
app:
  middleware:
    rabbitmq:
      _startup: true
      url: "amqp://guest:guest@127.0.0.1:5672/"
      publishers:
        - name: events
          exchange: { name: events, type: topic, durable: true }
      consumers:
        - name: worker
          queue: { name: jobs, durable: true }
```

`Start` 里会启动重连循环，连接断开后自动重试，所以 `Ready` 反映的是"当前是否有可用 channel"，而不是"曾经连上过"。

### Elasticsearch / Etcd

```yaml
app:
  middleware:
    elasticsearch:
      default:
        _startup: true
        addresses: ["http://127.0.0.1:9200"]
        username: ""
        password: ""

    etcd:
      startup: true
      endpoints: ["127.0.0.1:2379"]
      tls: false
```

## 业务代码怎么拿资源

把对应的 `ProviderSet` 放进 `wire.Build`，业务构造函数直接依赖原生类型：

```go
wire.Build(
	ezboot.ProviderSet,
	infra.DatabasesProviderSet,
	infra.RedisProviderSet,
	// ...
)

func NewUserDAO(log *ezboot.Logger, db *xorm.Engine, cache *redis.Client) (*UserDAO, error)
```

同时，插件会在 `Start` 里把默认实例注册到 `with` 包里。`with` 不直接返回句柄，而是让你在一段操作里使用默认句柄：

```go
err := with.DefaultSession(ctx, func(db *xorm.Session) error {
	return db.Table("users").Where("id = ?", id).Find(&user)
})

err := with.DefaultRedis(ctx, func(rdb *redis.Client) error {
	return rdb.Ping().Err()
})
```

拿不到默认实例时返回 `ErrDatabaseUnavailable` / `ErrRedisUnavailable`，通常意味着插件还没 `Start` 完。在构造函数里调 `with` 就会遇到，而那时本来也不该访问数据库。

## 常见坑

| 现象 | 原因 |
|---|---|
| 启动报"没有配置数据库" | 配了 `mysql:` 段但 `_startup` 是 false，或忘了写 `_startup` |
| 报"只能配置一种方言" | 同时开了 mysql 与 pgsql（或残留了一段旧配置） |
| Kafka / Etcd 不启动 | 键写成了 `_startup`（这两个是 `startup`） |
| `with` 返回不可用 | 在 `Start` 之前访问了默认句柄 |
| 连接失败但启动很慢才报 | `Ready` 轮询到 `ready_timeout` 才放弃；看错误里的插件名定位 |

## 相关页面

- [装配](tech-assembly)：`ProviderSet` 与 `[]Plugin` 的关系
- [插件与生命周期](tech-plugin-lifecycle)：`Ready` 为什么只该做轻量检查
- [ADR-0005](adr-0005-infra-plugins)：为什么拆成单个插件、为什么统一 xorm
