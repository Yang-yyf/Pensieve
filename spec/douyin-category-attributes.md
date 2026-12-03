# 抖音商品类目属性接口体系（attributes）

## 背景

平台对图书类目持续新增必填属性（主题/科目/分类/作品类型…），整改单 8 小时限期分批下发；后台还有「6 天后变更为必填」预告（API 拿不到，2026-12-03 摸底定案）。需要一套独立接口：**指定品检查、用户触发的全店扫描任务、补属性写口**。非必填属性也可填（提前消灭「即将必填」的下一批整改）。

## 实测依据（2026-12-03，docs/report/20261203/20261203_1300_抖音必填属性整改能力摸底.md）

- 读已填：`/product/detail` → `product_format_new`（JSON 串，`{pid:[{Value,Name,PropertyId,diy_type}]}`，**读大写**）
- 读模板：`/product/getCatePropertyV2(category_leaf_id)` → `{property_id,property_name,required,type,diy_type,options[]}`（代理已放行）
- 扫描分母：`/product/listV2` 每品自带 `category_detail.third_cid` + `product_property[]`（已填 pid/value），**游标模式**（use_cursor+cursor_id，页码模式 page×size≤1 万会 40004），size=200；分母=status=0 在售
- 写：`/product/editV2` 顶层平铺**只发改动字段** + `commit="true"`（字符串）；`product_format_new` 的**值须全量**（缺必填时该字段必传）；写时**小写 value/name**
- editV2 生效异步：机审窗口 ~24s，期间锁定不可再编辑

## 输入 / 输出

独立 controller `ProductAttributeController`（`/api/v1/data/products` 路径族下 `/attributes*`），本期仅 DOUYIN：

| 端点 | 说明 |
|---|---|
| `GET /{goodsId}/attributes` | 指定品属性全景：模板全量（必填+非必填）×已填值×缺口标记 |
| `POST /attributes/check-batch` | 批量检查（≤20 品），逐品 detail |
| `POST /attributes/scan` | 触发全店扫描（异步任务，用户控制；同店 RUNNING 中拒绝重复触发） |
| `GET /attributes/scan?shop=&taskId=` | 查任务进度/汇总/缺口清单（taskId 缺省=该店最新一条） |
| `POST /{goodsId}/attributes/fill` | 补属性：attributes `{pid: 文本或值名或数组}`，按模板类型自动判定；合并全量回传 editV2 |

fill 入参简式（好用优先）：`{"2656":"冒险漫画","2763":"数学","2595":["0-1岁","1-3岁"]}`——select 按值名匹配 options 取 valueId，匹配不到且 diy_type=1 → 自定义（value=0），diy=0 → 报错附可选值；text 直填；multi_select 收数组；measure 暂不支持。

## 边界

- 在做：DOUYIN 全套（读/扫描/写）；模板进程内缓存 24h + `refresh=true` 强刷；扫描结果落表 `bookuu.t_product_attr_scan`（DDL 87，启动幂等建表）；扫描中断保存部分结果（partial=true）、启动回收孤儿 RUNNING；fill 严格解析闸门（既有属性解析不出即拒绝写，防清空）。
- 不做：天猫/PDD 属性体系（将来扩）；主题词自动生成（词源未定，fill 只提供通道）；机审后自动读回（fill 响应提示 ~30s 后用 check 复核）；定时自动扫描（用户明确要求手动触发）。
- 安全：fill 走写守卫 + 审计（复用 exec 模板）；editV2 机审锁定窗口内重复 fill 报平台错误原文。

## Sub-goals

1. **读侧**：DouyinProductClient.`getCateTemplate`/`listAttrScanPage` + `DouyinAttributeService`（模板缓存/checkOne/checkBatch）+ 单品与批量端点 + diff 纯函数单测 — 编译+测试绿
2. **扫描任务**：DDL 87 + 异步扫描（翻页+满页启发式终止+逐品 diff+落表）+ scan 触发/查询端点 + 终止条件单测 — 同上
3. **fill 写口**：值解析/校验（select 匹配、diy 判定、multi 数组）+ 全量合并 + editV2 + 端点 + 合并校验单测 — 同上
4. **文档**：API_DATA_SERVICE.md 新节 + 工作报告

## 完成标准

- [ ] 四个 sub-goal commit 落地，`mvn test` 全绿
- [ ] 端点与文档一致；写口带守卫与审计
- [ ] 不对线上商品执行任何写（fill 通道交付，执行待授权）
