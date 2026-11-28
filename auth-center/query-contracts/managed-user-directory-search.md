# 平台人员目录聚合查询

状态：`ACCEPTED`（2026-11-28）

本契约定义人员治理单输入框的服务端读模型。权限、候选可见性、上线门槛和验收由 [UC039 聚合查询增量](../use-cases/UC-AUTH-039-search-users-for-administration.md#proposed-managed-user-directory-search) 定义。Auth ID 是唯一正式目标。开发者 ID 的占用和完整值格式引用 [UC013 / BR-DEV-011](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011)。`SearchUsers`、`LookupUsers` 继续各自执行 [UC039](../use-cases/UC-AUTH-039-search-users-for-administration.md) 已接受契约。

## 请求与投影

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

## 单输入触发的匹配

逐路独立判断输入条件，取并集。一条路径的语法不适用时跳过该路径。只要有可执行路径，就按正常查询处理。没有可执行路径返回非法输入。合法 opaque Auth ID 即使包含 `@` 或点号，仍可命中 ID 路径。邮箱语法失败不能使某个合法 Auth ID 变成非法。

| 路径 | 触发及比较 |
| --- | --- |
| Auth ID 精确 | 按 [BR-USR-002](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 检查原值并区分大小写精确比较。 |
| Auth ID 前缀 | 满足上项 ID 输入边界且至少 3 个 Unicode 码点，按原值开头字面匹配。 |
| developerHandle 精确 | 满足 UC013 完整 handle 格式，仅折叠合法 ASCII 大写。 |
| developerHandle 片段 | 3 至 32 个 ASCII 字符，允许字母、数字、下划线和连字符，片段首位也可为数字、下划线或连字符。仅折叠 ASCII 大写，匹配已确认 handle 任意位置的连续字面子串。 |
| 已验证邮箱精确 | 只有经 [BR-USR-002](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-002) 完整地址规范化和验证后才执行，核对当前 v3 归属与目录。仅邮箱路径去外侧 ASCII 空格及小写化。 |

例如 `123` 可按 Auth ID 查找，也可命中 handle `dev-123_lab`，即使完整 handle 不能以数字开头。`LAB` 可在同一请求内匹配原值大写的 Auth ID 前缀与规范小写 handle 的中段。`Alice+tag@Example.test` 可走完整邮箱精确与 opaque Auth ID 路径。`Alice@` 仅在满足 Auth ID 边界时执行 ID 查询。两个码点的合法短 ID 可精确命中。片段不是正则、通配或编辑距离匹配，邮箱不参与前缀或片段匹配。

## 结果次序、去重与续页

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
## 错误、限流与隐私

复用 [UC039](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-010) 的 401、403、413、429、503 分类。建议独立输入 reason `INVALID_MANAGED_USER_DIRECTORY_REQUEST`（400），独立游标 reason `INVALID_MANAGED_USER_DIRECTORY_PAGE_TOKEN`（400）。索引未就绪、必要的归属或当前绑定损坏、查询计划或事务失败返回不可用。成功空结果与不可用有明确区分，失败不返回部分结果或可继续的游标。

新方法的预算独立于两个旧方法。建议每实例每管理员每分钟 30 次、全局每分钟 150 次，最多 4096 个角色已确认的账号桶，HTTP 与 native gRPC 共用。通过在线资格复核后，首次和续页均计费，事务重试不重复计费。建议有效身份入场后设每实例 4 个在途聚合读，不增加待执行队列，满时可在进入事务前返回 429。容量不足返回 429，HTTP 提供 Retry-After，gRPC 提供 RetryInfo。调用方仅在用户提交或翻页时请求。

传输和中间层一律 `private, no-store`，禁用结果缓存。查询、候选和游标只留在当前 Session 的页面内存，切换用户、失权或修改输入时清理旧查询上下文。禁止在 URL、日志、追踪、指标标签、崩溃上报和浏览器持久化中记录 query、邮箱、候选列表、游标和身份材料。服务可记录操作人、固定方法、返回数、结果分类、耗时和 traceId。
