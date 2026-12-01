# UC-CONSOLE-015：管理平台人员资格与可用状态

状态：`ACCEPTED`（2026-11-04 本人运维发现、2026-11-08 平台应用发现与人员精确定位修订均获用户明确接受并授权串行实现）。2026-10-30 已 ACCEPTED 的人员治理与受限运维基线继续有效；本次联动 UC-AUTH-027 的本人读取，现已由本轮用户明确接受并授权实施；不依赖先前自行接受的授权，交付/联合验收状态仍单独跟踪。

本次动态脚本 Scope 增量：`ACCEPTED`，2026-11-18。此前实现记录对应原有行为。

2026-11-28 [人员治理统一查找](#人员治理统一查找)和[默认管理员名单显示开发者 ID](#默认管理员名单显示开发者-id)增量均为 `ACCEPTED`，本地联验与预览切换已完成。

2026-11-28 [单页人员治理](#单页人员治理)增量为 `ACCEPTED`，本地联验与预览切换已完成。[合并应用权限](#合并应用权限)增量已接受，按 Auth UC040 接入。

## 用户目标与权威边界

获授权人员在 Admin Console 按明确目标管理平台管理员资格、两项应用审核权限、两项应用运维权限、账号禁用与恢复、Developer 暂停与恢复，以及 Application 平台暂停与恢复。登录 Admin Console 仅建立会话，不授予任何上述资格；Reviewer 可以继续独立使用既有审核页面。

业务规则分别引用 Auth [UC004](../../auth-center/use-cases/UC-AUTH-004-manage-reviewer-permission.md)、[UC021](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md)、[UC022](../../auth-center/use-cases/UC-AUTH-022-disable-and-restore-user-account.md)、[UC023](../../auth-center/use-cases/UC-AUTH-023-suspend-and-restore-developer.md)、[UC027](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md)和 App [UC028](../../app-center/use-cases/UC-APP-028-suspend-and-restore-application.md)。本用例只规定前端结构、确认、读取和错误隔离，不另建角色、权限来源、治理状态机或客户端审计事实。

不包含初始化/应急恢复、全用户浏览、任意权限编辑、账号注销、Developer 开通审批、批量动作、计划任务或审计列表。已接受的人员定位范围见[人员治理工作台与共享人员定位](#人员治理工作台与共享人员定位)。没有对应查询 API 时不以本地缓存、Developer 应用列表或审核队列拼出全平台目录。

## 当前登录者的能力发现

BrowserSession 只有会话身份及代际信息，没有 role 或 permissions。Admin 域名、登录邮箱、Developer 状态、曾经操作成功、另一个目标的权限状态都不能成为当前调用者的授权依据。

### 已核实的可用读取

1. 在当前 Session 内显式调用 `GetPlatformAdministrator({subjectAuthId: session.authId})`。它不是面向所有用户的“查询自己角色”接口，没有 self 特例。
2. Auth transport 要求 Auth audience USER JWS 含 `auth.platform-admin.manage`；repository 的 `RequireAdministratorTx` 还在线复核当前账号/身份版本、初始化标记、完整管理集合及有效状态。鉴权先于目标查询。
3. 成功资源只包含 `subjectAuthId`、`accountStatus`、`membership`、`effective`、`permissionRevision`、`grantBlockers`，不返回原始 permissions。仅当目标严格等于当前 authId、资源完整合法且为 ACTIVE / GRANTED / effective=true，前端才能把它用作“本次已确认完整平台管理资格”的观察。
4. 根据 [BR-ADM-001](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-001)，该完整资格对应固定四项管理能力：`auth.platform-admin.manage`、`auth.reviewer.manage`、`auth.account.manage`、`auth.developer.manage`。这是依据权威固定集合解释响应，不是从响应解析出任意权限，也不包含任何审核执行权或 App 运维执行权。部分管理集合属于服务端不一致状态，不按四个可选角色展示。
5. `403 + PLATFORM_ADMIN_FORBIDDEN` 只关闭平台人员治理范围，不清理 Reviewer 读模型、不删除 Cookie、不声称 Session 失效。503/入口不可用与协议错误不能解释为“不是管理员”；页面显示无法确认，并允许明确重读。
6. 既有交付基线中，完整平台管理员才可调用 `GetApplicationOperationsPermissions(session.authId)` 发现自己的 App 运维权；它不能供普通运维人员调用。本次已接受替代链见下节，不扩大旧 Get 的资格，不先开放未交付的新入口。

人员治理与 App 运维的能力观察按 Session 和各自读取 attempt 隔离；人员治理确认完整管理员资格前不发治理目标查询，App 运维按下节独立发现。重新进入、Session 变化、自我资格变更后重新读取，不能将上次能力缓存当作持久权限。

### 本人运维能力发现（本次修订）

权威结果与失败语义引用 Auth [BR-AOP-007](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-007)、[BR-AOP-008](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-008)，不从管理 membership、App OR 状态读取或旧 JWS 推导。审核并交付后，应用平台运维页面独立调用 `GetOwnApplicationOperationsPermissions`，不以 `GetPlatformAdministrator` 成功为前置；完整管理员发现仍只控制人员治理范围。

1. 使用当前 BrowserSession/attempt 发起一次明确本人读取，空请求且不传 authId/permission 清单。成功资源必须匹配当前 Session authId、正数精确 int64 permissionRevision 与完整 effectivePermissions 集合。HTTP 缺字段、null、错类型、非法/重复 ID、错主体或非法版本均为协议失败，不用生成器 repeated 默认值补成 `[]`。合法但不认识的新增 ID 不影响资源解码，但不赋予本客户端任何新动作。
2. 只按认识的精确 `app.application.search` / `app.application.suspend` / `app.application.restore` ID 分别控制目录与对应动作，并结合专用 Application 状态及双 revision。成功 `[]` 关闭 App 目录与运维私有目标范围及写操作，说明当前无这两项权限；不关闭人员治理或 Reviewer。仅一项失效只关闭该动作/确认，另一项仍以当前成功观察为准。
3. 失败是“无法确认”，不是“无权限”；禁止据旧快照发新命令，不保留可操作的旧确认。状态 GET 的成功只证明两项的 OR，不反推具体写权；新读取未交付/关闭/失败时不得自动回退旧管理员 GET 或以 App 写入试探。原本可用的按已知 App ID 只读入口仍由 App OR 鉴权独立保护，失败时清理其目标内容，不混淆两个读取结果。
4. 打开确认和实际提交前，分别完成当前 Session/attempt 的明确本人读取及目标专用 availability 核对。两个服务不是原子快照；subject/permissionRevision/精确集合或目标双 revision 与已确认基线不符时使确认失效，要求重新读取、重新明确确认。共享 permissionRevision 也可能因其它人员权限变化而前进，不能推断是哪项变化或自动替换确认；较低版本不得覆盖同 Session 的已知读取下界。
5. 本人 permissionRevision 仅用于观察与旧确认失效，不是 App 授权证明，不新增 App 命令参数。App 命令继续各自服务端精确鉴权；读取后撤权仍存在 Auth BR-AOP-004 的短期 JWS 边界，不宣称即时撤权。
6. 能力只存在当前私有页面/Query 内存，不进入 BrowserSession、URL、本地存储或遥测，不返回/解析原始 JWS，不轮询续权。Session 换代、离页、目标切换、迟到响应和未知写结果沿本文既有 attempt/Query 身份隔离；旧拒绝或 ACK 不能处理新页面或新 Session。

### 历史缺口与交付边界

以下记录此前缺口，2026-11-08 本工作包按新固定API与明确接受设计接入；不能把历史待实现描述当作当前接口不存在。2026-11-04 已从[本人运维权限发现提案](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/2026-11-04-own-application-operations-permissions-proposal.md)展开为 UC-AUTH-027/本 UC 的已接受修订。设计依赖已有闭合方案，但 API/Auth/Gateway/Console 均未实施或联合验收，以下旧交付边界继续有效。

独立 App 运维人员可以合法不具备平台管理员资格。当前 `GetApplicationOperationsPermissions` 同样要求调用者是完整平台管理员，即使 subject 是自己也没有例外；`GetApplicationPlatformAvailability` 只证明调用者拥有两项运维权中的至少一项，响应没有指出是哪项。因此现有 API 无法向这类调用者权威区分 suspend-only / restore-only / both。

本次设计选择新增本人最小 RPC，而不放宽既有目标 Get/Manage、不扩充 BrowserSession。Auth 拥有人员权限及本次权威投影，API/Gateway 交付边界见 UC027 和[待审路由增量](../../platform/contracts/auth-center-api-routing.md#uc027-本人运维权限读取)；Console 不自行增加后端授权规则。

在该依赖交付前，完整平台管理员经上述自查询获得明确运维权的链路可实施；非平台管理员运维人员保留独立“应用平台运维”入口和按已知 Application ID 的状态读取，但不通过 OR 读取成功展示成两项均已授权，不为试探权限发送写命令，也不把不可确认的精确权限当作已拒绝。其精确操作控件保持不可用并解释能力尚无法确认。此缺口不阻塞平台人员治理或 Reviewer 页面；不能宣称已支持全部运维角色。

## 页面结构与导航

Admin 主导航保留“版本审核”“资料审核”，增加相互独立的“平台人员治理”“应用平台运维”。入口存在不代表获授权；每个页面先完成自己的能力观察。人员治理页面包含以下功能分区，结构不规定具体视觉样式。

| 分区 | 目标与读取 | 可用操作 |
| --- | --- | --- |
| 平台管理员 | `ListPlatformAdministrators` 的真实分页名单；另支持明确 authId 查询 | 完整管理集合 GRANT / REVOKE |
| 应用审核权限 | 已知 authId；`GetApplicationReviewPermissions` | 分别管理 `app.profile.review`、`app.version.review` |
| 应用运维权限 | 已知 authId；`GetApplicationOperationsPermissions` | 分别管理 `app.application.search`、`app.application.suspend`、`app.application.restore` |
| 账号状态 | 已知 authId；`GetUserAccountStatus` | DISABLE / RESTORE |
| Developer 资格 | 已知 authId；`GetManagedDeveloperStatus` | SUSPEND / RESTORE |

目标输入在用户明确“读取”后生效；编辑输入不会逐键请求，也不悄悄把旧资源上的按钮改绑到新 ID。成功资源显示精确目标 ID 与该能力最小状态。变更目标、切换分区、失权或离页清除旧确认与原因草稿；不在 URL、持久化存储或通用遥测中保存原因。

只有管理员名单存在全量分页 API。该名单只表达已保存 GRANTED 的人员（可能包括 DISABLED），不伪装成所有用户或所有有效管理员；使用服务端 `nextAfterAuthId`，跨页不宣称快照，提交前重新读目标。其他分区保留已知 authId 的目标表单，并按下节新增仅完整管理员可用的精确人员查找，不造全体人员表格。

应用平台运维页面独立按已知 Application ID 读取 `GetApplicationPlatformAvailability`，显示 lifecycle 与平台可用状态及必要变更时间。只持有 suspend 可以读取但不能 restore；反之亦然。应用不在 Developer 所有权列表中不妨碍已授权运维；运维读取不额外索要公开资料、owner、OAuth、发布或审核内容。

## 平台应用发现与人员精确定位（2026-11-08 修订）

### 共用表格与分页

资料审核、平台人员治理和应用平台运维共用表格外框。可分页的列表在表格上方显示当前页、本页条数和上一页／下一页。支持调整页大小的列表在同一区域提供「每页条数」。切换页大小时保留已提交的查找与筛选，从第一页重新读取并重建游标链。各页面和各查询范围独立维护服务端游标，并按各自权限读取。翻页依据服务端游标，条数按当前页返回结果显示。

### 平台应用目录

在 `/governance/applications` 的「应用管理」卡片，有目录查询权限的人员使用同一个输入框填写技术名称片段或完整 Application ID。目录表格显示技术名称、Application ID 和独立的生命周期、平台状态、归档状态。平台状态、管理员 Auth ID、生命周期和归档状态收在更多筛选中。点击目录行的「查看应用详情」，在浮窗中按权限展示应用摘要与运维状态。浮窗顶部集中显示三个独立的状态维度，关闭后返回原查找位置。业务权威为 [App UC051 / BR-APP-063–066](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md) 与[目录读契约](../../app-center/query-contracts/platform-application-directory.md)；精确search grant、本人与管理读取及签发以 [Auth UC027](../../auth-center/use-cases/UC-AUTH-027-manage-application-operations-permissions.md)、UC010为准。

本人读取独立识别 `app.application.search`，不先要求完整管理员。search-only可查目录及最小摘要但不能暂停/恢复；没有search的运维人员仍按已知ID读取其专用状态。人员治理的目标权限资源按三项完整集合严格解码并逐项授撤，不把新ID映射为另一动作。成功空集合、未知权限ID和读取失败继续严格区分；只缺暂停/恢复不能清search-only的目录。

`SearchPlatformApplications` 使用 `POST /app-center/v1/platform/applications:search`，正文为 query，不包请求外层。确认拥有目录权限后，进入页面即读取空筛选第一页。提交时去掉关键词的首尾空白，以 `nameContains` 查询技术名称。关键词为有效 Application ID 时，并行发起单独的精确 ID 查询。两项请求同时应用已提交的管理员与状态筛选。合并结果按 Application ID 去重，精确命中排在第一页首行，其余结果沿名称查询的顺序和游标继续分页。结果只显示最小摘要，技术 revision 不作为普通提示。

目录采用[共用表格与分页](#共用表格与分页)。名称查询默认每页 20 条，可选 10、20、50、100 条。精确命中未出现在名称查询的第一页时，可在该页额外显示一行。沿名称查询的服务端 token 续读，可通过本次筛选已使用的 token 返回上一页。短页或空页持有 token 时仍可继续。重新提交筛选重建分页链，每页保留名称查询的 asOf。首次读取在目录区域显示加载状态。搜索、刷新和翻页等待期间保留上一批结果，待当前结果读齐后替换。读回之前暂停旧行的详情操作。权限拒绝和无效响应清除相应结果。

打开详情时，有目录权限则调用 `GetPlatformApplicationSummary`（`GET /app-center/v1/platform/applications/{application_id}`，无 query 别名）读取摘要。有运维权限则同时调用专用 availability 接口读取运维状态。生命周期和平台状态优先使用专用读取，其次使用授权取得的摘要。归档状态来自摘要。状态尚未取得时显示占位。仅使用专用读取作为命令基线，打开确认和提交之前继续核对本人权限与目标双 revision。关闭浮窗、切换目标、翻页或提交筛选时清理先前目标及确认。运维命令成功后重新读取当前目录页及相关摘要。目录权限失效只清理目录与摘要，独立的运维状态、人员治理和审核读取按各自权限处理。

### 人员精确查找

在 `/governance/personnel` 目标区域增加Auth ID/完整邮箱两种方式，仅当前已确认完整管理员可发查询。权威为 [Auth UC039 / BR-USR-001–005](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md)。Reviewer、独立App搜索/运维者不能获得用户目录。

`SearchUsers` 使用 `POST /auth-center/v1/managed-users:search`，正文只有authId或email一个selector；不提供空查询、前缀/模糊搜索、分页/排序/总数或自动联想。Auth ID原值提交，邮箱语义引用Auth；不在前端剥离+tag/点号或自行定义规范化。邮箱仅在POST正文与当前表单内存，不进URL、持久存储、遥测或Query key。切换方式、修改输入、重新查询清旧结果/已选目标/确认，旧响应不能恢复。

结果只能零或一项，显示Auth ID、账号状态、nullable Developer状态及asOf，null为未申请。零项只说明没有匹配的可治理账号，不判定邮箱历史。返回不含邮箱/Profile/权限/revision。选择后以返回Auth ID读取当前治理模块专用Get，取得正式状态与revision，再走原确认/OCC；邮箱后来换绑不悄悄换掉已选主体。

人员搜索不用于Developer转让对象选择。它的拒绝与App目录/本人能力及Reviewer分开退场；明确Session失效沿既有Session恢复。三类发现只持有当前Session/attempt/Query私有内存，错误和成功验证private/no-store，旧成功/拒绝不处理新查询或新Session。

### 增量验收

覆盖none/search-only/suspend-only/restore-only/search+动作及完整管理员、Reviewer、owner无grant组合；同Session正式授撤后的新读取；三状态筛选、空页可继续、损坏与故障分型、选中摘要后专用读回、三项权限管理与旧确认失效。人员查找覆盖两个selector、零/一项、nullable Developer、DISABLED、邮箱归一化权威边界、改输入/换主体/旧响应、无目录权限和不用于转让。真实Auth授撤、Console Cookie链和React命令分别验收，不沿用后端绿色结果。

## 命令与确认

1. 所有操作先有本能力专用、当前成功读取；正常操作不展示技术 revision，也不提供手填 revision。
2. 用户选定单项动作并填写原因，再显示短明确确认，包含完整目标 ID、当前状态、所选权限/动作及实际将提交的原因。确认不是整页复杂编辑器；不得用“保存全部”把多项权限串成隐式批量写入。
3. 确认绑定打开时的 Session、目标、动作及基线。目标、权限观察或基线变化使旧确认失效；单次确认只发一个命令，在途禁止重复点击、自动重试与失焦提交。
4. 原因按对应后端的 UTF-8 长度与空白规则验证，确认内容与实际发送一致；不加入 actor、角色、声称的新状态或客户端审计事件。
5. 平台资格、两项审核权限与三项应用读取/运维权限共用目标 `permissionRevision`，但每条命令使用自己最新专用 GET 的资源。任何已观察到更高的同目标共享修订都会使旧确认失效并要求重读；不把其他分区的旧 permissions 拼接或据更高数字自动补写。
6. 账号命令只用 `accountRevision`，Developer 命令只用 `developerRevision`。App 命令同时使用同一次 availability 读取的 `lifecycleRevision` 与 `platformAvailabilityRevision`。精确 int64 使用 bigint/官方 ProtoJSON，不经 JavaScript number 转换。
7. 成功回执须匹配目标、动作状态与预期修订变化；App 回执同时核对 lifecycle 未被命令改变。已确认修订成为只增不减的读取下界。随后以专用只读接口核对当前状态，ACK 与读回失败分开表达，不因读回失败重发命令。

前端确认影响只引用后端规则：

- 撤销自身平台资格后退出平台人员治理，不撤销独立 Reviewer 或 App 运维资格；引用 [BR-ADM-001](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-001)。最后有效管理员保护由 [BR-ADM-003](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-003) 服务端事务执行。前端不能凭名单总数/当前页预测一定能撤销或禁用；`LAST_PLATFORM_ADMIN_REQUIRED` 显示明确阻止原因，不提供覆盖入口。
- 账号禁用与恢复的影响依 [BR-ACC-001](../../auth-center/use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-001)、[BR-ACC-002](../../auth-center/use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002)；恢复后需重新认证，不声称旧会话恢复。自我禁用需额外明确提醒将失去当前登录，之后由其他有效管理员恢复；安全退场优先于展示成功。若 Session 复核阻止消费 ACK，不能猜测是否提交成功。
- Developer 暂停不等于禁用账号或下架应用；只按 [BR-DEV-013](../../auth-center/use-cases/UC-AUTH-023-suspend-and-restore-developer.md#br-dev-013) 展示合法转换；恢复的邮箱门禁由后端判定，不把不可管理目标的 404 当成可申请 Developer 的空态。
- App 暂停、恢复依 [BR-APP-029](../../app-center/use-cases/UC-APP-028-suspend-and-restore-application.md#br-app-029)至 [BR-APP-037](../../app-center/use-cases/UC-APP-028-suspend-and-restore-application.md#br-app-037)；CLOSING/CLOSED 不可恢复，解除门禁不承诺可运行、不自动恢复 client 或发布配置，也不声称能收回已交付页面/数据。

## 错误、并发与私有数据隔离

治理能力与现有 `versions` / `profiles` Reviewer attempt 必须分开，不将治理请求包进现有某个审核边界。人员治理各能力、App 运维状态读取、suspend 和 restore 的拒绝分开归属；例如单项 restore 被拒绝，不能清掉仍可访问的 suspend、人员治理或审核页面。完整管理员资格明确失效时关闭依赖该 bundle 的人员治理范围，但不推断独立 App 权限同时失效。

| 返回/情形 | 前端处理 |
| --- | --- |
| `SESSION_INVALID` / 当前 `CONSOLE_SESSION_CHANGED` | 复用当前 Session 绑定恢复，清理旧 Session 所有私有范围、草稿、确认与在途消费资格；旧响应不能处理新 Session |
| 治理 401/403，未明确是 Session 拒绝 | 清理相应能力内容并关闭写入；401 可复核当前 Session，不能仅凭下游身份错误删除独立有效 Cookie；403 不触发全局登出 |
| 目标专用 404 | 清理该目标，显示不存在或不可管理；不合成为 NONE / ACTIVE / 未授予，不清掉同能力其他目标或独立 Reviewer |
| stale revision / 重复动作 / 非法状态转换 409 | 不乐观覆盖、不自动新 revision 重试；要求专用只读核对，之后重新确认 |
| grant/restore blocker、最后管理员保护、版本耗尽 | 显示对应明确门禁；不绕过、不借恢复其他资格强行重试 |
| 429 | 保留安全范围内输入，显示稍后重新读取/确认；不定时重放命令 |
| 只读网络/5xx | 可保留同能力旧快照并标记读取失败，但禁止基于失败读取发送新命令 |
| 写入断流、5xx、畸形成功、回执目标/状态/版本不符 | 结果未知，保留未知提示且停止进一步写入；仅显式只读核对，不暗示原命令一定成功或未执行 |

未知读回只说明当前事实，不证明哪个操作写成，也不能恢复旧原因或追加审计；用户核对后如仍需要动作，基于新读取重新明确确认。不得在 mutation 缓存、离线队列或页面恢复时重放治理命令。

请求复用 `createBoundPrivateFetch` 与当前 attempt 生命周期，命令成功和错误消费都核对当前 Session。缓存键隔离 Session/能力/目标/attempt；更新、取消与清理只触及捕获且仍同一实例的 Query，采用读回前再次验证 Query/data 身份与修订下界。离页、换目标、旧 Session 的迟到 ACK、拒绝、读回都不能改新页面、清理替换 Query 或触发后续写入。

## 客户端与接口边界

API 输入固定 [6fea3db899d3d096d4d3dfc59b2c85432a4b9eb6](https://github.com/TokenTeam/iwut-api-proto/tree/6fea3db899d3d096d4d3dfc59b2c85432a4b9eb6)，不读取相邻源码作为运行依赖、不手写第二套 DTO。本轮只登记后续生成需要，不在本设计提交生成物。

该固定输入只涵盖既有交付基线，**不含本次本人 RPC**。审核后必须由 API/Auth owner 交付新固定提交，再更新 Console 输入及官方生成物，之后才能接入上方新发现链；不得把本轮草案名称当作现有客户端方法。Gateway 同步固定 descriptor/精确 route 并完成 Session 透传链，不通过特权 BFF 新增旁路。

现有生成清单已包含且复用：

- `auth_center/v1/reviewer_permission/reviewer_permission.proto`
- `auth_center/v1/account_management/account_management.proto`
- `auth_center/v1/developer_management/developer_management.proto`

须从同一固定输入追加的精确 proto：

- `auth_center/v1/platform_administrator/platform_administrator.proto`
- `auth_center/v1/application_operations_permission/application_operations_permission.proto`
- `app_center/v1/application_operations/application_operations.proto`
- `app_center/v1/application_operations/error_reason.proto`

依赖的 Google annotations/http/Timestamp 继续沿用现有官方生成工具链。前三类 Auth 服务没有独立 error_reason.proto，不臆造输入文件。App wire reason 使用真实 `ERROR_REASON_*` 前缀；Auth 使用其正式字符串 reason，不将 UC 表格中的简称直接当作 App 错误码。

后续客户端分为 Auth 人员治理与 App 平台运维两个边界，使用同 origin 普通 HTTP/JSON、`/auth-center` 与 `/app-center` 前缀；不经特权 BFF 聚合、不向浏览器返回 USER JWS。精确方法如下：

| 服务 | 方法及 HTTP 绑定 |
| --- | --- |
| PlatformAdministratorService | Manage/Get/List，分别 `POST /v1/platform-administrators:manage`、`:get`、`:list` |
| ReviewerPermissionService | `GetApplicationReviewPermissions` / `ManageApplicationReviewPermission`，GET 两项状态、PUT 路径所选 permission；不用 legacy `ManageReviewerPermission` |
| ApplicationOperationsPermissionService | GET `/v1/users/{subject_auth_id}/application-operation-permissions`；PUT 同路径 `/{permission}` |
| ApplicationOperationsPermissionService（本次修订） | `GetOwnApplicationOperationsPermissions`，GET `/v1/users/me/application-operation-capabilities`；响应语义唯一引用 UC027 |
| AccountManagementService | Manage/Get，`POST /v1/user-accounts:manage-status`、`:get-status` |
| DeveloperManagementService | Manage/Get，`POST /v1/developers:manage-status`、`:get-managed-status` |
| ApplicationOperationsService | GET `/v1/applications/{application_id}/platform-availability`；POST `/v1/applications/{application_id}:suspend` / `:restore` |

GET 无 body/query；POST 查询仍按官方 JSON request 发送且不自动重试。路径身份不在正文另设可替换目标；App POST 的 `body: command` 只序列化内部命令，不能再套 `command` envelope。审核写正文是 action / expectedRevision / reason；运维授权写正文是 action / expectedPermissionRevision / reason，不能混用字段名。客户端拒绝未知枚举、非法/缺失修订、错目标或不完整两项权限资源，不以默认值补成功。

页面层分别拥有能力观察、名单分页、目标读取、命令确认和未知核对；复用会话设施但不混合授权。组件库、Tailwind 与同一 light/dark 骨架沿既有技术 ADR；本文不规定卡片尺寸、颜色或像素布局。

## 核对依据与验收边界

本设计除上述 UC 与固定 API 外，已只读核对 Auth `UserCapabilityIdentityMiddleware`、`PlatformAdministratorService`、`RequireAdministratorTx`、`PlatformAdministratorRepository.Get`、`ApplicationOperationsPermissionRepository.Get`、Reviewer/账号/Developer 的各自 transport/repository，以及 App `ApplicationOperationsHandlers` / `ApplicationOperationsService`。这些实现观察用于发现依赖，不替代后端权威规则。Gateway 普通 ADMIN 声明已覆盖表中 14 个精确方法，不由 service 通配授权；源声明存在不等于当前构建或真实链路验收完成。

后续必要定向验收覆盖：普通用户/独立 Reviewer/完整管理员/管理员另获单项 App 运维权；非管理员运维发现缺口明确保留；四类人员治理拒绝不影响审核与 Session；两项审核/两项运维权限各自独立及共享修订竞争；名单分页与已知 ID 表单；最后管理员拒绝、自撤、自禁用安全退场；账号与 Developer/App 三种状态互不冒充；双 App revision、未知只读核对、准确 JSON 绑定；Session/目标换代与旧 Query 替换下的迟到响应。真实授权、禁用恢复与 App 状态变化需用正式入口和镜像单独取证，不能把设计、合成测试或名单查询作为写链完成证据。

本次新增验收计划（未执行）：非管理员 none/suspend-only/restore-only/both、完整管理员无 App grant；同 Session 正式授撤后新集合/版本；成功空集合与 401/403/429/5xx/畸形成功的明确区分；集合含合法新 ID、缺字段/null/非法/重复 ID、错主体及 int64 精度；确认打开/提交前变更权限或目标；新链失败不回退探权；人员治理/Reviewer 不被独立运维读取拒绝清理。旧管理 GET 非管理员查本人仍拒绝，App 各写权限、双 revision 和短期 JWS 边界保持。设计审核后按 Auth → Gateway → Console 固定各输入串行交付及联合验收，不以本轮文档更新宣称缺口已实现。

## 变更记录

- 2026-10-30：接受首版前端职责设计；明确平台资格自查询的真实授权门槛、不返回 permissions，以及独立 App 运维人员精确能力发现的最小依赖。仅交付文档，未实施产品、生成物或真实治理写入。
- 2026-11-04：新增独立本人能力发现消费设计，本次修订 DRAFT 待用户审核；原人员治理及受限 App 运维基线继续有效，不实施新发现链。
- 2026-11-04：用户明确接受本次本人读取/消费修订并授权实现；依赖复核通过，同步 ACCEPTED 后脚本生成 brief，开始串行实施；未授权自动 commit/push 或生产启用。

## 脚本四权限治理

状态：`ACCEPTED`。2026-11-12 对齐 [Auth UC038](../../auth-center/use-cases/UC-AUTH-038-manage-script-maintainer-permission.md)。人员治理使用正式目标 Get 读取并独立授撤四项脚本权限。平台操作人使用独立的 GetOwnScriptPermissions 查询本人权限。

审核、发布、暂停分发、恢复分发分别显示；单次确认只修改一项并使用该次目标的共享 permissionRevision。与管理员/应用审核/应用运维权限共用修订下界，不能重放旧确认或合并多项隐式写入。目标停用时保留 grant 与 effective 差别，授予条件及原因限制引用 Auth，不由前端猜测。既有会话、未知结果读回、独立能力拒绝和 Query 实例保护同样适用；具体交付见[脚本接入记录](../implements/2026-11-10-script-and-management-activity.md)。

## 脚本 Scope 同步的运维展示增量

状态：`ACCEPTED`，2026-11-18。平台人员的审核、发布、暂停分发、恢复分发权限继续按 Auth UC038 管理。此处的动态脚本 Scope 属于应用请求的用户授权，权限类型及页面文案分别表达。

在脚本资源的运维上下文读取授权范围内的同步进度及正式门禁原因。App 的持久待办负责自动重试，手动刷新只更新读回。

目前 Console 没有通用 Scope 管理 UI。本次所需的是脚本资源绑定、同步状态与有界恢复，页面入口复用 UC019/020/021/022。Auth UC036 的通用目录登记/修正/启停界面属于额外范围。同步机制为 App 到 Auth 的内部服务能力，浏览器经正式 Console 路由读取业务投影。

验收覆盖仅有审核权、发布权或单项运维权时可见事实与恢复动作差异；无权查询不泄露目标；逐项 revision 冲突与结果未知按原操作查询。最小读取需求见 [同步查询需求](../query-contracts/script-scope-sync-and-consent.md)。

## 人员治理工作台与共享人员定位

平台人员治理按 [Auth UC039 聚合查找](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-directory-search)定位人员。兼具完整平台管理员资格和应用目录权限时，可在应用管理员筛选中复用 [Auth UC039 两类 ID 定位](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-lookup)。治理读取和 [App UC051 目录筛选](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md)都使用选中人员的 Auth ID。仅有应用目录权限时，使用已知完整 Auth ID 筛选。

本节保留已接受的首期六分区交互及其验收记录。现行人员页见[单页人员治理](#单页人员治理)和[合并应用权限](#合并应用权限)。

### 查询、名单与人员详情

在 `/governance/personnel` 顶部保留平台管理员、应用审核权限、应用运维权限、脚本权限、账号状态和开发者资格六个分区。下方使用一个查询区、一张人员表和与数据来源对应的分页。交互沿用应用运维页的搜索、表格与详情浮窗。输入、模式选择、表格、分页操作与浮窗优先使用 `@iwut/ui` 的 HeroUI 组件。首次读取时在表内显示加载状态并保留最小高度。后续同权限读取等待期间保留旧行，完整结果到达后一起替换，旧行在等待期间不可操作。

| 分区 | 未输入查找条件时的列表 | 点击人员后的专用 Get |
| --- | --- | --- |
| 平台管理员 | 默认调用 `ListPlatformAdministrators`，显示已授予名单及有效状态，包含账号已禁用的已授予人员 | `GetPlatformAdministrator` |
| 应用审核权限 | 使用实际人员查找结果 | `GetApplicationReviewPermissions` |
| 应用运维权限 | 使用实际人员查找结果 | `GetApplicationOperationsPermissions` |
| 脚本权限 | 使用实际人员查找结果 | `GetScriptPermissions` |
| 账号状态 | 使用实际人员查找结果 | `GetUserAccountStatus` |
| 开发者资格 | 使用实际人员查找结果 | `GetManagedDeveloperStatus` |

平台管理员分区提交查找后，在同一张表显示实际查询结果，包括尚未获得管理员资格的账号。清空查找可回到管理员名单。名单分页沿服务端 `nextAfterAuthId`，人员前缀结果按自身游标分页。其他分区在查找前显示输入指引。若后续交付某分区的正式名单，按其独立权限、投影和分页契约接入该表。

同一人员治理会话中，切换分区可以保留已提交的人员查找及当前结果页。每个分区用自己的详情操作打开该人员。没有已提交查找时，返回平台管理员分区恢复其最近一页，其他分区显示查找指引。平台管理员名单和前缀查找各自维护游标链。上一页使用本次查询已访问的游标，清除或重新提交查找从第一页开始。精确查找最多一条，省去分页操作。空页显示当前筛选无结果。前缀查找若按正式契约返回空页和续页游标，可以继续查找。页面仅显示本页条数。

兼容路径采用[共用表格与分页](#共用表格与分页)的外框和置顶位置。独立管理员名单、前缀查找和兼容聚合查找均按每页 20 条请求，不提供页大小选项。兼容聚合查找在有续页游标或已进入后续页时展示翻页。独立精确查找只返回零或一条，省去分页。

表格按响应可用字段显示 Auth ID、开发者 ID、账号状态和开发者状态。管理员名单另显示该名单提供的资格和有效状态。摘要未提供某字段时显示占位。后端明确返回无开发者 ID 时显示「未设置」，明确返回空开发者状态时显示「尚未申请」。分区专用的权限状态在打开一行后读取。

通过行内「查看人员详情」操作，以该行正式响应中的 Auth ID 为目标打开 HeroUI 浮窗，键盘可以聚焦并激活该操作。浮窗开启时，把焦点移到标题或第一个合适控件。详情同时读取该 Auth ID 的精确人员摘要和当前分区专用 Get，仅对打开的人员发起，不逐行补查。账号状态、开发者状态和本分区治理状态分别显示各自的读回结果。若专用 Get 含账号或开发者状态，可使用该 Get 的当前事实。开发者资格 Get 返回 404 时，只有同一人员的摘要明确为未申请才显示「尚未申请」，其余情况按目标不可管理处理。摘要读回失败单独显示为未能确认。仅该分区当前成功的专用 Get 可提供操作基线。继续使用[命令与确认](#命令与确认)及[错误、并发与私有数据隔离](#错误并发与私有数据隔离)的原因、确认、修订和读回规则。

关闭详情回到原查询及分页位置，并将焦点还给该行的详情操作。若该行已移除，焦点移到结果表标题或查询输入。切换分区、人员、提交新查询或翻页时取消旧详情读取并清理该目标的确认和原因。确认在同一详情内完成，已发送的命令沿现行回执和结果未知恢复处理。写入经回执确认后，重新读取受影响的摘要、当前表页和专用状态。若条目退出当前名单，继续保留原查询及游标位置。结果未知时，后续操作先做专用读回。

### 查询状态与缓存

人员结果与详情独立持有。查询记录本次已提交条件、来源类型、页游标和读取代次。搜索输入和游标保留于当前工作台内存，游标仅用于其原来源及查询；邮箱沿现行仅进 POST 正文、不进入 Query key 或 URL 的规则，查询键可用本次不透明 ID。应用管理员候选和人员治理结果各自使用私有缓存命名范围，治理详情再按分区和 Auth ID 隔离。保留已确认列表用于平滑更新和返回位置，持有期沿现有私有列表惯例。详情确认及原因随浮窗生命周期清理。

| 页面状态 | 表格和操作 |
| --- | --- |
| 首次读取且无已确认结果 | 保留表头和最小高度，表内显示加载状态 |
| 同一来源发起新查询、刷新或翻页 | 保留上一批行与原页码，给出读取状态。当前结果读齐后一次替换行、页码和游标，期间暂停旧行操作 |
| 查询输入已改动，或切换名单和查询结果来源 | 清除旧选择及确认。仅同来源的上一批结果可作为过渡，重新查到当前结果后才可打开详情 |
| 当前读取超时、网络故障或 5xx | 标明失败，若保留同一能力下的旧结果，禁止从旧行开启新的治理操作。用户可显式重试当前读取，旧游标仍归其原结果页 |
| 目标不存在、返回无效、当前能力拒绝或会话换代 | 按拒绝范围及时清除私有数据和确认。完整管理员资格失效时同时退出依赖它的人员治理能力。独立应用目录按其权限保持可用 |

新请求应取消被替代的列表或详情读取。消费成功、失败和撤权回执前核对当前 Session、能力、已提交查询/页及捕获的 Query 实例。详情还核对 Auth ID、分区及打开代次。迟到响应不能替换新列表、擦除新权限观察或打开旧目标。若当前操作用到最新权限与状态，取该动作所属专用读取。

### 共享人员定位

复用一个人员定位组件和查询适配层。组件提供标识类型、匹配方式、输入、查询、结果和分页。调用方传入可用组合、查询适配器和选中回调。人员治理允许精确邮箱定位；应用管理员筛选只显示 Auth ID 和开发者 ID。查询需明确提交。匹配列表中的任一结果都由用户明确选中，单条命中也遵守同样规则。

首期仅呈现现有接口支持的组合。人员治理支持精确 Auth ID 和完整已验证邮箱，应用共享定位仅支持精确 Auth ID。

| 输入 | 精确 | 前缀（Auth UC039 已接受） |
| --- | --- | --- |
| Auth ID | 完整值按 [Auth UC039](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 原样匹配 | 原值从开头字面匹配，至少 3 个 Unicode 码点，沿 Auth BR-USR-007 |
| 开发者 ID | 完整 `developerHandle`，格式与规范小写值按 [Auth UC013](../../auth-center/use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011) | 规范小写 handle 的连续前缀，至少 3 个 ASCII 字符，沿 Auth BR-USR-007 |
| 已验证邮箱 | 使用 [Auth UC039](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 的完整邮箱匹配 | 无此选项 |

开发者 ID 属于账号的 handle，治理和应用筛选始终使用服务端解析返回的 Auth ID。尚无 handle 的账号仍可用 Auth ID 或已验证邮箱定位。精确结果为零或一条。建议前缀结果默认 20 条、单页上限 50 条，按对应服务端规范键及 Auth ID 稳定排序，通过与当前用户、用途和查询绑定的游标继续。列表显示本页条数和继续入口。无匹配、输入不合法、权限不足、限流和依赖失败各有独立反馈。网络失败可按现行规则只读重试；权限拒绝清除该查询区的私有结果和选择。

改输入、标识类型或匹配方式时，清除当前选中人员、游标和详情基线。输入与上次已提交的条件不一致时，旧命中只供查看，重新提交并读到结果后才可选中。响应仍须对应当前查询。切换账号或失去查询权限时立即清场。邮箱沿现有 POST 正文和内存边界，查询值、候选及详情保持私有，并遵循本 UC 的 Query/Session 隔离。

### 应用管理员筛选

将共享定位放在应用运维页「更多筛选」的管理员筛选中。搜索和分页候选期间不提交应用目录查询。选中后显示可清除的目标 Auth ID，若有开发者 ID 则一并展示。再点「查找应用」，把该 Auth ID 作为精确 `adminAuthId` 与其他已选应用筛选共同提交。修改定位条件时清除尚未提交的管理员选择，现有目录页继续按上次已提交的筛选显示，直到用户重新提交。候选的权限失败仅清理定位子区和失效选择；实际应用查询继续按 UC051 鉴权。

同时具备完整平台管理员资格和 `app.application.search` 的人员使用共享人员定位。进入该定位功能前，分别确认应用目录权和当前有效的平台管理员资格。该上下文调用经授权的 Auth 定位服务，应用筛选只消费 Auth ID 与可空 handle。选中的人员若当前没有管理符合筛选条件的应用，应用目录返回空结果。独立应用目录角色继续输入已知完整 Auth ID，由 App UC051 精确过滤。这个已有路径直接提交 Auth ID，保留其 opaque 值。

如需向独立应用目录角色开放候选查询，建议由 Auth 独立授予并签发候选读取能力，App 同时校验该能力与 `app.application.search`。授权设计及精确权限名由两方定稿后提请确认。候选范围建议限制为调用者可发现的应用的当前管理员，响应仅包含用于选择的 Auth ID、可空 handle、分页游标及读取时间。该候选查询的授权必须由后端明确规定并验证。候选按请求条件从正式服务读取，跨页覆盖完整的授权范围。应用当前页的条目不承担全平台解析。

### 分段交付

| 阶段 | Console 交付 | 开工条件 |
| --- | --- | --- |
| 人员治理工作台 | 六分区共用查询区、表格、分页和详情浮窗。管理员继续用正式名单，其他分区展示 `SearchUsers` 的精确 Auth ID 或邮箱结果。六个专用 Get、正式命令和读回均使用现有客户端。复用人员定位组件的现有精确适配器。 | 用户确认页面方案，现有精确接口可用 |
| 应用管理员筛选骨架 | 「更多筛选」继续用 UC051 的精确 `adminAuthId`。对具备完整管理员资格且可查应用目录的操作者，可接共享组件的精确 Auth ID 适配器。独立目录角色用输入的完整 Auth ID。 | 用户确认页面方案，采用已交付的 Auth 精确与 App 目录接口 |
| 新增人员查询 | 新增开发者 ID 精确定位及两类 ID 前缀查询，接入可空 handle、候选结果和分页。两页按各自权限启用已交付的查询组合。 | Auth 交付并验证已接受的匹配口径，统一 Proto 固定，Gateway 相应 Admin 路由可用 |
| 独立目录角色候选 | 按经审定的范围接入 App 适配器，输出 Auth ID 给原精确管理员筛选。 | 用户单独确认候选范围及授权，App/Auth、Proto 和 Gateway 交付对应契约 |

同一工作台按已交付的能力呈现标识和匹配方式。现有响应未定义 handle 时，表格省略该列或展示不可用占位。只有权威投影明确说明该账号没有 handle 时才显示「未设置」。

新增定位使用基于统一 Proto `f8f96a0f9463d0658d017bf43fcb0ad58a5ba7a4` 生成的 `LookupUsers` 客户端，经 Gateway Admin 路由发出 `POST /auth-center/v1/managed-users:lookup`。完整和前缀 Auth ID 按原值发送，开发者 ID 规范为小写后发送。构建 Console 时用 `VITE_MANAGED_USER_LOOKUP_ENABLED=true` 启用，运行环境须有对应 Gateway 路由并以 `AUTH_MANAGED_USER_LOOKUP_ENDPOINTS_ENABLED=true` 启用 Auth，同时配置独立的 `AUTH_MANAGED_USER_LOOKUP_CURSOR_KEY`。关闭开关时仅提供既有精确定位。已验证邮箱始终通过原 `SearchUsers` 查找。

### 后端依赖与交接

Auth 主导新增查询设计，App 核对现有精确筛选并评审独立目录角色的候选范围。Proto 和 Gateway 可并行准备字段与路由方案，交付以已接受的权限契约和统一 Proto 为准。

| Owner | 需要的契约与验收 |
| --- | --- |
| Auth Center | 现有 UC039 的精确 Auth ID 和邮箱查询可复用。新增完整 handle 和两类 ID 前缀的有界定位契约，在线复核完整管理员资格。返回 Auth ID、可空 handle，以及人员治理所需的账号状态和可空开发者状态，明确每个可空字段和合法无结果的语义。handle 归属、规范化和历史无 handle 引用 UC013。明确排序、分页、输入、错误和限流，并验证撤权、账号禁用及关闭边界。 |
| App Center | 首期继续消费 UC051 的精确 `adminAuthId`，按现有条件做 AND 过滤。如接受独立角色的候选能力，由 App 定义当前管理员集合、精确授权、有界分页及归属变更处理，并与 Auth 确认跨服务 handle 解析。Apps 当前页面和客户端全量扫描均不能代替该查询。 |
| 统一 Proto | 提供生成客户端可消费的 ID 类型、匹配方式、输入、游标、最小结果和可空字段。建议为新增的 handle 与前缀能力使用独立方法，使原精确接口继续保持零或一条及严格响应字段。若接受 App 候选查询，为其提供独立的最小投影。统一提交冻结后再生成 Console 客户端。 |
| Gateway | 复用现有 Admin Console 的 Auth 精确路由。对新增方法接入精确 Admin surface、Session ForwardAuth 和相应服务 audience，并核对 HTTP/JSON 与其注册的协议、错误、限流提示及 private/no-store。若接受 App 候选查询，单独接入 App audience。有效权限及在线复核由权威服务处理。 |

### 验收

| 范围 | 可观察的通过条件 |
| --- | --- |
| 六分区与列表来源 | 管理员默认名单含已禁用的已授予人员并可按真实游标翻页。切到其余分区时只看到查询引导或已提交的人员查找结果。查找普通账号可打开管理员详情授予资格。清除查找恢复列表来源，按各接口契约验证空页和继续查找。 |
| 详情和治理命令 | 从六分区分别打开同一个真实 Auth ID，核对对应专用 Get 及按需摘要读取。用键盘打开和关闭，返回原查询、页与焦点。覆盖开发者未申请摘要与目标不可管理 404 的两种结果，覆盖变更原因、旧 revision、刷新、命令结果未知及不重放。 |
| 加载、缓存与会话 | 首次加载表格有可见占位。同一来源刷新、改变条件和翻页时保留上一批行，当前结果完整到达才切换。分别模拟旧成功、旧拒绝、快速换分区/目标、离页和换 Session。验证新表和详情不被旧响应覆盖，当次读取明确拒绝后立即清理相应投影。 |
| 共享定位 | 覆盖完整 Auth ID、已验证邮箱、规范 handle、历史无 handle 的账号，以及前缀多条、空结果、续页、输入边界和限流。切换标识、匹配方式或修改输入后，原选择立即失效。按权限交付的能力分别在两处验证。 |
| 应用管理员筛选 | 候选可用时选中才得到待提交 Auth ID，点击「查找应用」后与其他筛选一起发出。候选刷新或编辑不改已提交页。人员查询被拒绝时，可用的独立应用目录仍能按精确 Auth ID 查询。纯暂停或恢复权限不授予目录或候选读取。 |

2026-11-25 使用同一 Proto 的本地 Auth、App、Gateway 镜像及隔离 Mongo 通过人员治理和脚本管理两条真实浏览器用例。人员治理实际经过 Admin BFF 和 Gateway，验证 Auth ID 精确查询、旧邮箱精确入口、大写开发者 ID 前缀规范化，以及选人后的应用目录精确过滤。Console 组件回归覆盖第二页为空且仍可续查、关闭详情后保留原查询页，以及续页被拒绝后的私有结果清理。

### 后续范围

- 首期独立应用目录角色采用已确认的精确 Auth ID 筛选。后续若开放候选查询，单独确认授权条件、候选范围和最小字段。

## 人员治理统一查找

状态：`ACCEPTED`（2026-11-28）。用户已确认 Auth ID 保留精确和前缀匹配，开发者 ID 支持精确及至少 3 个字符的任意位置连续片段匹配。此增量针对 `/governance/personnel` 的六个治理分区，聚合匹配的权威规则由 [Auth UC039](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md) 补充。既有定位接口继续承担各自已交付的调用。

现行单页工作台的空输入行为和命中展示见[单页人员治理](#单页人员治理)。

### 输入和命中顺序

- 六个分区共用一个 HeroUI 搜索输入，标签为「查找人员」，提示为「输入 Auth ID、开发者 ID 或完整已验证邮箱」。辅助说明为「Auth ID 可输入完整值或开头。开发者 ID 可输入任意位置的连续 3 个或更多字符」。用户按 Enter 或点「查找人员」提交，由 Auth 自动判断并执行所有适用的匹配。每次显式提交或翻页发出一次聚合 POST，输入时不发送请求。输入保留原值，由 Auth 按各分支规范化。浏览器不根据 `@`、大小写、UUID 外形或客户端邮箱语法选定分支。
- 空输入和全空白禁用提交。Auth ID 前缀沿用 [Auth UC039 BR-USR-007](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007) 的至少 3 个 Unicode 码点。开发者 ID 片段至少 3 个字符，片段的字符集依 Auth 契约。完整开发者 ID 与邮箱沿 Auth 已验规则。合法的 1–2 个码点仍可提交给 Auth ID 精确查找。Auth 提供总输入上限和拒绝语义，Console 对齐固定契约。某个分支不适用不影响其他合法分支。
- 表格按 Auth 返回顺序展示。新增「命中方式」列，每人显示服务端给出的最高优先级命中标签。建议跨页顺序如下，同一优先级内使用 Auth 契约定义的稳定键。

| 优先级 | 命中标签 |
| --- | --- |
| 1 | Auth ID 精确 |
| 2 | 已验证邮箱精确 |
| 3 | 开发者 ID 精确 |
| 4 | Auth ID 前缀 |
| 5 | 开发者 ID 片段 |

精确命中与其他匹配的人一起呈现。开发者 ID 片段包括开头、中段和结尾。即使只有一条结果，也由用户主动打开详情。跨分支、跨页的去重归 Auth 聚合查询，以 Auth ID 为准，较高优先级的标签保留。命中邮箱的行只显示标签和既有人员摘要字段。Console 按服务端分页顺序展示。

### 列表、焦点和私有状态

| 情况 | 工作台行为 |
| --- | --- |
| 尚未提交或清除条件 | 管理员分区显示独立分页的已授予名单，其他分区显示输入指引。清除会终止聚合读取、清理搜索结果和详情、把焦点还给输入 |
| 首次读结果 | 表头和表格最小高度保留，表内显示「正在查找人员…」 |
| 修改输入、提交新查询或翻页 | 修改输入时取消已被替代的读取，清掉旧选择和详情。允许同一会话和授权范围内保留旧搜索行及页码过渡，并标记为「上次查找结果」，禁用旧行及其分页。新提交从首页读取，成功时一次替换行、页码与游标。翻页同样保留旧行直到当前页成功 |
| 当前页为空，仍可续查 | 显示「本页没有匹配的人员，可以继续查找」，保留下一页入口 |
| 当前页为空，已到末尾 | 首页为空且无续页游标，或翻到末页且此前各页均无命中时，显示「没有匹配的人员」。后续页为空、无续页游标且本次查询此前有命中时，显示「没有更多匹配的人员」 |
| 当前请求失败 | 输入不合法提示核对搜索内容。限流按 `Retry-After` 提示等待。网络和 5xx 显示读取失败并允许显式重试当次读取。失效游标提示「分页已失效，请重新查找」，从首页发起新查询。保留的旧搜索行不可操作 |
| 当前权限或 Session 失效 | 立即清除输入、游标、旧行、详情及未提交的治理确认，取消并清除该权限范围的在途和缓存。403 仅退出被拒绝的治理能力，Session 失效按现有全局会话规则处理。独立 Reviewer 和应用目录依据自身权限运行 |

- 聚合游标留在当前查询内存，下一页使用 Auth 返回的不透明游标，上一页复用本次已经访问的页起点。展示当前页、本页条数和可用翻页操作。切分区可保留已提交查询与页码，行操作取当前分区。查询成功和翻页以无障碍状态提示更新条数，输入提交后保持原焦点；翻页后若原控件不可用，焦点转到结果表标题。
- 打开详情使用行中返回的 Auth ID，按现有逻辑读取精确摘要及本分区专用 Get。专用 Get 提供治理操作基线。关闭回到原查询和页码，焦点返回打开详情的行操作，行已不在时回到表标题或输入。修改条件、翻页、换分区和离页须取消已被替代的详情读取。
- 查询、续页、详情分别捕获 Session、权限范围、请求代次及所属 Query 实例。取消采用请求信号，消费成功、错误或权限回执前仍复核其归属。旧查询的迟到成功或拒绝不覆盖当前列表或权限观察；当前会话的独立权威失效事件按原 Session 逻辑处理。
- 所有输入均可能是邮箱。原输入、邮箱及游标在传输时只进入 POST 正文，Query key 用不透明请求和页标识。输入文本仅放在当前工作台内存和输入控件，不写入 URL、持久缓存、日志、遥测、错误文案或无障碍播报。响应和结果表不返回或展示邮箱值。

### 应用运维复用边界

应用运维沿用现有「更多筛选 → 当前管理员」。本次可以复用 HeroUI 输入基础、私有结果表、分页和选择交互。API 适配器和缓存范围各自独立。具备完整平台管理员资格且有应用目录查询权的账号继续使用现有两类 ID 候选；独立应用目录角色继续提交已知完整 Auth ID。应用运维不接入本次治理聚合端点，邮箱查找和新增片段匹配不在该页面交付。选人后的 App UC051 仍接收精确 `adminAuthId`。

### 交付依赖与联验

| Owner | 交接内容 |
| --- | --- |
| Auth Center | 补充 UC039 的聚合查询、分支适用门槛、可扩展的开发者 ID 片段读取、排序与跨页去重。提供匹配种类、合法空页、失效游标、限流及当前管理员资格复核的权威契约。验证跨分支同主体只出现一次且不同主体均可翻到，以及片段索引的成本与数据一致性 |
| 统一 Proto | 固定单输入、分页、每行最高优先级及私有摘要字段，提供可生成客户端的 commit，并确认错误语义与兼容方式 |
| Gateway | 接入 Admin 专用 POST 路由，验证 Session ForwardAuth、Auth audience、`private, no-store` 与错误及限流透传。确认访问、错误与转发日志不记录请求正文 |
| Console | 收到 Auth、Proto 和 Gateway 交接后接入单一客户端，使用隔离栈联验。联验完成再切换本地 Admin 开发预览，配置与镜像按交接记录核对 |

集成基线为统一 Proto `9f7beb473b5f7f7c8afd599c31fa9f1f4e9cdc62`。Console 开启 `VITE_MANAGED_USER_DIRECTORY_ENABLED` 后，在人员治理通过 Admin Gateway 路由调用 `POST /auth-center/v1/managed-users:search-directory`。Auth 先按 UC039 确认迁移为 `READY`，再启用 `AUTH_MANAGED_USER_DIRECTORY_ENDPOINTS_ENABLED` 与独立游标密钥。原精确定位和应用运维候选仍由各自接口和开关提供。

组件验收使用可控响应覆盖输入临界值、一次提交一次 POST、命中标签和顺序、旧行保留与禁用、首页无命中、空页续查、有过命中后翻到空末页、全程无命中后翻到空末页、前后翻页、键盘焦点、详情回到原页、编辑期间迟到成功或拒绝、当前撤权和 Session 换代。传输层断言原输入和游标不会进入 URL、Query key 或日志。

真实浏览器联验使用隔离的 Auth、App、Gateway、BFF 和 Mongo。准备同一个输入命中不同账号、同一账号同时命中多种方式、完整已验证邮箱和历史无 handle 的账号。分别输入 `tool` 和 `beta`，确认都能以「开发者 ID 片段」命中 `campus_tool_beta`，覆盖中段和结尾。验证跨页无重复且完整覆盖、账号选择走实际分区专用 Get、翻页时撤权清场、邮箱只在聚合 POST 正文中传输。应用运维回归同时覆盖完整管理员候选和独立目录角色的精确 Auth ID 筛选。设计确认、接口可用和本地预览通过分别记录。

2026-11-28 使用同一 Proto 提交的本地 Auth、App 和 Gateway 镜像完成隔离迁移与浏览器联验，人员治理与脚本管理两条用例均通过。真实服务覆盖三种片段位置、大写匹配、不同分支聚合、跨页去重、旧邮箱接口及续页撤权。同一提交从本地 Proto 仓库重新生成并通过漂移检查。GitHub 远程尚无法取到该提交，CI 和发布环境重新生成客户端前需要 Proto owner 交付远程可取的固定版本。

同日完成日常开发预览切换。现有 Mongo 内的 Auth 用户及应用条目数与切换前一致，原 Admin 和 Developer 入口、BFF 会话入口、收件箱与两条旧查询路由均通过探活。新聚合路由要求 Admin 会话，Developer 端不匹配该路由。保留停用的旧容器与启动配置供回退。

## 默认管理员名单显示开发者 ID

状态：`ACCEPTED`（2026-11-28）。默认管理员名单和人员查找结果沿用现有人员表格，共用同一种身份单元格。参照应用平台列表在同一单元格内显示上下两行标识的结构，上行显示开发者 ID，下行始终显示 Auth ID。开发者 ID 对应 [Auth UC013 的 `developerHandle`](../../auth-center/use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011)。身份单元格只使用这两个标识。分页与详情交互沿用现行规则，点击「查看人员详情」仍以该行 Auth ID 调当前分区的专用 Get。

| 名单或查找响应的开发者 ID | 身份单元格上行 |
| --- | --- |
| 后端提供已确认的值 | 显示该开发者 ID |
| 权威投影明确返回 `null` | 「未设置」 |
| 旧版兼容投影未提供该字段 | 「—」，辅助说明「开发者 ID 暂不可用」 |

默认名单接入 [Auth UC021「管理员名单显示开发者 ID」](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#proposed-platform-administrator-roster)定义的独立只读方法 `ListPlatformAdministratorRoster`。名单授权、可见范围、分页及顺序以 UC021 为准，线格式与错误语义见 [Auth 管理员名单查询契约](../../auth-center/query-contracts/platform-administrator-roster.md)。每页直接提供本页人员的可空 `developerHandle`。Console 表格从该名单投影消费 Auth ID、账号状态、有效标志和开发者 ID，治理操作的状态与版本仍来自现有专用 Get。旧 List、Get 和 Manage 接口继续服务使用原契约的客户端。

每次翻页只请求一次名单接口，返回访问过的页也重新核验权限。读取期间保留旧行并禁用操作，当前页被拒绝时清除名单和详情。浏览器不会逐行调用人员查找或详情接口，也不以此前搜索缓存补齐名单行。缺字段占位仅适用于已知的旧投影。新 HTTP 名单响应按 Auth 契约提供明确空值，新投影缺少约定字段时按响应错误处理。

| Owner | 交接内容 |
| --- | --- |
| Auth Center | 交付 UC021 的独立只读名单及有界投影，按本页 Auth ID 核对有权披露的 handle，包括已禁用但仍在名单的用户 |
| 统一 Proto | 为新方法固定独立名单响应。按 Auth 契约验证有值、显式空值和旧响应缺字段在 ProtoJSON 与客户端中的区分，保留旧接口的响应形状 |
| Gateway | 为新方法提供 Admin 专用路由，验证现行鉴权和私有缓存语义 |

名单集成固定统一 Proto `8c8b9482d2c4e34dc1e27379c98c3b27dbe2e8bc`。启用 `VITE_PLATFORM_ADMIN_ROSTER_ENABLED` 后，Console 使用 `POST /auth-center/v1/platform-administrators:roster`。Auth 启用 `AUTH_PLATFORM_ADMIN_ROSTER_ENDPOINTS_ENABLED` 并保留原平台管理员、聚合查找与旧查询设置。该名单复用现有归属索引，无需新回填或游标密钥。

Console 生成物已通过本地固定提交的漂移检查。GitHub 远程目前无法按该提交取回 Proto，依赖重新生成的 CI 或发布流程待远程交付。

验收用包含有 handle、确认为无 handle 和旧版缺字段的响应验证两种列表的身份单元格。每行的开发者 ID、未设置文案或占位显示在上，Auth ID 始终在下，两个标识共用一列。加载默认名单和翻页时每页只发起一次名单请求，已有禁用账号和资格状态仍可读，分页顺序沿用 Auth 契约。打开详情时对所选 Auth ID 发起专用 Get，关闭后保留原查询、原页和返回焦点。联验同时确认结果及详情未扩大姓名、邮箱的披露范围。

2026-11-28 隔离浏览器通过名单与治理联验。实际验证了已有和未设开发者 ID 的管理员、禁用管理员、每页一次名单请求、回访已读页再鉴权、续页撤权清场、详情专用 Get 与聚合查找。日常预览切换后，独立登录会话验证了双行名单、原聚合查找和旧名单。Auth、Gateway、App 镜像分别为 `c9cb074f0bdd`、`47f495c25a9d`、`ce63c0db11be`，Mongo 与既有目录代际继续沿用。旧容器与启动配置留作回退。

## 单页人员治理

状态：`ACCEPTED`（2026-11-28）。在 `/governance/personnel` 使用一个搜索框、一张表和一套分页，人员选定后才进入六类治理工作。原有平台管理员、应用审核权限、应用运维权限、脚本权限、账号状态、开发者资格六个页面级 Tab 改为同一个人员详情弹窗中的分组。应用平台运维沿用现有入口、查询和权限边界。

单页改版与完整表格摘要一并交付。Console 的两种列表来源共同使用 [Auth 人员治理表格查询](../../auth-center/query-contracts/personnel-governance-table.md)。该读模型承接 [Auth UC039 人员治理表格增量](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-personnel-governance-table)，由 Auth 定义可见范围、分页、状态和授权摘要语义。

本节记载单页改版基线。人员表的权限分组和详情中的应用权限入口以[合并应用权限](#合并应用权限)增量为准。

### 列表范围与查询

- **首页显示「已授予的平台管理员」。** 默认名单使用表格接口的管理员来源，沿用 [Auth UC021 管理员名单](../../auth-center/use-cases/UC-AUTH-021-manage-platform-administrators.md#proposed-platform-administrator-roster)的可见范围，包含已获授予但因账号禁用而不生效的管理员。提交搜索后切到同一接口的搜索来源，表格标明「人员查找结果」，按 [Auth UC039 单输入聚合查询](../../auth-center/use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-directory-search)匹配全部符合披露规则的人员。清除搜索回到管理员名单首页。
- **空输入返回并刷新默认名单（2026-11-29）。** 空输入或全空白可按 Enter 或点击「查找人员」提交，省略 `query`，只读取一次 `ADMIN_ROSTER` 首页。清除按钮或把搜索输入删到只剩空白也立即返回首页，取消旧搜索，清理游标和详情。当前已在默认名单时，空提交仍可刷新首页。同一首页正在读取时复用该次读取。新名单读完后恢复行操作，读取失败或权限失效时按现有规则处理。非空编辑保持先输入再提交，旧行在等待期间不可操作。
- **默认浏览全员需单独确认。** 该选项需要 Auth 提供允许空条件的目录读取、明确可见范围、在线鉴权、稳定排序和有界分页。现有两种请求分别承担管理员名单和带条件的人员定位。
- **首版提供单输入查找、服务端固定排序和分页。** 两种来源都消费新契约的不透明游标，切换来源或查询条件从首页读取。同一权限范围内加载新页时保留旧行并暂停旧行操作，成功后一起替换内容和分页。空页、续查和失败沿用既有规则。
- **单页人员治理采用共用分页。** 默认管理员名单和聚合查找都使用[共用表格与分页](#共用表格与分页)，默认每页 20 条，可选 10、20、50 条。
- **状态、权限等跨页筛选及自定义排序另行设计。** Auth 确认条件可在分页前执行，并与游标和可见范围绑定后再开放。当前页过滤无法代表完整结果范围。

### 表格结构

一个人一行，按「人员」「状态」「管理权限」「操作」排列四列。

| 列 | 显示规则 |
| --- | --- |
| 人员 | 沿用双行身份单元格。开发者 ID 在上，Auth ID 在下。开发者 ID 明确为空显示「未设置」，旧投影缺字段显示「—」。搜索结果按服务端最高命中方式高亮身份字符。默认管理员名单无高亮。 |
| 状态 | 同一列内分别标明「账号」和「开发者」，例如「账号 正常」和「开发者 已开通」。已确认从未申请显示「尚未申请」。兼容投影缺少状态时显示「待确认」。账号和开发者资格分别按其权威响应显示。 |
| 管理权限 | 在同一个单元格内，按平台管理员、应用审核、应用运维、脚本的顺序纵向排列，每组占一行。平台管理员使用 Auth 的授予和有效标志，其余三组按 Auth 的授予数量汇总，同组多项仍共用一行，逐项状态在详情查看。禁用账号保留已授予的资格和数量，按 Auth 的有效标志或有效数标记「未生效」。已确认零项的组可省略；四组均确认未授予时显示「无已授予权限」。兼容投影部分未知时保留已确认的组并显示「部分权限待确认」，全部未知时显示「权限待确认」。 |
| 操作 | 每行一个「查看与管理」，点击后按该行 Auth ID 打开详情。 |

高亮使用该页实际提交的搜索条件。Auth ID 精确匹配高亮全串，前缀只高亮开头。开发者 ID 精确匹配高亮全串，片段按 Auth 的小写规范高亮字面命中，包括重复的非重叠片段。邮箱精确命中高亮现有 Auth ID，并为辅助技术提供命中方式。各类命中均提供仅辅助技术可读的描述。保留旧页时保留该页的原高亮，查询输入和邮箱值不进入结果 DOM、URL、日志或 Query key。

合成示例，搜索命中开发者 ID 中段。该账号已禁用，原有授予均保留。

| 人员 | 状态 | 管理权限 | 操作 |
| --- | --- | --- | --- |
| campus_<mark>tool</mark>_beta<br>`auth_demo_023` | 账号 已禁用<br>开发者 已开通 | 平台管理员 · 未生效<br>应用审核 1 项 · 未生效<br>应用运维 2 项 · 未生效<br>脚本 1 项 · 未生效 | 查看与管理 |

Auth 在同一页的事务内完成当前管理员复核、选页、归属核验及账号、开发者状态和四组摘要投影。Console 每页只发送一次表格请求，详情按选中人员与展开区块读取。

已知的早期或兼容响应按实际字段显示。UC021 旧名单提供身份、账号状态及平台管理员资格事实。UC039 旧搜索结果提供身份、账号状态、开发者状态及命中信息。旧投影缺少字段时使用「待确认」或身份列占位，已明确无授权、未设 handle 或尚未申请的状态各自保留。新表格响应的必需字段缺失或摘要不合法时，按读取失败处理；不会混成已确认空值或零授权。表格只消费最低限度的身份、状态和权限计数，详情使用原专用 Get 取得写入所需版本。

### 人员详情和治理操作

同一弹窗显示当前人员的双行身份与列表已确认的状态。弹窗内按「账号状态」「开发者资格」「平台管理员」「应用审核权限」「应用运维权限」「脚本权限」分组，用分组展开呈现逐项状态和动作，避免页面级 Tab 或逐人更换页面。展开某组时，按当前人员的 Auth ID 调对应的现有专用 Get。该组给出独立加载、无资格或错误反馈，未展开组可沿用有权威来源的简短摘要。已确认未授予的权限逐项显示「未授予」，已授予但后端确认当前无效的项说明「已授予，未生效」。权威结果未知时禁用该组写操作；开发者未申请与目标无法管理仍沿用现有详情规则。

操作原因和确认留在同一弹窗的操作组内。当前组专用 Get 的版本作为写入基线，沿用正式命令、读回、冲突恢复和结果未知处理。若共享权限版本已变化，受影响组重新读取后才能用其状态确认下一项；未提交的旧确认随目标、版本及会话变化清除。成功后刷新受影响的已打开分组与当前列表页。关闭弹窗后保留搜索、分页和滚动位置，焦点回到原行「查看与管理」。原行已不存在时，焦点回到结果标题或搜索框。切换目标、关闭或离页取消旧读回。确认完整管理员权限撤销或 Session 换代时，按现有规则清理表格、详情和确认；其他独立能力沿其权限处理。

### 依赖与验收

- **固定接口**为统一 Proto `b7391479ad55993146ffe01d3e6d811f7a4b4142` 和 Admin 路由 `POST /auth-center/v1/personnel-governance:query`。Console 由 `VITE_PERSONNEL_GOVERNANCE_ENABLED` 启用，Auth 由 `AUTH_PERSONNEL_GOVERNANCE_ENDPOINTS_ENABLED` 启用并注入独立的游标密钥。管理员名单请求省略 `query`，搜索请求发送输入原值，沿用已有搜索索引就绪代际。
- **交付依赖**为 Auth 两来源统一读模型、统一 Proto 和 Gateway 的 Admin 专用路由。管理员选页的索引与就绪、搜索索引就绪、两来源的在线授权与游标由 Auth 契约负责。旧接口继续服务其当前消费者。
- **验收**覆盖一个人一行、四列顺序、两种来源的双行身份和同一单元格内的四组权限。验证默认名单包含禁用管理员且保留已授予数量与未生效标记，搜索可披露普通人，每页一次请求，翻页及切换来源后重新授权与正确续页。按不同投影验证已确认零授权与未知、开发者状态空值与缺省和新响应缺漏。打开同一人的多个组时分别验证专用 Get、当前版本、理由确认与写后读回。验证缓存过渡期间旧行不可操作、失权清场，以及关闭弹窗回到原查询和焦点。
- **本地交付验证（2026-11-28）。** 隔离浏览器联验通过人员名单、聚合搜索、分页、六组治理操作、写后读回和撤权清理，应用运维与脚本管理回归通过。本地预览使用 Auth `f58fd5189094`、Gateway `0d2d2c0c392b`、App `03c9c99ca841`，沿用既有 Mongo、搜索索引代际和会话配置。切换后已登录复验新名单、搜索、详情与旧名单、原聚合查询。
- **CI 依赖。** 本地使用已固定的 Proto `b739147` 生成并校验客户端。通过 GitHub 从干净环境重新生成前，需要远端可拉取该提交。
- **搜索交互复验（2026-11-29）。** 本地 Admin 只读浏览器验证空输入和全空白提交、清除和逐字删空各触发一次默认名单首页读取，读取成功后可打开人员详情。验证四类 ID 命中和邮箱精确的高亮，邮箱值未出现在结果或 URL。Console 单测覆盖重复片段、翻页高亮、取消旧查询和权限拒绝清理。

## 合并应用权限

状态 `ACCEPTED`（2026-11-28）。应用权限的授撤与账号禁用分离。禁用状态限制目标使用权限，管理员仍可按 Auth 的逐项资格授予或撤销。本节修订[单页人员治理](#单页人员治理)的管理权限列与人员详情。应用平台运维、独立的资料和版本审核页继续使用各自的业务路由、本人资格读取与执行权限。

### 人员表

「管理权限」单元格依次展示「平台管理员」「应用权限」「脚本权限」，每组占一行。应用权限合计五项，合并当前 [Auth 人员治理表格](../../auth-center/query-contracts/personnel-governance-table.md#查询与最小行)同一行、同一快照的 `applicationReview` 和 `applicationOperations`，分别相加已授予数与有效数。现有表格接口可直接支撑该展示，默认名单和搜索结果使用同一规则，每页仍一次查询，不逐人读取详情。

| 权威摘要 | 应用权限行 |
| --- | --- |
| 2 项已授予且全部生效 | 应用权限 2 项 |
| 3 项已授予且全部失效 | 应用权限 3 项 · 未生效 |
| 3 项已授予、其中 2 项生效 | 应用权限 3 项 · 2 项生效 |
| 确认 0 项已授予 | 省略应用权限行。三组均确认无授权时显示「无已授予权限」 |
| 兼容投影中任一应用权限摘要未知 | 显示「应用权限待确认」，不把已知部分显示成完整的计数 |

现行正式表格响应缺字段或计数非法时仍按读取失败处理。禁用账号的应用权限行显示当前已授予数量，有效数为零。禁用期间授予或撤销后，按刷新结果更新数量。人数、筛选、匹配标签、分页、加载过渡和原行焦点沿用单页治理规则。

### 人员详情

同一人员详情按「账号状态」「开发者资格」「平台管理员」「应用权限」「脚本权限」分组。展开「应用权限」后，直接展示五行，使用和「脚本权限」相同的状态、单项动作与原因确认；整个分组共用一个读取状态和刷新入口。固定顺序如下。

| 名称 | Auth 权限 |
| --- | --- |
| 资料审核 | `app.profile.review` |
| 版本审核 | `app.version.review` |
| 查询应用 | `app.application.search` |
| 暂停应用 | `app.application.suspend` |
| 恢复应用 | `app.application.restore` |

从服务端读取每项的 `granted`、`effective`和 `grantBlockers`。状态与动作资格分别表达。未授予项按授予资格显示「授予」，已授予项显示「撤销」，禁用账号使用同一套规则。存在阻断时显示 Auth 稳定原因对应的提示，未知原因显示通用提示并保留刷新入口。是否可授撤以 Auth 的动作资格为准。

| 服务端事实 | 状态与可用操作 |
| --- | --- |
| 未授予，允许授予 | 「未授予」，提供「授予」 |
| 未授予，授予受阻 | 「未授予」「暂不能授予」，就地显示 Auth 给出的原因 |
| 已授予且生效，允许撤销 | 「已授予 · 生效」，提供「撤销」 |
| 已授予但未生效，允许撤销 | 「已授予 · 未生效」，提供「撤销」 |
| 详情尚未读取、读取失败或响应不完整 | 显示加载或失败状态，暂停该组写操作；可重新读取 |

每次确认只提交一个权限的一次授予或撤销。确认显示目标 Auth ID、权限名称、动作和实际提交的原因，绑定本次统一详情的共享 `permissionRevision`，正常情况下界面不显示版本。目标已禁用且允许授予时，确认提示「当前账号已禁用，授予后暂不生效」，用户可继续提交。授权成功后显示「已授予 · 未生效」。账号恢复并重新登录后，目标可使用当时仍保留且有效的授权，禁用期间已撤销的权限保持未授予。

成功回执核对目标、变更项、结果与新版本后，读取同一目标的统一详情，刷新人员表的当前页，以及已打开且受共享版本影响的权限组。发生版本冲突或资格变化时重读，再由用户重新确认；命令结果未知时只读核对。关闭、切换目标或会话、失去管理资格时清理相应状态和确认，忽略迟到响应，返回原搜索、页码和焦点。

### Auth、Proto 与 Gateway 依赖

- **详情 Get。** 按 [Auth 统一应用权限查询契约](../../auth-center/query-contracts/application-permissions-management.md#目标查询和写入)，`GetApplicationPermissions` 用一条管理员专用请求按选中的 Auth ID 读取同一快照的五项详细状态、各项阻断和共享版本。列表摘要仅供展示。既有两条 Get 无法共同提供该快照和完整阻断。
- **单项写入。** `ManageApplicationPermission` 接收目标 Auth ID、五项固定权限中的一项、动作、共享预期版本和原因。Auth 在写入时重新检查动作资格和版本，处理先前读取后发生的账号、邮箱或恢复条件变化。命令成功回执包含本次变更的单项状态和新版本，再用统一 Get 刷新完整详情。
- **资格规则。** [Auth UC040](../../auth-center/use-cases/UC-AUTH-040-manage-application-permissions.md)区分授权资格与权限效力。对可管理的目标，禁用只影响权限效力，两项审核授予沿用原资格，三项应用操作的授予依赖 Auth 已核验的主邮箱及恢复就绪。已授予的五项权限均可单项撤销。
- **接入。** 统一 Proto 为 `af0c2afcd73de9747f3bdcd5502c93778e586254`。Gateway 提供 Admin 专用 `POST /auth-center/v1/application-permissions:get` 和 `POST /auth-center/v1/application-permissions:manage`。Auth 启用 `AUTH_APPLICATION_PERMISSION_MANAGEMENT_ENDPOINTS_ENABLED`，Console 在单页人员治理上启用 `VITE_APPLICATION_PERMISSION_MANAGEMENT_ENABLED`。治理列表继续使用现有响应，应用运维、独立审核和本人资格入口各自沿用现有接口。

### 验收

1. 名单与搜索结果各验证有审核和查询／暂停／恢复授权的同一人只出现一行「应用权限」，合计正确；覆盖全生效、禁用后保留授权、确认零项、兼容摘要未知和翻页一次请求。
2. 展开「应用权限」只发一次统一详情 Get，按固定次序显示五行。分别在两项审核和三项应用操作上验证禁用目标可以授予和撤销符合 Auth 资格的项。确认授予时提示暂不生效，提交后仍为禁用，详情显示「已授予 · 未生效」，列表增加已授予数而有效数保持零。撤销后详情与列表减去对应授权。覆盖 其余 Auth 授予资格、未知阻断和整体读取失败。
3. 验证理由和确认只写一项，其他权限不变。并发在另一应用项或脚本组改权限会使旧确认失效。授予条件在确认后变化时，验证服务端拒绝、界面读回并提示原因；命令结果未知时不重发。
4. 验证禁用账号无法使用已授予的权限，恢复并重新登录后可使用当前仍有效的授权，禁用期间撤销的项保持未授予。回归独立资料／版本审核、应用运维的本人资格读取和实际操作，并验证这些独立角色不能访问新的人员管理方法。
5. 验证关闭详情后回到原查询、页码及焦点，迟到的 Get 不会覆盖新目标或恢复撤权前的数据。

### 本地交付

2026-11-28 使用 Auth `2dfe3093ff99`、Gateway `47bb2bbcc671` 与 App `1ef82170fbfd` 完成人员治理和脚本管理的真实浏览器专项。人员治理覆盖五项平铺、一次详情读取、禁用目标授撤、合并计数、旧入口共享权限版本、应用运维回归和撤权清理。Auth 的动作阻断、旧确认失效和错误回执另由 Console 单测覆盖。

切换日常预览后用既有正常、禁用演示账号只读验证新界面、禁用授予提示和旧查找。原 Mongo 容器、14 个用户与 28 个应用、会话配置及搜索索引代际均已保留。已保留上一版运行配置供回滚。

本地 CI 使用固定 Proto `af0c2af` 生成并通过漂移检查。验证时 GitHub 远端未提供该提交，依赖远端生成的流水线须等待 API 基线推送。
