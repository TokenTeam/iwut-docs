<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-AUTH-041 --spec tools/brief-specs/UC-AUTH-041.json -->
# Brief — UC-AUTH-041：管理审核历史只读权限

> **非权威派生制品。** 本文由脚本从 `docs/auth-center/` 抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-AUTH-041` 管理审核历史只读权限 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | — |
| 外部引用 BR | `BR-IDN-002`（来自 `UC-AUTH-010`） |
| ADR | —（未在 spec 中声明） |
| 配套查询 | `auth-center/query-contracts/profile-review-decision-actor-handles.md`、`auth-center/query-contracts/review-history-access.md` |

## 遇到 brief 未覆盖的问题

本 brief 刻意不覆盖全部设计。按以下顺序处理，**不要自行发明业务行为**：

1. 先在 §未纳入本 brief 的源小节 找标题，命中则按锚点查阅对应源文件。
2. 仍无法确定，或发现两条权威规则冲突：**停止受影响的实现**，产出一条结构化 gap：

   ```text
   blocked: true
   authority: <BR-*/UC-*/ADR-* 的权威位置>
   conflict: <一句话描述歧义或冲突>
   options: <可选方案>
   suggested: <建议方案>
   ```

3. gap 由设计任务（读全量概述文档的那个角色）解决并更新权威正文后，重新生成本 brief，再继续实现。

## 用例正文

### 权限边界

三类历史读权限分别授予。审核者用现有精确审核权限读取自己作出的决定。完整平台管理员可负责授撤新权限，其管理资格不自动授予任何类型的历史读取。

| 类型 | 现有审核及「我的决定」 | 「全部已审核」独立只读权限 | 本次状态 |
| --- | --- | --- | --- |
| 应用资料 | `app.profile.review` | `app.profile.review.history.read` | ACCEPTED |
| 应用版本 | `app.version.review` | `app.version.review.history.read` | DRAFT |
| 脚本版本 | `app.script.review` | `app.script.review.history.read` | DRAFT |

「我的决定」以可信 USER JWS 的 Auth ID 匹配 App 保存的实际决定人。完整历史允许读取对应类型的决定历史。历史权限单独持有时可打开该类型的「已审核／全部已审核」，无待审队列、审核决定、发布、暂停或恢复能力。两种权限可叠加，各类型分别精确匹配。不自动向现有审核者、管理员、Developer、资源所有者或 SYSTEM 授予历史权限。三个 ID 属于 Auth 管理的人员权限，不加入 OAuth Scope Catalog、应用 consent、系统调用权限或公开 OAuth 凭据。

### 管理与签发

现有 [UC040](../use-cases/UC-AUTH-040-manage-application-permissions.md) 管理五项应用权限，[UC038](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md) 管理四项脚本权限。两套 Get/Manage 的 allowlist、响应和授予门槛沿各自契约。新增独立目标查询与单项授撤，首版只接受 `app.profile.review.history.read`。完整管理员可经管理 API 授撤。人员治理页面、UC039 人员表计数与分组继续沿原契约。

复用 UC040 的账号与授权记录分离原则。管理者由面向 Auth 的 USER JWS 提供 `auth.platform-admin.manage`，同事务在线核对当前 ACTIVE、账号代际、管理员 bootstrap 标记与完整管理集合。目标为合法 ACTIVE 或 DISABLED USER，无邮箱或恢复就绪门槛。禁用仅令有效状态为 false，关闭和 SYSTEM 均排除。每次授予或撤销一项，复用 `auth_principals.permissions`、共享 `permissionRevision` CAS 与 `auth_permission_audit_events`。不同入口竞争同一版本至多一项成功，审计失败回滚。旧记录按现有规则读取，无需新增集合、回填或隐式迁移。

[UC010 / BR-IDN-002](../use-cases/UC-AUTH-010-issue-user-identity-from-session.md#br-idn-002) 仅向 `iwut-app-center` 精确投影当前显式授予的资料历史权限。Auth audience 保留管理能力投影，Console 用独立的本人最小查询读取资料审核和资料历史两项。禁用、关闭或过时 Session 无法换发新身份，撤权后开始的新签发不含该项。App 继续使用原短期 JWS 的 exp 与验签容差。

### App、Gateway 与 Console 依赖

- App 负责决定历史的权威记录、实际决定人、终态与历史最小投影。本期接入 [UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md)，每次列表、续页、历史详情均重新按模式鉴权。旧待审和审核详情入口继续以原审核权和业务规则为准。版本和脚本的待审设计分别关联 [UC-APP-030](../../app-center/use-cases/UC-APP-030-query-application-version-reviews.md) 和 [UC-APP-045](../../app-center/use-cases/UC-APP-045-query-script-management-and-reviews.md)。
- Gateway 需要两类精确 SESSION 路由。Auth 管理与本人发现换发 Auth audience，App 历史查询换发 App audience。仅在相应 Admin Console surface 接入，继续清除外部自报的内部身份材料。
- Console 用一次本人读取决定资料审核页面和模式的可见性，支持仅持历史权限的用户进入已审核页面。App 服务端授权决定数据能否访问。最小接口、权限矩阵及失败语义见[审核历史访问契约](../query-contracts/review-history-access.md)。

### 验收

- 资料审核覆盖审核-only、历史-only、两者兼有、全无和仅完整管理员。验证版本与脚本候选历史 ID 不参与本轮管理、发现和签发，以及旧待审详情、决定写入及 OAuth 路径隔离。
- 覆盖授予禁用目标后的无效性、恢复并重新登录后的精确签发、撤销、旧签发边界、与 UC040／UC038 的 CAS 竞争、审计回滚及旧响应严格解码。
- App 对自己作出的决定使用可信 Auth ID，核验其他审核者、无决定人历史、跨模式／账号游标重放和退出权限后的续页及详情。历史详情覆盖执行权限为零的只读调用者。
- 启用专项联验时可以新建一个专用本地模拟账号，只显式授予资料审核历史权。测试平台管理员、旧审核者及已有样本沿原权限；默认管理员不因联验获得读权。

### 资料审核决定人展示

<a id="profile-review-actor-handles"></a>

状态：`ACCEPTED`（2026-12-01，资料审核历史列表和详情）。

[UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md) 的资料审核历史列表和历史详情优先展示实际决定人的开发者 ID，缺省时展示历史原有 Auth ID。App 保存并按原 Auth ID 鉴别实际决定人；模式权限、历史筛选、排序和翻页继续以 App 的权威事实为准。显示使用当前有效的 handle 占用，允许旧决定在决定人补设 handle 后改用该值。写入历史仍只使用原决定归因。

Auth 只向可信 App 服务提供有界的精确批量投影。依 [UC013 的归属与补设规则](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011)验证归属，以 [UC022](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md) 与 [UC025 的关闭清理规则](../use-cases/UC-AUTH-025-close-own-account.md#br-acc-012)区分禁用和关闭。合法 ACTIVE 或 DISABLED USER 的有效占用可供历史展示。已关闭主体、SYSTEM、不存在和无 handle 均只返回缺省；关闭墓碑保留的 handle 不投影。资格暂停或退出仍保留的合法占用可展示，展示不赋予开发者资格或任何审核权。

App 在服务端完成 `MINE`／`ALL` 鉴权和取页后，从实际决定取决定人，去重后至多发起一次调用。App、Auth 及 Proto 的边界、缺省与故障行为、兼容部署和专项验收见[决定人开发者 ID 查询契约](../query-contracts/profile-review-decision-actor-handles.md)。

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-AUTH-010`

<!-- 权威位置: use-cases/UC-AUTH-010-issue-user-identity-from-session.md#br-idn-002 -->
### BR-IDN-002：权威能力与 audience 投影

Auth 从 `auth_principals` 读取当前能力，不能信任 Session 创建时的能力副本、Gateway 传入的 claims 或客户端标签。`permissions` 必须是唯一字符串集合，permissionRevision 为正 int64；不合法的权威记录按不可用拒绝，不静默修复或忽略损坏权限。

每个 audience 配置可披露的 permission 集合及是否披露 developerStatus；签发权限为当前集合与 audience 集合的交集，稳定排序。首批最小策略：

| audience | 可披露权限 | Developer 状态 |
| --- | --- | --- |
| `iwut-app-center` | `app.application.restore`、`app.application.search`、`app.application.suspend`、`app.profile.review`、`app.profile.review.history.read`、`app.script.publish`、`app.script.restore`、`app.script.review`、`app.script.suspend`、`app.version.review` | 有合法非 null 状态时携带 |
| `iwut-auth-center` | UC021/BR-ADM-001 固定四项管理权限 | 不携带 |

普通 USER 的 developerStatus 为 null 时省略该 claim，仍可签发合法用户身份；当前支持的非 null 状态见 [BR-DEV-004](../use-cases/UC-AUTH-002-batch-get-developer-statuses.md#br-dev-004)。permissions 始终输出数组，允许为空，不自动推导管理员或 Reviewer 权限。

两项应用审核权限均来自 UC004 的独立显式 grant；不能从管理权限、Developer 状态或另一项审核权限推导。向 App 签发时保留精确值并稳定排序，只拥有其中一项时只签该项；不向 App 披露任何管理权限，不向 Auth audience 披露应用审核权限。

这只是允许 token 携带哪些能力，不表示调用者已获准执行目标业务。UC004 等后端继续检查其必需权限。新业务权限可扩充明确的服务端投影目录，不开放客户端自选权限，也不自动透传未知权限。不携带学生资料、关联 token、关联组、Session token 或私钥。首版不增加 role claim。

四项脚本权限的投影由已接受的 [UC-AUTH-038 / BR-SMP-003](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#br-smp-003) 定义。仅 App audience 可见当前有效的显式授权。脚本作者沿用 App audience 的 `developer_status`。2026-11-11 修订移除 `app.script.maintain`，历史同名授权不进入签发结果。

资料审核历史只读权限沿 [UC041](../use-cases/UC-AUTH-041-manage-review-history-access.md) 显式授予、仅在 App audience 投影。管理资格及资料审核本身均不推导此权限。

## 配套查询契约（按 spec 显式抽取）

> 这些是当前 bounded context 的查询契约；只有本 spec 显式选择的章节才被抽取。
> 与源文件冲突时，仍以 §溯源 中列出的源文件为准。

### `auth-center/query-contracts/profile-review-decision-actor-handles.md`：资料审核决定人的开发者 ID 投影

#### 方法与线格式

| 项 | 契约 |
| --- | --- |
| gRPC full method | `/auth_center.v1.profile_review_actor_handle.ProfileReviewActorHandleDirectory/BatchGetProfileReviewActorHandles` |
| `BatchGetProfileReviewActorHandlesRequest` | `repeated string auth_ids = 1`。1–100 个不同的决定人 Auth ID，按首次出现顺序。单值使用现有精确 ID 约束，UTF-8、1–256 字节且无首尾空白，按原字节区分大小写，不自动修剪、折叠或解释为邮箱、handle。重复、空列表、未知请求字段及越界值拒绝整批。 |
| `BatchGetProfileReviewActorHandlesResponse` | `repeated ProfileReviewActorHandle entries = 1`。每个输入恰有一条，`string auth_id = 1` 原样返回，顺序与请求一致。`optional string developer_handle = 2` 仅在验证占用后设置为规范非空值，缺省以字段未设置表示。 |
| 传输 | 仅内部原生 gRPC。Proto 无 `google.api.http` 或 Console surface，Gateway 无 HTTP、gRPC-Web 或外部精确路由。旧 `DeveloperStatusDirectory`、人员治理、历史授权接口的请求、响应、可见范围均维持原契约。 |

响应不含账号是否存在、账号状态、开发者资格、邮箱、权限或内部审计信息。合法 USER 无占用（含历史 APPROVED 尚未补设）、SYSTEM、找不到或合法 CLOSED 墓碑均只有 `auth_id`。关闭保留的终止 handle 占用不参与投影。禁用账号的有效占用、暂停或主动退出开发者后的永久有效占用按 UC041 展示。无法验证合法 USER 的占用证据、状态或归属时整批失败，成功缺省仅用于已确定的缺省情况。

#### 读取与负载边界

Auth 在主节点的单个只读 Mongo snapshot 事务内批量读取这组 Auth ID。先按 `authId` 查主体，跳过合法 SYSTEM、CLOSED 及不存在的主体。然后仅对合法 ACTIVE／DISABLED USER，按当前唯一占用、激活记录和 `subjectAuthId` 加 `action` 的审计证据查询并校验，复用现有开发者 ID 归属判定。索引查询使用二进制精确匹配和有界结果，不依赖逐人网络查询、目录搜索或扫描整个集合。缺少所需索引、发现重复或不一致的证据时返回不可用。结果按输入顺序组装，不按数据库返回顺序重排。

所需索引均来自现有主体及开发者归属存储，无新集合、回填或迁移。启用前用实际索引和 100 个不同 ID 的批次验证查询计划、查询次数及端到端延迟。只读事务无需修改全局认证 fence。同一批次取一个一致的快照。补设或关闭若与读取重叠，结果可反映该次快照观察到的提交顺序；观察到关闭后不得通过墓碑或缓存继续返回旧 handle。

#### 服务身份、开关与错误

复用[内部服务身份 JWS v1](../../platform/contracts/trusted-service-identity-v1.md)。要求唯一 `authorization: Bearer …`，对 Auth audience `iwut-auth-center` 完整验签，只接受 `iss = sub = iwut-app-center` 的 ACTIVE 服务身份，并在 Auth 本地 caller registry 精确校验 `auth.profile-review-actor-handle.read`。请求不接受用户身份、Session、OAuth 凭据、管理员权限或代理自报身份。调试环境使用独立签名密钥和同一约定 issuer，无需复用预览账号。权限仅登记给 App 的 service identity，不发给用户、Gateway 或其他服务。

Auth 使用默认关闭的 `AUTH_PROFILE_REVIEW_ACTOR_HANDLES_ENABLED` 控制注册。部署先滚动升级所有 Auth 副本至识别新 permission 的版本，再在 `AUTH_CENTER_SERVICE_CALLERS_B64` 的 App 记录增加该项并启用方法。旧二进制的注册表遇到未知 permission 会拒绝启动，回退至旧 Auth 前移除该项。App 复用 `APP_CENTER_AUTH_SCOPE_CATALOG_GRPC_TARGET` 指向的既有连接、`APP_CENTER_SERVICE_IDENTITY_ID=iwut-app-center` 和 signer 配置。`APP_CENTER_PROFILE_REVIEW_ACTOR_HANDLES_ENABLED` 默认关闭补查，待 Auth 就绪再启用。

请求上限 32 KiB。身份验证和请求校验后、读库前计费。独立于其他 Auth 方法，每实例对该调用方按 120 请求／分钟和 3,000 个 ID／分钟两个预算取交集，突发分别为 20 请求和 400 个 ID。生产启用前通过端到端测试评估所用读预算。监控只记录方法、固定错误类别、耗时、批大小及可用性计数，禁止记录具体 ID、handle、请求／响应体或凭据。

| gRPC status | 条件 |
| --- | --- |
| `UNAUTHENTICATED` | 缺失或无效服务凭据，沿内部服务身份稳定原因。 |
| `PERMISSION_DENIED` | 服务凭证有效但 caller 或精确 permission 不符，`ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_FORBIDDEN`。 |
| `INVALID_ARGUMENT` | 请求 shape、ID 或数量无效，`ERROR_REASON_INVALID_PROFILE_REVIEW_ACTOR_HANDLE_REQUEST`。 |
| `RESOURCE_EXHAUSTED` | 超过请求字节或独立预算，分别用 `ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_REQUEST_TOO_LARGE` 和 `ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_RATE_LIMITED`。 |
| `UNAVAILABLE` | 查询、索引或归属证据不可用，`ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_UNAVAILABLE`。请求取消或超过 deadline 时沿用 gRPC `CANCELLED`／`DEADLINE_EXCEEDED`。 |
| `UNIMPLEMENTED` | 当前 Auth 版本尚无此 RPC 或未启用注册。 |

#### App 集成与前端兼容

现有工作台历史列表用 `decision.decidedBy`，历史详情用所引用原审核决定的同一字段。App 先按 UC-APP-031 原权限验证 `MINE`／`ALL` 并选出最终响应，再从真实终态决定取 Auth ID。页上限已有 100 条，空页、待审核和无可用决定人的历史不调用。App 不接受浏览器提交待补查的 ID，也不以预读候选、非本页记录或当前操作人补齐任何缺失决定归因。

App 按首次出现顺序去重，批量调用一次，使用最多 250 ms 且不超父请求剩余时间的独立预算，不在请求内重试。验证结果条数、顺序、ID 及非空 handle 规格后再回填。方法停用、版本不匹配、超时、无权限或无效响应时照常返回有权查看的历史和原 Auth ID，按固定错误类别记录补查故障。父请求取消时正常取消整个请求。只使用当前响应数据，不保存跨请求 handle 解析缓存，不写入历史记录。

统一 Proto 使用 UC-APP-031 所引用的 App 工作台查询契约。详情在响应顶层新增可选字段，避免扩展旧审批接口复用的审核记录。`decidedBy`、列表分页和旧审核 DTO 保持原状。Console 优先显示该非空值，缺省时显示 `decidedBy`。ProtoJSON 新字段只在有值时序列化；若当前预览的严格解码拒绝未知字段，先部署能接受可选字段的 Console，再开启 App 补查。App 与 Console 共同核对新字段和旧响应的兼容顺序。

#### 专项验收

- 真实 Mongo 一次验证 100 个不同输入及顺序保持，覆盖合法 ACTIVE、DISABLED、资格暂停／退出仍有合法占用、旧 APPROVED 未补设及补设后、SYSTEM、缺失主体、CLOSED 和关闭清理。模拟归属不一致、缺证据及索引不可用，验证整批失败和无敏感错误内容。检查与补设、关闭并发时无半新半旧的身份事实。
- 用真实 App signer 和 Auth 生产 Wire 验证默认关闭、精确正向授权、同 signer 缺权限、其他 caller 即便配置相同权限、错误 aud、无 token、普通 USER/SYSTEM token 与重复 auth 元数据。验证 0／101 个 ID、重复、超过 256 字节、错误大小写不误匹配、超限时不读数据库；HTTP、Gateway 和旧目录没有暴露此投影。
- App 审核者的 `MINE`、历史-only 的 `ALL` 分别验证列表、翻页与详情。无权、待审核、空页不发 S2S；同一决定人多次出现只查一次。上游超时、版本不匹配、缺必需条目或返回顺序异常时仍显示原 Auth ID，现有筛选、排序、游标和权限结果保持一致。

### `auth-center/query-contracts/review-history-access.md`：三类审核历史访问

#### 审核工作台的读写能力

以下矩阵适用于已接受的资料审核首版。版本与脚本仍待审，各类型之间无权限推导。

| 当前用户对该类型的精确权限 | 待审及原决定操作 | 已审核「我的决定」 | 已审核「全部」 |
| --- | --- | --- | --- |
| 仅原审核权限 | 按现有审核门禁 | 可读本人实际作出的决定 | 无 |
| 仅历史只读权限 | 无 | 无独立的本人模式 | 可读 |
| 两项均有 | 按现有审核门禁 | 可读 | 可读 |
| 两项均无，包括仅完整平台管理员 | 无 | 无 | 无 |

建议 App 的历史列表与历史详情带明确的模式，`MINE` 对应精确审核权限，`ALL` 对应精确历史读权限。MINE 的决定人由经验证的 App audience USER JWS 中的 Auth ID 推导。表单不提交可信决定人，猜测历史 ID、资源 ID 或续页不能越过模式和权限。ALL 可包含调用者自己的决定。没有可验证决定人来源的历史不得进入 MINE，不以当前审核员、资源所有者、空标识或系统账号替代。哪些终态、历史迁移资料、理由与快照可以显示由 App 逐类定义。历史-only 首期使用专用最小历史详情，旧待审详情保持原权限。历史列表、详情及错误由 App 复核当前请求权限，续页绑定调用者、类型、模式和查询，防止不同身份或范围搬用。

#### Auth 管理和本人发现

使用独立 `auth_center.v1.review_history_permission_management.ReviewHistoryPermissionManagementService`。Proto 工作提交为 `54199f3ad93f7a67c0a187b391106faf091c890b`，账号状态复用 `auth_center.v1.developer_status.AccountStatus`。

| 方法 | 拟用 Auth HTTP | 权限及最小线格式 |
| --- | --- | --- |
| `GetReviewHistoryPermissions` | `POST /v1/review-history-permissions:get` | 当前完整平台管理员，输入单个 `subjectAuthId`。返回 `ReviewHistoryPermissions`，含 `subjectAuthId`、`accountStatus`、共享 `permissionRevision` 和固定一项 `ReviewHistoryPermissionState`（`permission/granted/effective`），明确输出 false。 |
| `ManageReviewHistoryPermission` | `POST /v1/review-history-permissions:manage` | 同一管理门禁，单项精确字符串 `permission`、`ReviewHistoryPermissionAction`（GRANT 或 REVOKE）、`subjectAuthId`、可选线上字段但必填正数 `expectedPermissionRevision`、两端去空白后 1–1024 字节 `reason`。返回 `ReviewHistoryPermissionChanged`（`subjectAuthId/accountStatus/permission/granted/effective/permissionRevision`）。 |
| `GetOwnReviewWorkspacePermissions` | `GET /v1/users/me/review-workspace-permissions` | 任意当前 ACTIVE USER，空请求，无输入目标。响应 `OwnReviewWorkspacePermissions`，含 `subjectAuthId`、正数共享 `permissionRevision` 及两项白名单的完整 `effectivePermissions` 子集，稳定排序。 |

本人读取固定为 `app.profile.review`、`app.profile.review.history.read`。按 Auth audience USER JWS 的账号代际同事务读取权威记录。空集合属于成功，发布、运维、管理权限、原始权限数组、邮箱、Session 与 JWS 不进入响应。本人读取不依赖完整管理员、bootstrap 标记、邮箱或恢复部署。[UC027 运维本人](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-007) 和 [UC038 脚本本人](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#br-smp-004) 继续各自服务其他页面。Console 用这一次读取决定资料审核入口和模式，真正历史授权由 App 决定。

三个方法均为精确 Admin Console SESSION 路由，Auth audience。目标管理与本人查询各自使用精确身份分派。HTTP 两条 POST 使用 `body: "*"`，本人 GET 无请求体，禁止 URL query。原生 gRPC 对应同三方法。响应及错误为 `private, no-store`。输入、限流、CAS 冲突和数据损坏沿 UC040 响应类别。失效身份、404 和依赖故障不合成为空权限集合。严格响应保留有效零值或空数组。审核数据由 App 专用入口获取。

错误原因采用 `INVALID_REVIEW_HISTORY_PERMISSION_REQUEST`、`INVALID_USER_IDENTITY`、`REVIEW_HISTORY_PERMISSION_FORBIDDEN`、`REVIEW_HISTORY_PERMISSION_SUBJECT_UNAVAILABLE`、`REVIEW_HISTORY_PERMISSION_CONFLICT`、`PERMISSION_REVISION_EXHAUSTED`、`REVIEW_HISTORY_PERMISSION_REQUEST_TOO_LARGE`、`REVIEW_HISTORY_PERMISSION_RATE_LIMITED` 和 `REVIEW_HISTORY_PERMISSION_UNAVAILABLE`。

Auth 默认关闭新 service，通过 `AUTH_REVIEW_HISTORY_PERMISSION_ENDPOINTS_ENABLED=true` 启用，依赖现有 USER 端点和身份签发。三个方法共用该 service 的有界限流，每实例每人每分钟 60 次读取、10 次修改，请求上限 16 KiB。沿用现有权限集合、审计索引和签发密钥。

资料审核决定人展示依赖单独的 [App 内部批量投影](../query-contracts/profile-review-decision-actor-handles.md)。已接受的历史访问权限矩阵与管理接口沿原契约。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-041`（use-cases/UC-AUTH-041-manage-review-history-access.md）：Auth 本地交付
- `UC-AUTH-010`（use-cases/UC-AUTH-010-issue-user-identity-from-session.md）：目标与范围、参与者与前置条件、输入与输出、主流程、错误语义、测试与验收、交付依赖与非目标、参考、变更记录、2026-11-08 已接受的搜索权限投影

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-041-manage-review-history-access.md` | 60 | `15f0aecb4c35` |
| `use-cases/UC-AUTH-010-issue-user-identity-from-session.md` | 157 | `c7805eea94a2` |
| `auth-center/query-contracts/profile-review-decision-actor-handles.md` | 51 | `f2bf5cccb314` |
| `auth-center/query-contracts/review-history-access.md` | 36 | `88011a0b8081` |
