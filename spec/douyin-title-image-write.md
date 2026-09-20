# 抖音换标题 / 换主图（editV2 平铺最小体；换主图卡权限包）

> **2026-09-20 实调校正版**：上一版设计的"读 detail 全量体 → 改一个字段 → `product=<大JSON>` 全量回传"
> 已被实调**证伪**，本文按实测重写。校正过程见 `docs/report/20260920/`。

## 背景

抖音与天猫动作对齐的下一格：换标题、换主图。第一版实现（全量体读-改-写）在今天本地实调中被推翻：

| 实测发现 | 后果 |
|---|---|
| `product=<全量JSON>` 参数被**静默忽略** | 返回 `10000 success` 但线上纹丝不动 |
| `commit` 必须是**字符串 `true`** | 传 `1` 被当 false，改动只进草稿箱 |
| 全量体回传必被拒（description 链接无效 / specs 解析失败 / 图片"请勿使用外部图片"） | 只能**只发要改的字段** |
| 编辑是**提交 → 机审 → 自动生效**（实测窗口 ≈24s），审核期商品锁定 | 生效是异步的；`check_status` 恒为已发布版本状态，**不能当审核信号** |

## 输入 / 输出

- 输入：
  - `/product/editV2`（已授权）：业务参数**平铺**提交
  - `/product/auditList`（已授权，2026-09-20 探测）：审核记录查询，`publish_status` 0-审核中 1-通过 2-拒绝
  - `/material/uploadImageSync`（已授权，2026-09-20 探测）：素材中心上传（换主图前置）
  - `/product/partialEdit`（**30001 缺接口权限包**）：官方的部分编辑接口，待博库申请
- 输出：
  - data-service：`DouyinProductClient.updateTitle`（平铺 + `commit=true`）、`listAuditRecords`/`isAuditPending`、`uploadMaterialImage`；控制器新增 `/{goodsId}/audit-records`
  - store-patrol：`updateTitle` 转发；`updateMainImage` 本地直接抛（不白跑 HTTP）

## 边界

- 在做：换标题（`name` 字段，平铺最小体）；审核状态查询；素材中心上传能力（前置）
- 不做 / 未通：
  - **换主图**：素材上传已授权，但写回商品的入口两条都不通——`partialEdit` 缺权限包、editV2 图片字段拒收外部图片
  - 上下架（卡 30001，业务已决定不申请）
  - 组套挂 SKU（`addSkuBatch`，另立 goal）
  - 直连抖音开放平台（仍走博库代理）

## 依赖

- 博库为代理应用申请 `/product/partialEdit` 权限包（解换主图 + 官方部分编辑）
- 抖音接口**按调用收费**：`updateTitle` 1 次调用；`isAuditPending` 每次 1 次

## 测试商品（用户 2026-09-20 指定）

| 项 | 值 |
|---|---|
| 店铺 | 1000204 今日头条博道专营店（DOUYIN 测试店，验证时临时开 `auto_write_enabled`） |
| 书 | 《一起念童谣》1年级 26秋 — book_id=`38814163` |
| 平台 ID | product_id=`3837777835116855679`，sku_id=`3707085130671874` |
| 实测状态 | ¥36.80 · 在售 · 单 SKU · 库存 170 |

## 已完成的实调记录（2026-09-20）

- 改名成功：`《一起念童谣》1年级 26秋` → `…26秋 正版书籍`，**86 字段逐字段比对仅 `name` 变化**
- 完整复原（回滚值进审核 → ~24s 后自动生效，同时验证了异步语义）
- SKU 价格 3680 分 / 库存 170 / 状态 / 主图全程未动

## Sub-goals

1. **SG1 data-service 重写**：`updateTitle` 改平铺最小体 + `commit=true`；新增 `listAuditRecords` / `isAuditPending` / `uploadMaterialImage`；删除已证伪的全量体机制（`EditableField`/`mergeField`/`editProduct`/`previewEditBody`）与控制器 `/edit-preview`——判据：编译过 + 单测绿
2. **SG2 store-patrol 收敛**：`updateTitle` 转发（不变）；`updateMainImage` 改本地抛并说明两条受阻入口——判据：编译过 + 单测绿
3. **SG3 本地实调复验**（用户在场、计费）：对测试品改名 → `auditList` 查在途 → 回读确认 → 复原——判据：`t_api_audit_log` 有 `/product/editV2` 且 name 如实变化
4. **SG4 换主图打通**（阻塞）：等 `/product/partialEdit` 权限包；或实验 `uploadImageSync` 拿到的素材地址喂回 editV2 是否被接受

## 完成标准

- [x] SG1/SG2 commit 落地，compile + 单测全过
- [ ] SG3 由用户授权后执行
- [ ] SG4 待权限包
- [ ] 能力矩阵文档对应格更新（**待用户明确要求后**再改文档）
