# 脚本 Scope 来源同步与精确内容授权 v1

状态：`ACCEPTED`，2026-11-18 用户确认本版 UC 及配套契约并授权实施。

本次确认覆盖各 owner 文档中 2026-11-18 的脚本 Scope 增量。实施先由 App 和 Auth 完成后端并验证，再汇合统一 Proto，随后接入 Gateway，最后交给前端接入并联调。宿主交互协议 UC035 仍按自身设计和验收状态跟踪。

文中的候选字段和方法记录当时的审查。已交付的接口以发布的统一 Proto 为准。

## 权威与适用范围

App 拥有脚本资源、审核、发布、暂停和应用精确依赖。来源事实引用 [UC041](../../app-center/use-cases/UC-APP-041-manage-script-resource.md)、[UC042 / BR-SCR-005](../../app-center/use-cases/UC-APP-042-manage-script-version-draft.md#br-scr-005)、[UC044](../../app-center/use-cases/UC-APP-044-decide-script-version-review.md)、[UC046](../../app-center/use-cases/UC-APP-046-manage-script-publication.md)、[UC047](../../app-center/use-cases/UC-APP-047-resolve-application-script-content.md) 和 [UC048](../../app-center/use-cases/UC-APP-048-manage-application-script-dependencies.md)。本轮来源同步业务归属为待审 [UC053 / BR-SCR-023–030](../../app-center/use-cases/UC-APP-053-synchronize-script-scope-source.md)。

Auth 拥有 Scope 定义、平台启停、用户同意及最终授权。定义与读取引用 [UC-AUTH-001](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md)，管理与展示证据引用 [UC-AUTH-036](../../auth-center/use-cases/UC-AUTH-036-release-scope-enablement-changes.md)。同意、code、refresh、撤回和在线判断分别引用 [UC014](../../auth-center/use-cases/UC-AUTH-014-authorize-application.md)、[UC015](../../auth-center/use-cases/UC-AUTH-015-exchange-authorization-code.md)、[UC016](../../auth-center/use-cases/UC-AUTH-016-refresh-application-tokens.md)、[UC018](../../auth-center/use-cases/UC-AUTH-018-revoke-application-authorization.md)、[UC019](../../auth-center/use-cases/UC-AUTH-019-issue-delegation-context.md)。本契约定义这些 owner 之间需要一致的消息和绑定，UC 的业务状态与权限仍由各 owner 修订。

现行 [Scope Catalog v1](auth-scope-catalog-v1.md) 是全目录快照，[App OAuth provider v1](app-oauth-client-v1.md) 的运行上下文只携带 Scope 名称。本草案引入逐项定义、按名有界读取和精确内容上下文。上述 ACTIVE/ACCEPTED 契约在联合确认前继续表达现有接口。实施时要显式修订其版本与消费路径，不能把下文结构塞入旧字段并改变原语义。

## Scope 与内容身份

| 字段 | 共享约束 |
| --- | --- |
| scopeName | `script.<resourceId>`，resourceId 为 App 既有资源 UUID 的规范小写表示。永久对应同一资源 |
| resourceRef | 类型化分支 `SCRIPT_RESOURCE { resourceId }`。声明来源固定 `iwut-app-center`，与 scopeName 的 UUID 必须一致 |
| contentBinding | `{ scopeName, resourceId, contentFormat, digest }`。前三者关联必须匹配，作为授权原子 |
| contentFormat | 首期精确 `json`。未知格式拒绝，未来新格式须单独接受执行语义 |
| digest | UC042 受理原文 UTF-8 bytes 的 SHA-256，小写 64 位十六进制 |
| byteLength | 原文 UTF-8 字节长度，正数且不超过 UC042 的 1 MiB |

授权比较键为 `(resourceId, contentFormat, digest)`，Scope 名作为关联校验字段。digest 的算法和输入保持 UC042 原定义，contentFormat 另作身份维度，不改写摘要输入。当前唯一格式为 json，因此原文相同即内容身份相同。未来同字节而执行格式不同，按不同绑定处理。

资源名称、purpose、versionLabel、versionId、Review ID、sourceRevision、Scope revision 和目录观测时间用于展示、定位或并发校验，不进入内容身份。两个资源即使字节和格式相同也具有不同授权原子。相同资源下多个版本可指向同一内容绑定，审核与发布资格仍逐个精确版本核验。

App 名称和用途变化触发来源同步、展示更新与待提交页面重读，既有相同内容的有效同意可复用。原文中的空白、BOM、换行或 JSON 键顺序变化按 UC042 产生不同 digest。这里的“内容相同”是精确字节相同。

## 应用版本的 Scope 声明

版本创建和改稿沿用现有权限声明与更新流程，以完整的类型化 Scope 声明作为唯一可写输入。每项归属 required 或 optional。普通项声明精确 Scope 名称，脚本项在稳定 Scope 名称之外指定类型化脚本资源和该资源下的精确脚本版本。具体 DTO 字段名和编号在 API 工作包定稿。业务与编辑流程分别见 [App UC053 / BR-SCR-030](../../app-center/use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-030) 和 [Console UC022 的待审增量](../../console/use-cases/UC-CONSOLE-022-application-script-dependencies.md)。

App 验证 Scope 名称与类型、资源和版本归属一致，拒绝跨 required/optional 重复声明同名 Scope 或为同一资源声明多个脚本版本。App 从该精确版本的权威事实取得格式与正文摘要。客户端提供的格式、摘要或审核状态不参与裁决。保存仍使用原版本更新和 OCC 流程，Console 将脚本选择与分类随完整声明一起提交。

服务端从同一份声明派生内部脚本引用、审核快照和反向依赖，供精确内容读取、历史追溯及拒绝级联使用。新建和改稿拒绝并行提交独立可编辑的 `scriptReferences`，也不接受只写裸脚本 Scope 名称后由服务端选择版本。送审冻结精确依赖与分类，批准继续核验全部已声明版本的审核事实。required/optional 只影响用户授权时的选择。既有阶段门禁引用 [App UC048](../../app-center/use-cases/UC-APP-048-manage-application-script-dependencies.md) 和 [App UC047](../../app-center/use-cases/UC-APP-047-resolve-application-script-content.md)。

## 逐项定义和字段所有权

Auth 以 scopeName 唯一存储每项 Scope，维护正 int64 `revision` 与 `updatedAt`。全目录项数不受旧“最多32项”约束。该 revision 只表示该项定义的变化，不作为用户 consent 的版本。

脚本定义的共享读模型如下，线格式编号由后续 API 工作包分配。

```text
ScriptScopeDefinition {
  name, revision, updatedAt
  resourceRef: SCRIPT_RESOURCE { resourceId }
  source: { serviceId, sourceRevision, targetDigest,
            displayName, description, sourceRequestable, sourceAvailable }
  platformEnabled: Bool
  requestable: Bool
  available: Bool
}
ScriptContentRecord {
  binding: ContentBinding
  byteLength
  sourceRevision, targetDigest
  provenance: { firstApprovedVersionId, approvedReviewId, approvedDecisionId }
  registeredAt
}
```

App 来源字段是名称、说明、资源可用状态与已审核内容的来源证据。Auth 验证注册服务和结构后保存这些事实。App 请求不能写 platformEnabled、用户 consent、audience、任意 kind、Profile 映射、角色或用户权限。类型化引用不能被管理员或其他服务改绑。

`platformEnabled` 由 Auth 管理边界维护。草案建议首次来源登记时初始化为 true，此后只有 Auth 管理操作可改变。来源更新只修改来源字段，不重置平台停用。具体内容的有效性还要求对应不可变内容记录存在，并通过当次 App 运行门禁。平台停用阻止所有该资源内容的后续授权判断，但保留定义、内容记录和历史同意。

首次成功送审的本地事务产生资源来源与待办，私有草稿不触发同步。登记后 sourceRequestable=true，sourceAvailable 由“资源 AVAILABLE 且至少一个版本曾发布”派生。首次获批另产生不可变内容登记及待办。业务状态引用 UC053 / BR-SCR-024，两个独立聚合的线格式见下节。

受审声明使用 `requestable = platformEnabled && sourceRequestable`，授权执行使用 `available = platformEnabled && sourceAvailable` 并复核精确内容。二者为派生读值。这是对旧 enabled/requestable 单状态的待审扩展，须同步 UC001/036。App 待审准备、审核及管理读取继续按各 UC 的身份与事实门禁执行，sourceAvailable=false 仅说明运行未就绪。平台停用阻止 Auth 后续申请与执行，管理历史按原权限可读。

## 同步聚合与历史并存

来源同步以资源状态和不可变内容分别为聚合。历史内容在 App 不可变版本中保存，Auth 独立保存已获批内容的描述符，用户同意引用这些记录。

| 聚合 | key | revision 和目标值 |
| --- | --- | --- |
| RESOURCE_STATE | `(sourceServiceId, resourceId)` | App 对来源字段的实际变化递增 sourceRevision，每项发送来源字段的完整目标值 |
| CONTENT_REGISTRATION | `(sourceServiceId, resourceId, contentFormat, digest)` | 首次获批登记 sourceRevision=1，保存描述符和首次批准证据，独立比较来源 revision |

Resource state 不携带覆盖历史的“当前 digest”，不通过最新 head 或全量替换删除旧内容。C2 不覆盖 C1。资源状态 r20 先到后，Auth 仍接受 C1 聚合自身 revision=1 的登记，不能把 C1 曾在资源 r10 产生解释为陈旧内容写请求。

同内容后续版本复用已有内容记录和授权身份，仍按自己的审核、发布与依赖证据读取。首次批准证据一经提交不可替换，后续版本证据保存在各自业务及交互记录中。同 key 不同 byteLength 或改写首次证据为来源冲突。App 用内容键唯一约束裁决并发批准，只建立一份首次登记义务。新 versionId 不创建覆盖既有证据的登记，内容记录不授予未经审核的新版本批准资格。

App 的本地业务事务同时保存来源状态、单调 revision、operationId 和持久待办。事务回滚不产生待办，提交后由 worker 发送。至少一次投递、失败退避和人工可观测重试由 App UC 拥有。新完整资源状态可以替代旧资源状态的同步需求，每份不可变内容登记义务分别保留，不能随新内容、资源 revision 或 head 到达删除。

内容登记先到而资源定义不存在时，Auth 返回依赖未就绪且不写成功回执，worker 在资源定义同步后重放原内容请求。sourceRevision 耗尽时拒绝继续变更，不能归零或按时间戳比较。

## 内部方法与认证

候选 package 为 `auth_center.v1.script_scope_source`，原生 gRPC 服务 `ScriptScopeSourceService`。

| 候选方法 | 调用方向 | 精确 service permission |
| --- | --- | --- |
| ApplyScopeSourceState | App → Auth | `auth.script-scope-source.apply` |
| GetScopeSourceOperation | App → Auth | `auth.script-scope-source.read` |

调用使用 [内部服务身份](trusted-service-identity-v1.md)，Auth audience 固定 `iwut-auth-center`。Auth 同时验证 serviceId 为登记的 `iwut-app-center` 来源及方法 permission。身份来自签名和本地 caller registry，请求不能指定 sourceServiceId。即使其他服务拥有目录读权限，也不能调用来源写方法。USER、SYSTEM 身份、Scope grant 或普通 OAuth token 不提供来源写权。

上述方法只开放内部 native gRPC。同步时使用服务身份，不携带用户凭据、脚本文本、作者身份或任意上游地址。Auth 不在事务内回调 App 来猜测本次来源状态。

## 操作与回执

```text
ApplyScopeSourceState {
  operationId: canonical UUIDv4
  item: RESOURCE_STATE ResourceSourceState
      | CONTENT_REGISTRATION ScriptContentRegistration
}
ResourceSourceState { scopeName, resourceRef, sourceRevision,
                      displayName, description, sourceRequestable, sourceAvailable }
ScriptContentRegistration {
  scopeName, resourceRef, contentFormat, digest,
  sourceRevision: 1, byteLength, provenance
}
ScriptScopeSourceOperation {
  operationId, requestDigest, sourceServiceId, committedAt
  aggregateKey, requestedSourceRevision, requestedTargetDigest
  outcome: APPLIED | NO_CHANGE | SUPERSEDED
  sourceRevision, targetDigest, resultRevision
}
GetScopeSourceOperation { operationId }
```

每次仅更新一个类型化聚合，全部字段必须满足显式存在与类型约束。App 来源请求不含 Auth expectedRevision，Auth 在本项当前 revision 上合并来源字段并与管理员变更事务排序。管理员修改仍按 UC036 使用单项 expectedRevision。请求摘要由 Auth 对验签后的 sourceServiceId 和规范化完整请求计算，包含 operationId、item 分支、聚合 key、sourceRevision 与全部来源字段，整数无损十进制、布尔显式存在、字符串原字节，明确格式版本并长度分隔。目标摘要不含 operationId 和 Auth-owned 字段。具体编码须在 Proto 实施前给出共同测试向量，不能采用不稳定 map 序列化或签名 JWS 原文。

Auth 在单事务中执行以下裁决并保存最终回执，成功响应只在确认提交后返回。

内容登记每次只写一个独立内容 key，sourceRevision 固定为1。Auth 核验资源来源归属后按不可变 key 插入，同 key 同完整目标 NO_CHANGE，异值冲突。内容记录、审计和终局回执同事务提交。回执 aggregateKey 为 CONTENT_REGISTRATION，不能确认资源来源状态。resultRevision 对应内容记录版本，不冒充资源 Scope revision。

资源状态的顺序裁决如下。

1. `(sourceServiceId, operationId)` 已存在且请求摘要相同，返回原终局回执。异参返回 operation conflict。
2. 新的 RESOURCE_STATE revision 大于当前值，写入全部来源字段并增加该项 Auth revision。首次或跨 revision 即使值相同，也持久记录新的已接受来源 revision。
3. 相等来源 revision 且目标摘要相等，结果 NO_CHANGE。相等来源 revision 异值，冲突且不占用 operationId。
4. 较旧来源返回 SUPERSEDED，回执分别记录请求值和当前已接受值。
5. 较新来源只合并 App-owned 字段。来源字段、该项 Auth revision、审计和回执原子提交。数据库事务竞争由 Auth 在事务内重读当前状态并重试，App 沿用原 operationId 和完整请求。身份、字段或前置依赖失败时不提交。

App 收到回执后对照待办的 operationId、requestDigest、aggregateKey、requestedSourceRevision 和 requestedTargetDigest。回执 sourceRevision/targetDigest 表示 Auth 已接受值，只有其等于本地当前来源值，才可 CAS 更新 confirmedSourceRevision/confirmedTargetDigest/confirmedOperationId。旧 ACK 可结清旧待办，但不得把 r12 的 ACK 写成 r13 已同步。SUPERSEDED 不能直接确认 App 当前目标。

网络超时、连接断开和未知提交结果以原 operationId 查询或重试。Get 返回 NOT_FOUND 只表示读取时未见已提交回执，不能证明在途操作最终失败。回执持久保留并禁止 operationId 复用，清理期限需另有恢复契约。平台停用在重试期间发生时，成功回执不代表 scope 可用，执行授权仍读取 Auth 当前状态。

| 情况 | gRPC code | 候选稳定 reason |
| --- | --- | --- |
| 服务身份缺失/无效 | UNAUTHENTICATED | 沿用 SERVICE_IDENTITY_REQUIRED / INVALID_SERVICE_IDENTITY |
| 来源或方法未授权 | PERMISSION_DENIED | SCRIPT_SCOPE_SOURCE_FORBIDDEN |
| 字段/预算无效 | INVALID_ARGUMENT | INVALID_SCRIPT_SCOPE_SOURCE_REQUEST |
| operationId 异参、同 revision 异值、不可变登记冲突 | ALREADY_EXISTS | SCRIPT_SCOPE_SOURCE_CONFLICT |
| revision 耗尽 | FAILED_PRECONDITION | SCRIPT_SCOPE_SOURCE_REVISION_EXHAUSTED |
| 内容登记对应的资源来源未建立 | FAILED_PRECONDITION | SCRIPT_SCOPE_SOURCE_DEPENDENCY_REQUIRED |
| 回执未见 | NOT_FOUND | SCRIPT_SCOPE_SOURCE_OPERATION_NOT_FOUND |
| 存储、事务或提交结果不确定 | UNAVAILABLE | SCRIPT_SCOPE_SOURCE_UNAVAILABLE |

最终 ErrorInfo 名称采用 API 仓库的 `ERROR_REASON_*` 规则。错误不回显正文、服务凭据、存储连接或内部异常。

## 按名批量读取与预算

候选内部方法 `ScopeCatalog/BatchGetScopeDefinitions`，继续使用 `auth.scope-catalog.read` 精确授权。请求 `names` 为 1..32 个唯一合法名称，按稳定顺序规范化。响应为 `observedAt` 和对应 name 排序的结果，每项使用 `FOUND { definition } | NOT_FOUND { name }` 明确分支。FOUND 含该项 revision、派生 requestable/available 和类型化 resourceRef。未知 name 明确 NOT_FOUND，存储或数据损坏整次失败，不能伪装为缺失。

一次批量在 Auth 同一只读 snapshot 中读取全部请求项。没有全局 catalog revision 时，不伪造单一 revision 表示全目录，使用逐项 `{name, revision}` 向量。每次读取可取得新 snapshot，多次批量不声称跨请求原子。App 缓存按项处理 revision，不能把旧项覆盖新项，也不能通过缓存判断用户授权。

Auth 只读取用户实际目标涉及的最多16个内容键，禁止随 Scope 返回无界历史内容列表。最终授权在同一事务中复核内容登记、读取请求项、grant 和凭据状态，并复核展示证据。运行上下文必须重新核验 App 精确版本，不以已存内容记录代替当前运行资格。

草案预算如下。目录容量可增长，不改变以下每次操作上界。

| 边界 | 提议上限 |
| --- | --- |
| Scope 定义总项数 | 不设全目录32项上限，逐项存储与索引读取 |
| 单次按名读取 | 32个唯一 name |
| 单次来源同步 | 1个资源状态或1个内容登记，8 KiB native protobuf 请求 |
| 单次来源回执/批量定义响应 | 512 KiB native protobuf，超限明确 RESOURCE_EXHAUSTED |
| 单应用版本的脚本引用/运行内容绑定 | 16，沿 UC048 |
| 单应用批准的 required ∪ optional、单 authorize/token scope 集 | 32，沿现有单请求限制，脚本项计入总数 |
| 单 Scope name | 128 UTF-8 bytes，沿现有名称预算 |
| 来源 displayName/description | 256 / 4096 UTF-8 bytes，沿 UC036 文案预算 |

历史同意与已登记内容随使用增长，应按 grant+内容绑定逐项持久化或提供等价有界读，不能因目录/历史集合变大而把整个历史塞入每次 token 记录、RPC、单个无界文档或 JWS。单 token/family 只保存本次有限上界。

旧完整快照及全目录管理员 CAS 接口需要 Auth UC001/036 给出替换方案。不得对旧“完整”方法静默截断为32项、把分页当完整或把逐项 revision 当全局 revision。迁移与旧方法退役必须进入同一次 API/消费者工作包。

## App 提供的精确运行上下文

在 [App OAuth provider](app-oauth-client-v1.md) 的 RuntimeConfiguration/AuthorizationContext 中增加 `scriptBindings[]`。每项包含 `scopeName, resourceRef, versionId, contentFormat, digest, byteLength`，由当前目标 ApplicationVersion 同一批准快照中的类型化 Scope 声明及派生依赖产生，按 scopeName 稳定排序，每资源唯一且最多16项。requiredScopes 和 optionalScopes 是同一声明的名称投影。Auth 以投影取得分类并与脚本绑定一一核对，任一遗漏、多填或不一致均按运行上下文异常处理。

App 在已有同一 majority snapshot 中核对 Application、channel、major、Publication、公开 Profile、调用者渠道资格与全部脚本依赖，并返回 observedAt/validUntil。格式与摘要必须来自精确批准内容，不能取 ScriptResource head。Auth 只接受经内部服务身份取得的该结果，授权请求中的用户自报 digest 或 versionId 不能成为授权依据。

运行上下文仍使用现有 App tuple，另外对 scriptBindings 的规范集合保存和比较完整值或规范摘要。ResolveAuthorizationContext 的预期输入必须携带该绑定证据，避免只比较 App Version 而遗漏来源状态变化。用于稳定内容同意的是 contentBinding，versionId 和 publicationRevision 仅负责本次运行定位和重新解析。Auth 对每个请求的脚本 scope 要求恰好一个相符的运行绑定，名称存在但精确内容未登记或不同步时失败关闭。

来源同步是 App→Auth，运行 provider 是 Auth→App。App 提供 runtime snapshot 时只读本地来源及发布事实，不在该调用内反向调用 Auth，避免循环 RPC。每项 runtime 脚本证据还须带 `sourceRevision/targetDigest`，Auth 最终事务比较已接受资源来源值，并核对独立内容登记。同步尚未完成返回暂不可用，不能把它当用户已同意或拒绝。App 在本地暂停后立即停止提供可运行目标，跨库变化继续受既有5秒 App snapshot/5秒委托/1秒时钟容差边界约束。

同一历史内容可能被旧 App 版本继续使用，因此 Auth 依据本次可信 runtime 和独立登记验证 binding，不要求它等于资源最新 head 的内容。新增上传、建草稿、送审、内容登记都不主动触发用户授权。只有应用采用该精确内容并进入现有授权流程时，才比较其绑定是否缺少有效同意。

## Consent、code、access 和 refresh 的共同约束

以下是需由 Auth UC014–019 落实的跨服务绑定要求。普通非脚本 Scope 沿既有精确名称语义，脚本 Scope 在同一模型中额外携带 binding。

| 材料 | 脚本内容证据与边界 |
| --- | --- |
| interaction / presentation | 保存本次请求中每个脚本 scope 的绑定及实际展示定义、展示标识。确认重查当前 App tuple、bindings、Auth 来源状态和定义。相关变化要求重读页面 |
| grant | 保持 `(authId, applicationId, channel)` 唯一，保存已同意内容原子的集合。C1、C2可并存，不能用 C2 覆盖 C1。新增同意遵循现有 revision/OCC，撤回遵循 revocationEpoch |
| code | 固定本次选中的内容原子、scope 集和精确 App tuple。兑换时完整匹配，不能用后来对 C2 的同意把 C1 code 改成 C2 |
| access token | 仅记录本次 code/refresh 实际授予的内容原子，并在每次在线判断与当前 grant、App 所需绑定及 Auth 可用状态求交 |
| refresh family | `refreshScopeCeiling` 同时绑定名称与本次允许内容原子。后续新增相同 scope 的 C2 同意也不能扩充原 family 的 C1 ceiling |
| delegation / 执行消费 | Auth 给受信执行消费方的许可必须携带其实际获准的绑定，消费方比对将执行/访问的精确内容。仅验证 scopes 中出现 script 名称不足以授权该资源的任意正文 |

Auth 的有效脚本授权是 `token绑定 ∩ grant当前有效绑定 ∩ App当前请求目标绑定 ∩ Auth可用且已登记绑定`。与既有普通 Scope 集求交共同执行。所有集合按同一 binding 键精确匹配，不按 digest 跨资源合并，也不把新增同意写回旧 code/access/family。

例如旧 family F 只含资源 R 的 json/C1。应用改用 C2 时，F 不能刷新取得 C2。若该脚本权限为本次必需项，应进入 UC014/015 增量授权并取得新凭据。若为 optional，Auth 可依原刷新规则返回不含该项的实际 scope 集，但须同时去掉其 binding。新同意 C2 后旧 access 和 F 仍只可使用 C1。旧应用再次选择 C1，符合原渠道/major与当前资格且凭据仍有效时可继续使用原有 C1 同意。

用户撤回某 `script.<resourceId>` 时，草案建议按既有 UC018 的 scope 粒度撤回该 grant 下该资源的全部内容同意，并按既有 epoch 使旧材料失效。单个历史内容的单独撤回不新增为本轮用户操作。平台停用和来源暂停只限制当前有效交集，保留历史同意与 ceiling，恢复后仍仅限既有绑定和有效材料。

### required、optional 与独立获取

用户已确认脚本 Scope 支持 required/optional，沿 UC014 的用户选择语义。App 批准 snapshot 同时固定精确依赖及其 required/optional 分类，Auth runtime 把分类与 scriptBindings 配对核验。optional 未同意时应用授权可成功，其实际 token、委托和执行集合不含该脚本。执行消费方须处理相应功能不可用，不能自动读取其他正文或凭相同 Scope 名扩权。

optional 只决定用户可否拒绝该权限，不豁免被声明精确版本的归属、审核、发布及现行依赖门禁。UC048/047 对受审依赖的既有整体事实检查继续成立，任何运行降级变更须由所属 UC 明确接受。

用户也已确认保留 UC047 的 ACTIVE USER 独立获取已发布正文。该入口按用户本人身份、批准/曾发布/AVAILABLE 与精确摘要校验执行，不建立某第三方应用的 grant、同意或内容凭据。作者、审核员管理正文继续按各自职责读取。独立下载成功或已持有文本不能用作第三方应用执行许可。

### 专用委托与实际正文核验

现 [OAuth route policy v1](oauth-route-policy-v1.md) 的 requiredScopes 是静态清单，[UC-GW-002](../../gateway/use-cases/UC-GW-002-authenticate-oauth-and-forward.md) 仍为 PROPOSED。新增内容授权须先接受类型化策略扩展。候选为固定路由策略增加 `resourceAuthorization=SCRIPT_RUNTIME_CONTENT`，只指明受信消费方及授权检查类型，不接受 `script.*` 通配，也不为每个 UUID 铺设 router。

Gateway 保持固定路由匹配。ForwardAuth 不读取正文，客户端 digest、Scope 列表、任意资源 ID 都不能直接补成权限。Auth 从 token 固定的 applicationId/channel/major 及经服务认证的 App runtime 解析实际 scriptBindings，与 grant、token 和 family 上限求交。路径/请求中的资源定位至多为待核验选择器，不可绕过可信解析。

专用委托沿 [OAuth delegation](oauth-delegation-v1.md) 的独立 key/typ、issuer/audience、方法/路由和最长5秒时限，候选增加以下绑定。普通委托验证器须显式区分带内容绑定的授权模式，不能只验原 scopes 后忽略扩展。

```text
script_content_bindings: [{ scope_name, resource_id, version_id,
                           content_format, digest, byte_length }]
script_runtime: { application_id, channel, rpc_api_major,
                  application_version_id, publication_revision,
                  bindings_digest }
```

只携带本次实际获准且当前目标使用的子集，最多16项，按 scope_name 排序，既有 sub/client/grant/epoch 和固定 aud/method/route/policy 仍完整验证。不得把所有历史同意放入委托。最长8 KiB compact JWS 预算沿现契约，超过明确失败，不截断或减少绑定后宣称原请求成功。具体 ProtoJSON/claim 规范与摘要向量待 API 实施前冻结。

资源服务验证委托后，在业务读取边界核对请求与本地权威版本的 resourceId/versionId、format、digest、byteLength 及应用 runtime。将执行或提供的原文须重新计算 UTF-8 SHA-256 并与获准绑定逐项一致。请求 body 可以选择获准集合内的项，但消费方必须在解码后拒绝越出集合的正文或目标。这样 ForwardAuth 无需从 body 推断权限，真正的资源约束在业务入口执行。

官方宿主作为执行消费方时，必须通过接受后的 Auth 宿主接口取得绑定原始调用实例、账号、应用/channel/major及生命周期代际的授权结果，并在可信运行容器中把该结果与实际送入执行器的字节比较。内网 delegation JWS 不直接交给第三方页面或当作通用用户身份。向宿主交付结果的公开证明格式、audience、有效期和重放约束应由 [UC-AUTH-035](../../auth-center/use-cases/UC-AUTH-035-authorize-application-in-host.md) 冻结后再接入，不能用测试构造的上下文替代。

UC035 当前为 DRAFT，宿主 Bridge 与真实运行隔离尚未交付。该依赖影响宿主授权/执行链验收，不阻止目录与来源协议的设计。现有四个 Session 分发方法不因本草案自动切换为 Bearer 或运行授权接口。新增执行授权消费者、路由策略及宿主协议应在整体验收确认后按依赖实施，功能开关由对应 owner 在设计中规定。

后端授权可约束后续在线授权和受保护资源操作。已下载原文的离线执行不具备服务器即时撤回保证，执行摘要匹配也不能代替真实可信执行环境。

## API 审查与联合验收要求

2026-11-18 只读检查现有 Proto 和实现，发现下列需要联合修订的位置。

- `scope_catalog` 当前只有 GetScopeCatalogSnapshot，字段为全局 revision/generatedAt 与 name/requestable，缺逐项 revision、类型化引用和按名读取。
- `scope_management` 当前按完整目录 expectedRevision/expectedDigest 写入，不能直接复用为 App 来源写 RPC，其 USER 管理权限和字段所有权也不同。
- `oauth_client_provider.RuntimeConfiguration` 目前无 scriptBindings，RuntimeVersion 也无内容绑定比较证据。
- Auth OAuth 的 Grant.Scopes、Code.Scopes、Access.Scopes 和 Family.ScopeCeiling 当前均为名称集合，须加入不可扩大的内容绑定记录。当前单请求 ValidScopes 的32项上限与目录存储容量须分别处理。
- `script_distribution` 的现有 descriptor 已具备资源、精确版本、format 和 digest，可作为运行上下文的事实来源。来源同步消息只传描述符和证据，不传原文。

确认后的 API 工作包要同时给出名称/预算/摘要向量与错误 reason，并在统一 API revision 上对齐 App、Auth、Gateway 和实际消费端。内部来源方法不进入公开路由。仅在所属 UC 接受适用入口后扩展授权/执行消费接口。

联合验收至少覆盖以下跨服务顺序。

1. App 业务事务回滚不产生待办，来源提交后 Auth 故障可重试。Auth 提交成功丢响应，用原 ID 取得同一回执。
2. 资源 r12 先于 r11 到达，旧值不能倒退。r12 ACK 在 App 已变为 r13 时只能结清 r12 待办。
3. Resource r20、C2 先到后，仍可登记 C1 并让旧应用使用。C1、C2 使用独立内容 key，同资源同内容版本复用，不覆盖批准来源证据。
4. 平台停用与 App 文案/可用状态更新竞争，平台停用不被来源恢复覆盖。伪造来源、同 revision 异值、同 operationId 异参全部拒绝。
5. 按名32项、同步单聚合、脚本16项、总 scope32项、响应字节预算和目录超过32项分别验证。重复/缺失/损坏、跨次 snapshot 与缓存 revision 回退有明确结果。
6. 相同原文新版本/标签/文案复用同意，不同换行或BOM产生新绑定。不同资源相同digest不共享同意。
7. C1旧code/access/family不能因C2新同意扩权，切回C1按当前资格复用。不同应用/渠道/client的既有隔离和撤回epoch持续生效。
8. runtime返回绑定与批准依赖不符、来源未同步、未发布或暂停均失败关闭。App provider、Auth来源写和最终授权在各自事务边界无循环调用。
9. 创建与改稿仅通过类型化 Scope 声明保存普通权限和脚本选择。独立脚本写列表、裸脚本名称、跨组重复和资源版本错配均拒绝。送审与批准由同一声明派生精确依赖，反向引用和拒绝级联覆盖 required、optional 两组。Auth 从批准快照的名称和绑定投影核验实际版本。

## 审阅状态与依赖

已确认产品方向包括实际采用新内容才增量授权、同内容复用、跨资源不共享、脚本支持 required/optional，以及保留普通登录用户独立获取已发布正文。当前没有必须再次询问用户才能继续本草案的业务问题。

本次确认的方案包括首次送审登记资源、首次获批独立登记内容、资源与内容分别比较 sourceRevision、单聚合操作与固定请求摘要。Auth 在来源写入时合并 App 所属字段，管理员变更使用单项 expectedRevision。平台初始启用、来源状态派生、按资源撤回全部内容同意及预算值随所属 UC 进入实施与验证。

| 联合核对点 | 收敛方案与责任 |
| --- | --- |
| UC001/036 与 UC053 的 requestable/available | 区分受审声明和执行可用性。Auth owner 同步旧 enabled 单状态的扩展，保留待审引用及管理读取原语义 |
| 来源 CAS 与回执命名 | 来源仅按 sourceRevision/targetDigest 合并，管理员使用 expectedRevision。两聚合均 APPLIED/NO_CHANGE/SUPERSEDED，字段统一为 sourceRevision/targetDigest/resultRevision |
| 内容历史 | App 首次批准创建独立待办，Auth 独立键持久登记。资源高水位不得淘汰历史内容 |
| 应用版本写入 | App 与 Console 统一通过类型化 Scope 声明保存。审核与级联消费派生脚本依赖，Auth 消费批准快照的名称和精确绑定投影 |
| optional 与独立获取 | App/Auth UC 明确用户实际授权子集，Gateway/宿主执行方验证绑定。UC047 独立本人下载保留，不产生第三方同意 |
| 宿主和委托 | UC035 DRAFT、UC-GW-002 PROPOSED、Bridge 未交付。可信结果交付、策略扩展及执行字节核验须先审阅，再实施与联合验收 |

若既有 UC 正文仍描述旧行为，本轮实现按已接受的 2026-11-18 增量执行。表中各项的业务语义归相应 UC 所有，跨服务实现按本契约核对。
