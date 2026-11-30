# Auth Center API 路由与 HTTP 映射

状态：`ACTIVE`

本契约补充 [App 设备认证与 Session v1](auth-device-session-v1.md) 的 HTTP 绑定。
业务语义及错误 reason 仍由 UC-AUTH-004–009、UC-AUTH-011/012/013 拥有；可执行 HTTP annotation、消息字段和
生成客户端位于独立 API 仓库。保留能力的字段编号不复用；2026-10-12 无邮箱注册方法/路径退役，邮箱注册改为 v2，不保留旧创建行为。Auth/API 后端已按修订实现，下表不代表 Gateway 公网清单已启用。

## 路由边界

UC038 新增已接受的本人读取 `/auth_center.v1.script_permission.ScriptPermissionService/GetOwnScriptPermissions`，GET `/v1/users/me/script-permissions`，空请求返回本人四项状态和共享版本。Gateway 采用 SESSION → Auth audience、ADMIN Console surface，原生 gRPC/HTTP/gRPC-Web 按精确方法接入。该本人方法不要求管理或脚本 permission，目标管理方法沿原规则鉴权。开关、无权限与失败区分唯一见 [UC038](../../auth-center/use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#br-smp-004)。


UC039 的 `ManagedUserSearchService/SearchUsers` 使用 `POST /v1/managed-users:search` 和原生 gRPC，业务及最小披露见 [UC039](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md)。 2026-11-25 已接受的 [两类 ID 定位增量](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-lookup) 在相同 `auth_center.v1.managed_user_search` package 中新增独立 `ManagedUserLookupService/LookupUsers`，绑定 `POST /v1/managed-users:lookup` 与原生 gRPC。新方法的精确/前缀、wrapper 空值、独立额度和权限绑定游标按该 UC；旧方法及其可观察行为保留。新增目标为 Admin Console，Gateway 须独立验证 Admin-only 路由表达，不以 `consoleSurfaces: [ADMIN]` 标签推定 public API 已关闭。Gateway 接入时使用 SESSION → Auth audience，限定 Admin surface。UC027 的固定管理和本人公开范围已接受增加精确 `app.application.search`，沿用现有方法及线格式。


UC038 的目标脚本权限查询和授撤方法按 [UC038 API 契约](../../auth-center/use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#api-契约) 固定 HTTP 和原生 gRPC。Gateway 按精确 RPC 接入 Admin 管理路由，采用 SESSION → Auth audience USER JWS，管理权限由 Auth 复核。旧 `ScriptMaintainerPermissionService` 及其两条 HTTP 路由退役。

2026-10-12 下表仅已交付基线。密码管理/恢复、默认密码登录已展开 UC033/034 DRAFT 和 auth-password-v1 草案，未注册真实入口；旧 REGISTER/BIND/凭据撤销、注销 Prepare/app.close Complete 须同步密码与防旁路门禁，新修订未实施，不提前启用或登记虚构公网清单。

与 [App API 路由](app-center-api-routing.md) 一致，Proto 只声明服务内部 `/v1/...` 路径。
Gateway 公共入口前缀为 `/auth-center`，在转发前剥离；原生 gRPC full method 不加前缀。
UC004–009 的 HTTP 绑定由 Auth 后端实现。Gateway 的路由与认证编排按
[UC-GW-001](../../gateway/use-cases/UC-GW-001-authenticate-and-forward.md) 独立交付。

| HTTP method | Auth 服务内部路径 | RPC 方法 | Gateway 策略 | 成功状态 |
| --- | --- | --- | --- | --- |
| POST | `/v1/device-logins` | AuthenticationService/BeginDeviceLogin | DIRECT | 200 |
| POST | `/v1/device-logins/{operation_id}/completion` | AuthenticationService/CompleteDeviceLogin | DIRECT | 201 |
| DELETE | `/v1/sessions/current` | AuthenticationService/RevokeCurrentSession | DIRECT | 200 |
| DELETE | `/v1/users/me/credentials/{credential_id}` | AuthenticationService/RevokeOwnCredential | DIRECT | 200 |
| GET | `/v1/users/me/profile` | UserProfileService/GetOwnProfile | SESSION | 200 |
| PATCH | `/v1/users/me/profile` | UserProfileService/EditOwnProfile | SESSION | 200 |
| GET | `/v1/user-profile-schema` | UserProfileService/GetProfileEditingSchema | SESSION | 200 |
| PUT | `/v1/users/{subject_auth_id}/reviewer-permission` | ReviewerPermissionService/ManageReviewerPermission | SESSION | 200 |
| GET | `/v1/users/{subject_auth_id}/reviewer-permission` | ReviewerPermissionService/GetReviewerPermission | SESSION | 200 |
| PUT | `/v1/users/{subject_auth_id}/application-review-permissions/{permission}` | ReviewerPermissionService/ManageApplicationReviewPermission | SESSION | 200 |
| GET | `/v1/users/{subject_auth_id}/application-review-permissions` | ReviewerPermissionService/GetApplicationReviewPermissions | SESSION | 200 |
| PUT | `/v1/users/{subject_auth_id}/application-operation-permissions/{permission}` | ApplicationOperationsPermissionService/ManageApplicationOperationsPermission | SESSION | 200 |
| GET | `/v1/users/{subject_auth_id}/application-operation-permissions` | ApplicationOperationsPermissionService/GetApplicationOperationsPermissions | SESSION | 200 |
| GET | `/v1/academic-year-policy/schedule` | AcademicYearPolicyService/GetAcademicYearSchedule | SESSION | 200 |
| PUT | `/v1/academic-year-policy/schedule/next-rollover` | AcademicYearPolicyService/UpdateNextAcademicYearRollover | SESSION | 200 |
| DELETE | `/v1/users/me/application-user-storage/{application_id}` | ApplicationUserStorageService/ClearOwnApplicationUserStorage | SESSION | 200 |

原 `/v1/registrations` 和 completion 路径不注册，旧 BeginUserRegistration/CompleteUserRegistration RPC 返回 UNIMPLEMENTED；不重定向、不代为发起注册，也不因启用用户入口恢复旧方法。

UC011 是唯一注册入口，三个 DIRECT 路由的字段及 Session 例外见[邮箱协议 v2](auth-email-binding-v2.md)：

| HTTP method | Auth 服务内部路径 | RPC 方法 | Gateway 策略 | 成功状态 |
| --- | --- | --- | --- | --- |
| POST | `/v1/email-bindings` | EmailBindingService/BeginSetEmail | DIRECT | 200 |
| POST | `/v1/email-bindings/{operation_id}/completion` | EmailBindingService/CompleteSetEmail | DIRECT | 200 |
| GET | `/v1/users/me/email-binding` | EmailBindingService/GetOwnEmailBinding | DIRECT | 200 |

EmailBindingService package 为 `auth_center.v1.email_binding`；额外受 AUTH_EMAIL_BINDING_ENABLED 开关控制，默认不启用。DIRECT 不得将空/坏 Session 清理成缺失 Session。

UC012 追加独立的邮箱登录 DIRECT 路由，见 [邮箱登录协议](auth-email-login-v1.md)：

| HTTP method | Auth 服务内部路径 | RPC 方法 | Gateway 策略 | 成功状态 |
| --- | --- | --- | --- | --- |
| POST | `/v1/email-logins` | EmailLoginService/BeginEmailLogin | DIRECT | 200 |
| POST | `/v1/email-logins/{operation_id}/completion` | EmailLoginService/CompleteEmailLogin | DIRECT | 201 |

EmailLoginService package 为 `auth_center.v1.email_login`，由 AUTH_EMAIL_LOGIN_ENABLED 独立控制，默认关闭；两个入口拒绝任何已提供的 x-iwut-session。Complete body 为 code 和 proof，路径 operation_id 覆盖体中值。

UC013 追加两个必需有效 Session 的 DIRECT 路由，字段与认证约定见 [Developer 自助申请协议](auth-developer-application-v1.md)：

| HTTP method | Auth 服务内部路径 | RPC 方法 | Gateway 策略 | 成功状态 |
| --- | --- | --- | --- | --- |
| POST | `/v1/users/me/developer-application` | DeveloperApplicationService/ApplyForDeveloper | DIRECT | 200 |
| GET | `/v1/users/me/developer-eligibility` | DeveloperApplicationService/GetOwnDeveloperEligibility | DIRECT | 200 |

DeveloperApplicationService package 为 `auth_center.v1.developer_application`，由默认关闭的 AUTH_DEVELOPER_APPLICATION_ENABLED 控制。Apply body 必须包含 developerHandle（例如 `{"developerHandle":"alice"}`）；GetOwn 无 body；均拒绝 query。DIRECT 保留 Session，不提前交换 Developer JWS。部署恢复就绪声明见 UC013，不由客户端提供。

ReviewerPermissionService package 为 `auth_center.v1.reviewer_permission`，四个管理/查询方法均由 Auth 校验 auth.reviewer.manage；路由 SESSION 身份本身不授予管理权。旧 reviewer-permission 路由继续只操作版本审核权限；新路由的目标 allowlist、消息字段和兼容规则唯一见 [UC004 API 扩展与兼容](../../auth-center/use-cases/UC-AUTH-004-manage-reviewer-permission.md#api-扩展与兼容)。新路由属于 2026-10-03 扩展，Auth/API/Gateway 实现与联合验收已完成，见 [交付记录](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/README.md#2026-10-03-uc004010-应用审核权限扩展)；生产部署仍沿用下述用户入口开关。

ApplicationOperationsPermissionService package 为 `auth_center.v1.application_operations_permission`，两个方法由 Auth 校验当前完整平台管理员资格；SESSION 身份本身和 App 操作权限都不能管理他人权限。精确 allowlist、共享 revision、邮箱恢复门禁及投影边界唯一见 [UC027](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md)。入口默认关闭；App Center 的暂停/恢复业务路由不属于本契约。

AcademicYearPolicyService package 为 `auth_center.v1.academic_year_policy`，两个方法由 Auth 在线复核当前完整平台管理员资格；精确时间、递推、并发和审计语义唯一见 [UC029](../../auth-center/use-cases/UC-AUTH-029-manage-academic-year-rollover.md)。管理入口由独立 `AUTH_ACADEMIC_YEAR_POLICY_ENDPOINTS_ENABLED` 控制且默认关闭；关闭管理入口不影响 Auth 内部消费已 provision 的时间表。

ApplicationUserStorageService package 为 `auth_center.v1.application_user_storage`。本人清除使用 SESSION 身份，`application_id` 仅由路径绑定，一次删除该用户与 Application 的 TEST/GREY/STABLE 数据，不返回应用 key/value。第三方读写另使用 `POST /v1/application-user-storage:batchGet` 与 `POST /v1/application-user-storage:mutate`；两者是 Auth 直接验证 opaque OAuth Bearer token 的 HTTP-only 资源端点，不经 SESSION 转换、不生成原生 gRPC 第三方方法。三个入口均由 `AUTH_APPLICATION_USER_STORAGE_ENABLED` 控制且默认关闭，精确语义见 [UC030](../../auth-center/use-cases/UC-AUTH-030-manage-application-user-storage.md)。

AuthenticationService package 为 `auth_center.v1.authentication`；UserProfileService package
为 `auth_center.v1.user_profile`。DIRECT 不代表无鉴权：各方法继续遵守设备证明、token 定向
撤销或有效 Session 的独立边界。SESSION 路由须经 Gateway 签发 `iwut-auth-center` audience
的可信用户 JWS；直接调用 Auth 时仅传 Session 不能访问资料接口。

Scope Catalog、UC002 内部批量 Developer 状态查询、SYSTEM principal 查询及 UC010 Session-to-JWS 签发
继续是内部 gRPC API，不增加 HTTP annotation，也不开放终端路由。

## UC039 人员目录聚合查询

[人员目录聚合查询](../../auth-center/query-contracts/managed-user-directory-search.md)使用独立的 `/auth_center.v1.managed_user_search.ManagedUserDirectoryService/SearchDirectory` 与 `POST /v1/managed-users:search-directory`。Gateway 的 HTTP 路径为 `POST /auth-center/v1/managed-users:search-directory`。仅 Admin Console surface 接入 SESSION → Auth audience，接入验收须覆盖 Public、Developer surface 拒绝，以及成功和错误的 `private, no-store` 与限流提示。搜索输入和游标只进入请求正文。当前完整平台管理员通过 Auth 在线复核。旧 SearchUsers 和 LookupUsers 各自沿用既有路由。

[人员治理表格查询](../../auth-center/query-contracts/personnel-governance-table.md)新增 `/auth_center.v1.managed_user_search.PersonnelGovernanceQueryService/ListPersonnel`，Auth HTTP 为 `POST /v1/personnel-governance:query`，Gateway 为 `POST /auth-center/v1/personnel-governance:query`。同样仅 Admin Console surface，使用 SESSION 换发 Auth audience USER JWS。Auth 每页在线复核当前完整平台管理员。成功和错误均为 `private, no-store`，查找条件及游标限 POST 正文，Gateway 验收 Public 与 Developer surface 拒绝及 429 限流提示。该方法沿用六项详情和治理命令的既有路由。

## 校园认证入口（UC031）

三项 DIRECT 路由/字段是 UC031“实现约定与依赖闭合”中显式保留的永久事实基线，Auth/API 已交付且默认关闭。当前学校绑定/最后依据解绑撤回的新模型仍 DRAFT，验证入口如何与 UC011 统一待审核，不能依赖旧 API 得到永久认证。Gateway/客户端独立交付。

## UC032 本人设备凭据管理

UC032 的四个精确 CredentialManagementService 方法均 DIRECT，同时提供 native gRPC 与 UC032 API 表中的四条 POST 路由，认证/载体/字节唯一引用 [设备凭据管理契约](auth-credential-management-v1.md)。Gateway 必须保持唯一 x-iwut-session，不转 USER JWS；不扩大到 package 通配。旧 UC009 current-only 不因新开关关闭而恢复旁路。Gateway 与移动客户端独立交付。

## JSON 与载体

UC036 的 `auth_center.v1.scope_management.ScopeManagementService` 提供三个 SESSION 管理方法：POST `/v1/scope-catalog:get`、POST `/v1/scope-catalog:change`、POST `/v1/scope-catalog/operations:get`，分别为 GetManagedScopeCatalog、ChangeScopeCatalog、GetScopeCatalogOperation。独立 `AUTH_SCOPE_MANAGEMENT_ENABLED` 缺省关闭，在线复核当前完整平台管理员，不增加权限或 service 写权。正文上限 128 KiB；严格解码/no-store/原生 gRPC；精确语义唯一引用 [UC036](../../auth-center/use-cases/UC-AUTH-036-release-scope-enablement-changes.md#api-契约)。UC001 内部 ScopeCatalog 只读方法不变，Gateway 实际路由清单另行交付，不因本文登记自动开放。

- POST/PUT/PATCH 使用 `Content-Type: application/json`，消息遵循标准 ProtoJSON；`bytes` 为 Base64，
  `int64` 响应为十进制字符串，Timestamp 为 RFC3339；JSON 字段推荐 lowerCamelCase。
- 审核与应用运维权限管理的 subject_auth_id 由路径绑定，写方法还绑定 permission，覆盖消息体中同名值。旧 reviewer 方法不接受新增 permission 字段；各自 allowlist 和错误规则见 UC004 与 UC027。学年时间表 PUT 只接受 nextRolloverAt、expectedRevision 和 reason，不接受客户端提交 currentAcademicYear。
- 设备登录的 Complete 消息体仅需 `proof`；`operation_id` 由路径绑定，覆盖消息体中同名值。
  邮箱 Complete 消息体为 code 和条件必需的 registrationProof，路径 operation_id 同样覆盖体中值。
  凭据撤销的 `credential_id` 和应用存储清除的 `application_id` 仅来自路径。GET/DELETE 不带请求体。
- 资料编辑保留消息体中的 `expectedRevision` 和显式 ProfileValue oneof，不引入另一套
  原始 KV 或 `If-Match` 协议。具体字段值类型仍按 UC005 校验。
- 不接受 query 参数作为消息、Session 或身份来源。Session、可信用户身份载体完全遵守
  [设备认证契约](auth-device-session-v1.md#session-载体) 与 [trusted-identity-v1](trusted-identity-v1.md)。
- JSON 解码拒绝未知字段、重复字段和冲突的 oneof 分支；资料编辑还拒绝 null 操作列表、条目及值分支，
  保留 UC005 的显式编辑规则。不把解析器的原始输入内容返回给客户端。
- HTTP 请求体在分配前有界读取：认证入口默认 16 KiB（由部署配置），资料编辑 128 KiB，应用用户存储固定 16 KiB。
  业务容量限制另行生效；暂不支持压缩请求体，返回 415。非 JSON POST/PUT/PATCH 同样返回 415。
- 所有响应设置 `Cache-Control: no-store`；撤销成功响应为 `{}`。错误 reason 复用 gRPC，
  HTTP 状态遵守各 UC：大小超限 413、限流 429、版本冲突/耗尽 409。
- 限流来源使用连接的 socket peer；不信任客户端的 Forwarded / X-Forwarded-For。
  经过 Gateway 时按代理来源计算，部署需按聚合流量设置限额。

## 部署开关与验收

生产 Wire 同时启动 HTTP 和 gRPC Server；默认地址分别为 `:8000`、`:9000`，
通过 `AUTH_CENTER_HTTP_ADDR`、`AUTH_CENTER_GRPC_ADDR` 配置。
`AUTH_USER_ENDPOINTS_ENABLED=false` 时不注册上述 HTTP 用户路由，与 gRPC 开关一致。
TLS 与公网可达性由部署和 Gateway 决定，监听 HTTP 不代表公网入口已经交付。

验收使用生产 Wire、真实 HTTP/gRPC listener 和 MongoDB 副本集，覆盖修订后的资料/认证方法及退役无邮箱路径拒绝、Reviewer/应用运维权限方法、两个学年时间表管理方法及应用用户存储 HTTP/本人清除方法、
生成客户端、当前用户隔离、重复/替代身份头拒绝、严格 JSON、资料 CAS、撤销幂等性及内部 RPC
不暴露为 HTTP。保留原生 gRPC 回归测试。

## 治理工作包路由

UC021/022/023 的管理入口使用 SESSION，Auth audience USER JWS 必须携带 account_revision 并在线复核；UC024 使用 DIRECT 有效 Session；UC025 使用 DIRECT 专用设备证明/用途隔离令牌。精确 package/service/method 和 POST /v1 路径分别引用对应已接受 UC 的 API 表，不提供 wildcard 或公共内部服务入口。API annotations 与 Gateway 清单须逐项验收；后端实现不等于公网已启用。

- [UC021](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#api)：platform_administrator.PlatformAdministratorService 三方法。
- [UC021 管理员名单](../../auth-center/query-contracts/platform-administrator-roster.md) 新增独立 `/auth_center.v1.platform_administrator.PlatformAdministratorRosterService/ListPlatformAdministratorRoster`，Auth HTTP 为 `POST /v1/platform-administrators:roster`。Gateway HTTP 接入目标为 `POST /auth-center/v1/platform-administrators:roster`，仅 Admin Console surface，按 SESSION 换发 Auth audience USER JWS。Auth 每页复核当前完整管理员权限，成功和错误均为 `private, no-store`。Gateway 须验证 Public 和 Developer surface 拒绝，沿用原管理方法的路由范围。
- [UC022](../../auth-center/use-cases/UC-AUTH-022-disable-and-restore-user-account.md#参与者与接口)：account_management.AccountManagementService 两方法。
- [UC023](../../auth-center/use-cases/UC-AUTH-023-suspend-and-restore-developer.md#参与者与-api)：developer_management.DeveloperManagementService 两方法。
- [UC024](../../auth-center/use-cases/UC-AUTH-024-withdraw-developer.md#参与者与接口)：developer_withdrawal.DeveloperWithdrawalService 四方法。
- [UC025](../../auth-center/use-cases/UC-AUTH-025-close-own-account.md#api-与确认过程)：account_closure.AccountClosureService 五方法；确认/查询专用 header 不可被当作一般 Authorization。

## UC027 本人运维权限读取

状态：`ACCEPTED`，2026-11-04 用户接受并授权实现；登记 [UC-AUTH-027](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md#api-契约) 本次修订的跨系统路由输入，不属于上方历史已交付清单；本地实施获授权，生产启用仍需独立验收。原两个管理员 Get/Manage 的 SESSION 策略和完整管理员门禁不变。

| 项 | 设计固定值 |
| --- | --- |
| RPC full method | `/auth_center.v1.application_operations_permission.ApplicationOperationsPermissionService/GetOwnApplicationOperationsPermissions` |
| Auth 内部 HTTP | `GET /v1/users/me/application-operation-capabilities` |
| Gateway HTTP | `GET /auth-center/v1/users/me/application-operation-capabilities` |
| 路由标识 | `auth.get-own-application-operations-permissions` |
| 策略 / 目标 | `AUTH_USER`（SESSION → audience=`iwut-auth-center` USER JWS）；targetService=`auth-center` |
| 协议 / Console surface | `HTTP_JSON, GRPC, GRPC_WEB`；只有 HTTP/JSON 声明 `consoleSurfaces: [ADMIN]` |

ADMIN 是 Console Host/surface，不表示 Auth 平台管理员资格。按 [UC-GW-001](../../gateway/use-cases/UC-GW-001-authenticate-and-forward.md) 的 SESSION 策略及 [UC-GW-007](../../gateway/use-cases/UC-GW-007-compose-console-session-forward-auth.md) 组合现有 BFF Session ForwardAuth → Gateway USER 交换，移除客户端伪造内部身份，Session 不下传 Auth。原生 gRPC/gRPC-Web 沿既有 Session 入口，不从 Console Cookie 创建 Session。无新 Gateway 策略或 UC，不扩大 service/package/path 通配。

请求、响应、错误及效力唯一引用 UC027 的 BR-AOP-007/008；本人读取不借旧管理方法的管理员资格/邮箱恢复路径。BrowserSession 不增加 permissions，BFF 不计算或聚合权限、不返回 JWS。成功及错误透传 private/no-store；入口关闭、身份/存储/协议失败不合成为 200 或空集合。

交付顺序：用户审核 UC027/UC-CONSOLE-015 → API/Auth 固定新增 Proto 与生成物提交并实现/验证 → Gateway 固定该输入，补精确 route、typed unary proxy、descriptor/Traefik 生成物及三协议测试 → Console 固定客户端并验证对应按钮。关闭/缺失新方法时保持既有受限行为，不改道旧 Get、匿名或 App 写入。Auth 已固定包含此方法的 API，发布和精确路由交接见 [UC027 发布与验证](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md#auth-027-delivery)。Gateway/Console 是否完成以各自验证记录为准。

## UC040 应用权限治理

[应用权限治理契约](../../auth-center/query-contracts/application-permissions-management.md)登记独立 `auth_center.v1.application_permission_management.ApplicationPermissionManagementService`。GetApplicationPermissions、ManageApplicationPermission 分别使用 Auth HTTP `POST /v1/application-permissions:get` 和 `POST /v1/application-permissions:manage`，Gateway 增加 `/auth-center`。两条路由仅 Admin Console surface，通过 SESSION 换发 Auth audience USER JWS。Auth 对每次请求在线复核当前完整平台管理员。成功及错误均为 `private, no-store`，Gateway 验收覆盖 Public 和 Developer surface 拒绝、Body 及限流边界，沿用旧审核、运维、本人入口各自的路由。

## UC041 资料审核历史权限

[资料审核历史访问契约](../../auth-center/query-contracts/review-history-access.md)登记独立 `auth_center.v1.review_history_permission_management.ReviewHistoryPermissionManagementService`。目标 Get 与 Manage 绑定 Auth HTTP `POST /v1/review-history-permissions:get`、`POST /v1/review-history-permissions:manage`，本人发现绑定 `GET /v1/users/me/review-workspace-permissions`，Gateway 路径增加 `/auth-center`。仅 Admin Console surface 接入，使用 SESSION 换发 Auth audience USER JWS。目标方法在线复核完整平台管理员，本人方法仅确认当前有效 USER 与账号代际。HTTP 成功与错误为 `private, no-store`。App 的历史读取经其另行登记的 App audience 路由。

## UC020 同账号 Session 管理

独立 `auth_center.v1.session_management.SessionManagementService`，由默认关闭的 `AUTH_SESSION_MANAGEMENT_ENABLED` 控制：

| Method | Auth 内部路径 | RPC | Gateway 模式 | 成功状态 |
| --- | --- | --- | --- | --- |
| POST | `/v1/users/me/sessions:list` | SessionManagementService/ListOwnSessions | DIRECT | 200 |
| POST | `/v1/users/me/sessions:revoke` | SessionManagementService/RevokeOwnSessions | DIRECT | 200 |

公网路径加统一 `/auth-center` 前缀。只传唯一 x-iwut-session，不先换 JWS；Auth 在只读/命令最终事务重新检查当前 Session，不刷新 lastUsedAt。严格 ProtoJSON、16 KiB、无 query、no-store。Gateway 实际清单与三协议验收另行交付；新方法未启用时不回退至匿名或普通 JWS 路径。
