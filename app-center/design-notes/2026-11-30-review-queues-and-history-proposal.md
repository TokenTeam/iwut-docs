# 应用版本、公开资料与脚本审核队列及历史

状态 `PROPOSED`，待确认三类查询增量。三页使用同样的「待审核／已审核」交互，各自读取所属类型的 Review。现有授权和数据基线见 [UC030](../use-cases/UC-APP-030-query-application-version-reviews.md)、[UC031](../use-cases/UC-APP-031-query-application-profile-reviews.md) 和 [UC045](../use-cases/UC-APP-045-query-script-management-and-reviews.md)。前端分别由 Console [UC006](../../console/use-cases/UC-CONSOLE-006-review-application-versions.md)、[UC007](../../console/use-cases/UC-CONSOLE-007-review-application-profiles.md) 和 [UC020](../../console/use-cases/UC-CONSOLE-020-review-script-versions.md) 接入。

2026-11-30 仅资料首版已接受，以 [UC031 / BR-PRF-057](../use-cases/UC-APP-031-query-application-profile-reviews.md#br-prf-057) 和[正式资料查询契约](../query-contracts/profile-review-workspace.md)为准。下文的应用版本和脚本增量继续为 `DRAFT`，资料中未进入正式契约的可选项继续待审。

## 三类共同规则

### 权限、列表与详情

| 范围 | 每次请求所需权限 | 服务端集合 |
| --- | --- | --- |
| 待审核 | 对应类型的现有精确审权 | 按原 UC 的待审资格。应用版本和资料要求应用生命周期为 `ACTIVE`，平台暂停仍保留。脚本要求 `PENDING` 且关联版本为 `SUBMITTED`。 |
| 已审核 · 我处理的 | 对应类型的现有精确审权 | 同类真实终态且持久化 `decision.decidedBy` 精确等于当前可信 USER 的 Auth ID。服务端确定该值，客户端无需指定决定人。 |
| 已审核 · 全部审核历史 | 对应类型的独立历史只读权限 | 同类全部真实终态，包含其他审核员与有真实决定的 SYSTEM 主体。每个类型只消费自己的历史权限。 |

App 逐次验证面向 App audience 的可信身份和相应精确权限，发生在参数解释及目标读取前。拥有当前审权的审核员可继续通过原有完整三元路径读取合格终态记录，即使决定由他人作出。「我处理的」限制新增的本人历史列举与该范围下的历史详情。仅持历史只读权限的主体通过新增的 `ALL` 历史入口读终态列表和匹配的历史详情，待审、原审核详情、决定和其它类型历史仍按各自权限校验。完整平台管理员资格、应用所有权、发布和运维权限均各自独立。

建议每类新增独立只读历史列表与历史详情方法，显式要求 `scope=MINE|ALL`，缺省或未知值拒绝。历史详情使用完整三元路径，执行同一权限、终态和 actor 范围检查。授权后，未知或不匹配的路径、非终态、本人范围下其他决定者均按统一未找到处理。读错误、有效空页和权限拒绝分别反馈。所有响应使用 `private, no-store`。Gateway 按正式方法接入 Admin Console，Auth 从当前 Session 签发 App audience JWS，权限变更沿 [Auth UC010](../../auth-center/use-cases/UC-AUTH-010-issue-user-identity-from-session.md#br-idn-004) 的签发时序和短期凭据边界。

Auth 拟定三项独立只读权限，权限名及管理方案待确认。参考 [Auth UC041 草案](../../auth-center/use-cases/UC-AUTH-041-manage-review-history-access.md)与[审核历史访问契约草案](../../auth-center/query-contracts/review-history-access.md)。

| 审核类型 | 待审核及本人历史 `MINE` | 全部审核历史 `ALL`（拟定权限） |
| --- | --- | --- |
| 应用版本 | `app.version.review` | `app.version.review.history.read` |
| 应用资料 | `app.profile.review` | `app.profile.review.history.read` |
| 脚本版本 | `app.script.review` | `app.script.review.history.read` |

Console 计划一次读取 Auth `GetOwnReviewWorkspacePermissions`，按返回的六项白名单有效权限子集展示入口。独立历史读者默认打开「已审核／全部审核历史」。审核者默认打开「待审核」，进入历史时默认「我处理的」。App 始终负责列表、续页及详情的最终鉴权。

### 真实终态、系统决定与留存

- 历史一行对应一次 Review attempt。取 `APPROVED` 或 `REJECTED` 且有合法一致的持久化 decision。结果、决定人和决定时间来自这个 decision，历史详情展示同一 attempt 的送审快照、原决定、原理由和原绑定政策定义。旧 Version 后续恢复草稿、改标签、再次送审或应用资料换公开版本时，原记录保持原样。
- 资格自动拒绝、脚本拒绝级联造成的实际应用版本拒绝按已保存的 SYSTEM actor 归属。发起批准请求的 Reviewer、触发脚本拒绝的人和执行任务的服务均不得代入 `decidedBy`。受权历史可展示有正式依据的结构化原因。没有持久化分类的旧决定展示其已保存 actor 和 reason，禁止从自由文本猜 actor 或为每行查 Auth。
- 脚本拒绝一经提交即为已审核，脚本的级联进度是可变的独立观察，在该脚本历史详情单独标时显示。级联实际写入的应用拒绝出现在对应版本历史。既有终态、重试任务和关闭豁免各保留原记录，避免制造第二条决定或把脚本的人工作为 App 决定人。脚本和应用各自的详情权限继续独立。见 [UC049](../use-cases/UC-APP-049-cascade-script-rejection.md#br-sdp-006)。
- 关闭前留下的合法终态在 `CLOSING/CLOSED` 后仍可查。关闭保留原 `PENDING/SUBMITTED` 的历史事实，从待审核移除且不能再决定。它们和 `APPLICATION_CLOSED` 级联豁免没有决定，不进入已审核列表或因此新增详情访问。见 [UC027 / BR-APP-024](../use-cases/UC-APP-027-close-application.md#br-app-024)。脚本继续采用原资源、版本和审核留存规则。必需引用、快照、政策或决定损坏按所属 UC 失败关闭。

### 首版搜索与数据投影

一行只显示定位与区分该次审核所需的数据。共同返回完整三元 ID、权威名称、提交时间及版本标签或资料序号和已有 attempt。应用与资料已有待审冲突提示继续可用。脚本待审首版补送审名称，详情继续提供冲突提示；若确认列表也显示冲突，按同次快照从原决定校验所需的作者、内容贡献者及提交者事实计算，列表不读取正文。已审行另含 outcome、`decidedBy`、`decidedAt`，原因、原文与政策定义在打开单条详情时读取。

单框支持名称字面连续片段或完整 Application／ScriptResource ID。完整合法 UUIDv7 默认按父 ID 精确匹配，明确名称模式可搜索恰好长成 UUID 的显示名称。应用版本使用不可改的技术名称和现有 ASCII 大小写规则。资料首版建议同查送审显示名与技术名，具体匹配和突出显示规则见 UC031 增量。脚本使用送审快照的 `resourceName`，建议用有效 UTF-8 按已保存的字符串做区分大小写的字面匹配。名称输入沿各自字段的长度和字符边界。同名记录按审核 ID 分行。清空恢复当前权限范围的默认列表。历史建议首版支持 outcome 和决定时间窗口，窗口以 UTC `[from, to)` 表达。

**待确认的可选搜索。** 优先可加精确 Review ID，三个队列已有相应唯一索引。若需按 Version ID 或 ProfileRevision ID 查，采用独立的精确标识条件。应用 Version 或资料修订可关联历史 attempt，继续逐 Review 返回；脚本版本依现有规则最多一条审核。版本及脚本的标签优先作为独立的精确组合条件，按 `snapshot.versionLabel` 原值和大小写匹配，允许不同父资源有相同标签。资料没有版本标签，`sequence` 与 `attempt` 首版用于显示及区分。提交人 Auth ID 可后加，handle 解析需另审 Auth 在审核员范围内的授权和披露。

### 排序、索引与分页

待审核保留现行排序。版本和资料按 `(submittedAt ASC, reviewId ASC)`，脚本按 `(submittedAt DESC, reviewId DESC)`，资料使用 `profileReviewId` 作为平手键。已审统一按 `(decision.decidedAt DESC, reviewId DESC)`，使用持久化决定时间。默认 20，最多 100；每页在一个一致快照中选取和校验，跨页重新观察当时的数据。每个新游标签名并绑定主体、审核类型、待审或历史查询用途、历史范围、规范化筛选和末键。改筛选、切范围或换主体从第一页发新查询。

沿用各待审状态加提交时间的索引、Review ID 索引和父项唯一查找。已审优先验证每类两条终态部分索引，`ALL` 为 `(decision.decidedAt, reviewId)`，`MINE` 为 `(decision.decidedBy, decision.decidedAt, reviewId)`，时间和 Review ID 均降序，资料索引键使用 `profileReviewId`。父 ID、结果或标签的常用组合用真实 Mongo `explain` 再确定复合索引。UC051 的技术名称规范化和有界扫描思路可以复用，其索引顺序服务应用目录。资料和脚本的名称在 Review 快照内，普通名称索引无法为任意位置的片段提供有界定位。

建议每页最多扫描 500 个候选审核键，按索引时间顺序批量校验所需父记录、提交快照和决定，然后在服务端应用条件并形成页面。片段需有序有界读取，禁止无界构造名称命中的父 ID 集合或先取整页再让 Console 筛选。达到预算可以返回短页或空页并继续。若已发现下一条合格但未返回的行，游标停在不会跳过该行的位置；否则预算耗尽时基于末个已处理的键继续。无 offset 或总数。在隔离数据下验证大量同名、同时间、稀疏命中和 Explain 扫描量。

## 分别落入 UC 的待确认增量

### UC030 · 应用版本

现有 `ListPendingApplicationVersionReviews` 支持精确 `applicationId`，使用 `app.version.review`。增量在待审支持技术名称片段，保持原 `decisionEligibility` 及三元详情路径。本人历史用同一审权，全量历史用版本专属只读权限。版本标签、提交人、原发布声明与依赖引用以此 attempt 的快照和决定事实为准。历史详情显示当时声明的引用及已记录的批准或拒绝依据，阅读独立脚本详情仍按正式脚本路径权限控制。

### UC031 · 应用公开资料

现有 `ListPendingApplicationProfileReviews` 只支持精确 `applicationId`，使用 `app.profile.review`。列表从 `Application.name` 取不可变技术名称，从 `Review.snapshot.displayName` 取送审显示名，从绑定 `ProfileRevision` 取不可变 `sequence`，从 Review 取 `profileRevisionId`、`profileReviewId`、`attempt` 与 `submittedAt`。查询时按当前管理员、修订创建者和审核提交者计算冲突。列表现在没有提交人字段。

**首版搜索建议，待确认。** 同一个名称输入查送审 `snapshot.displayName` **或**不可改的 `Application.name`，支持用应用管理或工单里的技术名定位资料审核。文本按显示名的 NFC 和长度边界校验，显示名做区分大小写的字面匹配。文本符合技术名称字符集和长度时，同时用现有 `nameKey` 规则做 ASCII 大小写不敏感的片段匹配。中文等仅符合显示名范围的输入仍可查显示名。两列都命中时同一 Review 只返回一行，优先突出送审显示名；仅技术名命中则突出技术名。新列表可返回一个由 App 判定的命中字段，ID 查询继续按完整 Application ID 精确匹配。

UC031 既有读取已经批量读取 Application 和 ProfileRevision。同一批候选检查两个名称即可，增加一次本地字面比较。分页仍以 Review 的时间和 ID 排序，双命中不参与排序或重复计入扫描预算。显示名位于 Review 快照，技术名在 Application 集合，以 UC051 的名称索引预取应用再合并队列会额外扫描和排序。首版建议沿用队列的单路有界扫描，对同一快照的名称作 OR 判定。

审阅 A 的送审记录仍看 A 的名称，当前公开 B 的名称在原 Reviewer 详情的「当前已公开」区展示。本人历史用现有资料审权，全量历史用资料专属只读权限。历史详情独立标出原送审资料和原决定。保留有审权者通过原详情读取当前公开对照；仅历史权限读取原快照和决定。当前公开比较继续使用原读回接口和权限，资料批准的公开指针前置值仍由原决定流程核对。

### UC045 · 脚本

现有 `ListPendingScriptReviews` 能用 `resourceId` 精确筛选。列表扩展送审名称 `resourceNameAtSubmission`，从 `snapshot.resourceName` 直接投影，正文、用途和检查定义留在详情。脚本改名后，待审及历史继续以各自提交的名称匹配。本人历史用 `app.script.review`，全量历史用脚本专属只读权限。详情的原文、摘要、原政策和拒绝原因以绑定事实为准，级联状态单独投影，保留现行分类。

当前 Console 使用严格 ProtoJSON 解码。增加脚本列表字段时对齐 Proto、App、Gateway 及 Console 的统一基线，列表新增投影建议使用队列专用类型，避免因复用现有 `PendingScriptReviewSummary` 同时改变详情的嵌套形状。若需新旧独立上线，需先确认版本化入口，避免旧列表客户端解析失败。

## 验收

1. 三类分别验证无 grant、仅审权、仅历史权、两权、完整管理员无 grant、其他类型权限及撤权后的新请求。覆盖原 Reviewer 已知三元路径仍可读取终态、审读者不能读取待审详情或提交决定、本人历史详情无法按其他 actor 寻址。
2. 使用真实提交和决定覆盖同名、同标签、同提交或决定时间、多次 attempt、名称更改、资料公开指针更换和版本恢复后改标签。资料名称查找覆盖仅送审显示名命中、仅技术名命中、双命中单行且优先显示名、NFC 等价输入和中文输入。校验详情继续读取原快照、原理由和绑定政策。
3. 覆盖人工决定、资格自动拒绝、脚本实际级联拒绝、既有终态以及关闭豁免。关闭前已有真实决定仍在历史，关闭留存的未决记录在新列表之外。
4. 用真实 Mongo 验证精确命中、短页和空页续读、跨页不漏已存在的命中、游标换条件或越权、状态损坏失败关闭与索引扫描。验证严格客户端按同一 Proto 解码三个列表和原有详情。
