# 换书号闭环（改 SKU 编码 → 重新绑定 → 失败回滚 → 回滚失败下架）

## 背景
room R29「老链接换版次复用权重改 bookId 重绑库存」。用户 2026-12-23 口述闭环：改 SKU 编码（SKU ID 不变）→ 用新编码重新执行博库 binding → 失败则把编码改回 → 改回失败则商品下架兜底。设计稿：`docs/superpowers/specs/2026-12-23-换书号闭环_设计.md`。

## 输入 / 输出
- 输入：平台商品详情（定位 SKU 与现有编码）、博库 `binding.php` / `mapping.php` / `chkallow.php`、提交参数（店、商品、SKU、旧编码、新编码、operator）
- 输出：data-service `PlatformProductClient.updateSkuCode`（天猫 / 拼多多 / 快手 / 视频号四个实现）、台账 `data_service.t_sku_code_rebind`、`SkuCodeRebindService`（15 秒定时推进）、四个接口（提交 / 批量 / 查询单个 / 查询商品的）

## 边界
- 在做：四平台改编码；闭环编排（前向与回滚对称，都读回映射确认）；台账与定时推进；接口；下架品被 binding 翻上架的防护
- 不做：抖音（改编码有接口，但博库绑定契约未知）；价格随新版次同步（R29 验收第 4 条，待用户确认后另做）；绕过天猫「不让接口编辑」；店铺范围守卫；存量同店同编码清理
- 按预期开发（博库说重新绑定会覆盖），博库现网问题如实记录在设计稿第 2 节，不靠代码兜

## 依赖
- 博库 binding：换码后现网回「插入映射商品关系审核表系统异常」（4 次复现，request_id 在设计稿）——当前线上会走「绑定失败 → 回滚」分支
- 博库 binding 会把下架品的 flags 2→1 并重新上架——绑定成功后核对上下架
- 拼多多 / 视频号改编码要过平台审核

## Sub-goals
1. 设计稿——落盘并提交
2. 天猫 `updateSkuCode`——wire 测试锁定「只改目标 SKU 的编码、其余字节不动」
3. 台账 `SkuCodeRebindLedger`——占位符与参数个数一致的单测 + 本机真库用例
4. 判定规则 + `SkuCodeRebindService`——纯函数决策表驱动测试覆盖全部分支（含下架品重新上架防护）
5. 接口——前置核对的每条拒绝原因各有用例
6. 拼多多 `updateSkuCode`——wire 测试
7. 快手 `updateSkuCode`——wire 测试
8. 视频号 `updateSkuCode`——wire 测试
9. 文档——API 基座、工作报告、记忆

## 完成标准
- [ ] 所有 sub-goal commit 落地并推到功能分支
- [ ] data-service compile + 单测全过（已知环境失败按名汇报）
- [ ] spec 与代码一致（变更先改 spec）
- [ ] 不合 deploy、不发版、不做线上写实测
