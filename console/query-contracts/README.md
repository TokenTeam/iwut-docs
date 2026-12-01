# Console 查询契约

本目录记录页面读取后端事实所需的应用层语义和依赖状态，不保存 mock response 作为权威数据模型。

若 Auth Center 或 App Center 已拥有对应 query contract，Console 只引用它并补充页面消费方式；不得复制后形成第二份状态定义。后端尚无查询时，可以在此记录结构化需求，但最终业务读模型仍由拥有数据的 bounded context 接受并实现。

- [动态脚本 Scope 与同步查询需求](script-scope-sync-and-consent.md)，`ACCEPTED`。UC019–022 与 UC015 的单项同步读回、精确正文同意及 Auth/宿主/Gateway 依赖。

- [Version 审核决定接入准备](version-review-decision-readiness.md)：UC-CONSOLE-006 的现有 wire、正式检查定义来源与 Gateway ADMIN 决定路由缺口及解除证据。
- [登录 flow fencing 缺口](login-flow-fencing.md)：UC001 页面取消与 BFF Cookie 并发的能力边界、ADR-CONSOLE-005 已接受的持久方案及尚未完成的接线/联合验收。
- [Console Session v2 接线契约](console-session-v2.md)：ADR005 的公共票据、精确 BFF 命令、参数/执行 claim、恢复子操作和按 generation 的私有响应协调。
