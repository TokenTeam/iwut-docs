# 人员治理表格查询

状态：`ACCEPTED`（2026-11-28）。本契约定义 [UC039 人员治理表格增量](../use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-personnel-governance-table) 的读模型。页面与浮窗由 [Console UC015](../../console/use-cases/UC-CONSOLE-015-manage-platform-governance.md) 定义。

## 首屏范围

| 方案 | 空输入时的行为 | Auth 成本和披露 |
| --- | --- | --- |
| **现有管理员名单（已接受）** | 显示所有已授予平台管理员资格的当前 USER，包括禁用成员。提交搜索后，普通用户也可命中，清除后回到名单首页。 | 沿 UC021 已接受的名单范围，扩展每行人员治理摘要。使用有界稀疏管理员选页计划。 |
| 默认全员 | 可不输入条件遍历所有 ACTIVE / DISABLED USER。 | 新的全员枚举能力。须先审核调用范围、目的和限流，再设计可见人员的服务端索引及分页。如采用独立的可见状态索引，可按 Auth ID 进行 keyset 分页。仅在唯一 Auth ID 索引上跳过其余主体，无法为选择性读取承诺固定开销。 |
| 只有搜索 | 未提交条件时显示指引。 | 只需复用 UC039 已有索引和有界查找。查看或交接管理员时需要先知道目标标识。 |

首版没有账号状态、开发者资格或权限类别的服务端筛选及自定义排序，也不返回全量条数。移除页面级 Tab 及切换单人详情区块只改变导航。若后续接受全结果筛选，应在 Auth 选页前执行，并绑定请求及游标，明确例如「持有至少一项」「全部」「仅当前生效」的不同谓词。固定状态可评估按等值状态和 Auth ID 的索引范围。权限类别、数量或有效性及与搜索的 AND 组合，需验证实际索引顺序、低命中密度和延迟。若需派生索引，再明确事务维护、覆盖验证和迁移。浏览器对本页做隐藏，不能得到全结果筛选的分页、总数或无结果结论。

## 查询与最小行

在现有 `auth_center.v1.managed_user_search` package 下使用独立 `PersonnelGovernanceQueryService/ListPersonnel`，原生 gRPC 与 Auth HTTP `POST /v1/personnel-governance:query`，HTTP body 为 `*`。Proto 工作提交为 `b7391479ad55993146ffe01d3e6d811f7a4b4142`。Gateway 使用 `POST /auth-center/v1/personnel-governance:query`。旧 UC021 List/Get/Manage/名单及 UC039 SearchUsers/LookupUsers/SearchDirectory 的字段、路由和解码保持原契约。

请求显式选择来源 `ADMIN_ROSTER` 或 `SEARCH`。前者要求省略 query，后者要求原样提交同一个非空 query。两种来源都只披露 ACTIVE 或 DISABLED USER。SYSTEM 与已注销主体沿现有边界排除。共用 `items`、`nextPageToken` 和本页 `observedAt`。页长省略或取 0 时为 20，其余只接受 3–50，保留搜索首页全部精确命中的空间。名单按 Auth ID binary 升序，搜索沿[已接受的命中优先级、去重和续页](managed-user-directory-search.md#结果次序去重与续页)。搜索项只带最高优先的 `matchType`，名单省略此字段。搜索可返回空页加续页，禁止把未穷尽结果显示为无命中。切换来源、查找条件或页长时重开首页。请求上限 16 KiB，HTTP 拒绝 URL query、未知、重复及 null 字段，原生请求拒绝未知与重复字段。

| 字段 | 语义 |
| --- | --- |
| `authId` | 正式目标，打开详情和治理写入以此为键。 |
| `developerHandle` | 规范小写的已核验占用或明确空值。和 Auth ID 组成双行身份单元格。按 [UC013](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011) 和 [UC039](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007) 验证，不由开发者资格推导。 |
| `accountStatus`、`developerStatus` | ACTIVE 或 DISABLED，及 UC039 已接受的可空开发者状态。未设 handle 与未申请 Developer 是两个独立事实。 |
| `platformAdministrator` | 独立 `granted`、`effective`。完整四项集合按 [UC021](../use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-001) 作为一项资格展示。部分平台管理员集合属于损坏，整页失败。 |
| `applicationReview` | `grantedCount`、`effectiveCount`，范围 0–2。只统计 [UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md#br-rvw-002) 的 `app.profile.review`、`app.version.review`。 |
| `applicationOperations` | 同样两项计数，范围 0–3。只统计 [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-001) 的 `app.application.search`、`app.application.suspend`、`app.application.restore`。 |
| `script` | 同样两项计数，范围 0–4。只统计 [UC038](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#br-smp-001) 的 `app.script.review`、`app.script.publish`、`app.script.suspend`、`app.script.restore`。 |

三类权限摘要均满足 `0 ≤ effectiveCount ≤ grantedCount ≤ 本类总数`。ACTIVE 时有效数等于已授予数。DISABLED 保留已授予数，有效数为 0。界面每类只占一行，同组多项显示数量；已确认无授予的组可省略，禁用仍显示授予数量和未生效状态。Developer 暂停或退出、个人邮箱和系统恢复就绪状态不改变上述计数。有效只表达 Auth 账号与授权的当前状态，具体 App 或脚本操作仍按资源、状态和自身权限检查。独立授权之间无推导。

HTTP 字段 presence 明确。已知无 handle 或无 Developer 状态为 `null`，合法的 `0`、`false` 必须输出，空页为 `[]`。缺失字段、非法计数或必要数据损坏按协议／服务失败处理。响应不披露邮箱、姓名、资料、原始权限数组、精确授予项、版本、blockers 或写入基线。邮箱仅保留现有完整精确命中类型。没有可由浏览器提交任意 Auth ID 列表的补齐入口。

## 同一事务与索引

当前 Auth 实现已在一次 `WithAuthTransaction` 内完成名单或聚合查询的调用者复核、选页和 handle 归属核验。默认名单的旧响应缺 Developer 状态和四类摘要，聚合搜索已有 Developer 状态但没有权限摘要。四类授权、账号及 Developer 状态均来自 `auth_principals` 同一 USER 主体。没有 App Center RPC 或独立权限表依赖。

两个来源共用授权及最终投影。读取已选主体的 `permissions` 与正数 `permissionRevision`，沿正式权限解析和 UC021 完整集合验证。在同一事务中按搜索最终结果（至多 50 个 Auth ID）或名单含探底行（至多 51 个）使用现有 `auth_id_unique` 有界批量点读，按选页次序组装。缺行、重复、非法或矛盾数据使整页不可用。handle 核验沿用现有索引，只对实际返回行追加权限计算，搜索的候选扫描不读取邮箱恢复信息或逐项调用治理 Get。摘要无需新集合、权限回填或跨服务缓存。

原 UC021 代码用 `authId > after`、四项管理员能力的 `$in`、`authId` 排序和 `pageSize + 1` 返回限制。`auth_id_unique` 可供排序，但限制返回数不限制检查普通用户的键数。新方法使用 `{permissions: 1, authId: 1}` binary multikey 索引 `personnel_administrator_permission_auth_id`，显式执行四路等值 keyset，每路只取 Auth ID，最多 `pageSize + 1` 条，再进行有界排序、去重与完整集合验证。空白或低密度管理员名单无需扫描普通用户。四路包含所有固定项，可发现缺少管理者标记的部分权限集合。探底不读取 handle 或构建权限摘要，续页停在最后实际返回的 Auth ID。启用时由 Auth 初始化新索引及既有开发者归属索引，无派生字段回填。旧名单保持原有查询。

隔离 Mongo 8.2.12 实测 50,000 条模拟主体，每隔 1,800 条放一个管理员。页长 20，加一个探底时，现行查询检查 37,801 个索引键和主体。指定复合索引后，四路 `SORT_MERGE` 检查 90 个键并读取 21 条主体。尾部仅剩 7 个管理员时，现行查询检查 13,999 个键，复合索引检查 28 个键并读取 7 条主体。该实验验证查询计划方向。实现验收还需检查禁用成员、损坏部分集合、索引缺失与生产数据分布。

搜索沿 UC039 的三元组 READY 与查询代际、原有候选预算、邮箱绑定复核和开发者归属规则。该依赖只用于 SEARCH。名单可独立读取；搜索未就绪返回不可用，不回退为名单或空结果。

## 权限、续页与详情

每一页只供 Admin Console，通过 SESSION 换发 Auth audience USER JWS。检查 `auth.platform-admin.manage`，在同页事务重新复核当前 ACTIVE 操作人、账号代际、初始化标记及完整管理员集合。独立应用目录、Reviewer 和脚本运维身份继续使用各自现有接口。新增受控游标与旧接口游标隔离，绑定调用者、账号和权限代际、来源、页长、时效与后续位置。首个游标 10 分钟有效，续页不延长。搜索保留 UC039 的 query 摘要和索引代际绑定。跨页读取新观察，撤权或重授后的旧游标无法续页。响应与错误均 `private, no-store`，查询、游标和行禁止进入 URL、持久缓存或日志。非法请求和游标分别用 `INVALID_PERSONNEL_GOVERNANCE_REQUEST`、`INVALID_PERSONNEL_GOVERNANCE_PAGE_TOKEN`（400），其余沿聚合查询同类错误。

部署入口 `AUTH_PERSONNEL_GOVERNANCE_ENDPOINTS_ENABLED` 默认关闭。启用需既有 USER 端点和 Auth audience 身份签发，并注入单独生成的 32 字节随机密钥的 Base64 `AUTH_PERSONNEL_GOVERNANCE_CURSOR_KEY`。名单、搜索及旧方法的游标用途相互隔离。新方法两个来源、HTTP 与原生共用每实例每管理员每分钟 30 次、全局每分钟 150 次及 4 个在途请求，超出返回限流提示。旧方法沿用各自预算。若既有聚合查询索引已为 READY，直接复用。否则按 UC039 运行 `auth-center migrate-managed-user-directory status` 与 `apply`，仅搜索等待 READY。

页面每次加载、刷新或翻页发一个人员表请求。单人详情按选中 Auth ID，打开对应区块时才读该区块的专用 Get。读回可能比表更晚，必须依各自现有错误和版本规则处理。写入仍依正式 Get、原因、并发修订及独立命令，不用表格摘要授权或批量写。

| 详情区块 | 专用 Get 与写入边界 |
| --- | --- |
| 平台管理员 | [UC021](../use-cases/UC-AUTH-021-manage-platform-administrators.md) `GetPlatformAdministrator`。`ManagePlatformAdministrator` 仍整组授撤，保留最后有效管理员保护。 |
| 应用审核 | [UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md) `GetApplicationReviewPermissions`。`ManageApplicationReviewPermission` 单次只改一项。禁用目标现有 Get/Manage 返回不可用，表仍可显示保留的授予数量及当前失效。 |
| 应用运维 | [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md) `GetApplicationOperationsPermissions`。管理命令仍逐项，暂停/恢复具体应用由 App 单独处理。 |
| 脚本 | [UC038](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md) `GetScriptPermissions`。管理命令仍逐项，具体脚本操作按其独立权限。 |
| 账号状态 | [UC022](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md) `GetUserAccountStatus`。使用专用账号修订执行禁用或恢复。 |
| Developer 资格 | [UC023](../use-cases/UC-AUTH-023-suspend-and-restore-developer.md) `GetManagedDeveloperStatus`。使用专用 Developer 修订执行暂停或恢复。目标 404 沿原规则，若需确认「尚未申请」，只对该人员做当前的精确摘要读回。 |

权限组仍使用共享 `permissionRevision`。正式写入成功后重读当前页和所选详情。状态变化导致行退出当前名单时保留清晰的刷新结果，不使用旧行继续写。
