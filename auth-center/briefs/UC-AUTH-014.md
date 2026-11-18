<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-AUTH-014 --spec tools/brief-specs/UC-AUTH-014.json -->
# Brief — UC-AUTH-014：用户确认应用授权并签发授权码

> **非权威派生制品。** 本文由脚本从 `docs/auth-center/` 与 spec 显式选择的 `docs/` 共享文档抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-AUTH-014` 用户确认应用授权并签发授权码 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | `BR-OAU-001`–`BR-OAU-004`（4 条） |
| 外部引用 BR | `BR-ACC-012`，`BR-OAU-021`，`BR-SCP-004`、`BR-SCP-013`（来自 `UC-AUTH-001`、`UC-AUTH-015`、`UC-AUTH-025`、`UC-AUTH-036`） |
| ADR | —（未在 spec 中声明） |
| 平台共享 | `platform/contracts/app-oauth-client-v1.md`、`platform/contracts/auth-scope-catalog-v1.md`、`platform/contracts/oauth-delegation-v1.md`、`platform/contracts/oauth-oidc-v1.md` |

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

账号初始化、认证材料版本和 CLOSED 拒绝统一引用 [UC022](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md#br-acc-002) 与 [UC025](../use-cases/UC-AUTH-025-close-own-account.md#br-acc-009)；不得在旧记录缺字段时补默认值或通过历史成功结果复活账号。 账号终止后的最小保留及审计保留期清理由 UC025/BR-ACC-012 定义；append-only 在保留期内成立，期满仅受控清理任务可删除。

让当前用户了解应用及其请求的权限，通过 Auth 控制的门户作出决定，生成只供本次 client 兑换的一次性授权码。本用例拥有授权交互和用户 grant；不兑换 token、不把应用的前端“已同意”声明当作用户决定。

### 输入与输出

标准 authorize 参数、门户 Session/确认命令及 HTTP 线格式见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。服务端 interaction 记录 clientId、channel、rpcApiMajor、精确 redirectUri、state、nonce、PKCE、请求 scopes、用户绑定、包含 profileRevisionId 的 App 运行 tuple、展示时的 grant revision（不存在为 0）和到期时间。匿名创建交互时 authId 为空，门户完成有效登录后只能绑定一次；换账号必须创建新交互。

输出为官方授权页或带 code/state/iss 的回调；拒绝返回 access_denied。服务端内部生成 grantId、revision，不在回调 URL 中公开内部 authId 或 Session。

2026-10-26 随用户接受 UC036，同步接受 [BR-SCP-013](../use-cases/UC-AUTH-036-release-scope-enablement-changes.md#br-scp-013)：每次 View 保存本请求 R 的完整 Scope 展示定义/摘要和新不可猜 presentation 标识，确认必须携带该页面标识。最终事务对比保存证据与当前请求定义；相关文案变化或旧标签页提交返回 interaction_changed，显式重读后再确认；无关目录变化不冲突。不将全局 catalog revision 当 consent 版本，不为旧 grant 补造历史展示。旧无证据交互需要重新 View。审计保留展示证据及显式确认/复用历史同意来源；具体证据规则唯一在 UC036。UC035 保持 DRAFT，不因此实现宿主交互。

### 主流程

1. 读取稳定 client 元数据，以请求中的 channel/rpcApiMajor 调用 App 的 `ResolveClientRuntimeConfiguration`，取得当前批准 Version 的 redirect URIs、scopes 和 runtime tuple；先对 redirect_uri 做完整字符串精确匹配，再校验其余协议参数并建立限时 interaction。未知或非法回调只显示 Auth 本地错误，不得重定向。准备静态 OIDC 注册元数据时复用 UC015/BR-OAU-021 的 Auth sector 模块确认该 Application 的稳定 sector，并按共享协议验证批准回调清单；不要求 App 保存 sector。
2. 官方门户确认当前登录用户；Auth 使用预登录 runtime tuple 调用 `ResolveAuthorizationContext`，取得 Tester 资格并确认运行配置未变化，再从自己的 Catalog 取得 scope 含义和映射。
3. 使用 App 返回的当前已批准 ProfileRevision 展示应用及开发者可核实信息、必需/可选权限、已有授权与新增权限。用户可以拒绝整个申请，也可以不选 optional 项；App 没有公开资料时不展示技术名称 fallback。
4. 确认时重新检查 Session、App 授权上下文及目录，并逐字段比较 registrationRevision、authorizationEpoch、versionId、publicationRevision、profileRevisionId、testerMembershipId 和 adminAuthId；权限/资格或展示资料变化时要求重新开始或重新展示，不能静默提交旧页面。
5. 原子确认 interaction、保存 grant 及审计、创建一次性 code。仅确定提交后回调；未知提交结果不重放旧 code，重新发起授权。

### 验收场景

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

### 依赖与实现边界

依赖 UC007/012 Session、UC001 权威目录、UC-APP-018/019 及已交付的 UC-APP-020/021 渠道扩展；UC015 消费授权码。官方门户是独立交付项但属于上线验收，不能仅实现后端就启用授权入口。参数/时限/密钥格式引用 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)，不在本 UC 重定义。

<a id="proposed-script-content-consent"></a>

### 变更记录

- 2026-09-27：授权入口改为先解析用户无关的 Version 运行配置并校验回调，登录后以同一 runtime tuple 解析用户资格。
- 2026-09-30：runtime tuple 纳入 profileRevisionId，授权页只展示 App 当前已批准公开资料，资料变化后重新展示。
- 2026-11-18：接受本轮精确内容同意、并存历史绑定、凭据/刷新上限与专用执行核验，记录用户已确认的内容粒度。

### 脚本精确内容授权增量（2026-11-18，ACCEPTED）

本节补充 BR-OAU-001–003 的脚本内容维度及 UC015/016/018/019 的消费规则。该增量已于 2026-11-18 整体接受，普通 Scope 继续沿用原协议，脚本内容维度按本节实现。单项定义、来源所有权和同步由 [UC036 增量](../use-cases/UC-AUTH-036-release-scope-enablement-changes.md#proposed-item-scope-lifecycle)拥有，批量读取由 [UC001 增量](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)拥有。

跨服务消息、字段名和预算按[脚本来源与内容授权契约](../../platform/contracts/script-scope-content-authorization-v1.md)共同遵循，业务规则以各所属 UC 为准。

#### 已确认的产品方向与内容身份

用户已确认同意绑定脚本资源与精确内容，稳定 Scope 名称为 `script.<脚本资源UUID>`。同资源的新 versionId 如果正文和执行格式相同，可复用仍有效的原同意。名称、说明、版本标签本身变化不要求重新同意。只在用户实际使用采用新内容的应用上下文时沿现行增量授权流程确认，不在上传、送审或批准时要求所有用户先确认。

内容身份采用结构化 `(scriptResourceId, contentFormat, contentDigest)`，其中 contentDigest 严格引用 [App 原文摘要规则](../../app-center/use-cases/UC-APP-042-manage-script-version-draft.md#br-scr-005) 的 `SHA-256(受理原文 UTF-8 bytes)` 小写十六进制，不 trim、不重排 JSON、不标准化换行。执行格式是身份的一部分，即使字节相同也不能跨格式复用同意。首期只支持已接受的 json 格式，增加格式须先交付相应支持。versionId 固定在交互、批准依赖、审计、code 和实际运行目标中，作为精确对象证据；它不进入用户同意的去重主键。

同资源的内容 A、B 可同时拥有独立同意记录。以后又采用 A，若该内容同意仍有效且全部当前资格成立，可复用 A。不同资源即使文本/格式完全相同也不共享同意，不从 digest 推断资源归属，不把授权存成可覆盖的 `scope→最新摘要`。

#### Grant 与历史内容绑定

现行 grant 主键 `(authId, applicationId, channel)`、两类 client/major 共享边界继续沿用 BR-OAU-002。G 中的 name 仍用于标准 scope 表示，脚本授权另须有当前有效的内容绑定集合 H。单有 `script.<id>` 名称不能表达已同意该资源的任意内容，旧 grant 缺少绑定时要求明确确认当前内容，不能合成默认摘要或全资源许可。

采用为 grant 独立存储唯一 `(grantId, scopeName, scriptResourceId, contentFormat, contentDigest)` 的内容同意记录，记录首次明确同意的展示依据与时间，并在 Auth 事务内与 grant revision/交互/审计/code 一起提交。历史记录可多条并存，不把所有内容塞入一个无限增长的 grant 数组。运行请求按当前所需键读取，历史展示另用身份绑定的有界分页。内容身份定义不可改写，撤销与终止清理仍按现行生命周期执行。

新增内容同意即使没有新增 scope name，也递增 grant revision，用于并发确认和审计，保持 revocationEpoch。旧交互竞争失败须重新展示，不能覆盖别的内容同意。用户按 UC018 撤回某脚本 scope 时，移除该 name 并使本 grant 下该资源的全部内容同意失效，推进现行撤销代际。可用按 scope 的内容撤销标记实现，不要求逐条同步删除历史记录。其它保留 scopes 的同意维持现行部分撤销语义，旧 code/token/family 统一通过 grant epoch 失效。重授该 name 只恢复明确确认的内容，不能自动恢复以前被收回的 A/B。首版不新增“只撤回某一个 digest”的用户命令。

#### 可信运行目标与增量确认

应用版本以类型化 Scope 声明作为唯一可写输入，沿现有创建、改稿、送审和批准流程保存并冻结。普通项声明稳定 name，脚本项声明稳定 name、类型化资源引用与精确 version 引用，每项归入 required 或 optional。App 校验声明与权威资源/版本的关联，并从原文事实取得 format/digest。客户端不提交第二份独立可编辑的 scriptReferences，也不自报内容摘要或批准结果。具体 DTO 字段名由 API 工作包定稿。

scriptReferences、脚本审核快照及反向依赖由服务端从同一类型化声明派生，继续服务于精确审核、拒绝级联、发布和历史查询。派生事实与原声明不符时失败关闭，不能以两份可写列表相互修补或静默合并。此扩展沿现有 Scope 声明流程实现。

App 授权 provider 需在当前批准 ApplicationVersion 的同一运行 snapshot 中提供从该受审声明派生的精确脚本描述符，至少包含 scopeName、resourceId、versionId、contentFormat、contentDigest、required/optional 分类和受审依据，并与派生 scriptReferences/审核快照一一核对。Auth 验证来源绑定及已登记的不可变内容身份，不能接收第三方 client/浏览器/RPC 直接声称的 digest 或“已审核”字段作为权威。批准与运行继续核验派生精确依赖，动态 scope 不跟随 resource head。

可信 App 可用 `unavailable=true` 表示正常不可用的 optional 脚本。该项仍须完整携带资源、精确版本、format/digest/byteLength，来源确认固定为 `sourceRevision=0`、`targetDigest=""`。Auth 保留原始请求、完整受审声明和该项展示证据，从本次可选择、同意、code/access/refresh、委托及执行集合中排除它，其他权限继续按原规则处理。required 标记不可用、缺失内容身份或标记与来源确认矛盾时拒绝上下文。不可用项恢复时重新核验当前来源、历史同意和原凭据内容上限，不能因恢复自动扩大旧凭据。

本次所需内容集合记为 B，来自当前上下文中本次申请的脚本 scope 对应的精确依赖。每个资源最多一个版本，继续沿用 App 每应用最多 16 项脚本引用及单应用 required∪optional/单次 OAuth scope 总数最多 32 的预算；全目录解除 32 项上限不扩大这些请求预算。该约束及 required/optional 声明由 App UC048 与平台契约对齐。若批准依赖与声明缺项、跨资源、多版本或描述符冲突，Auth 拒绝，不静默删除或换另一版本。

首次和新增内容确认只把本次用户选择且属于 B 的绑定加入 H。可静默复用必须同时满足 name 已在 G、B 已在当前有效 H，以及原 prompt/offline_access、用户、App、渠道和 C 的全部检查。新内容不因 name 已在 G 就被忽略。用户已确认脚本 Scope 与普通权限一样支持 required/optional。required 脚本未获得本次内容同意时，用户可拒绝整次授权；optional 未选则不进入本次 code/token，不因此拒绝整个应用授权。应用与可信宿主只能执行实际获准内容，并处理可选功能不可用；可选性不豁免脚本依赖的精确受审引用及批准事实。

每次 View 依现行 presentation 机制保存 B、精确 versionId/运行 tuple 和展示证据。Confirm 在最终事务复核 Session/CSRF、grant revision、source/内容身份及 App 上下文。页面名称/说明修改本身不使已有 H 失效，但待提交页面仍须按现行展示一致性规则重新 View。版本 ID/运行 tuple 改变时重新展示或重启交互，即使新版本内容相同，也不能改绑旧 interaction/code。

#### Code、access token 与 refresh ceiling

code 仅保存本次实际确认/复用并选择的 B，不复制整个 H。兑换仍锁定 code 的精确运行 tuple/versionId，核验每个内容身份仍在当前有效 H、批准依赖、来源可用及平台启用内。ACCESS token 保存本次内容绑定上限 T，保持原 client/application/channel/major 归属。grant 后来增加 B、同名 Scope 的 metadata revision 增加、另一 client 获得新内容同意，都不能扩大旧 T。ID Token 不承担脚本执行证明。

refresh family 除现行名称 ceiling F 外保存不可扩大的内容 ceiling F_B，首次取自 code。刷新按 token 原 client/channel/major 重新解析当前 App 上下文，其结果内容只能来自 `F_B ∩ 当前有效 H ∩ 当前上下文 B`，并满足 name 的 `Q∩G∩D∩C`，脚本 C 使用 UC036 增量的 available 与当前精确内容身份。新的正文/格式即使已由另一 client 获得同意，也不能加入旧 family。需要新内容时重新经过 UC014/015。当前应用若将缺少内容绑定的脚本作为必需执行依赖，本次刷新失败、不消费旧 refresh、不续期；不能签发表面含同名脚本权限却没有该内容许可的凭据。若缺失的是 optional 内容，刷新可继续，但返回的实际 scope 和内容绑定同时剔除该项，客户端按未授权可选功能处理。

当前版本只是暂时移除某内容或来源暂停，不裁剪历史 H 或原 ceiling，恢复仍只可在原上限及未撤销/未过期的有效凭据内使用。客户端显式缩小 scope 时，同时从下一代内容 ceiling 中移除对应绑定，之后不能再加回。旧 token 对资源 A 的权限不能被当前资源 B 的内容代替，同名变化不是扩权依据。

#### 专用执行证明与实际内容核验

现行 oauth-route-policy 的静态 requiredScopes 只能筛选名称，不能完成同名历史内容核验。Gateway ForwardAuth 不读业务 body，禁止用 `script.*` 通配、为每个 UUID 铺路由或信任客户端 digest 代替内容授权。UC019 需新增精确限定的内部脚本执行校验能力，具体 RPC/claims 交平台契约审阅，不复用泛化的任意 audience 签发接口。

由受控 App 资源服务携带服务身份及当前应用 access token 请求该能力。资源/version 选择值只能用于定位，Auth 按 token 固定 client/channel/major 从可信 App provider 解析精确批准依赖并取得内容描述符，比较本次应用目标、scope/resourceRef、不可变内容身份、T、当前 H 及全部 name/runtime 条件。缺少 access token、只有普通 Session、ID Token 或脚本管理权限，均不能得到该执行证明。服务身份只允许调用核验，不能自填用户同意或执行目标。

成功输出独立用途的短期签名执行证明，绑定 application/client/channel/major、scope、资源 ID、实际 versionId、format/digest、当前运行 tuple 与受控验证方，期限不超过原 token 及现行委托有效期。验证方和 audience 由服务端配置固定。资源服务在返回该执行链路的精确正文前核对证明与当前 App 资格，官方宿主在执行前核验用途、用户/应用上下文、期限、版本及实际原文字节的 format/digest，不能拿 A 的证明执行 B，也不能把 USER 身份或历史下载视为证明。

用户已确认保留现行 UC047 的普通 ACTIVE USER 独立获取，独立下载只满足用户本人取得已发布脚本的资格，不产生对任何第三方应用的同意。四个 Session 下载/解析接口保持现行凭据语义，作者/审核员管理读取继续原职责。本节新增的是应用执行链路及宿主核验依赖，宿主按第三方应用上下文必须验证该应用的精确内容许可，不能以独立下载或缓存绕过。宿主外的任意执行无法仅靠 Auth 阻止，产品授权承诺应落实到受控执行点。宿主交互 UC035 仍 DRAFT，可信 Bridge、内容证明传递与 Runner 验证均是交付依赖，不能由 Auth 后端完成替代。

#### 增量验收与交付依赖

- 同资源同原文/格式、不同 versionId 复用有效同意；改任意字节或格式需新内容同意；改名称/说明/标签不推进该同意。
- A/B 同时保留，当前采用 A 可复用 A；跨资源同 digest 不复用；较旧内容登记晚到仍保留。
- name 已在 G 但缺少内容绑定时仍走增量确认，缺失旧绑定不生成默认许可。
- 类型化 Scope 声明是唯一可写来源，普通/脚本项共用 required/optional；派生引用、审核快照和反向依赖始终与受审声明一致，提交第二份可编辑脚本列表拒绝。
- 新同意不扩大旧 code/token/F_B，当前必需内容不在旧 ceiling 时刷新失败；切回原内容仅在原凭据仍有效时可用。
- required 内容缺失阻断本次授权/刷新，optional 未同意仍可授权并明确剔除实际 scope/binding，应用与宿主处理可选功能不可用。
- scope 部分撤销、全撤销、停用/恢复、平台/来源更新及确认竞争覆盖内容绑定，重授不复活撤回内容。
- 可信 provider 描述符、批准依赖、scope 绑定或实际正文不符时失败关闭，Session 下载不能绕过宿主执行核验。

用户已确认支持 required/optional、保留普通登录用户独立获取，以及精确内容同意和相同内容复用。首次来源登记、批准后待同步门禁、专用执行证明的验证方/短期边界和分页预算作为本轮技术设计共同遵循。本轮技术方案已于 2026-11-18 一并获用户批准，后端、统一 API、Gateway 和前端分别按阶段验证。UC035/Bridge 仍按独立工作包交付。

## 业务规则（UC-AUTH-014 权威正文）

<!-- 权威位置: use-cases/UC-AUTH-014-authorize-application.md#br-oau-001 -->
### BR-OAU-001：授权来源与运行资格

只接受 Auth 在线确认的 ACTIVE USER，Auth 同时确认应用当前 adminAuthId 具有 APPROVED Developer 资格。App 资格通过 [App 提供方契约](../../platform/contracts/app-oauth-client-v1.md) 获取；redirect URI 与 scopes 必须来自同一个批准 Version snapshot，展示资料必须来自当前已批准 ProfileRevision，不信任应用提交的版本、URL、scope、展示值或批准状态。Scope Catalog 所有权与 enabled 单状态由 [BR-SCP-004](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004) 决定；令 C 为 Auth 当前 enabled=true 且具备已交付资源访问、资料披露或协议控制处理的 scopes；offline_access 的处理由 UC016 定义，不要求为它虚构业务资源 audience。本次请求包含未知、enabled=false 或无对应处理的项时返回 invalid_scope，不展示为可授予权限，也不静默删除请求项后继续。Catalog 读取故障返回依赖不可用，不能当作停用或用户拒绝。首版技术 scopes 及装载门禁见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。

渠道资格统一使用 App 的 UC-APP-019/020/021 provider：TEST 要求当前 ACTIVE Tester episode；STABLE 要求原 exact-major 的正式发布可用，不要求 Tester；GREY 要求原 exact-major 的当前 rollout 可用且可信 authId 命中当前 cohort。testerMembershipId 仅 TEST 必填，STABLE/GREY 必须为空，未知渠道或字段组合异常失败关闭。Auth 不计算 cohort、不接收客户端自报命中结果，也不使用客户端 Application Filter 作为授权边界。应用启动的 TEST > GREY > STABLE 选择属于 App/客户端；OAuth 始终验证明确的 client/channel，不自动换渠道或 major。

<!-- 权威位置: use-cases/UC-AUTH-014-authorize-application.md#br-oau-002 -->
### BR-OAU-002：显式同意与最小授权

令 D=当前批准版本 requiredScopes∪optionalScopes，R=本次请求 scopes，S=用户本次选择；必须 requiredScopes⊆R⊆D∩C，S 包含 requiredScopes 且 S⊆R。登录必需 openid；不允许用“不选 optional”偷增其他权限。无法接受必需权限时用户仍可拒绝全部。

Grant 的业务主键为 `(authId, applicationId, channel)`，Mongo 必须以这三个字段建立复合唯一约束；grantId 仅为稳定、不透明的引用 ID，供 token 和本人管理接口引用。authId 来自当前 Session，applicationId/channel 来自 App 确认的 client 归属，不接受客户端自行指定授权归属。同一 Application 同一 channel 的 PUBLIC/CONFIDENTIAL client 及各 RPC major 共享一个 grant；TEST/GREY/STABLE 分别保存，不因跨渠道 sub 相同而共享授权。clientId、major、Version 均不进入 grant 唯一键。保存历史同意集合 G=grantedScopes、revision、revocationEpoch（初始 1）和 status；发起 clientId 与运行 tuple 记录在交互及审计中。

授权页明确展示应用和渠道，并说明本次同意可由该渠道的两类 client 复用。共享的是用户同意；每个 client 仍须分别满足自己的当前批准版本、运行资格和凭据证明，code/token/family 不跨 client 使用。

首次同意保存 S；以后只展示本次尚未同意的 `S−G`，明确同意后更新为 `G∪S`。若本次 R 已包含于 G 且满足当前 D∩C，可按 prompt 规则静默取得本次需要的 S。prompt=consent 仍展示确认，offline_access 的专用规则保持有效。不能把历史 G 全部签入 token；S 必须是当前请求与当前允许集合的子集。

Version、major 或 Publication 变化不删除 G，不因当前 D 变小写回 `G∩D`，也不改变 grant 的 revision/epoch。某个 scope 未来再次由批准版本声明，只要用户未主动撤回，仍可复用原同意。Catalog enabled=false 同样不删除 G 或推进 grant revision/revocationEpoch；恢复后只可在仍有效的凭据原范围、G 与当前 D 内继续使用，不能复活已过期或被用户撤销的凭据，不能自动扩大停用期间新发 token 的范围。恢复同名含义必须保持 Catalog 的稳定语义。所有资源实际权限为 `token.scopes ∩ G ∩ D ∩ C`，不满足本次路由的权限时拒绝该操作，而非因为 token 另含一个暂不可用 scope 就拒绝全部操作。

新增同意递增 revision（OCC/审计），不递增 revocationEpoch，不使已签发凭据失效；旧 token 不会因此自动获得新 scope。用户显式撤回按 UC018 改变 G/status 并递增两者，旧 code/token/family 通过 epoch 失效。重新同意也不能复活已撤销代的凭据。交互提交仍比较展示时 revision，竞争时要求刷新页面，不能覆盖用户后来决定。

<!-- 权威位置: use-cases/UC-AUTH-014-authorize-application.md#br-oau-003 -->
### BR-OAU-003：交互和授权码原子性

确认必须绑定当前 Session 的用户、interaction、CSRF 及展示版本；同一 interaction 只能同意或拒绝一次。code 保存用户、client、channel/rpcApiMajor、grant revision（审计）、revocationEpoch、完整 App 资格 tuple、从受审核回调集合精确匹配的 redirect URI、scope、nonce、auth_time、PKCE 和到期时间，存摘要不存原值。grant 可跨兼容 Version 延续，不允许 code 脱离其精确 tuple 使用。

同意时 grant、code、interaction 状态和不可变审计同一 Mongo 事务提交；同一业务主键下所有 client 的确认、签发与本人撤销共用 grant 写入栅栏。首次并发创建由复合唯一约束保证仅一条 grant；竞争失败后重新读取既有记录并执行 revision 校验，不能另建按 client 隔离的记录或覆盖已保存的同意集合。撤销后旧页面不得悄悄重授，必须刷新交互并显式确认。无效请求不改变既有 grant。

<!-- 权威位置: use-cases/UC-AUTH-014-authorize-application.md#br-oau-004 -->
### BR-OAU-004：门户与撤销语义隔离

登录入口、prompt/max_age、cookie/CSRF 和回调规则见 [OAuth/OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。门户只复用或重新完成已有注册/登录，不因 OAuth 请求静默创建平台账号。用户取消本次交互不撤回历史授权；退出平台 Session 不注销第三方应用。交互日志只含内部 ID、scope 名称与决定，不含凭据、资料值。

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-AUTH-025`

<!-- 权威位置: use-cases/UC-AUTH-025-close-own-account.md#br-acc-012 -->
### BR-ACC-012：清理范围与最小永久保留

首版数据策略如下；期限是上限而非必须保存到最后一天。实施时必须检查与各现行永久占用/审计规则的冲突并同步修改，不以本草案直接删除生产数据。

| 数据 | 终止后处理 |
| --- | --- |
| 主体、资料 | 活动存储删除资料 values、显示资料及业务能力；永久最小墓碑仅保留 authId、principalType=USER、CLOSED、最终 accountRevision、terminatedAt、closureOperationId，保证历史引用和不可复活，不保留学校关联、邮箱或公钥 |
| 激活/待绑定邮箱、短期邮件操作 | 清理邮箱原文、唯一归属及短期材料；移除唯一占用的事务提交后才可由新账号重新验证注册。清理前统一不能用该邮箱恢复 CLOSED 账号，不将旧验证码改绑新账号 |
| 设备凭据 | 删除公钥及使用元数据；永久保留规范公钥指纹和 CLOSED authId 的最小占用墓碑，防止旧设备密钥跨账号重用，延续 UC009 不释放密钥归属的约束。新注册必须使用新密钥 |
| Session、挑战及结果、授权交互、code/access/refresh/family | 删除秘密摘要、操作内容及业务记录；由永久主体墓碑防重建，不为检测重放继续保存已终止账号全部 token 历史 |
| grant、pairwise 用户映射 | 删除该 authId 的 consent 内容及 `(authId,sectorId)→sub` 映射；不删除 Application 的 sector。旧 sub 不转交新账号，日志/第三方引用不宣称被删除 |
| 校园认证与操作 | 按修订 UC031 清除认证依据/投影、验证地址/MAC/操作及受控审计；新邮箱列表/密码材料须纳入终止清单，不按邮箱跨账号清理，不保留已消费库，备份恢复执行终止门禁 |
| 已退役学生关联 | 新设计没有组/成员或关联密文。移除关联装配时同步退役清理步骤；当前代码历史清理仍存在，不能以文档修订冒称已移除。旧开发数据独立显式处置，不增加生产迁移 |
| developerHandle | 永久保留规范 handle、原 authId、claimedAt 和终止占用标记；不转让、不释放、不连同邮箱/资料保留。该最小公开命名空间墓碑明确向本人披露 |
| Auth 审计 | 只读期内保留最小事件归因，不保留 token/邮箱/资料副本；账号相关普通事件上限为事件发生后 180 天，已超期的随本次任务清理。注销事件保留 180 天；期满按专用保留任务删除，不由业务更新覆盖 |
| 协调决定、清理进度及查询令牌 | App 确认终局前保留必要决定；查询摘要最多 30 天，详细清理任务在全部步骤完成且终局回执后清理，永久终止事实由最小墓碑承担 |

默认活动存储清理目标为终止后 24 小时，超时告警并保留失败进度，绝不伪报完成。普通日志不应保存上述秘密，已经存在的可识别普通日志轮转上限 30 天；备份自然淘汰上限 30 天。部署未落实这些期限时不得展示该承诺或启用入口。

首次管理员的全局 bootstrap 消费事实永久保留；其原事件到期删除时按 [管理员初始化规则](../use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-005) 在同一认证事务写 auditRetiredAt 收据，防止清理后所有管理员操作因审计缺失被拒绝。此全局控制记录不属于账号资料墓碑。

现有审计的 append-only 表示保留期内不可更新/删除；接受本 UC 时需要明确增加受控保留期清理例外，不能由普通业务账号任意删除审计。永久墓碑的字段就是允许保留的完整集合，不能附加整份 principal 或自由文本快照。

### 来自 `UC-AUTH-015`

<!-- 权威位置: use-cases/UC-AUTH-015-exchange-authorization-code.md#br-oau-021 -->
### BR-OAU-021：Application 级 sector 与主体映射

Auth 唯一保存 applicationId→sectorId/sectorIdentifierUri，以及 `(authId,sectorId)→sub`。只有通过 App 受授权 provider 确认 clientId 所属 Application 后，才能首次原子创建该应用的随机 sector；applicationId、sectorId/hostname、映射键分别有唯一约束，并发首次登录得到同一结果。主体映射首次生成随机 UUID，之后永久稳定、不重用、不由请求方指定。

同一 Application 的所有渠道、major、版本、回调 hostname 和两种 client 类型共享 sector/sub；不同 Application 不因开发者相同而共享。App 不保存 sector 副本或执行用户映射，Auth 不复制另一份可修改的 client 注册表。学校 association 与该映射无关。

sector 在部署的稳定域名空间中分配，不随常规 issuer 配置、secret 或签名密钥轮换重建；搬迁 sector 域名属于独立身份迁移，不能当作普通环境变量变更。标准 sector URI 的地址、回调清单和校验规则见 OAuth/OIDC v1。映射数据库及长期域名属于必须保留的身份数据，读取错误不能重新分配 sub。

### 来自 `UC-AUTH-001`

<!-- 权威位置: use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004 -->
### BR-SCP-004：ScopeDefinition 投影

Auth 内部的 ScopeDefinition 只使用 `enabled: bool` 表达启用状态，不引入独立的 requestable、runtimeEnabled 或“只允许旧应用使用”状态。enabled 必须显式存在；权威记录缺失该字段或格式错误属于目录不可用，不能默认启用。

首版跨服务投影仍只包含稳定 `name` 和 `requestable`：

- name 必须非空，在同一快照内唯一，并由 Auth 原样返回。
- requestable 固定由 enabled 投影，不能独立配置或写入；为 true 时允许新 ApplicationVersion 申请，为 false 时必须被新的申请拒绝。
- enabled=false 的 scope 不进入 Auth 新授权/签发的许可集合，也不进入已有凭据的实际有效权限集合；enabled=true 仍需通过用户同意、应用许可、token 范围等检查。OAuth 各阶段的处理分别由 UC014–019 定义。
- requestable 不表达用户 consent、token grant 或最终数据访问授权；消费方缓存不能替代 Auth 当前 enabled 的运行检查。
- 停用不删除 scope 定义或用户历史同意，也不等同于用户撤回；恢复必须保持同名 scope 原语义，不能复用旧名称扩大数据范围。Grant 与凭据恢复边界见 [BR-OAU-002](../use-cases/UC-AUTH-014-authorize-application.md#br-oau-002)。
- 内部 USERINFO_CAMPUS 的唯一名称 campus.whut、空 audience/无 profile 映射与授权披露由 UC031 定义；跨服务仍仅投影 name/requestable，不增加邮箱、用户认证或内部 kind 字段。
- 其它展示、安全分类或数据投影元数据不在本 UC 中提前定义。

本规则固定状态及其读投影，不增加目录写接口；生产持久化/部署装载另行交付，在线目录管理仍不在本用例范围内。

### 来自 `UC-AUTH-036`

<!-- 权威位置: use-cases/UC-AUTH-036-release-scope-enablement-changes.md#br-scp-013 -->
### BR-SCP-013：文案修正与同意展示一致性

同义文案修正保存前后值/原因，不改 G/grant revision/epoch/token，不让所有用户重同意，不把不可解释旧文案修成更广权限。

待提交 consent 绑定实际请求 R 的定义/文案摘要及展示凭证。View 生成新不可猜 presentation 标识并保存证据；Confirm 提交页面标识，最终事务同时校验保存标识、当前 R 定义摘要、Session/CSRF/App/grant。相关变化返回既有 interaction_changed，显式重读后确认；无关 Scope 变化不冲突。另一标签页 View 后旧表单不能借最新服务器快照通过。

审计保存实际展示证据及明确确认/复用历史同意来源，不含资料值，不给旧 grant 批量补历史快照。UC014 同步接受；UC035 引用共享规则但仍 DRAFT、不实现宿主协议。旧无证据交互须重新 View；静默复用 G 仍按原 prompt 规则，不凭空新增权限。

## 平台共享契约（按 spec 显式抽取）

> 这些是 `docs/` 根下的跨系统共享设计输入，**不进入工程基线**；只有本 spec 显式选择的章节才被抽取。
> 与源文件冲突时，仍以 §溯源 中列出的源文件为准。

### `platform/contracts/app-oauth-client-v1.md`：App OAuth Client 提供方契约 v1

#### 所有权与调用方

App Center 持有 Application＋channel 级稳定 client identity、confidential credential，以及依附 ApplicationVersion 的受审核 redirect URI 和 scopes。Auth 不保存另一份可独立修改的 client 注册表。管理规则见 [UC-APP-018](../../app-center/use-cases/UC-APP-018-manage-oauth-client.md)，可信读取规则见 [UC-APP-019](../../app-center/use-cases/UC-APP-019-resolve-oauth-authorization-context.md)，STABLE/GREY 渠道扩展分别见 [UC-APP-020](../../app-center/use-cases/UC-APP-020-manage-stable-publication-slot.md) 与 [UC-APP-021](../../app-center/use-cases/UC-APP-021-manage-grey-rollout.md)，协议见 [OAuth OIDC v1](../../platform/contracts/oauth-oidc-v1.md)。

管理接口接受 SESSION 转换后的 [trusted identity](../../platform/contracts/trusted-identity-v1.md) USER 身份。内部接口只接受 Auth 的 [service identity](../../platform/contracts/trusted-service-identity-v1.md)，audience 固定为 `iwut-app-center`，权限来自 App Center 本地 caller registry；逐方法授权，不经过公网、HTTP 或 gRPC-Web，也不把 client secret 当服务间凭据。

#### 三种生命周期

`ApplicationOAuthRegistration` 以 `(applicationId, channel)` 唯一，字段为 applicationId、channel、publicClientId、publicStatus、publicAuthorizationEpoch、confidentialClientId、confidentialStatus、confidentialAuthorizationEpoch、registrationRevision、createdAt、updatedAt。两个 clientId 均为服务端 UUIDv4、全局唯一、永久不重用；type 由其所在 slot 确定，状态为 `ACTIVE/DISABLED`。client identity 固定归属一个 channel，不包含 rpcApiMajor、Version 或 hostname。

`OAuthClientCredential` 以 confidentialClientId 唯一，字段为 confidentialClientId、applicationId、secretDigest、credentialRevision、rotatedAt。channel 从 confidentialClientId 的 registration 确认，不能跨渠道使用。它只服务于以后 confidential client authentication；secret 轮换不改变 registrationRevision。

`ApplicationVersionOAuthConfig` 以 applicationVersionId 唯一，字段为 applicationVersionId、applicationId 和：

```text
oauthRedirects {
  pkceRedirectUris: []RedirectURI
  confidentialRedirectUris: []RedirectURI
}
```

它使用独立 collection 存储，但生命周期严格依附 ApplicationVersion：与 Version 同事务创建/编辑，使用同一个 Version revision 做 OCC，提交时深拷贝进 Review snapshot，提交后不可独立修改。两个数组均非 null、各 0–10 项、内部唯一且彼此不交叉。详细 URI 规则见 [BR-VER-018](../../app-center/use-cases/UC-APP-002-create-application-version.md#br-ver-018)。

#### 管理接口

建议服务 `app_center.v1.oauth_client.OAuthClientService`。可执行 Proto、字段号与 HTTP annotation 在独立 API 仓库落地。

| 方法 | 输入 | 输出 |
| --- | --- | --- |
| RegisterOAuthClient | applicationId、channel、type、optional expectedRegistrationRevision | registration；仅 confidential 额外返回一次 clientSecret |
| GetApplicationOAuthRegistration | applicationId、channel | 当前管理员可见的 registration 元数据 |
| SetOAuthClientStatus | clientId、expectedRegistrationRevision、status | 新 registration；相同状态为 no-op |
| GetOAuthClientCredentialMetadata | clientId | credentialRevision、rotatedAt；不含 secret/摘要 |
| RotateOAuthClientSecret | clientId、expectedCredentialRevision | 新 credential 元数据及一次性 clientSecret |

每个 Application 每渠道每种 type 至多登记一次。registration 尚不存在时 expectedRegistrationRevision 必须为空，结果 revision=1；已存在且补登记另一 type 时必须提交当前 revision。登记不依赖 Version、Review 或 Publication；丢失登记响应时先查询，secret 丢失则轮换。禁用和重新启用使用 SetOAuthClientStatus，不删除 identity。

secret 为 32 随机字节的 base64url 无 padding 字符串。App 仅存 `SHA-256("iwut-oauth-client-secret-v1\0" || clientId || "\0" || secret)`，使用恒定时间比较；只保留当前摘要。创建/轮换成功响应使用 no-store；提交结果未知时不能返回可能未提交的 secret。

#### Auth 专用接口

服务 `app_center.v1.oauth_client.OAuthClientProviderService`：

| 完整方法后缀 | service permission | 输入 | 输出 |
| --- | --- | --- | --- |
| `/GetClientConfiguration` | `app.oauth.client.read` | clientId | identity 元数据（含固定 channel、registrationRevision、该 slot 的 authorizationEpoch）、tokenEndpointAuthMethod；CONFIDENTIAL 含 credentialRevision |
| `/VerifyClientSecret` | `app.oauth.client.verify` | clientId、clientSecret、expectedCredentialRevision | verified、credentialRevision；不返回摘要 |
| `/ResolveClientRuntimeConfiguration` | `app.oauth.runtime.resolve` | clientId、channel、rpcApiMajor、expectedRegistrationRevision | 当前批准的运行配置 |
| `/ResolveAuthorizationContext` | `app.oauth.context.resolve` | clientId、authId、channel、rpcApiMajor、expectedRegistrationRevision、expectedRuntimeVersion | 当前用户授权上下文 |
| `/GetApplicationPublishedRedirects` | `app.oauth.redirects.read` | applicationId | PublishedRedirectSnapshot |

完整 RPC 名由 `/app_center.v1.oauth_client.OAuthClientProviderService` 加表中后缀组成。permission 只授予指定 Auth 服务主体；SYSTEM、USER 和第三方 access token 均不能调用。Verify 对未知 client、错误 secret、PUBLIC、DISABLED 或 credential revision 不一致返回 `verified=false`。原 secret 只经 TLS 内网发送，拦截器和代理禁止记录 metadata/body。

`RuntimeConfiguration` 包含 clientId、applicationId、type、channel、rpcApiMajor、registrationRevision、authorizationEpoch、adminAuthId、versionId、publicationRevision、redirectUris、requiredScopes、optionalScopes、display、observedAt、validUntil。

`ApplicationDisplay` 包含 profileRevisionId、displayName、可空 description 和可空 icon。全部内容来自 `currentPublishedProfileRevisionId` 指向的同一 Application、APPROVED ProfileRevision；不提供 Application 技术名称 fallback，也不返回 HTML。运行 tuple 中的 profileRevisionId 即 `display.profileRevisionId`，不在 RuntimeConfiguration 顶层重复保存。

`AuthorizationContext` 包含完整 RuntimeConfiguration，加 authId 和可空 testerMembershipId。TEST 必须返回当前 ACTIVE Tester episode；STABLE/GREY 为空。`expectedRuntimeVersion` 为 `(versionId, publicationRevision, profileRevisionId, adminAuthId)`；expectedRegistrationRevision 独立传递。App 必须以一个 Mongo snapshot 同时比较预期 tuple、读取运行配置、当前公开资料和渠道用户资格。

redirectUris 来自批准 snapshot：PUBLIC 读取 pkceRedirectUris，CONFIDENTIAL 读取 confidentialRedirectUris；对应数组必须非空。requiredScopes/optionalScopes 来自同一 snapshot，不按 App 的 requestable 缓存过滤；Auth 根据 [Scope Catalog 契约](../../platform/contracts/auth-scope-catalog-v1.md) 对应的当前权威 enabled 和 OAuth UC 执行最终授权。前端不能指定 versionId、redirect URI、scope、adminAuthId 或“已审核”标记；channel 必须与 client 登记值完全相等，rpcApiMajor 只选择该渠道的权威 Publication；TEST/GREY/STABLE client 不能互相替代。

所有返回字段取自同一个 Mongo snapshot；observedAt 为建立 snapshot 的时刻，validUntil 不晚于 observedAt+5 秒。Auth 每个安全边界重新读取，不缓存延长。登录前后 registrationRevision 和 runtime tuple 必须一致；Profile 批准后当前公开指针发生变化也必须重新开始或重新展示。credentialRevision 只约束一次 secret 验证，不进入 runtime tuple。

Grant 按 [UC-AUTH-014 / BR-OAU-002](../use-cases/UC-AUTH-014-authorize-application.md#br-oau-002) 的 `(authId, applicationId, channel)` 业务主键保存，同应用同渠道的两类 client 及各 major 共享历史同意。App 提供可信的 client→applicationId/channel 归属，不管理 grant；Auth 不能从前端自报值推导共享范围。授权交互和 code 绑定精确 runtime tuple、redirect URI 和 scope；access/refresh 绑定不可变 channel/rpcApiMajor、authorizationEpoch、Tester episode。Version ID 只用于审计，后续在 token 原来的 major 上重新解析当前版本，不能由资源请求改选 major。Auth 保留历史同意集合，按当前有效交集决定权限；具体规则只由 UC-AUTH-014/016/018/019 定义。

#### Sector 的只读配置来源

Auth 唯一拥有 `applicationId → sector` 和 `(authId, sector) → sub`。App 的上述接口只提供可信 clientId/applicationId/channel/type 关系，不接受或返回客户端指定的 sector，不保有第二份 sector 映射。

`PublishedRedirectSnapshot` 包含 applicationId、entries、redirectUris、observedAt、validUntil。entries 按 `(channel,rpcApiMajor)` 排序，含 versionId/publicationRevision；redirectUris 是该应用当前已启用渠道、全部已发布 major 的批准 snapshot 中两类回调的去重排序并集。未发布 draft、历史已替换版本、没有对应 registration 的 type 不纳入；DISABLED client 不导致已有 sector 删除。无已发布回调时返回空集合；事实不一致或存储故障返回不可用，不伪造空成功。一次 snapshot 读完，期限同上；只读该应用，不能因它包含正式渠道就授予 TEST 用户正式权限。

Auth 用此快照提供标准 sector URI 的 JSON 清单。准备 OIDC 注册元数据时，对照同次 runtime 使用的 `(channel,major,versionId,publicationRevision)`；两份快照若不匹配就重新读取或失败关闭，不用跨版本拼接的清单完成注册验证。此查询不回调 Auth，不公开用户、secret、scope 或运行资格；标准清单的公开范围和协议见 OAuth/OIDC v1。

#### 资格变化与失败

client 不可用、对应回调数组为空、无 exact-major 渠道 Publication、无当前已批准公开资料或批准记录不一致均不可授权；TEST 还要求 ACTIVE Tester，GREY 还要求可信 authId 命中当前 rollout cohort。设计支持 channel=`TEST/GREY/STABLE`；GREY 随 UC-APP-021 工作包交付。正常缺少运行资格面向 Auth 返回统一 `FAILED_PRECONDITION`，受控诊断字段可区分内部原因；公开资料指针存在但目标缺失、跨应用、非 APPROVED 或内容损坏返回 `INTERNAL`。非法输入为 `INVALID_ARGUMENT`；服务身份失败为 `UNAUTHENTICATED/PERMISSION_DENIED`；存储或超时为 `UNAVAILABLE`。Auth 不用旧成功快照或 Application 技术名称兜底。

App 不回调 Auth；Auth 自行检查当前用户及 adminAuthId 的 Developer 状态。

#### 消费点与契约验收

Auth 在授权入口先解析 RuntimeConfiguration 并精确校验 redirect URI；登录后、用户确认和 code 兑换重新解析用户上下文。refresh、UserInfo 和每次委托签发按 OAuth/OIDC v1 的当前资格规则验证。confidential secret 只在 token/revoke 操作验证。

双方至少测试：每种 type 的 clientId 稳定；metadata 无 redirect/secret；一次 secret 返回；registration 与 credential revision 并发隔离；跨应用管理员；runtime tuple 混合；同 clientId 跨 Version/major 选择；伪造 Version/scopes/redirect；非法 redirect 不跳转；Tester 移除后重加；发布槽位变化；公开资料切换和损坏指针；hostname 迁移；快照过期；服务 permission；Auth→App 故障时零签发。

#### STABLE 扩展

[UC-APP-020](../../app-center/use-cases/UC-APP-020-manage-stable-publication-slot.md) 沿用同一组五个 provider 方法：STABLE runtime 精确读取 stableVersionId，用户上下文不要求 Tester Membership，testerMembershipId 按渠道为 TEST 必填/STABLE 为空，批准回调进入 sector 并集；管理面启用独立 `(applicationId, STABLE)` registration/credential。TEST 语义保持不变，STABLE client 不能代替 TEST client，Auth grant 继续按 `(authId, applicationId, channel)` 隔离。

#### GREY 扩展

[UC-APP-021](../../app-center/use-cases/UC-APP-021-manage-grey-rollout.md) 沿用同一组五个 provider 方法：GREY runtime 精确读取 exact-major GreyRollout 的 versionId；用户上下文使用 Publication 内部 cohortSeed 对可信 authId 重算 `grey-bucket-v1`，未命中时返回统一 runtime unavailable，不能披露 bucket 或 seed。GREY 不要求 Tester Membership，testerMembershipId 为空；批准回调进入 sector 并集。管理面启用独立 `(applicationId, GREY)` registration/credential，Auth grant 继续按 `(authId, applicationId, channel)` 隔离。

比例、目标 Version 或 Clear 都改变共享 publicationRevision，因此登录前 runtime tuple 不能跨 rollout 变化继续使用。Provider 不负责 `test > grey > stable` 默认路由；后续统一解析先选择 channel，Provider 再验证明确的 GREY client 和用户 cohort。

### `platform/contracts/auth-scope-catalog-v1.md`：Auth Scope Catalog v1 跨服务契约

#### 目的与所有权

本契约定义读取 Auth 权威 Scope Catalog 完整快照的线格式和原生 gRPC 边界。业务行为由 [UC-AUTH-001](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md) 及其 `BR-SCP-*` 拥有；本文件不复制 Auth 的内部持久化或目录管理规则。

Auth Center 是提供方，App Center 是首个消费方。可执行 Proto 由独立 API 仓库拥有，目标目录为 `auth_center/v1/scope_catalog/`。

#### gRPC 方法

首版只提供内部原生 gRPC：

```text
/auth_center.v1.scope_catalog.ScopeCatalog/GetScopeCatalogSnapshot
```

Proto 结构：

```proto
service ScopeCatalog {
  rpc GetScopeCatalogSnapshot(GetScopeCatalogSnapshotRequest)
      returns (GetScopeCatalogSnapshotResponse);
}

message GetScopeCatalogSnapshotRequest {}

message GetScopeCatalogSnapshotResponse {
  int64 revision = 1;
  google.protobuf.Timestamp generated_at = 2;
  repeated ScopeDefinition scopes = 3;
}

message ScopeDefinition {
  string name = 1;
  bool requestable = 2;
}
```

不声明 `google.api.http` annotation，不经 Gateway 暴露，不提供浏览器或 gRPC-Web 入口。

#### 快照语义

- `revision` 必须大于零，并遵循 [BR-SCP-003](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-003)。
- `generated_at` 必须是有效 UTC timestamp，并与 revision 绑定。
- `scopes` 是该 revision 的完整集合；空目录编码为空 repeated field。
- 每个 name 非空且唯一；列表按 name 的 Unicode code point 字典序排列。
- `requestable` 固定投影 Auth 当前 `enabled`，状态定义唯一引用 [BR-SCP-004](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004)。停用项仍返回，值为 false；不增加独立 runtimeEnabled 字段。
- PROTOCOL、RESOURCE 与 UC028 的 USERINFO_PROFILE 都使用同一 `name/requestable` 投影；kind、resource audience、profile field 和 UserInfo claim 映射均为 Auth 内部元数据，不进入 v1。App 不能从 scope 名之外猜测或重建这些字段。
- App 消费方继续把 `requestable = true` 的 name 用于版本申请、审核和发布规则的目录检查；它不是最终用户授权结果。Auth OAuth 路径直接检查自己的当前权威状态，不以 App 缓存或历史批准快照代替。
- 消费方遇到未知追加字段时必须忽略，以保持向后兼容。

#### 调用方身份

调用必须携带 [trusted-service-identity-v1](../../platform/contracts/trusted-service-identity-v1.md) 定义的可验证内部服务身份。Auth Center 在验签后按固定 full method → `auth.scope-catalog.read` 映射检查 caller 注册表；认证成功不自动产生读取权限。

测试 Auth Server 可以验证 consumer 行为，但生产等价 E2E 必须由真实 App signer 调用真实 Auth interceptor。

#### 错误边界

| 情况 | gRPC code | 稳定 reason |
| --- | --- | --- |
| 身份缺失或无效 | `UNAUTHENTICATED` | `ERROR_REASON_SERVICE_IDENTITY_REQUIRED` / `ERROR_REASON_INVALID_SERVICE_IDENTITY` |
| 身份有效但无读取权限 | `PERMISSION_DENIED` | `ERROR_REASON_SCOPE_CATALOG_READ_FORBIDDEN` |
| 权威目录暂不可用 | `UNAVAILABLE` | `ERROR_REASON_SCOPE_CATALOG_UNAVAILABLE` |
| 未预期内部错误 | `INTERNAL` | `ERROR_REASON_INTERNAL` |

错误 message 不得包含凭证、存储查询、连接地址、Scope 私有元数据或堆栈。调用方不得把失败时持有的过期快照包装成本次成功响应。

#### 契约测试要求

Provider 与 Consumer 至少共同验证：

1. gRPC full method 与 package/service/rpc 名称准确。
2. request message 没有业务字段或用户身份字段。
3. response 字段号和类型与本契约一致。
4. 空目录编码为空列表，不是错误或伪造占位 Scope。
5. duplicate/empty name、非正 revision、无效 generatedAt 或非稳定排序不能作为成功快照。
6. `UNAUTHENTICATED`、`PERMISSION_DENIED`、`UNAVAILABLE` 与稳定 reason 映射一致。
7. App Center E2E 的测试 Auth Server 实现同一生成接口，不维护另一份手写 wire model。
8. Provider 的 enabled 状态与 requestable 投影一致，启停递增 revision；完整快照保留停用项，App 的既有布尔校验无需新增状态分支。

#### 兼容性

- 本次 enabled 单状态决定保留 `bool requestable = 2`、消息名和 full method，不要求 App 修改 Proto 或 UC-APP-018 client 管理逻辑；App 无需持久化第二份 enabled。现有“true 可申请、false 不可申请”的消费方式保持兼容，新增约束是 Auth 从唯一状态生成该投影。
- v1 可以追加 optional 字段或新增错误 reason，但不得改变现有字段号、字段类型或 full method。
- 删除字段时保留其 field number 和 name 为 `reserved`。
- 改变完整快照、revision 或 requestable 的语义需要新的平台契约评审；不能只修改某一方实现。

#### 关联文档

- [UC-AUTH-001：获取 Scope Catalog 快照](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md)
- [ADR-001：Scope Catalog 权威来源与缓存](../../app-center/adr/ADR-001-scope-catalog-cache.md)
- [UC-APP-002：创建应用版本](../../app-center/use-cases/UC-APP-002-create-application-version.md)

### `platform/contracts/oauth-delegation-v1.md`：OAuth 委托上下文与 Traefik 契约 v1

#### 链路与身份隔离

```text
应用 ─ Bearer access token → Traefik
  HTTP：ForwardAuth → Gateway → Auth 在线校验 + 签发委托 JWS
        Traefik 复制委托 JWS → 固定 Router → 资源服务验签与业务授权
  gRPC：Traefik → Gateway 精确 unary 代理 → Auth → 资源服务
  gRPC-Web：Traefik 协议转换 → 同一 unary 代理
```

Traefik 阶段完成入口检查，但 token 真伪、grant、scope 的权威判断仍由 Auth 完成。随机 access token 不可本地验签；Traefik 不持有 Auth 私钥，也不查询 Mongo。不开 Redis，不缓存 token 校验结果或签发结果。

委托上下文使用 `x-iwut-delegation`，与 SESSION 的 [x-iwut-identity](../../platform/contracts/trusted-identity-v1.md) 分离。ID Token、平台 Session、service JWS 不可作为 OAuth Bearer token。第三方应用不能通过 OAuth scope 获得原有 developer/reviewer/管理员 USER 身份；管理端原有 SESSION 路由继续只接受平台 Session。

规则归属：[UC-AUTH-019](../use-cases/UC-AUTH-019-issue-delegation-context.md)、[UC-GW-002](../../gateway/use-cases/UC-GW-002-authenticate-oauth-and-forward.md)。本契约与 [ADR-GW-001](../../gateway/adr/ADR-GW-001-runtime-routing-and-protocol-adapters.md) 配合，保留其固定 Traefik 版本和三协议适配方式。

#### Auth 签发 RPC

可执行 route manifest、规范摘要字节与本地时钟观测格式见 [OAuth route policy v1](../../platform/contracts/oauth-route-policy-v1.md)。

唯一新内部方法为 `/auth_center.v1.oauth_delegation.OAuthDelegationService/IssueDelegationContext`。仅 native gRPC/TLS，调用者必须是授权 Gateway service principal，permission=`auth.oauth.delegation.issue`，audience 为 Auth，metadata：

- `authorization: Bearer <Gateway service JWS>`；按既有 service identity 验证。
- `x-iwut-access-token: <opaque token>`，恰好一个值，不带 Bearer。

请求字段：routeId、policyDigest、protocol、method、targetPath；签名协议值固定 HTTP 或 GRPC，gRPC-Web 转换后也是 GRPC。HTTP method 为大写方法名；gRPC method 为完整 RPC 名且不发送 targetPath。响应字段：delegationJws、expiresAt。不接收 userId、clientId、scope、角色、上游 URL 或任意 audience 覆盖。

部署路由目录是静态可信输入，同一工具生成 Gateway 路由与 Auth 的 OAuth route policy 清单。每项固定 routeId、目标 audience/upstream、协议与方法、HTTP 精确路径或受限路径模板及重写规则、requiredScopes（全部满足）、allowedChannels、策略版本；对规范化完整清单取 SHA-256 得 policyDigest。Auth/Gateway digest 不匹配拒绝服务，不从请求补全策略。OAuth 路由必须有明确非空 scope 要求；只拥有 openid 不自动获得业务 API 权限。

Gateway 以已匹配的静态路由构造请求，Auth 根据本地清单复核 method/path/audience。现有服务签发允许列表新增此精确 RPC 与允许 routeId/audience，不能用 `auth_center.*` 通配。UserInfo 是 Auth 自行认证的标准 DIRECT 端点，不再调用自身委托 RPC。

#### 委托 JWS

单个 compact JWS、不带 Bearer，大小至多 8 KiB。RS256、独立用途的签名 key/kid；header `typ=iwut-delegation+jwt`，不与公开 OIDC JWKS 或 USER/service 验证器共享可接受密钥集。

| claim | 语义 |
| --- | --- |
| iss、aud | 配置的 Auth issuer、单个目标资源 audience |
| sub | 内部 authId，只在平台内网下游使用，不向应用返回 |
| client_id、application_id | 已认证 token 所属 client 和应用 |
| grant_id、grant_revision、grant_revocation_epoch | 按用户、应用及渠道共享的授权引用、审计 revision 与撤销 epoch；同渠道不同 client 可携带相同 grant_id |
| channel、rpc_api_major、client_authorization_epoch | token 固定运行上下文及 client 状态 epoch |
| scopes | UC-AUTH-019 计算的有效交集 E；不包含当前版本未允许的历史同意或 token 外的新增 scope |
| route_id、policy_digest、protocol、method | 绑定本次路由/策略/协议/操作 |
| target_path | HTTP 重写后的 escaped path；gRPC 不出现 |
| iat、nbf、exp、jti | 签发时间、当前有效、最长 5 秒、独立随机 ID |

exp 不晚于 access token 到期时间。无 permissions、developer_status、email、学校关联值、平台 Session 或 token 原文。Auth 检查 token 对本 audience 的许可；token 的 audience 集合由已授予 scope 的受信映射产生，客户端不能自报。

client_id 始终为本次 access token 所属 client，不因 grant 共享而替换；Auth 按 [BR-OAU-018](../use-cases/UC-AUTH-019-issue-delegation-context.md#br-oau-018) 验证 token、grant 和 App client 归属一致。

资源服务必须验证签名、固定算法/typ/kid/issuer/audience、时限和本次 method/route/policy/target_path，再以 sub 做数据归属检查，以 client_id/application_id/channel 做应用环境约束。route policy 显式配置非空 allowedChannels，允许 TEST/GREY/STABLE 的唯一子集；未知或重复项拒绝。仅限正式渠道的路由拒绝 TEST token；允许多个渠道的共享资源仍分别检查各自 grant/E，不能因为 OIDC sub 相同绕过渠道许可。可验证委托 JWS 不等于全部业务许可。不得把委托转换成通用 USER 管理身份。只在配置明确启用的 OAuth 方法接受该 header，未知入口拒绝。

HTTP path 必须经过路由生成器规定的单次解析和固定重写；拒绝非法 percent encoding、编码斜线/反斜线、dot segment 和无法唯一匹配的路径。Gateway 签发请求与后端收到的 escaped path 必须字节相等；查询参数不作为路径签名的一部分，业务仍验证其中的资源 ID/过滤条件，不能把 query 当授权范围来源。

#### Traefik HTTP 契约

OAUTH2 路由中间件顺序固定：

1. 拒绝重复/别名/下划线混淆的身份或凭据 header；删除外部 x-iwut-identity、x-iwut-delegation、x-iwut-session、x-iwut-access-token、service/policy 身份头及旧用户头。保留待检查的单个 Authorization。清理外部伪造 Forwarded/X-Forwarded-*，由可信入口重新构造。
2. ForwardAuth 指向内网 Gateway，URL 路径中的 routeId 来自生成配置；Gateway 与受信转发 method/URI 对照匹配，不能从用户 header 选择路由。认证 listener 不暴露公网，只接受 Traefik 受信网络/连接。
3. 配置 `trustForwardHeader=false`、`forwardBody=false`、显式 authRequestHeaders 最小白名单（Authorization 及受控追踪 ID）；由 Traefik 生成的转发元数据在受信边界内校验。`authResponseHeaders=[x-iwut-delegation]`，禁止宽泛正则复制身份头；限制认证响应 body 为 4096 字节、上下文 header 为 8 KiB。
4. 仅认证 200 且有恰好一个合法形状的委托 JWS 才继续。Traefik 复制该 header，随后移除 Authorization、全部内部请求凭据、官方门户 Cookie 与路由策略辅助 header，再按同一固定路由转发。认证响应不向最终客户端泄露内部 JWS。
5. 业务 upstream 不对公网可达；资源服务仍按前节独立验签。不得把认证成功当作省略验签的理由。

以上行为需用固定版本的真实 Traefik 验收；若 ForwardAuth 200 缺 header 无法由原生配置拒绝，Gateway 的认证处理器必须将缺失签名转换为 503，资源服务也必须拒绝缺失身份。关闭 authSigninURL 等自动 API 登录跳转。签发/转发每步有界 deadline（初始建议总鉴权 2 秒）；认证失败不得转发业务请求，不自动重试业务 mutation。

`OIDC_HTTP` DIRECT 另设明确凭据白名单：/token 与 /revoke 可保留 Basic；/userinfo 可保留 Bearer；/authorize 与 /portal/* 只向 Auth 传门户 cookie/指定 Session；其他 client 身份头仍先清理。只有明确登记的 POST /portal/session 可保留 x-iwut-session。不允许为了 token endpoint 全局打开 Authorization 转发。Auth sector URI 的专用 host 路由也仅 GET /redirect-uris.json，Traefik 按部署受信后缀及固定 UUID 主机名格式匹配到 Auth upstream，Auth 再核对完整 host 与已分配 sector 的归属。新增 sector 无需重新生成每应用 Router；未知 UUID 由 Auth 返回 404。不得把请求 Host 当作新 sector 的创建依据或自由上游地址，未知 host 拒绝。发现/JWKS 只 GET；授权页面及标准端点不经 gRPC-Web 转换。

#### 错误与协议适配

| 情况 | HTTP | native gRPC / gRPC-Web |
| --- | --- | --- |
| token 缺失、非法、过期、授权已撤回 | 401，Bearer invalid_token | UNAUTHENTICATED |
| token 有效但本路由 scope 不足 | 403，Bearer insufficient_scope | PERMISSION_DENIED |
| 限流 | 429、Retry-After | RESOURCE_EXHAUSTED |
| Auth/App 不可用、内部凭据/策略配置失效 | 503 | UNAVAILABLE |

native gRPC 与转换后的 gRPC-Web 必须经现有 Gateway unary 前置代理构造合法 gRPC status/trailer，不直接套 HTTP ForwardAuth 错误。非法路由/方法沿用现有未知入口拒绝规则，不猜测 token 类型或降级 SESSION/DIRECT。scope 错误只公开该路由可公开的要求，不泄露用户其它授权。

#### 撤销与时钟边界

Auth 本地 grant/token 撤销与最终签发共用原子栅栏：撤销提交后开始的新检查不得再成功。已签发的委托 JWS 最长 5 秒，资源服务只允许 1 秒时钟容差；部署必须监测时钟偏移，超界停止签发。

App 使用最长 5 秒的单次快照，Auth 只在快照未过期时完成本次决策；它不是跨库锁或永久租约。故 App 配置/资格变化到最后一个旧委托可被接受的上界为约 11 秒（快照 5 秒 + JWS 5 秒 + 时钟差 1 秒）。Auth 本地撤回的上界为约 6 秒。已开始的业务操作不回滚，长任务/流式 RPC 不在首版范围，不能声称全链路即时撤回。

token 校验不依赖原登录 Session 继续存在；用户退出平台 Session 不隐式撤回第三方 grant。账号不可用、grant/refresh family 撤销、client/config/资格变化按相关 UC 拒绝；第三方自己的登录会话、已下载数据不由此自动删除。

#### 验收与启用门禁

新增路由必须同时具备 Auth scope/audience 定义、App 批准 scope、资源服务专用委托验证器与业务权限测试。未具备时编译/启动校验拒绝启用该路由。测试伪造头、错误 token 用途、错误 aud/typ、route 混淆、跨应用 token、授权撤回、App 快照到期、secret 轮换、三协议失败零转发和直接绕过 Edge；ID Token 无论签名是否正确都不能调用业务 API。

配置行为依据 [Traefik ForwardAuth v3.7](https://doc.traefik.io/traefik/v3.7/reference/routing-configuration/http/middlewares/forwardauth/)。先完成 UC-GW-002 和联合验收，再改变现有 OAUTH2 默认关闭状态；本文不要求现有 SESSION 路由改用新的 header 或期限。

### `platform/contracts/oauth-oidc-v1.md`：OAuth 与 OIDC 接入协议 v1

#### 范围与职责

提供 Authorization Code Flow，用 OIDC ID Token 表达应用登录结果，用独立的 opaque access token 表达委托访问。Auth 拥有登录、consent、grant 和 token；App 拥有 client 身份/secret，以及 ApplicationVersion 中受审核的 redirect URI 和 scopes；Traefik/Gateway 执行入口鉴权，资源服务执行业务授权。

相关业务规则由 [UC-AUTH-014](../use-cases/UC-AUTH-014-authorize-application.md) 至 [019](../use-cases/UC-AUTH-019-issue-delegation-context.md)、[UC-AUTH-028](../use-cases/UC-AUTH-028-disclose-user-profile-to-applications.md)、[UC-AUTH-030](../use-cases/UC-AUTH-030-manage-application-user-storage.md)、[UC-APP-018](../../app-center/use-cases/UC-APP-018-manage-oauth-client.md) 至 [021](../../app-center/use-cases/UC-APP-021-manage-grey-rollout.md) 拥有。跨服务 App 接口见 [App OAuth Client v1](../../platform/contracts/app-oauth-client-v1.md)，入口和下游身份见 [OAuth 委托上下文 v1](../../platform/contracts/oauth-delegation-v1.md)。

#### 客户端配置

| 配置 | 使用场景 | token endpoint 认证 | PKCE |
| --- | --- | --- | --- |
| `PUBLIC_PKCE` | 原生客户端、浏览器应用，不能保守 secret | `none`，表单必须含 client_id | 必须 S256 |
| `CONFIDENTIAL_SECRET` | 能保守 secret 的应用后端 | `client_secret_basic` | 支持且建议叠加；一旦授权请求提交 challenge，兑换必须验证 |

两者都是授权码流程；client secret 认证应用后端，PKCE 绑定本次发起者与兑换者。不是 `client_credentials` 登录用户，也不支持 implicit/password grant。不支持 `client_secret_post`、`plain` PKCE、URL 中的 secret；多个认证来源或重复单值参数直接拒绝。Basic 按 RFC 6749 §2.3.1 编码。

PUBLIC client 不能提交 secret 冒充 confidential；CONFIDENTIAL client 不能省略 secret 降级为 public。无 PKCE 的 confidential OIDC 客户端必须依照下述 nonce 检查，在验证 ID Token 前不得建立应用会话或使用返回的 token。

每个 Application 每渠道（TEST/GREY/STABLE）分别登记稳定 PUBLIC/CONFIDENTIAL clientId 和 confidential secret；clientId 固定 channel，不绑定 RPC major、Version 或 hostname。不同渠道不得互用 client、grant、code、access/refresh token；App Center 已通过 UC-APP-019/020/021 交付 TEST/STABLE/GREY provider，Auth 按 UC014 的渠道资格规则消费。redirect URI 不保存在 client registration 中，而在当前批准并发布的 ApplicationVersion 中以 `pkceRedirectUris/confidentialRedirectUris` 表达。切换 Version 可以改变完整 URI，包括 hostname，而不重建 clientId。PUBLIC 与 CONFIDENTIAL 可以同时受支持，但使用两个 clientId，分别执行各自不可降级的安全规则。

#### 公网端点与响应

部署固定 HTTPS issuer，例如 `https://auth.example.org/auth-center/oidc`。issuer、端点和签发内容都来自受信配置，不能从请求 Host/Forwarded 推导。

| 相对 issuer 的路径 | 方法 | 入口策略与用途 |
| --- | --- | --- |
| `/.well-known/openid-configuration` | GET | DIRECT；discovery |
| `/jwks` | GET | DIRECT；仅 OIDC 公钥 |
| `/authorize` | GET、POST | DIRECT；Auth 自行校验参数及官方登录门户会话 |
| `/token` | POST | DIRECT；Auth 自行校验 client/code/verifier 或 refresh token |
| `/userinfo` | GET、POST | DIRECT；Auth 自行在线校验 access token，不使用 Session |
| `/revoke` | POST | DIRECT；Auth 自行校验 client 与待撤销 token |

上述 DIRECT 不等于无鉴权，只是不经过 Session→用户 JWS 的转换。标准端点属于 `OIDC_HTTP`，显式加入 Gateway 路由 schema；不能假造 HTTP annotation 或套用 Kratos ProtoJSON envelope。POST authorize/token/revoke 使用 `application/x-www-form-urlencoded`；UserInfo 的 token 仅接受 `Authorization: Bearer …`。不支持 query/body 传 access token。Discovery/JWKS 可公开缓存，其余响应 `Cache-Control: no-store`、`Pragma: no-cache`。

成功兑换示例（示例值不是可用凭据）：

```json
{
  "token_type": "Bearer",
  "access_token": "<opaque random token>",
  "expires_in": 900,
  "id_token": "<signed JWT, different from access_token>",
  "scope": "openid email"
}
```

只有按 UC-AUTH-016 获得离线授权时才增加 `refresh_token`。刷新响应保留 access_token/token_type/expires_in/scope/refresh_token，首版不重新签发 ID Token。

Discovery 必须准确声明 issuer、authorization_endpoint、token_endpoint、userinfo_endpoint、jwks_uri、revocation_endpoint；`response_types_supported=[code]`、`grant_types_supported=[authorization_code,refresh_token]`、`subject_types_supported=[pairwise]`、`id_token_signing_alg_values_supported=[RS256]`、`token_endpoint_auth_methods_supported=[none,client_secret_basic]`、`code_challenge_methods_supported=[S256]`。`response_modes_supported=[query]`、`authorization_response_iss_parameter_supported=true`；revocation 同样支持 none/basic。scopes_supported 仅列出实际装载、enabled=true 且已实现的 scope；不宣称动态注册、logout、introspection 或 JWT access token profile 已实现。

UC030 的 `POST /v1/application-user-storage:batchGet` 和 `POST /v1/application-user-storage:mutate` 不是 issuer-relative OIDC 端点，也不写入 Discovery。它们是 Auth Center 资源端点，只接受 `Authorization: Bearer <opaque access token>`，要求当前 `iwut-auth-center` audience 与独立 `storage.read` / `storage.write` scope；不接受 Session、service/user JWS、client secret、query 或 body token 替代。

#### Scope 启用与兼容投影

Scope 单一启用状态与 requestable 投影唯一由 [UC-AUTH-001 / BR-SCP-004](../use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004) 定义；OAuth 当前目录许可集合 C 及授权/恢复边界见 [UC-AUTH-014 / BR-OAU-001、002](../use-cases/UC-AUTH-014-authorize-application.md#br-oau-001)。本协议不增加 requestable 与 runtimeEnabled 两个独立开关。

App 继续使用已有 requestable 字段进行版本管理检查；Auth 的 authorize、code 兑换、refresh、UserInfo 和委托签发分别遵循 UC014–019 的当前目录检查。停用不会调用用户撤销用例或抹掉历史同意。目录故障使用依赖错误，Discovery 缓存或 App 旧快照不改变运行判断。

`kind=USERINFO_PROFILE` 是 Auth 内部 Scope Catalog 元数据，不扩展跨服务 `ScopeDefinition` 线格式。其名称固定为 `profile.<fieldKey>`，audience 为空，并按 UC028 一对一映射 UC005 字段；App 仍只看到 name/requestable。该类 scope 与 PROTOCOL/RESOURCE 一起进入实际 enabled 集合，但只用于 UserInfo，不产生 Gateway 资源 audience 或委托路由。

`storage.read` 与 `storage.write` 是 audience 固定为 `iwut-auth-center` 的 RESOURCE scope，可由 Application Version 声明为 required 或 optional。两者互不推导，也不由 `openid`、`offline_access` 或 Profile scope 推导；每次存储请求均重新计算 token、grant、当前 Version scopes 与 enabled Catalog 的交集。

UC031 扩展内部 kind=USERINFO_CAMPUS：只允许 campus.whut，audience/profileField/ProfileValueType 为空。它进入当前 enabled scope 集合、App 声明审核与 consent，UserInfo audience 覆盖它，不产生资源 audience。UserInfo 有有效 scope 且认证存在时输出 iwut_campus={institution:"WHUT",certified:true}，未认证省略；不披露邮箱/认证时间/标识，不进入 ID Token。Discovery claims_supported 增加 iwut_campus，scope 列表仅实际 enabled；授权、故障与注销规则唯一见 UC031。

#### 授权请求与登录门户

必填 `response_type=code`、client_id、精确 redirect_uri、含 `openid` 的 scope、state、nonce，以及产品扩展参数 `iwut_channel=TEST|GREY|STABLE`、正整数 `iwut_rpc_api_major`；PUBLIC 额外必填 code_challenge/code_challenge_method。channel 必须精确等于 client 登记渠道；major 只选择该渠道 App Center 的权威 Publication，不能覆盖 Version、回调或 scope。两者绑定到 code/token/family，后续资源请求、UserInfo 或 refresh 不接受改选。客户端每次新建至少 32 随机字节的 state、nonce；服务端接受 43–128 字符的 base64url 值，不把 nonce 当用户身份。PKCE verifier 为 RFC 7636 规定的 43–128 个 unreserved ASCII 字符；challenge 为 SHA-256 后无 padding 的 base64url，固定 43 字符。

Auth 在建立登录 interaction 前以 clientId、iwut_channel 和 iwut_rpc_api_major 调用 App 的 `ResolveClientRuntimeConfiguration`，从 exact-major 当前渠道 Publication 的批准 Version snapshot 取得 effective redirect URIs 和 scopes，并从当前已批准 ProfileRevision 取得展示资料，再先精确匹配 redirect_uri。runtime tuple 包含 versionId、publicationRevision、profileRevisionId 和 adminAuthId；用户登录后以该 tuple 调用 `ResolveAuthorizationContext`，确认和 code 兑换时继续重查。任何 tuple 变化都不能把旧回调或展示资料与新 scopes、Profile、Tester 或 Grey cohort 资格拼接。

Grant 业务主键为 `(authId, applicationId, channel)`，具体约束由 [BR-OAU-002](../use-cases/UC-AUTH-014-authorize-application.md#br-oau-002) 定义。同应用同渠道的 PUBLIC/CONFIDENTIAL client 及各 major 共享历史同意；grantId 是稳定引用 ID，不以 client 或 Version 为授权身份。code、access/refresh token 和 family 仍各自绑定 client，不能跨 client 兑换、刷新或撤销；共享同意不省略各自的 client authentication/PKCE、当前版本资格或 offline_access 确认。历史同意集合 G 不因当前版本 scope 减少而删减；只有本次请求超出 G 的部分需要新增同意。实际访问使用 token、G、当前批准版本及 Auth 当前目录许可集合 C 的交集，UC014/016/018/019 定义唯一业务规则。revision 用于 OCC/审计，用户撤回递增共享 grant 的独立 revocationEpoch，对同应用同渠道所有 client 的旧凭据生效；新增同意不使旧 token 失效，也不自动扩大旧 token。授权交互和 code 始终绑定其创建时的精确 runtime tuple 与 redirect URI；旧 code 不能因 grant 可延续而兑换到新 Version 的回调。secret 轮换只影响之后的 confidential client authentication，不单独撤销 grant、access token 或 refresh family。

支持 `prompt=none|login|consent`（首版单值）、非负整数 max_age。申请 offline_access 必须 prompt=consent 并实际确认，缺失时返回 invalid_request，不静默授予离线访问。无 prompt 时可复用尚有效的平台登录与既有 grant；none 不允许显示 UI，缺登录/新权限分别返回 login_required/consent_required。login/max_age 要求重新走 UC007/012 的认证，不能靠刷新门户 cookie 伪造 auth_time。nonce 写入最终 ID Token，state 原样返回。重新认证不得复用进入 prompt=login 前的同一 Session；auth_time 取 Auth 记录的实际认证时间，不接受浏览器上报。

官方 Auth 登录/consent 门户是交付的一部分；下述 /portal 路径也相对 issuer，不是站点根目录。浏览器先走既有注册/登录能力，取得平台 Session 后，在同源 `POST /portal/session` 用 `x-iwut-session` 建立 `__Host-iwut-portal` cookie：值为原 Session，Secure、HttpOnly、Path=/、SameSite=Lax，寿命不长于 Session；Auth 仍逐次在线验证。该桥接只接受配置的官方 Origin、JSON 和自定义 header，禁止跨域 CORS。cookie 只在 Auth 专用主机使用，代理不能传给应用。

门户确认使用同源 `POST /portal/interactions/{interactionId}/confirm`，含绑定 Session/interaction 的服务端随机 CSRF token、用户选择的 optional scopes 与同意/拒绝决定。Auth 重新检查 Session 归属及 interaction；请求体不接受可覆盖的 authId/client/redirect/scope 定义。禁止第三方 iframe 嵌入（CSP frame-ancestors 'none'），页面 Referrer-Policy 为 no-referrer，不加载第三方统计脚本。交互标识本身不是用户授权凭据。

原生应用使用系统浏览器和已登记的 HTTPS app/universal link 回调；前端 verifier/state/nonce 只保存在发起端。首版不设计 custom scheme、loopback 回调或把原生平台 Session 放入浏览器 URL 的 SSO 桥。官方宿主已有 Session 的无感浏览器迁移另行交付；允许在门户重新认证。

成功通过 303 跳回精确登记的 redirect_uri，仅附加 code、state、iss；客户端核对 iss 与发起时保存的 issuer。错误只有在 client 与 redirect_uri 已通过校验后才允许回跳；恶意/未知回调留在 Auth 本地报错。回调登记禁止占用 code/state/iss/error 等响应参数。应用处理一次回调后清除 URL 中的 code，不在日志或 Referer 中传播。

#### 凭据与身份格式

授权码、access token、refresh token 分别由 CSPRNG 产生 32 字节，base64url 无 padding；用途隔离的 SHA-256 摘要建索引，原值只在成功响应中出现。Session、三类 OAuth 凭据即使形状相同也只能查各自的存储，禁止自动回退。数据库 TTL 清理不代替 expiresAt 检查。

| 对象 | 首版有效期 | 消费方 |
| --- | --- | --- |
| 授权交互 | 10 分钟 | 官方门户 |
| 授权码 | 90 秒，一次性 | token endpoint |
| access token | 15 分钟，仍逐次在线查授权 | UserInfo / Gateway |
| ID Token | 5 分钟 | 该 client 的登录处理 |
| refresh family | 30 天未成功刷新失效；自首次签发起最长 180 天 | token endpoint；滑动闲置期限＋固定绝对上限 |

上述天数按 24 小时计算。refresh 的滑动更新、到期边界和 access token 剩余寿命截断规则唯一由 [UC-AUTH-016 / BR-OAU-010](../use-cases/UC-AUTH-016-refresh-application-tokens.md#br-oau-010) 定义；轮换改变 token 值，续期只移动闲置截止时间，不重置整条链的绝对上限。

ID Token 使用独立 OIDC RSA 签名密钥与 JWKS（RS256，RSA 至少 2048 bit）。header 为 `alg=RS256,typ=JWT,kid=<configured key>`；claims 为 iss、sub、单值 aud=client_id、iat、exp、auth_time、nonce、at_hash。at_hash 按 OIDC RS256 的 SHA-256 左半摘要规则，从实际 access token 计算。不包含平台 Session、内部 authId、学生关联值、developer/reviewer 权限或全量资料。

client 必须用预先信任 issuer 的 discovery/JWKS 验签，检查算法、iss、aud、exp、nonce、at_hash；ID Token 的时钟容差最多 30 秒，max_age 请求还须检查 auth_time；未知 kid 只允许对固定 JWKS 地址进行有界刷新，不访问 JWT 提供的 URL。ID Token 不作为 API Bearer token；取得后 client 可自行建立应用会话，其寿命由应用管理。OIDC 签名密钥退役前保留公钥至少覆盖已签 token 的有效期、容许时钟差和 JWKS 缓存期限。

pairwise sub 的业务所有权和持久化由 [BR-OAU-021](../use-cases/UC-AUTH-015-exchange-authorization-code.md#br-oau-021) 定义：一个 Application 一个稳定 sector，所有 channel/type/major/Version 共用。Auth 从 App 验证 clientId→applicationId 后创建映射；App 不保存 sector/sub，用户和开发者不能自选其他应用的 sector。同一 sector 下 PUBLIC/CONFIDENTIAL 的 sub 相同，但 ID Token 的 aud 仍分别为各自 clientId，不能跨 client 使用 ID Token 登录。

UserInfo 的资料扩展使用固定顶层自定义 claim `iwut_profile`，其值是完整 field key 到已定义 JSON 值的 object；每次只包含当前有效 `profile.<fieldKey>` scope 对应且用户当前已填写的字段。STRING/DATE 为 string、INTEGER 为 number、BOOLEAN 为 boolean、STRING_SET 为规范排序的 string array；ACADEMIC_GRADE 输出按服务端当前学年推算、在所属阶段最后学年封顶的 `<STAGE>_<YEAR>` string，不披露锚点或确认时间。没有值时省略该 key，全部为空时省略 `iwut_profile`。该 claim 不进入 ID Token，不包含 revision/updatedAt，也不能覆盖 sub/email/email_verified。精确授权、生产字段、推算、故障与生命周期规则见 [UC-AUTH-028](../use-cases/UC-AUTH-028-disclose-user-profile-to-applications.md) 与 [UC-AUTH-005 / BR-UPF-017–018](../use-cases/UC-AUTH-005-edit-own-user-profile.md#br-upf-017)。Discovery 的 `claims_supported` 在交付后增加 `iwut_profile`，`scopes_supported` 只列实际 enabled 的资料 scope。

UserInfo 的 `email/email_verified` 只投影 UC011 当前唯一已验证登录邮箱，不披露列表或其他学校地址。校园扩展 `campus.whut` 输出最小 `iwut_campus` 对象 `{"institution":"WHUT","certified":true}`，只在当前授权与学校绑定依据有效时提供，删除最后依据后的新读取省略；不进入 ID Token、不带校园邮箱/认证时间/内部 ID。规则引用 UC017 与修订 UC031；旧独立永久事实披露已经交付，新绑定/撤回消费尚未实施，不能把历史 token 中的事实当作永久当前资格。

#### 标准 sector 注册与回调清单

Auth 配置专用稳定 HTTPS 域名后缀 `sectors.<platform-domain>`，为每个应用生成随机 UUID sectorId，并保存完整 URI，例如 `https://<sectorId>.sectors.example.org/redirect-uris.json`。**URI 的 hostname 才是标准 Sector Identifier**；不同 Application 必须不同 hostname，不能只靠同一 host 下不同路径实现隔离。所有该应用的 client 注册元数据使用同一个 sector_identifier_uri，按 `(authId, sectorId)` 的持久映射生成 sub。已分配的 host/URI 不随版本或环境密钥变化；需要稳定 DNS、TLS 和备份，不能临时重建。

这是服务端受控的静态注册，不要求公开动态 client 注册接口。sector_identifier_uri 为 Auth 生成的只读元数据，客户端不需要获取 sector 才能登录；App 只提供 applicationId/client 归属和 [GetApplicationPublishedRedirects](../../platform/contracts/app-oauth-client-v1.md#sector-的只读配置来源) 的批准回调事实，不保存或更新 sector。

标准 URI 仅 GET，成功直接返回 `application/json` 的字符串数组，不加 envelope。数组为该 Application 当前已启用渠道、已发布 major、两种 type 的批准回调去重排序并集；它是注册描述，不是实际授权回调白名单。每次 authorize/code 兑换仍只允许选中 client/channel/major 的精确回调，不允许因 URI 清单含有别的渠道就跨渠道跳转。

Auth 为运行配置准备/更新静态 OIDC 注册元数据时，确认本 client 生效的所有 redirect_uris 均包含在同一有效快照的 JSON 清单中；hostname 迁移或新增 major 回调时重新确认。App 仍是唯一配置权威，Auth 不维护可独立修改的回调副本。验证可直接消费生成 JSON 的同一受信快照，不要求 Auth 经公网请求自己；对外端点必须与该 JSON 语义一致。版本并发变化按 provider 的 entries/version 对照规则重读或失败关闭，不使用陈旧白名单。

清单公开仅包含回调 URI，不含 scopes、client secret、用户、学校关联或 token；URI 的 query 本就不得嵌入秘密。已分配 sector 暂无发布回调可返回空数组；未知 sector 404，App 故障或快照过期 503，不能返回旧值或假空数组。响应 no-store。清单读取不创建新 sector，不接受任意外部 URL，也不能用于 SSRF 代理。

跨域回调使用同一个稳定 sector URI，其清单只随批准发布事实更新，用户 sub 不变。认证套件用于验证此已明确的 sector/注册契约，不再把是否补 sector 元数据留作实现时决定。标准依据见 [OIDC Core §8.1](https://openid.net/specs/openid-connect-core-1_0.html#PairwiseAlg) 和 [Registration §5](https://openid.net/specs/openid-connect-registration-1_0.html#SectorIdentifierValidation)。

#### 错误、CORS 与限额

协议端点返回 OAuth/OIDC JSON error，不包装业务 envelope。无效 client 统一 invalid_client（Basic 失败 HTTP 401 并带 WWW-Authenticate）；失效 code/verifier/refresh 统一 invalid_grant（400）；非法参数 invalid_request，越界 scope invalid_scope。不要向攻击者区分 secret、用户、grant 是否存在。依赖故障返回 503 与 temporarily_unavailable，不当成用户拒绝或已撤销。

UserInfo 无效 token 返回 401 Bearer invalid_token；scope 不够返回 403 insufficient_scope。API 不返回登录 302。revocation 已失效/未知/不属于调用 client 的 token 统一 200；不支持的 token 类型用 unsupported_token_type。

PUBLIC token/UserInfo/revoke 的浏览器 CORS 只允许当前批准并发布 Version 中 PUBLIC_PKCE effective callbacks 对应的 HTTPS origin（无 cookie credentials），缺 Origin 的原生调用仍按协议认证；preflight 无 token 时仅根据当前 effective public origins 联集返回允许的方法/headers，实际请求仍按认证后的 client 再匹配 Origin；验证 preflight 不授予访问权限。CONFIDENTIAL token/revoke 不启用跨域浏览器访问。授权端点仅允许顶层导航，不提供跨域 fetch 登录。

请求体最大 16 KiB、scope 最多 32 项、单项最多 128 ASCII 字符；单值参数重复、未知 grant/response_type 均拒绝。默认每 IP 120 次/分钟、每 client 300 次/分钟、每登录用户 30 次授权确认/分钟，可部署调小；429 携 Retry-After。code、token、secret、verifier、cookie、签名上下文、邮件及用户资料不得进入访问日志、trace、metrics 标签或审计原文。

ApplicationUserStorage 对 PUBLIC client 复用同一当前 callback HTTPS origin 校验，无 cookie credentials；CONFIDENTIAL client 不开放浏览器 CORS。无效 token 返回 401 Bearer invalid_token，缺 scope 返回 403 insufficient_scope；stale CAS 返回 409 和非负 `minimumRevision` 下界，调用方仍须重新读取，不能把该值直接当作下一次 expectedRevision。响应固定 `Cache-Control: no-store`，请求固定最大 16 KiB，限额不以任意存储 key 作为无界维度。

#### 交付依赖与验收

1. App 先扩展 UC-APP-002/003/004/005 的 Version 依附 oauthRedirects 创建、编辑、审核与策略，再由 UC-APP-018 提供 Application＋channel 级稳定 identity/credential，UC-APP-007/019 负责发布检查与运行资格快照。
2. Auth 实现 UC-AUTH-014/015/017/018/019，门户与 Gateway 同步交付；UC-AUTH-016 是独立离线授权工作包，未启用时 discovery 必须去掉 refresh_token，拒绝 offline_access，不能部分宣称支持。
3. 初版最小协议 scope 装载 `openid`、`email`、`offline_access`：Auth 维护稳定语义/用户可读说明/映射；App 版本仍须声明并通过原有审核。资源 scope 必须有已交付资源服务、scope→audience→route 映射；USERINFO_PROFILE scope 必须有 UC028 已验证的一字段一 scope 映射、BR-UPF-017 真实资料字段定义，当前年级还必须有 UC029 权威时间表。不接受开发 fixture。生产 Catalog 装载能力是实现依赖，不需要先做在线 Catalog 管理 UC。
4. Gateway OAUTH2、OIDC_HTTP 与资源服务委托验证通过真实三方联合测试后显式启用。当前 ACTIVE 契约继续有效，本文不使旧实现自动具备新能力。

验收至少覆盖两种 client、confidential+PKCE、code/refresh 重放、nonce/state 错配、同一 clientId 的 Version/hostname/major 回调切换与未登记回调、登录前后 runtime tuple 变化、scope 越权、跨 major 历史授权保留、渠道授权隔离、仅新增 scope 重新 consent、同应用所有渠道/type 的 sub 一致及不同应用隔离、secret 轮换不撤销 grant/既有 token、App 停用、UserInfo 最小披露、HTTP/原生 gRPC/gRPC-Web，以及依赖故障时不转发。启用前还需实际 OIDC 客户端库互通测试；未通过认证不得宣称通过 OpenID Certification。

#### 标准依据

[OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) 定义认证结果、ID Token 校验与 pairwise sector；[OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) 定义元数据。[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1.1) 要求 public client 使用 PKCE，建议 confidential client 也使用；[RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html) 固定 verifier/challenge 编码。[RFC 9207](https://www.rfc-editor.org/rfc/rfc9207.html) 定义授权响应中的 issuer 标识。[RFC 6749](https://www.rfc-editor.org/rfc/rfc6749.html)、[RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html) 分别约束 client 认证与撤销端点。本文的期限、权限集合和发布资格是 iWUT 的产品决定。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-014`（use-cases/UC-AUTH-014-authorize-application.md）：脚本精确内容授权增量（2026-11-18，ACCEPTED）/已确认的产品方向与内容身份、脚本精确内容授权增量（2026-11-18，ACCEPTED）/Grant 与历史内容绑定、脚本精确内容授权增量（2026-11-18，ACCEPTED）/可信运行目标与增量确认、脚本精确内容授权增量（2026-11-18，ACCEPTED）/Code、access token 与 refresh ceiling、脚本精确内容授权增量（2026-11-18，ACCEPTED）/专用执行证明与实际内容核验、脚本精确内容授权增量（2026-11-18，ACCEPTED）/增量验收与交付依赖
- `UC-AUTH-025`（use-cases/UC-AUTH-025-close-own-account.md）：目标与范围、认证与资格、API 与确认过程、主流程、首版运行与协议固定值、错误、限额与验收、实现依赖与联动、变更记录
- `UC-AUTH-015`（use-cases/UC-AUTH-015-exchange-authorization-code.md）：目标与范围、输入与输出、主流程、验收场景、依赖与实现边界、脚本精确内容消费增量（2026-11-18，ACCEPTED）、变更记录
- `UC-AUTH-001`（use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md）：目标与范围、调用者与输入、输出、主流程、异常流程、API 契约、测试与验收、非目标、单项 Scope 读取增量（2026-11-18，ACCEPTED）、变更记录
- `UC-AUTH-036`（use-cases/UC-AUTH-036-release-scope-enablement-changes.md）：目标与范围、参与者与依赖、输入与输出、API 契约、主流程、错误语义与运行约束、验收与交付边界、验证记录、单项存储与来源同步增量（2026-11-18，ACCEPTED）、变更记录

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-014-authorize-application.md` | 162 | `f92bb3e61079` |
| `use-cases/UC-AUTH-025-close-own-account.md` | 167 | `f85a12915bf5` |
| `use-cases/UC-AUTH-015-exchange-authorization-code.md` | 88 | `302e79dfef96` |
| `use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md` | 166 | `968399601864` |
| `use-cases/UC-AUTH-036-release-scope-enablement-changes.md` | 260 | `b464ced7e9ac` |
| `platform/contracts/app-oauth-client-v1.md` | 98 | `38d735de91e1` |
| `platform/contracts/auth-scope-catalog-v1.md` | 95 | `d7e2b937c86e` |
| `platform/contracts/oauth-delegation-v1.md` | 97 | `1f431b468864` |
| `platform/contracts/oauth-oidc-v1.md` | 148 | `9fec6b0f0311` |
