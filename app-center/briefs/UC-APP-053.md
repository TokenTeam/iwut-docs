<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-APP-053 --spec tools/brief-specs/UC-APP-053.json -->
# Brief — UC-APP-053：同步脚本 Scope 来源与内容授权事实

> **非权威派生制品。** 本文由脚本从 `docs/app-center/` 抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-APP-053` 同步脚本 Scope 来源与内容授权事实 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | `BR-SCR-023`–`BR-SCR-030`（8 条） |
| 外部引用 BR | — |
| ADR | `ADR-001`、`ADR-008` |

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

### 目标与评审范围

App Center 将脚本生命周期产生的 Scope 来源字段可靠同步到 Auth。Auth 拥有 Scope 权威存储、平台停用、用户同意及凭据授权。2026-11-18 用户要求修订相关 UC，并选择按同一脚本资源的精确内容授权。正文相同的新版本可复用仍有效的同意，名称、用途或版本标签变化本身无需再次同意。

本文及既有 UC 中 2026-11-18 的脚本 Scope 增量共同构成本轮实施依据。既有正文如仍描述旧行为，以本轮已确认的增量为准。

脚本 Scope 支持 required/optional，普通登录用户仍可独立获取已发布脚本。首次登记、各阶段同步门禁、执行边界和错误投影按下文实施。Auth 提供方规则见 [UC-AUTH-001](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md)和 [UC-AUTH-036](../../auth-center/use-cases/UC-AUTH-036-release-scope-enablement-changes.md)的 2026-11-18 增量，跨服务线格式由平台契约维护。

### 参与者与事实

作者、Reviewer 和发布人员仍使用 UC041–046 的操作和权限。来源同步由具有明确 allowlist 权限的 App 内部 worker 执行，经内部原生服务调用访问 Auth，服务身份从可信传输取得。来源写入、对账和授权校验均按目的授权，沿用[内部服务身份契约](../../platform/contracts/trusted-service-identity-v1.md)。浏览器、普通 USER、Gateway 转发的自报 serviceId 均不能调用来源写接口。

```text
ScriptScopeSource {
  itemKind=RESOURCE_STATE, scopeName
  binding: { kind=SCRIPT, scriptResourceId }
  sourceRevision
  target: { displayName, description, sourceRequestable, sourceAvailable }
  targetDigest
  operationId
  confirmedSourceRevision?, confirmedTargetDigest?, confirmedOperationId?
}

ScriptScopeSyncTask {
  scopeName, binding, sourceRevision, target, targetDigest, operationId
  state, lease, nextAttemptAt, attempts, lastFailureClass
}

ScriptContentBinding {
  scopeName, scriptResourceId, contentFormat, digest, byteLength
}

ScriptContentSource {
  itemKind=CONTENT_REGISTRATION, binding: ScriptContentBinding
  sourceRevision=1, targetDigest, operationId
  firstApprovedVersionId, firstReviewId, firstDecisionId
  confirmedSourceRevision?, confirmedTargetDigest?, confirmedOperationId?
}
```

结构名表达设计语义，具体字段名、编码及内部 RPC 由统一 API 契约确定。`targetDigest` 对规范化来源字段计算，脚本 `digest` 对原文计算，二者用途独立。资源来源和内容来源分别有持久待办。同步消息不携带脚本正文、用户同意、访问凭据、平台停用值或全部版本历史。

### 故障与联合验收

1. 首次送审与资源来源待办同成同败，首次批准与不可变内容登记待办同成同败。响应丢失后发现原 Review/decision 及原任务，不能重复登记。仅私有草稿不出现在 Auth。
2. 资源 sourceRevision 8 先送达、7 后送达，Auth 保持 8。版本 7 ACK 在本地已生成 8 后到达，当前仍未确认。历史内容 A 的独立登记随后抵达仍被保存，B 不覆盖 A。相同聚合版本不同目标及跨来源绑定冲突均失败。
3. Auth 已提交但回执丢失、worker 领取后崩溃、lease 到期和并发对账可恢复，任务只产生一次逻辑来源变更。Auth 平台停用后 App 元数据同步或 Restore 均不重新启用。
4. 待审脚本可与应用同时待审。应用批准保留所有脚本先获批条件，脚本拒绝与依赖登记的两个提交胜序及关闭豁免继续按 UC048/049 验证。
5. 首次 Publish / Restore 的本地成功与同步未就绪可区分，未确认不得发放正文或放入应用发布槽位。Suspend 在 Auth 断连时仍立即阻断本地新分发。
6. 目录超过 32 项仍能按名称检查，修改无关 Scope 不造成全目录 OCC 冲突。单应用总 Scope 32、每批名称 32 和 UC048 的 16 份精确引用分别执行。所查任一项损坏或丢失不得当作“可声明”，其它 Scope 不变更。
7. 同资源、同格式及逐字相同内容的新版本复用有效同意，仍核对新 versionId 审核/发布事实。正文变化触发实际使用时的增量同意，同一用户的另一应用及另一资源不能借此自动获得授权。
8. 用户同意 B 后旧 A token/refresh 不扩大到 B。Scope 名相同、普通 Session、旧 manifest 和个人独立下载均不能构造应用执行凭证；平台停用/用户撤回沿 Auth 当前规则生效。
9. 相同精确脚本分别作为 required/optional 时，审核与发布前置相同。拒绝 optional 同意仍可授权其它必需能力，执行清单不含该内容。个人独立读取在相同资源合法发布后仍可成功，不改变该应用的授权清单。

### 整体验收范围

- 首次资源登记采用首个版本送审，内容登记采用首次获批。按资源状态与不可变内容两个聚合分别同步，失败门禁依 BR-SCR-028。
- required/optional 分类的类型化 Scope 声明唯一可写，scriptReferences、内容指纹、审核快照及反向依赖由权威声明派生。所有已声明脚本继续冻结审核事实、执行拒绝级联。
- 普通登录用户独立获取继续保留。应用执行使用专用内容授权，宿主和资源服务的保护协议及启用顺序按共享契约联合验证。

跨服务结构与预算引用[脚本 Scope/内容授权契约](../../platform/contracts/script-scope-content-authorization-v1.md)，路由与保护边界引用[Gateway 设计](../../gateway/design-notes/2026-11-18-dynamic-script-scope-routing-proposal.md)。

## 业务规则（UC-APP-053 权威正文）

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-023 -->
### BR-SCR-023：稳定 Scope 身份与结构化来源

一个 ScriptResource 对应永久不复用的 `script.<规范小写连字符形式的资源 UUID>`。Auth 记录并核验结构化 `kind=SCRIPT`、scriptResourceId 和获准服务来源。App 从已有资源生成这些值，不能接受作者填写 Scope name、来源服务或任意绑定。名称变更、版本标签及 head 变化均不改变此身份。

服务身份与资源绑定共同确定来源写权限。同名既有记录若属于其他服务、其他 kind 或其他资源，应作为冲突报告，不能接管、覆盖或删除。App 用户 ownerAuthId 仍由 UC041 管理，脚本 Scope 不授予创作、审核、发布或运维权限。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-024 -->
### BR-SCR-024：首次登记与完整来源目标

资源首次成功送审时登记 RESOURCE_STATE，资源创建和仅私有 DRAFT 阶段不向 Auth 披露脚本。UC043 的同一 Mongo 事务创建资源 sourceRevision=1、完整目标及持久待办，失败则送审整体回滚。内容首次获批时独立登记 CONTENT_REGISTRATION，随 UC044 的批准事务保存不可变内容来源和待办。后续已有来源资源的名称/用途实际变化、首次取得历史发布资格、Suspend、Restore 若改变资源目标，均在原业务事务更新资源完整目标、递增其 sourceRevision 并新增待办。

displayName/description 取该事务确认的资源名称与用途。sourceRequestable 表示资源已有成功送审事实，可供应用作受审声明，登记后保持 true。sourceAvailable 取“资源 AVAILABLE 且至少一个版本曾发布”。首次送审通常为 false，首次发布转 true，暂停转 false，恢复依历史发布事实重新计算。ClearHead 不取消历史分发资格。首次登记或来源可用均不替代某个精确版本的运行资格。

两个来源状态由脚本事实派生，作者不能直接设置。Auth 另维护 platformEnabled，并分别解释声明资格与实际运行有效性，组合公式由 UC-AUTH-036 的本轮修订统一。资源暂停、未发布或待同步不改变受审快照，不能以运行 sourceAvailable=false 阻断原来允许的待审引用。平台停用、来源暂停及未获用户同意分别呈现，不能用一个布尔值推断全部管理/授权状态。

批准脚本或拒绝某个版本若不改变这些资源字段，则无 RESOURCE_STATE 变更。批准可能产生新的 CONTENT_REGISTRATION，拒绝保留来源身份并依 UC044/049 完成级联。后续 Publish 或 ClearHead 若不改变资源目标，则不新增资源来源版本。来源目标不包含无界的已批准/已发布内容数组，精确内容来源按下节独立登记，运行时还按 UC019/047 核验本次目标。

资源 sourceRevision 在 `(App 服务, scopeName, scriptResourceId)` 内独立、严格递增，是正 int64，与业务 revision、Auth revision、content digest 和审核政策版本分别保存。真实 no-op 不递增、不产生新任务，已有未完成待办继续重试。每个来源版本固定完整目标和逻辑待办，首次 operationId 与待办同事务持久保存。溢出、无法持久保存目标或待办时，原业务命令失败。

#### 不可变内容登记与同步聚合边界

每个新 `{scriptResourceId, contentFormat, digest}` 在首次获批时创建一条不可变 CONTENT_REGISTRATION，保存初次 versionId/reviewId/decisionId、批准时间与 byteLength 以追溯，绑定本资源 Scope。字节长度与首次批准证据均不可由后续同内容版本改写。键的唯一性与创建待办在批准事务中裁决。相同内容的第二个版本沿用该内容记录，仍另存自己的受审和发布事实。同资源先后批准内容 A、B 后，两条内容记录永久并存。被拒绝的内容不因此登记，版本升级不覆写历史内容。

内容来源以 `(App 服务, scopeName, scriptResourceId, contentFormat, digest)` 为独立同步聚合，首期 sourceRevision 固定为 1，完整目标为这份不可变登记及其首次来源证据。Auth 按此键幂等追加，不能把它作为资源最新状态里的“当前摘要”。资源 revision=8 先到不会使内容 A 的 revision=1 登记过时，内容 B 也不能替代 A。只有同一个聚合内的较旧可变目标可以被新目标取代。

同一指纹的持久目标不同属于冲突，不允许用新 sourceRevision 修正指纹含义。先登记父资源来源，再按有界独立任务登记内容；父项未到达时内容任务保留依赖待重试。来源字段与内容绑定均由可信 App 服务提供，Auth 验证父来源所有权及结构化资源身份。不可变登记证明该资源曾有获批的精确内容，不能代替请求 versionId 自身的批准、曾发布事实及用户同意。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-025 -->
### BR-SCR-025：来源变更与待办同事务提交

脚本业务事实、最新来源目标和持久待办同事务提交。业务命令不在 Mongo 事务内调用 Auth，也不依赖进程内事件才能启动同步。资源 gate 的真实写栅栏继续按 ADR008 与发布、暂停和应用依赖操作串行化。

worker 持久领取有限 lease，以唯一 operationId 提交一份类型化单聚合请求，item 为 RESOURCE_STATE 或 CONTENT_REGISTRATION，携带 sourceRevision、绑定及完整目标摘要。来源写入不传 Auth expectedRevision。Auth 在该项当前 revision 的事务内仅合并 App-owned 字段，按来源版本及完整目标处理新旧和幂等。管理员修改仍由 Auth 按单项 expectedRevision 控制，平台停用不会使 App 重新生成操作编号。

Auth 回执 outcome 统一为 APPLIED / NO_CHANGE / SUPERSEDED。同一资源聚合已接收较新来源时，旧请求返回 SUPERSEDED，不能确认当前本地目标。相同内容的已登记目标可幂等确认，资源更新不能结束内容任务。同一聚合内同 sourceRevision 不同目标、operationId 被复用于另一完整请求、来源所有权或绑定冲突均停止自动写入，记录 BLOCKED 及安全失败类别。App 不自行提高版本号来压过不明的远端事实。

网络超时或未知结果重放原 operationId 和完整请求，Auth 内部事务竞争由其有界重试处理。App 不能改变同一 operationId 的内容来适应远端状态。较新完整目标另有来源版本及操作编号，旧操作最终回执保留后再结束该历史任务。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-026 -->
### BR-SCR-026：精确确认与旧回执隔离

Auth 成功回执关联 operationId、requestDigest、aggregateKey、requestedSourceRevision、requestedTargetDigest，以及 outcome、已接受 sourceRevision/targetDigest/resultRevision。App 对照持久完整请求核验资源或内容聚合键与目标。App 验证来源和内容后，在本地事务按“当前目标仍等于本次来源版本和摘要”更新该聚合的 confirmed 字段。只有 confirmedSourceRevision=sourceRevision 且摘要相等，该投影才可标记 CONFIRMED。对具体 versionId 的就绪判断同时要求资源来源当前确认和该版本内容来源确认。

来源版本 7 的回执不能确认已产生的版本 8。它可以结束版本 7 的历史任务，但当前状态继续 PENDING。Auth 返回较新来源或只有 RPC 成功而无可核验回执时，不得标记当前来源已确认。响应丢失后使用原 operationId 查询/重放结果，不能生成另一来源变更。

确认仅证明 Auth 接收了这份来源字段。Auth 平台停用有独立事实和 revision，App 后续来源更新、Restore 或旧成功回执都不能将其清除。实际授权仍需 Auth 当前判定。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-027 -->
### BR-SCR-027：恢复、对账与有界处理

重试覆盖超时、断连、依赖暂不可用和可恢复并发冲突，使用有上限退避与抖动。lease 到期可由其他 worker 接管，成功落盘前崩溃可重放。重试次数不作为丢弃义务的依据。历史目标按聚合键和 sourceRevision 可观测，仅同一资源来源的新完整目标可以取代其旧资源更新。

对账分别从 App 的资源来源和不可变内容记录按各自稳定键集分页，与 Auth 按名称或精确内容键批量读取逐项比较。资源已同步但某份历史内容未登记时，继续原内容任务，不以当前 head 或最新指纹重建历史。确认记录缺失时查询 operationId 回执或重放原目标。Auth 明确缺项时按提供方安全创建规则恢复，不能因本地超时推断远端不存在。Auth 比本地新、同版本摘要不同、绑定不符或远端缺少已处理的持久回执时，保留证据并标为 BLOCKED，不能回退远端 revision 或恢复平台启用。

按名称批量读取每批最多 32 个名称，单应用普通与派生脚本 Scope 合计最多 32 项，精确脚本引用仍最多 16 项。任务/对账分页默认 20、最大 100，单轮扫描最多 500 项，逐项失败分别保存并续跑。来源写入每次只更新一个聚合；单项请求及内容键批读的精确字节预算、deadline 和退避参数遵守共享契约的本轮修订。目录总量不受批大小限制，不读取全部资源或所有版本到内存。重试、对账及 ACK 更新采用条件写，不能由迟到 worker 覆盖新 lease 或新目标。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-028 -->
### BR-SCR-028：本地结果、同步状态与业务门禁

建议使用下表区分本地业务成功和跨服务就绪。门禁读取当前来源版本的精确确认，不能只检查“过去同步成功过”。

| 阶段 | 待审处理方案 |
| --- | --- |
| 本人创建资源、保存草稿、脚本送审 | 按本地资格、归属、退出栅栏和 OCC 完成。送审落盘同时产生来源义务，不等待网络成功 |
| 脚本 APPROVE / REJECT | 审核终态及批准内容待办/拒绝级联保持本地原子性，不依赖 Auth 可用性 |
| 应用创建/编辑/送审 | 已声明脚本在本地满足 UC048 时允许继续准备和待审，即使首次登记还在同步。暂停和未发布不禁止受审声明。其它 Scope 依 Auth 当前规则检查 |
| 应用 APPROVE | 所有声明脚本先获批，资源当前目标和每份精确内容来源须 CONFIRMED，Auth 允许受审声明且绑定相符。sourceAvailable=false 本身不阻止审核。来源待同步时保留 PENDING Review，返回可重试依赖未就绪 |
| 独立脚本 Publish / Restore | 本地发布事实或 gate 成功落盘可返回 PENDING，同步未确认时应用授权执行尚未就绪。成功响应显式携带此状态，个人独立读取仍沿 UC047 原门禁 |
| 应用首次发布、替换槽位或实际调 Grey 比例 | 在原事务复核精确已发布资格、AVAILABLE 及资源/内容来源确认，调用 Auth 复核当前逐项有效性。尚未确认则不改变应用发布事实 |
| Suspend | 本地 gate 提交后立即阻断该资源的新正文及相关执行能力，同时持久同步 sourceAvailable=false。required 依赖阻止该应用执行，optional 依赖只影响相应功能。网络失败不恢复本地 gate |
| 应用运行、Auth provider 和执行正文 | required 脚本要求精确可分发及当前来源确认。optional 未同意或不可用时不获得执行资格，相应功能不可用；关系损坏仍失败关闭。应用正文另要求 Auth 精确内容授权与凭据上限 |
| 本人独立获取已发布正文 | 普通 ACTIVE USER 按 UC047 的发布与 gate 条件读取，不要求某第三方应用 grant。响应不产生应用同意或应用执行凭证 |
| ClearHead、清空应用槽位 | 沿用减少可用性的既有操作，不因远端同步失败阻断清空 |

作者与相应治理查询可读资源及其有权版本内容的 `{scopeName, sourceRevision, confirmedSourceRevision?, syncStatus, lastAttemptAt?, failureClass?}`。syncStatus 为 PENDING / CONFIRMED / BLOCKED，不披露内部凭证、回执原文或其他作者资源。派生可用性明确区分本地暂停、同步未就绪与 Auth 平台停用，CONFIRMED 不等于用户已同意。

语法有效但依赖仍待同步建议映射为 `SCRIPT_SCOPE_NOT_READY`，409 / FAILED_PRECONDITION，重试后原业务仍需重核。当前 Auth 查询失败建议 `SCRIPT_SCOPE_UNAVAILABLE`，503 / UNAVAILABLE。回执、来源或持久关系损坏为 `SCRIPT_SCOPE_STATE_INCONSISTENT`，500 / INTERNAL。运行公开入口继续使用 UC047 的存在性隐藏，对调用者返回受控不可用，内部保存具体类别；管理入口按权限显示原因。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-029 -->
### BR-SCR-029：内容指纹与精确运行目标

同意身份为 `{scriptResourceId, contentFormat, digest}`，其中 digest 继续采用 UC042 原文 UTF-8 bytes 的小写十六进制 SHA-256。首期 contentFormat=json。format 决定文本的解释方式，将其纳入内容身份，未来支持 Lua 时不因文本字节相同而复用另一执行格式的同意。名称、用途、版本标签、审核 ID 及 sourceRevision 变化本身不改变此内容身份。

同资源新 versionId 的原文字节和格式均相同，可复用仍有效的相同内容同意。正文任何字节变化产生新 digest，在实际采用该内容的应用上下文沿 Auth 增量授权确认，上传、送审或审核时无需让用户提前授权。后续重新使用曾同意内容也按 Auth 当前有效性判定，不重置或自动撤回历史同意。

versionId 继续固定实际运行、审核、发布和应用依赖目标。即使两个版本指纹相同，也须分别具有本版本的批准和历史发布事实，且不得借相同 digest 替换请求 versionId。同 digest 的不同资源属于不同 Scope 和内容同意。

<!-- 权威位置: use-cases/UC-APP-053-synchronize-script-scope-source.md#br-scr-030 -->
### BR-SCR-030：精确依赖、权限声明与凭据上限

应用版本的类型化 Scope 声明是唯一可写来源。普通项含 Scope name；脚本项含稳定 Scope name、结构化脚本资源与精确 versionId 引用，并归入 required/optional。App 核验 Scope 与资源的权威关系，从受审版本取得 contentFormat/digest。具体 DTO 字段名留给统一 API 定稿。

scriptReferences 改为从声明派生的内部精确关系，用于审核快照、反向依赖和历史只读查询。客户端不再提交第二份可编辑脚本列表，服务不能从两个互相冲突的列表选择其一。草稿、审核快照、批准事实与运行 provider 均核验这份唯一声明和派生关系。

用户已确认脚本支持 required/optional。缺失或未知声明类型/分类、没有精确引用的脚本 Scope、同资源多版本、伪造 resourceId/format/digest 或与同次快照不符均拒绝。分类属于受审核内容，DRAFT 修改受 OCC 约束，送审后冻结。所有声明均须满足 UC048 的精确版本审核前置和 UC049 的拒绝级联，optional 不能省略这些事实。全部 Scope 合计最多 32 项，派生脚本引用仍为 0..16 项。

用户实际授权集合中 required 必须满足，optional 可以不选。未同意 optional 不能使整个应用授权失败。Auth provider 返回完整的受审声明及分类，区分正常不可用 optional 与关系损坏；运行执行方只取得该凭据实际允许的精确内容子集。可选项未获同意或当前不可执行时，该功能不可用，不选择另一脚本或另一应用版本。声明完整性、用户选择和执行清单分别校验，不能把未选项伪装成从未声明。

Auth 基于 App 可信运行上下文取得本次精确内容绑定，保存应用内用户同意及 code/token/refresh 的内容上限。App provider 附 versionId 供审计，Auth 不从可变 head、标签、来源 displayName 或脚本名推导同意。每次正文获取须由 Auth 证明当前用户、应用上下文、精确内容和所用凭据上限同时允许。只持有 Scope name、普通 Session、以前的 manifest 或 grant 新增内容均不能证明旧 token 可访问新正文。

旧 token/refresh 的上限不随 grant 后续增加内容扩大。若旧授权 A、后续用户同意 B，旧凭据仍只可覆盖自身已固定且当前仍有效的内容；新正文通过现有增量授权取得合适凭据。App 验证 Auth 的结果绑定当前请求和 UC019 的运行 tuple，事务/读取末端重核本地来源确认、精确版本和分发 gate，杜绝跨用户、跨应用和换版本复用授权结果。

普通登录用户继续独立获取符合发布和分发条件的完整正文。该个人上下文不修改应用 grant，不生成应用执行能力，也不能作为第三方应用已获同意的证明。作者本人、Reviewer 和关联应用 Reviewer 的管理正文仍按各自职责读取。

应用上下文的受信执行流程须消费精确内容授权。普通 Session、个人下载结果或 JS 自报“已经下载”不能替代应用 grant 及凭据 ceiling。现行 Session 内容接口继续按已接受语义保留，新增执行凭证校验和宿主资源交付通过本轮待审的专用保护协议明确，不将现行四接口自动切换为 Bearer。

建议由 Auth 根据应用凭据及当前 grant、批准运行上下文和资源状态签发/核验面向实际执行方的专用内容授权。授权结果须固定用户、应用/channel/rpcApiMajor、精确 versionId、resourceId/format/digest、目标服务和内容上限，并限制用途、时效及重放。资源服务取出正文后重算 UC042 摘要并与该绑定比较；宿主收到同一描述符与正文也须按原字节核对，不能自行换 head 或相信 JS 参数。Auth→App 的来源同步及按名称批读均为 INTERNAL_ONLY。

现行 Gateway 静态 requiredScopes 和不读取正文的 ForwardAuth 无法表达这一内容证明，不能仅放行 `script.*`、按 UUID 配置路由或信任客户端 digest 补齐权限。现有[委托契约](../../platform/contracts/oauth-delegation-v1.md)及 [UC-AUTH-035](../../auth-center/use-cases/UC-AUTH-035-authorize-application-in-host.md)的宿主 consent/Bridge 尚未闭合，单独完成来源同步不能启用新的执行授权。新入口的保护协议、功能启用条件和实施顺序须由整批设计确认。个人已取得的文本可复制，服务端约束的是受信应用执行流程及其平台能力，宿主不能把个人读取当作应用权限。

## 架构决定（仅本次需要的章节）

### ADR-001：Scope Catalog 权威来源与缓存（`ACCEPTED`）

#### 脚本 Scope 与内容授权待审增量

本节为 PROPOSED，替代范围是完整目录快照、全目录 revision 审计及全量缓存依赖。Auth 提供方见 [UC001 增量](../../auth-center/use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#proposed-item-scope-read)，App 来源和内容授权见 [UC053](../use-cases/UC-APP-053-synchronize-script-scope-source.md)。

ScopeCatalog 按精确名称批读，每批最多 32 个名称，成功结果覆盖每个请求项且在同一次 Auth snapshot 中读取，每项有独立 revision。目录总容量解除 32 项限制，单应用总 Scope 32、批预算 32、脚本引用 16 分别执行。故障整批失败，不能截断完整目录、把错误当缺项或自动加入额外名称。

校验证据采用逐项 scopeValidation，保存本次 name/revision 及必要状态，不能取不同项最大 revision 冒充目录版本。创建、编辑、提交、批准和发布的接口/审计统一转为逐项证据，旧全目录字段不作为新契约的兼容分支。

缓存按名称及单项 revision 保存并沿用 TTL，有限容量与淘汰防止目录增长形成无限缓存。singleflight 合并同项/相同请求，冷项不触发全目录加载。缺项和停用不得永久缓存，同项 revision 回退或相同 revision 异内容失败关闭。自身来源 ACK 后使对应缓存失效，需要当前来源确认的操作重读并核对该来源版本。

允许待审精确脚本的声明准备、Auth 平台停用和运行内容授权分别按 UC053 核对。App 缓存不作为用户授权证明。来源通过本地事务待办与内部 native gRPC 同步，RESOURCE_STATE 与 CONTENT_REGISTRATION 的版本、操作及确认分别按聚合处理；来源请求不携带 Auth expectedRevision，Auth 只合并 App-owned 字段。管理员仍用单项 expectedRevision，平台停用不能被来源回写覆盖。

### ADR-008：脚本依赖同库事务与拒绝级联（`ACCEPTED`）

#### 脚本 Scope 与内容授权待审增量

本节为 PROPOSED。现行精确审核快照、反向依赖、拒绝级联和关闭豁免继续沿 UC048/049 核对。

首个资源送审事务建立 RESOURCE_STATE 和待办，首次精确内容获批事务独立建立不可变 CONTENT_REGISTRATION 和待办；资源元数据或 gate/首次发布引起来源变化时与业务事务同成同败。网络调用在本地事务外，复用 lease、有界分页与条件写恢复。失败不产生半个决定，Auth 不可用不阻断已提交拒绝的本地级联。

资源和每个资源/格式/digest 内容分别同步，新资源状态不能使迟到历史内容登记过时，历史内容不能存成可覆盖的 latestDigest。来源写按 sourceRevision 和完整目标处理 APPLIED/NO_CHANGE/SUPERSEDED，管理员用 Auth revision 独立 CAS，跨库不声明原子提交。精确 ACK 与对账见 [UC053](../use-cases/UC-APP-053-synchronize-script-scope-source.md)。

应用类型化 Scope 声明唯一可写，scriptReferences 与反向依赖由其派生。所有声明（含 optional）在审核和应用发布阶段执行精确版本门禁；运行按 Auth 内容能力使用子集，optional 未选不触发换版或删除审核关系。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `ADR-001`（adr/ADR-001-scope-catalog-cache.md）：背景、决定、为什么现在不上 RabbitMQ、未来何时引入事件、结果、参考
- `ADR-008`（adr/ADR-008-script-dependency-transactions-and-cascade.md）：背景、决定、替代方案与后果

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-APP-053-synchronize-script-scope-source.md` | 178 | `115b087f086a` |
| `adr/ADR-001-scope-catalog-cache.md` | 129 | `49015ece4b7e` |
| `adr/ADR-008-script-dependency-transactions-and-cascade.md` | 40 | `04e601aff70d` |
