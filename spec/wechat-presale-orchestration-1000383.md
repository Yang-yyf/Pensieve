# 视频号 1000383 接入预售编排

## 背景
视频号预售全链路已验证（12-15：后台手动品审核过并上线；API 端点真写生效）。scheduler 预售编排（PresaleProductTask，COMPLEX 模式四平台）无 WECHAT 分支——WECHAT 进程被显式跳过（注释「47001 未开放」已过时，代理 int 标记修复后可写）。用户拍板：编排接入，开关只开 1000383 一家。

## 输入 / 输出
- 输入：bookuu_source.bm_wdhddspb（按书到货单，6013 本）× bookuu.t_product_shop_mapping（1000383 有 9788 行）→ 候选；ShipinhaoProductClient.updatePresaleShipment/restoreShipment/setSaleStatus(1000383)
- 输出：PresaleProductTask WECHAT COMPLEX 分支；t_shop_config 1000383 presale_config={"enabled":true,"pdd_buffer_days":2}（SQL 已执行：12-15 enabled=true 生效；12-16 键名对齐 pdd_buffer_days——loader 读该键，缺省同为 2）

## 边界
- 在做：processShop WECHAT 分支（场景1 进预售+超限下架；场景2 出预售恢复+下架品回上架）；台账 WECHAT_PRESALE/WECHAT_RESTORE；TDD
- 不做：1000382 及其他 wechat 店（不配 enabled 即天然关闭）；SKU 定向预售（客户端未实现）；PresaleGiveupGuard/NewShelfTask 的 WECHAT 专项改动（enabled=true 的副作用=新书自动铺 1000383，属编排既有语义，报告里明说）
- 前置：#12065（读回盲区修复）先上线——否则编排首跑撞误报失败

## 关键语义（复用既有模式）
- 超限下架：预计到货+buffer 超 **15 天** → 下架待到货恢复（同快手 15 天模式）。客户端钳 [4,15] 天（付款后发货时限 full_payment_presale_delivery_time，12-15 探针实测约束）——spec 初稿写 30 天是错的：16~30 天到货的书会被钳到 15 天承诺发货、货未到必违约。判定与快手 KUAISHOU_PRESALE_MAX_DAYS 同构（含「已进预售先出再下架」守卫）
- 进预售：presale-shipment（client 钳 [4,15] 天）
- 出预售：restore-shipment + 下架品 setSaleStatus(1)
- 签名书忽略：既有候选过滤已带（书名含「签」）

## Sub-goals
1. TDD：processShop WECHAT 分支——进预售 happy/超限下架/出预售恢复 三用例
2. 实现：分支代码 + 台账动作名 WECHAT_PRESALE/WECHAT_RESTORE
3. 全模块测试 → commit
4. t_shop_config 1000383 开关 SQL（用户已授权）
5. 部署依赖：#12065 先上线

## 完成标准
- [ ] 全模块测试 0 失败
- [ ] 编排分支 commit 落地
- [ ] 开关 SQL 执行（授权已给）
- [ ] #12065 已上线

## 调用链选型（12-15 调研定案）
- 四平台现有链路：scheduler → StorePatrolClient → store-patrol `/patrol/{platform}-presale/*` → 平台管道。
- **WECHAT 选直连**：scheduler → data-service 统一端点 `POST /api/v1/data/products/{goodsId}/presale-shipment` / `restore-shipment`（已上线，含审计；盲区修复 #12065 部署中）。不走 store-patrol 新增管道（省两层新代码）；StorePatrolClient 里加 wechatPresaleShipment/wechatRestoreShipment 两个方法（RestTemplate 直调 data-service，地址沿用既有 data-service base 配置）。
- 上下架走 setSaleStatus 语义（listing/delisting）——经同一 data-service sale-status 端点（如无则补）。
- PresaleProductTask WECHAT 分支：抄 PDD 超限模式（超 30 天→setSaleStatus(0) 下架待到货恢复；限内→presale-shipment）；场景2 到货→restore-shipment + 下架品回上架。台账 WECHAT_PRESALE/WECHAT_RESTORE。
- 已核实：1000383 无 presale_config（NULL）→ 开关 SQL `update bookuu.t_shop_config set presale_config='{"enabled":true,"pdd_buffer_days":2}' where shop_code='1000383'`（用户授权过「打开1000383」）；1000382 不配即天然关闭。
- 前置：#12065 上线后才启用开关（SQL 后置到部署后执行）。
