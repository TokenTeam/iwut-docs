# 平台管理员名单与开发者 ID

状态：`ACCEPTED`（2026-11-28）

本查询服务于平台人员治理默认名单。权限与可见范围取自 [UC021 管理员名单增量](../use-cases/UC-AUTH-021-manage-platform-administrators.md#proposed-platform-administrator-roster)，handle 格式、归属与合法空值取自 [UC013 / BR-DEV-011–012](../use-cases/UC-AUTH-013-apply-for-developer.md#br-dev-011) 和 [UC039 / BR-USR-007](../use-cases/UC-AUTH-039-search-users-for-administration.md#br-usr-007)。

## 方法与投影

在原 package 内新增独立的 service 方法 `auth_center.v1.platform_administrator.PlatformAdministratorRosterService/ListPlatformAdministratorRoster`，HTTP `POST /v1/platform-administrators:roster`，body 为 `*`。Gateway 使用外部 `/auth-center` 前缀及精确 Admin Console surface、SESSION → Auth audience。Auth 提供 HTTP/JSON 与原生 gRPC。本方法不扩展现有名单路由范围。Auth 通过默认关闭的 `AUTH_PLATFORM_ADMIN_ROSTER_ENDPOINTS_ENABLED` 独立注册，使用既有管理员端点及读限额。启用时初始化 UC013 既有索引，名单无需新索引、回填或游标密钥。

```text
ListPlatformAdministratorRoster(ListPlatformAdministratorsRequest)
  -> PlatformAdministratorRosterPage

PlatformAdministratorRosterPage {
  items: PlatformAdministratorRosterItem[]
  nextAfterAuthId: string
  observedAt: UTC timestamp
}
PlatformAdministratorRosterItem {
  subjectAuthId: AuthId
  accountStatus: ACTIVE | DISABLED
  effective: bool
  developerHandle: nullable string
}
```

每行仅返回这四个平级字段。`subjectAuthId` 是正式 Auth ID，`accountStatus` 沿用本 package 的现有枚举。进入名单即表示该账号已保存完整管理员权限集合。ACTIVE 行的 `effective` 为 true，DISABLED 行为 false。HTTP 始终输出 `effective`，包括 false。developerHandle 使用 `google.protobuf.StringValue`，原生未设置表示空值。新 HTTP 响应对空 wrapper 输出显式 `null`，有值输出规范小写字符串。空字符串、缺字段和对象包装均不作为合法 HTTP 空值。合法 null 包括从未占用 handle 和历史合法的无 handle 管理员，表示「未设置」，不能推断该用户未申请或不再具有 Developer 资格。损坏或无法核验的占用返回错误。名单无共享版本、blockers、Developer 状态、邮箱、权限明细或归属证据。

用独立响应保持旧 `ListPlatformAdministrators` 的 `PlatformAdministratorPage` 和 Get/Manage 共用的 `PlatformAdministratorState` 形状。旧 Console 请求旧路径并用 `ignoreUnknownFields: false` 解码。直接给旧响应加字段会破坏已部署的 HTTP 消费者。新客户端每页调用一次，直接用行内的 Auth ID、账号状态、有效状态和可空 handle 渲染。打开详情仍按 `subjectAuthId` 调用现有 `GetPlatformAdministrator`。详情和治理命令所需的完整状态、共享版本及 blockers 继续从该 Get 取得。

## 分页与一致性

复用 `pageSize` 可选语义，缺省 20，显式 1–50，显式 0 非法。`afterAuthId` 省略或空字符串表示首屏，其余按旧 Auth ID 校验。按 Auth ID binary 升序严格大于游标。最多读 pageSize+1 条管理员候选，只投影返回行的 handle。存在续页时 `nextAfterAuthId` 为最后返回行的 `subjectAuthId`，无续页时为空字符串。游标所指成员已撤销时仍可继续。HTTP 空数组明确输出 `items: []`。页内名单和 handle 归属来自同一 Auth 事务，`observedAt` 是本页的观察时间，跨页使用新的观察。

补充查询只以本页 Auth ID 集合为输入，不接受任意人员 ID 批次，不接入 UC039 搜索接口或投影。推荐复用已核对的主体行，对所有权、开通记录按唯一 `authId` 各读取至多一条/人，审计沿 `(subjectAuthId, action)` 索引每人至多两类合法事件，保留有界额外读取检测重复或异常记录。需要按同一页的授权和读取上下文核对 owner、规范值、占用时间和事件证据。禁止在事务外逐项服务调用。

## 错误与私有读边界

沿 UC021 现行错误分类与 reason。缺失或无效身份 401，合法身份缺当前管理员资格 403，非法分页或请求 400，16 KiB 体积超限 413，读限流 429，必要权威数据损坏、归属校验或依赖失败 503。空页是成功结果，失败不得混成空页、部分页或合法 null。重新请求时重新复核资格并计算页面。

成功和错误均 `private, no-store`。HTTP 拒绝 URL query、未知和重复 JSON 字段。原生 gRPC 拒绝未知字段，沿用已有分页请求。Auth ID 游标仅在 POST 请求正文携带，响应数据不进入持久缓存或访问日志。Console 以同一 Session/权限范围持有分页状态，失权或换 Session 时清理名单及选中目标。
