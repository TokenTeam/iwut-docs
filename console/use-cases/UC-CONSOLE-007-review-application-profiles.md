# UC-CONSOLE-007：审核 Application 公开资料

状态：`ACCEPTED`

2026-11-30 用户接受[资料审核工作台首版](#待审队列表格与查找)，授权在依赖就绪后先交付资料审核本地预览。

2026-12-01 [资料审核详情页线框](../design-notes/2026-12-01-profile-review-detail.md)为 `DRAFT`，待评审，尚未实现。现有详情和审核规则继续有效。

2026-11-11 用户明确系统尚未上线：直接采用最新已接受的资料审核策略，不保留上线前旧策略定义或设计旧数据迁移。当前验收聚焦新策略下的完整审核链，不再要求先发布另一套政策；本段同步 UC006 的首版范围修订，不改变提交绑定与公开指针并发规则。

2026-11-04 按已接受的[提交绑定设计](../../app-center/design-notes/2026-11-03-submission-bound-review-policy-proposal.md)同步：资料提交时绑定独立完整策略，审核按该绑定执行；统一新接口，不兼容上线前旧数据。详情使用 reviewPolicy 及完整定义，策略退休不要求待审重提。

2026-10-16按用户持续授权自行接受完整用例，按[首阶段实现记录](../implements/2026-10-16-admin-review-queries.md)先实施真实队列/详情与权限恢复。批准/拒绝及其全部验收保留；公开指针与决定surface后来已按[决定接入工作包](../implements/2026-10-16-admin-review-decisions.md)补齐并验证，不再作为当前接入阻塞，也不以局部通过替代完整验收。

## 用户目标、权限与范围

具有精确 `app.profile.review` 权限且无利益冲突的 Reviewer 在 Admin Console 查阅资料待审队列与不可变 snapshot，依据该次提交绑定的正式策略批准或拒绝一次资料审核，并正确处理批准后自动公开的前置冲突。

后端权威为 [UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md) BR-PRF-041–046 与 [UC-APP-016](../../app-center/use-cases/UC-APP-016-decide-application-profile-revision-review.md) BR-PRF-023–031；Auth 当前能力来自 UC-AUTH-010。前端复用 [UC-CONSOLE-006](UC-CONSOLE-006-review-application-versions.md#前端业务规则) BR-CRV-002–004 的 snapshot/策略绑定、并发/结果未知及私有安全要求，使用本 UC 的权限和输入差异。

不提供资料编辑、恢复 REJECTED 修订、管理员重新发布、历史回滚、审核撤销、权限治理或受控 icon 资产能力。Tester 本人入口继续暂缓。

## 队列与详情流程

1. Admin Console 提供与版本审核分开的“资料审核”入口；`ListPendingApplicationProfileReviews` 使用 `POST /app-center/v1/reviews/application-profiles:search`，默认全部 PENDING，可按 applicationId 筛选，以后端 keyset 顺序翻页。
2. 队列显示 Application、修订 sequence/displayName、attempt、提交时间和 decisionEligibility。冲突项保留并说明 CURRENT_ADMIN、REVISION_CREATOR、REVIEW_SUBMITTER；缺权限不是空队列。
3. `GetApplicationProfileReview` 使用 `GET /app-center/v1/applications/{application_id}/profile-revisions/{profile_revision_id}/reviews/{profile_review_id}`。显示不可变 snapshot 的 displayName、description、icon 原始文本、sourceRevision、attempt、提交事实与 decision，以及独立的当前修订 revision、Application 上下文、reviewPolicy 和 eligibility。
4. 终态详情只读；当前修订与 Review snapshot 分区，绝不从 UC039 管理查询替换审核材料。原文纯文本显示，未知或不可信 icon 字符串不自动执行/内嵌；不新增外链探测或资产代理。
5. APPROVE 前还须读取 Reviewer 被授权取得的当前公开资料指针及相应公开内容（如存在），明确本次批准将替换什么。正式来源为同次Reviewer详情的`currentPublishedProfile`，见依赖章节；不能用管理员查询或推测 null 代替。

## 决定流程与前端规则

<a id="br-crv-005"></a>
### BR-CRV-005：资料审核独立权限

只认 `app.profile.review`，`app.version.review`、Developer、Application 管理员及平台管理员不隐式授权。每次请求使用真实在线 Session 链路；权限撤销后清除该功能审核内容，禁用表单，保留 Session；重新获权须重新查询。冲突提示不替代最终决定检查，不能仅凭旧 eligibility 开放提交。

<a id="br-crv-006"></a>
### BR-CRV-006：资料批准的公开指针前置值

APPROVE 使用正式读取的当前 ProfileRevision revision、reviewPolicy.version、用户主动确认的检查集合，以及明确的 expectedCurrentPublishedProfileRevisionId：具体 UUID 或显式 null 表示 NONE。缺少指针来源不是 NONE，不能省略或猜测。公开指针变更后重新展示被替换资料，清空旧批准确认并要求重新评审，禁止自动填新指针重试。

批准成功按后端响应显示当前公开资料已切换；无需、也不提供第二次 Publish 按钮。批准不承诺客户端缓存或已运行页面立即刷新。

<a id="br-crv-007"></a>
### BR-CRV-007：资料拒绝与实际终态

REJECT 提交有效非空纯文本理由、空 confirmedCheckIds，省略 expectedCurrentPublishedProfileRevisionId；使用详情返回的当前修订 revision 和提交绑定策略版本。理由约束由 UC016 拥有，客户端提示不改变原文。拒绝成功显示旧公开资料保持不变、此修订不能原地恢复或再提交；不提供复制/新建写入口。

<a id="br-crv-008"></a>
### BR-CRV-008：资料决定确认与恢复

决定前展示目标 attempt、APPROVE/REJECT、策略与理由；APPROVE 额外明确自动公开及替换目标。`DecideApplicationProfileRevisionReview` 使用 `POST /app-center/v1/applications/{application_id}/profile-revisions/{profile_revision_id}/reviews/{profile_review_id}/decision`，严格使用当前 Proto command；int64 revision 保持精确 ProtoJSON 字符串，null 与缺失保持区别。

提交互斥、迟到响应绑定原目标、策略/确认变化和 RESULT_UNCERTAIN 重读遵循 BR-CRV-002–004。stale revision、公开指针冲突、请求与绑定策略不符、已决定和权限撤销均不自动重发；重读失败不能回退管理员查询或伪造新 expected 值。REJECT 不触发批准外部复检，前端不能因图标读取失败自行阻止符合后端规则的拒绝。

## 外部依赖、缺口与方案

2026-11-04：App `a95bd13` / API `2dc002e` 已实现提交绑定、Profile 唯一策略选择及完整定义，App 完整 backend 门禁 24/24 通过。Reviewer 详情仅接受 `reviewPolicy.version/requiredCheckIds/requiredCheckDefinitions`，不再内置 Profile v1 文案或兼容旧字段。任意完整合法的绑定版本按服务端定义展示；已退休政策仍供已绑定记录决定。错误绑定为 `PROFILE_REVIEW_POLICY_MISMATCH`。

当前公开指针仍来自同次详情的 `currentPublishedProfile`，缺失不视为 NONE，公开指针 CAS、单工作位及当前权限检查保留。沿用既有 Gateway 路由与权限，descriptor 和新 reason 透传、Console 新契约实链仍需部署准备。此前发布镜像的审核、公开资料投影、私有隔离和 Scope 场景属于历史已验证基线，不能作为本次新契约部署证据。

无需为策略退休触发重审或新 Profile 版本单独编写前端白名单。首版直接初始化最新已接受策略，使用新建资料修订完成联合验收；不创建同义政策或新增审核项凑验收。未来实际政策变更另立工作包，事务、组件刷新保持及真实审核链证据分层记录。

## 验收与完成标准

1. 真实 `app.profile.review` grant/revoke、单持版本权限、无权限平台管理员和三类利益冲突均覆盖；版本/资料队列与权限互不替代。
2. snapshot 与当前修订分区，终态展示原绑定 policy；逐项确认本次完整服务端定义，icon 为空仍按绑定规则处理。完整合法的新版本无需前端白名单；定义缺失、损坏或集合不一致时失败关闭。
3. REJECT 不需公开指针，空 checks/理由和原文保留正确；APPROVE 缺指针保持禁用，显式 null 与 UUID 由正式来源读取，不能猜值。
4. 同一 Review 的双 Reviewer 决定经真实链路验证最多一个成功，另一个按稳定冲突 reason 重读，不自动重放。按单工作位规则验证首次批准后顺序创建、提交并批准下一修订，以及当前公开指针与历史投影。公开指针前置冲突单列为协议防御验收：一条合法 PENDING 使用与正式当前指针不相符的 expected 值时真实返回409且无部分写；该负例不称为“不同修订并发”。前端对该 reason 的重读、展示替换目标、清空确认和重新评审由明确标注的组件/状态恢复证据验证，不伪造为当前可达的浏览器业务竞态。revision、错误绑定、响应丢失与权限撤销仍按规定恢复。在直接初始化的新策略下核对完整定义、提交绑定及决定；拒绝后建立下一资料修订，旧历史保持不变。首版不要求上线前旧策略迁移或 A→B 发布，未实际执行的验收仍据实记录。
5. 批准显示自动公开且无第二 Publish；拒绝保持既有公开资料且无恢复入口。真实浏览器/Auth/Gateway/App、no-store、无敏感持久化和可访问性验收齐全后才记 COMPLETE。

## 待审队列表格与查找

状态 `ACCEPTED`（2026-11-30）。首版仅交付 `/reviews/profiles`。本页采用[共用的队列交互](UC-CONSOLE-006-review-application-versions.md#共用的队列交互)与[历史读范围](UC-CONSOLE-006-review-application-versions.md#已审核的范围与详情)。同一页提供「待审核／已审核」，两个标签共用连续底板，交界处无间隙。选中标签使用主题强调色，未选中部分显示底板颜色，悬停及键盘焦点各有反馈。各范围保留各自查找、分页、滚动和焦点。待审核一行对应一条资料审核。版本及脚本审核的新工作台留待后续交付。

| 送审显示名 | Application | 资料修订 | 提交时间 | 操作 |
| --- | --- | --- | --- | --- |
| 校园消息 · 利益冲突 | `campus_notice`<br>`01995000-0000-7000-8000-000000000021` | 修订 #4 · 第 1 次送审 | 11-29 09:42 | 查看详情 |

待审和已审都将送审显示名和 Application 分列。送审显示名使用本次送审快照的 `displayName`。Application 上行始终显示应用技术名 `applicationName`，下行显示完整 Application ID。查找按命中字段在对应位置高亮。

待审时，仅 App 返回有利益冲突的行在送审显示名旁显示「利益冲突」，可查阅服务端返回的当前应用管理员、修订创建者或审核提交人等原因。无冲突的行只显示送审显示名。资料修订列使用 `sequence` 与实际 `attempt`。历史列表用决定结果、决定人和决定时间替代提交时间。

### 查找与浏览

| 查找目标 | 首版行为 | 接入依据 |
| --- | --- | --- |
| 找某应用的资料审核 | 同一搜索框支持完整 Application ID，以及送审显示名或不可改应用技术名的连续字面片段。输入「校园」命中送审名称，输入 `campus` 可用技术名定位。App 一次匹配两种名称，按审核 ID 去重；两者同时命中时优先高亮送审显示名，完整 ID 命中则高亮 Application ID。 | [App UC031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md#待处理队列)已返回两种名称且支持待审按 Application ID 精确查询。工作台使用 App 的资料审核查询，在分页范围内匹配并返回命中字段。 |
| 找已决定的资料 | 在已获准的历史范围使用相同的单输入规则。显示名按历史送审快照搜索，资料改名后仍可找到旧名称的决定。 | 两个历史范围均使用 App 的工作台读模型。 |

空白提交或清除后读取当前范围首页。「我处理的」和「全部审核历史」各保留自己的条件与分页。兼具资料审核和资料历史读取权限时，「已审核」默认查看本人决定，搜索行右侧可用「只看我处理的」开关切换。开为本人决定，关为全部历史。窄屏可换行，切换后键盘焦点留在开关上。只具备其中一项权限时，直接显示获准的范围和对应标题。首版筛选限于以上单输入与视图范围，结果、决定时间、审核人以及按资料修订 ID 或审核 ID 精确定位留待后续。

待审核、「我处理的」和「全部审核历史」采用[共用表格与分页](UC-CONSOLE-015-manage-platform-governance.md#共用表格与分页)。各范围默认每页 20 条，可选 10、20、50、100 条。切换当前范围的页大小时保留该范围已提交的查找条件，仅从该范围的第一页重建游标链。

在窄屏和受限内容宽度下，搜索框按容器收窄，查找和清除按钮、历史范围开关可换行。长输入或校验提示不拓宽页面。待审和已审表格在各自区域内横向滚动。

### 权限与详情

拥有 `app.profile.review` 时默认进入「待审核」，切到「已审核」可看本人决定。具备资料专属历史读取权限才可看「全部审核历史」；仅持该权限时直接打开这一路径。各身份只发起有权限的范围请求。权限以 [Auth UC041](../../auth-center/use-cases/UC-AUTH-041-manage-review-history-access.md) 及[本人发现契约](../../auth-center/query-contracts/review-history-access.md#auth-管理和本人发现)交付为准。首版只使用资料审核相关能力决定页面和查询范围，每次列表、续页及详情仍由 App 校验。

待审详情继续展示原送审快照与同一次详情读取的当前已公开资料对比，并按 [BR-CRV-006](#br-crv-006) 确认批准会替换的公开资料。历史详情只读，展示原送审快照、原理由、决定和绑定政策。有资料审权的用户可沿原详情查询当前公开资料，明确标为「当前已公开」。仅持历史权限的历史详情使用原快照和决定。只有 `app.profile.review` 进入原资料决定流程。

历史「决定人」优先显示开发者 ID（`developerHandle`），字段缺省时显示原 Auth ID。列表读取 `items[].decided.decidedByDeveloperHandle`，只读历史详情读取顶层 `decidedByDeveloperHandle`。两个入口沿用既有 `MINE`／`ALL` 权限，`MINE` 仍按原决定人 Auth ID 校验。前端直接使用 [App 已审决定人展示](../../app-center/query-contracts/profile-review-workspace.md#已审决定人展示) 返回的字段，一页保持一次历史列表请求。

显示名直接来自审核快照，技术名来自所属 Application。组合匹配除检查快照外，还需读取父对象的技术名。请 App 在待审的提交时间顺序和历史的决定时间顺序中分别验证批量读取、稀疏命中的扫描上限及续页。应用目录的名称索引有自己的排序，不能据此推定审核队列的同等分页成本。成本需要实测，前端只消费服务端分页结果。

### 接入与验收

接入依赖 Auth 本人能力、App 双名称待审查询及历史列表／详情、统一 Proto 和 Gateway Admin 路由。隔离浏览器环境分别覆盖资料审核员、仅持资料历史读取权限的审计身份，以及两项权限兼有的情况。审核员不得发起全量历史请求，审计身份直接读历史且无决定入口，撤权后清理相应数据和在途请求。

界面验收覆盖同名应用按 ID 区分、应用改名后按原快照查找、仅技术名命中、双命中单行且优先高亮显示名、清空回当前范围、返回原页和焦点，以及待审详情的公开资料对比。隔离通过后再切换日常本地预览。预览优先使用独立的审计演示身份，现有普通管理员的历史权限沿原授予记录。

2026-11-30，Console `e048314` 基于统一 Proto `54199f3ad93f7a67c0a187b391106faf091c890b` 通过资料审核专项 Chrome 联验。实际请求覆盖名称与 ID 匹配、分页、焦点恢复、原批准流程、历史快照、切换账号和撤权。日常预览切换到 App `fda4f9155f1f`、Auth `6a00cfbcde9dd`、Gateway `57ac90d42b00`，在原 Mongo 上完成 App `0047_profile_review_workspace` 索引迁移。常规审核员的待审列表、精确 ID 高亮和清空，以及独立审计身份的全部历史与只读详情均已在日常预览复验。当次联验使用本地固定的统一 Proto；该提交现已进入官方主干。

2026-12-01，决定人展示以统一 Proto `e4cff6b75485ba17e1b8a7c80506b46bd5a37e03` 接入。隔离 Chrome 使用真实原决定验证先显示 Auth ID，再在同一隔离账号取得开发者 ID 后重读并显示该值。本人列表、历史详情及独立历史读取身份均走既有权限。日常预览启用 App `82ed25357fa5` 和 Auth `21f9622a6381` 的补查，继续使用 Gateway `57ac90d42b00`、现有 Mongo、会话及用户权限。日常现有四条历史均复验 Auth ID 回退，窄屏搜索区通过 320、390、768 和 1440 px 验收。

2026-12-01，上述工作台、决定人展示及共用分页已合入 [Console main 的实现提交](https://github.com/TokenTeam/iwut-console/commit/db7f3a5f9edf258b1ee981700fb115af86ffdf51)。
