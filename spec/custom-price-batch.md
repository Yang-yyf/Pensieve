# 自定义价格批量跑价接口（custom-price）+ price-init 系列标注

## 背景
现有调价面分两类：
1. **系统算价**：`/api/v1/ops/price-by-bookids` 家族（dispatch/submit/price-init）——成本+限价综合算价，**不允许调用方给价**。用户要求：把这个系列（尤其 price-init）**标注**清楚「系统默认算价，禁自定义价」。
2. **自定义价**：现状只有半成品——`bookuu.t_manual_price_pending` 表驱动（运营 SQL 插 book_id+target_price）+ `POST /api/v1/patrol/manual-price/execute`。无 API 提交、无 itemId+skuId 寻址、无同步包装、无终止。

## 需求（用户三条场景）
1. **bookId 批量**：给定店铺 + 书单 + 目标价，批量改价（一书多挂点语义需定）。
2. **itemId+skuId 精确寻址**：天猫 itemId+skuId 为例，其他平台探索统一约定 ID（候选：`product_id + sku_id`，与 `t_product_shop_mapping` 同键）。
3. **同步/异步**：**拆成两个端点**（2026-11-03 用户口径「区分开」）——`/async` 立即返回 taskId；`/sync` 服务端短轮询几秒，超时/失败则**终止该异步任务**（未开跑直接 cancel，已开跑软停）。

## 边界
- 在做：新端点按标准前缀 `/api/v1/ops/shops/{shopCode}/price-custom/{async,sync,tasks/{taskId},tasks/{taskId}/cancel}`；复用 `t_batch_price_task/item`；price-init 系列 api-flat 标注；cancel 软停扩展。
- 不做：不动现有 dispatch/submit/price-init 行为；不动 manual-price 旧通道（保留兼容）；不做价格公式配置。

## 关键设计决策（待拍板项标注 ★）
1. 复用 `t_batch_price_item.target_price`（列已存在）承载自定义价；新增 `PricingStrategy.FIXED`：item 有 target_price 直接用，跳过算价。
2. **限价语义（2026-11-03 用户拍板）**：**什么都不拦截，唯一限制=限价黑名单**。自定义价不做 MAX(limit_price) 钳制，`ignoreLimit` 参数删除；调用方给多少改多少。
3. 黑名单：t_book_price_limit_blacklist 命中即 SKIPPED（唯一业务限制，无开关）。
4. 台账：source=humanCommand、activity=custom_price；**不做 v4 仲裁**（不查/不拦），保留台账便于追溯。
5. itemId+skuId 寻址：item 行直接带 product_id+sku_id → 直改平台；缺一即拒（请求校验，非业务拦截）。bookId 寻址默认**全部挂点**（区别于 workbuddy 单挂点坑）。
6. 同步包装：独立 `/sync` 端点，服务端固定最大等待 110 秒（无参数，2026-11-03 用户口径；压在网关 120s 读超时以内）轮询至完成/超时；`/async` 立即返回。超时 → 终止：CUSTOM_QUEUED→直接 CANCELLED；RUNNING→置 `CANCELLING`，worker 分页循环每页检查即停（未执行 PENDING 置 CANCELLED 留痕）。
7. 并发/预过滤：沿用任务模型（concurrency 列）；不做冷却（自定义价是明确意图）。

## Sub-goals
1. **A. price-init 系列标注**——api-flat 三件套给 dispatch/submit/price-init 三端点加〔系统算价·禁自定义价〕标注 + 控制器 javadoc。判据：三文件标注齐、CSV 校验过。
2. **B1. FIXED 策略 + bookId 端点**——PricingStrategy.FIXED + `/custom-price` 提交（bookId+price[]，挂点展开、黑名单、★限价钳制、台账 humanCommand/custom_price）+ 单测。判据：compile+单测绿。
3. **B2. itemId+skuId 寻址**——同端点第二形态（items[] 带 productId+skuId+price 直改）+ 跨平台约定注释（PDD goodsId/抖音 productId/快手 itemId/视频号 productId 统称 product_id）+ 单测。
4. **B3. 同步包装 + 终止**——waitSeconds 轮询；cancel 软停（CANCELLING 状态 + worker 每页检查 + 未跑 PENDING 置 CANCELLED）+ 单测。
5. **C. 文档收录**——api-flat 三件套收录新端点（含同步/终止语义与★决策落定后的口径）。

## 完成标准
- [x] A 标注落地（三文件，commit 31db3127）
- [x] B1/B2/B3 代码+单测+commit（b6c89c68 + 5cf228f0；2026-11-03 修订：拆同步/异步端点、仅黑名单、标准 shops 前缀；单测 17 条绿）
- [x] C api-flat 收录（aa8f4bd5；2026-11-03 修订为 4 端点新路径）
- [ ] 发版验证（用户触发；依赖：schema-merge 82 执行 + 网关 allowed_paths 加 /api/v1/ops/shops/*/price-custom/*）
