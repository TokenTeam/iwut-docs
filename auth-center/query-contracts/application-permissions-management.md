# 应用权限详情与人员表摘要

状态：`ACCEPTED`（2026-11-28）。权限和目标策略取自 [UC040](../use-cases/UC-AUTH-040-manage-application-permissions.md)，旧端点见 [UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md) 与 [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md)。

## 目标查询和写入

使用独立 `auth_center.v1.application_permission_management.ApplicationPermissionManagementService` 的 `GetApplicationPermissions` 和 `ManageApplicationPermission`，Auth HTTP 路径为 `POST /v1/application-permissions:get` 与 `POST /v1/application-permissions:manage`，均绑定 `body: "*"`，Gateway 加 `/auth-center`。通过 Admin Console SESSION 换发 Auth audience USER JWS，要求签名的 `auth.platform-admin.manage` 和 Auth 事务中当前完整管理员在线资格。

| 入口 | 最小契约 |
| --- | --- |
| Get | 正文 `subjectAuthId`。返回 `subjectAuthId`、`accountStatus`、共享 `permissionRevision`、固定五项 `permissions`。 |
| Manage | 正文 `subjectAuthId`、一个精确 `permission`、`action=GRANT\|REVOKE`、正数 `expectedPermissionRevision` 与去除两端空白后 1–1024 UTF-8 字节的 `reason`。成功回执返回目标、当前账号状态、变更的单项 `permission/granted/effective` 和提交后的 `permissionRevision`，然后用新 Get 刷新详情。 |

Get 每项含 `permission`、`granted`、`effective`、`grantBlockers`。顺序固定为资料审核、版本审核、应用查询、暂停、恢复，对应：

1. `app.profile.review`
2. `app.version.review`
3. `app.application.search`
4. `app.application.suspend`
5. `app.application.restore`

五项从同一目标快照构造，即使全为 false 也返回五项。ACTIVE 与 DISABLED 用户都可由完整管理员授撤。DISABLED 时保留 `granted`，五项 `effective=false`。授权动作按 `granted` 和 `grantBlockers` 判断，撤销按 `granted` 判断。目标禁用既不产生 `ACCOUNT_DISABLED` blocker，也不禁用管理控件。两项审核的正常 `grantBlockers` 为空。运维的主邮箱和部署恢复门槛独立于当前账号状态。

Get 同一事务校验一次运维邮箱依据。邮箱 v3 主目录或登录角色缺失、损坏或读取失败时整份查询不可用，不能合成 `EMAIL_REQUIRED` 或伪造五项状态。恢复未就绪则对三项运维返回明确授予阻碍。普通禁用保留主邮箱，具备合法邮箱与就绪配置时读、授、撤均可进行。若邮箱目录真的不可用，统一 Get 暂时无法为客户端提供完整基线。两项审核的写入和运维 REVOKE 独立验证权限 revision，无需读取邮箱。运维 GRANT 仍校验邮箱目录及部署恢复事实。单项 Manage 回执与该项的事务提交一致，提交后的详情刷新失败应单独展示。

新旧 Manage 的目标状态和单项写入谓词一致，保留原消息形状。旧审核 Get 保留 DISABLED 404，通过新 Get 取得禁用目标授权事实、有效状态及共享 revision。旧运维 Get 仍是完整授予门槛的权威读取。旧运维 REVOKE 回执含提交后的三项授权与有效状态和共享 revision，`grantBlockers` 只记录该回执已确认的部署阻碍；邮箱条件由后续 Get 确认。

Proto 工作提交为 `af0c2afcd73de9747f3bdcd5502c93778e586254`。输入包含 `GetApplicationPermissionsRequest`、`ManageApplicationPermissionRequest`，行动枚举的零值为 UNSPECIFIED。Get 返回 `ApplicationPermissions`，包含五项 `ApplicationPermissionState`。Manage 返回独立 `ApplicationPermissionChanged`，包括 `subjectAuthId`、`accountStatus`、`permission`、`granted`、`effective` 和 `permissionRevision`。账号状态复用 `auth_center.v1.developer_status.AccountStatus`。五项 permission 采用精确字符串。Get 的 `grantBlockers` 采用现有大写门槛 ID，严格 ProtoJSON 明确输出各项布尔及空数组。

稳定错误原因按 400 `INVALID_APPLICATION_PERMISSION_REQUEST`、401 `INVALID_USER_IDENTITY`（缺身份沿公共 `USER_IDENTITY_REQUIRED`）、403 `APPLICATION_PERMISSION_FORBIDDEN`、404 `APPLICATION_PERMISSION_SUBJECT_UNAVAILABLE`、409 `APPLICATION_PERMISSION_CONFLICT`／`APPLICATION_PERMISSION_GRANT_BLOCKED`／`PERMISSION_REVISION_EXHAUSTED`、413 `APPLICATION_PERMISSION_REQUEST_TOO_LARGE`、429 `APPLICATION_PERMISSION_RATE_LIMITED`、503 `APPLICATION_PERMISSION_UNAVAILABLE`。授予被拒通过 ErrorInfo 标示已确认的 blocker。

HTTP 严格 JSON，正 int64 用十进制字符串，布尔 false 和空 blockers 数组显式输出。成功及错误均为 `private, no-store`。授权先于目标读取。建议错误分类沿既有入口：非法命令 400、无效身份 401、权限不足 403、不可管理目标 404、授予／撤销门槛及并发冲突 409、超限 413、限流 429、必要数据或事务故障 503。非法权限、重复动作、未知提交或损坏资料不能变成部分成功。返回只限五项管理状态，不返回邮箱值、完整 principals 权限、内部审计或额外会话凭据。按原操作能力划定读写额度，评估新旧入口并行时的总容量。

`AUTH_APPLICATION_PERMISSION_MANAGEMENT_ENDPOINTS_ENABLED` 默认关闭，只控制新 service 注册，启用依赖 USER 端点与身份签发。新入口独立使用每实例每管理员每分钟 60 次读取、10 次修改和有界身份桶。旧接口沿各自限额。请求上限 16 KiB，不接受 URL query。无需新集合、迁移或密钥。

## 人员表的应用权限摘要

[UC039 现有人员表](personnel-governance-table.md) 每个返回行已经在同一受权 Mongo 事务内给出两项权威摘要，`applicationReview` 统计 0–2 项，`applicationOperations` 统计 0–3 项。五个 ID 无交集，生效规则一致。Console 可在严格解码和范围校验之后，对同一行做这两次独立加法：

```text
应用权限已授予数 = applicationReview.grantedCount + applicationOperations.grantedCount
应用权限有效数   = applicationReview.effectiveCount + applicationOperations.effectiveCount
```

结果满足 `0 ≤ 有效数 ≤ 已授予数 ≤ 5`。零授予可省略一组，禁用仍显示保留授予及零有效。出现缺失、非法或不可用摘要时报告读取错误，不能把缺失一组补成零。相加仅用于同一行展示，逐项详情仍必须用统一 Get，且浏览器每页无需增加查询。该过渡同时适用于默认管理员名单和聚合搜索两种来源，无需改动既有名单 DTO 或游标。

拟通过新端点统一后端详情与治理动作。若产品还要求后端在人员表直接提供 `applicationPermissions`，须另开响应版本或独立 RPC，并在新响应中使用合并摘要。当前 Console 按严格 JSON 解码并验证必需字段，原响应加入新字段会被旧客户端拒绝，替换现有两字段也会破坏旧客户端。迁移时旧响应继续原样可用，新响应沿原分页、授权、状态和最小披露规则，游标按版本绑定。只有客户端将统一摘要当作权威线字段时才需要这个版本。
