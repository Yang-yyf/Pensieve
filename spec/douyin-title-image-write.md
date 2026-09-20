# 抖音换标题 / 换主图（editV2 全量体读-改-写）

## 背景

抖音与天猫动作对齐的下一格：**换标题、换主图**。两平台都缺独立字段级写接口——
抖音 `/product/editV2` 是唯一路径，且 2026-09-16 实测确认它有两个危险属性：

1. **缺参不拦截**：字段没传不会被拒，直接按"传了的"提交；
2. **最小体即真实提交**：`commit=1` 的最小请求体真的改了线上商品名（09-16 事故）。

所以不能"只传要改的字段"，只能 **读全量体 → 原地改一个字段 → 全量回传**，
并且提交前必须守卫全量体的完整性（残缺体 = 清空线上字段）。

## 输入 / 输出

- 输入：
  - `/product/detail`（已授权、已实证）→ 商品全量体（detail 即商品本体，`spec_prices[].sku_id` 键名）
  - `/product/editV2`（已授权，09-16 无参探测返回"参数 product_id 是必填并且未传"）→ 提交全量体
  - 抖音代理 `douyin.php`（passport + shop + method 平铺 form）
- 输出：
  - data-service：`DouyinProductClient.updateTitle / updateMainImage` + `previewEditBody`（只读预览，不提交）
  - data-service：`POST /api/v1/data/products/{id}/main-image` 支持 DOUYIN；新增 `/edit-preview`
  - store-patrol：`DouyinPipelineClient.updateTitle / updateMainImage` 去掉 unsupported

## 边界

- 在做：标题（`name`）、主图（`img`）两个字段；只读预览；全量体完整性守卫；调用链打通（data-service → store-patrol）
- 不做：
  - SKU 图（`spec_prices[].img` 写入语义未验，`updateSkuImage` 保持 unsupported）
  - 上下架（卡 30001 权限包，业务已决定不申请）
  - 组套挂 SKU（`addSkuBatch`，另立 goal）
  - 直连抖音开放平台（仍走博库代理）

## 依赖

- `/product/detail` 与 `/product/editV2` 的**实测联调**（本轮代码就绪后由用户授权、在测试店单笔验证）
- `docs/ops/三平台基础操作能力矩阵_20260915.md`（能力底表）、`docs/input/抖音代理接口探测_20260908.md`

## 测试商品（用户 2026-09-20 指定）

| 项 | 值 |
|---|---|
| 店铺 | **1000204 今日头条博道专营店**（DOUYIN 测试店） |
| 书 | 《一起念童谣》1年级 26秋全 — book_id=`38814163` |
| 平台 ID | product_id=`3837777835116855679`，sku_id=`3707085130671874` |
| 现价 | ¥36.80 · 在售（online_status=1 / flags=1）· 单 SKU |

## Sub-goals

1. **SG1 data-service editV2 底座**：`DouyinProductClient` 增 `EditableField` 白名单（name/img）、`mergeField`（合并 + 完整性守卫）、`editProduct`（detail→merge→editV2）、`previewEditBody`；`updateTitle` / `updateMainImage` 接上——判据：编译过 + 单测（合并保字段、缺关键字段拒绝、预览不发写请求）绿
2. **SG2 data-service 控制器**：`/main-image` 分支到 DOUYIN；新增 `/edit-preview`（只读，`exec(..., false, ...)`）——判据：编译过 + 控制器单测
3. **SG3 store-patrol 打通**：`DouyinPipelineClient.updateTitle / updateMainImage` 换成走 data-service 端点（去掉两处 unsupported）——判据：编译过 + 单测（请求体/路径断言）
4. **SG4 联调验证**（需用户授权 + 计费）：`/edit-preview` 拉全量体核对 → 单笔改标题 → 平台回读 → 改回；主图同法——判据：审计 `t_api_audit_log` 有 `/product/editV2` 且 code=10000，平台如实变化

## 完成标准

- [ ] SG1~SG3 commit 落地，compile + 单测全过
- [ ] SG4 由用户授权后单独执行（抖音接口按调用收费，全程 ≤ 6 次）
- [ ] 矩阵文档 ⑤/⑥ 对应格更新（**待用户明确要求后**再改文档）
