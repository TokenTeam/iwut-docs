# UC-AUTH-041：管理审核历史只读权限

状态：`ACCEPTED`（2026-11-30，资料审核首版）。用户确认首版只交付资料审核的待审和已审（本人决定、独立权限查全部）。版本和脚本历史沿用下表草案，须分别确认后交付。

## 权限边界

三类历史读权限分别授予。审核者用现有精确审核权限读取自己作出的决定。完整平台管理员可负责授撤新权限，其管理资格不自动授予任何类型的历史读取。

| 类型 | 现有审核及「我的决定」 | 「全部已审核」独立只读权限 | 本次状态 |
| --- | --- | --- | --- |
| 应用资料 | `app.profile.review` | `app.profile.review.history.read` | ACCEPTED |
| 应用版本 | `app.version.review` | `app.version.review.history.read` | DRAFT |
| 脚本版本 | `app.script.review` | `app.script.review.history.read` | DRAFT |

「我的决定」以可信 USER JWS 的 Auth ID 匹配 App 保存的实际决定人。完整历史允许读取对应类型的决定历史。历史权限单独持有时可打开该类型的「已审核／全部已审核」，无待审队列、审核决定、发布、暂停或恢复能力。两种权限可叠加，各类型分别精确匹配。不自动向现有审核者、管理员、Developer、资源所有者或 SYSTEM 授予历史权限。三个 ID 属于 Auth 管理的人员权限，不加入 OAuth Scope Catalog、应用 consent、系统调用权限或公开 OAuth 凭据。

## 管理与签发

现有 [UC040](UC-AUTH-040-manage-application-permissions.md) 管理五项应用权限，[UC038](UC-AUTH-038-manage-script-maintainer-permission.md) 管理四项脚本权限。两套 Get/Manage 的 allowlist、响应和授予门槛沿各自契约。新增独立目标查询与单项授撤，首版只接受 `app.profile.review.history.read`。完整管理员可经管理 API 授撤。人员治理页面、UC039 人员表计数与分组继续沿原契约。

复用 UC040 的账号与授权记录分离原则。管理者由面向 Auth 的 USER JWS 提供 `auth.platform-admin.manage`，同事务在线核对当前 ACTIVE、账号代际、管理员 bootstrap 标记与完整管理集合。目标为合法 ACTIVE 或 DISABLED USER，无邮箱或恢复就绪门槛。禁用仅令有效状态为 false，关闭和 SYSTEM 均排除。每次授予或撤销一项，复用 `auth_principals.permissions`、共享 `permissionRevision` CAS 与 `auth_permission_audit_events`。不同入口竞争同一版本至多一项成功，审计失败回滚。旧记录按现有规则读取，无需新增集合、回填或隐式迁移。

[UC010 / BR-IDN-002](UC-AUTH-010-issue-user-identity-from-session.md#br-idn-002) 仅向 `iwut-app-center` 精确投影当前显式授予的资料历史权限。Auth audience 保留管理能力投影，Console 用独立的本人最小查询读取资料审核和资料历史两项。禁用、关闭或过时 Session 无法换发新身份，撤权后开始的新签发不含该项。App 继续使用原短期 JWS 的 exp 与验签容差。

## App、Gateway 与 Console 依赖

- App 负责决定历史的权威记录、实际决定人、终态与历史最小投影。本期接入 [UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md)，每次列表、续页、历史详情均重新按模式鉴权。旧待审和审核详情入口继续以原审核权和业务规则为准。版本和脚本的待审设计分别关联 [UC-APP-030](../../app-center/use-cases/UC-APP-030-query-application-version-reviews.md) 和 [UC-APP-045](../../app-center/use-cases/UC-APP-045-query-script-management-and-reviews.md)。
- Gateway 需要两类精确 SESSION 路由。Auth 管理与本人发现换发 Auth audience，App 历史查询换发 App audience。仅在相应 Admin Console surface 接入，继续清除外部自报的内部身份材料。
- Console 用一次本人读取决定资料审核页面和模式的可见性，支持仅持历史权限的用户进入已审核页面。App 服务端授权决定数据能否访问。最小接口、权限矩阵及失败语义见[审核历史访问契约](../query-contracts/review-history-access.md)。

## 验收

- 资料审核覆盖审核-only、历史-only、两者兼有、全无和仅完整管理员。验证版本与脚本候选历史 ID 不参与本轮管理、发现和签发，以及旧待审详情、决定写入及 OAuth 路径隔离。
- 覆盖授予禁用目标后的无效性、恢复并重新登录后的精确签发、撤销、旧签发边界、与 UC040／UC038 的 CAS 竞争、审计回滚及旧响应严格解码。
- App 对自己作出的决定使用可信 Auth ID，核验其他审核者、无决定人历史、跨模式／账号游标重放和退出权限后的续页及详情。历史详情覆盖执行权限为零的只读调用者。
- 启用专项联验时可以新建一个专用本地模拟账号，只显式授予资料审核历史权。测试平台管理员、旧审核者及已有样本沿原权限；默认管理员不因联验获得读权。

## 资料审核决定人展示

<a id="profile-review-actor-handles"></a>

状态：`ACCEPTED`（2026-12-01，资料审核历史列表和详情）。

[UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md) 的资料审核历史列表和历史详情优先展示实际决定人的开发者 ID，缺省时展示历史原有 Auth ID。App 保存并按原 Auth ID 鉴别实际决定人；模式权限、历史筛选、排序和翻页继续以 App 的权威事实为准。显示使用当前有效的 handle 占用，允许旧决定在决定人补设 handle 后改用该值。写入历史仍只使用原决定归因。

Auth 只向可信 App 服务提供有界的精确批量投影。依 [UC013 的归属与补设规则](UC-AUTH-013-apply-for-developer.md#br-dev-011)验证归属，以 [UC022](UC-AUTH-022-disable-and-restore-user-account.md) 与 [UC025 的关闭清理规则](UC-AUTH-025-close-own-account.md#br-acc-012)区分禁用和关闭。合法 ACTIVE 或 DISABLED USER 的有效占用可供历史展示。已关闭主体、SYSTEM、不存在和无 handle 均只返回缺省；关闭墓碑保留的 handle 不投影。资格暂停或退出仍保留的合法占用可展示，展示不赋予开发者资格或任何审核权。

App 在服务端完成 `MINE`／`ALL` 鉴权和取页后，从实际决定取决定人，去重后至多发起一次调用。App、Auth 及 Proto 的边界、缺省与故障行为、兼容部署和专项验收见[决定人开发者 ID 查询契约](../query-contracts/profile-review-decision-actor-handles.md)。

## Auth 本地交付

Auth 提交 `fe7441807b36ea111af6b5fc2dba6001e8e65b3b` 固定 Proto 工作提交 `54199f3ad93f7a67c0a187b391106faf091c890b`。联调候选镜像为 `iwut-auth-center:uc041-profile-review-history-fe74418-api54199f3`，ID 为 `sha256:6a00cfbcde9dd38a0e6546613fc747088689187e931f031eb9965c967afc7e9f`。隔离启动验证了关闭和开启时三个入口的注册与认证边界。

真实 Mongo 专项和生产 Wire HTTP／gRPC 生成客户端验证明确授撤、共享 CAS 与审计、禁用时保留且不生效、本人发现稳定范围、默认管理员无隐式权限及 App audience 显式签发。启用方式见[访问契约](../query-contracts/review-history-access.md#auth-管理和本人发现)，App、Gateway 与 Console 联验以各自交付记录为准。

### 资料审核决定人投影

Auth 提交 `e01ae91d25542bbad4781f81af139af6b7b967e5` 固定 Proto `e4cff6b75485ba17e1b8a7c80506b46bd5a37e03`。本地镜像 `iwut-auth-center:uc041-review-actor-handles-e01ae91-apie4cff6b` 的 ID 为 `sha256:21f9622a63814d0b930634b2367610747852e4471495ce31745e55971e8a2952`。开关、精确 service permission、部署顺序和回退见[查询契约](../query-contracts/profile-review-decision-actor-handles.md#服务身份开关与错误)。

真实 Mongo 专项在同一快照用四次索引查询处理 100 个 ID，验证了归属证据、补设与关闭并发、关闭后墓碑隐藏及缺索引时的失败处理。生产 Wire 专项通过默认关闭、权限隔离、请求限制和无 HTTP 路由验证。使用 App 提交 `7cdea77a8082e300c98f808a752182fa386aae5a` 的实际签名器及查询适配器直连上述镜像，默认关闭返回 `UNIMPLEMENTED`，开启后正常返回可选 handle。完整页面联验由 App 与 Console 记录。
