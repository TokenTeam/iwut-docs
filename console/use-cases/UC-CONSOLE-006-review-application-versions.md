# UC-CONSOLE-006：审核 Application Version

状态：`ACCEPTED`

2026-11-11 用户明确系统尚未上线：直接以最新已接受的审核策略初始化，不迁移或兼容上线前旧策略及旧实验数据，也不为当前交付另造 A→B 政策发布。下文提交绑定是新模型的正常规则，不要求保留已废弃的内置策略。此前要求正式新政策切换才能完成本 UC 的验收安排由本次修订替代。

2026-11-04 按用户已接受的[提交绑定设计](../../app-center/design-notes/2026-11-03-submission-bound-review-policy-proposal.md)修订：每次提交绑定不可变审核策略，后续策略发布不影响已提交记录；全体消费者统一新契约，不做上线前旧数据或旧接口兼容。本段及下文修订规则替代旧“决定采用最新 ACTIVE / 策略退休触发重审”的要求。

2026-10-16按用户持续授权自行接受完整用例，按[首阶段实现记录](../implements/2026-10-16-admin-review-queries.md)先实施真实队列/详情与权限恢复。决定及其全部验收仍属于本UC，依赖未齐不得标记完整交付。

## 用户目标、权限与边界

具有精确 `app.version.review` 权限且无利益冲突的 Reviewer，在 Admin Console 查看真实待审队列及不可变详情，按该次提交绑定的正式策略确认检查后批准或拒绝一个 attempt，并在权限或并发变化时安全恢复。

后端权威为 [UC-APP-030](../../app-center/use-cases/UC-APP-030-query-application-version-reviews.md) BR-REV-029–034、[UC-APP-005](../../app-center/use-cases/UC-APP-005-decide-application-version-review.md) BR-REV-010–020；真实身份/当前能力投影引用 [UC-AUTH-010](../../auth-center/use-cases/UC-AUTH-010-issue-user-identity-from-session.md)。前端不重定义授权、状态迁移、策略、Scope 或 URL 校验。

不包含权限授予/撤销 UI、审核分配/锁单、SLA、通知、申诉、批准撤销、版本编辑、发布槽位或自动上线。测试可由受控 Auth 管理路径准备 grant/revoke，不因此创建 Console 治理页面。

## 队列与详情

1. Admin Console 提供独立“版本审核”入口；不能把登录成功、平台管理员或另一项审核权限解释为已获权。首次请求由真实后端检查，无权限进入稳定拒绝态而非伪造空队列。
2. `ListPendingApplicationVersionReviews`：`POST /app-center/v1/reviews/application-versions:search`。默认全部待审，可按已知 applicationId 精确筛选，使用后端 pageSize/keyset 顺序。显示允许披露的应用/版本、attempt、提交时间及 decisionEligibility；冲突项保留并显示原因。
3. 点击记录或深链接，用 `GetApplicationVersionReview`：`GET /app-center/v1/applications/{application_id}/versions/{version_id}/reviews/{review_id}`。路径三 ID 绑定同一 Review，不补查管理员管理页。
4. 审核主体只能来自 `review.snapshot`，显示版本标签、launchUrl、兼容范围、capabilities、required/optional scopes 与 OAuth 回调。另行标注提交时 ScopeCatalog/preflight 版本、sourceVersionRevision、attempt、提交事实、当前 Application/Version 上下文、reviewPolicy 与 eligibility 的 asOf。
5. 终态详情可读并显示实际 decision、理由、时间与批准验证事实，隐藏决定表单；Version 恢复后原 Review 仍按原终态显示，不把当前 Version 状态覆盖旧决定。

## 决定流程

- 只有当前详情为 PENDING、eligibility 允许且策略检查定义可解释时，才提供 APPROVE/REJECT。未读详情不能从队列直接批准；不预勾选检查项。
- APPROVE 显示提交时绑定的策略版本和每一必需检查的正式定义，由 Reviewer 逐项主动确认，reason 可选。REJECT 要求符合后端规则的纯文本理由，发送空 confirmedCheckIds；切换结果清空此前确认，reason 可在本次页面内保留但不持久化。
- 提交前显示目标 attempt、决定方向、策略版本及理由供确认。对 launchUrl/回调/资料链接不自动嵌入执行；若 Reviewer 主动打开外部页面，使用隔离的新上下文，不附带 Console Cookie、Session 或受保护标头，不把“打开成功”当检查完成。
- `DecideApplicationVersionReview`：`POST /app-center/v1/applications/{application_id}/versions/{version_id}/reviews/{review_id}/decision`。正文只使用现有 command 字段：outcome、读取的 expectedPolicyVersion、主动确认的 confirmedCheckIds 和可选 reason。不添加不存在的 expectedVersionRevision、客户端 reviewerId 或决定时间。
- 提交期间禁用重复操作，不阻止用户离开；迟到响应只更新原目标。成功以响应中的实际 outcome 为准；APPROVE 请求也可能按既有后端资格检查得到系统 REJECTED，必须如实显示，不能乐观显示批准。Version APPROVED 明确不等于已发布。

## 前端业务规则

<a id="br-crv-001"></a>
### BR-CRV-001：精确权限、利益冲突与在线重查

前端入口可帮助导航，不授予权限。每个队列、详情、决定请求都走 Admin Session→Gateway→真实 Auth→App 链路；不持有或重放旧 USER JWS。仅 `app.version.review` 授权版本审核；CURRENT_ADMIN、VERSION_CREATOR、REVIEW_SUBMITTER 提示必须显示，最终仍由后端决定。收到权限撤销/不足后清除该功能的私有审核内容并禁用提交，保留 Admin Session；重新获得权限后从正式查询重新进入，不从缓存恢复决定资格。

<a id="br-crv-002"></a>
### BR-CRV-002：snapshot、提交绑定策略与确认绑定

当前可变 Version、提交时 snapshot、提交检查版本和本次提交绑定的策略分别标记。确认集合绑定本次 Review、reviewPolicy 的完整定义及决定前置事实。刷新返回相同绑定时保留确认；后续发布新政策不触发切换、清确认或强制重提。完整定义或决定前置事实发生变化时清空确认；缺定义、顺序/集合不一致或非法响应失败关闭。版本、ID 和文案全部来自本次详情，不维护前端版本白名单或按 ID 推测政策含义；已退休的绑定策略仍可决定。

<a id="br-crv-003"></a>
### BR-CRV-003：并发变化与结果未知恢复

请求策略与绑定不符、已决定、状态冲突、Scope 失效、preflight 或其他依赖错误按稳定 reason 表达；不自动选择新策略、不补确认、不替换 outcome、不重放决定。单纯策略发布或退休不是该待审记录的冲突。已决定/冲突后重读同一详情，呈现实际终态或当前 PENDING，再由用户明确重新评审。

写请求超时、断网或无法确认响应时进入 RESULT_UNCERTAIN，保存本次页面内的原目标，不宣布成功/失败。先重新读取同一 Review：终态只报告已观察到的结果，不能断言由自己完成；仍 PENDING 也不能证明原请求未在途，不自动重发或改发相反决定。明确提示一次性决定由后端串行化，用户重读并重新确认后可发起新的明确提交，继续处理 already-decided/冲突。恢复读取失败或权限撤销时保持“无法确认”，提供退出/稍后刷新；不改用数据库、管理员查询或旧缓存推断。

<a id="br-crv-004"></a>
### BR-CRV-004：审核敏感状态与可访问性

队列分页遵循 BR-CMG-003；私有 no-store、Session 失效、内存隔离、迟到响应和可访问性遵循 BR-CMG-002/004。snapshot、reason、确认集合、submittedBy/decidedBy、策略与原始错误正文不进入 URL/遥测/持久存储。reason 作为纯文本渲染，不解释 HTML/Markdown。页面能通过键盘读取检查、选择结果、提交与恢复，错误与结果未知有焦点和明确状态文本。5xx 不清 Cookie，SESSION_INVALID 只清当前 Admin Cookie。

## 依赖事实、缺口与实现选项

2026-11-04：App `a95bd13` / API `2dc002e` 已实现提交绑定，App 完整 backend 门禁 24/24 通过；详情只返回 `reviewPolicy`，Version 绑定不符 reason 为 `APPLICATION_REVIEW_POLICY_MISMATCH`。Console 必须重新生成固定 API 并严格消费完整定义；缺绑定政策投影/缺定义不接受旧协议只读兜底。既有 Gateway 路由与精确权限不变，其 descriptor 和错误透传仍需核对。

此前固定策略、Scope 变化、私有隔离和普通审核决定的发布镜像证据继续保留在历史实施记录，但不能证明当前新契约已部署。当前联合验收使用直接初始化的新策略及新建审核记录；不要求先安装旧策略再升级，不为测试增加审核义务。未来实际政策变更另按获批范围验证，不作为首版交付的前置条件。

## 验收与完成标准

同日实现补充：[正式Scope变化链](../implements/2026-10-26-scope-review-change.md)已以固定API6fea和发布镜像验证，专项30/30、默认全量118/118通过。真实email停用后原批准422、PENDING无部分写、明确重读清确认、不自动重放；停用期间独立REJECT、前向恢复后新目录revision见证及重新确认APPROVE均完成。此有界项不再列为缺准备；上段Gateway/Scope待接线描述属于本次增量前状态。历史证据不自动证明后续所有代码已验收；2026-11-11 起不再列“等待正式 A→B 发布”为首版缺口。

1. 真实 grant 后访问、revoke 后新请求拒绝，两类 Reviewer 交叉、无权限管理员和 Developer 均按精确授权；冲突三种原因可读不可决定，最终写仍拒绝。
2. 真实 PENDING 队列/详情、终态深链接、snapshot 与当前 Version 分离；过滤、keyset、空队列与损坏失败关闭有覆盖。
3. 正式策略逐项确认、完整服务端定义、绑定不符、缺/重复 checks、REJECT 理由与空 checks、非预期系统拒绝、批准不自动发布均通过。
4. 两个 Reviewer 并发、依赖故障、响应丢失/断网及 PENDING/终态重读经真实后端验证。在直接初始化的新策略下创建、提交、批准/拒绝及拒绝后重新提交，读取的完整定义、绑定、确认集合与最终决定一致；保留原 attempt 历史。Scope 失效仍使用 Auth 正式入口，重读后人工确认、不自动重放。当前验收不包含上线前旧策略迁移或正式 A→B 发布，不以该范围调整宣称尚未执行的实链已通过。
5. 私有缓存、Header/Cookie 清理、权限撤销、SESSION_INVALID、5xx 保会话及键盘/焦点通过浏览器联合验收。定义来源、固定版本、真实服务证据齐全才可标记完整实现；接受首阶段不代表完整决定流程已实现。

## 2026-11-10 脚本引用消费增量

状态：`ACCEPTED`，用户授权 Console 脚本管理范围自行设计、接受和实现。新增行为统一由 [UC022](UC-CONSOLE-022-application-script-dependencies.md) 定义：应用草稿显式保存固定引用，详情忠实显示后端依赖状态，应用 Reviewer 按该次审核专属入口惰性读取固定脚本；依赖阻塞批准不一并禁止原规则允许的人工拒绝。不改写既有版本/审核历史或新增前端伪检查项。实现证据另记，不因本增量接受宣布全部原 UC 完成。


## 动态脚本 Scope 页面增量

状态：`ACCEPTED`，2026-11-18。审核员在同一快照核对冻结的类型化 Scope 声明及派生的精确脚本版本和正文证据，沿既有决定流程处理。同步状态和相关门禁见 [UC022 的动态脚本 Scope 增量](UC-CONSOLE-022-application-script-dependencies.md#动态脚本-scope-与精确正文同意增量)。既有接口与实链记录对应此前范围。

## 待审队列表格与查找

状态 `PROPOSED`（2026-11-30）。用户已确认三类审核各在同一页面提供「待审核／已审核」。[资料审核 UC007](UC-CONSOLE-007-review-application-profiles.md#待审队列表格与查找)已接受首版并已在本地预览验证。版本审核 `/reviews/versions` 与[脚本审核](UC-CONSOLE-020-review-script-versions.md#待审队列表格与查找)的改版仍待后续确认与交付。

### 共用的队列交互

- 具备同类审核资格时默认打开「待审核」，供审核员浏览当前待办。每行一条审核记录。App 对当前查询范围先筛选再分页，按稳定服务端顺序返回。各页显示本页条数和前后翻页，具备权威总数契约时再展示完整工作量。按 [App 队列与历史草案](../../app-center/design-notes/2026-11-30-review-queues-and-history-proposal.md#排序索引与分页)，首版沿现有顺序，版本和资料最早在前、脚本最新在前。脚本是否统一为最早优先待确认。
- 每个视图使用一个 HeroUI 搜索框和清除操作，名称在上、标识在下。Enter 或按钮显式提交。空白提交和清除回**当前视图和范围**的默认列表首页，例如清空「我处理的」仍读取本人已审核首页。无条件空态、条件无命中、可续查的空页、读取失败和无资格分别提示。待审核查询不领取或锁定任务，审核决定集中在详情。
- 提交、翻页和刷新时保留同一会话、同一列表范围内的上批行，暂停旧行操作，标明正在更新，整页成功后一起替换行和分页。首屏保留表格最小高度。切换待审、本人历史或全部历史时仅使用目标范围的状态，读取失败提供重试。迟到响应按会话、范围和请求代次隔离。撤权清理失去权限的行、条件、分页、详情和确认，会话换代清理全部私有状态。
- ID 命中高亮完整 ID，名称命中高亮实际片段。旧行保留其原查找条件的高亮。匹配依据遵循 App 的比较规则，使用返回的名称或 ID 字面渲染，并提供仅辅助技术可读的匹配说明。关键词、游标和列表数据留在当前会话内存，Query key 使用不透明标识。保留已有详情深链接和 Application ID 链接，页面 URL 可携带固定视图值。新关键词、审核原文、理由和原始错误留在私有读取边界。
- 每行提供「查看详情」，链接支持键盘、浏览器返回和直接打开。分别保留待审、本人历史及全部历史的已提交条件、分页、滚动和原行焦点。返回时重新验证当页。已确认的决定使受影响的待审及获准历史缓存失效，返回时仍回原列表范围。原行出队时焦点移到标题或附近有效行，失效游标提示后从同一条件的首页重读。

### 已审核的范围与详情

| 能力组合 | 默认视图与请求 |
| --- | --- |
| 只有当前同类 Reviewer 权限 | 默认「待审核」。切到「已审核」时可读「我处理的」。全量入口不可用，且不发送全量列表或详情请求。 |
| 同时有同类 Reviewer 权限和历史读取权限 | 默认「待审核」。进入「已审核」默认「我处理的」，可以切换「全部审核历史」。 |
| 只有该类型的全量历史读取权限 | 直接进入「已审核 → 全部审核历史」。仅发获准的历史查询。 |

按 [App 历史查询草案](../../app-center/design-notes/2026-11-30-review-queues-and-history-proposal.md#权限列表与详情)，「我处理的」使用 `MINE`，由 App 用可信当前 Auth ID 限定实际决定人为本人。「全部审核历史」使用 `ALL`，包括正式保存的系统拒绝。决定人有权威系统身份依据时标为「系统」，脚本拒绝引发的应用版本自动拒绝按实际版本决定记载。仍待审、只被级联跳过或尚未写入决定的记录留在其已有业务状态。

历史列表展示对象身份、受审版本或修订、决定结果、决定人、决定时间和「查看详情」，默认最近决定在前，按决定时间和审核 ID 稳定分页。首版决定人推荐「我」、服务端确认的审核人 Auth ID 或「系统」。其他标识和按决定人查找需先确认披露范围。详情是只读视图，显示这次的原快照、实际结果与理由、决定事实和当次绑定的完整政策。资料的当前公开对比、脚本拒绝的级联进度按各自 UC 独立标明当前观测。

已有审核详情沿用原角色门禁。历史详情使用单独的只读接口，按类型、`MINE`／`ALL` 和完整目标归属校验。三类现有审权仍分别为 `app.version.review`、`app.profile.review`、`app.script.review`。资料历史使用已接受的 `app.profile.review.history.read`。版本和脚本历史的候选权限分别为 `app.version.review.history.read`、`app.script.review.history.read`，仍待确认。进入已审核视图只提供只读操作，直接打开历史链接也按最新授权决定可见性。前端在确认相应全量能力前不调全量历史接口，撤权后清空该范围缓存及在途请求。

### 版本审核的列

| 应用 | 版本与送审 | 提交时间 | 审核资格 | 操作 |
| --- | --- | --- | --- | --- |
| `campus-notice`<br>`01995000-0000-7000-8000-000000000021` | `2.8.0` · 第 2 次送审 | 11-29 09:42 | 有利益冲突 · 我是提交人 | 查看详情 |

应用名称沿用队列的技术名称，版本标签来自送审快照。列表把 App 当次返回的「当前应用管理员、版本创建者、审核提交人」译为审核员能理解的提示，多个原因均可读。无冲突展示「无利益冲突」。冲突行仍可打开详情，详细资格和决定以正式读取和提交校验为准。Review ID、Version ID 和提交人标识放在详情供定位。队列已限定待审，可省去重复状态标签。

### 查找方式与服务依赖

| 用途 | 建议与例子 | 现有能力 |
| --- | --- | --- |
| 找一个应用的待审版本 | 主搜索框支持完整 Application ID 或应用名称片段。看到工单里的 Application ID 时粘贴查同一应用；只记得 `campus` 时可找 `campus-notice`，再按版本和送审次数选记录。建议完整 UUID 按应用 ID，其他输入按名称字面片段。 | 完整 Application ID 精确筛选已有。名称片段需要 [App UC030](../../app-center/use-cases/UC-APP-030-query-application-version-reviews.md) 新增审核队列查询条件、归一与索引，沿同一权限边界和服务端游标。资料审核和应用平台目录各走自身权限。 |
| 找具体审核记录 | 首期使用现有审核详情链接，例如工单转发的这次送审。若只提供 Review ID 或 Version ID 的场景常见，考虑新增显式「精确定位」，区分审核和版本。 | 深链接和三元组详情已有。仅凭 Review ID 或 Version ID 定位，无列表筛选或单 ID 详情 API，需要 App；按版本找待审时仍以实际审核记录返回。 |
| 从队列挑下一件 | 默认按提交顺序看，如先处理最早的待审。可讨论下一步提供「仅看我可决定」，用于积压时跳过自己的提交。 | 版本队列已按提交时间和 Review ID 升序，有每行 eligibility。跨页「仅看我可决定」需要 App 先过滤再选页及明确资格时点。 |

首期建议待审和获准的历史共用完整 Application ID、应用技术名称片段及详情深链接。已审核可优先加「批准／拒绝」结果筛选，Review ID／Version ID／资料修订 ID 精确定位、决定时间区间、审核人过滤以及待审的「仅看我可决定」等条件待确认。批量批准和正文检索另行确认。

现有 App UC030、UC031、UC045 提供待审分页和按完整父子标识读取详情，资料审核已交付「我处理的」和「全部审核历史」，版本及脚本的历史列表仍待交付。新增列表、历史详情与披露边界参见 [App 草案](../../app-center/design-notes/2026-11-30-review-queues-and-history-proposal.md)。按 [Auth UC041](../../auth-center/use-cases/UC-AUTH-041-manage-review-history-access.md)及[本人发现契约](../../auth-center/query-contracts/review-history-access.md#auth-管理和本人发现)，资料审核用一次本人读取发现资料审权和资料历史读权。版本和脚本待各自契约确认后，再将其读写能力接入对应入口和历史范围。每次列表、续页和详情由 App 复核。App、Proto 与 Gateway 需对齐列表、详情、能力、路由及错误契约，各视图的游标独立绑定。Console 使用生成客户端接入。

验收覆盖完整 ID、名称片段、空白回当前默认范围、分页抗闪烁和回原位置。覆盖带多条冲突原因的待审仍可查看，正式决定后退出待审并在有权的历史范围读回。覆盖独立写权限、仅审计直接进入、无全量权限时零全量请求、撤权及迟到响应清理、终态原政策与原理由。
