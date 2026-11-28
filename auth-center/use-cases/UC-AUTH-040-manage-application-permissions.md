# UC-AUTH-040：统一管理应用权限

状态：`ACCEPTED`（2026-11-28）。用户已确认五项应用权限的授撤与账号禁用分离，并授权依次交付 Auth、Proto、Gateway 与 Console。

## 目标与范围

平台管理员在人员详情的「应用权限」区块一次读取五项授权，每次明确授予或撤销一项。应用资料审核、应用版本审核、应用查询、暂停应用和恢复应用都是独立授权。[UC004](UC-AUTH-004-manage-reviewer-permission.md) 和 [UC027](UC-AUTH-027-manage-application-operations-permissions.md) 仍分别定义其原子权限与 App 侧用途。统一区块沿用脚本权限的逐项布局。账号、开发者、平台管理员和脚本权限继续使用各自区块。

Auth 新增一对目标 Get/Manage，按 Auth ID 读取同一账号的五项状态并按单项修改。管理入口仅限当前完整平台管理员。App 继续按五个精确 permission ID 执行各自的审核、搜索或运维规则。[UC027 本人运维接口](UC-AUTH-027-manage-application-operations-permissions.md#br-aop-007) 继续提供原三项最小权限，Reviewer 自有页面、应用所有者和脚本权限沿各自边界。五项权限仍与 OAuth Scope、应用状态及治理权限分离。

## 实施前行为核对

以 Auth `220154f`、其绑定的 API `b739147` 为依据。旧审核新旧两代方法由 `ReviewerRepository` 管理，旧运维由 `ApplicationOperationsPermissionRepository` 管理。

| 行为 | UC004 旧审核（含版本审核兼容接口） | UC027 旧应用运维 |
| --- | --- | --- |
| 操作者 | Auth audience USER JWS 含 `auth.reviewer.manage`，仓储在线复核当前 ACTIVE 操作者、账号版本、初始化标记和完整管理员资格。 | Auth audience USER JWS 含 `auth.platform-admin.manage`，仓储做同样的当前资格复核。 |
| ACTIVE 目标 | Get、GRANT、REVOKE 都可执行，审核路径不读取目标邮箱或邮箱恢复配置。仓储的同名恢复字段仅用于历史 bootstrap 适配。 | Get 返回授权和授予阻碍。GRANT 要求已验证登录邮箱及部署声明和邮箱登录服务共同就绪。REVOKE 在合法状态下按现有授权和版本执行，无邮箱、恢复就绪的资格要求。 |
| DISABLED 目标 | 旧 Get、GRANT、REVOKE 统一目标不可用（404）。账号禁用不会清除原授予项，该项暂不生效。 | Get 返回授予事实及 `effective=false`。新 GRANT 被拒绝，已有授权可 REVOKE。 |
| 缺失主邮箱与数据故障 | 两项审核的正常目标读写不依赖邮箱目录。 | 目标 Get/Manage 当前都会调用 `ReadPrimaryEmailTx`。邮箱 v3 要求已验证目录内恰好一个登录角色。目录或登录角色缺失、损坏或读取失败时实际返回 503，REVOKE 也受该读取影响。此类故障不能显示成普通的 `EMAIL_REQUIRED` 授予阻碍。 |

两类入口写同一 `auth_principals.permissions`、共享 `permissionRevision` 和 `auth_permission_audit_events`。原子授撤及 App audience 签发仍按 [BR-RVW-003/004](UC-AUTH-004-manage-reviewer-permission.md#br-rvw-003) 与 [BR-AOP-003/004](UC-AUTH-027-manage-application-operations-permissions.md#br-aop-003) 生效。旧版本布尔字段依旧只代表 `app.version.review`。

## 授撤与账号状态分离

管理员可为合法 ACTIVE 或 DISABLED USER 独立授予、撤销五项应用权限。已禁用时也可以预先设置完整权限，恢复后保留当时仍授予的项。禁用及恢复仅改变账号状态和账号代际，不增删授权或递增 `permissionRevision`。统一 Get 对两种账号状态均返回五项，`granted` 表示当前持久授权，`effective = granted && accountStatus == ACTIVE`。授权和撤销需要的可管理目标范围、预期版本、单项允许值和原因照常校验。SYSTEM、CLOSED、未知目标不可管理，损坏数据失败关闭。操作者仍必须为当前 ACTIVE 且具备完整生效平台管理员资格的 USER，持有禁用目标上的管理授予不能用来操作。

| 操作 | 两项审核 | 三项应用运维 |
| --- | --- | --- |
| GRANT | ACTIVE 或 DISABLED 均可。沿用现有规则，无邮箱或恢复附加门槛。 | ACTIVE 或 DISABLED 均可。保留当前已验证登录邮箱与部署恢复就绪两项独立条件。 |
| REVOKE | ACTIVE 或 DISABLED 均可撤销当前已授予项，无邮箱或恢复门槛。 | ACTIVE 或 DISABLED 均可撤销当前已授予项，无邮箱或恢复门槛。新旧 REVOKE 均移除共享邮箱 snapshot 读取。 |

运维授予使用同事务的 `ReadPrimaryEmailTx` 核验已验证登录角色。当前读取只校验邮箱目录及绑定，本身不要求账号 ACTIVE、有效 Session 或发送验证码，禁用也保留邮箱目录。恢复就绪由 `AUTH_EMAIL_RECOVERY_READY` 与邮箱登录服务在部署上的可用配置共同决定，表示恢复机制已就绪，不表示目标此刻能通过正常登录取得 Session。实现不能误用需要 ACTIVE 的登录、本人权限或会话检查来判定目标邮箱和部署就绪，否则会间接恢复禁用拦截。缺目录、缺登录角色、坏数据与读取失败仍按现有错误语义返回 503，恢复配置未就绪按授予门槛返回 409。

若用户另行决定移除邮箱恢复门槛，这会允许在没有可核验的登录邮箱或恢复未就绪时先保存应用查询、暂停与恢复权限。部分历史或异常目标，以及恢复系统全局未就绪时的授予都会受影响。账号恢复、新会话与 App 运行时检查仍然适用。该选择需修改 UC027 的授予规则并在全部新旧入口采用同一谓词，独立于本次账号状态拆分。

## 执行时检查的边界

1. **Auth 会话与签发。** Auth 在线检查 Session 的凭据、当前 ACTIVE 和账号代际。使用 SESSION 策略的 Gateway 请求按请求换发受众限定的 USER JWS，Auth 在签发事务重新确认当前账号版本并读取精确授权。禁用提交后，旧 Session 不能换发新身份。账号恢复后依旧拒绝禁用前的 Session，用户须重新登录以取得当前代际。新身份只含当时仍授予的精确 App 权限。参见 [UC022 / BR-ACC-002](UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002) 和 [UC010](UC-AUTH-010-issue-user-identity-from-session.md)。
2. **App 执行。** App 按可信 JWS 的签名、受众、时效及该操作的精确 permission 执行，并检查业务目标的当前生命周期、版本和审核冲突等条件。表格 `effective=true` 表示在 Auth 观察中授权已生效，实际操作还取决于该请求的可信身份和 App 规则。
3. **已签发的在途请求。** App audience JWS 仍为短期离线验签。禁用或撤销前已经签发并转发的 JWS 可能在原 `exp` 与验签时钟容差内获接受。若要求 App 在执行瞬间也应在线看到禁用或撤销，需要另审跨服务信任模型及故障语义。参见 [UC022 / BR-ACC-004](UC-AUTH-022-disable-and-restore-user-account.md#br-acc-004) 和 [trusted-identity-v1](../../platform/contracts/trusted-identity-v1.md)。

## 旧接口与上线

新旧 Manage 共用同一项写入谓词，包括两项审核入口、只写版本审核的旧兼容入口、三项运维入口。保留请求/响应形状和原错误命名。禁用时由拒绝变为可授撤的响应行为是明确的业务兼容变更。旧审核回执的布尔值仍是授权事实，版本布尔字段仍只代表 `app.version.review`。旧运维回执仍含 `effective=false`，此次调整后禁用状态不再列为授予阻碍。上线时须保证同一写流量范围内全部 Auth 实例采用同一规则，避免新旧实例随机接受或拒绝禁用目标。必要时在同一次写流量切换完成前关闭受影响的写入口。

旧审核 Get 对 DISABLED 保持 404，包括版本审核兼容 Get。新统一 Get 是读取其授权状态和版本的入口，旧运维 Get 保留禁用目标读能力。使用旧审核 Get 作为编辑前置的客户端通过统一 Get 接入禁用目标。

## 一致性与交付依赖

- 统一入口读取当前目标、账号状态、五项授权与同一个共享 revision。修改明确所选 ID，保留另外四项和其他权限。每次真实变化递增一次 revision，按本次事务所读的目标状态和旧权限版本 CAS，写同一不可变审计，同事务完成。此处 CAS 校验的是事务内主体状态一致性，不能硬编码 `accountStatus=ACTIVE`。优先复用 `RequireAdministratorTx` 和 `writeManagedPermissionTx`。无需新增权限 ID、迁移或回填数据。
- 新旧入口使用同一目标同一 revision 并发修改时至多一项成功，其他入口返回各自的冲突。禁用／恢复、关停、邮箱角色变化及管理员撤权与命令按认证事务先后决定。禁用和授撤可串行成功，禁用不消耗权限 revision。授权提交先于关停则按 UC025 的现有代际基线重新校验待关停操作；关停提交先于写入则永久拒绝该目标。冲突或未知提交后重读，原确认和旧 revision 不能置换后自动重放。
- Admin Console 采用新 Get 与新 Manage，人员表按[统一应用权限契约](../query-contracts/application-permissions-management.md)合计原两项摘要。Gateway 使用精确的 Admin Console SESSION 路由与 Auth audience。Auth 先完成领域、仓储与实库验收，再交统一 Proto，完成传输入口后由 Gateway、Console 接入联验。

## 验收

| 用例 | 验收结果 |
| --- | --- |
| 禁用前已授予，随后禁用 | 五项分别验证原授权和权限 revision 保留，Get 仍显示授予、有效值为 false。禁用提交后普通 Session 和 Gateway 换发失败。 |
| 禁用期间授撤 | 五项逐项验证新旧 Manage 的相同谓词、响应形状和单次 revision 递增。补齐五项再撤销部分，确认其他项保留、全部有效值仍为 false。报告旧审核 Get 404 与新 Get 成功的兼容差异。 |
| 独立邮箱事实 | 有效主邮箱及就绪配置的禁用目标可获授运维。恢复未就绪的判定在两种账号状态下一致。目录故障导致运维 GRANT 失败，两项审核及运维 REVOKE 仍可执行。 |
| 恢复与执行 | 恢复后旧 Session 仍无效。重新登录的 App audience JWS 只含仍授予项，撤销项不可执行；App 的目标状态、版本及利益冲突规则仍生效。禁用前签发的在途 JWS 保持原有 exp 与容差边界。 |
| 竞争与审计 | 同一目标同 revision 的新旧命令只一项提交。覆盖与禁用、恢复、账号关停、邮箱变更和操作人被撤权的先后；关停先提交后不能再写。失败及未知提交不能伪报成功；权限 CAS 或审计失败不留下部分写入。 |
| 策略与客户端 | 缺身份、错受众、非完整管理员、SYSTEM/CLOSED/未知或损坏目标不会获得管理事实。旧 DTO 按严格解码继续读，列表同页计数、有效零值和禁用标识一致，本人运维范围仍为三项。 |

## Auth 后端交付

Auth 提交 `a309600c88f83c02defb6cad342e10615d306d69` 固定 Proto 工作提交 `af0c2afcd73de9747f3bdcd5502c93778e586254`。本地联调候选镜像为 `iwut-auth-center:uc040-application-permissions-a309600-apiaf0c2af`，ID 为 `sha256:2dfe3093ff998b243e377f23a0bcbb7715bde9bd3a17037e35fa8ede7c9de6ec`。隔离启动已验证新路由关闭和开启时的注册及认证行为。

真实 Mongo 专项和生产 Wire HTTP／gRPC 生成客户端通过。覆盖五项授予、新旧入口共享 CAS、禁用授撤、旧审核 Get 404、邮箱目录缺失时可撤销、关停后拒绝写入、账号恢复后的旧 Session 拒绝与重新签发、严格 JSON。另通过 `make check` 和 `make test-race`。启用条件与路由见[查询和写入契约](../query-contracts/application-permissions-management.md#目标查询和写入)，Gateway 与 Console 按各自交付记录联验。
