<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-AUTH-001 --spec tools/brief-specs/UC-AUTH-001.json -->
# Brief — UC-AUTH-001：获取 Scope Catalog 快照

> **非权威派生制品。** 本文由脚本从 `docs/auth-center/` 抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-AUTH-001` 获取 Scope Catalog 快照 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | `BR-SCP-001`–`BR-SCP-005`（5 条） |
| 外部引用 BR | `BR-OAU-002`（来自 `UC-AUTH-014`） |
| ADR | —（未在 spec 中声明） |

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

> 一个获得授权的内部服务读取 Auth Center 当前权威 Scope Catalog 的完整一致快照，并取得可用于缓存、审计和回退检测的 revision。

本用例是只读查询。它不创建、修改、停用或删除 Scope，不定义 consent UI，不签发 OAuth token，也不发布目录变更事件。

### 调用者与输入

调用者是经过平台内部服务身份机制认证且被 Auth Center allowlist 授权的服务。首个消费方是 App Center。

请求没有业务字段：

```text
GetScopeCatalogSnapshotQuery {}
```

内部服务身份不由请求 message 字段表达，统一遵循
[trusted-service-identity-v1](../../platform/contracts/trusted-service-identity-v1.md)。

### 输出

```text
ScopeCatalogSnapshot {
  revision: int64
  generatedAt: Instant
  scopes: []ScopeDefinition
}

ScopeDefinition {
  name: string
  requestable: bool
}
```

这里的 ScopeDefinition 是跨服务读投影。`name` 是 Auth 拥有的稳定、不透明 Scope 标识；消费方只能做精确匹配，不能从命名形式推断权限。Auth 内部只保存一个权威状态 `enabled`，输出固定为 `requestable = enabled`，不保存第二个可独立修改的申请开关。App 用该投影校验 ApplicationVersion 申请；它不代表某个用户已经授权，也不替代 Auth 在 consent/token/数据读取路径上的最终授权。

### 主流程

1. 验证调用方内部服务身份并确认其被允许读取 Scope Catalog。
2. 从 Auth 的权威目录读取一个一致版本的全部 ScopeDefinition。
3. 取得与该版本绑定的 revision 和 generatedAt。
4. 按 Scope name 的 Unicode code point 字典序返回完整快照。

### 异常流程

- 缺少或无效服务身份：`Unauthenticated`。
- 服务身份有效但未获准读取目录：`PermissionDenied`。
- 权威目录暂时不可读取或无法形成一致快照：`ScopeCatalogUnavailable`。
- 未预期内部错误：`Internal`，不得泄露存储结构、凭证或堆栈。

### API 契约

跨服务方法、消息字段、错误映射和契约测试要求由根级 [Auth Scope Catalog v1 契约](../../platform/contracts/auth-scope-catalog-v1.md) 统一定义。可执行 Proto 由独立 API 仓库拥有。

### 测试与验收

- 未认证和未授权调用分别失败，且不读取目录内容。
- 成功响应包含同一 revision 下的完整定义集合。
- 空目录使用空数组；重复 name 或不一致快照不能作为成功返回。
- 返回顺序稳定，与权威存储的物理顺序无关。
- 相同 revision 的内容和 generatedAt 稳定。
- enabled=true/false 分别投影为 requestable=true/false；停用项仍在完整快照中，没有独立申请状态。
- enabled 缺失/损坏返回目录不可用；真实启停产生更大的 revision，不改变原 name，重复读取同一 revision 保持一致。
- 依赖失败映射为 `ScopeCatalogUnavailable`，不返回部分或旧快照冒充成功。
- Provider 与 Consumer 都针对同一生成 Proto 运行契约测试。

### 非目标

- Scope 的创建、编辑、停用、恢复或删除。
- 管理员界面和审计日志查询。
- 增量同步、分页、ETag、长轮询、消息队列或推送失效。
- OAuth consent、token issuance 和用户数据字段投影。
- 重构旧 Auth Center 的其它能力。

<a id="proposed-item-scope-read"></a>

### 单项 Scope 读取增量（2026-11-18，ACCEPTED）

用户确认动态脚本采用稳定名称 `script.<脚本资源UUID>`，并按精确内容确认用户同意。下面定义采用的读取与一致性方式，修改范围涉及现行 BR-SCP-001–004。本节已接受并作为本轮实现依据，旧接口依下述共存门禁继续服务，脚本来源同步见 [UC036 增量](../use-cases/UC-AUTH-036-release-scope-enablement-changes.md#proposed-item-scope-lifecycle)，内容同意见 [UC014 增量](../use-cases/UC-AUTH-014-authorize-application.md#proposed-script-content-consent)。

跨服务消息、字段名和预算按[脚本来源与内容授权契约](../../platform/contracts/script-scope-content-authorization-v1.md)共同遵循，业务规则以各所属 UC 为准。

#### 单项权威记录与有界批量查询

Auth 按稳定 name 独立保存 Scope，每项有正 int64 `revision`、`updatedAt` 及结构化资源绑定。revision 只因该项权威字段改变而增加，同值不变，不能用 App 的 `sourceRevision` 或全目录 revision 替代。目录总量解除 32 项限制，保留每次请求及每个应用声明集合的独立容量限制。

增加内部只读 `BatchGetScopeDefinitions(names[])`，每次 1..32 个精确、唯一名称，不接受前缀扫描或通配符。结果按 name 排序，每个请求名称恰有一个 `FOUND` 或 `NOT_FOUND` 结果。FOUND 包含 `name/revision/updatedAt/requestable`，来源项另含 `resourceRef/sourceRevision/targetDigest`，用于调用方核对来源归属与确认版本。绑定字段结构由平台契约统一，不从 name 解析资源归属。读接口继续遵守 BR-SCP-005 的精确服务身份 allowlist。

一次批量读取在同一 Auth 只读 snapshot 中完成。请求中的未知名逐项 NOT_FOUND，损坏、存储错误或无法建立 snapshot 使整次失败，不能把这些故障写成 NOT_FOUND/requestable=false，也不返回部分成功。成功只证明响应内各项在该次观察点的一致状态，不附带完整目录或跨请求的一致版本承诺。调用方用单项 revision 检测同项回退，相同 revision 必须对应同一完整投影。

#### 管理与对账分页

管理目录和来源对账读取按 name keyset 分页，缺省 50 项、最大 100 项，使用绑定调用身份、查询用途和过滤条件的 opaque cursor。来源服务只能对账自己的绑定，管理员按 UC036 复核完整资格。每页有界且内部一致，跨页不承诺全目录 snapshot，期间变更通过重复扫描及按名批量复读收敛。分页不能作为 OAuth 最终授权证明。

#### 生效状态与缓存

静态定义继续沿用 BR-SCP-004 的单状态投影。动态脚本拟按 UC036 增量分别投影受审声明资格和运行可用性，FOUND 返回 `requestable`、`available` 及结构化来源确认信息。两者由平台启停与 App 来源事实派生，不由消费方独立写入。本增量明确修订脚本来源项的 `requestable=enabled` 假设，以保留先送审、后批准/发布的流程。单项 metadata revision 和 App `sourceRevision` 均不代表用户已同意某个脚本内容。

App 创建、送审、批准等声明校验按所需名称批量读取，缓存按 name/revision 保存并沿用 App 自有 TTL，缺项和拒绝状态有界缓存。Auth 在 consent、兑换、刷新、UserInfo、委托和存储访问的最终检查中读取本次实际需要的定义及内容绑定，不为一个请求扫描全部动态脚本。故障失败关闭，正缓存不能覆盖当前权威停用。

#### v1 共存与启用门禁

现行 `GetScopeCatalogSnapshot` 仍须完整返回其声明的目录，不能悄悄只返回静态项、前 32 项或假装分页结果完整。采用在所有正式消费者迁移至批量/分页读取后才启用动态登记。遗留完整读取保留显式有界响应预算，超限明确返回 `ScopeCatalogUnavailable`，不以截断成功掩盖遗漏。全目录 revision 可留作旧接口的快照标识，不再作为新单项写入的前置条件。部署切换方案须避免旧写端覆盖逐项记录。

#### 增量验收

- 目录超过 32 项后，精确查询、App 校验和 Auth 运行检查仍只触及请求项。
- 一批包含存在、停用和未知名称时结果完整且顺序确定，损坏/故障整批失败；动态脚本的 requestable/available 按不同用途核验。
- 不同项变更不使另一项 revision 改变，相同 revision 的值与时间稳定。
- 分页的用途、身份、过滤条件与数量边界均验证，来源服务不能扫描其他来源。
- 遗留完整读取不截断，全部消费者切换前动态登记保持关闭。

### 变更记录

- 2026-09-21：建立 Auth Center 第一个纵切片，定义完整 Scope Catalog 快照、单调 revision 和内部读取边界。
- 2026-09-22：内部服务身份与固定 allowlist 契约闭合，设计进入 `ACCEPTED`。
- 2026-09-28：统一为 Auth 内部 enabled 单状态，对 App 保留 requestable 兼容投影；本次不交付目录写侧或生产持久化。
- 2026-11-18：接受本轮单项 revision、按名批量读取、有界分页及动态目录启用门禁。

## 业务规则（UC-AUTH-001 权威正文）

<!-- 权威位置: use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-001 -->
### BR-SCP-001：Auth 权威所有权

Auth Center 是 Scope Catalog、ScopeDefinition 和 catalog revision 的唯一权威来源。消费方 cache、测试 fixture、配置文件副本或历史快照都不能独立修改或替代该权威目录。

<!-- 权威位置: use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-002 -->
### BR-SCP-002：完整一致快照

一次成功响应必须来自同一个 catalog revision，并包含该 revision 下的全部 ScopeDefinition。响应不得混合两个 revision 的内容，不分页，也不把部分读取包装成成功。

空目录返回空数组，不返回 null。快照中 Scope name 不得重复，并按 Unicode code point 字典序稳定排序。停用项仍保留在完整快照中，投影为 requestable=false；不能用删除条目表示停用。

<!-- 权威位置: use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-003 -->
### BR-SCP-003：单调 revision 与生成时间

revision 是正 int64，在 Auth 内随目录语义变化严格单调增加；消费方不得把它解释为时间戳，也不得要求连续无间隙。相同 revision 必须表示相同的 ScopeDefinition 集合与 requestable 值。enabled 的实际变化必须产生新的 catalog revision 和 generatedAt，读投影与 Auth 运行检查使用同一权威状态；不允许仅改 enabled 而保持旧 revision。

generatedAt 是该 revision 成为权威版本的 UTC 时间。同一 revision 的重复读取必须返回相同 generatedAt。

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

<!-- 权威位置: use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md#br-scp-005 -->
### BR-SCP-005：内部读取边界

该查询只向获得明确授权的内部服务开放，不通过面向终端用户的 Gateway 路由，也不提供 gRPC-Web。认证成功不自动等于授权成功；Auth Center 必须按服务身份 allowlist 做授权判断。

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-AUTH-014`

<!-- 权威位置: use-cases/UC-AUTH-014-authorize-application.md#br-oau-002 -->
### BR-OAU-002：显式同意与最小授权

令 D=当前批准版本 requiredScopes∪optionalScopes，R=本次请求 scopes，S=用户本次选择；必须 requiredScopes⊆R⊆D∩C，S 包含 requiredScopes 且 S⊆R。登录必需 openid；不允许用“不选 optional”偷增其他权限。无法接受必需权限时用户仍可拒绝全部。

Grant 的业务主键为 `(authId, applicationId, channel)`，Mongo 必须以这三个字段建立复合唯一约束；grantId 仅为稳定、不透明的引用 ID，供 token 和本人管理接口引用。authId 来自当前 Session，applicationId/channel 来自 App 确认的 client 归属，不接受客户端自行指定授权归属。同一 Application 同一 channel 的 PUBLIC/CONFIDENTIAL client 及各 RPC major 共享一个 grant；TEST/GREY/STABLE 分别保存，不因跨渠道 sub 相同而共享授权。clientId、major、Version 均不进入 grant 唯一键。保存历史同意集合 G=grantedScopes、revision、revocationEpoch（初始 1）和 status；发起 clientId 与运行 tuple 记录在交互及审计中。

授权页明确展示应用和渠道，并说明本次同意可由该渠道的两类 client 复用。共享的是用户同意；每个 client 仍须分别满足自己的当前批准版本、运行资格和凭据证明，code/token/family 不跨 client 使用。

首次同意保存 S；以后只展示本次尚未同意的 `S−G`，明确同意后更新为 `G∪S`。若本次 R 已包含于 G 且满足当前 D∩C，可按 prompt 规则静默取得本次需要的 S。prompt=consent 仍展示确认，offline_access 的专用规则保持有效。不能把历史 G 全部签入 token；S 必须是当前请求与当前允许集合的子集。

Version、major 或 Publication 变化不删除 G，不因当前 D 变小写回 `G∩D`，也不改变 grant 的 revision/epoch。某个 scope 未来再次由批准版本声明，只要用户未主动撤回，仍可复用原同意。Catalog enabled=false 同样不删除 G 或推进 grant revision/revocationEpoch；恢复后只可在仍有效的凭据原范围、G 与当前 D 内继续使用，不能复活已过期或被用户撤销的凭据，不能自动扩大停用期间新发 token 的范围。恢复同名含义必须保持 Catalog 的稳定语义。所有资源实际权限为 `token.scopes ∩ G ∩ D ∩ C`，不满足本次路由的权限时拒绝该操作，而非因为 token 另含一个暂不可用 scope 就拒绝全部操作。

新增同意递增 revision（OCC/审计），不递增 revocationEpoch，不使已签发凭据失效；旧 token 不会因此自动获得新 scope。用户显式撤回按 UC018 改变 G/status 并递增两者，旧 code/token/family 通过 epoch 失效。重新同意也不能复活已撤销代的凭据。交互提交仍比较展示时 revision，竞争时要求刷新页面，不能覆盖用户后来决定。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-001`（use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md）：单项 Scope 读取增量（2026-11-18，ACCEPTED）/单项权威记录与有界批量查询、单项 Scope 读取增量（2026-11-18，ACCEPTED）/管理与对账分页、单项 Scope 读取增量（2026-11-18，ACCEPTED）/生效状态与缓存、单项 Scope 读取增量（2026-11-18，ACCEPTED）/v1 共存与启用门禁、单项 Scope 读取增量（2026-11-18，ACCEPTED）/增量验收
- `UC-AUTH-014`（use-cases/UC-AUTH-014-authorize-application.md）：目标与范围、输入与输出、主流程、验收场景、依赖与实现边界、脚本精确内容授权增量（2026-11-18，ACCEPTED）、变更记录

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-001-get-scope-catalog-snapshot.md` | 166 | `968399601864` |
| `use-cases/UC-AUTH-014-authorize-application.md` | 160 | `1a066be25bd9` |
