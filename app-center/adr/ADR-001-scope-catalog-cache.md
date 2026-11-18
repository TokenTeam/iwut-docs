# ADR-001：Scope Catalog 权威来源与缓存

状态：`ACCEPTED`

2026-11-18 新增[待审增量](#proposed-script-scope)，状态为 `PROPOSED`。

日期：2026-09-15

## 背景

ApplicationVersion 创建、修改和提交审核时必须验证 requiredScopes 和 optionalScopes。Scope 的定义与可用状态属于 Auth Context，App Center 不能维护第二份可独立修改的权威目录。

现有代码并没有 Auth Scope Catalog 同步机制：`iwut-app-center/internal/util/config_center.go` 只是硬编码 `read__email/read__phone/read__gender`。当前仓库也没有 RabbitMQ/AMQP 依赖或运行基础设施。

Scope Catalog 很小、变更低频，而创建版本是低频管理操作，不是高吞吐请求路径。

## 决定

### 权威来源

Auth 是 Scope Catalog 唯一权威来源。Auth 提供可读取完整快照的内部接口：

```text
ScopeCatalogSnapshot {
  revision: int64
  scopes: []ScopeDefinition
  generatedAt: Instant
}
```

revision 必须在 Auth 内单调递增。提供方行为由 [UC-AUTH-001](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md) 定义；跨服务 `ScopeDefinition` 首版投影和 gRPC 方法由 [Auth Scope Catalog v1 契约](../../platform/contracts/auth-scope-catalog-v1.md) 定义。

ScopeCatalog adapter 在完成校验时一并返回所使用的 snapshot revision。创建和修改草稿可以忽略它；UC-APP-004 将它写入 ApplicationReview，用于说明提交时依据的 Auth 目录版本。

### 第一阶段缓存

App Center 的 ScopeCatalog adapter 使用每进程 read-through cache：

- TTL 由 `APP_CENTER_SCOPE_CATALOG_CACHE_TTL` 使用 Go duration 文本配置，未设置时默认 `5m`；显式值为空、无法解析、为零或负数时进程组装失败，不静默回退。
- 进程启动或 cache miss 时同步读取 Auth 快照。
- TTL 内直接使用缓存快照。
- TTL 到期时同步刷新；使用 singleflight 合并同一时刻的刷新请求。
- 刷新失败时不使用过期快照创建版本，返回 `ScopeCatalogUnavailable`。
- Auth revision 发生回退时视为不可用并 fail closed，避免用较旧快照覆盖进程已经观察到的较新事实。
- 不为此单独引入 Redis。

这是有界缓存，不是 App Center 自己的 Scope Catalog。缓存内容不能被 App Center 管理接口修改。

环境变量只由 config/composition boundary 读取；Cache adapter 通过构造参数接收已经校验的 TTL、Clock 与 snapshot source，不直接读取进程环境。真实 Auth transport 必须实现共享 gRPC 契约；测试可以使用实现同一生成接口的 Auth Server 或 port fake，不得在生产代码中硬编码目录。

### 多阶段校验

- 创建 DRAFT：使用上述有界缓存，尽早发现无效 scope。
- 提交审核：重新确认 scope 仍允许新版本申请。
- reviewer 批准：再次确认 snapshot 中的全部 scope，并把所用 catalog revision 写入 decision.approvalValidation；详见 UC-APP-005。
- 放入发布槽位：再次确认 approved snapshot 中的 scope，并把所用 catalog revision 写入 PublicationHistory；UC-APP-007 首先应用于 test 槽位。
- consent/token/用户数据读取：Auth 必须以自己的当前规则做最终授权，不能相信 App Center 过去的校验结果。

Scope 启用状态和兼容投影按 [UC-AUTH-001 / BR-SCP-004](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004) 执行：App 继续消费 requestable，Auth 自己在 OAuth 运行阶段检查当前 enabled。缓存仍可能在 TTL 内使管理操作按旧目录通过；这些结果不保证后续 OAuth 可用，也不阻止 Auth 排除已停用 scope。App 不新增独立 runtimeEnabled 状态或同步修改已批准 snapshot。

因此短暂缓存不构成实际用户授权依据。

## 为什么现在不上 RabbitMQ

RabbitMQ 不是缓存，只能传播“目录发生变化”的消息。仅为一个小型低频目录增加 broker，会同时引入部署、连接恢复、消息积压、重复投递、乱序、死信和可观测性成本。

事件传播也不能取代快照读取：消费者可能离线，消息可能重复，恢复时仍需用 revision 与 Auth 对账。当前 5 分钟 TTL 已经给出明确一致性上界，因此第一阶段不引入 RabbitMQ。

## 未来何时引入事件

满足以下任一条件时再评估：

- 项目已经因多个业务事件统一部署 RabbitMQ，而不是只服务 Scope Catalog。
- Scope 变更必须在明显短于 5 分钟的时间内传播。
- App Center 实例数或读取量使 Auth 快照查询成为实际瓶颈。

届时 RabbitMQ 只用于主动失效/提示刷新：

```text
ScopeCatalogChanged {
  revision: int64
  occurredAt: Instant
}
```

消费者收到比本地更新的 revision 后清除缓存并读取 Auth 快照，不直接把事件 payload 当作长期权威状态。

可靠性最低要求：

- Auth 使用 transactional outbox，在目录修改提交后发布事件。
- durable queue、persistent message、publisher confirms。
- consumer manual acknowledgement，快照刷新成功后再 ack。
- consumer 幂等处理并忽略旧 revision。
- TTL/启动全量同步继续保留，用于修复漏消息和长时间离线。

RabbitMQ 提供的是至少一次投递语义，消费者必须能处理重复消息；不能把它包装成“恰好一次更新”。

## 结果

优点：

- Auth 的事实所有权清晰。
- UC-APP-002 不依赖新的基础设施即可实现。
- 最多 5 分钟缓存时间明确、行为可测试。
- 后续可以无痛增加事件驱动失效，而无需改变 UseCase 的 ScopeCatalog port。

代价：

- 每个 App Center 实例有自己的短期快照。
- Auth 不可用且缓存已过期时，创建版本会暂时失败。
- Scope 紧急撤销仍必须由 Auth 授权路径立即执行，不能依赖 App Center cache。

## 参考

- [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ Reliability Guide](https://www.rabbitmq.com/docs/reliability)

<a id="proposed-script-scope"></a>
## 脚本 Scope 与内容授权待审增量

本节为 PROPOSED，替代范围是完整目录快照、全目录 revision 审计及全量缓存依赖。Auth 提供方见 [UC001 增量](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)，App 来源和内容授权见 [UC053](../use-cases/UC-APP-053-synchronize-script-scope-source.md)。

ScopeCatalog 按精确名称批读，每批最多 32 个名称，成功结果覆盖每个请求项且在同一次 Auth snapshot 中读取，每项有独立 revision。目录总容量解除 32 项限制，单应用总 Scope 32、批预算 32、脚本引用 16 分别执行。故障整批失败，不能截断完整目录、把错误当缺项或自动加入额外名称。

校验证据采用逐项 scopeValidation，保存本次 name/revision 及必要状态，不能取不同项最大 revision 冒充目录版本。创建、编辑、提交、批准和发布的接口/审计统一转为逐项证据，旧全目录字段不作为新契约的兼容分支。

缓存按名称及单项 revision 保存并沿用 TTL，有限容量与淘汰防止目录增长形成无限缓存。singleflight 合并同项/相同请求，冷项不触发全目录加载。缺项和停用不得永久缓存，同项 revision 回退或相同 revision 异内容失败关闭。自身来源 ACK 后使对应缓存失效，需要当前来源确认的操作重读并核对该来源版本。

允许待审精确脚本的声明准备、Auth 平台停用和运行内容授权分别按 UC053 核对。App 缓存不作为用户授权证明。来源通过本地事务待办与内部 native gRPC 同步，RESOURCE_STATE 与 CONTENT_REGISTRATION 的版本、操作及确认分别按聚合处理；来源请求不携带 Auth expectedRevision，Auth 只合并 App-owned 字段。管理员仍用单项 expectedRevision，平台停用不能被来源回写覆盖。
