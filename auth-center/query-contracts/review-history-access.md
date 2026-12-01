# 三类审核历史访问

状态：`ACCEPTED`（2026-11-30，资料审核首版）。权限名和策略见 [UC-AUTH-041](../use-cases/UC-AUTH-041-manage-review-history-access.md)。本契约仅发布资料审核历史。App 拥有历史数据及分页，Auth 拥有授权与身份投影。

## 审核工作台的读写能力

以下矩阵适用于已接受的资料审核首版。版本与脚本仍待审，各类型之间无权限推导。

| 当前用户对该类型的精确权限 | 待审及原决定操作 | 已审核「我的决定」 | 已审核「全部」 |
| --- | --- | --- | --- |
| 仅原审核权限 | 按现有审核门禁 | 可读本人实际作出的决定 | 无 |
| 仅历史只读权限 | 无 | 无独立的本人模式 | 可读 |
| 两项均有 | 按现有审核门禁 | 可读 | 可读 |
| 两项均无，包括仅完整平台管理员 | 无 | 无 | 无 |

建议 App 的历史列表与历史详情带明确的模式，`MINE` 对应精确审核权限，`ALL` 对应精确历史读权限。MINE 的决定人由经验证的 App audience USER JWS 中的 Auth ID 推导。表单不提交可信决定人，猜测历史 ID、资源 ID 或续页不能越过模式和权限。ALL 可包含调用者自己的决定。没有可验证决定人来源的历史不得进入 MINE，不以当前审核员、资源所有者、空标识或系统账号替代。哪些终态、历史迁移资料、理由与快照可以显示由 App 逐类定义。历史-only 首期使用专用最小历史详情，旧待审详情保持原权限。历史列表、详情及错误由 App 复核当前请求权限，续页绑定调用者、类型、模式和查询，防止不同身份或范围搬用。

## Auth 管理和本人发现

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

资料审核决定人展示依赖单独的 [App 内部批量投影](profile-review-decision-actor-handles.md)。已接受的历史访问权限矩阵与管理接口沿原契约。
