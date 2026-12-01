# 动态脚本 Scope 的 Console 设计

状态：`ACCEPTED`，2026-11-18 用户确认本页及相关 UC 的脚本 Scope 增量。Console 按[平台契约](../../platform/contracts/script-scope-content-authorization-v1.md)与统一 API `67a84a29141e59bd575b79c867d2c1bd1bd4756c` 接入。

## 已确认的产品方向

应用版本使用一份类型化 Scope 声明作为唯一可写来源。普通项包含 Scope name，脚本项包含稳定的 `script.<脚本资源UUID>` 及类型化的资源和精确版本引用。两类条目均可声明为必需或可选。App 核验绑定并读取权威正文格式和摘要，再从同一声明派生脚本引用、审核快照及反向依赖。Console 沿现有创建、改稿和送审流程编辑这份声明，审核员沿现有决定流程核对冻结事实。具体 DTO 由统一 API 定稿。[UC022](../use-cases/UC-CONSOLE-022-application-script-dependencies.md)

App 的持久待办异步同步单项权限定义到 Auth，以 operationId 与 sourceRevision 识别源操作。Auth 消费 App 从已批准版本声明解析出的运行事实，按正文授权。应用声明、目录定义与用户同意分别由各自服务管理。[平台契约](../../platform/contracts/script-scope-content-authorization-v1.md)

用户对脚本的精确正文作出同意。应用采用新正文时取得增量同意。版本标签、名称和说明变化而正文相同，可以复用仍有效的正文同意。Auth 负责同意有效性、实际授权及凭据边界，旧 token 的权限保持其已签发范围。资源名、版本标签和全局目录修订都不足以判断用户是否已同意。

- 脚本 Scope 支持必需和可选，沿用普通 Scope 的用户选择。可选脚本未获同意时应用授权可以继续。应用和可信执行端仅使用实际获得授权的正文，并处理相应功能不可用。两类声明均保留精确版本、正文和脚本审核要求。[应用版本与审核 UC022](../use-cases/UC-CONSOLE-022-application-script-dependencies.md)
- 保留普通登录用户按本人身份独立获取符合发布和分发门禁的脚本。该入口不产生用户对第三方应用使用脚本的同意。应用运行另行核对应用与正文授权。作者本人及审核员按各自职责获取管理视图。[分发 UC021](../use-cases/UC-CONSOLE-021-script-publication-and-distribution.md) · [现行独立分发规则](../../app-center/use-cases/UC-APP-047-resolve-application-script-content.md#br-scr-022)

业务依据为 App [UC041–045 的入口](../../app-center/use-cases/UC-APP-041-manage-script-resource.md)、[UC048](../../app-center/use-cases/UC-APP-048-manage-application-script-dependencies.md)、[UC049](../../app-center/use-cases/UC-APP-049-cascade-script-rejection.md)，Auth [UC001](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md)、[UC014](../../auth-center/use-cases/UC-AUTH-014-authorize-application.md)、[UC036](../../auth-center/use-cases/UC-AUTH-036-release-scope-enablement-changes.md) 和 [UC038](../../auth-center/use-cases/UC-AUTH-038-manage-script-maintainer-permission.md)。接口和 Scope 生效条件以服务端权威正文及统一 API 为准。

## 最小页面增量

| 现有页面 | 本次增加的用户任务 | UC |
| --- | --- | --- |
| Developer 脚本资源及版本 | 查看该资源对应的权限定义和同步进展；理解正文变化的授权影响 | UC019 |
| Admin 脚本审核 | 核对精确正文、绑定及当前同步事实，按后端门禁决定 | UC020 |
| Admin 发布与分发 | 区分脚本批准、发布、分发门禁及 Auth 同步；读回恢复进度 | UC021 |
| Developer 应用版本 | 在同一权限分区编辑普通 Scope 和精确脚本 Scope，查看正式正文证据 | UC022，覆盖 UC003/008 的相应分区 |
| Admin 应用审核 | 查看冻结的脚本 Scope 与正文绑定，处理后端明确的批准阻碍 | UC022，覆盖 UC006 |
| Admin 运维上下文 | 查看授权范围内的同步状态并刷新 | UC015 |

在既有权限分区增加脚本选择器，普通 Scope 和脚本 Scope 共用同一份草稿声明与保存流程。作者编辑脚本资料，App 同步权威权限定义。同步进度放在对应资源上下文。手动刷新读取 App 的最新状态，后端负责自动重试。

## 最终用户同意页面的依赖

最终用户在 Auth 控制的授权页面或官方宿主中查看请求并同意。Console 展示应用声明、审核事实和同步进度。调用者和凭据的实际授权仍由 Auth 判定。

Auth 门户依据 UC014。官方宿主依据 [UC035](../../auth-center/use-cases/UC-AUTH-035-authorize-application-in-host.md)，该协议目前为 `DRAFT`。精确正文证据的展示、交互冻结及过期处理、增量同意结果和宿主交付，需 Auth 与宿主 owner 明确。Console 的资源同步状态可以单独验收，用户授权与实际脚本访问闭环依赖这部分交付。

Gateway 的 Session/Console 增量可沿现有能力接入。静态 Scope 路由不能单独表达精确正文授权，OAuth Gateway 用例 UC-GW-002 仍为 `PROPOSED`。可信内容绑定、专用委托与执行核验，以及现有 Session 内容接口的用途边界，记录在[查询依赖](../query-contracts/script-scope-sync-and-consent.md#gateway-与内容获取的协议依赖)。功能开关与实施顺序待整组设计审核后确定。

## 验收与技术依赖

各 UC 追加的功能验收共用 [查询需求](../query-contracts/script-scope-sync-and-consent.md)。至少覆盖同正文新标签复用有效同意、新正文增量同意、旧 token 保持原权限、同步延迟/失败/恢复及乱序回执、逐项并发和跨账号隔离。

另验收拒绝可选脚本后应用仍能取得其余授权、审核仍核对所有声明，以及普通登录用户独立获取后第三方应用仍需取得正文授权。最终用户同意与运行执行由 Auth、App 和宿主按各自契约验收。
