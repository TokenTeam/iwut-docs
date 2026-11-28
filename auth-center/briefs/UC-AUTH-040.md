<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-AUTH-040 --spec tools/brief-specs/UC-AUTH-040.json -->
# Brief — UC-AUTH-040：统一管理应用权限

> **非权威派生制品。** 本文由脚本从 `docs/auth-center/` 抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-AUTH-040` 统一管理应用权限 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | — |
| 外部引用 BR | `BR-ACC-002`、`BR-ACC-004`，`BR-AOP-003`，`BR-RVW-003`（来自 `UC-AUTH-004`、`UC-AUTH-022`、`UC-AUTH-027`） |
| ADR | —（未在 spec 中声明） |
| 配套查询 | `auth-center/query-contracts/application-permissions-management.md` |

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

### 目标与范围

平台管理员在人员详情的「应用权限」区块一次读取五项授权，每次明确授予或撤销一项。应用资料审核、应用版本审核、应用查询、暂停应用和恢复应用都是独立授权。[UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md) 和 [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md) 仍分别定义其原子权限与 App 侧用途。统一区块沿用脚本权限的逐项布局。账号、开发者、平台管理员和脚本权限继续使用各自区块。

Auth 新增一对目标 Get/Manage，按 Auth ID 读取同一账号的五项状态并按单项修改。管理入口仅限当前完整平台管理员。App 继续按五个精确 permission ID 执行各自的审核、搜索或运维规则。[UC027 本人运维接口](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-007) 继续提供原三项最小权限，Reviewer 自有页面、应用所有者和脚本权限沿各自边界。五项权限仍与 OAuth Scope、应用状态及治理权限分离。

### 授撤与账号状态分离

管理员可为合法 ACTIVE 或 DISABLED USER 独立授予、撤销五项应用权限。已禁用时也可以预先设置完整权限，恢复后保留当时仍授予的项。禁用及恢复仅改变账号状态和账号代际，不增删授权或递增 `permissionRevision`。统一 Get 对两种账号状态均返回五项，`granted` 表示当前持久授权，`effective = granted && accountStatus == ACTIVE`。授权和撤销需要的可管理目标范围、预期版本、单项允许值和原因照常校验。SYSTEM、CLOSED、未知目标不可管理，损坏数据失败关闭。操作者仍必须为当前 ACTIVE 且具备完整生效平台管理员资格的 USER，持有禁用目标上的管理授予不能用来操作。

| 操作 | 两项审核 | 三项应用运维 |
| --- | --- | --- |
| GRANT | ACTIVE 或 DISABLED 均可。沿用现有规则，无邮箱或恢复附加门槛。 | ACTIVE 或 DISABLED 均可。保留当前已验证登录邮箱与部署恢复就绪两项独立条件。 |
| REVOKE | ACTIVE 或 DISABLED 均可撤销当前已授予项，无邮箱或恢复门槛。 | ACTIVE 或 DISABLED 均可撤销当前已授予项，无邮箱或恢复门槛。新旧 REVOKE 均移除共享邮箱 snapshot 读取。 |

运维授予使用同事务的 `ReadPrimaryEmailTx` 核验已验证登录角色。当前读取只校验邮箱目录及绑定，本身不要求账号 ACTIVE、有效 Session 或发送验证码，禁用也保留邮箱目录。恢复就绪由 `AUTH_EMAIL_RECOVERY_READY` 与邮箱登录服务在部署上的可用配置共同决定，表示恢复机制已就绪，不表示目标此刻能通过正常登录取得 Session。实现不能误用需要 ACTIVE 的登录、本人权限或会话检查来判定目标邮箱和部署就绪，否则会间接恢复禁用拦截。缺目录、缺登录角色、坏数据与读取失败仍按现有错误语义返回 503，恢复配置未就绪按授予门槛返回 409。

若用户另行决定移除邮箱恢复门槛，这会允许在没有可核验的登录邮箱或恢复未就绪时先保存应用查询、暂停与恢复权限。部分历史或异常目标，以及恢复系统全局未就绪时的授予都会受影响。账号恢复、新会话与 App 运行时检查仍然适用。该选择需修改 UC027 的授予规则并在全部新旧入口采用同一谓词，独立于本次账号状态拆分。

### 执行时检查的边界

1. **Auth 会话与签发。** Auth 在线检查 Session 的凭据、当前 ACTIVE 和账号代际。使用 SESSION 策略的 Gateway 请求按请求换发受众限定的 USER JWS，Auth 在签发事务重新确认当前账号版本并读取精确授权。禁用提交后，旧 Session 不能换发新身份。账号恢复后依旧拒绝禁用前的 Session，用户须重新登录以取得当前代际。新身份只含当时仍授予的精确 App 权限。参见 [UC022 / BR-ACC-002](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002) 和 [UC010](../use-cases/UC-AUTH-010-issue-user-identity-from-session.md)。
2. **App 执行。** App 按可信 JWS 的签名、受众、时效及该操作的精确 permission 执行，并检查业务目标的当前生命周期、版本和审核冲突等条件。表格 `effective=true` 表示在 Auth 观察中授权已生效，实际操作还取决于该请求的可信身份和 App 规则。
3. **已签发的在途请求。** App audience JWS 仍为短期离线验签。禁用或撤销前已经签发并转发的 JWS 可能在原 `exp` 与验签时钟容差内获接受。若要求 App 在执行瞬间也应在线看到禁用或撤销，需要另审跨服务信任模型及故障语义。参见 [UC022 / BR-ACC-004](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-004) 和 [trusted-identity-v1](../../platform/contracts/trusted-identity-v1.md)。

### 旧接口与上线

新旧 Manage 共用同一项写入谓词，包括两项审核入口、只写版本审核的旧兼容入口、三项运维入口。保留请求/响应形状和原错误命名。禁用时由拒绝变为可授撤的响应行为是明确的业务兼容变更。旧审核回执的布尔值仍是授权事实，版本布尔字段仍只代表 `app.version.review`。旧运维回执仍含 `effective=false`，此次调整后禁用状态不再列为授予阻碍。上线时须保证同一写流量范围内全部 Auth 实例采用同一规则，避免新旧实例随机接受或拒绝禁用目标。必要时在同一次写流量切换完成前关闭受影响的写入口。

旧审核 Get 对 DISABLED 保持 404，包括版本审核兼容 Get。新统一 Get 是读取其授权状态和版本的入口，旧运维 Get 保留禁用目标读能力。使用旧审核 Get 作为编辑前置的客户端通过统一 Get 接入禁用目标。

### 一致性与交付依赖

- 统一入口读取当前目标、账号状态、五项授权与同一个共享 revision。修改明确所选 ID，保留另外四项和其他权限。每次真实变化递增一次 revision，按本次事务所读的目标状态和旧权限版本 CAS，写同一不可变审计，同事务完成。此处 CAS 校验的是事务内主体状态一致性，不能硬编码 `accountStatus=ACTIVE`。优先复用 `RequireAdministratorTx` 和 `writeManagedPermissionTx`。无需新增权限 ID、迁移或回填数据。
- 新旧入口使用同一目标同一 revision 并发修改时至多一项成功，其他入口返回各自的冲突。禁用／恢复、关停、邮箱角色变化及管理员撤权与命令按认证事务先后决定。禁用和授撤可串行成功，禁用不消耗权限 revision。授权提交先于关停则按 UC025 的现有代际基线重新校验待关停操作；关停提交先于写入则永久拒绝该目标。冲突或未知提交后重读，原确认和旧 revision 不能置换后自动重放。
- Admin Console 采用新 Get 与新 Manage，人员表按[统一应用权限契约](../query-contracts/application-permissions-management.md)合计原两项摘要。Gateway 使用精确的 Admin Console SESSION 路由与 Auth audience。Auth 先完成领域、仓储与实库验收，再交统一 Proto，完成传输入口后由 Gateway、Console 接入联验。

### 验收

| 用例 | 验收结果 |
| --- | --- |
| 禁用前已授予，随后禁用 | 五项分别验证原授权和权限 revision 保留，Get 仍显示授予、有效值为 false。禁用提交后普通 Session 和 Gateway 换发失败。 |
| 禁用期间授撤 | 五项逐项验证新旧 Manage 的相同谓词、响应形状和单次 revision 递增。补齐五项再撤销部分，确认其他项保留、全部有效值仍为 false。报告旧审核 Get 404 与新 Get 成功的兼容差异。 |
| 独立邮箱事实 | 有效主邮箱及就绪配置的禁用目标可获授运维。恢复未就绪的判定在两种账号状态下一致。目录故障导致运维 GRANT 失败，两项审核及运维 REVOKE 仍可执行。 |
| 恢复与执行 | 恢复后旧 Session 仍无效。重新登录的 App audience JWS 只含仍授予项，撤销项不可执行；App 的目标状态、版本及利益冲突规则仍生效。禁用前签发的在途 JWS 保持原有 exp 与容差边界。 |
| 竞争与审计 | 同一目标同 revision 的新旧命令只一项提交。覆盖与禁用、恢复、账号关停、邮箱变更和操作人被撤权的先后；关停先提交后不能再写。失败及未知提交不能伪报成功；权限 CAS 或审计失败不留下部分写入。 |
| 策略与客户端 | 缺身份、错受众、非完整管理员、SYSTEM/CLOSED/未知或损坏目标不会获得管理事实。旧 DTO 按严格解码继续读，列表同页计数、有效零值和禁用标识一致，本人运维范围仍为三项。 |

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-AUTH-022`

<!-- 权威位置: use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002 -->
### BR-ACC-002：账号版本与不可复活

`auth_principals.accountRevision` 是正 int64 账号安全版本，UC006/011 初始化为 1；DISABLE/RESTORE 每次成功加 1。新增 [UC033 / BR-PWD-006](../use-cases/UC-AUTH-033-manage-password-and-recovery.md#br-pwd-006) DRAFT 提案中，真正改密/重置也原子推进它但不改 accountStatus；不新建 authenticationEpoch，不复用 permissionRevision/grant epoch，不用墙上时钟代替。密码写入与凭据下界尚未实现，既有状态治理仍为已交付基线。

受账号版本约束的记录在创建或首次绑定用户时保存服务端读出的 accountRevision；消费时必须验证所属 authId 相同、当前 ACTIVE、记录版本等于当前账号版本，并满足原有凭据/Session/grant 条件。已绑定的版本不可更新成当前版本，刷新、重试、查询和恢复不得覆盖旧版本以使记录有效。

例如 ACTIVE/1 签发的 Session，在禁用为 DISABLED/2 后失败；恢复为 ACTIVE/3 后仍失败。只有恢复后新认证产生的版本 3 Session 才能使用。单次状态变更的即时失效成本不随历史 Session 或 OAuth token 数量增长，不在事务中批量扫描所有凭据，也不依赖 TTL 删除。

版本缺失、非法或耗尽失败关闭，不在运行请求中补默认值或回绕。系统尚未上线，首版不为旧测试记录提供自动补齐/迁移；测试 fixture、注册初始化和存储校验需统一升级，不自动删除现存数据。

<!-- 权威位置: use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-004 -->
### BR-ACC-004：可信身份与下游生效边界

Auth 自身消费的 USER JWS 也必须防止恢复后重放。UC010 为 `iwut-auth-center` 签发时增加 `account_revision` claim，值为当前 accountRevision 的规范十进制字符串（正 int64，无前导零），来自与 Session 检查相同的快照。Auth 的所有 USER JWS 入口统一在线比较该 claim 与当前 ACTIVE 账号版本；缺失或不一致拒绝，不只在本用例管理入口校验。实施时同步 trusted-identity-v1 的条件必需字段与实现。

该字段首版只向 Auth audience 投影；不加入 OIDC ID Token、用户资料或第三方身份，不为 App 引入新的在线 introspection 要求。App audience USER JWS 及 UC019 委托 JWS 仍按既有短 TTL/leeway 离线校验。禁用确认后，Auth 不再为目标账号签发新身份；在此之前已签发的短期 JWS 可能继续被下游接受直到到期，不能承诺瞬间阻断已转发请求。

OIDC ID Token 是一次认证的证据，第三方自己建立的 Cookie/Session 不由本用例远程销毁。旧 opaque access/refresh token 在 Auth 在线检查时永久失败；第三方继续访问平台资源必须经过这些检查。要求应用立即登出需另行设计 OIDC logout/通知协议，不由本 UC 暗中增加。

### 来自 `UC-AUTH-027`

<!-- 权威位置: use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-003 -->
### BR-AOP-003：共享权限版本与原子审计

三项平台权限与现有审核、管理权限共用 `auth_principals.permissions` 和正数 `permissionRevision`。每次真实变化严格增加一次 revision；不同权限管理用例对同一目标使用相同旧 revision 并发时最多一个成功，不得通过独立版本覆盖另一项变化。

复用 `auth_permission_audit_events`，事件保存 eventId、actorAuthId、subjectAuthId、精确 permission、GRANT/REVOKE、reason、before/after、before/after revision 与 occurredAt。权限和审计同事务提交；审计失败全部回滚。不得记录邮箱、Session、学生信息或 JWS。

### 来自 `UC-AUTH-004`

<!-- 权威位置: use-cases/UC-AUTH-004-manage-reviewer-permission.md#br-rvw-003 -->
### BR-RVW-003：乐观并发与不可变审计

每次有效变更严格增加目标用户共享的 permissionRevision，并记录 actor、subject、精确 permission、action、reason、before/after、时间。两项权限不各设 revision；即使修改不同权限，使用同一 expectedRevision 的并发命令也最多一个成功，另一方必须重读后决定是否重试。新旧入口均参与该 CAS，不能覆盖或丢失另一项权限。审计事件不可更新或删除。

## 配套查询契约（按 spec 显式抽取）

> 这些是当前 bounded context 的查询契约；只有本 spec 显式选择的章节才被抽取。
> 与源文件冲突时，仍以 §溯源 中列出的源文件为准。

### `auth-center/query-contracts/application-permissions-management.md`：应用权限详情与人员表摘要

#### 目标查询和写入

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

#### 人员表的应用权限摘要

[UC039 现有人员表](../query-contracts/personnel-governance-table.md) 每个返回行已经在同一受权 Mongo 事务内给出两项权威摘要，`applicationReview` 统计 0–2 项，`applicationOperations` 统计 0–3 项。五个 ID 无交集，生效规则一致。Console 可在严格解码和范围校验之后，对同一行做这两次独立加法：

```text
应用权限已授予数 = applicationReview.grantedCount + applicationOperations.grantedCount
应用权限有效数   = applicationReview.effectiveCount + applicationOperations.effectiveCount
```

结果满足 `0 ≤ 有效数 ≤ 已授予数 ≤ 5`。零授予可省略一组，禁用仍显示保留授予及零有效。出现缺失、非法或不可用摘要时报告读取错误，不能把缺失一组补成零。相加仅用于同一行展示，逐项详情仍必须用统一 Get，且浏览器每页无需增加查询。该过渡同时适用于默认管理员名单和聚合搜索两种来源，无需改动既有名单 DTO 或游标。

拟通过新端点统一后端详情与治理动作。若产品还要求后端在人员表直接提供 `applicationPermissions`，须另开响应版本或独立 RPC，并在新响应中使用合并摘要。当前 Console 按严格 JSON 解码并验证必需字段，原响应加入新字段会被旧客户端拒绝，替换现有两字段也会破坏旧客户端。迁移时旧响应继续原样可用，新响应沿原分页、授权、状态和最小披露规则，游标按版本绑定。只有客户端将统一摘要当作权威线字段时才需要这个版本。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-040`（use-cases/UC-AUTH-040-manage-application-permissions.md）：实施前行为核对、Auth 后端交付
- `UC-AUTH-022`（use-cases/UC-AUTH-022-disable-and-restore-user-account.md）：目标与范围、参与者与接口、主流程、错误语义与配置、验收场景、实现依赖与联动、变更记录
- `UC-AUTH-027`（use-cases/UC-AUTH-027-manage-application-operations-permissions.md）：目标与范围、参与者与依赖、输入与输出、API 契约、主流程、错误语义与运行约束、验收场景、实现依赖与交付边界、发布与验证、变更记录、2026-11-08 已接受的搜索权限交付
- `UC-AUTH-004`（use-cases/UC-AUTH-004-manage-reviewer-permission.md）：目标与范围、参与者与 bootstrap、输入与主流程、读取应用审核权限状态、实现约定、API 扩展与兼容、数据模型、API 与实现依赖、错误语义、测试与验收、变更记录

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-040-manage-application-permissions.md` | 70 | `f894d3df595d` |
| `use-cases/UC-AUTH-022-disable-and-restore-user-account.md` | 183 | `7519f5d0d5b0` |
| `use-cases/UC-AUTH-027-manage-application-operations-permissions.md` | 250 | `8affc324b538` |
| `use-cases/UC-AUTH-004-manage-reviewer-permission.md` | 162 | `efc9e517fbe5` |
| `auth-center/query-contracts/application-permissions-management.md` | 47 | `11f74ab3c335` |
