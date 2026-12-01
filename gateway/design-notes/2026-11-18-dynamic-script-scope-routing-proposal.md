# 动态脚本 Scope 与 Gateway 路由边界审查

状态：`ACCEPTED`，2026-11-18 用户确认本轮脚本 Scope 路由增量。设计输入为 Scope 单项 revision、按名称批读和 App 持久待办同步。用户确认正文变化时重新授权，相同正文可复用有效同意。脚本支持 required/optional，普通登录用户可独立获取已发布脚本。

## 路由分类

| 能力 | Gateway 边界 | 设计归属 |
| --- | --- | --- |
| App 经服务身份提交脚本 Scope 完整来源状态，带 operationId/sourceRevision | `INTERNAL_ONLY`，公共 API、Console 与 BFF→Gateway 私有入口均不登记 | Auth Scope UC、App 来源待办 UC、平台 Scope/服务身份契约 |
| App/Auth 内部按名称批读 Scope 及内容事实 | `INTERNAL_ONLY`，服务身份直接调用 | Auth UC001、本轮平台 Scope 契约 |
| Admin 管理 Scope 的单项 revision、按名称分页或有限查询 | 若由 Auth 定义为终端方法，沿 UC-GW-001 的 Auth USER 与 UC-GW-007 的逐条 Admin surface 接入 | Auth UC036、Console UC015，精确方法及 Proto 待交接 |
| Developer 本人脚本创作和查询 | 既有 App USER Session 与 Developer surface；同策略的新接口扩路由即可 | App UC041–045、Console UC019、UC-GW-001/007 |
| 独立审核、发布、暂停/恢复和应用依赖管理 | 按既有精确 surface 和 App USER Session 接入；同步状态投影由对应读模型返回 | App UC044–049、Console UC020–022、UC-GW-001/007 |
| 官方客户端的脚本列表、独立正文、应用 manifest 与精确正文 | 现有四条普通 API 路由采用 REQUIRED Session → App USER，Console surface 为空；独立获取保留，应用上下文的正文授权按 UC053 本轮修订交接 | App UC047/053、UC-GW-001 |
| 第三方 OAuth 资源请求及脚本内容委托 | 修订仍为 PROPOSED 的 UC-GW-002，依赖 Auth/App 内容绑定及资源验证器 | UC-GW-002 / BR-GWR-031/032 |
| 官方宿主内 consent、执行器与 native bridge | HOST 授权 API/凭据和宿主协议定稿后审查精确路由；运行器属于客户端工作包 | Auth UC035 草案、Console/宿主 owner |

新 API 只有在 Auth/App 确认其终端性质、提供精确 HTTP/RPC 及共同 API revision 后才进入路由目录。内部批读与管理端查询即使读取相同事实，也分别按其调用者边界登记。无需为本轮每条 API 分配独立 Gateway UC，UC-GW-008 继续保留。

## 正文授权与当前分发

[UC-GW-002 / BR-GWR-007](../use-cases/UC-GW-002-authenticate-oauth-and-forward.md#br-gwr-007)规定通用委托传输边界。脚本正文的专用委托与验证见[脚本 Scope 平台契约](../../platform/contracts/script-scope-content-authorization-v1.md#专用委托与实际正文核验)。用户同意与历史内容集合的权威语义由 Auth UC014–016/019、App UC019/047 及平台契约拥有。

当前 [UC047](../../app-center/use-cases/UC-APP-047-resolve-application-script-content.md) 的分发接口已经按资源/版本/digest 校验精确内容。用户确认保留普通登录用户独立获取，`app.get-published-script-content` 继续沿 Session → App USER、当前发布和可分发 gate 接入。独立获取以用户本人身份检查，不要求第三方应用的脚本同意，也不产生该同意。作者/审核员管理读取继续按各自职责校验。

应用正文若沿 Session → App USER，且由 App 以内部服务身份向 Auth 验证内容授权，Gateway 继续按 UC-GW-001 扩充 DTO/路由及测试。精确用户/应用/内容、凭据上限及其证明方式由 Auth/App 契约定义，普通 Session 本身不证明用户已经同意该正文。新增动态 Scope 不会自动把这些接口变为 Bearer 入口。若新接口改由 Gateway 接收 OAuth Bearer，则先闭合 UC-GW-002、资源授权 UC、目标映射、委托验证器及精确 API。

脚本 Scope 支持 required/optional。未同意 optional 脚本不使整个应用授权失败，应用及可信执行端仅能使用实际授权的内容并处理相应功能不可用。required/optional 由受信应用声明及 Auth 当前有效授权确定，Gateway 不自行丢弃响应中的依赖、改选脚本或补充授权。两类脚本仍须遵守已受审声明的精确版本、脚本审核与 App gate，独立获取的正文不能用作应用授权证明。具体运行投影见 [UC053 / BR-SCR-030](../../app-center/use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-030)及其 Auth/客户端依赖。

脚本下载和实际执行的关系由客户端/宿主用例定义。现有 Gateway/App 未提供 Runner、执行凭据或离线授权协议。受信执行端如何确认拿到的字节、授权正文与实际执行内容一致，须与 HOST/资源执行方闭合，不能凭路由接入或脚本已发布宣称运行授权已交付。

## 跨模块需冻结的技术契约

1. **Auth/App 内容绑定。** 明确稳定资源名与正文指纹的编码、同正文比较、历史内容集合及当前可用性。Scope 单项 revision、来源 sourceRevision、正文指纹、grant/token 边界各有用途，目录 revision 不替代内容同意。标签、名称或说明变化与正文变化按 Auth/App 权威规则处理。
2. **同步与许可确认。** Auth 的原子幂等/乱序结果、来源字段与管理员停用字段、缺失或同步待确认时的授权结果由共同契约定义。Gateway 不持有待办或目录缓存。既有短期委托传播窗口不包含未界定的异步同步延迟。
3. **OAuth 与资源验证。** grant/code/token/refresh 及委托 JWS 的内容绑定须由 Auth owner 和平台 owner 一起冻结，包含有界大小与错误映射。若静态 requiredScopes 已足够表达方法能力，可沿现行策略；按目标脚本选择 scope 的新增需要单独冻结有限映射。ForwardAuth 不读业务 body，自报 digest 不产生授权事实，最终目标由资源服务对照已签名边界。
4. **Console 与宿主。** Console 显示同步状态、重新授权提示和失效原因，逐方法声明 Developer/Admin surface。宿主 consent 的会话载体、code 交付和实际执行校验仍按 UC035 处理，Cookie→Session 不产生第三方 Bearer 或脚本执行许可。

相关权威输入为 [Scope Catalog 契约](../../platform/contracts/auth-scope-catalog-v1.md)、[委托契约](../../platform/contracts/oauth-delegation-v1.md)、[OAuth route policy](../../platform/contracts/oauth-route-policy-v1.md)、[OAuth/OIDC](../../platform/contracts/oauth-oidc-v1.md)、[UC035](../../auth-center/use-cases/UC-AUTH-035-authorize-application-in-host.md) 与 [UC047 查询契约](../../app-center/query-contracts/script-distribution.md)。这些文件中的本轮修订由各 owner 维护。

## 本轮待确认与验收

正文变化重新授权、相同正文换标签复用有效同意、支持 required/optional 及保留普通用户独立获取四项方向已经确认，Gateway 范围没有额外必需的用户业务决策。各阶段同步就绪方案由 App UC053 与 Auth UC036 提供本轮待审细节，Gateway 记录暴露和错误传输后果。精确 RPC/DTO 命名及签名编码由 owner 在已确认方向内协调。HOST 真实交付仍依 UC035，不影响本轮完成这些草案，启用时按其验收要求交接。

本轮只读检查基线为 Gateway `3cbe512efff79feb48a3a15e5923876df9a514fe` / API `7192df37af4994b7cf198d64953190d92bea8f8e`。目录中脚本作者、审核、发布、依赖和四个内容方法沿 Session 策略，OAuth 委托未启用。新增同步/批读精确方法尚待共同 API，本文不登记虚构路径，也不计入已交付方法数量。

设计接受后，普通 Session 批次验证精确路由、三协议及 Console 跨 surface，内部同步/批读验证全部终端入口关闭。OAuth 批次依 UC-GW-002 增补正文 A/B、多历史内容、标签变更、旧 token/refresh 不扩权、同步乱序和不可用、错误内容及伪造 header、三协议失败不抵达资源服务的联合用例。
