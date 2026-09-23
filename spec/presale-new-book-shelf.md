# 预售新商品自动上架（is_presale 铺货）

> 创建：2026-09-20 ｜ 状态：**开发完成 + 评审修正落地（2026-09-20），待部署生效** ｜ 来源：用户 /pensieve-goal 需求
>
> 落地 commit：SG1 `65e549a0`（data-service）→ SG2 `8664da8e`（store-patrol）→ SG3 `36254784`（scheduler，含 TaskInitializer 注册 cron `0 50 4 * * ?`）→ 评审修正 `22b4ea6b`。部署后任务自动注册，首个执行窗口为次日 04:50。

## 边界补充（评审轮 2026-09-20 回写）

- **单批互斥语义**（2026-09-21 已修）：store-patrol 铺货互斥原为**全局单批**，首跑 13 店只成 1 家；`334970ac` 起改为**按店隔离**（同店串行消双发竞态保留、跨店放行；多店批次 auto 仍全局互斥）。历史实证：presale 场景修复前每天仅 1000037 一家建批。
- **DataX 完成性假设**：任务假设 bm_wdhddspb 的 04:30 同步在 04:50 前完成；任务内做了心跳新鲜度检查（停在昨天时 message 带告警），一次性延迟由 3 天窗口自愈，慢性延迟需看任务日志发现。

## 背景

未到货等待表 `bookuu_source.bm_wdhddspb` 驱动的预售链路**只覆盖「商品已发布」的未到货品**：04:45 `PresaleProductTask` 的候选 SQL（`queryDelistCandidates`）第一条硬条件就是

```sql
AND m.product_id IS NOT NULL AND m.product_id <> ''  -- 商品在的（发布过，num_iid 有效）
```

**卡点**：新进入等待表的商品大多**该店还没发布过**（无 num_iid）→ 进不了预售候选 → 走铺货（publish）又被博库以「库存低于上架要求」拒绝（`t_auto_stock_log` 中 `error_type='库存不足'` **42,156 条**，第二大失败类型）。结果是这些新品**永远进不了店**——预售链路也就没有起点，目前对它们不做任何操作。

**目标**：对**近 3 天新进入等待表**的商品（= 每日新增 + 失败重试窗口），在**所有预售功能开启的店铺**上架（publish 带 `is_presale=1` 忽略库存检查），记录上架情况；上架之后的库存逻辑保持现状不变。

## 输入 / 输出

**输入**
- `bookuu_source.bm_wdhddspb`：`oracle_created_at`（Oracle 侧等待行创建时间 = 首次进入等待表）落在近 3 天
- 目标店铺 = `bookuu.t_shop_config.presale_config->>'enabled' = 'true'`（读配置，名单见「待实测」）

**输出**
1. data-service `POST /api/v1/data/products/publish` 新增**可选**参数 `is_presale`，透传博库 `publish.php`（**博库侧接口已具备**）
2. store-patrol 铺货链路（`stockOneBook` / `run-by-bookids` / `realtime`）支持 `is_presale`
3. scheduler 新任务 `PRESALE_NEW_SHELF`：每日 04:50（跟在 PresaleProductTask 04:45 之后）→ 逐店铺货 → 台账
4. 上架情况记录：复用 `store_patrol.t_auto_stock_log`（batch_id / shop_code / book_id / status / steps_json / error_msg / error_type）

## 候选口径（复用现有预售筛选的写法）

```sql
-- 伪代码：与 PresaleProductTask 同构（等待表心脏 + mapping 反查 + 台账幂等），只是把
-- "商品已发布" 反过来取补集，并加 3 天窗口
SELECT w.book_id
FROM bookuu_source.bm_wdhddspb w
WHERE w.oracle_created_at >= CURRENT_DATE - 3          -- 近 3 天新进的（增量 + 重试窗口）
  AND w.expected_arrival_date::date >  CURRENT_DATE    -- 还没到货
  AND w.last_synced_at::date      >= CURRENT_DATE      -- 心跳在（Oracle 行仍存在）
  AND NOT EXISTS (                                      -- 该店已有可用商品 → 归预售 v3 管，本任务不管
    SELECT 1 FROM bookuu.t_product_shop_mapping m
    WHERE m.shop_code = ? AND m.book_id = w.book_id
      AND m.product_id IS NOT NULL AND m.product_id <> '' AND NOT m.deleted
  )
  AND NOT EXISTS (                                      -- 近 3 天已铺成功 → 幂等防重
    SELECT 1 FROM store_patrol.t_auto_stock_log l
    WHERE l.shop_code = ? AND l.book_id = w.book_id
      AND l.status = 'SUCCESS' AND l.created_at::date >= CURRENT_DATE - 3
  )
```

**「怎么判断已经成功」（用户提的疑问）**：两层信号
| 层级 | 信号 | 时效 | 用途 |
|---|---|---|---|
| 当天 | `t_auto_stock_log.status='SUCCESS'`（publish 接口返回成功） | 即时 | 幂等防重（3 天窗口内不重复铺） |
| 落地 | `t_product_shop_mapping` 出现该 (shop, book) 的 product_id | T+1（博库每日同步） | 真正的"上架成功"地面真相；未出现则 3 天内自动重试 |

> 设计上不引入水位线表：3 天窗口 + 幂等存在性判断即可同时表达「每日新增」与「失败重试」。窗口外仍失败的书**不处理**（保持"只做新增"的边界）——需要时可人工补。

## 边界

**在做**
- 近 3 天新进入等待表的商品 × 预售开启店铺 × 该店无可用商品
- 上架复用既有铺货链路（解禁 → publish → 已存在/在售处理 → 记录），只多带一个参数
- 结果落现有台账，可查成功率与失败类型

**不做**
- ❌ 不处理窗口外的存量（用户明确：只处理每日新增）
- ❌ 不改库存/占位逻辑——「库存逻辑后面保持一致」
- ❌ 不动主店 1000012 / 1000061（红线）
- ❌ 不改预售 v3 的占位、发货时限、断同步链路
- ❌ 不新建台账表（复用 `t_auto_stock_log`）

## Sub-goals

1. **data-service 透传 is_presale** — `DataController.publish` + `BookuuApiClient.publish` 增加可选参数；**不传时不带该字段**（普通铺货行为一字不变）
   *判据*：单测覆盖「传 1 / 不传」两分支（不传时请求体无 is_presale）+ `mvn test` 过 + commit

2. **store-patrol 铺货链路支持 is_presale** — `stockOneBook` 参数化，`AutoStockController` 的 `run-by-bookids` / `realtime` 接受 `isPresale`；缺省 false 行为与现在完全一致
   *判据*：单测（缺省路径行为不变 + isPresale=true 时透传 data-service）+ 编译 + commit

3. **scheduler 新任务 PRESALE_NEW_SHELF** — 每日 04:50：按上述候选口径取书 → 对预售开启店铺逐个调 `run-by-bookids`（isPresale=true）→ 记录批次与数量；沿用任务框架（TASK_CODE / 执行日志 / 失败可查）
   *判据*：单测（候选口径：窗口/心跳/补集/幂等 + 店铺筛选 presale_config.enabled=true）+ 编译 + commit

## 已实测（2026-09-20，生产库）

**① 每日新增规模**（`SELECT oracle_created_at::date, COUNT(*) FROM bookuu_source.bm_wdhddspb GROUP BY 1`）

| 日期 | 09-20 | 09-19 | 09-18 | 09-17 | 09-16 | 09-15 | 09-14 |
|---|---|---|---|---|---|---|---|
| 新增 | 10 | 8 | 35 | 47 | 45 | 50 | 84 |

→ **每日新增 8~84 本（近一周日均约 40 本）**；3,404 是累计存量（未到货书一直挂在表里，到货才移除），**不能拿它推日增**。
→ 量级估算：40 本/天 × 13 家店 ≈ **520 次 publish/天**，3 天窗口峰值约 1,600 次/天——很轻。

**② 目标店铺名单 = 13 家**（`presale_config->>'enabled'='true'`）

| 平台 | 店铺 |
|---|---|
| PDD（12） | 1000094 土星拼多多店、1000200 火把拼多多店、1000218 拼多多木垛书籍店、1000220 拼多多土星书籍店、1000234 博道图书音像店、1000235 博库图书音像店、1000236 九层拼多多店、1000237 九层书籍店、1000238 九层图书音像店铺、1000241 出版集团拼多多店、1000242 出版集团图书音像店、1000296 博库小说专营店 |
| 天猫（1） | 1000037 火把天猫店 |

排除说明：1000038 土星天猫店 `presale_config.enabled=false`；1000079 / 1000202 / 1000023 / 1000078 四家天猫店 `presale_config=NULL`（授权缺口，见记忆 `project_tmall_onboarding_no_presale`）。

**③ 幂等查询走现有索引**：`t_auto_stock_log` 有 `idx_auto_stock_log_shop (shop_code, created_at DESC)`——3 天窗口 + 同店查询可直接命中，**不新增索引**（极简优先）。

## 完成标准
- [ ] 三个 sub-goal 的 commit 落地
- [ ] compile + 单测全过
- [ ] 缺省路径（不传 is_presale）行为与现状完全一致（回归证据）
- [ ] spec 与代码一致（变更先改 spec）

---

## 第二阶段：D0 自动闭环（2026-09-21 拍板）

> 状态：**开发中** ｜ 决策：用户最初提议 copy 一份 V3 链专用于新品预售，经讨论改为**同一条 PRESALE_NEW_SHELF 链加 D0 触发口**（不 copy），"你先做2"。

### 背景

publish(is_presale=1) 当天只把商品建进店铺（仓库态），**预售属性零配置**——断同步/占位/发货时限都要等 T+1 mapping 回填后、次日 04:45 `PresaleProductTask` 场景 1 才设置（「D0 裸奔窗口」：库存不可信、无预售承诺）。9/21 首跑 1000037 产出 29 本即暴露此缺口（含在售无占位书 39921350）。

### 流程（PRESALE_NEW_SHELF 第二阶段，同任务内串联）

1. **等批次落账**：逐店触发铺货（不变）后，轮询 `t_auto_stock_log`（scheduler 直查 PG，`COUNT(DISTINCT book_id)` 达到提交数即完成；上限 **120 分钟**，超时留 D1）

   > 窗口 40→120 分钟（2026-09-23）：40 分钟是"单店 1000 本 ~5-10 分钟"时代的估值。16 店并发后书池 5 线程全局共享（~30 本/分钟），当天 1790 本实测批次阶段 ~55 分钟，旧窗在 11 家完成时到期、7 家被砍 —— D0 预售属性缺失拖到次日（"天猫后台没有预售"事故）。轮询每 10s 一次 COUNT，**批次提前落账即提前进 D0**，窗口大不白等；120 分钟覆盖 ~2× 增长余量。
2. **整批反查 numIid**：调 store-patrol 新端点 `GET /api/v1/ops/auto-stock/numiids?batchId=`（SUCCESS 书逐本三级寻址：mapping→平台 outer_id→博库 search）。发布后收录有秒~分钟延迟 → 轮询至多 3 次（间隔 15s），仍 null **留 D1**
3. **按平台设置预售**（仅 COMPLEX 店；SIMPLE 店新书保持仓库态，到货由 simplePresaleHandler 上架，无预售动作）：
   - **天猫**：`arrival = 预计到货 + buffer（钳 ≥T+3）`、`placeholder = PresaleStockCalculator.placeholder(到货量, 已订量)`（null→SKIPPED 可售≤0）→ `triggerTmallPresaleV3`；degraded 处理与场景 1 一致（delisted 达成记 TMALL_DELIST，未达成记 FAILED 次日重试）
   - **PDD**：到货+buffer 超 30 天上限 → 不做（D1 场景 1 会下架）；否则 `limit = 到货+buffer-现在（秒，[1天,30天]）` + placeholder → `triggerPddPresaleShipment`；有 commitId 记 PENDING（PddCommitCheckTask 回写）
4. **台账**：与场景 1 同表同 action（`t_presale_action_log`：TMALL_PRESALE / PDD_PRESALE / TMALL_DELIST）。幂等闭环**分平台**：天猫 D0 SUCCESS 会被 D1 候选守卫挡住（守卫查 TMALL_PRESALE/TMALL_DELIST）；**PDD 不闭环**——主链候选本无 PDD_PRESALE 守卫、每日重提预售时限是存量既定行为（平台侧幂等），D0 的 PDD 行不挡 D1 重提，重提无害。D0 动作前查当日同 action（天猫含 TMALL_DELIST）SUCCESS/PENDING 防手动重跑双写
5. **getTimeoutMs**：override 至 **2.5h**（批次等待 120min + 反查轮询 + 逐本动作 ~20min）。04:50 起跑 → 最坏 ~07:20 结束，不与 09:30 动销铺货的互斥闸相撞

### 边界（不做）

- ❌ 不改 `PresaleProductTask` 候选/动作逻辑（主链不动，仅抽 `logAction` 为共享 `PresaleActionLogger`，调用点零语义变化）
- ❌ D0 任何失败（批次超时/反查不到/动作失败）**不判任务 FAILED**——铺货使命已完成，D1 主链兜底；D0 结果计数只进 message
- ❌ 不做 D0 的超限下架 / RESTOCK / 还值（D1 主链职责）
- ❌ 不新建表、不加索引（`t_auto_stock_log.idx_auto_stock_log_batch` 已覆盖批次查询）

### Sub-goals（第二阶段）

4. **store-patrol 整批反查端点** — `resolveNumIidsByBatch`（DISTINCT ON book_id 防重行）+ `GET /auto-stock/numiids`；*判据*：编译过 + controller 单测
5. **PresaleActionLogger 抽取** — t_presale_action_log INSERT 抽共享 @Component，`PresaleProductTask` 两个私有 logAction 委托；*判据*：`PresaleProductTaskTest` 全绿
6. **D0 第二阶段** — SHOPS_SQL 扩 platform/mode/buffer_days（SELECT 列，非 WHERE 过滤）；等批/反查/动作/台账四步；*判据*：纯函数单测（T+3 钳制、PDD 超限、limit 区间）+ 既有 SQL 契约测试更新 + 全测试过
