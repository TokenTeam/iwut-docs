# UC-AUTH-014：用户确认应用授权并签发授权码

状态：`ACCEPTED`

现行 OAuth 规则继续有效。2026-11-18 的[脚本精确内容授权增量](#proposed-script-content-consent)已于 2026-11-18 整体获用户批准，内容身份和凭据规则以该增量为准。

## 目标与范围

账号初始化、认证材料版本和 CLOSED 拒绝统一引用 [UC022](UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002) 与 [UC025](UC-AUTH-025-close-own-account.md#br-acc-009)；不得在旧记录缺字段时补默认值或通过历史成功结果复活账号。 账号终止后的最小保留及审计保留期清理由 UC025/BR-ACC-012 定义；append-only 在保留期内成立，期满仅受控清理任务可删除。

让当前用户了解应用及其请求的权限，通过 Auth 控制的门户作出决定，生成只供本次 client 兑换的一次性授权码。本用例拥有授权交互和用户 grant；不兑换 token、不把应用的前端“已同意”声明当作用户决定。

## 输入与输出

标准 authorize 参数、门户 Session/确认命令及 HTTP 线格式见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。服务端 interaction 记录 clientId、channel、rpcApiMajor、精确 redirectUri、state、nonce、PKCE、请求 scopes、用户绑定、包含 profileRevisionId 的 App 运行 tuple、展示时的 grant revision（不存在为 0）和到期时间。匿名创建交互时 authId 为空，门户完成有效登录后只能绑定一次；换账号必须创建新交互。

输出为官方授权页或带 code/state/iss 的回调；拒绝返回 access_denied。服务端内部生成 grantId、revision，不在回调 URL 中公开内部 authId 或 Session。

2026-10-26 随用户接受 UC036，同步接受 [BR-SCP-013](UC-AUTH-036-release-scope-enablement-changes.md#br-scp-013)：每次 View 保存本请求 R 的完整 Scope 展示定义/摘要和新不可猜 presentation 标识，确认必须携带该页面标识。最终事务对比保存证据与当前请求定义；相关文案变化或旧标签页提交返回 interaction_changed，显式重读后再确认；无关目录变化不冲突。不将全局 catalog revision 当 consent 版本，不为旧 grant 补造历史展示。旧无证据交互需要重新 View。审计保留展示证据及显式确认/复用历史同意来源；具体证据规则唯一在 UC036。UC035 保持 DRAFT，不因此实现宿主交互。

## 主流程

1. 读取稳定 client 元数据，以请求中的 channel/rpcApiMajor 调用 App 的 `ResolveClientRuntimeConfiguration`，取得当前批准 Version 的 redirect URIs、scopes 和 runtime tuple；先对 redirect_uri 做完整字符串精确匹配，再校验其余协议参数并建立限时 interaction。未知或非法回调只显示 Auth 本地错误，不得重定向。准备静态 OIDC 注册元数据时复用 UC015/BR-OAU-021 的 Auth sector 模块确认该 Application 的稳定 sector，并按共享协议验证批准回调清单；不要求 App 保存 sector。
2. 官方门户确认当前登录用户；Auth 使用预登录 runtime tuple 调用 `ResolveAuthorizationContext`，取得 Tester 资格并确认运行配置未变化，再从自己的 Catalog 取得 scope 含义和映射。
3. 使用 App 返回的当前已批准 ProfileRevision 展示应用及开发者可核实信息、必需/可选权限、已有授权与新增权限。用户可以拒绝整个申请，也可以不选 optional 项；App 没有公开资料时不展示技术名称 fallback。
4. 确认时重新检查 Session、App 授权上下文及目录，并逐字段比较 registrationRevision、authorizationEpoch、versionId、publicationRevision、profileRevisionId、testerMembershipId 和 adminAuthId；权限/资格或展示资料变化时要求重新开始或重新展示，不能静默提交旧页面。
5. 原子确认 interaction、保存 grant 及审计、创建一次性 code。仅确定提交后回调；未知提交结果不重放旧 code，重新发起授权。

## 业务规则

<a id="br-oau-001"></a>
### BR-OAU-001：授权来源与运行资格

只接受 Auth 在线确认的 ACTIVE USER，Auth 同时确认应用当前 adminAuthId 具有 APPROVED Developer 资格。App 资格通过 [App 提供方契约](../../platform/contracts/app-oauth-client-v1.md) 获取；redirect URI 与 scopes 必须来自同一个批准 Version snapshot，展示资料必须来自当前已批准 ProfileRevision，不信任应用提交的版本、URL、scope、展示值或批准状态。Scope Catalog 所有权与 enabled 单状态由 [BR-SCP-004](UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004) 决定；令 C 为 Auth 当前 enabled=true 且具备已交付资源访问、资料披露或协议控制处理的 scopes；offline_access 的处理由 UC016 定义，不要求为它虚构业务资源 audience。本次请求包含未知、enabled=false 或无对应处理的项时返回 invalid_scope，不展示为可授予权限，也不静默删除请求项后继续。Catalog 读取故障返回依赖不可用，不能当作停用或用户拒绝。首版技术 scopes 及装载门禁见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。

渠道资格统一使用 App 的 UC-APP-019/020/021 provider：TEST 要求当前 ACTIVE Tester episode；STABLE 要求原 exact-major 的正式发布可用，不要求 Tester；GREY 要求原 exact-major 的当前 rollout 可用且可信 authId 命中当前 cohort。testerMembershipId 仅 TEST 必填，STABLE/GREY 必须为空，未知渠道或字段组合异常失败关闭。Auth 不计算 cohort、不接收客户端自报命中结果，也不使用客户端 Application Filter 作为授权边界。应用启动的 TEST > GREY > STABLE 选择属于 App/客户端；OAuth 始终验证明确的 client/channel，不自动换渠道或 major。

<a id="br-oau-002"></a>
### BR-OAU-002：显式同意与最小授权

令 D=当前批准版本 requiredScopes∪optionalScopes，R=本次请求 scopes，S=用户本次选择；必须 requiredScopes⊆R⊆D∩C，S 包含 requiredScopes 且 S⊆R。登录必需 openid；不允许用“不选 optional”偷增其他权限。无法接受必需权限时用户仍可拒绝全部。

Grant 的业务主键为 `(authId, applicationId, channel)`，Mongo 必须以这三个字段建立复合唯一约束；grantId 仅为稳定、不透明的引用 ID，供 token 和本人管理接口引用。authId 来自当前 Session，applicationId/channel 来自 App 确认的 client 归属，不接受客户端自行指定授权归属。同一 Application 同一 channel 的 PUBLIC/CONFIDENTIAL client 及各 RPC major 共享一个 grant；TEST/GREY/STABLE 分别保存，不因跨渠道 sub 相同而共享授权。clientId、major、Version 均不进入 grant 唯一键。保存历史同意集合 G=grantedScopes、revision、revocationEpoch（初始 1）和 status；发起 clientId 与运行 tuple 记录在交互及审计中。

授权页明确展示应用和渠道，并说明本次同意可由该渠道的两类 client 复用。共享的是用户同意；每个 client 仍须分别满足自己的当前批准版本、运行资格和凭据证明，code/token/family 不跨 client 使用。

首次同意保存 S；以后只展示本次尚未同意的 `S−G`，明确同意后更新为 `G∪S`。若本次 R 已包含于 G 且满足当前 D∩C，可按 prompt 规则静默取得本次需要的 S。prompt=consent 仍展示确认，offline_access 的专用规则保持有效。不能把历史 G 全部签入 token；S 必须是当前请求与当前允许集合的子集。

Version、major 或 Publication 变化不删除 G，不因当前 D 变小写回 `G∩D`，也不改变 grant 的 revision/epoch。某个 scope 未来再次由批准版本声明，只要用户未主动撤回，仍可复用原同意。Catalog enabled=false 同样不删除 G 或推进 grant revision/revocationEpoch；恢复后只可在仍有效的凭据原范围、G 与当前 D 内继续使用，不能复活已过期或被用户撤销的凭据，不能自动扩大停用期间新发 token 的范围。恢复同名含义必须保持 Catalog 的稳定语义。所有资源实际权限为 `token.scopes ∩ G ∩ D ∩ C`，不满足本次路由的权限时拒绝该操作，而非因为 token 另含一个暂不可用 scope 就拒绝全部操作。

新增同意递增 revision（OCC/审计），不递增 revocationEpoch，不使已签发凭据失效；旧 token 不会因此自动获得新 scope。用户显式撤回按 UC018 改变 G/status 并递增两者，旧 code/token/family 通过 epoch 失效。重新同意也不能复活已撤销代的凭据。交互提交仍比较展示时 revision，竞争时要求刷新页面，不能覆盖用户后来决定。

<a id="br-oau-003"></a>
### BR-OAU-003：交互和授权码原子性

确认必须绑定当前 Session 的用户、interaction、CSRF 及展示版本；同一 interaction 只能同意或拒绝一次。code 保存用户、client、channel/rpcApiMajor、grant revision（审计）、revocationEpoch、完整 App 资格 tuple、从受审核回调集合精确匹配的 redirect URI、scope、nonce、auth_time、PKCE 和到期时间，存摘要不存原值。grant 可跨兼容 Version 延续，不允许 code 脱离其精确 tuple 使用。

同意时 grant、code、interaction 状态和不可变审计同一 Mongo 事务提交；同一业务主键下所有 client 的确认、签发与本人撤销共用 grant 写入栅栏。首次并发创建由复合唯一约束保证仅一条 grant；竞争失败后重新读取既有记录并执行 revision 校验，不能另建按 client 隔离的记录或覆盖已保存的同意集合。撤销后旧页面不得悄悄重授，必须刷新交互并显式确认。无效请求不改变既有 grant。

<a id="br-oau-004"></a>
### BR-OAU-004：门户与撤销语义隔离

登录入口、prompt/max_age、cookie/CSRF 和回调规则见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。门户只复用或重新完成已有注册/登录，不因 OAuth 请求静默创建平台账号。用户取消本次交互不撤回历史授权；退出平台 Session 不注销第三方应用。交互日志只含内部 ID、scope 名称与决定，不含凭据、资料值。

## 验收场景

- 同渠道 major 1 只需 openid、major 2 需 openid/email：运行 major 1 不删除已同意 email，major 2 不重复要求同意。
- 同应用同渠道 PUBLIC 已同意 openid/email 后，CONFIDENTIAL 请求相同范围可按 prompt 规则复用；新增权限只确认差集，offline_access 仍须满足专用确认规则。
- TEST/STABLE/GREY 均可完成授权；STABLE 非 Tester 可用，GREY 仅当前命中用户可用。未知渠道、client/channel 不一致和错误 Tester 字段组合拒绝。
- TEST grant 不用于 GREY/STABLE；同一应用跨渠道 sub 相同也不绕过 consent。
- 两类 client 并发首次同意只产生一条 grant；冲突交互重新展示后合并新增同意，不丢失已有范围；撤销前的旧页面不能重新授予权限。
- email 停用时，请求 email 返回 invalid_scope，已有同意不能绕过；若 email 仅是版本 optional 项，客户端改为只请求 openid 可继续。必需项停用时无法满足 requiredScopes，不静默降级。
- 授权页展示后 scope 停用，确认时不能沿用旧页面授予或签发；目录故障按依赖失败处理。
- 授权页展示后当前 ProfileRevision 改变时必须重新展示；没有公开资料不能建立交互，不能展示 Application 技术名称兜底。
- 增加 scope 仅更新 G/revision；旧 token 继续使用原权限，撤回则通过 revocationEpoch 使旧代失效。

- public 缺 challenge、错误回调、伪造 App 版本或未批准 scope 拒绝，且不会回跳恶意 URL。
- 匿名用户可登录后继续；换账号、跨 Session 确认、CSRF、过期交互拒绝。
- 必需权限不能静默省略，可选权限未勾选不签入 code；openid 不自动附带 email。
- prompt=none 无登录/新权限按协议报错；已有同范围 grant 可复用。
- 两次确认、确认与撤销并发、App 发布变化、事务失败均不多发码或复活已撤回授权。
- 同一 clientId 升级到新 Version 时既有同范围 grant 可延续；新增 scope 必须重新 consent，旧 interaction/code 不能改绑新 redirect。

## 依赖与实现边界

依赖 UC007/012 Session、UC001 权威目录、UC-APP-018/019 及已交付的 UC-APP-020/021 渠道扩展；UC015 消费授权码。官方门户是独立交付项但属于上线验收，不能仅实现后端就启用授权入口。参数/时限/密钥格式引用 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)，不在本 UC 重定义。

<a id="proposed-script-content-consent"></a>
## 脚本精确内容授权增量（2026-11-18，ACCEPTED）

本节补充 BR-OAU-001–003 的脚本内容维度及 UC015/016/018/019 的消费规则。该增量已于 2026-11-18 整体接受，普通 Scope 继续沿用原协议，脚本内容维度按本节实现。单项定义、来源所有权和同步由 [UC036 增量](UC-AUTH-036-release-scope-enablement-changes.md#proposed-item-scope-lifecycle)拥有，批量读取由 [UC001 增量](UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)拥有。

跨服务消息、字段名和预算按[脚本来源与内容授权契约](../../platform/contracts/script-scope-content-authorization-v1.md)共同遵循，业务规则以各所属 UC 为准。

### 已确认的产品方向与内容身份

用户已确认同意绑定脚本资源与精确内容，稳定 Scope 名称为 `script.<脚本资源UUID>`。同资源的新 versionId 如果正文和执行格式相同，可复用仍有效的原同意。名称、说明、版本标签本身变化不要求重新同意。只在用户实际使用采用新内容的应用上下文时沿现行增量授权流程确认，不在上传、送审或批准时要求所有用户先确认。

内容身份采用结构化 `(scriptResourceId, contentFormat, contentDigest)`，其中 contentDigest 严格引用 [App 原文摘要规则](../../app-center/use-cases/UC-APP-042-manage-script-version-draft.md#br-scr-005) 的 `SHA-256(受理原文 UTF-8 bytes)` 小写十六进制，不 trim、不重排 JSON、不标准化换行。执行格式是身份的一部分，即使字节相同也不能跨格式复用同意。首期只支持已接受的 json 格式，增加格式须先交付相应支持。versionId 固定在交互、批准依赖、审计、code 和实际运行目标中，作为精确对象证据；它不进入用户同意的去重主键。

同资源的内容 A、B 可同时拥有独立同意记录。以后又采用 A，若该内容同意仍有效且全部当前资格成立，可复用 A。不同资源即使文本/格式完全相同也不共享同意，不从 digest 推断资源归属，不把授权存成可覆盖的 `scope→最新摘要`。

### Grant 与历史内容绑定

现行 grant 主键 `(authId, applicationId, channel)`、两类 client/major 共享边界继续沿用 BR-OAU-002。G 中的 name 仍用于标准 scope 表示，脚本授权另须有当前有效的内容绑定集合 H。单有 `script.<id>` 名称不能表达已同意该资源的任意内容，旧 grant 缺少绑定时要求明确确认当前内容，不能合成默认摘要或全资源许可。

采用为 grant 独立存储唯一 `(grantId, scopeName, scriptResourceId, contentFormat, contentDigest)` 的内容同意记录，记录首次明确同意的展示依据与时间，并在 Auth 事务内与 grant revision/交互/审计/code 一起提交。历史记录可多条并存，不把所有内容塞入一个无限增长的 grant 数组。运行请求按当前所需键读取，历史展示另用身份绑定的有界分页。内容身份定义不可改写，撤销与终止清理仍按现行生命周期执行。

新增内容同意即使没有新增 scope name，也递增 grant revision，用于并发确认和审计，保持 revocationEpoch。旧交互竞争失败须重新展示，不能覆盖别的内容同意。用户按 UC018 撤回某脚本 scope 时，移除该 name 并使本 grant 下该资源的全部内容同意失效，推进现行撤销代际。可用按 scope 的内容撤销标记实现，不要求逐条同步删除历史记录。其它保留 scopes 的同意维持现行部分撤销语义，旧 code/token/family 统一通过 grant epoch 失效。重授该 name 只恢复明确确认的内容，不能自动恢复以前被收回的 A/B。首版不新增“只撤回某一个 digest”的用户命令。

### 可信运行目标与增量确认

应用版本以类型化 Scope 声明作为唯一可写输入，沿现有创建、改稿、送审和批准流程保存并冻结。普通项声明稳定 name，脚本项声明稳定 name、类型化资源引用与精确 version 引用，每项归入 required 或 optional。App 校验声明与权威资源/版本的关联，并从原文事实取得 format/digest。客户端不提交第二份独立可编辑的 scriptReferences，也不自报内容摘要或批准结果。具体 DTO 字段名由 API 工作包定稿。

scriptReferences、脚本审核快照及反向依赖由服务端从同一类型化声明派生，继续服务于精确审核、拒绝级联、发布和历史查询。派生事实与原声明不符时失败关闭，不能以两份可写列表相互修补或静默合并。此扩展沿现有 Scope 声明流程实现。

App 授权 provider 需在当前批准 ApplicationVersion 的同一运行 snapshot 中提供从该受审声明派生的精确脚本描述符，至少包含 scopeName、resourceId、versionId、contentFormat、contentDigest、required/optional 分类和受审依据，并与派生 scriptReferences/审核快照一一核对。Auth 验证来源绑定及已登记的不可变内容身份，不能接收第三方 client/浏览器/RPC 直接声称的 digest 或“已审核”字段作为权威。批准与运行继续核验派生精确依赖，动态 scope 不跟随 resource head。

可信 App 可用 `unavailable=true` 表示正常不可用的 optional 脚本。该项仍须完整携带资源、精确版本、format/digest/byteLength，来源确认固定为 `sourceRevision=0`、`targetDigest=""`。Auth 保留原始请求、完整受审声明和该项展示证据，从本次可选择、同意、code/access/refresh、委托及执行集合中排除它，其他权限继续按原规则处理。required 标记不可用、缺失内容身份或标记与来源确认矛盾时拒绝上下文。不可用项恢复时重新核验当前来源、历史同意和原凭据内容上限，不能因恢复自动扩大旧凭据。

本次所需内容集合记为 B，来自当前上下文中本次申请的脚本 scope 对应的精确依赖。每个资源最多一个版本，继续沿用 App 每应用最多 16 项脚本引用及单应用 required∪optional/单次 OAuth scope 总数最多 32 的预算；全目录解除 32 项上限不扩大这些请求预算。该约束及 required/optional 声明由 App UC048 与平台契约对齐。若批准依赖与声明缺项、跨资源、多版本或描述符冲突，Auth 拒绝，不静默删除或换另一版本。

首次和新增内容确认只把本次用户选择且属于 B 的绑定加入 H。可静默复用必须同时满足 name 已在 G、B 已在当前有效 H，以及原 prompt/offline_access、用户、App、渠道和 C 的全部检查。新内容不因 name 已在 G 就被忽略。用户已确认脚本 Scope 与普通权限一样支持 required/optional。required 脚本未获得本次内容同意时，用户可拒绝整次授权；optional 未选则不进入本次 code/token，不因此拒绝整个应用授权。应用与可信宿主只能执行实际获准内容，并处理可选功能不可用；可选性不豁免脚本依赖的精确受审引用及批准事实。

每次 View 依现行 presentation 机制保存 B、精确 versionId/运行 tuple 和展示证据。Confirm 在最终事务复核 Session/CSRF、grant revision、source/内容身份及 App 上下文。页面名称/说明修改本身不使已有 H 失效，但待提交页面仍须按现行展示一致性规则重新 View。版本 ID/运行 tuple 改变时重新展示或重启交互，即使新版本内容相同，也不能改绑旧 interaction/code。

### Code、access token 与 refresh ceiling

code 仅保存本次实际确认/复用并选择的 B，不复制整个 H。兑换仍锁定 code 的精确运行 tuple/versionId，核验每个内容身份仍在当前有效 H、批准依赖、来源可用及平台启用内。ACCESS token 保存本次内容绑定上限 T，保持原 client/application/channel/major 归属。grant 后来增加 B、同名 Scope 的 metadata revision 增加、另一 client 获得新内容同意，都不能扩大旧 T。ID Token 不承担脚本执行证明。

refresh family 除现行名称 ceiling F 外保存不可扩大的内容 ceiling F_B，首次取自 code。刷新按 token 原 client/channel/major 重新解析当前 App 上下文，其结果内容只能来自 `F_B ∩ 当前有效 H ∩ 当前上下文 B`，并满足 name 的 `Q∩G∩D∩C`，脚本 C 使用 UC036 增量的 available 与当前精确内容身份。新的正文/格式即使已由另一 client 获得同意，也不能加入旧 family。需要新内容时重新经过 UC014/015。当前应用若将缺少内容绑定的脚本作为必需执行依赖，本次刷新失败、不消费旧 refresh、不续期；不能签发表面含同名脚本权限却没有该内容许可的凭据。若缺失的是 optional 内容，刷新可继续，但返回的实际 scope 和内容绑定同时剔除该项，客户端按未授权可选功能处理。

当前版本只是暂时移除某内容或来源暂停，不裁剪历史 H 或原 ceiling，恢复仍只可在原上限及未撤销/未过期的有效凭据内使用。客户端显式缩小 scope 时，同时从下一代内容 ceiling 中移除对应绑定，之后不能再加回。旧 token 对资源 A 的权限不能被当前资源 B 的内容代替，同名变化不是扩权依据。

### 专用执行证明与实际内容核验

现行 oauth-route-policy 的静态 requiredScopes 只能筛选名称，不能完成同名历史内容核验。Gateway ForwardAuth 不读业务 body，禁止用 `script.*` 通配、为每个 UUID 铺路由或信任客户端 digest 代替内容授权。UC019 需新增精确限定的内部脚本执行校验能力，具体 RPC/claims 交平台契约审阅，不复用泛化的任意 audience 签发接口。

由受控 App 资源服务携带服务身份及当前应用 access token 请求该能力。资源/version 选择值只能用于定位，Auth 按 token 固定 client/channel/major 从可信 App provider 解析精确批准依赖并取得内容描述符，比较本次应用目标、scope/resourceRef、不可变内容身份、T、当前 H 及全部 name/runtime 条件。缺少 access token、只有普通 Session、ID Token 或脚本管理权限，均不能得到该执行证明。服务身份只允许调用核验，不能自填用户同意或执行目标。

成功输出独立用途的短期签名执行证明，绑定 application/client/channel/major、scope、资源 ID、实际 versionId、format/digest、当前运行 tuple 与受控验证方，期限不超过原 token 及现行委托有效期。验证方和 audience 由服务端配置固定。资源服务在返回该执行链路的精确正文前核对证明与当前 App 资格，官方宿主在执行前核验用途、用户/应用上下文、期限、版本及实际原文字节的 format/digest，不能拿 A 的证明执行 B，也不能把 USER 身份或历史下载视为证明。

用户已确认保留现行 UC047 的普通 ACTIVE USER 独立获取，独立下载只满足用户本人取得已发布脚本的资格，不产生对任何第三方应用的同意。四个 Session 下载/解析接口保持现行凭据语义，作者/审核员管理读取继续原职责。本节新增的是应用执行链路及宿主核验依赖，宿主按第三方应用上下文必须验证该应用的精确内容许可，不能以独立下载或缓存绕过。宿主外的任意执行无法仅靠 Auth 阻止，产品授权承诺应落实到受控执行点。宿主交互 UC035 仍 DRAFT，可信 Bridge、内容证明传递与 Runner 验证均是交付依赖，不能由 Auth 后端完成替代。

### 增量验收与交付依赖

- 同资源同原文/格式、不同 versionId 复用有效同意；改任意字节或格式需新内容同意；改名称/说明/标签不推进该同意。
- A/B 同时保留，当前采用 A 可复用 A；跨资源同 digest 不复用；较旧内容登记晚到仍保留。
- name 已在 G 但缺少内容绑定时仍走增量确认，缺失旧绑定不生成默认许可。
- 类型化 Scope 声明是唯一可写来源，普通/脚本项共用 required/optional；派生引用、审核快照和反向依赖始终与受审声明一致，提交第二份可编辑脚本列表拒绝。
- 新同意不扩大旧 code/token/F_B，当前必需内容不在旧 ceiling 时刷新失败；切回原内容仅在原凭据仍有效时可用。
- required 内容缺失阻断本次授权/刷新，optional 未同意仍可授权并明确剔除实际 scope/binding，应用与宿主处理可选功能不可用。
- scope 部分撤销、全撤销、停用/恢复、平台/来源更新及确认竞争覆盖内容绑定，重授不复活撤回内容。
- 可信 provider 描述符、批准依赖、scope 绑定或实际正文不符时失败关闭，Session 下载不能绕过宿主执行核验。

用户已确认支持 required/optional、保留普通登录用户独立获取，以及精确内容同意和相同内容复用。首次来源登记、批准后待同步门禁、专用执行证明的验证方/短期边界和分页预算作为本轮技术设计共同遵循。本轮技术方案已于 2026-11-18 一并获用户批准，后端、统一 API、Gateway 和前端分别按阶段验证。UC035/Bridge 仍按独立工作包交付。

## 变更记录

- 2026-09-27：授权入口改为先解析用户无关的 Version 运行配置并校验回调，登录后以同一 runtime tuple 解析用户资格。
- 2026-09-30：runtime tuple 纳入 profileRevisionId，授权页只展示 App 当前已批准公开资料，资料变化后重新展示。
- 2026-11-18：接受本轮精确内容同意、并存历史绑定、凭据/刷新上限与专用执行核验，记录用户已确认的内容粒度。
