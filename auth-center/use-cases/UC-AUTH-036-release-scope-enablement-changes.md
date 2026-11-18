# UC-AUTH-036：管理 Scope 定义与生命周期

状态：`ACCEPTED`

现行规则继续有效。2026-11-18 的[单项存储与来源同步增量](#proposed-item-scope-lifecycle)已于 2026-11-18 获用户批准，涉及的逐项存储和来源规则以该增量为准。

## 目标与范围

2026-10-26 用户接受简化方案并授权修订及实现：复用 UC021 完整平台管理员身份，提供 Auth 管理 API、目录版本检查、原子审计与操作结果查询。不建设独立发布身份、专用签名、双人审批、发布控制面或治理 UI；CLI 如将来需要，仅为正常管理 API 客户端，不获得 Mongo 写权限。

本 UC 统一拥有定义登记、同义文案修正、启停、新语义替代与退役，以及 BR-SCP-006–015。UC001 保持内部只读，不扩展 v1 投影。原文件路径保留，撤销编号不重分配。退役为长期 disabled，不引入不可逆 RETIRED 状态。目录 revision 不是 consent 版本，不改历史 G、不迁移旧凭据、不扩大 refresh ceiling。

UC014 同步接受待提交 consent 展示绑定修订；UC035 仍 DRAFT，宿主协议、Console UI、Gateway 路由部署与真实跨系统验收独立交付。本工作包不授权部署或迁移旧系统；commit/push 按用户后续明确授权单独执行，本批后续仅获本地 commit 授权，不含 push。

## 参与者与依赖

操作人为 ACTIVE USER，使用 audience=`iwut-auth-center` 的可信 USER JWS；每个读写及操作查询均在 Auth 一致性边界在线复核 UC021 完整管理员集合、accountRevision 和可信身份版本，复用 UC029 方式。不增加第五项权限，不将 auth.platform-admin.manage 拆成可单独授予的目录权限。拒绝 service/OAuth 身份、直接 Session、自报 actor 或仅有 Mongo 凭据。

依赖 UC001 持久目录、UC021/010 管理身份、UC014–019 授权交集及 UC028 提供方映射。基线 Auth `8b803db`、API `27c9743`、App `d3f510e` 已有目录/全局 Auth fence/管理员 gate，缺正式管理 API/CAS/回执/展示绑定。无新 App provider 依赖。

## 输入与输出

```text
GetManagedScopeCatalog {}
ManagedScopeCatalog { revision: Int64, generatedAt: Instant, digest: String, scopes: ScopeDefinition[] }
ScopeDefinition { name, label, description, kind, audience, profileField, profileValueType, enabled }
ChangeScopeCatalog {
  operationId: String       // canonical lowercase UUID v4，调用者生成
  expectedRevision: Int64   // 必填、正数
  expectedDigest: String    // Get 返回的完整目录 SHA-256，小写 hex
  reason: String           // trim 后 1..1024 UTF-8 bytes
  changes: ScopeChange[]   // 1..32 项，同一 name 不可重复
}
ScopeChange = REGISTER { definition: ScopeDefinition, contract: String, providerEvidence: String }
            | CORRECT_TEXT { name, label, description }
            | SET_ENABLED { name, enabled: Bool }
GetScopeCatalogOperation { operationId: String }
ScopeCatalogOperation {
  operationId, requestDigest, actorAuthId, reason,
  outcome: APPLIED | NO_CHANGE,
  baseRevision, resultRevision, resultGeneratedAt, resultDigest, occurredAt
}
```

REGISTER 不接受 profileValueType，它由真实 Profile 定义派生。contract 为 1..4096 UTF-8 bytes 不可变权限契约（动作、数据/资源范围、副作用），providerEvidence 为 1..1024 bytes 的设计/实现/测试引用，登记时持久保存；文案/启停不得改它。首批既有定义的原文案及稳定映射保存为系统初始基线，不伪造历史人工审核。

name 沿用既有语法；完整目录首版保持既有最多 32 项限制（含 disabled），不因永久占名偷偷解除。label/description 为 trim 后 1..256 / 1..4096 UTF-8 bytes。摘要显式编码全部内部稳定字段/文案/状态并按 name 排序，必须包含 json:"-" 的 profileValueType；revision/time 另作前置条件，不放入内容摘要。请求摘要包含可信 actor 与全部命令字段。

## API 契约

独立 package `auth_center.v1.scope_management`，service `ScopeManagementService`，HTTP/JSON 与 native gRPC：

| 方法 | Auth 内部路径 | 响应 |
| --- | --- | --- |
| GetManagedScopeCatalog | POST `/v1/scope-catalog:get` | 200，完整管理目录 |
| ChangeScopeCatalog | POST `/v1/scope-catalog:change` | 200，终局回执 |
| GetScopeCatalogOperation | POST `/v1/scope-catalog/operations:get` | 200，原回执 |

均为 SESSION 路由，Gateway 前缀 `/auth-center`，Auth 仅接受可信 USER JWS。精确 full method 鉴权，无 package wildcard，不扩展 UC001 service read 权限。Gateway 实际清单另交付。128 KiB 正文、严格 ProtoJSON、禁止 query/压缩、拒绝未知/重复/null/非法 enum/oneof/presence；UTC Timestamp、int64 字符串、no-store。可信 actor 有界读写限额缺省每分钟 60/10。

`AUTH_SCOPE_MANAGEMENT_ENABLED` 缺省 false，开启要求用户端点、可信用户验证、完整管理员能力及持久 OAuth manifest 可用；不允许硬编码开发目录充当管理目录。

## 主流程

1. 验证身份并限额，在线复核完整管理员后才读目录或回执。
2. 修改在全局 Auth 事务内先查 operationId；同 actor/同完整摘要恢复原结果，异参/异 actor 拒绝。
3. 比较当前完整目录 revision/digest；陈旧请求即使目标碰巧相同仍冲突。
4. 应用严格类型化批次，验证全部生命周期、提供方与运行约束；任一失败全部拒绝。
5. 变化时目录 revision 增加一次，generatedAt 为服务端 UTC（Mongo 毫秒精度）；目录/审计/契约依据/回执同事务提交。no-op 保存一次 NO_CHANGE 回执及审计，不改目录版本/时间。
6. 确认提交才返回成功。提交未知返回不可用，使用原编号查询，不换编号自动重做；新动作先读取当前目录。

## 业务规则

<a id="br-scp-006"></a>
### BR-SCP-006：管理员管理与最小权限

所有方法复用 UC021/UC029 当前完整管理员在线复核；撤权/禁用后的旧 JWS 不可继续读写。无独立发布身份、双人审批、权限扩容、App/Console service 写权或 OAuth 运维 scope。actor 只来自可信 context。

跨应用修改需 reason。管理员审核文案同义与提供方依据，机器不能证明自然语言同义或代码不越权。登记/文案/启停分型，同名不混用，不提供任意 patch。明确创建并启用可同批，但须同时通过两类门禁。

<a id="br-scp-007"></a>
### BR-SCP-007：目录 CAS、no-op 与原子提交

复用全局 Auth 事务 fence，先原回执再 CAS；两个基于同版本的不同操作即使改不同项也不自动合并。陈旧 no-op 冲突，revision 正 int64、检查溢出。非 no-op 仅增加一次版本，同值不改版本/时间。

目录、不可变审计、契约登记与回执同事务；审计失败回滚。重放不增 revision/审计；后续目录改变不影响原回执，但原结果不证明仍是当前状态。事务重试重新验证管理员及前置条件。

<a id="br-scp-008"></a>
### BR-SCP-008：可核验审计与未知写结果

独立 Auth-owned append-only 审计/回执保存 actorAuthId、operationId、请求摘要、reason、逐项前后定义、base/result revision、resultGeneratedAt/resultDigest、occurredAt；不含凭据/邮箱/用户资料。首版不自动清理，不建归档或永久墓碑；唯一索引占用 operationId，保留期间不可复用。未来清理需先定义恢复/重试期限，不擅加 TTL。

超时/未知提交返回不可用，不称成功或确定失败。结果读 NOT_FOUND 仅表示该检查点未见回执，不保证在途事务不会提交；保留原编号查询，不换编号盲重做。同原编号/请求可恢复，但仍检查当前管理员资格。冲突/非法请求不占用编号；仅 APPLIED/NO_CHANGE 是已提交终局结果。

<a id="br-scp-009"></a>
### BR-SCP-009：启动旁路关闭与前向补偿

manifest 改为已交付提供方清单，不能重启覆盖 live enabled/文案。全新系统仅在从未初始化时按审核 manifest 幂等 provision 基线，在同一全局事务写目录/系统基线审计/持久初始化标记。已有目录只读验证，绝不 SeedCatalog 更新；初始化后缺失/损坏拒绝启动，不静默重建，不迁移旧系统。

启动验证持久定义与本实例清单的 stable name/kind/audience/profile 映射/类型匹配；缺处理方则不 ready。数据库文案/启停为权威，不与初始值强行一致；清单新项不自动注册，持久目录允许是清单子集。首次 route/profile/storage/resource-ready 约束先纯验证，后 provision，避免先写库后启动失败。

REGISTER 只允许本实例真实已交付清单的精确定义，不接受任意 RESOURCE audience 自报；profile 来自真实字段目录。结果必须满足当前 UC030 storage.read/write 和所有 resource routes 约束；导致重启不一致的停用拒绝，解除依赖需独立组合交付。首次隔离验收可选 email，避开必需 storage/route scopes。

全部副本使用一致提供方清单，正式变更前撤除旧 SeedCatalog writer 是部署门禁，不声称本次已替运营者完成。恢复用最新 revision/新编号前向操作，不回滚数据库或 generatedAt；旧二进制回滚不获得目录写权。

<a id="br-scp-010"></a>
### BR-SCP-010：消费边界与既有授权规则引用

目录权威/完整投影/enabled/requestable/稳定名引用 [BR-SCP-001–005](UC-AUTH-001-get-scope-catalog-snapshot.md#业务规则)。实际权限仍按 [UC014/BR-OAU-002](UC-AUTH-014-authorize-application.md#br-oau-002)、UC015–019 与 UC028 的 token.scopes∩G∩D∩C；本 UC 不改 G/revocationEpoch，不恢复过期/撤销材料。

App 只消费 UC001 name/requestable/revision/generatedAt；缓存窗口由 [App ADR001](../../app-center/adr/ADR-001-scope-catalog-cache.md#第一阶段缓存) 拥有（当前缺省 5m），无广播或跨库原子承诺。Auth 当前检查不等待 App TTL。

<a id="br-scp-011"></a>
### BR-SCP-011：已登记 Scope 的稳定权限契约

首次登记永久占名，动作/数据与资源边界/kind/audience/字段映射类型/副作用固定。扩大或缩小契约、更换意义须新 name，不借 description/handler 重构/返回更多字段绕过。内部重构、修复越契约披露保持原契约；用户资料值变化或既有年级计算不是定义变化。

REGISTER 的 contract/providerEvidence 不可变；系统基线保留原定义来源，不补造人工审核。机器固定 stable metadata 与登记依据，管理员按设计/测试判断同义与真实实现匹配，摘要不证明行为正确。

<a id="br-scp-012"></a>
### BR-SCP-012：定义登记与启用门禁

新项需名称未占用、契约完整、真实提供方及越权拒绝依据；disabled 也不跳过。name 不生成能力。openid/email/offline_access/campus.whut 保留名遵守原协议/校园用例，不允许通用重新定义。

资料一字段一 Scope、精确 profile.<fieldKey>，固定真实类型，引用 [UC028/BR-UPF-012](UC-AUTH-028-disclose-user-profile-to-applications.md#br-upf-012) 与 [UC005/BR-UPF-002](UC-AUTH-005-edit-own-user-profile.md#br-upf-002)。不得 .v2 别名映射旧字段。RESOURCE 须有本部署清单和资源约束，不靠 readiness 布尔或示例路由造能力。

同名 REGISTER 即使同值也拒绝。CORRECT_TEXT 仅 label/description，SET_ENABLED 仅 enabled，未知名拒绝。删除、重命名、kind/audience/field/type/contract 修改与独立 requestable 写入无入口。

<a id="br-scp-013"></a>
### BR-SCP-013：文案修正与同意展示一致性

同义文案修正保存前后值/原因，不改 G/grant revision/epoch/token，不让所有用户重同意，不把不可解释旧文案修成更广权限。

待提交 consent 绑定实际请求 R 的定义/文案摘要及展示凭证。View 生成新不可猜 presentation 标识并保存证据；Confirm 提交页面标识，最终事务同时校验保存标识、当前 R 定义摘要、Session/CSRF/App/grant。相关变化返回既有 interaction_changed，显式重读后确认；无关 Scope 变化不冲突。另一标签页 View 后旧表单不能借最新服务器快照通过。

审计保存实际展示证据及明确确认/复用历史同意来源，不含资料值，不给旧 grant 批量补历史快照。UC014 同步接受；UC035 引用共享规则但仍 DRAFT、不实现宿主协议。旧无证据交互须重新 View；静默复用 G 仍按原 prompt 规则，不凭空新增权限。

<a id="br-scp-014"></a>
### BR-SCP-014：新语义替代与重新授权

新语义新 name，替代关系仅说明，不参与授权匹配，禁 alias/前缀/superset/old→new 推导。App 新 Version 明确声明审核，用户 UC014 同意新项。旧 G/code/token/family 不获得新项；后来同意也不扩大旧 family ceiling。

兼容期可同启旧新定义，各自提供原契约；期限由实际提供方决定，无默认自动迁移。不改账号/pairwise sub/渠道边界。

<a id="br-scp-015"></a>
### BR-SCP-015：停用、退役与删除边界

暂停/退役均 enabled=false，完整投影保留旧定义/name，requestable=false；无不可逆状态或仅旧应用的第二开关。风险阻断无需等全部 App 迁移。停用不删 G/审计/资料/KV，不追回已披露数据。

恢复仅同契约，经新 revision 操作，不复活过期/撤销材料。未来若要不可恢复退役，另审写约束，不偷偷增加第二授权状态。

## 错误语义与运行约束

身份错误沿用 trusted-identity-v1。当前无完整管理资格 SCOPE_MANAGEMENT_FORBIDDEN（403/PERMISSION_DENIED）；非法输入 INVALID_SCOPE_MANAGEMENT_REQUEST（400/INVALID_ARGUMENT）；前置条件过期 SCOPE_CATALOG_CONFLICT（409/ABORTED）；ID 异参 SCOPE_OPERATION_CONFLICT（409/ABORTED）；回执不存在 SCOPE_OPERATION_NOT_FOUND（404/NOT_FOUND）；生命周期/提供方/依赖门禁 SCOPE_CHANGE_BLOCKED（409/FAILED_PRECONDITION）；版本耗尽 SCOPE_CATALOG_REVISION_EXHAUSTED（409/FAILED_PRECONDITION）；限流 SCOPE_MANAGEMENT_RATE_LIMITED（429/RESOURCE_EXHAUSTED）；数据损坏/存储故障/提交未知 SCOPE_MANAGEMENT_UNAVAILABLE（503/UNAVAILABLE）。不回显凭据或底层错误；开关关闭不恢复旧旁路。

## 验收与交付边界

1. 真实 USER JWS/full admin 读写/查询，普通/部分 bundle/Reviewer/Developer/service/OAuth/错误 audience/撤权旧 JWS/禁用均拒绝；撤权与变更 fence 竞争。
2. 类型限字段、未知/重复/删名/改义/改映射、未交付 provider、profile 别名/类型、保留名与容量边界；登记不自动提供能力。
3. 并发 CAS、陈旧 no-op、同值 no-op、同 ID重放/异参/异 actor、溢出、审计失败回滚、未知结果查询。完整目录/审计/回执原子，不靠退出码推断。
4. 首次基线唯一；重启不改文案/启停，清单新增不自动登记；目录丢失损坏失败关闭；写前 route/storage 验证，依赖项停用拒绝。生产不得保留旧更新旁路。
5. 真实 Mongo/生产 Wire/生成 HTTP+gRPC client 覆盖 UC001 与 OAuth 启停恢复；G/epoch/sub 不变，新名不扩旧 token/refresh。
6. consent 相关/无关文案变更、两标签页、无 presentation、grant/撤销竞争、明确同意/复用审计、回滚。
7. make check/race/真实 Mongo，独立 API 生成一致、brief/registry 静态检查。Gateway/Console 真正跨系统验收另跟踪，不将低层测试冒充真实 UI 证据。

后续 App/Console 联合验收保持：隔离环境通过正式 API 创建含实际 email 等 Scope 的待审 Version，真实审核详情加载后管理 API 停用，取回执/UC001 新快照，等待真实 App TTL/刷新证据，APPROVE 应 InvalidApplicationScope 且 Review PENDING。新编号/revision 恢复，显式重读确认再 APPROVE；独立 Review 验证停用期间人工 REJECT。不直改库/伪造快照/假定一次 sleep 证明全副本刷新；目录不可用、owner 失格、策略错误分别验证。Console 专用工作树本轮不改。

<a id="auth-036-verification"></a>
## 验证记录

2026-10-26 交付 Auth `bddd98f`，固定 API `6fea3db`。该批次的 Scope 生命周期与 consent 专项、真实 Mongo 新增用例和独立生产 Wire 回归均通过。同批全仓真实 Mongo/race 有两个旧邮箱和身份用例失败，相关专项后续复验通过。失败原因及验证覆盖见[固定版本的交付记录](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/UC-AUTH-036-readiness.md)。

`AUTH_SCOPE_MANAGEMENT_ENABLED` 默认关闭。启用前需要各副本的提供方清单一致，并撤除旧的 SeedCatalog 写入路径。App 缓存刷新和 Console 实际审核按各自的联合验收记录核对。

<a id="proposed-item-scope-lifecycle"></a>
## 单项存储与来源同步增量（2026-11-18，ACCEPTED）

本节修订现行 BR-SCP-006–012、014–015 的全目录写入、提供方登记及来源边界。静态定义和完整管理员管理的现行设计保留。用户已于 2026-11-18 批准本轮设计并授权实施。App/Auth 后端完成并验证后，统一对齐 API，再推进 Gateway 和前端联调。读方式由 [UC001 增量](UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)拥有，授权绑定由 [UC014 增量](UC-AUTH-014-authorize-application.md#proposed-script-content-consent)拥有。

跨服务消息、字段名和预算按[脚本来源与内容授权契约](../../platform/contracts/script-scope-content-authorization-v1.md)共同遵循，业务规则以各所属 UC 为准。

### 单项数据和并发控制

Auth 以唯一 name 独立存储定义、正 int64 revision、updatedAt、平台启停、不可变契约与提供方证据。一次修改只携带该项的 `expectedRevision`，不再要求完整目录 revision/digest。新建以 `expectedRevision=0` 明确表示预期不存在，成功从 1 开始，已有项必须提交正 revision。不同名称独立裁决，相同项陈旧版本即使目标碰巧相同也冲突。存储层的事务写竞争可重试，不能据此把其他名称变化当作本项业务冲突。版本溢出拒绝，不回绕。

新增单项命令与单项读取，沿用类型化 REGISTER/CORRECT_TEXT/SET_ENABLED、reason、operationId 和原子审计/回执。管理员仍须在线复核 UC021 完整集合。现行全目录接口在共同切换前保留原语义，动态登记启用时撤除其覆盖写权，避免与单项 writer 并存。管理列表改用 UC001 增量规定的分页，单次操作不扫描或重写全部定义。

定义、不可变审计和终局回执在同一 Auth 事务提交，原编号同身份同完整请求恢复原结果，异参/异身份冲突。回执先于当前 CAS 检查，超时未知继续查询原编号。APPLIED 增加本项 revision，NO_CHANGE 保存回执与审计但不改变本项 revision/updatedAt。保留现行审计保留及不可复用编号规则。全目录摘要不再担任单项写入依赖。

当前代码基线 Auth `b593b07` 的 `AuthenticationRepository.WithAuthTransaction` 会写同一 `auth_runtime` 中 `_id=authentication` 的 fence，Scope 管理和 `OAuthRepository.Transaction` 都复用该事务边界。增量继续保留必要的本地授权/撤销/平台停用序列，事务重试重新检查当前权威项。单项存储与 CAS 消除无关项的业务前置条件冲突，并减少整目录读取/改写，仍可能在全局 fence 上产生存储写竞争与重试。本轮不要求拆分认证事务或承诺完全并行吞吐，联合验收记录来源更新与 OAuth 并发时的等待、重试及延迟，再决定后续优化。按名只读 snapshot 无需借分页扫描取得该写 fence。

### App 来源所有权与动态提供方

脚本定义的稳定 name 为 `script.<canonical lowercase 脚本资源UUID>`，另持久保存结构化 `resourceRef=SCRIPT_RESOURCE{resourceId}` 和验签得到的 sourceServiceId。资源类型为脚本资源，服务身份唯一绑定 App。name 是精确匹配标识，资源归属以结构化绑定校验，同名、跨资源或跨服务重绑均拒绝。人类 actor、开发者、用户 OAuth token 和客户端自报资源都不能取得来源写权。

App 负责脚本资源/版本、审核/发布/暂停事实和来源展示字段，Auth 负责权威定义、管理员停用、用户同意与运行授权。为 App 注册一个精确受控的脚本提供方模板，限定固定权限契约、kind、audience、资源类型、允许来源字段及运行核验方。具体线格式由平台契约确定。模板需与 App 真实脚本 provider/内容访问实现联合验收，不为每个脚本修改启动 manifest，也不允许服务自报任意 audience/kind/profile 映射。

脚本统一采用 RESOURCE 定义，固定契约为访问本资源中用户同意的精确受审内容，资源绑定由 resourceRef 表达。新脚本内容通过 UC014 的内容绑定处理，不通过重命名 Scope 表达。静态权限的语义变更继续遵守 BR-SCP-011/014，新内容绑定规则仅适用于该明确类型。执行格式和原文摘要同属内容身份，不能用脚本名称/说明变更把旧内容同意转成新内容同意。

应用声明沿 [UC014 增量的唯一输入规则](UC-AUTH-014-authorize-application.md#proposed-script-content-consent)扩展为类型化 Scope，脚本项携带稳定名称及资源/精确版本引用并归入 required/optional。App 从同一受审声明派生 scriptReferences、审核快照和反向依赖，Auth 消费其可信 provider 投影。来源登记只建立可声明的权威定义，不替用户或应用选择脚本版本，不形成另一份可编辑的应用脚本关联列表。

平台管理员独立维护 `platformEnabled`，App 只维护来源字段、`sourceRequestable` 与 `sourceAvailable`。首次成功送审后可声明，资源 AVAILABLE 且至少一个版本曾发布时来源可运行。为脚本来源项派生 `requestable = platformEnabled && sourceRequestable` 与 `available = platformEnabled && sourceAvailable`，这是对现行 BR-SCP-004 单一投影的显式增量，静态 Scope 保持原规则。来源派生及暂停门禁引用 [App UC053](../../app-center/use-cases/UC-APP-053-synchronize-script-scope-source.md)。两者都不单独证明某精确版本的批准/曾发布或用户同意。

新来源的 platformEnabled 按已审核提供方模板初始化为 true，App 后续同步永不写该字段。管理员停用与来源更新并发时以 Auth 单项事务及 revision 排序，App 不能覆盖平台停用，也不能通过重登记绕过。平台恢复后仍须来源和当前上下文成立。管理员对来源项仅维护平台启停，来源文案仍由 App 同步，不经 CORRECT_TEXT 越所有权覆盖。

### 持久待办与内部同步

内部方法沿平台草案命名为 `ApplyScopeSourceState`，每次 operation 只更新一个 RESOURCE_STATE 或 CONTENT_REGISTRATION 类型化聚合，包含结构化资源绑定、正 sourceRevision 和来源字段的完整目标状态。请求携带唯一 operationId，Auth 在同一事务提交该聚合、审计和回执。RESOURCE_STATE 的 sourceRevision 承担来源并发控制，单项管理员命令继续使用 expectedRevision。不发送脚本正文，不让 Auth 保存 App 全部历史版本列表。原文/格式/审核/发布证据由当前 App 授权上下文按精确依赖提供。来源 revision 对一个稳定绑定单调递增，不因 worker 重试或进程重启重置。

此处完整目标的聚合边界仅为资源级来源字段，包括展示元数据、sourceRequestable 和 sourceAvailable，不包含历史精确内容集合。Auth 另存不可变 `ScriptContentBinding`，唯一键为 `(sourceServiceId, resourceRef, contentFormat, contentDigest)`，保存首次受审内容依据与登记时间。该记录不保存正文，也不把 scope 指向一个可覆盖的“最新 digest”。多个历史内容可以同时存在，App 当前运行 provider 仍须逐次核对实际 versionId 的审核、发布和资源状态。

App 在每次脚本 APPROVED 的同一事务内保存内容依据与独立的内容登记待办，经同一内部操作的 CONTENT_REGISTRATION 分支登记。命令使用自身 operationId、稳定资源绑定、原文 format/digest/byteLength 和首次批准 versionId/review 决定依据。每个内容 key 的 sourceRevision 固定从 1 登记，不能与资源状态或其他内容 key 的版本比较。Auth 校验服务身份、既有来源绑定和提供方，再原子保存不可变内容记录、审计和回执。同资源同内容的后继版本复用本地已保存的首次内容登记目标和证据，不以新 versionId 替换首次登记依据。同 key 同 revision 异目标必须报冲突，新版本自身的批准事实仍由 App provider 验证。内容格式/digest/资源绑定字段一经登记不可改变。

内容登记独立于资源 sourceRevision 排序，不以资源最新 sourceRevision 丢弃较旧审批事件，也不把某版本未列在最近来源目标中解释为删除。尚未建立来源定义则保留内容待办重试。即使内容 A 的登记晚于 B 或晚于资源暂停同步，仍可登记 A 的不可变身份，但暂停状态继续阻断其授权。App 只有在当前资源来源确认且目标精确内容身份已登记时，才可确认相关执行链路具备同步条件。内容登记接口同样只向受控 App 服务开放，独立限流与有界重试，不开放任意来源的批量内容导入。

App 在自己的同一事务内保存来源变更、sourceRevision 和持久待办，再由 worker 以精确 allowlist 服务身份调用 Auth 内部 native gRPC。跨服务调用在本地事务之外进行，复用现有可信服务身份、持久任务租约和有界重试机制。操作结果通过内部 GetScopeSourceOperation 查询。来源同步不开放 HTTP/Gateway/gRPC-Web，不扩展普通管理员的来源代写权限。服务只获登记该模板、读取自己绑定及查询自己操作结果的权限，其他 Auth 能力仍须既有授权。

Auth 在同一事务内依次校验当前服务资格与绑定、已有 operationId、该来源聚合版本与目标字段，并在当前单项 revision 上原子合并 App-owned 字段，再提交定义、来源快照、审计和回执。回执包含 aggregateKey、requestedSourceRevision/requestedTargetDigest、已接纳的 sourceRevision/targetDigest、resultRevision 和 outcome（APPLIED/NO_CHANGE/SUPERSEDED），RESOURCE_STATE 的 resultRevision 表示本项 Auth revision，CONTENT_REGISTRATION 表示该不可变内容记录 revision，不混用为资源来源确认。不能只返回目录版本或笼统成功。来源目标摘要包含全部 App-owned 字段及绑定，平台启停不计入来源摘要。

- sourceRevision 小于当前值返回确定的 SUPERSEDED 回执，不覆盖较新来源，不把该回执标为当前目标已确认。
- sourceRevision 相同且完整目标摘要相同返回 NO_CHANGE，可确认该来源版本；即使平台后来改变也不改其状态。
- sourceRevision 相同但内容不同返回 SOURCE_REVISION_CONFLICT，停止自动重试并暴露不变量错误。
- RESOURCE_STATE 的 sourceRevision 更大时，在本项当前 revision 上提交新的来源状态并递增本项 revision，保留全部平台字段。事务内单项写竞争由存储重试并重新核验，不能要求 App 用来源字段覆盖平台状态。此前已提交或提交未知的请求必须先查原编号，改变请求字段使用新 operationId，不能改写同编号摘要。

不同 operationId 下的同来源版本/同目标仍只落一次来源变更，永久唯一的来源绑定防止重试重新建名。管理员动作更新本项 revision 而不推进 sourceRevision。Auth 收到恢复备份后的较旧来源时不能据此回退。

App 记录的同步确认必须绑定本项 sourceRevision 和目标摘要。worker 只能 CAS 确认与回执完全一致的本地目标，旧回执不得把后继变更置为已同步。较旧待办被最新完整目标取代时保留可核验处理结果，确定旧请求提交状态后再结束其重试。原编号 NOT_FOUND 不证明在途请求不会提交，按现行未知结果规则查询或重放原请求。

### 重试、对账与恢复

暂时不可用、超时和未知提交采用有界退避与租约重试，失败保留持久待办及可见状态。绑定冲突、同来源版本异内容和非法提供方停止该项自动提交并报警。待办扫描、回执查询和按来源对账均有界，分页规则见 UC001 增量。后台周期对账只比较 App 来源版本/目标摘要与 Auth 接纳值，再通过同一正式接口修复，不能直接更新 Auth 数据库或管理员启停。

Auth 缺少合法来源定义时，App 可从持久来源事实重建完整目标和待办。Auth 比 App 具有更大 sourceRevision，或相同版本不同摘要时，视为恢复/事实冲突，不能自动抬高版本覆盖。必须核实双方持久事实并形成新的合法前向来源变更。停用项永久占名，故障不触发删除或重用资源绑定。

### 登记时机与业务门禁采用

统筹选择首次脚本成功送审时在 App 事务内创建绑定和同步待办，资源创建和仅私有 DRAFT 阶段不向 Auth 披露。sourceRequestable 允许受审声明，不以尚未发布阻断同批待审应用引用。sourceAvailable 在资源 AVAILABLE 且存在曾发布版本时成立，不跟随 head。暂停不删除 sourceRequestable，准备/送审/人工审核仍按 App UC048 的现行规则，平台停用后的新批准仍受当前 Scope 校验约束。管理读取继续按作者/审核员原职责。来源登记不等于脚本批准或用户授权，某精确版本的受审/批准/曾发布资格继续由 App 的 [UC048](../../app-center/use-cases/UC-APP-048-manage-application-script-dependencies.md) 和 [UC047](../../app-center/use-cases/UC-APP-047-resolve-application-script-content.md) 拥有。

审核批准和脚本发布先保留 App 本地终态，来源确认单独表示为待同步/已同步，不让网络丢响应回滚已经确定的人工决定。应用批准须先满足脚本审核依赖，再按名确认相应 Scope 的当前来源与可申请状态，故障保留待审。应用发布依 App UC047 校验全部声明事实。启动/OAuth 上下文/实际应用内容访问须确认所需来源版本、精确内容登记与可用状态，required 未就绪时失败关闭。optional 未同意或正常不可用时不获执行资格，不因此拒绝整个应用授权，关系损坏仍失败关闭。不能靠“任务已入队”授予执行资格。没有相关脚本的应用不受其他资源待办阻塞。

暂停先在 App 同一事务提交本地阻断事实、sourceRevision 和待办，本地内容/运行查询立即按现行门禁拒绝。Auth 重新读取 App provider 时会看到该阻断，已取得 snapshot 和短期委托仍受共享协议的 5 秒有效期与 1 秒时钟容差约束。恢复先保持受控不可用，待本次来源确认及全部现行资格满足后再允许运行。Auth 平台停用立即阻断其在线授权，不等待 App 正缓存过期。跨库无原子生效承诺，已返回正文、已签短期委托及已离线缓存内容的边界需在联合契约中明确。

用户已确认保留 UC047 面向普通登录用户的已发布脚本独立获取，仍按本人身份与现行批准/曾发布/AVAILABLE 门禁执行，不产生对任何第三方应用的同意。作者/审核员按原职责读取。四个现行 Session 内容/清单接口不自动改成 Bearer，新增的应用执行授权另沿专用受控链路及官方宿主门禁核验精确内容，见 UC014 增量。宿主在第三方应用上下文中不能把独立 Session 下载或本地缓存伪装成该应用的授权。

### 设计依赖与增量验收

App 同步/审核/发布门禁和独立分发调整、平台来源契约/服务权限/路由、App 授权 provider 的精确内容描述符、Auth UC014–019 凭据绑定，以及 Console 同步状态与授权展示须共同闭合。UC035 现行宿主交互协议仍待接受，不能仅完成目录存储就宣称脚本用户授权链路可用。本轮设计已确认并更新 brief，先交付并验证 App/Auth 后端，再统一发布 API 修订及推进消费者接入。

- 超过 32 项正常登记与按名读取，不同项并发不产生目录 CAS 冲突，同项竞争只成功一个。
- 来源/审计/回执部分失败全部回滚，丢响应与重启继续原操作，较旧来源永不覆盖新来源。
- 服务伪造资源绑定/越来源读取/同版本异内容拒绝，平台停用与来源更新/恢复并发不被覆盖。
- 旧回执不能确认新待办，周期对账发现缺项并通过正式接口收敛，恢复冲突不自动覆盖。
- 首次送审、审核后待同步、暂停先阻断、恢复待确认与 App 真实 provider 联验，故障不产生可运行结果。
- 内容变化、同内容跨版本及旧凭据边界按 UC014 增量联合验收，独立获取与应用上下文执行两条路径分别验收。

## 变更记录

- 2026-10-26：合并生命周期与启停，保留 BR-SCP-006–015，撤销重复用例编号。
- 2026-10-26：用户接受管理员 API 简化并授权设计及实现；ACCEPTED，脚本 brief 后实施。设计接受不等于后端完成或生产启用。
- 2026-11-18：接受本轮单项存储/CAS、App 来源待办同步、平台独立停用及动态脚本交付门禁。
