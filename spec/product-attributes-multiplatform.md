# 商品类目属性接口体系 —— 全平台扩展（product-attributes-multiplatform）

## 背景

抖音版（`douyin-category-attributes.md`，2026-12-03）落地后用户拍板：**所有平台都应该有补充商品属性的能力**。2026-12-03 对拼多多 / 快手 / 视频号 / 天猫做了只读摸底（全部线上实测，见「实测依据」），四个平台的「读已填 / 读模板 / 写回」三条链路全部可走代理，无一需要新权限包（天猫两个旧类目口除外，已换口）。

## 实测依据（2026-12-03，全部代理只读实测）

| 平台 | 读已填 | 读模板（必填/类型/可选值） | 写回 | 形态要点 |
|---|---|---|---|---|
| DOUYIN | `/product/detail` → `product_format_new` | `/product/getCatePropertyV2(category_leaf_id)` | `/product/editV2` 全量 `product_format_new` + commit=true | 读大写 Value/Name，写小写；异步机审 ~24s |
| PDD | `pdd.goods.detail.get` → `goods_property_list[]{ref_pid,vvalue,vid,punit,template_pid}` | **`pdd.goods.cat.template.get(cat_id)`** → `open_api_response.properties[]{ref_pid,name,required,control_type(0文本/1枚举/7日期),value_type(1=带单位),value_unit,values[{vid,value}],template_pid=id,is_sale}` | `pdd.goods.information.update` 全量，`goods_properties[{ref_pid,value,vid,value_unit,template_pid}]`（现有 `buildInformationUpdateParams` 基底） | 异步两段审核；模板 15904 共 16 属性仅 ISBN 必填；出版社 735 可选值/品牌 1000 |
| KUAISHOU | `open.item.get` → `itemPropValues[]{propId,propName,radioPropValue{propValueId,propValue},checkBoxPropValuesList[],textPropValue,unitPropValueId/Name}` | **`open.item.category.config(categoryId)`** → `data.propConfigs[]{propId,propName,required,propInputType(RADIO/CHECKBOX/TEXT/DATETIME/IMAGE),customInput,propValueMaximum,unitProp[],inputFormatConfig}`；RADIO/CHECKBOX 非自定义的可选值走 **`open.item.category.prop.value.search(categoryId,propId,propValue?,cursor,limit≤500)`** → `{cursor,total,propValues[{propValueId,propValue,needContentNumber}]}` | `open.item.edit` {itemId, spuId(必带), `itemPropValues`(JSON 数组，**全量替换**), `updateItemPropValues=true`} | 品牌 67,196 个可选值只能按名搜；连续调用触发 802005 限流（MAX_QPS=100）；模板 1974 共 21 属性 7 必填（ISBN/书名/作者/开本/是否套装/出版社名称…） |
| WECHAT（视频号） | `/channels/ec/product/get(data_type=1)` → `product.attrs[]{attr_key,attr_value}`，叶子类目 = `cats` 末位 | **`/shop/ec/category/getcategoryproductrule(cat_id, release_mode=0)`** → `product_attr_list[]{name,type_v2(string/select_one/select_many/integer/decimal4/integer_unit/decimal4_unit),value(";"分隔的选项或单位列表),append_allowed,hint,required_rule.rule_type(1必填/2选填/3条件必填)}`；旧口 `/channels/ec/category/detail` 仍可用（`is_required`） | `/channels/ec/product/update` 全量（现有 `updateProduct(mutator)` seam），`attrs` 合并后整组回传，`listing=1` 才写线上 | 属性按**名称**键；整数+单位形态 `图书册数="1 册"`；更新触发审核；`/channels/ec/...getcategoryproductrule` 路径 40066，必须 `/shop/ec/` 前缀 |
| TIANMAO | `taobao.item.seller.get(fields=num_iid,cid,props,input_pids,input_str)` → `props="pid:vid;…"`、`input_pids`/`input_str` 逗号对齐 | **`alibaba.item.edit.schema.get(item_id)`** → `<itemSchema>` XML，`<field id="prop_<pid>" name type(input/singleCheck/multiCheck)>`，`<rules><rule name="requiredRule" value="true"/>`，`<options><option displayName value/>`；单选/多选带当前值 | `alibaba.item.edit.fastupdate`（现有改标题同协议）xml_data：`<field id="prop_<pid>"><value>…</value></field>` + `update_fields` 列 `prop_<pid>`（**增量**，无需合并） | 旧类目口 `taobao.itemprops.get`/`itempropvalues.get`/`tmall.item.*.schema.get`/`taobao.item.get` 全部 isv.permission-api-package-limit；schema 只含可编辑属性（ISBN/出版社/作者/书名等发布后锁定，不在 schema）；**部分图书 `CHK_BOOK_PROP_ITEM_IN_FULL_TRUST_NOT_ALLOW_TOP`（完全信任图书不允许 TOP 端编辑）**；1000202 在售 185,072 |

## 输入 / 输出

统一入口不变（`/api/v1/data/products` 路径族），**按 shop 路由平台**（替代 `requireDouyin`）：

| 端点 | 变化 |
|---|---|
| `GET /{goodsId}/attributes?shop=&refresh=` | 五平台：模板全量 × 已填 × 缺口（统一视图，见下） |
| `POST /attributes/check-batch` | 五平台（≤20） |
| `POST /{goodsId}/attributes/fill` | 五平台：`attributes {键: 值}`，**键 = 平台属性键（pid）或属性名（唯一匹配）**；值 = 文本 / 可选值名或值 id / 数组（多选） |
| `POST /attributes/scan` / `GET /attributes/scan` | **仍仅 DOUYIN**。其他平台 list 不带属性（快手/视频号/PDD 列表无属性，天猫 schema 每品 82KB），全店扫描=逐品 detail：快手 10 万品级×0.3s、天猫 18.5 万品——成本待用户拍板，非抖音店触发直接拒绝并说明 |

统一视图（check 响应）：

```
{ platform, shop, goodsId, name, categoryId, categoryName,
  attributes: [{ key, name, required, type, customInput, options:[{value,name}]|null, maxValues, filled:[…], missing, editable }],
  requiredMissingCount, requiredMissing:[name…], notes:[…] }
```

fill 值解析规则（各平台适配器实现，口径一致）：文本直填；单选按值 id 或名精确匹配 options，匹配不到且允许自定义 → 自定义，否则报错附可选值；多选收数组；单选拒绝多值；整数+单位接受 `"1 册"` 或数字+模板单位。单条校验失败整单拒绝。

## 边界

- 在做：五平台 check / check-batch / fill；模板进程内缓存 24h + `refresh=true`；快手非自定义单选/多选的可选值按 (categoryId, propId) 缓存、品牌（propId=102）不拉全量只按名搜；天猫 schema 按类目缓存字段定义（当前值仍逐品读）。
- 不做：非抖音平台的全店扫描——**用户 2026-12-03 拍板「先放放」**，不再探、不再提；非抖音店触发 scan 直接拒绝并提示 check-batch（拼多多/快手/视频号列表不带属性=逐品详情；天猫 `items.onsale.get` 虽带 `props` 但 input_pids 为空、50 条里 28 个 cid、每 cid 要一次 82KB schema.get，且四平台当前必填集都是老字段，全扫无价值）；主题词自动生成；写后自动轮询读回（fill 响应给各平台生效提示）；视频号条件必填（rule_type=3）的组合求值——按「条件必填」原样透出，不计入缺口。
- 安全：fill 走写守卫 + 审计（与抖音版同）；天猫 `CHK_BOOK_PROP…NOT_ALLOW_TOP` 原文透出为不可编辑；快手限流（802005）原文透出。

## Sub-goals

1. **骨架**：`ProductAttributeAdapter` 接口 + `ProductAttributeService` 门面（按 shop 路由）+ 抖音适配化 + controller 去抖音硬编码 + scan 平台门禁 — 编译+测试绿
2. **PDD 适配器**：`cat.template.get` 读 / `goods_property_list` 解析 / 值解析 / 合并全量 `information.update` + 单测 — 同上
3. **快手适配器**：`category.config` 读 / `prop.value.search` 可选值缓存 / `itemPropValues` 解析 / `open.item.edit` 全量回传 + 单测 — 同上
4. **视频号适配器**：`getcategoryproductrule` 读 / `attrs` 解析 / `updateProduct` attrs 合并 + 单测 — 同上
5. **天猫适配器**：`edit.schema.get` XML 解析 / `props`+`input_*` 解析 / `fastupdate` 增量 xml + 单测 — 同上
6. **文档**：API_DATA_SERVICE.md #45 改五平台 + 能力矩阵 + 工作报告

## 完成标准

- [ ] 六个 sub-goal commit 落地，`mvn test` 全绿
- [ ] 端点与文档一致；写口带守卫与审计
- [ ] 不对线上商品执行任何写（五平台 fill 通道交付，执行待授权）
