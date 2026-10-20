# 快手商品客户端接入（KuaishouProductClient）

## 背景

1020 分支目标「视频号+快手接入」的快手侧。代理 `https://yzai.bookuu.com/proxy/kuaishou.php` 已发布，2026-10-20 探测（docs/input/快手代理接口探测_20261020.md）确认读三件套+写五件套全部授权可达。店铺 1000113 已在 t_shop_config 注册 platform=KUAISHOU（router 自动路由）。

## 输入 / 输出

- 输入：探测定案的 method 表 + 参数约定（kwaiItemId 命名 / flat 参数 / 分单位 / {status,message:{result,code,data}} 信封）
- 输出：`KuaishouProductClient implements PlatformProductClient`（data-service platform 包），router 即插即用，`/api/v1/data/products/*` 全端点对 1000113 生效

## 边界

- 在做：读（detail/list/sku-list）实现+**真实联测**；写（改价/批量改价/上下架/标题/库存/图片转换/主图/预售 serviceRule）**只实现不跑**（用户 2026-10-20 明确：写功能得到允许后才跑）
- 不做：组套 mealDetail（有线索未验证，另立）、博库侧同步任务/映射表（scheduler 侧后续）、skill-dev-kit 之外的文档、presale 编排层（store-patrol 后续）

## 依赖

- 博库快手代理（passport 通用，shop=1000113 加白已完成）
- t_shop_config（已就绪）、ApiAuditService、PlatformAuditContext

## Sub-goals

1. **骨架+信封+审计** — KuaishouProxyProperties + KuaishouProductClient.callApi（五态：OK result=1 / KS_ERROR 807000 业务错 / GATEWAY_ERROR 805000 / PROXY_ERROR status:false / UPSTREAM_ERROR 非JSON）+ audit（fieldType=kuaishou，itemId 捕获 kwaiItemId）+ 信封表驱动单测。判据：compile+单测过
2. **读三件套** — getProductDetail(open.item.get)/listProducts(open.item.list.get, pageNumber/pageSize)/listSkus(open.item.sku.list.get) + normalize（id=kwaiItemId 字符串、price 分→元、skus[].outerId=skuNick 书号、status shelfStatus 1=onsale/0=instock）+ normalize 纯函数单测。判据：单测过，映射表覆盖探测样本
3. **写五件套+预售（实现不跑）** — updateSkuPrice/updateSkuPriceBatch(skuPriceList JSON)/setSaleStatus(shelf.status.update)/updateTitle(autopass.edit)/updateSkuQuantity(stock.update)/uploadImage(image.upload→kwaiImgUrl)/updateMainImage(autopass.edit imageUrls)/updatePresaleShipment+restoreShipment(edit serviceRule deliveryTimeMode+deliverGoodsInteralTime 秒) + 守卫（requirePositivePrice/requireNonBlank 同抖音）+ 参数构建单测。判据：compile+单测过，**零真实写调用**
4. **读链路真实联测+文档** — 本地起服对 1000113 跑 list/detail/sku-list（真代理）+ skill-dev-kit API_DATA_SERVICE.md 支持平台行补 KUAISHOU + 工作报告。判据：三读接口真数据返回且字段映射符合探测文档

## 完成标准

- [ ] 4 个 sub-goal commit 落地，compile+单测全过
- [ ] 读接口真代理联测通过（list 翻页生效 / detail 42 字段 / sku-list 书号可见）
- [ ] 写接口零真实调用（代码路径仅被单测覆盖）
- [ ] 探测文档与实现一致（spec 是合约）
