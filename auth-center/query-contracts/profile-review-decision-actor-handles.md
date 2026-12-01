# 资料审核决定人的开发者 ID 投影

状态：`ACCEPTED`（2026-12-01，资料审核历史列表和详情）。归属 [UC-AUTH-041](../use-cases/UC-AUTH-041-manage-review-history-access.md#profile-review-actor-handles)，消费方为 [UC-APP-031](../../app-center/use-cases/UC-APP-031-query-application-profile-reviews.md) 的资料审核工作台。

## 方法与线格式

| 项 | 契约 |
| --- | --- |
| gRPC full method | `/auth_center.v1.profile_review_actor_handle.ProfileReviewActorHandleDirectory/BatchGetProfileReviewActorHandles` |
| `BatchGetProfileReviewActorHandlesRequest` | `repeated string auth_ids = 1`。1–100 个不同的决定人 Auth ID，按首次出现顺序。单值使用现有精确 ID 约束，UTF-8、1–256 字节且无首尾空白，按原字节区分大小写，不自动修剪、折叠或解释为邮箱、handle。重复、空列表、未知请求字段及越界值拒绝整批。 |
| `BatchGetProfileReviewActorHandlesResponse` | `repeated ProfileReviewActorHandle entries = 1`。每个输入恰有一条，`string auth_id = 1` 原样返回，顺序与请求一致。`optional string developer_handle = 2` 仅在验证占用后设置为规范非空值，缺省以字段未设置表示。 |
| 传输 | 仅内部原生 gRPC。Proto 无 `google.api.http` 或 Console surface，Gateway 无 HTTP、gRPC-Web 或外部精确路由。旧 `DeveloperStatusDirectory`、人员治理、历史授权接口的请求、响应、可见范围均维持原契约。 |

响应不含账号是否存在、账号状态、开发者资格、邮箱、权限或内部审计信息。合法 USER 无占用（含历史 APPROVED 尚未补设）、SYSTEM、找不到或合法 CLOSED 墓碑均只有 `auth_id`。关闭保留的终止 handle 占用不参与投影。禁用账号的有效占用、暂停或主动退出开发者后的永久有效占用按 UC041 展示。无法验证合法 USER 的占用证据、状态或归属时整批失败，成功缺省仅用于已确定的缺省情况。

## 读取与负载边界

Auth 在主节点的单个只读 Mongo snapshot 事务内批量读取这组 Auth ID。先按 `authId` 查主体，跳过合法 SYSTEM、CLOSED 及不存在的主体。然后仅对合法 ACTIVE／DISABLED USER，按当前唯一占用、激活记录和 `subjectAuthId` 加 `action` 的审计证据查询并校验，复用现有开发者 ID 归属判定。索引查询使用二进制精确匹配和有界结果，不依赖逐人网络查询、目录搜索或扫描整个集合。缺少所需索引、发现重复或不一致的证据时返回不可用。结果按输入顺序组装，不按数据库返回顺序重排。

所需索引均来自现有主体及开发者归属存储，无新集合、回填或迁移。启用前用实际索引和 100 个不同 ID 的批次验证查询计划、查询次数及端到端延迟。只读事务无需修改全局认证 fence。同一批次取一个一致的快照。补设或关闭若与读取重叠，结果可反映该次快照观察到的提交顺序；观察到关闭后不得通过墓碑或缓存继续返回旧 handle。

## 服务身份、开关与错误

复用[内部服务身份 JWS v1](../../platform/contracts/trusted-service-identity-v1.md)。要求唯一 `authorization: Bearer …`，对 Auth audience `iwut-auth-center` 完整验签，只接受 `iss = sub = iwut-app-center` 的 ACTIVE 服务身份，并在 Auth 本地 caller registry 精确校验 `auth.profile-review-actor-handle.read`。请求不接受用户身份、Session、OAuth 凭据、管理员权限或代理自报身份。调试环境使用独立签名密钥和同一约定 issuer，无需复用预览账号。权限仅登记给 App 的 service identity，不发给用户、Gateway 或其他服务。

Auth 使用默认关闭的 `AUTH_PROFILE_REVIEW_ACTOR_HANDLES_ENABLED` 控制注册。部署先滚动升级所有 Auth 副本至识别新 permission 的版本，再在 `AUTH_CENTER_SERVICE_CALLERS_B64` 的 App 记录增加该项并启用方法。旧二进制的注册表遇到未知 permission 会拒绝启动，回退至旧 Auth 前移除该项。App 复用 `APP_CENTER_AUTH_SCOPE_CATALOG_GRPC_TARGET` 指向的既有连接、`APP_CENTER_SERVICE_IDENTITY_ID=iwut-app-center` 和 signer 配置。`APP_CENTER_PROFILE_REVIEW_ACTOR_HANDLES_ENABLED` 默认关闭补查，待 Auth 就绪再启用。

请求上限 32 KiB。身份验证和请求校验后、读库前计费。独立于其他 Auth 方法，每实例对该调用方按 120 请求／分钟和 3,000 个 ID／分钟两个预算取交集，突发分别为 20 请求和 400 个 ID。生产启用前通过端到端测试评估所用读预算。监控只记录方法、固定错误类别、耗时、批大小及可用性计数，禁止记录具体 ID、handle、请求／响应体或凭据。

| gRPC status | 条件 |
| --- | --- |
| `UNAUTHENTICATED` | 缺失或无效服务凭据，沿内部服务身份稳定原因。 |
| `PERMISSION_DENIED` | 服务凭证有效但 caller 或精确 permission 不符，`ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_FORBIDDEN`。 |
| `INVALID_ARGUMENT` | 请求 shape、ID 或数量无效，`ERROR_REASON_INVALID_PROFILE_REVIEW_ACTOR_HANDLE_REQUEST`。 |
| `RESOURCE_EXHAUSTED` | 超过请求字节或独立预算，分别用 `ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_REQUEST_TOO_LARGE` 和 `ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_RATE_LIMITED`。 |
| `UNAVAILABLE` | 查询、索引或归属证据不可用，`ERROR_REASON_PROFILE_REVIEW_ACTOR_HANDLE_UNAVAILABLE`。请求取消或超过 deadline 时沿用 gRPC `CANCELLED`／`DEADLINE_EXCEEDED`。 |
| `UNIMPLEMENTED` | 当前 Auth 版本尚无此 RPC 或未启用注册。 |

## App 集成与前端兼容

现有工作台历史列表用 `decision.decidedBy`，历史详情用所引用原审核决定的同一字段。App 先按 UC-APP-031 原权限验证 `MINE`／`ALL` 并选出最终响应，再从真实终态决定取 Auth ID。页上限已有 100 条，空页、待审核和无可用决定人的历史不调用。App 不接受浏览器提交待补查的 ID，也不以预读候选、非本页记录或当前操作人补齐任何缺失决定归因。

App 按首次出现顺序去重，批量调用一次，使用最多 250 ms 且不超父请求剩余时间的独立预算，不在请求内重试。验证结果条数、顺序、ID 及非空 handle 规格后再回填。方法停用、版本不匹配、超时、无权限或无效响应时照常返回有权查看的历史和原 Auth ID，按固定错误类别记录补查故障。父请求取消时正常取消整个请求。只使用当前响应数据，不保存跨请求 handle 解析缓存，不写入历史记录。

统一 Proto 使用 UC-APP-031 所引用的 App 工作台查询契约。详情在响应顶层新增可选字段，避免扩展旧审批接口复用的审核记录。`decidedBy`、列表分页和旧审核 DTO 保持原状。Console 优先显示该非空值，缺省时显示 `decidedBy`。ProtoJSON 新字段只在有值时序列化；若当前预览的严格解码拒绝未知字段，先部署能接受可选字段的 Console，再开启 App 补查。App 与 Console 共同核对新字段和旧响应的兼容顺序。

## 专项验收

- 真实 Mongo 一次验证 100 个不同输入及顺序保持，覆盖合法 ACTIVE、DISABLED、资格暂停／退出仍有合法占用、旧 APPROVED 未补设及补设后、SYSTEM、缺失主体、CLOSED 和关闭清理。模拟归属不一致、缺证据及索引不可用，验证整批失败和无敏感错误内容。检查与补设、关闭并发时无半新半旧的身份事实。
- 用真实 App signer 和 Auth 生产 Wire 验证默认关闭、精确正向授权、同 signer 缺权限、其他 caller 即便配置相同权限、错误 aud、无 token、普通 USER/SYSTEM token 与重复 auth 元数据。验证 0／101 个 ID、重复、超过 256 字节、错误大小写不误匹配、超限时不读数据库；HTTP、Gateway 和旧目录没有暴露此投影。
- App 审核者的 `MINE`、历史-only 的 `ALL` 分别验证列表、翻页与详情。无权、待审核、空页不发 S2S；同一决定人多次出现只查一次。上游超时、版本不匹配、缺必需条目或返回顺序异常时仍显示原 Auth ID，现有筛选、排序、游标和权限结果保持一致。
