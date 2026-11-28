<!-- GENERATED FILE — DO NOT EDIT. Regenerate with: -->
<!-- python3 tools/gen_brief.py UC-AUTH-039 --spec tools/brief-specs/UC-AUTH-039.json -->
# Brief — UC-AUTH-039：管理员搜索用户

> **非权威派生制品。** 本文由脚本从 `docs/auth-center/` 抽取，只用于给本次工作包提供输入。
> 与源文件冲突时，一律以 §溯源 中列出的源文件为准；不要手工编辑本文，也不要把它当作第二权威。

## 本次范围

| 项 | 值 |
| --- | --- |
| Use Case | `UC-AUTH-039` 管理员搜索用户 |
| 设计状态 | `ACCEPTED`（以 registry 为准） |
| 本 UC 权威 BR | `BR-USR-001`–`BR-USR-011`（11 条） |
| 外部引用 BR | `BR-DEV-011`（来自 `UC-AUTH-013`） |
| ADR | —（未在 spec 中声明） |
| 配套查询 | `auth-center/query-contracts/managed-user-directory-search.md`、`auth-center/query-contracts/personnel-governance-table.md` |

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

完整平台管理员通过 Auth ID 或当前已验证的完整邮箱精确定位人员治理目标，取得最小账号摘要。该读取只服务 Admin 治理。转让对象继续使用 opaque Auth ID，Developer 的转让流程沿用 App 现行规则。

本用例归属 Auth 用户目录。App 的平台 Application 目录读取权限见 [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#proposed-application-search)。两者分别鉴权。

### 参与者与前置条件

操作人经既有 SESSION → Auth audience USER JWS 链进入。入口要求精确 `auth.account.manage`，最终认证事务中按 [UC021](../use-cases/UC-AUTH-021-manage-platform-administrators.md) 复核 ACTIVE 账号、当前 accountRevision 与完整四项平台管理员资格。Developer、Reviewer、App 运维或搜索权限单独均不足以读取用户目录。

依赖 UC011 的当前邮箱目录、UC022 的账号状态与认证代际、UC002 的 Developer 状态值，以及 UC025 的 CLOSED 最小保留模型。查询不要求目标具有邮箱、恢复能力或 Developer 资格。

### 输入与输出

精确服务 `auth_center.v1.managed_user_search.ManagedUserSearchService/SearchUsers`，提供原生 gRPC 和 HTTP/JSON `POST /v1/managed-users:search`。可执行 Proto 由 Auth API 工作分支固定。

```text
SearchUsersRequest {
  oneof selector {
    authId: string
    email: string
  }
}
ManagedUserSummary {
  authId: string
  accountStatus: ACTIVE | DISABLED
  developerStatus: nullable DeveloperStatus
}
SearchUsersResponse { items: ManagedUserSummary[], asOf: UTC timestamp }
```

两种输入均最多命中一个用户，结果稳定为 `[]` 或单项数组。首期无 pageSize、pageToken、offset、排序或 totalCount。完整地址全局唯一，精确 Auth ID 全局唯一，因此无需分页。空查询、两个 selector、前缀、通配、名字筛选、批量目标或分页字段按非法输入拒绝。

### 错误语义

| 条件 | reason | HTTP / gRPC |
| --- | --- | --- |
| 缺失或无效 USER 身份、代际过期 | `USER_IDENTITY_REQUIRED` / `INVALID_USER_IDENTITY` | 401 / UNAUTHENTICATED |
| 当前不具备完整平台管理员资格 | `MANAGED_USER_SEARCH_FORBIDDEN` | 403 / PERMISSION_DENIED |
| selector、编码或输入非法 | `INVALID_MANAGED_USER_SEARCH_REQUEST` | 400 / INVALID_ARGUMENT |
| 请求体超过上限 | `MANAGED_USER_SEARCH_REQUEST_TOO_LARGE` | 413 / RESOURCE_EXHAUSTED |
| 合法输入无可披露 USER 命中 | — | 200 / OK，items=[] |
| 超过额度或限流桶容量 | `MANAGED_USER_SEARCH_RATE_LIMITED` | 429 / RESOURCE_EXHAUSTED |
| 权威数据损坏、存储或事务故障 | `MANAGED_USER_SEARCH_UNAVAILABLE` | 503 / UNAVAILABLE |

### 依赖与交付检查

现有 Auth ID 唯一索引、邮箱唯一索引、v3 目录、主体状态及管理员事务复核可复用。新增精确 RPC、Proto/HTTP 严格解码、查询编排和默认关闭配置。首版无需搜索索引服务、数据迁移、目录副本或新的人员权限。

由 Auth/API owner 实施并固定 API 版本，Gateway owner 加入精确 SESSION → Auth audience 的 Admin surface，Console owner 消费最小摘要并继续调用专用治理 Get。共享路由契约由对应所有者同步。本设计不占用当前 App UC050 的 Proto/生成物工作窗口。

### 验收

1. Auth ID 原值定位；完整邮箱大小写及外侧 ASCII 空格按既有规则归一化；`+tag`、点号及两个用户不同地址保持独立。登录角色切换不改变其他已验证绑定的可搜索性。
2. ACTIVE/DISABLED、未申请 Developer、全部合法 Developer 状态、SYSTEM/CLOSED/未知目标，以及缺失/损坏结构和目录归属不一致。
3. 普通 USER、Developer、Reviewer、仅 App 搜索或运维权、部分管理员、错误 audience、失效代际和撤权前签出的旧 JWS；未授权先于目标读取。
4. 查询与管理员撤权、账号变化、邮箱解绑和新归属竞争，结果符合真实提交顺序；故障不返回成功空集合，查询不改变目标业务状态。
5. 空选择、双选择、未知/重复字段、非法邮箱、超长输入、限流和 private/no-store。真实 Mongo、生产 Wire 和生成 HTTP/gRPC 客户端完成验收。

<a id="auth-039-delivery"></a>

#### 范围与选型决定

本增量承接 [Console 人员治理与共享人员定位](../../console/use-cases/UC-CONSOLE-015-manage-platform-governance.md#人员治理工作台与共享人员定位)。在本 UC 内新增独立方法，不新建人员身份或另一份目录。正式主体及治理命令的目标始终是 Auth ID；产品“开发者 ID”对应 [UC013 的 developerHandle](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011)，不是另一个 authId，也不授予权限。

首期完整平台管理员可按 Auth ID、developerHandle 精确或前缀查询所有可披露 USER。前缀至少 3 个字符；Auth ID 的字符计数为 Unicode 码点，handle 为 ASCII 字符。不得用无输入查询分页浏览全目录。用户优先片段、实现困难允许前缀回退；基于下述索引实测采用前缀。本节 BR-USR-006–011 和新方法已获授权实施，既有 BR-USR-001–005 不变。

| 方案 | 用户体验 | 读取与索引成本 | 首期建议 |
| --- | --- | --- | --- |
| 完整 ID 精确匹配 | 已知完整值时零或一条 | 唯一索引点查 | 提供 |
| 至少 3 字符的连续前缀 | 需记得开头；不能只输入中段；可分页逐步定位 | 现有规范键上的有界索引范围读取 | 采用，按用户允许的前缀回退 |
| 任意位置连续片段 | 只记得中段也能找；与前缀的结果不同 | 普通 B-tree 不能直接按片段定位；有界扫描会产生更多空页，专用倒排索引需要另行设计更新和一致性 | 首期不提供；不能将 UI 的“模糊”默认为片段匹配 |

**片段方案检查。** 当前主体 `auth_id_unique` 和归属 `developer_handle_unique` 都是 B-tree 唯一键；前缀可定位连续索引区间，任意片段不具有这种区间。2026-11-25 使用独立 Mongo 8.2.12、各 100000 条合成主体/handle（非生产分布或生产容量测试）实测：每窗口固定读取 200 键，Auth ID 片段 `fff` 获得至少 20 个命中需扫描 65600 键/328 窗口，handle 片段 `999` 需 11000 键/55 窗口；两者第一页均无命中。根查询虽是覆盖 IXSCAN、单窗口仅 200 键，片段仍需线性跨窗口过滤；没有匹配时最坏要走完整索引，不能将第一页空集合报为“无匹配”。不少链会先耗尽当前限流/游标时限。至少 3 字符不保证选择性，也不能将此变成低成本的索引片段搜索。

实现可靠且可交互的任意位置匹配需要另设计 n-gram/倒排投影、历史回填、与永久 handle 占用/账号关闭的一致更新及有界求交，属于新增数据同步和索引成本。首期使用已有组件的精确＋前缀，不把跨全索引的自动翻页、无界正则或全量加载当兜底。实测根计划无 COLLSCAN/SORT；该实验只证明访问路径和窗口数量，不将本机毫秒数作为生产 SLA。

独立 `app.application.search`、suspend/restore、Reviewer、Developer 或 owner 资格不允许调用新方法。首期独立应用目录角色继续向 [App UC051](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md) 提交已知完整 `adminAuthId`，不获得人员候选。完整管理员在 Console 应用筛选中复用本方法时，Auth 仍只按自身完整管理员边界鉴权；实际应用查询另由 App 校验 `app.application.search`。Auth 不据此确认其 App 权限，不把人员命中解释为当前应用管理员。

#### 新方法与投影

正式 RPC：`auth_center.v1.managed_user_search.ManagedUserLookupService/LookupUsers`，HTTP/JSON `POST /v1/managed-users:lookup`，body=`*`；外部沿既有 `/auth-center` 前缀。沿现有 managed_user_search package 新增独立 service、消息和路由，不修改旧 `ManagedUserSearchService/SearchUsers` 的请求、响应、零或一条及拒绝未知字段行为。统一 API 基线已固定为 `f8f96a0f9463d0658d017bf43fcb0ad58a5ba7a4`，本节输入及 wrapper 字段由独立 `managed_user_lookup.proto` 生成，旧 managed_user_search.proto 及其生成物逐字节保留。Auth 本地交付和验收见下节。

```text
LookupUsersRequest {
  oneof selector {
    authId: string
    developerHandle: string
  }
  matchMode: EXACT | PREFIX       // UNSPECIFIED/未知值拒绝
  pageSize: int32                 // PREFIX 省略/0 为 20；1..50；EXACT 仅 0
  pageToken: string               // 省略/空为首页；最多 4096 UTF-8 字节
}
ManagedUserLookupItem {
  authId: string
  developerHandle: nullable string
  accountStatus: ACTIVE | DISABLED
  developerStatus: nullable DeveloperStatus
}
LookupUsersResponse {
  items: ManagedUserLookupItem[]
  nextPageToken: string           // 无续页为 ""
  asOf: UTC timestamp            // 本页一致观察时间
}
```

分页字段只用于 PREFIX。EXACT 结果始终为零或一条，pageSize 必须省略/0，pageToken 必须省略/空，响应 nextPageToken 固定为空。无 email、用途、状态筛选、permissions、sort、offset、totalCount 或任意表达式输入。邮箱继续只调用旧精确入口；邮箱命中后需要 handle 的管理员可用返回的 Auth ID 调用本方法 EXACT 读取，第二次结果代表新的观察，不能合成为原邮箱快照。

developerStatus 复用现有 nullable 字符串包装协议，非 null 时只允许 UC002/023/024 的 PENDING、APPROVED、REJECTED、SUSPENDED、WITHDRAWN；未申请为 null。developerHandle 为 UC013 已确认归属的规范小写值，无合法占用且无历史占用证据时为 null，不能返回空字符串。历史 APPROVED 无 handle 是合法 null，不能反推其未申请。

Proto 两个可空字段均为 `google.protobuf.StringValue`；native gRPC 的 wrapper 缺失表示 null，存在时携带非空合法字符串。ProtoJSON 中 wrapper 序列化为字符串标量，不是 `{value: ...}`；新响应明确沿用 `EmitUnpopulated: true` 的 HTTP 编码，因此缺失 wrapper 输出显式 JSON null，items 空集合输出 `[]`，nextPageToken 输出 `""`。accountStatus 复用现有 AccountStatus enum，其 JSON 名称仍是 `ACCOUNT_STATUS_ACTIVE` / `ACCOUNT_STATUS_DISABLED`，不是另造短字符串。Proto owner 需与 Auth HTTP 编码、Console 生成器验证这些 presence 语义；不得仅凭 proto3 optional scalar 推定默认编码会输出 null。旧响应编码不变。

<a id="br-usr-006"></a>

#### 依赖、验收与交付顺序

1. **现状检查。** 复用当前 managed-user-search 身份链、严格传输和 `RequireAdministratorTx`；Auth HEAD 的主体唯一索引、UC013 两个归属唯一索引和开通/补设证据可支撑读取。新增编排、handle 最小投影、有界索引分页、游标加密认证/密钥和限流；当前代码没有本方法或其公开路由。须验证 index collation 和查询计划；复用现有唯一索引，不新增 handle 投影、回填或复合索引。无需目录副本、邮箱改造或账号迁移；新增索引及依赖就绪不等于可启用。
2. **授权和顺序。** 用户已确认首期独立目录角色保留完整 Auth ID，并授权片段评估后按当前组件可交付性采用前缀回退、补齐 UC 后开始 Auth 实现。先接受本增量、脚本生成开工 brief，再实施。Auth owner 与 Proto owner 固定现有 package 中的新 service/RPC、oneof、match enum、分页、wrapper presence、稳定 reason 和 HTTP 注解，交统一 API 版本，按后端 → Gateway → Console 串行联验。
3. **Gateway 门禁。** 新方法目标为 Admin Console。现有 `consoleSurfaces: [ADMIN]` 是否仍同时生成 public API 路由由 Gateway owner 核对；仅有 ADMIN 标签不证明 Admin-only 暴露。需明确精确 surface/路由表达并验证 Developer/public surface 的阻断；即便能抵达 Auth，也仍须完整管理员在线复核。可表达性未闭合前不启用新路由，不通过扩大全包认证或 App service 权限解决。
4. **既有接口回归。** 真实生成 HTTP/gRPC 客户端证明 SearchUsers 的原选择、零或一条、原字段集合、不返回 handle、严格未知字段和邮箱当前绑定规则均不变；EXACT/PREFIX 新请求不能被旧入口接受。新方法开关关闭时旧入口继续工作；启用缺依赖/密钥拒绝启动。
5. **匹配与投影。** EXACT 覆盖 Auth ID 原值、handle 大小写等价与零/一条；PREFIX 覆盖 2/3 码点边界、256 字节边界、大小写敏感 Auth ID、非 ASCII/组合字符原值及 handle 非法首位/字符/32 字符边界。中段相同不命中，合法 Auth ID 的元字符仅字面比较。覆盖普通 USER 的双 null、历史 APPROVED 无 handle、所有合法 Developer 状态、DISABLED、SYSTEM/CLOSED/未知及 CLOSED 保留 handle；原生 wrapper absence 和实际 HTTP JSON null/enum/空集合逐项验证。
6. **索引与分页。** 真实 Mongo explain 证明受约束索引范围，无 COLLSCAN/无界 SORT；同一前缀超过 200 根键、SYSTEM/CLOSED 密集区、20/50 条满页、短页及空页可继续，走完整链不漏合法项且无重复；停在页满位置不能跳过预取项。无穷尽证明时不能用空 token 截断；所有合法候选被读完后终止，EXACT 固定空 token。并发新增、handle 补设、禁用、注销符合本页观察，不宣称跨页冻结。
7. **授权、游标与秘密。** 普通用户、仅 App search/suspend/restore、Reviewer、部分管理员、错误 audience、service/OAuth 全拒绝。真实管理员撤权/禁用先提交后新旧 JWS 和续页不返回人员；查询先提交可返回原观察。权限撤后再授/不相关共享 revision 变化使旧 token 失效。篡改、错 actor、错查询/类型/mode/pageSize/用途、过期、密钥轮换、未知 codec 均正确拒绝；有效 JWS 正常换发可继续。空页续游标不能泄露被排除的 CLOSED/SYSTEM ID，独立 AES-GCM 向量和 256 字节 opaque ID 的编码上限需验证。非法请求和 401/403/400/413/429/503 均 no-store，日志不含原值/目标/token。
8. **损坏、额度与真实链。** 缺归属但有历史证据、重复/悬空归属、损坏主体/状态/时间及索引/存储/提交故障整页 503，无成功空结果、部分列表或 token；不通过读取修复。HTTP/native gRPC 共享额度、prefix 附加额度、全局/4096 桶边界、空闲回收和重试提示可验。生产 Wire、真实 Mongo replica-set、生成客户端及管理员角色的 Console Cookie → Gateway → Auth 全链分别验收；选择后的专用 Get 与正式命令不得使用候选作为 revision 或资格证明。


<a id="auth-039-lookup-delivery"></a>

### 单输入聚合查询（2026-11-28，ACCEPTED）

平台人员治理用一次查询收齐适用的 Auth ID 精确／前缀、已验证邮箱精确和 developerHandle 精确／任意位置连续片段的命中。由 Auth 在同一页的事务内判断和去重。接口、最高命中类型、固定优先级、输入规范化、分页和错误由 [聚合查询读契约](../query-contracts/managed-user-directory-search.md) 约定。保留 `SearchUsers` 和 `LookupUsers` 的请求、响应、限流、权限及既有启用方式。

#### 调用人和候选边界

新方法沿 [BR-USR-001](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-001)、[BR-USR-006](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-006) 的 SESSION → Auth audience USER JWS 精确门禁。每页在既有 Auth 认证事务中复核当前 ACTIVE 操作人、账号代际、完整四项管理员资格及共享 permissionRevision，提交确定后才释放结果。撤权先提交则不返回结果。独立应用目录、App 运维动作、Reviewer、Developer、owner 或 App service 身份均不能借单输入方式访问人员目录。传输体积和形状可提前拒绝，业务条件、游标和目标读取须在身份和在线权限复核之后；新方法独立限流。

候选为当前 ACTIVE/DISABLED USER，按 [BR-USR-003](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-003)、[BR-USR-007](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007) 校验主体和 handle 归属。Developer 暂停或退出不释放占用，在 USER 仍可披露时保留 handle。尚未申请或历史合法无 handle 的用户可由 Auth ID 或当前已验证邮箱命中。SYSTEM、CLOSED、待验证或已解绑邮箱不披露。发现应有的权威记录损坏则整页失败。片段字段及索引不决定谁拥有 handle，也不决定账号可见性。

首期为 Console 人员治理提供新查询。仅有应用目录权限的角色继续按 [App UC051](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md#正式接口与输入) 直接提交已知完整 Auth ID。应用管理员筛选中已有的管理员 ID 定位保留其入口。本增量不批准该筛选扩展到邮箱，也不授予独立应用目录角色候选查询。产品侧参见 [Console UC015](../../console/use-cases/UC-CONSOLE-015-manage-platform-governance.md#人员治理工作台与共享人员定位)。

#### Mongo 片段索引

沿用已确认 handle 的唯一归属文档 `auth_developer_handles`。在可查询的当前占用行保存 `searchGramVersion=1` 和 `searchTrigrams`，后者为规范小写 handle 的全部相邻 3 字节窗口，去重后以 binary 顺序保存。UC013 字符集最多 38 种，最长 32 字节，每条最多 30 个 3 字节 ASCII 键。重复片段只存一次，不为每个偏移或全部子串增加键。保留原 Auth ID、handle 唯一索引和审计证据。新增 simple collation 部分复合多键索引 `(searchTrigrams ASC, authId ASC)`，仅收录版本 1 行。authId 必须为单值。终止占用和无 handle 用户没有搜索投影。

对已规范化的片段，任一查询三元组必然出现在真实命中的 handle 中。每条候选查询将一个三元组固定为等值条件，按 Auth ID 做索引范围读取，限制返回的根候选并指定预期索引。为缓解常见前缀，首页建议从片段的首、中、末位置各取一个去重后的三元组，每个最多探测 9 个索引键，选探测计数最小的键，打平时按 binary 顺序。探测本身用相同索引与查询超时，不做全分区计数。游标固定所选键。即使三个键都高频，仍按层级和扫描预算续页，不扩大到全目录或宣告未穷尽区间为空。

对片段候选，在当前事务核对映射行、投影版本及从权威 handle 重算的三元组列表，检查完整连续 `contains`，再校验拟返回候选的 USER 和当前归属证据。`abc-bcd` 同时包含 `abc`、`bcd`，却不匹配 `abcd`。甚至把所有三元组交集作为 Mongo 过滤也不能替代完整复查。其过滤还可能在服务的候选预算之外扫描索引。根候选查询须使用二进制索引范围，禁止阻塞排序或集合扫描；补读用现有唯一键和有界历史读取。Auth ID 前缀复用现有索引，邮箱仅走当前完整地址唯一索引。

| 方案 | 落地和代价 |
| --- | --- |
| 现有唯一 B-tree 加区间内字面比较 | 前缀直接定位。任意位置片段缺少连续键范围，即使每页有限，缺失或低频查询仍可能遍历整个索引。 |
| 现有归属行的三元组多键索引 | 推荐。Mongo 自动维护派生索引键，首次申请和历史补设可共用事务写入路径。多键索引每条最多 30 键。需要回填、版本就绪校验和高频片段续页。仅为 handle 承担存储成本。 |
| 独立 `(trigram, authId)` 倒排集合 | 可得到同样的有序范围。每个占用需事务写入最多 30 条额外记录，关闭、恢复和回填须维护跨集合一致性。作为内嵌索引无法通过现网查询计划验收时的备选。 |
| 全部子串或外部全文组件 | 最长 handle 有最多 465 个长度至少 3 的子串位置。独立搜索服务还引入同步延迟和额外依赖。当前查询只需要字面片段，不采用。 |

隔离实测使用本机 Mongo 8.2.12、100,003 条合成 handle。索引 `(searchTrigrams, authId)` 在常见 `dev` 首页及续页和 `999` 候选窗口均检查 200 键／200 文档，计划为 IXSCAN、FETCH、LIMIT 等，无 COLLSCAN 或阻塞 SORT。不存在的 `zzz` 检查 0 键／0 文档。旧唯一索引的首个 200 行窗口对 `999` 无命中。实测也复现了上述三元组交集假阳性。该数据分布用于核对访问路径，不代表生产时延、容量或频率。

#### 写入、回填与恢复

1. **写入。** 保留 UC013 的唯一约束及归属证据。首次申请、历史补设在现有 Auth 事务中同时写入占用行、搜索字段与审计。失败或重试不产生孤儿投影。未占用 handle 的历史账号不合成名字。禁用、恢复、Developer 暂停和退出不改 handle 投影，查询仍实时判定披露范围。
2. **关闭。** UC025 确认 CLOSED 的事务中按已核对的归属行撤下搜索字段并保留永久占用。现有写入点为 writeTerminalTx。在后续清理将占用行改为 terminal，以及终止账本恢复重放永久占用时，终止行不携带搜索字段。每页仍以主体权威状态屏蔽 CLOSED，索引维护不承担最终隔离。
3. **升级。** 新查询开关默认关闭。先保证所有会写占用、关闭或重放的实例和离线工具都支持版本 1，结束旧 writer，再开始有界回填。维护命令按唯一 Auth ID 键顺序记录 checkpoint，批次大小建议 100，短事务分批取当前事实、重算后条件写入。竞争时重读或重试，绝不重新创建已经终止的占用、修改业务状态、覆盖审计。坏数据暂停就绪并报告受控修复，不能以跳过作为成功。
4. **验证覆盖。** 验证器从权威占用行按同样规则分批复算，与存储版本和三元组逐条比较，并核对当前主体和终止占用。依靠新 writer 全部上线、handle 不改名及与业务事务原子维护，分批检查期间的后续变化仍保持投影不变量。完成双向检查和实际索引计划验收，才写入带索引代际的就绪标记。索引缺失、版本不对、运行时标记不可用或批次不完整均不得将新查询视为完整。每页事务检查当前标记，游标绑定该代际。实时点查无法证明未进入候选列表的投影不存在缺项，完整性依赖覆盖校验及受控写入。发现异常或未经验证的写入后撤销标记并全量重核。
5. **降级与恢复。** 回滚到不维护投影的 writer、从备份恢复或重建索引前，关闭新入口并撤销当前就绪代际。旧接口可继续使用自己的既有路径。保留已生成字段和永久占用，无须逆迁移。重新开启须完成重核／回填、终止账本重放及索引验证，用新代际拒绝旧游标。不得把临时只返回精确／前缀结果包装成同一个聚合方法的完整结果。

#### 验收与实施顺序

- 验证同一输入可跨多路命中。用不同输入覆盖 Auth ID 精确、邮箱精确、handle 精确、Auth ID 前缀、handle 片段的固定顺序。同行只带最高命中类型，显式 pageSize 小于 3 拒绝。覆盖同一 Auth ID 多路重叠、handle 中段／末尾、数字或符号开头片段、大小写差异、三元组假阳性、短 Auth ID、opaque ID 与邮箱形状重叠，以及失效邮箱归属。新响应不附邮箱字段或查询回显，保持正式 Auth ID 原值。
- 真实 Mongo `explain` 检查三元组稀有、高频与不存在的键，首／续页走选定索引。验证较高组跨页后较低组去重、预读不越过、每页 200 根候选限制及有界补读、空页续读到真正穷尽。模拟新增、补设、禁用和关闭，不承诺跨页快照。
- 注入回填中断、并发首次占用/补设/关闭、终止账本重放、坏投影、缺索引、代际回滚与克隆恢复，验证可续跑且无遗漏，验证旧接口在新读关闭或索引未就绪时仍可使用。覆盖撤权提交、重授、换调用人、换查询及游标泄漏防护。
- 2026-11-28 用户确认 developerHandle 使用至少 3 个 ASCII 字符的任意位置连续片段，Auth ID 保留精确与前缀。按查询契约实施单输入聚合、精确优先及去重，应用筛选沿旧接口。生成实施 brief 后先验收 Auth/Mongo，再对齐统一 Proto、Gateway Admin-only 路由及 Console。

<a id="auth-039-directory-delivery"></a>
#### Auth 本地交付

Auth 提交 `e9a37bb9a658fe9e9db37b3f9cbe24805ed9d4a2`，固定工作版 API `9f7beb473b5f7f7c8afd599c31fa9f1f4e9cdc62`。Auth 的原生 gRPC 和 HTTP 已接线。新增查询默认关闭，并独立于旧两项接口开关。隔离联验镜像标签为 `iwut-auth-center:uc039-directory-e9a37bb-api9f7beb4`，ID 为 `sha256:43571039f81b99acaa08576a12ef7b94fe24935556ff815b001a6784503067aa`。

把所有占用和关闭写入进程切到具备维护投影的版本后，对目标 Mongo 运行 `auth-center migrate-managed-user-directory apply`，用 `status` 核对已到 `READY`。命令按批次记录断点，先补齐占用行，再从占用行和 USER 两侧验证覆盖。发现坏投影先保留权威记录并排查，修复后重跑。回滚写入进程、恢复数据库或重建索引前，关闭新增入口并执行 `invalidate`，再按完整流程校验新代际。

联验环境启用 `AUTH_MANAGED_USER_DIRECTORY_ENDPOINTS_ENABLED=true`，通过 secret 注入独立随机 32 字节的 base64 `AUTH_MANAGED_USER_DIRECTORY_CURSOR_KEY`，沿用已有用户端点和 Auth audience 身份签发配置。Gateway 与 Console 端到端验收继续按各自工作包记录。

验证通过 `make check`、全仓 `make test-race`、隔离真实 Mongo 的新旧查询、handle 和关闭定向 race 回归，以及 Auth 生产 Wire 的 HTTP/native gRPC 验收。覆盖回填断点、反向覆盖缺失归属、闭合状态、固定优先级、空页、显式 null、严格输入和独立限流。

### 人员治理统一表格（2026-11-28，ACCEPTED）

<a id="proposed-personnel-governance-table"></a>

[Console UC015](../../console/use-cases/UC-CONSOLE-015-manage-platform-governance.md) 将六个页面级分区汇入一张表，六类治理详情及写入保持各自入口。Auth 新增独立只读查询，复用 [UC021 既有管理员名单范围](../use-cases/UC-AUTH-021-manage-platform-administrators.md#proposed-platform-administrator-roster) 与本 UC 已接受的聚合搜索分页。清空搜索回到管理员名单。首版无全员空条件枚举及额外服务端筛选。查询与选型见[人员治理表格契约](../query-contracts/personnel-governance-table.md)。

每次请求在线复核当前完整平台管理员。选页与开发者 ID、账号状态、Developer 资格及四类权限摘要来自同一 Auth 事务，同一用户只占一行。权限摘要说明平台管理员资格的授予及有效状态，以及应用审核、应用运维和脚本三类的已授予数与有效数。表格仅用于观察，正式 Auth ID 继续交给现有六个专用 Get，管理命令、修订和原接口线格式均保持既有契约。独立应用目录、Reviewer 或脚本角色不获得表格读取资格。

用户已确认本期范围。验收覆盖稀疏管理员的索引计划、全分支去重与空页续读、合法空值和零值、独立权限部分授予以及已禁用但保留 grant、部分平台管理员集合损坏、撤权后续页拒绝和旧客户端严格解码。Auth 与统一 Proto 对齐后验收 Mongo 索引、事务和实际传输，再交 Gateway Admin surface 与 Console 联验。

#### 统一表格后端交付

Auth 提交 `220154fae8083889f2e888c67bb986ec4de1ec39` 固定 Proto 工作提交 `b7391479ad55993146ffe01d3e6d811f7a4b4142`。本地联调镜像为 `iwut-auth-center:uc039-personnel-220154f-apib739147`，ID 为 `sha256:f58fd5189094903ffc60d8874b01104c2d6a598e1cda9b652dbe89e219ae3c0a`。生产 Wire 的 HTTP 和原生 gRPC 生成客户端验收、隔离 Mongo 的新旧管理员和目录查询专项（含 race）、`make check` 与 `make test-race` 已通过。

打开 `AUTH_PERSONNEL_GOVERNANCE_ENDPOINTS_ENABLED` 并配置独立的 `AUTH_PERSONNEL_GOVERNANCE_CURSOR_KEY`。Auth 启动创建管理员名单复合索引，名单无需回填。搜索沿用已有 READY 状态，部署和 HTTP／gRPC 细节见[表格契约](../query-contracts/personnel-governance-table.md#权限续页与详情)。正式 Gateway 路由与 Console 预览按各自验收记录交付。

## 业务规则（UC-AUTH-039 权威正文）

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-001 -->
### BR-USR-001：治理专用且在线复核

先校验可信身份及当前完整管理员资格，再校验业务输入和定位目标。App audience、service/OAuth 凭据、部分管理员权限集合及失效账号代际均不能充当此入口的管理身份。旧管理 JWS 在管理员撤权提交后发起的新查询必须拒绝。

管理者撤权、账号变化与查询使用既有 Auth 认证事务协调边界确定提交顺序。查询先确认提交可返回该次观察；撤权先提交时后续查询不得返回人员结果。该在线检查独立于短期 JWS 的剩余有效期。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002 -->
### BR-USR-002：精确选择与当前绑定

Auth ID 按既有治理 ID 边界验证，非空、合法 UTF-8、最多 256 字节、无首尾空白，原值精确匹配。不改变大小写、不 trim 后匹配、不从 ID 格式推导身份。

邮箱使用 [UC011 的地址规范化与唯一性](../use-cases/UC-AUTH-011-set-and-activate-email.md#br-eml-002)。去首尾 ASCII 空格、验证现有 ASCII 地址语法后完整地址转小写；保留 `+tag` 和点号，沿既有规则处理长度及非法地址。只在现行 v3 已验证绑定中精确查找，登录邮箱和非登录已验证邮箱均可定位同一账号。待验证操作、解绑后的历史、已退役邮箱记录不参与搜索。

邮箱绑定命中后先核对归属主体。合法 CLOSED 主体按 BR-USR-003 排除；ACTIVE/DISABLED USER 须在同次观察验证绑定与当前目录的归属、唯一性和结构。合法地址没有绑定返回空结果；悬空绑定、重复地址或应有目录损坏返回不可用。邮箱角色、解绑或换绑并发时只能返回合法提交顺序中的一个当前绑定结果。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-003 -->
### BR-USR-003：最小披露与账号状态

仅返回 ACTIVE、DISABLED USER 的 authId、accountStatus 和 developerStatus，Developer 状态沿用 [UC002](../use-cases/UC-AUTH-002-batch-get-developer-statuses.md) 的合法枚举，未申请为 null。按 Auth ID 定位不读取邮箱或动态 Profile，用户没有可用展示名也能被定位。

合法 SYSTEM、CLOSED 或不存在的 Auth ID 返回成功空数组。命中合法 CLOSED 主体的待清理邮箱同样返回空数组；依照 UC025 保留和清理，不能据历史邮箱追踪已注销账号。目标应有的主体、状态或 Developer 结构损坏返回不可用。

返回内容不含邮箱地址或地址列表、姓名等动态 Profile、学号、校园依据、Developer handle、权限集合、认证材料或账号生命周期收据。搜索摘要不含可用于写入的 revision；选中目标后使用现有专用治理 Get 获取当前版本及状态，再执行正式命令。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-004 -->
### BR-USR-004：一致观察与有界读取

每次查询在同一 Auth 认证事务边界取得操作人资格、必要目标事实、邮箱归属和服务端 asOf。只按 Auth ID 或规范邮箱唯一索引定位，检测重复命中最多读取两条；命中邮箱后复用最多十条已验证绑定的有界目录核对。保持目标账号、邮箱、权限及 Session 的业务数据不变，在线管理者复核沿用既有认证栅栏。

成功提交后才释放结果，存储故障、记录损坏或提交结果未知返回不可用。未知目标的成功空集合与依赖失败有明确区别。结果只是该次观察，后续换绑、禁用、退出或权限变化由正式治理命令重新判断。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-005 -->
### BR-USR-005：输入、限流与秘密边界

请求上限 16 KiB，拒绝 query string、未知字段、重复字段和重复 oneof 分支。完整邮箱只进入请求体；访问日志不记录原始请求体、selector 值、邮箱、Session 或 JWS。结构化访问日志可记录 actorAuthId、方法、selector 类型、命中数量、结果分类和 traceId，复用现有日志保留配置。

按已认证 actorAuthId 有界限流，初始每分钟 60 次、最多 4096 个桶；容量耗尽也返回限流，不创建按邮箱或目标 ID 增长的桶。成功和错误均 private, no-store。入口由独立默认关闭的 `AUTH_MANAGED_USER_SEARCH_ENDPOINTS_ENABLED` 控制，启用要求既有用户端点与身份签发配置可用。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-006 -->
### BR-USR-006：候选读取的管理身份与披露边界（ACCEPTED）

新方法只接受 Session 换发的可信 Auth audience USER JWS 和精确 `auth.account.manage`，按 BR-USR-001 在最终 Auth 认证事务内在线复核 ACTIVE、当前 accountRevision、当前 permissionRevision 和完整四项管理员资格。每一页重新复核，不只在首页或凭据签发时复核。App audience、service/OAuth 凭据、部分 bundle 或独立 App 角色均拒绝；不得给 App 服务新增绕过该条件的转发身份。

先确认当前完整管理员资格，再验证业务查询/游标并读取目标；体积、编码及消息形状等传输解码门禁可提前拒绝非法消息；合法消息的业务条件及游标在在线资格复核后验证。管理员撤权或禁用先提交时，该旧 JWS 的后续调用不得释放人员结果。仍具备完整资格但共享 permissionRevision 已变化时，旧游标失效；撤销再重授不能恢复旧游标。查询与撤权按现有认证栅栏确定提交顺序，事务成功提交后才释放结果。

每项只披露上节四字段。候选范围为 ACTIVE/DISABLED USER，目标无需有邮箱或 Developer 资格；SYSTEM、合法 CLOSED 和未知主体不披露。账号状态和 Developer 状态分别校验，不因 SUSPENDED/WITHDRAWN 隐藏仍存在的 USER，也不把 handle 当作资格证明。合法 CLOSED 的永久保留 handle 不参与结果。损坏主体、悬空 handle 归属或应有证据矛盾为整次不可用，不能隐去后返回成功空集合。

不披露邮箱、名字/Profile、认证依据、权限、账号/权限/Developer revision、开通/退出时间或收据；不返回命中总数。结果不含写基线。点击候选后仍对返回 Auth ID 调用当前分区的专用治理 Get，正式命令再次鉴权及 CAS；已有目标详情可通过本方法 EXACT 重新读取摘要。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007 -->
### BR-USR-007：两类 ID 的字面匹配与归属（ACCEPTED）

Auth ID 的完整值继续按 BR-USR-002 的 opaque UTF-8、首尾无空白及最多 256 字节原值校验和匹配；PREFIX 另要求至少 3 个 Unicode 码点。保持大小写和 Unicode 原值，不做 trim、大小写折叠或 Unicode 归一化。前缀从第一个码点起连续匹配；中段相同不命中，不推断 UUID 或学校账号格式。

developerHandle 的 EXACT 复用 BR-DEV-011 完整格式及 ASCII 小写规范化。PREFIX 同样要求 3–32 字符、首位英文字母、后续英文字母/数字/`_`/`-`，不 trim；合法大写输入先转规范小写再匹配。不得放宽为小于 3 字符、数字开头或任意 Unicode。

查询值都是字面值，不执行正则、通配、token 分词或路径解释。Auth ID 中本来合法的 `*`、`?`、`.` 等按其字面值比较；handle 中不合法的字符拒绝，而非当作操作符。二选一 selector 缺失/重复、空值、未知 mode、超界及未知字段均非法。

Auth ID 从主体唯一键定位；handle 只从 UC013 的 `auth_developer_handles` 当前永久归属定位，不从 Profile、开通审计或客户端 supplied ID 反推。可披露 USER 的 handle 需在本次事务按 UC013 核对唯一归属与已有开通/补设证据；不存在占用且没有要求存在占用的历史证据才返回 null。存在历史证据但归属缺失、重复归属、非法规范值、归属主体不一致或 status=null 却占有 handle 均返回不可用，不修复、不重占、不返回猜测值。合法 CLOSED 依 UC025 验证后排除，不通过其旧审计恢复账号。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-008 -->
### BR-USR-008：索引、有界扫描与稳定排序（ACCEPTED）

EXACT 使用既有 Auth ID 或 handle 唯一索引点查，重复检测上限两条。PREFIX 使用 simple/binary collation 的有界前缀索引范围，边界必须覆盖字面 UTF-8 前缀而不折叠字符；禁止全表扫描、无界正则或先加载全目录再过滤。Auth ID 使用 `auth_principals.authId` 唯一索引；handle 使用归属集合的规范键唯一约束，按全局唯一 developerHandle 升序即可实现下述 tuple 的相同顺序，无需新增复合索引。保留原 handle/authId 两个唯一约束，不复制 handle 到主体或另建搜索权威。

Auth ID 结果按 authId 的 binary 升序，handle 结果按 `(developerHandle, authId)` binary 升序，无相关度或状态排序。使用严格大于上一位置的 keyset，禁止 offset。主案不增加独立搜索服务或数据回填；实现前须验证主体索引的实际 collation 与查询一致，索引缺失/构建失败不得启用新入口，不能静默退回 COLLSCAN。

每页至多检查 200 条根索引候选，至多返回 pageSize 条。根候选包含需排除的 SYSTEM/CLOSED；必要的每候选主体/handle/历史完整性核对为固定数量的索引点查，重复检测和历史读取复用 UC013 的有界约束，不能附带全量邮箱/权限/Profile。页满或扫描预算耗尽时，以最后实际处理的根键生成续页，不能以已预取但未处理的末键跳过合法候选。扫描预算不包含任意不受控的第二次全表遍历。

允许短页或空页附带非空 nextPageToken；未确定穷尽时可返回续页，末次空页后终止。只在确已耗尽本查询范围时返回空 token。数据损坏导致整页失败，不能仅跳过损坏行并推进游标。根扫描、按键补读和事务均受现有请求超时约束；记录预算和超时必须在真实 Mongo 验收中可验证。

每页在同一 Auth 认证事务观察操作人、根候选、目标状态及归属，返回本页服务端 asOf；不承诺跨页冻结。现有键不改名，状态变化、注销及新建可使后页内容变化；位于已越过位置的新账号/新补设 handle 需要重新首页查询才可发现。无并发变更时跨页完整、稳定、无重复；每页也不返回同一 Auth ID 两次。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-009 -->
### BR-USR-009：权限绑定的游标与失效（ACCEPTED）

游标为服务端生成的有认证 opaque token，最长 4096 字节；绑定格式版本、固定用途 `MANAGED_USER_LOOKUP`、actorAuthId、actor accountRevision、当前 permissionRevision、规范 selector 类型/查询值摘要、matchMode、有效 pageSize、上次实际扫描位置及首次签发/到期时间。PREFIX 续页必须携带原查询与相同有效 pageSize；等价 handle 大小写使用同一规范查询。EXACT 不接受游标。

首版使用 AES-256-GCM 和独立 32 字节随机密钥，不复用 USER JWS、密码或 OAuth 密钥；每次签发使用新的随机 96-bit nonce，认证标签通过后再解释载荷。只认证不加密会暴露空页最后扫描的 CLOSED/SYSTEM 键，故游标同时要求保密与完整性；调用方按不透明值处理，服务不记录或回显载荷。固定版本/用途作为 authenticated additional data，查询摘要使用确定性、无歧义的长度前缀编码；具体 codec 由实现固定并提供使用公开测试密钥/nonce 的跨语言向量，测试 nonce 不用于生产。初始链固定 10 分钟有效，续页沿用首次到期时间，不滚动续期；轮换密钥令旧游标失效，可从首页重新查询。

先在线复核当前身份和完整管理员资格，再检查游标的主体/代际/权限/查询/用途/排序位置/时效。缺权限仍为 403，失效身份为 401；仍有资格时的篡改、过期、换主体、换条件、换 pageSize、权限版本变化或错误用途统一为非法游标 400，不泄露失败字段，也不尝试从 token 恢复旧权限。不同 JWS 的正常轮换不强制失败，只要当前 Auth ID、账号/权限代际及查询绑定均一致；客户端仍按自身 Session/Query 隔离清场。

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-010 -->
### BR-USR-010：传输、额度与错误（ACCEPTED）

原生 gRPC 与 HTTP/JSON 的请求上限 16 KiB，严格拒绝未知/重复字段、重复 selector、未知 enum、query string 和非单对象 JSON；pageToken 及输入不进入 URL。沿 BR-USR-005 的私有内存、private/no-store 和日志秘密边界；日志仅记录操作人、精确方法、ID 类型/模式、结果数、结果分类、耗时和 traceId，不记录查询值、handle、目标列表、token 或身份材料。

新方法使用独立的每实例每已认证 actorAuthId 每分钟 60 次额度，PREFIX 再受每 actor 每分钟 30 次额度；新方法每实例全局每分钟 300 次。旧 SearchUsers 的限流器、额度及观察行为不变，新请求不消耗旧入口额度。账号桶最多 4096，空闲 2 分钟回收，桶容量耗尽拒绝而不创建更多键；不能按查询值、目标或 token 新建桶。HTTP/native gRPC 共用同一限流器，事务自动重试不重复计费。多实例首期为各实例有界额度，不宣称全局一致；扩容前另核总预算。当前资格校验之后、实际候选扫描之前消耗新方法额度，错误游标和非法业务输入同样计费。

新方法由独立默认关闭的 `AUTH_MANAGED_USER_LOOKUP_ENDPOINTS_ENABLED` 控制；启用要求旧人员搜索/用户身份链已配置，并提供独立 base64 编码的 32 字节 `AUTH_MANAGED_USER_LOOKUP_CURSOR_KEY`。启用但依赖或密钥非法时启动拒绝；关闭时两种协议均不注册新方法，旧精确接口保持自己的开关和行为。部署和 Gateway surface 就绪后才允许开放，开关本身不授予资格。

| 条件 | reason | HTTP / gRPC |
| --- | --- | --- |
| 缺失/无效身份、账号代际过期 | 沿既有 `USER_IDENTITY_REQUIRED` / `INVALID_USER_IDENTITY` | 401 / UNAUTHENTICATED |
| 当前不具备完整管理员资格 | `MANAGED_USER_SEARCH_FORBIDDEN` | 403 / PERMISSION_DENIED |
| selector、mode、pageSize、编码或输入非法 | `INVALID_MANAGED_USER_LOOKUP_REQUEST` | 400 / INVALID_ARGUMENT |
| 非法、过期或绑定不匹配游标 | `INVALID_MANAGED_USER_LOOKUP_PAGE_TOKEN` | 400 / INVALID_ARGUMENT |
| 请求体超过上限 | `MANAGED_USER_SEARCH_REQUEST_TOO_LARGE` | 413 / RESOURCE_EXHAUSTED |
| 合法输入无可披露命中 | — | 200 / OK，items=[]；PREFIX 可有续页 |
| 任一额度/桶容量耗尽 | `MANAGED_USER_SEARCH_RATE_LIMITED` | 429 / RESOURCE_EXHAUSTED；HTTP Retry-After / gRPC RetryInfo 给出有界重试时间 |
| 必要权威数据损坏、存储/索引/事务故障或提交结果未知 | `MANAGED_USER_SEARCH_UNAVAILABLE` | 503 / UNAVAILABLE |

<!-- 权威位置: use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-011 -->
### BR-USR-011：应用筛选复用与独立角色隔离（ACCEPTED）

完整管理员可将本方法选中的 Auth ID 交给 App UC051 的精确 adminAuthId 筛选；handle 仅展示，不进入 App 正式 ID 比较。独立 App 目录人员不会因应用读取权限而取得 Auth 全用户目录，也不能以 service 调用或前端声称用途绕过 BR-USR-006。App 侧首期筛选继续按 [UC051 精确 adminAuthId](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md#正式接口与输入) 的既有契约；后续提案不构成本期候选权限或内部解析的授权。

如后续接受向独立角色开放候选，需要 Auth 和 App 联合设计另一条受限链：Auth 持有独立授撤/本人发现/签发权威，App 同时校验正式候选读取能力与 `app.application.search`，候选最多覆盖调用者依正式规则可发现应用的当前管理员去重集合。App 负责应用可见范围、当前管理员关系及有界分页；Auth 负责已有 Auth ID 对应的规范 handle 解析与闭合状态，不允许“App 先取全部 Auth 候选再过滤”。客户端 appIds、自报候选或仅当前应用页不能定义服务端完整范围。

该受限响应上限建议为 Auth ID、可空 developerHandle、本页时间和游标；不披露本增量中的账号/Developer 状态、邮箱或治理属性。跨服务解析必须有精确服务权限、每批硬上限、闭合状态规则、授权范围和分页预算，不把本方法开放给任意 App 服务调用。App 的短期 JWS 撤权边界与 Auth 本方法在线管理员边界分别定义，不能宣称两者都瞬时撤权。

这只是后续评审方向，不分配正式 permission ID，不增加 UC027/UC010 公开权限，不新增 Proto 或服务授权。范围是否包含全部可发现应用、SYSTEM/已关闭关系如何排除、关系变更与 handle 读取的跨服务观察、跨页去重/不漏项及撤权上限，须由 App owner 与 Auth owner 给出可执行方案并获用户确认后再交付。首期直接采用完整管理员方案即可实现 Console 选人，不以这项未决能力阻塞。

## 外部引用的业务规则

> 这些规则的权威正文不在本 UC 中，只抽取本次实现需要的条款；规则只有一个定义来源。

### 来自 `UC-AUTH-013`

<!-- 权威位置: use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011 -->
### BR-DEV-011：开发者公开 ID 与唯一占用

产品称“开发者 ID”，契约字段为 developerHandle，由用户填写。输入为 3–32 个 ASCII 字符，首字符必须是英文字母，后续只允许英文字母、数字、`_`、`-`，即 `^[A-Za-z][A-Za-z0-9_-]{2,31}$`。不 trim，不接受空白、中文、斜杠、点或 Unicode 相似字符；只把合法 ASCII 大写转成小写作为规范值，存储与响应均为该值，不另存显示大小写。

规范 handle 在全平台唯一，一个 authId 最多占用一个；例如 Alice 与 alice 冲突。首版不引入保留词表，不把任何名称（包括 official/admin）作为权限或官方背书依据。首版不支持改名、转让、解除占用或回收；账号禁用、Developer 暂停/拒绝或校园认证不释放或共享 handle。任何后续删除功能必须另行明确名称保留策略，不通过 TTL 释放。

只有通过当前账号状态及邮箱门禁后才尝试占用名称；名称已归属其他账号返回 DEVELOPER_HANDLE_TAKEN，不透露其 authId 或邮箱。没有匿名可用性探测接口、预占操作或客户端提供的 handleKey。相同账号与规范 handle 的重复 Apply 幂等；修改大小写不产生新名称，不新增审计。提交另一个合法 handle 返回 DEVELOPER_HANDLE_CHANGE_NOT_ALLOWED，即使目标未占用也不能借 Apply 改名。

缺失/空值/非法格式一律 INVALID_DEVELOPER_HANDLE，不因已经 APPROVED 而省略输入校验；原空请求不再是合法申请。存储冲突分类必须识别具体 handle 唯一约束，不能将任意 Mongo duplicate-key 或未知提交错误伪装成“名称被占用”。

## 配套查询契约（按 spec 显式抽取）

> 这些是当前 bounded context 的查询契约；只有本 spec 显式选择的章节才被抽取。
> 与源文件冲突时，仍以 §溯源 中列出的源文件为准。

### `auth-center/query-contracts/managed-user-directory-search.md`：平台人员目录聚合查询

#### 请求与投影

工作版 Proto 固定独立 `auth_center.v1.managed_user_search.ManagedUserDirectoryService/SearchDirectory`，原生 gRPC 与 HTTP `POST /v1/managed-users:search-directory`（`body: "*"`，Gateway 加 `/auth-center` 前缀）。生成输入为 `managed_user_directory_search.proto`，当前工作提交为 `9f7beb473b5f7f7c8afd599c31fa9f1f4e9cdc62`。本期调用场景为 Admin Console 人员治理。

```text
SearchDirectoryRequest {
  query: string
  pageSize: int32       // 省略或 0 取 20；显式值 3..50
  pageToken: string     // 空为首页，最长 4096 字节
}
SearchDirectoryResponse {
  items: ManagedUserDirectoryItem[]
  nextPageToken: string
  asOf: UTC timestamp
}
ManagedUserDirectoryItem {
  authId: string
  developerHandle: nullable string
  accountStatus: ACTIVE | DISABLED
  developerStatus: nullable DeveloperStatus
  matchType: AUTH_ID_EXACT | EMAIL_EXACT | DEVELOPER_HANDLE_EXACT |
             AUTH_ID_PREFIX | DEVELOPER_HANDLE_CONTAINS
}
```

复用 [UC039 的可空字段和最小投影](../use-cases/UC-AUTH-039-search-users-for-administration.md#新方法与投影)。native 可空 wrapper 缺失表示 null，HTTP 输出显式 null。空 items 输出 `[]`，空 token 输出 `""`。`asOf` 为本页一致观察时间。响应只附该行最高优先的命中类型。无查询回显、邮箱字段、权限、状态版本、总数和排序分值。正式 Auth ID 保持原值，即使其字面形状像邮箱。邮箱类型只表示调用者已提交的完整地址匹配此人在本页的当前已验证绑定，仅向本方法授权的管理员返回。详情及写操作按选中的正式 Auth ID 重新读取专用 Get。

请求只接受一个 JSON 对象或一个原生消息，体积最多 16 KiB。拒绝未知、重复字段、null 字段和 URL 查询参数。query 原始值必须为合法 UTF-8，最长 256 字节，至少包含一个非空白字符。客户端按原值提交。无标识类型、匹配模式、用途、排序或状态筛选入参。

#### 单输入触发的匹配

逐路独立判断输入条件，取并集。一条路径的语法不适用时跳过该路径。只要有可执行路径，就按正常查询处理。没有可执行路径返回非法输入。合法 opaque Auth ID 即使包含 `@` 或点号，仍可命中 ID 路径。邮箱语法失败不能使某个合法 Auth ID 变成非法。

| 路径 | 触发及比较 |
| --- | --- |
| Auth ID 精确 | 按 [BR-USR-002](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 检查原值并区分大小写精确比较。 |
| Auth ID 前缀 | 满足上项 ID 输入边界且至少 3 个 Unicode 码点，按原值开头字面匹配。 |
| developerHandle 精确 | 满足 UC013 完整 handle 格式，仅折叠合法 ASCII 大写。 |
| developerHandle 片段 | 3 至 32 个 ASCII 字符，允许字母、数字、下划线和连字符，片段首位也可为数字、下划线或连字符。仅折叠 ASCII 大写，匹配已确认 handle 任意位置的连续字面子串。 |
| 已验证邮箱精确 | 只有经 [BR-USR-002](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 完整地址规范化和验证后才执行，核对当前 v3 归属与目录。仅邮箱路径去外侧 ASCII 空格及小写化。 |

例如 `123` 可按 Auth ID 查找，也可命中 handle `dev-123_lab`，即使完整 handle 不能以数字开头。`LAB` 可在同一请求内匹配原值大写的 Auth ID 前缀与规范小写 handle 的中段。`Alice+tag@Example.test` 可走完整邮箱精确与 opaque Auth ID 路径。`Alice@` 仅在满足 Auth ID 边界时执行 ID 查询。两个码点的合法短 ID 可精确命中。片段不是正则、通配或编辑距离匹配，邮箱不参与前缀或片段匹配。

#### 结果次序、去重与续页

排序按以下优先级分组。精确组每类最多一人。模糊组内按 Auth ID 的 binary 升序。每行只返回它在本次查询中采用的最高 `matchType`。

1. Auth ID 精确。
2. 完整已验证邮箱精确。
3. developerHandle 精确。
4. Auth ID 前缀。
5. developerHandle 字面片段。

首页先在同一 Auth 事务内执行适用的精确点查，按优先级去重。pageSize 最小为 3，按三个精确分支的保守上界预留首页空间。现行语法中完整邮箱与完整 handle 互斥，实际最多两个不同的精确目标。随后读取 Auth ID 前缀组，穷尽后再读 handle 片段组，两个模糊组可同页返回。两组都跳过首页已返回的至多三个精确目标；handle 组另跳过输入满足 Auth ID 前缀条件且正式 Auth ID 符合该前缀的候选。此归类规则可从 query 和权威 Auth ID 直接重算，无需把所有历史命中塞进游标。

每页最多读取 200 个模糊候选索引条目，含最多一个当前组的探底条目。首页的精确点查及最多 27 个选锚探测索引键另计。页满或扫描预算到达后，从本组最后实际处理的键严格大于续读，预读但未处理的键不越过。从前缀组切到片段组时重新从片段组起点开始。两个生效模糊组都确认穷尽才返回空游标；可返回短页或空页并带续页。未扫描完的空页显示「继续查找」。无任何已返回结果且收到空 token 才显示「无匹配」。客户端由用户继续分页，避免自动遍历大量空页。

首个游标有效期建议 10 分钟，续页不延长。独立加密认证用途及密钥，按 [BR-USR-009](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-009) 复用权限代际与时效校验。另绑定索引代际、原始 query 的摘要、有效 pageSize、选定三元组、当前模糊组、其扫描位置与首页已返回的至多三个精确 Auth ID。原始 query 不进入游标。加密也保护不披露候选的扫描位置。验收须用满长 opaque Auth ID 验证序列化和加密后的 4096 字节上限。每页重新提交同一 query，并在线检查当前管理员资格。过期、换账号、撤权重授、代际变化、查询或分页不匹配需重开首页。

续页不重新发射精确组。如果首页探测已确认某个必要三元组无候选，本次查找将片段组视为已穷尽。后续新占用由新的首页发现。每页按同一次观察复核该页实际返回的账号和归属。静态数据上，遍历到结束后结果稳定、无重复且完整。解绑只影响新首页的精确邮箱命中，续页不会重放旧绑定，也不会继续用邮箱做匹配。并发新增或补设若落入已消费的位置，或落入已结束的较高优先组，需重开首页。并发注销后发起的新页不再披露该主体。续页里的精确去重集合只表示首页已经返回的人，不代表仍有邮箱或相同权限状态。

#### 错误、限流与隐私

复用 [UC039](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-010) 的 401、403、413、429、503 分类。建议独立输入 reason `INVALID_MANAGED_USER_DIRECTORY_REQUEST`（400），独立游标 reason `INVALID_MANAGED_USER_DIRECTORY_PAGE_TOKEN`（400）。索引未就绪、必要的归属或当前绑定损坏、查询计划或事务失败返回不可用。成功空结果与不可用有明确区分，失败不返回部分结果或可继续的游标。

新方法的预算独立于两个旧方法。建议每实例每管理员每分钟 30 次、全局每分钟 150 次，最多 4096 个角色已确认的账号桶，HTTP 与 native gRPC 共用。通过在线资格复核后，首次和续页均计费，事务重试不重复计费。建议有效身份入场后设每实例 4 个在途聚合读，不增加待执行队列，满时可在进入事务前返回 429。容量不足返回 429，HTTP 提供 Retry-After，gRPC 提供 RetryInfo。调用方仅在用户提交或翻页时请求。

传输和中间层一律 `private, no-store`，禁用结果缓存。查询、候选和游标只留在当前 Session 的页面内存，切换用户、失权或修改输入时清理旧查询上下文。禁止在 URL、日志、追踪、指标标签、崩溃上报和浏览器持久化中记录 query、邮箱、候选列表、游标和身份材料。服务可记录操作人、固定方法、返回数、结果分类、耗时和 traceId。

### `auth-center/query-contracts/personnel-governance-table.md`：人员治理表格查询

#### 首屏范围

| 方案 | 空输入时的行为 | Auth 成本和披露 |
| --- | --- | --- |
| **现有管理员名单（已接受）** | 显示所有已授予平台管理员资格的当前 USER，包括禁用成员。提交搜索后，普通用户也可命中，清除后回到名单首页。 | 沿 UC021 已接受的名单范围，扩展每行人员治理摘要。使用有界稀疏管理员选页计划。 |
| 默认全员 | 可不输入条件遍历所有 ACTIVE / DISABLED USER。 | 新的全员枚举能力。须先审核调用范围、目的和限流，再设计可见人员的服务端索引及分页。如采用独立的可见状态索引，可按 Auth ID 进行 keyset 分页。仅在唯一 Auth ID 索引上跳过其余主体，无法为选择性读取承诺固定开销。 |
| 只有搜索 | 未提交条件时显示指引。 | 只需复用 UC039 已有索引和有界查找。查看或交接管理员时需要先知道目标标识。 |

首版没有账号状态、开发者资格或权限类别的服务端筛选及自定义排序，也不返回全量条数。移除页面级 Tab 及切换单人详情区块只改变导航。若后续接受全结果筛选，应在 Auth 选页前执行，并绑定请求及游标，明确例如「持有至少一项」「全部」「仅当前生效」的不同谓词。固定状态可评估按等值状态和 Auth ID 的索引范围。权限类别、数量或有效性及与搜索的 AND 组合，需验证实际索引顺序、低命中密度和延迟。若需派生索引，再明确事务维护、覆盖验证和迁移。浏览器对本页做隐藏，不能得到全结果筛选的分页、总数或无结果结论。

#### 查询与最小行

在现有 `auth_center.v1.managed_user_search` package 下使用独立 `PersonnelGovernanceQueryService/ListPersonnel`，原生 gRPC 与 Auth HTTP `POST /v1/personnel-governance:query`，HTTP body 为 `*`。Proto 工作提交为 `b7391479ad55993146ffe01d3e6d811f7a4b4142`。Gateway 使用 `POST /auth-center/v1/personnel-governance:query`。旧 UC021 List/Get/Manage/名单及 UC039 SearchUsers/LookupUsers/SearchDirectory 的字段、路由和解码保持原契约。

请求显式选择来源 `ADMIN_ROSTER` 或 `SEARCH`。前者要求省略 query，后者要求原样提交同一个非空 query。两种来源都只披露 ACTIVE 或 DISABLED USER。SYSTEM 与已注销主体沿现有边界排除。共用 `items`、`nextPageToken` 和本页 `observedAt`。页长省略或取 0 时为 20，其余只接受 3–50，保留搜索首页全部精确命中的空间。名单按 Auth ID binary 升序，搜索沿[已接受的命中优先级、去重和续页](../query-contracts/managed-user-directory-search.md#结果次序去重与续页)。搜索项只带最高优先的 `matchType`，名单省略此字段。搜索可返回空页加续页，禁止把未穷尽结果显示为无命中。切换来源、查找条件或页长时重开首页。请求上限 16 KiB，HTTP 拒绝 URL query、未知、重复及 null 字段，原生请求拒绝未知与重复字段。

| 字段 | 语义 |
| --- | --- |
| `authId` | 正式目标，打开详情和治理写入以此为键。 |
| `developerHandle` | 规范小写的已核验占用或明确空值。和 Auth ID 组成双行身份单元格。按 [UC013](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011) 和 [UC039](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007) 验证，不由开发者资格推导。 |
| `accountStatus`、`developerStatus` | ACTIVE 或 DISABLED，及 UC039 已接受的可空开发者状态。未设 handle 与未申请 Developer 是两个独立事实。 |
| `platformAdministrator` | 独立 `granted`、`effective`。完整四项集合按 [UC021](../use-cases/UC-AUTH-021-manage-platform-administrators.md#br-adm-001) 作为一项资格展示。部分平台管理员集合属于损坏，整页失败。 |
| `applicationReview` | `grantedCount`、`effectiveCount`，范围 0–2。只统计 [UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md#br-rvw-002) 的 `app.profile.review`、`app.version.review`。 |
| `applicationOperations` | 同样两项计数，范围 0–3。只统计 [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#br-aop-001) 的 `app.application.search`、`app.application.suspend`、`app.application.restore`。 |
| `script` | 同样两项计数，范围 0–4。只统计 [UC038](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md#br-smp-001) 的 `app.script.review`、`app.script.publish`、`app.script.suspend`、`app.script.restore`。 |

三类权限摘要均满足 `0 ≤ effectiveCount ≤ grantedCount ≤ 本类总数`。ACTIVE 时有效数等于已授予数。DISABLED 保留已授予数，有效数为 0。界面每类只占一行，同组多项显示数量；已确认无授予的组可省略，禁用仍显示授予数量和未生效状态。Developer 暂停或退出、个人邮箱和系统恢复就绪状态不改变上述计数。有效只表达 Auth 账号与授权的当前状态，具体 App 或脚本操作仍按资源、状态和自身权限检查。独立授权之间无推导。

HTTP 字段 presence 明确。已知无 handle 或无 Developer 状态为 `null`，合法的 `0`、`false` 必须输出，空页为 `[]`。缺失字段、非法计数或必要数据损坏按协议／服务失败处理。响应不披露邮箱、姓名、资料、原始权限数组、精确授予项、版本、blockers 或写入基线。邮箱仅保留现有完整精确命中类型。没有可由浏览器提交任意 Auth ID 列表的补齐入口。

#### 同一事务与索引

当前 Auth 实现已在一次 `WithAuthTransaction` 内完成名单或聚合查询的调用者复核、选页和 handle 归属核验。默认名单的旧响应缺 Developer 状态和四类摘要，聚合搜索已有 Developer 状态但没有权限摘要。四类授权、账号及 Developer 状态均来自 `auth_principals` 同一 USER 主体。没有 App Center RPC 或独立权限表依赖。

两个来源共用授权及最终投影。读取已选主体的 `permissions` 与正数 `permissionRevision`，沿正式权限解析和 UC021 完整集合验证。在同一事务中按搜索最终结果（至多 50 个 Auth ID）或名单含探底行（至多 51 个）使用现有 `auth_id_unique` 有界批量点读，按选页次序组装。缺行、重复、非法或矛盾数据使整页不可用。handle 核验沿用现有索引，只对实际返回行追加权限计算，搜索的候选扫描不读取邮箱恢复信息或逐项调用治理 Get。摘要无需新集合、权限回填或跨服务缓存。

原 UC021 代码用 `authId > after`、四项管理员能力的 `$in`、`authId` 排序和 `pageSize + 1` 返回限制。`auth_id_unique` 可供排序，但限制返回数不限制检查普通用户的键数。新方法使用 `{permissions: 1, authId: 1}` binary multikey 索引 `personnel_administrator_permission_auth_id`，显式执行四路等值 keyset，每路只取 Auth ID，最多 `pageSize + 1` 条，再进行有界排序、去重与完整集合验证。空白或低密度管理员名单无需扫描普通用户。四路包含所有固定项，可发现缺少管理者标记的部分权限集合。探底不读取 handle 或构建权限摘要，续页停在最后实际返回的 Auth ID。启用时由 Auth 初始化新索引及既有开发者归属索引，无派生字段回填。旧名单保持原有查询。

隔离 Mongo 8.2.12 实测 50,000 条模拟主体，每隔 1,800 条放一个管理员。页长 20，加一个探底时，现行查询检查 37,801 个索引键和主体。指定复合索引后，四路 `SORT_MERGE` 检查 90 个键并读取 21 条主体。尾部仅剩 7 个管理员时，现行查询检查 13,999 个键，复合索引检查 28 个键并读取 7 条主体。该实验验证查询计划方向。实现验收还需检查禁用成员、损坏部分集合、索引缺失与生产数据分布。

搜索沿 UC039 的三元组 READY 与查询代际、原有候选预算、邮箱绑定复核和开发者归属规则。该依赖只用于 SEARCH。名单可独立读取；搜索未就绪返回不可用，不回退为名单或空结果。

#### 权限、续页与详情

每一页只供 Admin Console，通过 SESSION 换发 Auth audience USER JWS。检查 `auth.platform-admin.manage`，在同页事务重新复核当前 ACTIVE 操作人、账号代际、初始化标记及完整管理员集合。独立应用目录、Reviewer 和脚本运维身份继续使用各自现有接口。新增受控游标与旧接口游标隔离，绑定调用者、账号和权限代际、来源、页长、时效与后续位置。首个游标 10 分钟有效，续页不延长。搜索保留 UC039 的 query 摘要和索引代际绑定。跨页读取新观察，撤权或重授后的旧游标无法续页。响应与错误均 `private, no-store`，查询、游标和行禁止进入 URL、持久缓存或日志。非法请求和游标分别用 `INVALID_PERSONNEL_GOVERNANCE_REQUEST`、`INVALID_PERSONNEL_GOVERNANCE_PAGE_TOKEN`（400），其余沿聚合查询同类错误。

部署入口 `AUTH_PERSONNEL_GOVERNANCE_ENDPOINTS_ENABLED` 默认关闭。启用需既有 USER 端点和 Auth audience 身份签发，并注入单独生成的 32 字节随机密钥的 Base64 `AUTH_PERSONNEL_GOVERNANCE_CURSOR_KEY`。名单、搜索及旧方法的游标用途相互隔离。新方法两个来源、HTTP 与原生共用每实例每管理员每分钟 30 次、全局每分钟 150 次及 4 个在途请求，超出返回限流提示。旧方法沿用各自预算。若既有聚合查询索引已为 READY，直接复用。否则按 UC039 运行 `auth-center migrate-managed-user-directory status` 与 `apply`，仅搜索等待 READY。

页面每次加载、刷新或翻页发一个人员表请求。单人详情按选中 Auth ID，打开对应区块时才读该区块的专用 Get。读回可能比表更晚，必须依各自现有错误和版本规则处理。写入仍依正式 Get、原因、并发修订及独立命令，不用表格摘要授权或批量写。

| 详情区块 | 专用 Get 与写入边界 |
| --- | --- |
| 平台管理员 | [UC021](../use-cases/UC-AUTH-021-manage-platform-administrators.md) `GetPlatformAdministrator`。`ManagePlatformAdministrator` 仍整组授撤，保留最后有效管理员保护。 |
| 应用审核 | [UC004](../use-cases/UC-AUTH-004-manage-reviewer-permission.md) `GetApplicationReviewPermissions`。`ManageApplicationReviewPermission` 单次只改一项。禁用目标现有 Get/Manage 返回不可用，表仍可显示保留的授予数量及当前失效。 |
| 应用运维 | [UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md) `GetApplicationOperationsPermissions`。管理命令仍逐项，暂停/恢复具体应用由 App 单独处理。 |
| 脚本 | [UC038](../use-cases/UC-AUTH-038-manage-script-maintainer-permission.md) `GetScriptPermissions`。管理命令仍逐项，具体脚本操作按其独立权限。 |
| 账号状态 | [UC022](../use-cases/UC-AUTH-022-disable-and-restore-user-account.md) `GetUserAccountStatus`。使用专用账号修订执行禁用或恢复。 |
| Developer 资格 | [UC023](../use-cases/UC-AUTH-023-suspend-and-restore-developer.md) `GetManagedDeveloperStatus`。使用专用 Developer 修订执行暂停或恢复。目标 404 沿原规则，若需确认「尚未申请」，只对该人员做当前的精确摘要读回。 |

权限组仍使用共享 `permissionRevision`。正式写入成功后重读当前页和所选详情。状态变化导致行退出当前名单时保留清晰的刷新结果，不使用旧行继续写。

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-039`（use-cases/UC-AUTH-039-search-users-for-administration.md）：发布与验证、两类 ID 人员定位增量（2026-11-25，ACCEPTED）、单输入聚合查询（2026-11-28，ACCEPTED）/调用人和候选边界、单输入聚合查询（2026-11-28，ACCEPTED）/Mongo 片段索引、单输入聚合查询（2026-11-28，ACCEPTED）/写入、回填与恢复、单输入聚合查询（2026-11-28，ACCEPTED）/验收与实施顺序、单输入聚合查询（2026-11-28，ACCEPTED）/Auth 本地交付、人员治理统一表格（2026-11-28，ACCEPTED）/统一表格后端交付
- `UC-AUTH-013`（use-cases/UC-AUTH-013-apply-for-developer.md）：目标与范围、参与者与前置条件、输入与输出、主流程、错误语义、测试与验收、实现约定、交付依赖、变更记录

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-039-search-users-for-administration.md` | 336 | `4b1eb521d16d` |
| `use-cases/UC-AUTH-013-apply-for-developer.md` | 203 | `ec453447f9eb` |
| `auth-center/query-contracts/managed-user-directory-search.md` | 73 | `4e54a993a206` |
| `auth-center/query-contracts/personnel-governance-table.md` | 64 | `6164807f36fb` |
