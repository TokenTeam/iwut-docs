# Auth Center 设计

状态：`PROPOSED`

本目录保存 Auth Center bounded context 的权威业务设计。旧
`iwut-auth-center` 实现只作为历史证据，不自动成为新设计的规范或代码模板。

## 当前迭代

当前 38 项 UC，其中 37 项 ACCEPTED、UC035 为 DRAFT。[UC039 与 UC027/010 的搜索能力修订](design-notes/2026-11-08-governance-user-search-and-application-search-permission.md) 已由用户接受并授权实施。UC036 管理员 Scope 管理核心已交付，全量真实回归门禁仍待闭合。UC009/025/026 密码防旁路、邮箱 v3 与 UC032 后端已交付。UC033/034 在用户授权后于 2026-10-15 串行完成 Auth 后端及真实回归；设计状态见[注册表](design-registry.md)，后端验证和生产启用条件见对应 UC 与契约。

2026-10-12 最新方向：注册验证邮箱并设置平台密码；已验证邮箱列表中恰好一个登录/恢复角色，切换需密码，忘记密码仅用当前登录邮箱验证码重置；非登录邮箱不能登录或恢复。UC031 认证由当前学校绑定支撑，删除最后依据撤回，不再无条件永久保存。UC006/011/031 v3 修订已审核接受、脚本 brief 后实施，新目录/密码注册/校园依据通过全仓回归；生产联合启用独立。此前无密码邮箱 v2/永久独立事实仅为历史，公开旧注册/BIND 已退役。次数仍由应用自管，第三方继续用 Application pairwise sub，不公开 authId。

已展开 [UC033 密码管理/恢复](use-cases/UC-AUTH-033-manage-password-and-recovery.md)、[UC034 默认密码登录](use-cases/UC-AUTH-034-login-with-password.md)及[验收记录](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/UC-AUTH-033-034-readiness.md)：UC012 邮箱码备用、UC007 自动登录；正常改密保留当前设备并换发 Session，重置清退全部旧设备，旧 OAuth 凭据失效但同意/sub/权益保留。UC032 后端完成，旧 UC009 已收紧为当前凭据。2026-10-15 已串行完成 UC033/034 Auth 后端并通过真实回归；入口缺省关闭，不据此宣称 Gateway/客户端或生产交付。

- `UC-AUTH-001`：授权的内部服务读取 Auth 权威的 Scope Catalog 完整快照。
- `UC-AUTH-002`：授权的内部服务按 Auth ID 批量读取当前 Developer 状态。
- `UC-AUTH-003`：授权的内部服务解析指定 purpose 的 SYSTEM 主体。
- `UC-AUTH-004`：平台管理员独立管理应用公开资料与应用版本审核权限。
- `UC-AUTH-005`：普通用户显式设置/删除自己的资料，以当前账号状态与资料版本原子确认。
- `UC-AUTH-006`（ACCEPTED 修订）：验证邮箱、设置密码并原子创建账号；学号关联与无邮箱入口退役，后台密钥保留。
- `UC-AUTH-007`：设备凭据登录、服务端 Session、在线检查，以及每账号 10 条有效会话的 LRU 管理。
- `UC-AUTH-008`：由当前 token 定向撤销自己的 Session，不改变设备凭据。
- `UC-AUTH-009`：有效用户撤销属于自己账号的设备凭据，并使相关 Session 在后续检查中失效。

- `UC-AUTH-010`：受授权 Gateway 根据有效 Session 获取目标服务的可信用户 JWS。
- `UC-AUTH-011`（ACCEPTED 修订）：注册设置密码、邮箱列表与唯一登录角色；切换需密码，非登录绑定不能作为恢复入口。
- `UC-AUTH-012`（ACCEPTED）：邮箱验证码登录原账号，登记/复用本机设备凭据并建立 Session。
- `UC-AUTH-013`（ACCEPTED）：具备激活邮箱及可用邮箱登录的普通用户选择唯一 developerHandle 自助申请 Developer；历史已开通账号可显式补设一次。

用户资料的字段定义和编辑规则已归入 UC-AUTH-005 的 `BR-UPF-*`，读取本人资料和表单 schema
见[配套查询契约](query-contracts/user-profile-editing.md)。可信身份签发由 UC-AUTH-010 定义，
Gateway 鉴权转发由 UC-GW-001 跟踪。邮箱注册/绑定、邮箱登录与本机设备恢复、Developer 自助申请
分别见修订中的 UC011 及已接受基线 UC012/013；Scope 管理后台、Developer 暂停/恢复、旧设备迁移、
第三方应用 OIDC/consent 已有下方 PROPOSED 用例；动态资料开放仍需独立设计。

设备登录与两项撤销保持已接受基线；密码注册 v3 修订已接受并实施。设备 LOGIN/Session 字节不变，邮箱 v2 为退役历史，当前注册契约为 auth-email-account-v3；学校关联继续退役。
客户端组合流程见[客户端认证生命周期建议](client-guides/authentication-lifecycle.md)，客户端和 Gateway 独立交付。

用户资料的模型说明保留在
[字段定义说明](design-notes/user-profile-field-definition.md)与
[用户主体和资料模型草案](design-notes/user-model.md)，通过链接引用用例规则，避免形成第二权威。

## 权威边界

- Auth Center 拥有 Scope Catalog 的业务事实、快照与 revision 语义。
- [UC-AUTH-001](use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md) 是提供方行为与 `BR-SCP-*` 的权威来源。
- [共享契约](../platform/contracts/auth-scope-catalog-v1.md) 是 Auth Center 与消费方共同遵守的线格式和 gRPC 边界。
- 可执行 Proto 进入独立 API 仓库的 `auth_center/v1/scope_catalog/`，不复制到本仓库。
- App Center 的 TTL、singleflight、revision 回退保护与 fail-closed 策略继续由 App Center 自己的 UC/ADR 拥有。
- Auth Center 拥有 `auth_principals` 中的主体类型与 Developer 状态；UC-AUTH-002
  只公开 App Center 批量暂停检查所需的最小投影。
- 用户资料的定义所有权、信任边界与内嵌存储分别见 UC-AUTH-005 的
  [BR-UPF-001](use-cases/UC-AUTH-005-edit-own-user-profile.md#br-upf-001)、
  [BR-UPF-002](use-cases/UC-AUTH-005-edit-own-user-profile.md#br-upf-002) 和
  [BR-UPF-010](use-cases/UC-AUTH-005-edit-own-user-profile.md#br-upf-010)。

## 文档入口

- [UC-AUTH-023](use-cases/UC-AUTH-023-suspend-and-restore-developer.md)：暂停与恢复 Developer 资格草案，ACCEPTED。
- [UC-AUTH-024](use-cases/UC-AUTH-024-withdraw-developer.md)：本人退出 Developer 资格草案，ACCEPTED。
- [UC-AUTH-025](use-cases/UC-AUTH-025-close-own-account.md)：本人注销账号草案，ACCEPTED。
- [UC-AUTH-026](use-cases/UC-AUTH-026-apply-application-closure.md)：消费 Application 关闭、建立永久 OAuth 栅栏并签发同设备近期认证 proof，ACCEPTED；[开工检查](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/UC-AUTH-026-readiness.md)。

- [UC-AUTH-022](use-cases/UC-AUTH-022-disable-and-restore-user-account.md)：账号禁用与恢复草案，账号版本保证旧 Session/token 不复活；依赖 UC021，ACCEPTED。

- [UC-AUTH-021](use-cases/UC-AUTH-021-manage-platform-administrators.md)：管理员资格查询、授予/撤销、最后管理员保护与 一次性 bootstrap 草案，ACCEPTED。

- [UC-AUTH-029](use-cases/UC-AUTH-029-manage-academic-year-rollover.md)：平台管理员读取并设置带年份的下一次学年更新时间；缺省逐年 9 月 1 日，ACCEPTED。
- [UC-AUTH-030](use-cases/UC-AUTH-030-manage-application-user-storage.md)：第三方应用按当前 OAuth 授权读写用户/Application/channel 隔离的有界 KV，ACCEPTED，Auth/API 后端实现完成。
- [UC-AUTH-031](use-cases/UC-AUTH-031-establish-email-account-and-campus-certification.md)：邮箱账号与校园成员认证，ACCEPTED 修订；当前学校绑定依据、最后依据解绑撤回、最小 OAuth 披露及注销清理；旧永久事实不再授权。
- [UC-AUTH-032](use-cases/UC-AUTH-032-manage-own-device-credentials.md)：本人凭据列表、命名、单目标移除与当前密码＋当前设备新签名，ACCEPTED/后端 COMPLETE；UC009 防旁路、UC025 清理已同步，Gateway/客户端独立交付；[验收记录](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/UC-AUTH-032-readiness.md)。
- [UC-AUTH-033](use-cases/UC-AUTH-033-manage-password-and-recovery.md)：密码策略/存储、正常修改、登录邮箱恢复、危险动作及统一代际/凭据下界，ACCEPTED / 后端 COMPLETE。
- [UC-AUTH-034](use-cases/UC-AUTH-034-login-with-password.md)：默认登录邮箱＋密码＋本机设备证明，ACCEPTED / 后端 COMPLETE；[联合 readiness](https://github.com/TokenTeam/iwut-docs/blob/4f38acc2bad5437a87006332645dbc35f837a456/auth-center/implements/UC-AUTH-033-034-readiness.md)、[密码协议](../platform/contracts/auth-password-v1.md)。
- [UC-AUTH-035](use-cases/UC-AUTH-035-authorize-application-in-host.md)：宿主内 RPC 发起第三方 OAuth，不要求独立网页登录；DRAFT / DESIGN_BLOCKED，受信交互与 code 交付待审核，[开放问题](open-questions.md#host-oauth-open-questions)。草案不覆盖既有浏览器契约。
- [UC-AUTH-036](use-cases/UC-AUTH-036-release-scope-enablement-changes.md)：管理 Scope 定义与生命周期；ACCEPTED / CORE_COMPLETE，完整管理员管理 API、CAS/审计/操作查询、启动防覆盖与 consent 展示绑定已交付；具体范围见[验证记录](use-cases/UC-AUTH-036-release-scope-enablement-changes.md#auth-036-verification)。
- [UC-AUTH-038](use-cases/UC-AUTH-038-manage-script-maintainer-permission.md)：四项脚本权限独立授撤及 UC010 App 投影。旧 maintain 权限与接口退役，见[退役交付与验证](use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#auth-038-delivery)。
- [UC-AUTH-039](use-cases/UC-AUTH-039-search-users-for-administration.md)：管理员精确搜索用户；2026-11-25 [ID/handle 精确＋前缀增量](use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-lookup) 已接受，[Auth 本地后端与联验输入](use-cases/UC-AUTH-039-search-users-for-administration.md#auth-039-lookup-delivery)已提供；旧 Auth 后端与 API 交付见[发布与验证](use-cases/UC-AUTH-039-search-users-for-administration.md#auth-039-delivery)。
- [应用次数权益开发者参考](design-notes/email-first-campus-entitlements.md)：应用自管领取、余额、幂等消费与退回；非权威参考，不分配 Auth/App Center 权益 UC，不把业务数量作为 Auth 依赖。

- [账号与平台资格治理草案](design-notes/account-governance-delivery-plan.md)：管理员授予/撤销、账号禁用/恢复与注销、Developer 暂停/恢复与退出的候选 UC 边界、顺序和交付依赖；尚未接受或实施。

- [UC-AUTH-020](use-cases/UC-AUTH-020-manage-own-sessions.md)：同账号 Session 列表与明确目标集合回收草案，PROPOSED；不包含关联组跨账号管理。

- [应用登录、Scope 授权与撤销讨论草案](design-notes/oauth-consent-lifecycle.md)：历史讨论材料；本轮已分配 UC014–019 与 OIDC 契约，见下方工作包总览，均尚未接受。

- [UC-AUTH-012](use-cases/UC-AUTH-012-login-with-email.md)：邮箱验证码登录与本机设备授权已接受；[brief](briefs/UC-AUTH-012.md)，实现集成依赖 UC011。
- [UC-AUTH-013](use-cases/UC-AUTH-013-apply-for-developer.md)：Developer 自助申请与本人资格查询已接受；[实现 brief](briefs/UC-AUTH-013.md)。

- [UC-AUTH-011](use-cases/UC-AUTH-011-set-and-activate-email.md)：设置并激活邮箱已接受；[实现 brief](briefs/UC-AUTH-011.md)，邮箱登录仍独立交付。

- [UC-AUTH-010](use-cases/UC-AUTH-010-issue-user-identity-from-session.md)：Session 到可信身份签发；[生成 brief](briefs/UC-AUTH-010.md)。
- [Gateway UC-GW-001](../gateway/use-cases/UC-GW-001-authenticate-and-forward.md)：单一路由驱动的认证与转发草案。

- [用户资料字段定义](design-notes/user-profile-field-definition.md)：字段目录的最小结构、类型与已接受的校验规则。
- [用户模型](design-notes/user-model.md)：用户主体固定字段、动态资料实例及相关能力的边界草案。
- [UC-AUTH-005](use-cases/UC-AUTH-005-edit-own-user-profile.md)：用户编辑自己的资料。
- [UC-AUTH-006](use-cases/UC-AUTH-006-create-user.md)：邮箱创建用户、后台设备归属及学生关联/离线迁移退役。
- [UC-AUTH-007](use-cases/UC-AUTH-007-login.md)：设备登录、Session 建立与在线检查。
- [UC-AUTH-008](use-cases/UC-AUTH-008-revoke-own-session.md)：撤销自己的当前 Session。
- [UC-AUTH-009](use-cases/UC-AUTH-009-revoke-own-credential.md)：撤销自己的设备凭据。
- [客户端认证生命周期建议](client-guides/authentication-lifecycle.md)：客户端注册、自动登录、账号切换和退出的非权威组合建议。
- [UC-AUTH-006 brief](briefs/UC-AUTH-006.md)、[007 brief](briefs/UC-AUTH-007.md)、[008 brief](briefs/UC-AUTH-008.md)、[009 brief](briefs/UC-AUTH-009.md)：脚本生成的已接受认证工作包。
- [UC-AUTH-005 brief](briefs/UC-AUTH-005.md)：脚本生成的资料编辑工作包输入。
- [资料编辑配套查询](query-contracts/user-profile-editing.md)：读取本人资料与字段定义/限制。
- [design-registry.md](design-registry.md)：Auth Center 已分配的 UC 与 BR。
- [open-questions.md](open-questions.md)：进入真实实现前仍需决定的问题。
- [Auth 代码](https://github.com/TokenTeam/iwut-auth-center)：实现、配置和测试。
- [UC-AUTH-001](use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md)：读取 Scope Catalog 快照。
- [UC-AUTH-002](use-cases/UC-AUTH-002-batch-get-developer-statuses.md)：批量读取 Developer 状态。
- [UC-AUTH-003](use-cases/UC-AUTH-003-resolve-system-principal.md)：解析 System Principal。
- [UC-AUTH-004](use-cases/UC-AUTH-004-manage-reviewer-permission.md)：管理用户的应用审核权限。

## 状态

设计使用 `DRAFT`、`PROPOSED`、`ACCEPTED`、`DEPRECATED`、`SUPERSEDED`；实现覆盖使用
`NOT_STARTED`、`IN_PROGRESS`、`CORE_COMPLETE`、`COMPLETE`。设计状态和实现状态彼此独立。

## OAuth / OIDC 设计

整体顺序、现有能力和交付门禁见 [OAuth/OIDC 工作包总览](design-notes/oauth-oidc-delivery-plan.md)。以下条目均已接受，部署边界见工作包总览和对应契约。

- [UC-AUTH-014：用户确认应用授权并签发授权码](use-cases/UC-AUTH-014-authorize-application.md)。
- [UC-AUTH-015：兑换授权码并签发 OIDC 凭据](use-cases/UC-AUTH-015-exchange-authorization-code.md)。
- [UC-AUTH-016：刷新应用访问凭据](use-cases/UC-AUTH-016-refresh-application-tokens.md)。
- [UC-AUTH-017：读取 OIDC 用户信息](use-cases/UC-AUTH-017-get-oidc-user-info.md)。
- [UC-AUTH-018：查看及收回本人应用授权](use-cases/UC-AUTH-018-revoke-application-authorization.md)。
- [UC-AUTH-019：校验应用访问凭据并签发可信委托上下文](use-cases/UC-AUTH-019-issue-delegation-context.md)。

OAuth 最新分工：Auth 唯一管理 Application 级 sector/sub，各渠道/type 共享用户标识；client 与 grant 按渠道隔离，同应用同渠道的两类 client 及各 major 共用历史授权，token 仍各自绑定 client。版本变化不删除同意记录，访问使用当前有效交集，详见 [交付总览](design-notes/oauth-oidc-delivery-plan.md)。

2026-10-05：UC021–025 已接受并生成 brief，独立 subagent 工作包开始实施；App UC025 提供归属屏障/个人清理前置能力。有应用者继续 BLOCKED，应用转让/关闭不在本轮，公网部署与无密钥受理需独立验收。

2026-10-06：UC026 已接受并生成 brief。它为 App UC027 提供 applicationId 永久 tombstone、OAuth 014–019 最终栅栏，以及当前 Session 所属同一登记设备的新挑战证明；普通 USER JWS `iat` 不构成近期认证。Auth/API 后端与 App UC027 分属两个工作包，最终使用真实双服务联合验收。
