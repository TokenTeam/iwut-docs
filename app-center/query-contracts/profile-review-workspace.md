# 资料审核工作台查询契约

状态 `ACCEPTED`（2026-11-30）。业务范围与权限以 [UC031 / BR-PRF-057](../use-cases/UC-APP-031-query-application-profile-reviews.md#br-prf-057) 为准。

## 方法与线格式

在原 package 新增独立 `app_center.v1.application_profile_review_query.ApplicationProfileReviewWorkspaceService`。现有 `ApplicationProfileReviewQueryService` 的服务描述和方法继续沿既有契约。外部路径统一加 `/app-center`，Gateway 在 Admin Console 使用精确 SESSION 路由和 App audience。

| RPC | App HTTP | 请求 |
| --- | --- | --- |
| `ListApplicationProfileReviewWorkspace` | `POST /v1/reviews/application-profiles/workspace:search` | `ListApplicationProfileReviewWorkspaceRequest` 的 `query` 为 body，包含必填 `source`、可选 oneof `nameContains` 或 `applicationId`、`pageSize`、`pageToken`。 |
| `GetApplicationProfileReviewHistory` | `GET /v1/applications/{application_id}/profile-revisions/{profile_revision_id}/reviews/{profile_review_id}/history` | 三元路径及必填的 `source=MINE` 或 `source=ALL` query，无 body。 |

`ProfileReviewWorkspaceSource` 使用 0 未指定、1 `PENDING`、2 `MINE`、3 `ALL`，禁用缺省值和未知值。列表 body 单一 JSON 对象，最多 16 KiB，无 query string。拒绝未知字段、重复字段、混合 selector 和多余正文。原生消息拒绝未知字段。采用既有资料审核的权限、找不到、查询非法、游标非法和一致性错误语义，历史范围中不可见的已授权目标按统一未找到处理。

## 队列输入与分页

Application ID 使用既有精确解析。Console 单框识别合法完整 UUID 后提交 Application ID；其它文本提交名称片段。名称沿 UC013 显示名的 UTF-8、NFC、1–80 code point 与字符边界，规范化后按字面连续匹配送审 `snapshot.displayName`，区分大小写。若名称输入同时满足技术名称字符集和长度，则按技术名称 `nameKey` 规则匹配技术名称连续片段，ASCII 不区分大小写。OR 命中两列只返回一个 Review。显示名命中优先，其次技术名；按 ID 或无名称搜索时没有名称命中字段。

pageSize 省略或 0 时为 20，最大 100，pageToken 最长 4096 字节。待审按 `(submittedAt ASC, profileReviewId ASC)`，已审按 `(decision.decidedAt DESC, profileReviewId DESC)`。每页最多扫描 500 候选审核键。任意片段在队列顺序内有界扫描，批量关联 Application 与 ProfileRevision，匹配在服务端产出页面前完成。预算耗尽可在短页或空页附继续 token。游标绑定主体、范围、规范化条件、用途版本和位置，支持重读，不跨页冻结。待审沿用已有状态和提交时间索引；历史为 `ALL` 建真实终态的时间／ID 索引，为 `MINE` 在同样索引前加 `decision.decidedBy`。

## 返回形状

`ListApplicationProfileReviewWorkspace` 返回 `ApplicationProfileReviewWorkspacePage`，含 `items[]`、`nextPageToken`、`asOf`。每项 `ApplicationProfileReviewWorkspaceItem` 含 `applicationId`、`applicationName`、`profileRevisionId`、`sequence`、`submittedDisplayName`、`profileReviewId`、`attempt`、`submittedAt`。`nameMatch` 可为 `SUBMITTED_DISPLAY_NAME` 或 `APPLICATION_TECHNICAL_NAME`，无名称命中字段时为缺省。另以 oneof 区分 `pending`（既有 `ProfileReviewDecisionEligibility`）或 `decided`（`outcome` 为 `APPROVED|REJECTED`，以及 `decidedBy`、`decidedAt`）。列表不含理由、说明、icon 或政策定义。

`GetApplicationProfileReviewHistory` 返回 `ApplicationProfileReviewHistoryDetail`，含 `applicationName`、`sequence`、`review`（既有 `ApplicationProfileReviewRecord` 的原快照和真实终态决定）、`reviewPolicy`（原绑定 `ProfileReviewPolicyContext`）及 `asOf`。历史专用输出无当前公开资料、当前管理员或决定资格。原 Reviewer 的详情继续返回当前公开对照与审批所需事实。

## 已审决定人展示

| 输出 | Proto | JSON | 缺省时使用 |
| --- | --- | --- | --- |
| 已审列表 | `ProfileReviewWorkspaceDecision` 的 `optional string decided_by_developer_handle = 4;` | `items[].decided.decidedByDeveloperHandle` | `items[].decided.decidedBy` |
| 历史详情 | `ApplicationProfileReviewHistoryDetail` 的 `optional string decided_by_developer_handle = 6;` | 顶层 `decidedByDeveloperHandle` | `review.decision.decidedBy` |

字段只出现在 `MINE`、`ALL` 的已审读取。来自 [Auth UC013 / BR-DEV-011](../../auth-center/use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011) 的规范小写 handle 有值才输出。App 以现有服务身份调用 [Auth UC041 的决定人查询](../../auth-center/query-contracts/profile-review-decision-actor-handles.md)。只传该次授权返回的真实决定人 Auth ID。列表分页后按首次出现顺序去重，非空最多一次查询且最多 100 项，详情查询一个。续页重新解析。空页和待审不查询。

保留原有 `decidedBy`。无可信配对（含未知主体、SYSTEM、已关闭、占用墓碑、无 handle）则省略补充字段。账号禁用或开发者资格变化本身不删除有效归属；Auth 仍负责判断是否存在可返回的配对。历史留存后首次取得的 handle 可以在下次读取显示。目录错误、超时或响应不符合契约时整次省略补充字段。App 在读取并验证历史事实后调用 Auth，补充投影不影响响应状态、排序或游标，不持久化、不缓存。

App 校验 Auth 响应条数、顺序、逐项 Auth ID 以及设置的 handle 格式。调用使用不超过父请求截止时间的 250 ms 预算，失败不重试。部署配置 `APP_CENTER_PROFILE_REVIEW_ACTOR_HANDLES_ENABLED` 默认为 `false`。Auth 就绪且 Console 严格解码器接受两个可选字段后，可设 `true` 启用查询。
