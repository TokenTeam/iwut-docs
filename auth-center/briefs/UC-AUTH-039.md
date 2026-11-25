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

本增量承接 [Console 人员治理与共享人员定位](../../console/use-cases/UC-CONSOLE-015-manage-platform-governance.md#人员治理工作台与共享人员定位)。建议在本 UC 内新增独立方法，不新建人员身份或另一份目录。正式主体及治理命令的目标始终是 Auth ID；产品“开发者 ID”对应 [UC013 的 developerHandle](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011)，不是另一个 authId，也不授予权限。

首期完整平台管理员可按 Auth ID、developerHandle 精确或前缀查询所有可披露 USER。前缀至少 3 个字符；Auth ID 的字符计数为 Unicode 码点，handle 为 ASCII 字符。不得用无输入查询分页浏览全目录。用户优先片段、实现困难允许前缀回退；基于下述索引实测采用前缀。本节 BR-USR-006–011 和新方法已获授权实施，既有 BR-USR-001–005 不变。

| 方案 | 用户体验 | 读取与索引成本 | 首期建议 |
| --- | --- | --- | --- |
| 完整 ID 精确匹配 | 已知完整值时零或一条 | 唯一索引点查 | 提供 |
| 至少 3 字符的连续前缀 | 需记得开头；不能只输入中段；可分页逐步定位 | 现有规范键上的有界索引范围读取 | 采用，按用户允许的前缀回退 |
| 任意位置连续片段 | 只记得中段也能找；与前缀的结果不同 | 普通 B-tree 不能直接按片段定位；有界扫描会产生更多空页，专用倒排索引需要另行设计更新和一致性 | 首期不提供；不能将 UI 的“模糊”默认为片段匹配 |

**片段方案检查。** 当前主体 `auth_id_unique` 和归属 `developer_handle_unique` 都是 B-tree 唯一键；前缀可定位连续索引区间，任意片段不具有这种区间。2026-11-25 使用独立 Mongo 8.2.12、各 100000 条合成主体/handle（非生产分布或生产容量测试）实测：每窗口固定读取 200 键，Auth ID 片段 `fff` 获得至少 20 个命中需扫描 65600 键/328 窗口，handle 片段 `999` 需 11000 键/55 窗口；两者第一页均无命中。根查询虽是覆盖 IXSCAN、单窗口仅 200 键，片段仍需线性跨窗口过滤；没有匹配时最坏要走完整索引，不能将第一页空集合报为“无匹配”。不少链会先耗尽当前限流/游标时限。至少 3 字符不保证选择性，也不能将此变成低成本的索引片段搜索。

实现可靠且可交互的任意位置匹配需要另设计 n-gram/倒排投影、历史回填、与永久 handle 占用/账号关闭的一致更新及有界求交，属于新增数据同步和索引成本。首期使用已有组件的精确＋前缀，不把跨全索引的自动翻页、无界正则或全量加载当兜底。实测根计划无 COLLSCAN/SORT；该实验只证明访问路径和窗口数量，不将本机毫秒数作为生产 SLA。

独立 `app.application.search`、suspend/restore、Reviewer、Developer 或 owner 资格不允许调用新方法。首期独立应用目录角色继续向 [App UC051](../../app-center/use-cases/UC-APP-051-query-platform-application-directory.md) 提交已知完整 `adminAuthId`，不获得人员候选。完整管理员在 Console 应用筛选中复用本方法时，Auth 仍只按自身完整管理员边界鉴权；实际应用查询另由 App 校验 `app.application.search`。Auth 不据此确认其 App 权限，不把人员命中解释为当前应用管理员。

#### 新方法与投影草案

对齐统一 Proto 候选命名：`auth_center.v1.managed_user_search.ManagedUserLookupService/LookupUsers`，HTTP/JSON `POST /v1/managed-users:lookup`，body=`*`；外部沿既有 `/auth-center` 前缀。沿现有 managed_user_search package 新增独立 service、消息和路由，不修改旧 `ManagedUserSearchService/SearchUsers` 的请求、响应、零或一条及拒绝未知字段行为。统一 API 基线已固定为 `f8f96a0f9463d0658d017bf43fcb0ad58a5ba7a4`，本节输入及 wrapper 字段由独立 `managed_user_lookup.proto` 生成，旧 managed_user_search.proto 及其生成物逐字节保留。Auth 本地交付和验收见下节。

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

## 未纳入本 brief 的源小节

需要时按源文件锚点查阅；不要为了“看全”而整文件加载。

- `UC-AUTH-039`（use-cases/UC-AUTH-039-search-users-for-administration.md）：发布与验证、两类 ID 人员定位增量（2026-11-25，ACCEPTED）
- `UC-AUTH-013`（use-cases/UC-AUTH-013-apply-for-developer.md）：目标与范围、参与者与前置条件、输入与输出、主流程、错误语义、测试与验收、实现约定、交付依赖、变更记录

## 溯源

| 文件 | 行数 | sha256 |
| --- | --- | --- |
| `use-cases/UC-AUTH-039-search-users-for-administration.md` | 262 | `f2bbb7fd2bd8` |
| `use-cases/UC-AUTH-013-apply-for-developer.md` | 203 | `ec453447f9eb` |
