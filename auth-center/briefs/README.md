# Auth Center 工作包 brief

状态：`ACTIVE`

本目录的 `UC-AUTH-*.md` 是由 `tools/gen_brief.py` 生成的非权威派生制品，不手工修改；本 README 是维护说明。规则冲突时以 UC、BR、查询契约和平台契约为准。

## 已生成工作包

- [UC-AUTH-013](UC-AUTH-013.md)：Developer 自助申请、公开 developerHandle 唯一占用/历史补设、本人资格查询、激活邮箱门禁与原子审计；后端前置 UC 已合入，产品启用仍受恢复就绪声明控制。

- [UC-AUTH-012](UC-AUTH-012.md)：邮箱登录与设备授权；已基于 UC011 完成实现并合入主分支。

- [UC-AUTH-011](UC-AUTH-011.md)：邮箱注册、已有账号绑定/更换、独立签名协议及真实邮件投递；不包含 UC012/013。

- [UC-AUTH-010](UC-AUTH-010.md)：由有效 Session 签发短期、audience 绑定的用户 JWS；Gateway 转发独立验收，首版无 Redis。

- [UC-AUTH-005](UC-AUTH-005.md)：已接受的用户资料编辑及配套查询。覆盖首次完整交付，因此体积可能超过脚本默认的 300 行提示阈值。
- [UC-AUTH-006](UC-AUTH-006.md)：创建用户、设备证明、必填学生关联与启动前离线迁移。
- [UC-AUTH-007](UC-AUTH-007.md)：登录、Session 在线检查与 10 会话 LRU。
- [UC-AUTH-008](UC-AUTH-008.md)：当前 Session 的定向幂等撤销。
- [UC-AUTH-009](UC-AUTH-009.md)：本人设备凭据撤销与 Session 失效传播。

以上设计均已 ACCEPTED；006–009 包含外部 BR 和共享设备协议，客户端及 Gateway 交付边界仍需遵守。

## 生成与检查

```bash
python3 tools/gen_brief.py --all
python3 tools/gen_brief.py --check --all
```

脚本按 UC 前缀选择 Auth 或 App 的注册表和输出目录；`--all` 覆盖两者的已配置 spec。`--baseline` 仍只生成 App Center 工程基线，不自动把 App 专属 ADR 变成 Auth 约束。

抽取范围在 `tools/brief-specs/UC-AUTH-005.json` 至 `UC-AUTH-013.json`：`uc_sections` 选择本 UC 章节，`include_own_brs` 选择本 UC 规则，`query_sections` 显式选择当前 context 的 `query-contracts/` 章节，`shared_sections` 选择 `platform/` 章节。查询和平台路径均相对 docs 仓库根，缺失章节、非法路径或来源逃逸会使生成失败。

查询契约同样进入溯源摘要、未纳入章节索引和漂移检查；修改选中的源文档后重新生成。设计已接受不等于依赖已交付，brief 中的实现依赖仍必须满足。

- [UC-AUTH-020](UC-AUTH-020.md)：同 authId Session 只读列表、有界分页与明确目标集合的原子回收。
- [UC-AUTH-027](UC-AUTH-027.md)：三项 Application 平台权限的独立授予/撤销、共享权限版本及 App audience 投影；2026-11-04 本人最小有效权限读取修订获用户接受，按生成 brief 串行实施，[交付状态见 UC027](../use-cases/UC-AUTH-027-manage-application-operations-permissions.md#auth-027-delivery)；不包含 App 暂停状态机。
- [UC-AUTH-028](UC-AUTH-028.md)：用户资料字段的一字段一 scope 映射及既有 UserInfo 的 `iwut_profile` 在线最小投影；不包含 ApplicationUserStorage 或生产字段清单。
- [UC-AUTH-038](UC-AUTH-038.md)：平台管理员逐项授撤四项脚本权限，复用共享版本、原子审计与 App audience 签发。
- [UC-AUTH-039](UC-AUTH-039.md)：完整管理员按 Auth ID 或当前已验证邮箱精确定位用户，只返回最小治理摘要。
