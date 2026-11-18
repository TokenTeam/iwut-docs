<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-APP-005 --spec tools/brief-specs/UC-APP-005.json -->
# Brief — UC-APP-005：审核应用版本

> **非权威派生制品。** 本文由脚本从 `docs/app-center/` 与 spec 显式选择的 `docs/` 共享文档抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-APP-005` 审核应用版本 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | `BR-REV-010`–`BR-REV-020`（11 条） |
| 外部引用 BR | `BR-APP-011`，`BR-PRF-023`、`BR-PRF-028`，`BR-REV-004`，`BR-SDP-004`，`BR-VER-018`（来自 `UC-APP-002`、`UC-APP-004`、`UC-APP-016`、`UC-APP-025`、`UC-APP-048`） |
| ADR | `ADR-001`、`ADR-004`、`ADR-006` |
| 平台共享 | `platform/contracts/app-center-api-routing.md`、`platform/contracts/auth-developer-status-v1.md`、`platform/contracts/auth-scope-catalog-v1.md`、`platform/contracts/auth-system-principal-v1.md`、`platform/contracts/trusted-identity-v1.md`、`platform/contracts/trusted-service-identity-v1.md` |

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

### 修订范围与审核状态

2026-11-04 用户已接受本次修订并要求开始更新。提交时固定政策、未上线不做旧模型/数据/接口兼容，均为当前实施依据；旧已交付基线和历史记录保留，本次接受不表示新增实现已完成。实施范围与依赖见[已接受提案](../design-notes/2026-11-03-submission-bound-review-policy-proposal.md)。

批准事务复核全部固定脚本的批准事实，并保存实际依据的脚本审核决定 ID、版本 ID 和摘要。待审和拒绝分别返回 `ScriptDependencyPending` 和 `ScriptDependencyRejected`，详见 [BR-SDP-004](../use-cases/UC-APP-048-manage-application-script-dependencies.md#br-sdp-004)。

### 目标与范围

治理扩展：批准门禁的角色区分、WITHDRAWN/CLOSED 和账号状态条件由 [BR-APP-011](../use-cases/UC-APP-025-coordinate-account-owner-exit.md#br-app-011) 定义，替代仅判断 AnySuspended 的门禁；本文其余“暂停检查”均表示该完整批准资格检查。依赖故障仍保持 PENDING。

> 拥有 `app.version.review` 权限且不存在利益冲突的 reviewer，根据不可变 ApplicationReview snapshot 和本次提交已绑定版本的审核策略，对 `PENDING` attempt 作出一次 `APPROVED` 或 `REJECTED` 决定。

本用例负责：

- 验证 reviewer 权限和利益冲突。
- 使用 reviewer 实际看到的版本化审核策略。
- 批准前重新验证 scopes、公网 HTTPS launchUrl 和版本化 OAuth 回调。
- 批准前检查当前 admin 与 submittedBy 的暂停状态，并在任一人已暂停时由系统自动拒绝。
- 一次性写入不可修改的审核决定。
- 原子同步 ApplicationReview.status 与 ApplicationVersion.reviewStatus。
- 约束审核策略的正式发布与退休，见[策略正式发布与运维读回](#策略正式发布与运维读回)；这是部署治理流程，不增加 Reviewer 在线策略管理权。

本用例不负责：

- 创建、编辑或提交草稿。
- 把 `REJECTED` 恢复为 `DRAFT`。
- 撤回或推翻已经作出的决定。
- 把 `APPROVED` Version 自动放入 test/grey/stable 槽位。
- reviewer 队列分配、锁单、SLA、通知或申诉。
- 保证自托管 URL 指向的网页内容永久不变。

`APPROVED` 只表示这个审核快照被接受，并使 Version 有资格进入后续发布用例；它不等于已上线。

### 参与者

```text
ReviewerIdentity {
  authId: string
  permissions: set<string>
}
```

Auth 拥有平台人员权限。App Center 只消费经过验证的身份上下文，并使用单一权限 `app.version.review`；不继续沿用旧实现含义过宽的 `is_admin` 布尔 claim。
Reviewer permission 使用 [trusted-identity-v1](../../platform/contracts/trusted-identity-v1.md)
中同版本追加的 `permissions` claim；Reviewer 不要求 `developer_status`，入口只把已验签
的 `sub` 与 permissions 投影为 ReviewerIdentity。Developer 暂停状态由 Auth Center 的
[Auth Developer Status v1](../../platform/contracts/auth-developer-status-v1.md) 原生 gRPC
契约提供；App Center 仍通过最小 port 隔离 consumer adapter，测试可使用 deterministic
fake。生产调用使用 [trusted-service-identity-v1](../../platform/contracts/trusted-service-identity-v1.md)。

reviewer 不需要 developerStatus。一个人即使同时具有 Developer 和 Reviewer 身份，本用例仍通过利益冲突规则限制其能审核哪些应用。

### 决定结果

批准：

```text
ApplicationReview.status: PENDING -> APPROVED
ApplicationReview.decision: set once
ApplicationVersion.reviewStatus: SUBMITTED -> APPROVED
ApplicationVersion.revision: +1
ApplicationVersion.updatedBy: reviewer authId
ApplicationVersion.updatedAt: decidedAt
```

拒绝：

```text
ApplicationReview.status: PENDING -> REJECTED
ApplicationReview.decision: set once, reason required
ApplicationVersion.reviewStatus: SUBMITTED -> REJECTED
ApplicationVersion.revision: +1
ApplicationVersion.updatedBy: reviewer authId
ApplicationVersion.updatedAt: decidedAt
```

若 reviewer 请求批准时发现当前 admin 或 Review.submittedBy 已暂停，同样执行上述 `REJECTED` 迁移，但 `decision.decidedBy` 和 Version.updatedBy 使用 Auth Center 按 purpose 解析的 SYSTEM principal Auth ID，reason 使用稳定系统文本“当前应用管理员或审核提交者不满足账号与开发者资格要求，待处理审核已由系统自动拒绝。”。App Center 在首次需要时通过 [Auth System Principal v1](../../platform/contracts/auth-system-principal-v1.md) 查询并缓存成功结果；依赖失败时保持 PENDING，不使用静态配置或占位 ID。

Version 的运行内容和 ApplicationReview.snapshot 在两种决定中都不改变。

### 输入

路径参数：

```text
applicationId: ApplicationId
versionId: ApplicationVersionId
reviewId: ApplicationReviewId
```

Command：

```text
DecideApplicationVersionReviewCommand {
  outcome: APPROVE | REJECT
  expectedPolicyVersion: string
  confirmedCheckIds: []string
  reason: optional string
}
```

reviewerId、decidedAt、approvalValidation 和最终状态不能由请求正文指定。

Command 使用动作词 `APPROVE/REJECT`；持久化后的结果状态使用 `APPROVED/REJECTED`。

### 主流程

共同流程：

1. 从可信身份上下文取得 reviewer authId 和 permissions。
2. 确认 permissions 包含 `app.version.review`。
3. 校验 outcome、expectedPolicyVersion、confirmedCheckIds 和 reason 的结构。
4. Repository 加载审核候选，并确认：
   - applicationId、versionId、reviewId 的关系正确。
   - ApplicationReview.status 是 `PENDING` 且 decision 为空。
   - ApplicationVersion.reviewStatus 是 `SUBMITTED`。
   - Version.revision 等于 `sourceVersionRevision + 1`。
   - Version 的受审核字段仍与 snapshot 完全一致。
   - reviewer 不是 Version.createdBy、Review.submittedBy 或 Application 当前 adminId。
5. 从目标 Review.policyBinding 按版本读取不可变策略，确认 expectedPolicyVersion 与绑定版本相同，并根据该策略和 snapshot 得到 requiredCheckIds；不要求该版本仍为全局 ACTIVE。

批准分支：

6. 确认 confirmedCheckIds 无重复、全部由策略定义，并覆盖本次全部 requiredCheckIds。
7. 通过 DeveloperReviewEligibilityChecker 检查 candidate 中的当前 adminId 和 submittedBy。任一人已暂停时，跳过 ScopeCatalog 和 URL 检查，使用 System Auth ID 和固定 reason 构造自动 `REJECTED` decision，并进入步骤 11。
8. 通过 ScopeCatalog 再次确认 snapshot 中的 scopes 仍允许新版本申请，取得 approvalScopeCatalogRevision。
9. 通过 LaunchURLSubmissionPolicy 再次检查 snapshot.launchUrl，取得 approvalPreflightPolicyVersion；按 BR-VER-018 重新验证 snapshot.oauthRedirects。
10. 从 Clock 取得 decidedAt，构造 outcome=`APPROVED` 的不可变 decision。
11. Repository 原子重新确认步骤 4 的状态和利益冲突，并确认 current adminId 仍等于暂停检查所使用的 adminId，然后同时：
    - 将 ApplicationReview.status 改为 decision.outcome 并写入 decision。
    - 将 ApplicationVersion.reviewStatus 改为 decision.outcome。
    - 增加 Version.revision，并写入 updatedBy、updatedAt。
12. 返回更新后的 Review 和 Version 摘要。

拒绝分支：

6. 确认 confirmedCheckIds 为空，reason 符合规则且非空。
7. 从 Clock 取得 decidedAt，构造 outcome=`REJECTED` 的不可变 decision。
8. Repository 原子重新确认步骤 4 的状态和利益冲突，然后同时：
   - 将 ApplicationReview.status 改为 `REJECTED` 并写入 decision。
   - 将 ApplicationVersion.reviewStatus 改为 `REJECTED`。
   - 增加 Version.revision，并写入 updatedBy、updatedAt。
9. 返回更新后的 Review 和 Version 摘要。

批准的外部检查完成后仍必须在写入时重新检查本地状态。检查期间若另一 reviewer 已决定、管理员发生转让，或 Version 状态出现变化，本次批准失败且不覆盖已有结果。

### 异常流程

- 缺少可信身份：`ReviewerIdentityRequired`。
- 缺少 `app.version.review`：`ApplicationReviewPermissionRequired`。
- Application、Version 或 Review 不存在，或路径关系不匹配：`ApplicationReviewNotFound`。
- Review 不是 PENDING 或已经存在 decision：`ApplicationReviewAlreadyDecided`。
- Version 不是 SUBMITTED、revision 关系错误或内容与 snapshot 不一致：`ApplicationReviewStateInconsistent`。
- reviewer 与应用或提交存在利益冲突：`ApplicationReviewConflictOfInterest`。
- outcome 非法：`InvalidApplicationReviewOutcome`。
- expectedPolicyVersion 缺失或格式非法：`InvalidApplicationReviewPolicyVersion`。
- expectedPolicyVersion 与目标 attempt 的绑定不符：返回 `ApplicationReviewPolicyMismatch`（409/ABORTED），不写决定；表示请求与绑定前置不符。
- 应有绑定缺失、绑定政策不存在或定义损坏：`ApplicationReviewStateInconsistent` / INTERNAL；存储不可用按依赖失败处理，不伪装成政策已切换。
- check ID 重复、未知或批准时缺少必要检查：`ApplicationReviewChecksIncomplete`。
- 拒绝时 confirmedCheckIds 非空：`InvalidApplicationReviewChecks`。
- 拒绝理由缺失或格式非法：`InvalidApplicationReviewReason`。
- 批准时 scope 不再允许申请：`InvalidApplicationScope`。
- 批准时 Scope Catalog 不可用：`ScopeCatalogUnavailable`。
- 批准时 URL 不再满足公网 HTTPS 策略：`ApplicationLaunchUrlNotReviewable`。
- 批准时 oauthRedirects 不再满足 BR-VER-018：`InvalidOAuthRedirectConfiguration`。
- 批准时 URL 检查依赖不可用：`LaunchUrlInspectionUnavailable`。
- 批准时开发者暂停状态依赖不可用：`DeveloperStatusUnavailable`；Review 保持 PENDING。
- 自动拒绝所需 System principal 不可解析：`SystemPrincipalUnavailable`；Review 保持 PENDING，后续请求可重试。
- 持久化失败：内部失败，Review 和 Version 都不产生部分状态。

路径关系不匹配统一返回 NotFound，不泄露其他应用的审核记录。自动批准检查失败时 Review 保持 PENDING，reviewer 可以稍后重试批准，或根据事实作出带理由的拒绝。

### 最小领域行为

`ApplicationReview.Approve/Reject` 只使用自身 policyBinding 指定的政策；decision 的 reviewPolicyVersion 必须等于该版本，且只写一次。RETIRED 不是拒绝该 attempt 决定的理由。状态、snapshot、绑定一致性及 Application 当前事实在最终事务复查，不写全局政策选择状态，也不修改政策状态。

### 用例端口

```go
type Clock interface {
    Now() time.Time
}

type ReviewPolicyProvider interface {
    LoadBoundDefinition(
        ctx context.Context,
        boundVersion ReviewPolicyVersion,
        snapshot ApplicationVersionReviewSnapshot,
    ) (*VersionReviewPolicy, error)
}

type DeveloperReviewEligibilityChecker interface {
    ApprovalBlocked(
        ctx context.Context,
        currentAdminID AuthID,
        submittedBy AuthID,
    ) (bool, error)
}

type ScopeCatalog interface {
    EnsureAllRequestable(
        ctx context.Context,
        scopes []ScopeName,
    ) (ScopeCatalogRevision, error)
}

type LaunchURLSubmissionPolicy interface {
    Inspect(
        ctx context.Context,
        launchURL LaunchURL,
    ) (PreflightPolicyVersion, error)
}

type SystemPrincipalResolver interface {
    ResolveReviewAutoRejection(ctx context.Context) (AuthID, error)
}

type ApplicationReviewDecisionRepository interface {
    LoadDecisionCandidate(
        ctx context.Context,
        applicationID ApplicationID,
        versionID ApplicationVersionID,
        reviewID ApplicationReviewID,
        reviewerID AuthID,
    ) (*ApplicationReviewDecisionCandidate, error)

    Decide(
        ctx context.Context,
        candidate ApplicationReviewDecisionCandidate,
        reviewerID AuthID,
        decision ApplicationReviewDecision,
    ) (*ApplicationReviewDecisionResult, error)
}
```

`Decide` 必须重新读取并比较 Review.policyBinding 与 decision 的版本一致性、Review 状态、decision、Version 状态/revision/content 以及当前 Application.adminId，不能相信较早加载的 candidate 仍然有效。SYSTEM Auth ID 由 `SystemPrincipalResolver` 从 Auth Center 解析并在 adapter 内缓存，不由命令、静态配置或数据库直读指定。

### 数据模型变化

审核决定本身不增加 collection；`application_reviews` 的 `decision` 从 null 一次性写为以下对象：

| Key | desc | type | format | unique? | nullable? |
| --- | --- | --- | --- | --- | --- |
| `decision` | 一次性审核决定 | object | 本表以下字段；PENDING 时为 null | no | yes |
| `decision.outcome` | 决定结果 | string enum | `APPROVED/REJECTED`；必须等于 Review.status | no | no when decision exists |
| `decision.reviewPolicyVersion` | 使用的审核策略 | string | 1–50 ASCII `[A-Za-z0-9._-]` | no | no when decision exists |
| `decision.confirmedCheckIds` | 批准时确认的检查项 | array&lt;string&gt; | 已排序、元素唯一；拒绝时为 `[]` | no | no when decision exists |
| `decision.reason` | 批准备注或拒绝理由 | string | 1–2000 code points；首尾无 whitespace；禁止 `Cc` | no | yes for APPROVED; no for REJECTED |
| `decision.decidedBy` | 决定主体 Auth ID | string | 人工决定为 reviewer；自动拒绝为注入的 System Auth ID | no | no when decision exists |
| `decision.decidedAt` | 决定时间 | datetime | UTC / RFC 3339 | no | no when decision exists |
| `decision.approvalValidation` | 批准时的自动检查版本 | object | APPROVED 时存在；REJECTED 时为 null | no | yes |
| `decision.approvalValidation.scopeCatalogRevision` | 批准使用的 Auth catalog revision | int64 | Auth 单调递增版本 | no | no when approvalValidation exists |
| `decision.approvalValidation.preflightPolicyVersion` | 批准使用的 URL 策略版本 | string | 1–50 ASCII `[A-Za-z0-9._-]` | no | no when approvalValidation exists |

validator 必须保证：

- PENDING 时 decision 为 null。
- APPROVED/REJECTED 时 decision 非 null，且 decision.outcome 与 status 相同。
- APPROVED 时 approvalValidation 存在，confirmedCheckIds 满足策略；reason 可空。
- REJECTED 时 approvalValidation 为 null、confirmedCheckIds 为 `[]`、reason 非空。
- decision 写入后不可修改。

`application_versions` 不增加字段。决定时原子更新 reviewStatus、revision、updatedBy 和 updatedAt。

App Center 以 `version_review_policies` 保存不可变正式策略。首次初始化不导入旧实验模型的 v1/v2 ID-only 记录。当前已有完整正式定义的基线为 `app-version-review-v3`；本次修订后决定使用 attempt 绑定版本，不以 ACTIVE 强制换版。不得原地补写 v1/v2 未定义的政策正文。

v3 的 requiredChecks 按以下顺序保存。每项包含 id、title、description（下表第三列原文），纯文本 UTF-8，title 为 1–80、description 为 1–2000 个 Unicode scalar values，无首尾空白或控制字符。ID 唯一，四项完整；Domain 不硬编码政策文本。正式文本由 migration 精确核对和不可变存储保护。

#### v3 正式人工检查定义

以下文字于 2026-10-16 获用户接受，是 v3 的完整人工检查基线。它不引用尚未交付的学校政策、外部内容标准或隐含评分规则。

| ID | 标题 | 定义与确认条件 |
| --- | --- | --- |
| `content-policy-reviewed` | 应用内容与声明 | 已阅读提交快照中的应用声明，并结合实际入口确认其用途可识别且与展示功能一致；未发现冒充平台或其他主体、诱骗提交账号凭据、隐瞒实际收集用途或诱导执行恶意程序的内容。无法辨明用途或无法完成这些确认时，不得确认通过。 |
| `launch-url-content-reviewed` | 实际入口内容 | 已访问该审核快照的 launchUrl，并检查入口及其正常跳转后可达的主要功能；能实际观察到与声明用途一致的应用内容，未发现伪装登录、凭据窃取或恶意下载引导。入口不可达、仅有占位内容或必须使用 Reviewer 无法取得的访问条件而无法完成检查时，不得确认通过。 |
| `requested-access-reviewed` | 请求能力与 Scope | 已逐项检查快照声明的能力和 Scope，并结合其正式目录含义与实际功能确认用途可说明、请求范围与所展示功能相符，未发现无关或明显多余的访问请求。空集合表示已明确确认该版本未声明相应访问请求；目录含义或用途无法查明时，不得确认通过。 |
| `oauth-redirects-reviewed` | OAuth 回调用途 | 已分别检查 pkceRedirectUris 与 confidentialRedirectUris 中每个回调与应用用途、接收方及对应 client type 的关系，确认回调由预期接收方使用，且无明显无关接收方。两个数组均为空时，明确确认该版本未配置 OAuth/OIDC 回调。不能确认接收方或用途时，不得确认通过。 |

人工判断针对审核快照和当次可观察内容，不承诺穷尽所有页面、实际 OAuth 运行成功、远端内容永不变化或所有恶意行为均已排除。系统继续独立执行 Scope requestable、HTTPS/DNS、OAuth 结构及 Developer 暂停门禁；人工勾选不能跳过这些检查。

现有 Version snapshot 没有用途说明正文；这里的“声明”仅指其已有 label、入口、能力、Scope 与回调配置，用途结合实际入口内容判断，不假设已存在额外说明字段，也不以当前可变 Profile 代替提交快照。

Reviewer 不能预勾选、用“全选”代替逐项确认，或在无法观察时猜测通过。不能完成检查时可以保留 PENDING；确认不满足要求并决定拒绝时，REJECT 继续使用有效 reason 和空 confirmedCheckIds，不新增第三种决定或结构化证据系统。

本提案只定义 Version 策略；Profile 策略及其已有检查文本不随同改写。

#### 初始正式策略

新模型首次初始化即写入具有完整定义的 `app-version-review-v3`，与独立的 Profile v1 一起作为当前正式基线。不设计从 v1/v2 旧数据升级、补定义或旧页面过渡；已有实验数据和夹具按新模型重建。版本名沿用已接受的政策内容标识，不为本次模型调整制造同义 v4。

### 策略正式发布与运维读回

本节替代 2026-10-26 发布工作包中的“切换使旧 PENDING 失去决定资格”及配套409恢复验收。保留低频、获批的专用发布 migration，不新增在线 CRUD、政策服务或公网运维 API；Profile 通过 BR-PRF-028 引用同一机制，政策种类相互独立。

#### 主体与必要输入

真实新政策经用户/指定政策责任人批准，由获目标环境部署授权的主体执行受审发布包。Reviewer 权限不授予发布权。包只需明确 kind、唯一 migrationId、预期 fromVersion、全新 toVersion 与不可变完整定义、批准依据及 release 来源；同版本异内容拒绝，版本不得靠字符串排序推断新旧，不为测试制造同义 v4/v2。

#### 原子切换与提交栅栏

每类正常服务时恰好一个 ACTIVE，定义不可变且可按版本读取。发布在同一事务核对 fromVersion/原内容，插入 B、将 A 退休、在原 ACTIVE 文档上完成退休条件写，并记录该专用 migration 的最小成功标识。提交与发布在原 ACTIVE 政策文档上作真实条件写，协议以 [UC004](../use-cases/UC-APP-004-submit-application-version-review.md#策略绑定与提交并发)为准；决定不与发布争抢此栅栏，也不对退休状态施加 ACTIVE 前置。已绑定 A 的 PENDING 在任一胜序下继续按 A 决定。

并发 A→B/A→C 最多一个成功，失败方重读报告基线变化，不能自动改为 B→C。发布不改任何 Review、终态 decision、snapshot、批准资格、运行/发布槽位；不删除/改写旧定义，不重新激活退休版本。发布包或实现校验失败时停止该发布并修复；定义仍可解释且实时门禁满足的旧绑定决定不因全局政策变化被关闭。

#### 最小恢复与读回

专用 migration 使用现有 ledger 保存 migrationId、kind、from/toVersion、定义清单摘要和 appliedAt，与本次切换同事务提交；批准依据及部署身份留在现有发布审计，以 migrationId 关联。不扩展通用 ledger 为政策治理产品，不另建 CHANGE_ID_CONFLICT/BASE_CHANGED 状态机、通用发布 CLI 或 policy-status 服务。

同 migrationId/同内容重复执行只核对原记录；异内容拒绝。unknown commit 先按 ADR004 恢复原事务提交，再读该标识及不可变定义、当前 ACTIVE，不能因退出码不明而换 ID 或重演历史激活。后来已 B→C 时只核对旧 A→B 成功记录，不回拨政策状态。缺标识或事实不一致时停止并人工核查，不能把“无回执”当成回滚成功。readiness/迁移校验输出这一最小只读结果即可，不要求单独建设新运维入口。

#### 设计验收与真实联合证据

分别验证 A 下提交→发布 B→仍按 A 批准/拒绝，B 后新提交与拒绝后重提绑定 B，提交/发布两种胜序、发布重复/回滚/未知结果和历史保留。错误 expectedPolicyVersion 负例只能证明绑定校验，不能冒充真实切换。

组件/事务层可使用明确标记的隔离测试政策 A/B；真实联合验收须有已获批的真实新政策及正式发布准备条件，未具备时标待准备，不为凑测试生成生产版本。政策切换本身不清空旧 attempt 页面确认，也不要求重提。Scope 变化、权限撤销、公开指针等独立冲突继续按各自现行契约恢复。

### API 草图

以下 v2 片段保留历史线格式示例，不代表当前可用于新决定的版本。当前 ACTIVE 基线为 v3；实际命令从 UC030 本次详情取得版本和完整检查定义，按 BR-REV-016/017 确认，不能直接复用已退休示例的 expectedPolicyVersion 或把当前文字套入历史 decision。

```text
POST /applications/{applicationId}/versions/{versionId}/reviews/{reviewId}/decision
Authorization: <authenticated reviewer identity>
```

批准请求：

```json
{
  "outcome": "APPROVE",
  "expectedPolicyVersion": "app-version-review-v2",
  "confirmedCheckIds": [
    "content-policy-reviewed",
    "launch-url-content-reviewed",
    "requested-access-reviewed",
    "oauth-redirects-reviewed"
  ]
}
```

拒绝请求：

```json
{
  "outcome": "REJECT",
  "expectedPolicyVersion": "app-version-review-v2",
  "confirmedCheckIds": [],
  "reason": "应用在未说明用途的情况下请求了用户课表读取权限。"
}
```

成功：`200 OK`，返回完整 Review 和 Version 摘要：

```json
{
  "review": {
    "reviewId": "review-uuid",
    "status": "APPROVED",
    "decision": {
      "outcome": "APPROVED",
      "reviewPolicyVersion": "app-version-review-v2",
      "confirmedCheckIds": [
        "content-policy-reviewed",
        "launch-url-content-reviewed",
        "requested-access-reviewed",
        "oauth-redirects-reviewed"
      ],
      "reason": null,
      "decidedBy": "reviewer-auth-id",
      "decidedAt": "2026-09-15T14:00:00Z",
      "approvalValidation": {
        "scopeCatalogRevision": 18,
        "preflightPolicyVersion": "submit-v1"
      }
    }
  },
  "version": {
    "versionId": "version-uuid",
    "reviewStatus": "APPROVED",
    "revision": 5,
    "updatedBy": "reviewer-auth-id",
    "updatedAt": "2026-09-15T14:00:00Z"
  }
}
```

候选 HTTP 映射：

- 缺少 reviewer 身份：`401 Unauthorized`。
- 缺少权限或存在利益冲突：`403 Forbidden`，使用领域错误码区分。
- 路径关系不存在：`404 Not Found`。
- 已决定、状态冲突或请求政策与绑定不符：`409 Conflict`；绑定/定义损坏为 INTERNAL，不与普通冲突混淆。
- outcome、policy version 格式、checks 或 reason 非法：`422 Unprocessable Content`。
- 批准检查依赖不可用：`503 Service Unavailable`。

### 测试与验收

领域测试：

- PENDING Review 可以且只能决定一次。
- APPROVE 要求全部策略检查项，并规范化 confirmedCheckIds。
- REJECT 要求合法非空 reason，且不接受 confirmedCheckIds。
- 决定对象写入后不可修改。
- Review status 与 decision.outcome 必须一致。

UseCase 测试：

- 缺少 reviewer 权限在访问 Repository 前被拒绝。
- 当前 admin、Version 创建者或 Review 提交者不能审核。
- expectedPolicyVersion 必须等于目标绑定；A→B 不妨碍 A attempt 决定。完整矩阵见本 UC 新语义设计验收。
- APPROVE 重新验证 snapshot scopes 和 launchUrl 并保存验证版本。
- APPROVE 发现当前 admin 或 submittedBy 已暂停时，不调用 ScopeCatalog/LaunchURLSubmissionPolicy，而是使用 System Auth ID 和固定 reason 永久拒绝。
- 暂停状态依赖不可用时 Review 保持 PENDING。
- REJECT 不调用 ScopeCatalog 或 LaunchURLSubmissionPolicy。
- Clock 是 decidedAt 的唯一来源；decidedBy 只能来自可信 reviewer 身份或 Auth 解析的 SYSTEM principal。
- System principal 查询失败时不写决定；成功结果可进程内缓存，失败不得缓存。
- 批准外部检查失败时不调用最终 Decide，Review 保持 PENDING。

Repository 集成测试：

- Review 决定与 Version 状态/revision/审计全部提交或全部回滚。
- 两个 reviewer 并发作出相同或相反决定时最多一个成功。
- 审核与管理员转让并发时，新的利益冲突条件在最终写入生效。
- Review/Version 状态、revision 或 snapshot 内容不一致时拒绝并告警。
- decision 不能被第二次更新。
- 批准不创建或修改任何 publication 槽位。

API 测试：

- APPROVE 和 REJECT 请求映射到同一个决定用例。
- 请求不能指定 decidedBy、decidedAt、approvalValidation 或最终状态。
- 权限、利益冲突、状态冲突、策略变化和字段错误映射正确。
- 重复决定返回冲突，不覆盖第一次结果。

### 已确认的实现边界

- `app.version.review` 的线格式已由 trusted-identity-v1 的 `permissions` claim 定义；
  权限申请、授予、暂停和撤销生命周期仍由后续 Auth Center 用例拥有。Developer Status、
  内部服务身份/allowlist 与 System principal resolve 均已有平台契约；App Center 不读取
  Auth 数据库，也不配置固定 SYSTEM Auth ID。
- 设计阶段核对的旧基线按全局 ACTIVE 工作。2026-11-04 App/API 已完成提交绑定、按绑定决定/查询、新模型初始化及发布事务原语，并通过完整 backend 门禁；真实新政策及正式发布联合证据待准备。2026-10-26 仅为打断待审决定设计的工作不再列为待实现目标。
- reviewer 访问未知自托管页面的 iframe/隔离浏览环境属于后续前端与安全运行环境，不属于本后端核心工作包，也不在当前注入 rpc-bridge。
- 批准时若当前 admin 或 submittedBy 已暂停，使用注入的 System Auth ID 和固定 reason 将 PENDING Review 与 SUBMITTED Version 原子迁移为 REJECTED。

### 新模型初始化与运行门禁

本节由 BR-REV-016 拥有，Profile 的 BR-PRF-028 引用同一原则。设计阶段只读核对的是 App `5b42ed7`、API `6fea3db`；当时尚无提交政策绑定，实施进度见本 UC 变更记录。用户明确当前未上线，因此采用统一的新模型，不承接旧数据库、旧审核记录或旧接口。

#### 初始数据与约束

首次初始化建立新模型的 policy、Review 与 validator。Version 使用已接受的 v3 完整定义，Profile 使用 BR-PRF-028 的 v1 完整定义；两者独立保存。所有 Review 无论 PENDING、APPROVED 或 REJECTED，都必须具有在成功提交时写入的 `policyBinding { version }`，终态 decision 的政策版本必须与绑定一致。

不回填既有 PENDING，不从旧 decision 推断提交政策，不提供 ID-only 历史分支或新旧数据双读。测试库、样例数据及夹具按新模型重新创建；本轮只修改设计，没有重建或清空任何数据库。

完整政策定义直接随本类 policy 保存，均包含 id/title/description；不为旧 Profile v1 设计补充记录或 sidecar 集合。缺绑定、定义不完整、引用不存在或 decision 版本不一致都是数据不变量异常，失败关闭；不存在兼容性只读降级。

新模型运行以后，A 下已绑定的记录在发布 B 后继续使用 A，A 的完整定义随业务历史保留。这是新模型自身的审核规则，不是对上线前旧实现的兼容。已有合法终态不重写，未来发布仍遵循前述原子切换及必要恢复约束。

#### 独立实时门禁

| 边界 | 本次绑定后的行为 |
| --- | --- |
| 人工审核政策、检查定义、提交内容 | 使用本次绑定版本和 snapshot；B 增加人工检查不强加到 A attempt |
| Reviewer 身份、accountStatus、精确权限、利益冲突 | 沿用本次请求可信身份及既有短期凭证/撤销窗口，本地事实最终事务复查；不把提交身份当 Reviewer 权限 |
| Version 批准的 admin/submittedBy 账号和 Developer 资格 | 继续按 BR-APP-011 与 BR-REV-018 的现行检查和 SYSTEM 自动拒绝/依赖失败语义 |
| Profile 决定 | 保留 BR-PRF-023–032 的现行门禁，不增加原本没有的 Auth Developer/Scope/DNS 调用 |
| Application 生命周期与平台暂停 | ACTIVE 是可决定前提；CLOSING/CLOSED 拒绝，SUSPENDED 继续允许审核修复 |
| Scope、URL/DNS、OAuth 技术安全复检 | Version 批准按当前独立契约，记录实际 catalog/preflight 版本，保留 Scope 已有 TTL/实例/在途窗口 |
| Profile 内容校验、公开指针 | 继续按现行字段安全规则及指针 CAS |
| 发布/运行 | 沿既有资格与运行门禁；不因审核政策退休本身撤销旧批准或改变发布资格 |

被冻结的是人工审核定义，preflightPolicyVersion、Scope Catalog 和共享安全校验不属于人工政策。若发布同时改人工规则与技术安全校验，分开版本化并按各自授权评审；不能把新人工检查藏进实时校验，迫使旧 attempt 补审。本次不设计存量整改、期限或复审流程。

#### 新语义设计验收

Version 和 Profile 各覆盖：A 下成功提交→发布 B→A attempt 仍按 A 批准/拒绝；B 后新提交绑定 B；拒绝后重提绑定 B；提交/发布两个胜序及重试归属；错误 expectedPolicyVersion 无法决定目标 attempt；政策退休不改页面确认、终态或运行资格。权限/账号/资格、Scope、关闭和公开指针等实时门禁继续生效，SUSPENDED 仍可审核。

初始化与协议测试只创建完整的新模型数据，覆盖缺绑定/坏定义/错版本的失败关闭、统一字段与严格解码；不编写旧数据升级、旧客户端、新旧形状双读或维护切换验收。以上仍为待实施验收设计，不是本轮已运行的业务测试。

### 脚本 Scope 与内容授权待审增量

本节为 2026-11-18 的 `PROPOSED` 增量，等待本轮整体验收。来源同步与内容授权见 [UC053](../use-cases/UC-APP-053-synchronize-script-scope-source.md)。

批准前核对所有精确脚本声明的获批事实，包含 optional，并核对 UC053 的资源与内容登记确认。任一待审或拒绝不能批准应用，optional 不豁免依赖审核。未确认时保留 PENDING Review，返回可重试依赖未就绪；拒绝和资格自动拒绝仍沿原规则。

批准 Scope 证据改为按项 name/revision。脚本的受审声明资格与运行可用性分别核对，未发布或暂停不因 sourceAvailable=false 自动阻断审核。用户在实际应用使用时同意所需内容，Reviewer 不代用户授权。

## 业务规则（UC-APP-005 权威正文）

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-010 -->
### BR-REV-010：Reviewer 权限

Auth 是 reviewer 权限的权威来源。入口层验证身份和权限声明，UseCase 只接收可信 ReviewerIdentity。

本轮只有一个原子权限：`app.version.review`。查看审核队列是否也需要该权限由 Query 设计决定；批准、拒绝、撤销和发布不能因为一个笼统 `is_admin` 自动互相授权。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-011 -->
### BR-REV-011：利益冲突

以下任何条件成立都不能作出决定：

- reviewer.authId 等于 Application 当前 adminId。
- reviewer.authId 等于 ApplicationVersion.createdBy。
- reviewer.authId 等于 ApplicationReview.submittedBy。

检查必须在最终事务中基于当前 Application 管理员重新执行。未来加入 collaborators 后，是否把 collaborator 也视为利益冲突，需要由对应成员用例扩展本规则。

不提供隐藏的超级管理员绕过；紧急处置应使用独立、可审计的 revoke/下架用例。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-012 -->
### BR-REV-012：一次性决定

- 只有 status=`PENDING` 且 decision=null 的 Review 可以决定。
- 一个 Review 只允许写入一次 decision。
- 决定成功后不能原地修改 outcome、reason、检查项、审核人或时间。
- 两个 reviewer 并发决定时最多一个成功。

网络超时后客户端应查询 Review；重复 POST 不创建新决定，也不覆盖已有决定。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-013 -->
### BR-REV-013：状态一致性

合法迁移只有：

```text
ApplicationReview: PENDING -> APPROVED
ApplicationVersion: SUBMITTED -> APPROVED

ApplicationReview: PENDING -> REJECTED
ApplicationVersion: SUBMITTED -> REJECTED
```

Review 和 Version 的结果必须相同。Version 内容必须等于 snapshot，且决定前 Version.revision 必须为 `sourceVersionRevision + 1`。不满足表示出现绕过用例的写入或数据损坏，应中止并告警，不能尝试自动修复。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-014 -->
### BR-REV-014：Version revision 与审计

决定成功后 Version.revision 原子增加 1，updatedBy 记录 decision.decidedBy，updatedAt 等于 decision.decidedAt。人工决定的 decidedBy 是 reviewer authId；暂停触发的自动拒绝使用注入的 System Auth ID。

createdBy、createdAt、submittedBy 和 submittedAt 都不因审核决定改变。审核人和审核时间属于 ApplicationReview.decision。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-015 -->
### BR-REV-015：拒绝理由

- REJECT 必须提供 reason。
- reason 为 1–2000 个 Unicode code point。
- 不允许首尾 Unicode whitespace，不允许 Unicode `Cc` 控制字符。
- 校验通过后原样保存，不接受纯 whitespace。
- APPROVE 可以省略 reason；提供时遵循相同格式。

暂停检查触发的 System 自动拒绝不使用请求中的 reason，只使用本用例规定的固定文本。

拒绝理由是给开发者和审计人员阅读的纯文本，不允许 HTML。敏感数据和内部安全细节的书写规范属于 reviewer 操作政策。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-016 -->
### BR-REV-016：版本化审核策略

每次成功提交在 Review.policyBinding 固定一份正式政策，参见 [UC004 BR-REV-004/009](../use-cases/UC-APP-004-submit-application-version-review.md#br-rev-004)。Reviewer 的 expectedPolicyVersion 必须等于目标 attempt 的绑定版本，而不是决定时的最新版本；decision.reviewPolicyVersion 保存相同版本。App 拥有 VersionReviewPolicy 的不可变 version、requiredChecks（id/title/description）和独立的 ACTIVE/RETIRED 选择状态，版本为 1–50 ASCII `[A-Za-z0-9._-]`。

ACTIVE 仅表示供新提交选择；RETIRED 仍允许已有绑定 attempt 批准或拒绝，并用于解释历史。两类政策独立维护且历史不可删除或原地改义。新政策不自动产生补审、撤销批准、整改期限或运行/发布状态变化。正式发布见下文；不增加在线政策 CRUD 或独立政策服务。

本次替代原“退休后不能作新决定”和“决定必须使用当前唯一 ACTIVE”的规则。当前尚未上线，本方案不接收无绑定的旧模型记录；所有 PENDING 和终态均从提交时获得真实绑定。策略完整定义的缺失与存储错误失败关闭，不能通过当前策略替补绑定。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-017 -->
### BR-REV-017：批准检查确认

- confirmedCheckIds 在业务上是集合；输入重复直接拒绝。
- APPROVE 时，每个 ID 必须存在于本次 attempt 绑定的策略，并包含该策略针对 snapshot 要求的全部检查。
- 校验后按 Unicode code point 字典序保存。
- REJECT 时 confirmedCheckIds 必须是空数组；失败事实写入 reason，不伪装成批准确认。

confirmedCheckIds 表示 reviewer 明确确认已经完成策略要求，不表示系统自动证明网页安全。需要结构化 PASS/FAIL 证据时，再由真实审核流程引入 ReviewCheckResult，而不是现在保存任意 JSON。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-018 -->
### BR-REV-018：批准时重新验证

APPROVE 必须针对 ApplicationReview.snapshot 重新执行：

- DeveloperReviewEligibilityChecker 对当前 adminId 与 Review.submittedBy 的暂停检查。
- ScopeCatalog requestable 检查。
- LaunchURLSubmissionPolicy 公网 HTTPS 与 DNS 地址策略检查。
- BR-VER-018 的 OAuth 回调双数组结构、规范 URL 与安全限制检查。

使用 snapshot 而不是当前 Version 拼装输入。通过后把 catalog revision 和 URL policy version 写入 decision.approvalValidation。审核政策绑定不冻结这些依赖：Scope 仍按当前 requestable 与既有 TTL/实例窗口判断；URL/DNS、OAuth 结构按现行技术安全规则复检，preflightPolicyVersion 是独立技术策略版本。审核正文不能借冻结豁免这些规则。

REJECT 不执行这些外部检查，避免 Auth 或 DNS 故障阻止 reviewer 记录拒绝事实。Auth 在 consent/token 路径仍拥有最终授权决定。

暂停检查在业务上是批准门禁：任一主体已暂停时，不返回普通校验错误，而是使用 System Auth ID 将 Review 与 Version 原子迁移为 REJECTED。依赖不可用时不能假设已暂停，Review 保持 PENDING。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-019 -->
### BR-REV-019：审核与发布分离

APPROVED Version 只是后续 ApplicationPublication 可以引用的候选。政策 A 退休、B 激活不使 A 的合法批准自动失效；后续发布/运行仍执行其已有实时门禁，不单因审核政策不是当前 ACTIVE 拒绝。审核决定不得：

- 自动修改 test/grey/stable 槽位。
- 自动生成 OAuth client 或密钥。
- 自动向普通用户目录公开。

发布必须由独立用例产生新的权限检查、发布记录和历史。

<!-- 权威位置: use-cases/UC-APP-005-decide-application-version-review.md#br-rev-020 -->
### BR-REV-020：弱内容保证

reviewer 实际观察的是某个时间点 launchUrl 返回的自托管内容，而 snapshot 只能冻结 URL 与权限声明。decision 记录审核人、时间、策略和确认项，但不是远端字节的密码学证明。

因此 APPROVED 的准确语义是“该 snapshot 按记录的策略被 reviewer 接受”，不是“这个 URL 永远安全”。内容撤换检测、摘要、平台托管和紧急撤销属于后续能力。

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-APP-025`

<!-- 权威位置: use-cases/UC-APP-025-coordinate-account-owner-exit.md#br-app-011 -->
### BR-APP-011：退出与终止状态的消费

USER JWS 的 WITHDRAWN 是合法身份状态：开发者写入口仍仅允许 APPROVED，普通功能和独立 reviewer 权限不因枚举出现而整体验签失败。

Auth UC002 增加账号状态投影。版本审核批准检查明确区分角色：当前 admin 必须 accountStatus=ACTIVE 且 developerStatus=APPROVED；历史 submittedBy 为 WITHDRAWN 或 CLOSED 不因主动退出本身否定不可变提交，历史提交者 SUSPENDED 或 DISABLED 仍阻止批准。同一人兼任 owner/submitter 时取更严格的 owner 条件。任何未知、损坏或查询故障保持 PENDING，不能作为自动拒绝的证据。

权威状态明确不满足门禁时，沿 UC005 SYSTEM 自动 REJECT 流程，固定文本“当前应用管理员或审核提交者不满足账号与开发者资格要求，待处理审核已由系统自动拒绝。”；不改变已完成的决定。UC005 port 改为显式传入 currentAdminId/submittedBy 的批准资格检查，不能靠数组顺序猜角色。

### 来自 `UC-APP-016`

<!-- 权威位置: use-cases/UC-APP-016-decide-application-profile-revision-review.md#br-prf-023 -->
### BR-PRF-023：Reviewer 权限与利益冲突

决定者必须具有 Auth 授予的 `app.profile.review` 权限，并且 authId 不等于：

- Application 当前 adminId；
- ApplicationProfileRevision.createdBy；
- ApplicationProfileReview.submittedBy。

Reviewer 权限只从本次请求的可信 ReviewerIdentity 读取；当前 admin 等 App Center 本地事实在最终原子写入时重新确认。`app.version.review` 不隐式授予资料审核权限，通用 `is_admin` 也不构成绕过。

<!-- 权威位置: use-cases/UC-APP-016-decide-application-profile-revision-review.md#br-prf-028 -->
### BR-PRF-028：版本化资料审核策略

Reviewer 提交自己实际阅读的 expectedPolicyVersion。App Center 拥有不可变、可按版本读取的 ProfileReviewPolicy：

```text
ProfileReviewPolicy {
  version
  requiredChecks: []ReviewCheckDefinition { id, title, description }
  status: ACTIVE | RETIRED
}
```

APPROVE 时 confirmedCheckIds 使用集合语义，并完整覆盖策略对 snapshot 要求的检查；REJECT 时 confirmedCheckIds 为空。policyBinding 在 UC015 提交时固定；expectedPolicyVersion 必须与它一致，decision.policyVersion 保存该值。历史政策保留；RETIRED 只禁止新提交选择，仍允许已绑定 PENDING 作新决定。

首版策略由 App Center migration 写入：version=`app-profile-review-v1`、status=`ACTIVE`，固定要求以下两项：

- `content-policy-reviewed`：Reviewer 已检查名称、描述符合内容规范。
- `icon-content-reviewed`：Reviewer 已检查图标内容合规；icon 为空时明确确认不适用，仍提交该检查项。

本次 v1 初始完整定义逐字承载上述已接受解释，标题仅用于展示，不新增政策义务：

| ID | 标题 | description 原文 |
| --- | --- | --- |
| `content-policy-reviewed` | 资料内容规范 | Reviewer 已检查名称、描述符合内容规范。 |
| `icon-content-reviewed` | 图标内容合规 | Reviewer 已检查图标内容合规；icon 为空时明确确认不适用，仍提交该检查项。 |

Profile 的完整定义直接保存在 ProfileReviewPolicy 中，首次初始化就完整写入；与 Version 一样按 version 稳定读取，不建立旧数据补充记录。以后新增政策使用新版本并保留新模型产生的完整历史。

策略内容不可原地修改；变更检查项或其含义使用新 version，历史定义保留。同版本已有不同定义时 migration 失败，不覆盖。不提供在线策略管理 API；Reviewer 使用 UC031 的 reviewPolicy 读取该次绑定定义，审核详情字段统一为 reviewPolicy，不再输出 currentPolicy。confirmedCheckIds 不接受重复、未知或缺失项，持久化按 ID 排序；REJECT 必须为空。

Profile 以独立 policyKind=PROFILE 引用 [UC005 正式发布流程](../use-cases/UC-APP-005-decide-application-version-review.md#策略正式发布与运维读回)，提交和发布在 PROFILE 政策文档上串行；最终决定只读取目标绑定和不可变定义，不与政策退休争抢 ACTIVE 写栅栏。政策变化不清空既有确认、不重提、不改终态，也不创建补审或整改状态。

所有提交与 Reviewer 详情均要求完整绑定定义；按 [UC005 新模型初始化](../use-cases/UC-APP-005-decide-application-version-review.md#新模型初始化与运行门禁)直接建立 Profile v1，不支持旧 ID-only policy、补定义迁移或旧记录读取。其它新政策正文另审，不为接口调整制造 v2。

### 来自 `UC-APP-004`

<!-- 权威位置: use-cases/UC-APP-004-submit-application-version-review.md#br-rev-004 -->
### BR-REV-004：审核快照

ApplicationReview.snapshot 必须复制以下规范化字段：

```text
versionLabel
launchUrl
rpcApiMinVersion
rpcApiMaxVersionExclusive
requiredCapabilities
requiredScopes
optionalScopes
oauthRedirects
```

snapshot 创建后不可修改。Application.name 和独立的 ApplicationProfileRevision 不进入本次版本审核快照；公开目录资料由其自身的 revision 审核流程负责。

审核记录的 status 和后续决策审计可以发生一次受控状态迁移，但这不允许改写 snapshot、policyBinding、sourceVersionRevision、submittedBy 或 submittedAt。policyBinding.version 指向本次提交绑定的不可变正式检查定义；与内容 snapshot 一起冻结。

### 来自 `UC-APP-048`

<!-- 权威位置: use-cases/UC-APP-048-manage-application-script-dependencies.md#br-sdp-004 -->
### BR-SDP-004：批准前的全部脚本获批条件

在保留 UC005 所有身份、利益冲突、政策、Scope、管理员与提交者资格等检查的基础上，只有全部精确依赖具有匹配的 ScriptReview APPROVED 终态，才可批准应用。原文/摘要/引用关系缺失或损坏失败关闭，客户端 confirmedCheckIds 不能代替后端核对。

任一 SUBMITTED 则返回 ScriptDependencyPending 并保持原审核；任一 REJECTED 则返回 ScriptDependencyRejected 并等待/触发已存在的可靠级联，不得批准。该 gate 不妨碍现行资格规则先作合法系统拒绝，也不禁止 Reviewer 按原规则人工拒绝。脚本已批准但未发布或暂停不阻止应用人工审核，实际发布/运行由 UC047 校验。

应用批准记录保存实际依据的脚本审核决定 ID、versionId 和 digest。没有脚本的应用继续通过全部原有条件，不新增伪检查项，也不改变 App 已绑定政策的正式检查文本。

### 来自 `UC-APP-002`

<!-- 权威位置: use-cases/UC-APP-002-create-application-version.md#br-ver-018 -->
### BR-VER-018：版本化 OAuth 回调

`oauthRedirects` 是受审核的版本内容，不属于 client registration，也不从 launchUrl 推导：

```text
OAuthRedirectConfiguration {
  pkceRedirectUris: []RedirectURI
  confidentialRedirectUris: []RedirectURI
}
```

- 两个数组都必须存在且非 null，各包含 0–10 个不重复 URI。空数组表示该 Version 不为对应 client type 提供 OAuth/OIDC 回调。
- 两个数组之间也不得重复；同一个回调不能同时声称由 PUBLIC PKCE 和 CONFIDENTIAL secret client 使用。
- URI 必须是绝对 HTTPS URL，最多 2048 UTF-8 bytes；禁止 userinfo、fragment、wildcard、IP literal、localhost，以及 [BR-REV-007](../use-cases/UC-APP-004-submit-application-version-review.md#br-rev-007) 固定的 IANA `2026-05-22` special-use 域名或其子域。
- 禁止预占 OAuth/OIDC 响应参数 `code/state/iss/error/error_description/error_uri`。
- hostname 使用 non-transitional UTS #46 Lookup 转为小写 ASCII A-label；输入必须已经是规范表示，不静默改写。同一数组可以包含多个 hostname，以支持受审核的环境切换和域名迁移。
- callback hostname、path、query 和 port 可以不同；运行时始终做完整字符串精确匹配，不做前缀匹配。客户端必须控制回调处理，App Center 不向回调地址发起探测请求。
- 两个数组分别按 Unicode code point 排序。输入顺序不表达业务含义。

`ApplicationVersionOAuthConfig` 使用独立 collection 保存，但它是 Version 的依附实体：创建、编辑与 Version 使用同一事务和 revision，不能独立修改或删除。client identity 可以在 Version 前后独立登记；发布时检查目标渠道对应 registration/credential 的存在性，运行时按 client 固定渠道和 type 组合。Version 不保存 sector；sector 由 Auth 按 Application 管理，redirect hostname 变化不重建 clientId 或 sector。

## 架构决定（仅本次需要的章节）

### ADR-001：Scope Catalog 权威来源与缓存（`ACCEPTED`）

#### 权威来源

Auth 是 Scope Catalog 唯一权威来源。Auth 提供可读取完整快照的内部接口：

```text
ScopeCatalogSnapshot {
  revision: int64
  scopes: []ScopeDefinition
  generatedAt: Instant
}
```

revision 必须在 Auth 内单调递增。提供方行为由 [UC-AUTH-001](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md) 定义；跨服务 `ScopeDefinition` 首版投影和 gRPC 方法由 [Auth Scope Catalog v1 契约](../../platform/contracts/auth-scope-catalog-v1.md) 定义。

ScopeCatalog adapter 在完成校验时一并返回所使用的 snapshot revision。创建和修改草稿可以忽略它；UC-APP-004 将它写入 ApplicationReview，用于说明提交时依据的 Auth 目录版本。

#### 第一阶段缓存

App Center 的 ScopeCatalog adapter 使用每进程 read-through cache：

- TTL 由 `APP_CENTER_SCOPE_CATALOG_CACHE_TTL` 使用 Go duration 文本配置，未设置时默认 `5m`；显式值为空、无法解析、为零或负数时进程组装失败，不静默回退。
- 进程启动或 cache miss 时同步读取 Auth 快照。
- TTL 内直接使用缓存快照。
- TTL 到期时同步刷新；使用 singleflight 合并同一时刻的刷新请求。
- 刷新失败时不使用过期快照创建版本，返回 `ScopeCatalogUnavailable`。
- Auth revision 发生回退时视为不可用并 fail closed，避免用较旧快照覆盖进程已经观察到的较新事实。
- 不为此单独引入 Redis。

这是有界缓存，不是 App Center 自己的 Scope Catalog。缓存内容不能被 App Center 管理接口修改。

环境变量只由 config/composition boundary 读取；Cache adapter 通过构造参数接收已经校验的 TTL、Clock 与 snapshot source，不直接读取进程环境。真实 Auth transport 必须实现共享 gRPC 契约；测试可以使用实现同一生成接口的 Auth Server 或 port fake，不得在生产代码中硬编码目录。

#### 多阶段校验

- 创建 DRAFT：使用上述有界缓存，尽早发现无效 scope。
- 提交审核：重新确认 scope 仍允许新版本申请。
- reviewer 批准：再次确认 snapshot 中的全部 scope，并把所用 catalog revision 写入 decision.approvalValidation；详见 UC-APP-005。
- 放入发布槽位：再次确认 approved snapshot 中的 scope，并把所用 catalog revision 写入 PublicationHistory；UC-APP-007 首先应用于 test 槽位。
- consent/token/用户数据读取：Auth 必须以自己的当前规则做最终授权，不能相信 App Center 过去的校验结果。

Scope 启用状态和兼容投影按 [UC-AUTH-001 / BR-SCP-004](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004) 执行：App 继续消费 requestable，Auth 自己在 OAuth 运行阶段检查当前 enabled。缓存仍可能在 TTL 内使管理操作按旧目录通过；这些结果不保证后续 OAuth 可用，也不阻止 Auth 排除已停用 scope。App 不新增独立 runtimeEnabled 状态或同步修改已批准 snapshot。

因此短暂缓存不构成实际用户授权依据。

#### 脚本 Scope 与内容授权待审增量

本节为 PROPOSED，替代范围是完整目录快照、全目录 revision 审计及全量缓存依赖。Auth 提供方见 [UC001 增量](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)，App 来源和内容授权见 [UC053](../use-cases/UC-APP-053-synchronize-script-scope-source.md)。

ScopeCatalog 按精确名称批读，每批最多 32 个名称，成功结果覆盖每个请求项且在同一次 Auth snapshot 中读取，每项有独立 revision。目录总容量解除 32 项限制，单应用总 Scope 32、批预算 32、脚本引用 16 分别执行。故障整批失败，不能截断完整目录、把错误当缺项或自动加入额外名称。

校验证据采用逐项 scopeValidation，保存本次 name/revision 及必要状态，不能取不同项最大 revision 冒充目录版本。创建、编辑、提交、批准和发布的接口/审计统一转为逐项证据，旧全目录字段不作为新契约的兼容分支。

缓存按名称及单项 revision 保存并沿用 TTL，有限容量与淘汰防止目录增长形成无限缓存。singleflight 合并同项/相同请求，冷项不触发全目录加载。缺项和停用不得永久缓存，同项 revision 回退或相同 revision 异内容失败关闭。自身来源 ACK 后使对应缓存失效，需要当前来源确认的操作重读并核对该来源版本。

允许待审精确脚本的声明准备、Auth 平台停用和运行内容授权分别按 UC053 核对。App 缓存不作为用户授权证明。来源通过本地事务待办与内部 native gRPC 同步，RESOURCE_STATE 与 CONTENT_REGISTRATION 的版本、操作及确认分别按聚合处理；来源请求不携带 Auth expectedRevision，Auth 只合并 App-owned 字段。管理员仍用单项 expectedRevision，平台停用不能被来源回写覆盖。

### ADR-004：MongoDB 事务与 Schema 管理（`ACCEPTED`）

#### 政策发布回执与恢复

2026-11-03 用户确认业务改为提交时固定政策；对应 UC004/005/015/016/030/031 修订已于 2026-11-04 ACCEPTED。本 ADR 的通用本地事务、显式迁移、重试与历史保护规范保持 ACCEPTED；本节撤下 2026-10-26 仅服务于“退休打断决定”的工程要求，具体业务方案由已接受 UC 拥有，用户已授权本次实施。

- 新提交与政策发布的一致性方案引用 [UC004 策略绑定与提交并发](../use-cases/UC-APP-004-submit-application-version-review.md#策略绑定与提交并发)。关键原子保护对象从“退休与决定”移到“政策选择与新提交”；决定不为退休写全局政策栅栏。
- 专用发布 migration 的最小同事务标识、清单核对与 unknown commit 恢复，引用 [UC005 正式发布与运维读回](../use-cases/UC-APP-005-decide-application-version-review.md#策略正式发布与运维读回)。首次初始化按新模型建立账本；通用 apply 后记账不能单独证明未来政策切换原子成功，需在专用实现时验证衔接。
- 不再要求为此建设通用政策发布 CLI、policy-status 服务或扩展整套治理回执状态机；仍以现有受控迁移/发布审计承载最小恢复证据。不把不同 migration 的重入当作历史重新激活。
- 用户确认尚未上线，按 [UC005 新模型初始化](../use-cases/UC-APP-005-decide-application-version-review.md#新模型初始化与运行门禁)建立完整数据与夹具；删除旧记录过渡、分批回填、维护窗口及新旧版本双读方案。本轮没有执行数据库操作。
- 技术验收围绕提交/发布两个胜序、同 ID 重入、未知提交、无部分绑定和不可变历史；旧“切换先提交则旧决定409”不再是目标。正式联合验收仍不能直接改库或制造同义生产政策。

### ADR-006：Proto v1 与独立 API 仓库协作（`ACCEPTED`）

#### 决定

新协议在 API 仓库使用独立命名空间和目录：

```text
app_center/v1/...
package app_center.v1.<capability>
```

`v1` 只表示共享协议命名空间，不进入 App Center 的领域 package、collection 名或业务身份。Schema revision 由 migration ledger 中的 `0001`、`0002` 等迁移 ID 管理，collection 名保持无版本的业务命名。

Proto 源文件继续由独立 API 仓库拥有。App Center 服务仓库固定引用一个明确的 API repository revision；不得依赖浮动分支或在服务仓库手工维护生成代码的私有修改。

协作顺序为：

1. Domain 与 UseCase 通过自己的 Command/Result 类型稳定业务行为。
2. 在 API 仓库增加或修改 v1 Proto、error reason 和生成配置。
3. 生成代码并在 API 仓库通过检查后提交。
4. App Center 更新固定 revision。
5. Transport adapter 显式完成 Proto 与 UseCase 类型转换。
6. 两个仓库分别使用各自可审查的 commit。

Proto 不直接复用 Domain struct，也不把生成 message 传入 Domain。字段 presence、oneof、timestamp、enum unknown value 和 transport validation 在 adapter 边界处理。

#### 协议演进

即使系统尚未上线，已提交到共享 API 仓库的 v1 字段编号也保持稳定：

- 不重用删除字段的编号或名称，使用 `reserved`。
- enum 保留明确的 `UNSPECIFIED = 0`，业务上不接受时由 adapter 拒绝。
- 不把数据库内部字段、comparison key、技术计数器或 secret 暴露为公共字段。
- 写请求不接受可信身份、服务端状态和审计字段。
- 分页 cursor 是不透明 bytes/string，不承诺内部编码。
- Error reason 与 [ADR-005](../adr/ADR-005-domain-errors-and-transport-mapping.md) 的稳定业务 code 对齐。

HTTP annotation 和 gRPC service 共享同一 Proto 语义。HTTP API 使用 [ADR-005](../adr/ADR-005-domain-errors-and-transport-mapping.md) 定义的标准状态映射。

#### 子模块与构建

如果服务仓库继续使用 Git submodule：

- submodule pointer 必须指向已经推送且 CI 可获取的 API commit；
- 服务变更不得引用只存在于本地的 API commit；
- CI 验证 submodule 已初始化且工作树干净；
- Proto 生成命令和工具版本应可重复。

未来可以把生成代码改为版本化 Go module，但需要新的 ADR；本决定不在首次实现中同时改变 API 所有权和分发机制。

## 平台共享契约（按 spec 显式抽取）

> 这些是 `docs/` 根下的跨系统共享设计输入，**不进入工程基线**；只有本 spec 显式选择的章节才被抽取。
> 与源文件冲突时，仍以 §溯源 中列出的源文件为准。

### `platform/contracts/app-center-api-routing.md`：App Center API 路由 v1 契约

#### 路由映射

App Center 的每个 HTTP 资源在 Proto 内部使用的路径**不含服务前缀**。Gateway 为外部请求增加且只增加一个服务前缀 `/app-center`。

首个正式资源 CreateApplication 的映射是：

| 层 | 方法与路径 | 说明 |
| --- | --- | --- |
| 外部（客户端 → Gateway） | `POST /app-center/v1/applications` | 客户端唯一可见的地址；`app-center` 是服务前缀 |
| Gateway | 剥离前缀 `/app-center` | 只做前缀剥离，不重写其余路径 |
| 内部（Gateway → App Center） | `POST /v1/applications` | Proto `google.api.http` annotation 声明的路径；请求体 `body: "*"` |
| gRPC | `/app_center.v1.application.Application/CreateApplication` | proto package `app_center.v1.application`，service `Application`，rpc `CreateApplication` |

UC-APP-005 审核决定命令遵循同一映射规则：

| 层 | 方法与路径 |
| --- | --- |
| 外部（客户端 → Gateway） | `POST /app-center/v1/applications/{application_id}/versions/{version_id}/reviews/{review_id}/decision` |
| Gateway | 只剥离前缀 `/app-center` |
| 内部（Gateway → App Center） | `POST /v1/applications/{application_id}/versions/{version_id}/reviews/{review_id}/decision` |
| gRPC | `/app_center.v1.application_review.ApplicationReview/DecideApplicationVersionReview` |

规则：

- Gateway 必须按**服务名到前缀**的映射表工作，不得把 `/app-center` 硬编码进业务路径，也不得同时改写内部资源路径。
- 前缀剥离后必须保留查询串与请求体。
- 内部路径与 gRPC full method 由 Proto 定义，App Center 的 HTTP 路由注册必须与 Proto annotation 一致；两者不得各写一份。
- 写请求只通过请求体传递资源字段；可信身份只通过 [trusted-identity-v1](../../platform/contracts/trusted-identity-v1.md) 定义的 `x-iwut-identity` 传递，路径或 query 不承载身份。
- 未匹配的服务前缀或缺少前缀的外部请求由 Gateway 拒绝，不转发给 App Center。

#### gRPC-Web 终止

- gRPC-Web 在 **Traefik** 终止，不进入 App Center 进程。
- App Center 后端只暴露**原生 gRPC**；不嵌入 `grpc-web` wrapper，也不注册 gRPC-Web 专用的 HTTP handler。
- 浏览器流量由 Traefik 完成 gRPC-Web ⇄ gRPC 转换后，以原生 gRPC 到达 App Center；身份键仍为 metadata `x-iwut-identity`。
- 因此 App Center 不为 gRPC-Web 增加 CORS、content-type 或协议转换配置；这些属于 Traefik。

#### 契约测试要求

外部到内部的映射必须由**自动化契约测试**机械验证，不能只靠文档。测试至少断言：

1. Proto HTTP annotation 的内部路径等于 `POST /v1/applications`。
2. 外部路径等于服务前缀 `/app-center` 加内部路径，即 `POST /app-center/v1/applications`。
3. 前缀映射只剥离 `/app-center`，得到的内部路径与第 1 项一致。
4. gRPC full method 等于 `/app_center.v1.application.Application/CreateApplication`。
5. 写请求 message 只包含 `name`，不包含身份字段（`authId`、`developer_status`）、服务端字段（`id`、`adminId`、`createdAt`）或持久化技术字段。
6. 响应 message 不包含 `nameKey`、`nextVersionSequence`、`nextProfileRevisionSequence` 或其它内部技术字段。
7. 审核决定的外部/内部路径与上述 UC-APP-005 映射精确一致，gRPC full method 使用同一生成 service。
8. UC-APP-005 审核决定 request body 只包含 `outcome`、`expected_policy_version`、`confirmed_check_ids`、`reason`，不包含 `auth_id`、`permissions`、`developer_status`、`decided_by`、`decided_at`、`approval_validation` 或最终状态。

外部路径可以作为 contract constant / fixture 存在于测试中，但它必须与内部路径、前缀和 gRPC method 在同一测试里被自动验证，任何一侧漂移都必须让测试失败。

### `platform/contracts/auth-developer-status-v1.md`：Auth Developer Status v1 跨服务契约

#### gRPC 方法

```text
/auth_center.v1.developer_status.DeveloperStatusDirectory/BatchGetDeveloperStatuses
```

```proto
service DeveloperStatusDirectory {
  rpc BatchGetDeveloperStatuses(BatchGetDeveloperStatusesRequest)
      returns (BatchGetDeveloperStatusesResponse);
}

message BatchGetDeveloperStatusesRequest {
  repeated string auth_ids = 1;
}

message BatchGetDeveloperStatusesResponse {
  repeated DeveloperStatusEntry entries = 1;
}

message DeveloperStatusEntry {
  string auth_id = 1;
  DeveloperStatus developer_status = 2;
  AccountStatus account_status = 3;
}

enum DeveloperStatus {
  DEVELOPER_STATUS_UNSPECIFIED = 0;
  DEVELOPER_STATUS_PENDING = 1;
  DEVELOPER_STATUS_APPROVED = 2;
  DEVELOPER_STATUS_REJECTED = 3;
  DEVELOPER_STATUS_SUSPENDED = 4;
  DEVELOPER_STATUS_WITHDRAWN = 5;
}
```

AccountStatus 固定 0=UNSPECIFIED（成功非法）,1=ACTIVE,2=DISABLED,3=CLOSED。CLOSED 是合法 USER 墓碑，仅此状态下 developer_status 必须 UNSPECIFIED；ACTIVE/DISABLED 仍要求明确 Developer 枚举，普通 null Developer 保持 NOT_FOUND。

该方法没有 `google.api.http` annotation，不经 Gateway 暴露，也不提供 gRPC-Web。

#### 完整批量语义

- 请求包含 `1..100` 个唯一 Auth ID。
- 成功响应 entries 数量与请求相同，顺序一致，auth_id 逐项相等。
- `DEVELOPER_STATUS_UNSPECIFIED` 仅在 account_status=CLOSED 的合法终止墓碑响应中允许。
- 任一主体未知或状态无法读取时整个 RPC 失败，不返回部分 entries。
- 请求和响应只包含 opaque authId、账号状态与 Developer 状态，不投影用户资料。

#### 调用方身份

调用必须携带 [trusted-service-identity-v1](../../platform/contracts/trusted-service-identity-v1.md) 定义的可验证
内部服务身份。Auth Center 在验签后按固定 full method → `auth.developer-status.read`
映射检查 caller 注册表；测试 server 不能被当作生产无认证入口。

#### 错误边界

| 情况 | gRPC code | 稳定 reason |
| --- | --- | --- |
| 身份缺失或无效 | `UNAUTHENTICATED` | `ERROR_REASON_SERVICE_IDENTITY_REQUIRED` / `ERROR_REASON_INVALID_SERVICE_IDENTITY` |
| 身份有效但无读取权限 | `PERMISSION_DENIED` | `ERROR_REASON_DEVELOPER_STATUS_READ_FORBIDDEN` |
| 批量输入非法 | `INVALID_ARGUMENT` | `ERROR_REASON_INVALID_DEVELOPER_STATUS_QUERY` |
| 任一主体未知或不适用 | `NOT_FOUND` | `ERROR_REASON_DEVELOPER_STATUS_NOT_FOUND` |
| 权威状态暂不可读取或记录损坏 | `UNAVAILABLE` | `ERROR_REASON_DEVELOPER_STATUS_UNAVAILABLE` |
| 未预期内部错误 | `INTERNAL` | `ERROR_REASON_INTERNAL` |

错误 message 不得包含 MongoDB 查询、用户资料、服务凭证或堆栈。

#### 契约测试要求

Provider 与 Consumer 至少共同验证：

1. package/service/rpc 的 full method 精确一致。
2. request 只有 `auth_ids = 1`，没有用户或服务身份字段。
3. response 和 enum 字段号保持稳定。
4. entries 与请求一一对应并保持顺序。
5. ACTIVE/DISABLED 的 UNSPECIFIED、未知 account_status、缺项、额外项、重复项或错序均拒绝；CLOSED+UNSPECIFIED 为合法终止结果。
6. INVALID_ARGUMENT、NOT_FOUND、UNAVAILABLE 和稳定 reason 映射一致。
7. App Center 测试 Auth Server 实现同一生成接口，不维护手写 wire model。

### `platform/contracts/auth-scope-catalog-v1.md`：Auth Scope Catalog v1 跨服务契约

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

- `revision` 必须大于零，并遵循 [BR-SCP-003](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-003)。
- `generated_at` 必须是有效 UTC timestamp，并与 revision 绑定。
- `scopes` 是该 revision 的完整集合；空目录编码为空 repeated field。
- 每个 name 非空且唯一；列表按 name 的 Unicode code point 字典序排列。
- `requestable` 固定投影 Auth 当前 `enabled`，状态定义唯一引用 [BR-SCP-004](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-004)。停用项仍返回，值为 false；不增加独立 runtimeEnabled 字段。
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

### `platform/contracts/auth-system-principal-v1.md`：Auth System Principal v1 跨服务契约

#### 目的与所有权

Auth Center 拥有不可登录的 SYSTEM principal 及其 opaque Auth ID。消费方只按稳定 purpose 解析 ID，不创建、猜测或通过部署配置复制它。提供方业务语义由 [UC-AUTH-003](../../auth-center/use-cases/UC-AUTH-003-resolve-system-principal.md) 拥有。

#### gRPC 方法

```text
/auth_center.v1.system_principal.SystemPrincipalDirectory/ResolveSystemPrincipal
```

```proto
service SystemPrincipalDirectory {
  rpc ResolveSystemPrincipal(ResolveSystemPrincipalRequest)
      returns (ResolveSystemPrincipalResponse);
}

enum SystemPrincipalPurpose {
  SYSTEM_PRINCIPAL_PURPOSE_UNSPECIFIED = 0;
  SYSTEM_PRINCIPAL_PURPOSE_APP_CENTER_REVIEW_AUTO_REJECTION = 1;
}

message ResolveSystemPrincipalRequest {
  SystemPrincipalPurpose purpose = 1;
}

message ResolveSystemPrincipalResponse {
  string auth_id = 1;
  SystemPrincipalPurpose purpose = 2;
}
```

只提供内部原生 gRPC，不声明 HTTP annotation，不经 Gateway，不提供 gRPC-Web。

#### 调用与缓存语义

- 调用使用 [trusted-service-identity-v1](../../platform/contracts/trusted-service-identity-v1.md)，同时要求 `auth.system-principal.resolve` permission 与 caller 的 purpose allowlist。
- 现有 `SYSTEM_PRINCIPAL_PURPOSE_APP_CENTER_REVIEW_AUTO_REJECTION=1` 映射到 `app-center.review-auto-rejection`。其用途覆盖范围由 [UC-AUTH-003 的目标与范围](../../auth-center/use-cases/UC-AUTH-003-resolve-system-principal.md#目标与范围) 定义，包含脚本拒绝引发的 ApplicationReview 自动拒绝。消费方在本地记录具体 cause 与来源。
- Auth 启动时幂等 provision 已知 purpose；同一 purpose 在同一环境中映射到唯一、稳定、非空 authId。
- App Center 不以该 ID 作为启动依赖。首次需要自动审核决定时查询；成功结果可缓存到进程结束。
- 查询失败或返回不匹配 purpose/空 ID 时不得缓存，当前决定 fail closed；后续请求可重试。

#### 错误边界

| 情况 | gRPC code | 稳定 reason |
| --- | --- | --- |
| 服务身份缺失/无效 | `UNAUTHENTICATED` | `ERROR_REASON_SERVICE_IDENTITY_REQUIRED` / `ERROR_REASON_INVALID_SERVICE_IDENTITY` |
| 无 RPC 或 purpose 权限 | `PERMISSION_DENIED` | `ERROR_REASON_SYSTEM_PRINCIPAL_READ_FORBIDDEN` |
| purpose 未指定/未知 | `INVALID_ARGUMENT` | `ERROR_REASON_INVALID_SYSTEM_PRINCIPAL_PURPOSE` |
| principal 不存在 | `NOT_FOUND` | `ERROR_REASON_SYSTEM_PRINCIPAL_NOT_FOUND` |
| 存储暂不可用 | `UNAVAILABLE` | `ERROR_REASON_SYSTEM_PRINCIPAL_UNAVAILABLE` |

#### 契约测试要求

Provider/consumer 必须验证 full method、字段号、purpose 枚举、稳定 ID、身份与 purpose allowlist、失败不缓存，以及 App 自动拒绝最终写入 Auth 返回的 SYSTEM authId。

脚本级联消费方还须验证最终决定记录保留 `cause=SCRIPT_VERSION_REJECTED` 及 App 用例要求的源决定关联，使用相同 purpose 解析的 authId；解析失败且无成功缓存时保留任务重试，恢复后仍使用该稳定身份完成决定。

### `platform/contracts/trusted-identity-v1.md`：可信身份 JWS v1 契约（trusted-identity-v1）

#### 目的与范围

本契约定义一个短期、audience 绑定的身份凭证在系统内的线格式与校验语义。它只规定跨系统的信任边界，不规定任一服务内部如何实现签发或验签，也不规定某个 UseCase 如何消费身份。跨系统选择本身见 [ADR-PLAT-001](../../platform/adr/ADR-PLAT-001-trusted-identity-jws.md)。

签发方是 Auth Center；Gateway 只转发；App Center 及未来的其它消费方各自本地验签。

#### 传输载体

- HTTP：请求头 `x-iwut-identity`（HTTP 头名大小写不敏感）。
- gRPC：metadata 键 `x-iwut-identity`（gRPC metadata 键为小写）。
- 值统一为一个 compact JWS：`<base64url(header)>.<base64url(payload)>.<base64url(signature)>`。
- 不允许 `Bearer ` 前缀或任何包裹；出现即视为无效身份。
- 一个请求最多携带一个身份值；出现多个值时全部拒绝，不得任取其一。

#### Claims

payload 是 JSON 对象。公共身份字段始终必填；能力字段保持在同一个 v1
线格式中按消费用例条件必填。新增能力字段不改变 JWS 算法、载体、audience 或
信任边界，因此不建立 v2。

| 字段 | 类型 | 必需 | 语义 |
| --- | --- | --- | --- |
| `iss` | string | 是 | 签发方；必须等于本地配置的 issuer |
| `sub` | string | 是 | Auth 的 opaque `authId`；非空；成为可信身份主体 |
| `aud` | string 或 string 数组 | 是 | 目标 audience；必须包含本地配置的 audience（App Center 为 `iwut-app-center`） |
| `iat` | number（Unix 秒） | 是 | 签发时间 |
| `nbf` | number（Unix 秒） | 是 | 生效时间 |
| `exp` | number（Unix 秒） | 是 | 失效时间 |
| `jti` | string | 是 | 该 token 的唯一标识；非空 |
| `account_revision` | string | Auth audience USER 必需 | 规范无前导零的正 int64 十进制字符串；Auth 在线比较当前 ACTIVE 主体版本，规则见 UC-AUTH-022/BR-ACC-004；其他 audience 不要求或推导此字段 |
| `developer_status` | string | 可选 | 仅 Developer 主体携带；取值 `PENDING`、`APPROVED`、`REJECTED`、`SUSPENDED`、`WITHDRAWN` 之一；普通用户省略 |
| `permissions` | array&lt;string&gt; | 条件必需 | 权限用例必需；元素必须是非空、无首尾 whitespace 的唯一字符串，按精确字符串匹配；未知权限可以透传但不能产生隐式授权 |

`sub` 是身份主体，不是 `uid` 的同义词；当 Auth 的内部用户标识与 `authId` 不同时，以 `authId` 为准。`developer_status` 表达 Auth 权威给出的开发者资格结果，而不是 token 类型；字段缺失表示该主体是尚未进入 Developer 生命周期的普通用户，不表示 token 或身份无效。`permissions` 表达 Auth 在签发时授予该主体、且绑定本 token audience 的原子权限集合；App Center 运行版本审核消费精确值 `app.version.review`，公开资料审核消费 `app.profile.review`，平台暂停与恢复分别消费 `app.application.suspend` 与 `app.application.restore`；四项互不隐式授权。

消费方先验签并构造通用可信身份，再由具体入口要求自己的能力字段：

- Developer 入口缺少 `developer_status` 时，可信用户身份仍然有效，但不具备 Developer
  能力；UseCase 按授权失败拒绝，不能把缺失解释为 `PENDING` 或认证失败。
- Reviewer 决定入口缺少 `permissions` 或不含目标能力要求的精确权限时按权限不足拒绝：运行版本审核要求 `app.version.review`，公开资料审核要求 `app.profile.review`；Reviewer 不需要 `developer_status`。
- Application 平台暂停与恢复入口分别要求 `app.application.suspend` 与 `app.application.restore`；Application 管理员关系、Reviewer、Developer 或平台管理员身份不能替代精确权限。
- 同一主体可以同时携带两类字段，但任一字段都不能替代另一类字段。
- 已按旧版 v1 签发、只含合法 `developer_status` 的 Developer token 继续有效；增加 `permissions` 不改变既有字段含义。

#### 错误边界

- 消费方对「身份缺失」和「身份无效（含签名、算法、kid、issuer、audience、时间、claims、状态非法）」都返回**认证失败**：HTTP `401 Unauthorized`，gRPC `UNAUTHENTICATED`。
- 认证失败返回消费能力自己的稳定 reason；Developer 入口继续使用 `ERROR_REASON_DEVELOPER_IDENTITY_REQUIRED` / `ERROR_REASON_INVALID_DEVELOPER_IDENTITY`，Reviewer 决定入口使用 `ERROR_REASON_REVIEWER_IDENTITY_REQUIRED` / `ERROR_REASON_INVALID_REVIEWER_IDENTITY`。客户端按 reason 区分，不解析 message。
- 认证失败的 message 不得回显 token、公钥、kid、时钟细节或底层 crypto 错误。内部日志可保留 cause，但不得记录完整 JWS。
- 认证失败先于业务校验发生；身份未通过时不进入 UseCase，也不产生配额或写入副作用。
- `developer_status` 缺失、或存在但不是 `APPROVED`，以及可信 Reviewer 身份不含目标权限，
  都属于**授权失败**，由 UseCase 决定，映射为 HTTP `403` / gRPC
  `PERMISSION_DENIED`，不属于本契约的认证失败。

### `platform/contracts/trusted-service-identity-v1.md`：内部服务身份 JWS v1 契约（trusted-service-identity-v1）

#### 目的与范围

本契约定义服务到服务调用的认证与授权边界。它与面向用户请求的 [trusted-identity-v1](../../platform/contracts/trusted-identity-v1.md) 是两个独立凭证：前者的主体是调用服务，后者的主体是用户或平台人员，二者不能互换或互相派生权限。

#### 传输与 JOSE

- gRPC metadata：`authorization: Bearer <compact-JWS>`；必须恰好一个值。
- JOSE header 必须包含 `alg=RS256`、`typ=JWT` 与非空 `kid`。
- 禁止接受或解析 token 自带的 `jwk`、`x5c`、`x5u` 等密钥来源。
- RSA key 至少 2048 bit。

#### Claims

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `iss` | string | 预登记 `serviceId` |
| `sub` | string | 必须与 `iss` 完全相同 |
| `aud` | string 或 string[] | 必须包含提供方 audience；Auth Center 为 `iwut-auth-center`，App Center 为 `iwut-app-center` |
| `iat` / `nbf` / `exp` | Unix 秒 | 必填；`exp > iat`、`exp > nbf`、TTL 不超过提供方上限 |
| `jti` | string | 每次签发的非空唯一值 |

token 不携带 permission。提供方先用未验签的 `iss + kid` 只做本地 key lookup，完成签名和全部 claims 校验后，才取得该 `serviceId` 注册记录中的权限。

#### Auth Center 固定授权映射

| gRPC 方法 | 必需 permission |
| --- | --- |
| `ScopeCatalog/GetScopeCatalogSnapshot` | `auth.scope-catalog.read` |
| `DeveloperStatusDirectory/BatchGetDeveloperStatuses` | `auth.developer-status.read` |
| `SystemPrincipalDirectory/ResolveSystemPrincipal` | `auth.system-principal.resolve` |
| `UserIdentityService/IssueUserIdentityFromSession` | `auth.identity.issue` |
| `ApplicationClosureService/ApplyApplicationClosure` | `auth.application-closure.apply` |
| `ApplicationClosureService/GetApplicationClosureStatus` | `auth.application-closure.read` |

签发方法的完整名称、caller `identityAudiences` 扩展与用户 Session 双重认证见 [Session 签发契约](../../platform/contracts/auth-session-identity-issuance-v1.md)；只有方法 permission 不足以请求任意 audience。

未知 RPC 默认拒绝。System principal 查询还必须检查 caller 注册记录中的 purpose allowlist；拥有 resolve permission 不代表可以解析任意 SYSTEM principal。

#### 错误与轮换

- 缺失凭证：`UNAUTHENTICATED / ERROR_REASON_SERVICE_IDENTITY_REQUIRED`。
- 无效凭证：`UNAUTHENTICATED / ERROR_REASON_INVALID_SERVICE_IDENTITY`。
- 身份有效但 RPC/purpose 未授权：`PERMISSION_DENIED`，使用目标契约的稳定 forbidden reason。
- 错误不得泄漏 token、PEM、service registry 或底层 crypto 信息。
- 轮换时先把新 `kid` 公钥加入 Auth 注册表，再切换 App signer；旧 key 保留至少最大 token TTL 后移除。紧急撤销把 caller 状态设为 `DISABLED` 或移除对应 kid。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-APP-005`（use-cases/UC-APP-005-decide-application-version-review.md）：旧实现观察、数据模型变化/v3 正式人工检查定义、数据模型变化/初始正式策略、策略正式发布与运维读回/主体与必要输入、策略正式发布与运维读回/原子切换与提交栅栏、策略正式发布与运维读回/最小恢复与读回、策略正式发布与运维读回/设计验收与真实联合证据、后续用例、新模型初始化与运行门禁/初始数据与约束、新模型初始化与运行门禁/独立实时门禁、新模型初始化与运行门禁/新语义设计验收、初始化说明、变更记录
- `UC-APP-025`（use-cases/UC-APP-025-coordinate-account-owner-exit.md）：目标与范围、主流程与 API、数据与验收、交付依赖
- `UC-APP-016`（use-cases/UC-APP-016-decide-application-profile-revision-review.md）：修订范围与审核状态、目标与边界、参与者与输入、成功结果、主流程、失败结果、领域模型影响、初始化与实时门禁、验收场景、后续方向、实现依赖与交付边界、API 实现契约、变更记录
- `UC-APP-004`（use-cases/UC-APP-004-submit-application-version-review.md）：修订范围与审核状态、目标与范围、提交结果、旧实现观察、输入与身份、主流程、异常流程、策略绑定与提交并发、最小领域模型、用例端口、数据模型、API 草图、测试与验收、后续用例、迁移说明、变更记录、脚本 Scope 与内容授权待审增量
- `UC-APP-048`（use-cases/UC-APP-048-manage-application-script-dependencies.md）：目标与既有用例关系、联合验收、脚本 Scope 与内容授权待审增量
- `UC-APP-002`（use-cases/UC-APP-002-create-application-version.md）：目标与范围、当前 ApplicationVersion、旧实现观察、输入与身份、主流程、异常流程、最小领域模型、用例端口、数据模型、对 Application 持久化模型的影响、API 草图、测试与验收、后续接口工作、迁移说明、变更记录、脚本 Scope 与内容授权待审增量
- `ADR-001`（adr/ADR-001-scope-catalog-cache.md）：背景、决定、为什么现在不上 RabbitMQ、未来何时引入事件、结果、参考
- `ADR-004`（adr/ADR-004-mongodb-transactions-and-schema-management.md）：背景、决定、Schema 与索引、测试环境、考虑过的替代方案、结果、关联文档
- `ADR-006`（adr/ADR-006-proto-v1-and-api-repository.md）：背景、考虑过的替代方案、结果、关联文档
- `platform/contracts/app-center-api-routing.md`（docs 根级共享文档）：目的与范围、关联文档
- `platform/contracts/auth-developer-status-v1.md`（docs 根级共享文档）：目的与所有权、兼容性
- `platform/contracts/auth-scope-catalog-v1.md`（docs 根级共享文档）：目的与所有权、兼容性、关联文档
- `platform/contracts/trusted-identity-v1.md`（docs 根级共享文档）：JOSE Header、时间与有效期、校验顺序、密钥与轮换、Gateway 义务、旧未签名 JSON Header 不兼容的原因、关联文档、账号终止与资格退出
- `platform/contracts/trusted-service-identity-v1.md`（docs 根级共享文档）：App Center 固定授权映射、ENV 配置、契约测试要求、账号归属退出方法、Application 关闭方法

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-APP-005-decide-application-version-review.md` | 685 | `984d5fcf2c2d` |
| `use-cases/UC-APP-025-coordinate-account-owner-exit.md` | 69 | `830ba8fcb45d` |
| `use-cases/UC-APP-016-decide-application-profile-revision-review.md` | 355 | `3accba97b741` |
| `use-cases/UC-APP-004-submit-application-version-review.md` | 556 | `d19aaf1d2d78` |
| `use-cases/UC-APP-048-manage-application-script-dependencies.md` | 75 | `a4d397f5f7de` |
| `use-cases/UC-APP-002-create-application-version.md` | 495 | `f17d821703db` |
| `adr/ADR-001-scope-catalog-cache.md` | 129 | `49015ece4b7e` |
| `adr/ADR-004-mongodb-transactions-and-schema-management.md` | 95 | `e5b3c28706bc` |
| `adr/ADR-006-proto-v1-and-api-repository.md` | 93 | `0e5dd81d10aa` |
| `platform/contracts/app-center-api-routing.md` | 67 | `265d198ed686` |
| `platform/contracts/auth-developer-status-v1.md` | 97 | `65d986d93af1` |
| `platform/contracts/auth-scope-catalog-v1.md` | 95 | `d7e2b937c86e` |
| `platform/contracts/auth-system-principal-v1.md` | 60 | `7d4081b9bf90` |
| `platform/contracts/trusted-identity-v1.md` | 139 | `38ad6f17d886` |
| `platform/contracts/trusted-service-identity-v1.md` | 124 | `4a64372bc9c0` |
