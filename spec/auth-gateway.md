# auth-gateway：公网鉴权前置网关（tools factory 的带锁前门）

## 背景

项目最初定位是"AI 操作 tools factory"，现已被 nginx 裸路由成传统微服务——`gateway:8081` 把 `/api/v1/*` 无鉴权转发到各服务。要做一个**独立维护的鉴权网关**：公网入口 → 鉴权 → 透传给现有 nginx，让 AI/人必须持 token 才能操作。用户体系后续有现成数据库（只提供账号密码），鉴权逻辑我们自己做。

## 输入 / 输出

- 输入：用户名/密码（现阶段来自配置文件，后续接现成库）、`Authorization: Bearer <access_token>`
- 输出：独立应用 `tools/auth-gateway/`（Spring Boot 单 jar，不进 docker-compose），提供
  - `POST /auth/login` {username,password} → {access_token(30min), refresh_token(7d)}
  - `POST /auth/refresh` {refresh_token} → 新 access_token + **新 refresh_token**（每次轮换，旧的作废——v1.1.0 起）
  - 其余全部路径：Bearer 校验通过 → **无差别透传**到上游 `gateway`（默认 `http://127.0.0.1:8081`，配置项），401 时返回 JSON 错误体
  - `GET /healthz` 免鉴权（探活）

## 边界

- 在做：鉴权 + 透传代理（method/path/query/headers/body 原样）、JWT 签发与校验、配置文件用户源（bcrypt）、**双模转发**（Content-Length 已知且 ≤ `auth.gateway.max-buffer-bytes`(默认 64MB) 时内存缓冲后带 CL 发送；未知长度/超大走流式 chunked，均不落盘）
- 部署形态：**K8s**（2026-10-09 用户确定）——Dockerfile 多阶段构建 + k8s/ 清单（ConfigMap/Secret/Deployment/Service），systemd 方式降为备选
- 不做：
  - 完整 OAuth2 授权码流/三方接入；用户管理 CRUD
  - HTTPS 终结、域名、公网端口规划（运维侧决定，应用只监听配置端口）
  - 不改现有 gateway/nginx/docker-compose 任何文件；不进 compose
  - ~~refresh 撤销与黑名单~~ / ~~权限分级~~——**2026-10-10 v1.1.0 部分收编**：refresh 轮换+重放全链失效+登录顶号（见下方扩展 Goal）；权限粒度=每用户路径白名单。仍不做：主动 revoke 端点、方法级/数据级权限

## 依赖

- JDK 21 + Maven（对齐仓库现状）；jjwt（JWT）、spring-security-crypto（仅 BCrypt，不引 security 全家桶）、JDK HttpClient（代理，零额外依赖）
- 上游可达 `gateway:8081`（宿主机 `127.0.0.1:8081`）
- 端口：**8091**（稀疏段，提交前实测占用）

## Sub-goals

1. **骨架 + 登录/刷新** — 应用骨架（`tools/auth-gateway/`，包 `org.yunzhen.authgateway`）、`UserStore` 接口 + 配置文件实现（bcrypt 校验）、`/auth/login`、`/auth/refresh`、JWT 签发（HMAC-SHA，jjwt 按密钥长度自动选算法，线上实测 HS512；密钥配置项）。完成判据：单测覆盖（账密对/错、refresh 换发、过期 token 拒绝），`mvn test` 全绿
2. **鉴权过滤 + 透传代理** — `BearerTokenFilter` 校验 access JWT → JDK HttpClient 流式转发（透传 path/query/headers/body，剥离 `X-Forwarded-*` 重写、附加 `X-Auth-User`），豁免 `/auth/*` `/healthz`，401 JSON。完成判据：MockWebServer 单测验证透传保真（方法/路径/查询/头/体）、无 token 与伪 token 均 401、5MB body 流式转发不 OOM
3. **部署收尾** — README（构建、systemd unit 样例、配置项表、curl 演示）、`application.yml` 样例（端口 8091/上游/密钥/示例用户）。完成判据：按 README 三条命令可跑

## 完成标准

- [ ] 3 个 sub-goal commit 落地（tools 仓，显式路径 add）
- [ ] `mvn clean compile` + 全部单测过
- [ ] spec 与代码一致（变更先改 spec）
- [ ] 不触碰 gateway/、各服务、docker-compose*（git diff 验证）

## 审查轮修订（2026-10-09，reviewer 独立验证后采纳）

- 剥离集扩大：客户端携带的 `X-Auth-User`/`X-Real-IP`/`X-Forwarded-*`/`Forwarded`/`Authorization`/`Expect` 一律不下发（身份走私/受限头/凭据外泄三项修复）
- GET/HEAD 走 `noBody()`（消除 chunked-0）；构造期异常统一 502 JSON（原受限头/非法 URI 会 500 白板）
- 占位密钥启动即拒（`change-me-*` 值）、secret 缺失启动即败（@PostConstruct）
- 日志入库对齐仓库检查清单（PgBatchAppender + logback-spring.xml，prod profile）+ 放行/拒绝访问日志
- 流式分支测试补真覆盖（强制流式 + chunked 解码断言）；新增 contextLoads 装配测试
- 登录对未知用户做等时 bcrypt（时序侧信道抹平）

## 已拍板决策（2026-10-09）

| # | 决策 |
|---|---|
| 1 | 调用形态：人输账密调 login 换 token，AI 携带 token 调 API（无浏览器页面） |
| 2 | JWT + refresh token（access 30min / refresh 7d；原「不做撤销」v1.1.0 起改为轮换+顶号，见 2026-10-10 扩展 Goal） |
| 3 | Spring Boot 单 jar，独立文件夹，不进 compose |
| 4 | 用户源现阶段配置文件，留 `UserStore` 接口接后续现成库 |
| 5 | 生产用户源 = `db`：读 book-sale-agent **生产**用户表 `book_agent_db_prod.bm_user`（开发库 schema 为 `book_agent_db`），只读账号即可；`config` 模式仅留作本地演练（2026-10-09 用户拍板） |

---

## 扩展 Goal（2026-10-09 /goal）：行为记录 + SQL 查询

### 需求 1：接口行为记录
- 网关层记录**指定接口**的入参（method/path/query/body）与返回值（status/body）+ 用户/耗时
- **哪些接口可配置**：`auth.audit.paths`（Ant 风格），命中才记
- 落库：`bookuu_log.t_gateway_behavior_log`（启动 CREATE TABLE IF NOT EXISTS，自包含免运维）
- body 捕获上限 `auth.audit.max-capture-bytes`（默认 64KB，超出截断）；流式分支用 Tee 流捕获，不破坏不落盘语义
- 审计器抽象 `BehaviorRecorder`：PG 实现（无数据源环境自动禁用）+ 测试内存实现

### 需求 2：SQL 查询能力 —— **已取消**（2026-10-09 用户改口："数据库执行先不要了，屏蔽掉"）
不做 SQL 端点/限流/语法树预留。若将来恢复，按本节原案重启。

### Sub-goals
1. 行为记录链（AuditProperties/AntPathMatcher 命中 + Tee 捕获 + t_gateway_behavior_log + 异步落库）——单测：命中记录、未命中不记、截断、流式分支捕获
2. README/spec 收尾——配置表、DDL 说明

### 交付记录（2026-10-09）

| Sub-goal | commit | 验证 |
|---|---|---|
| 1 行为记录 | d5834413 | 27/27 全绿（命中记录/未命中不记/截断/流式捕获/登录页） |
| 2 收尾 | 2e0b30b3 | 登录页 GET /login（需求追加：人现场填账密、token 复制进 AI 工具） |
| SQL 能力 | 取消未做 | 用户 10/09 改口屏蔽 |


### 扩展 Goal（2026-10-09）：账号复用 book-sale-agent 用户表

- 只读账号密码（`book_agent_db.bm_user`），其余（角色/权限/token）不耦合；token 管理我方独立（JWT 不变）
- `auth.userstore = config|db` 切换；db 命中条件对齐其 AuthService：ACTIVE + LOCAL + 未过锁定期
- bcrypt `$2a$10$` 兼容（BCryptPasswordEncoder 接受 $2a/$2b/$2y）

### 审查轮二（2026-10-09）修复记录

- Important×2 已修：path/query/username/method 落库前截断（防超长请求毒杀整批）；ensureTable 失败降级（不再阻断启动，PG 维护窗口网关照常开门）
- Minor 落地：toLowerCase 带 Locale.ROOT、流式 502 部分请求体也捕获、502 JSON 转义换行、usersDb 池 destroyMethod=close、Host 缺失不再发字面 "null"、登录页 X-Frame-Options DENY、README（BuildKit/大小写/34 测/ag-token）
- 边界注记：本网关失败登录**不联动** bm_user 失败计数/锁定（只读复用账号密码的必然结果）——暴力破解防护依赖后续限流（spec 边界外）

---

## 扩展 Goal（2026-10-10 /goal）：refresh 轮换 + 用户级接口范围 + 登录顶号

### 需求（用户三条原话，其余不做）

1. refresh token 参考标准：每次续期发**新的** refresh，旧的**立刻作废**
2. 权限范围：**为每个用户配置可操作的接口范围**
3. 重复登录把该用户**之前的历史 token 全部过期**

### 设计（拍板）

- 服务端状态表 `bookuu_log.t_gateway_user_policy`（网关自建，与行为记录同库同模式）：
  `username PK / token_version BIGINT / refresh_jti VARCHAR(64) / allowed_paths TEXT / updated_at`
- JWT 增加声明：`ver`（access+refresh 都带）、`jti`（仅 refresh）
- **登录**：`token_version+1` 并写入新 refresh 的 jti → 该用户所有旧 access/refresh（带旧 ver）立即失效（需求 3）
- **续期**：校验 refresh 的 ver==当前版本 且 jti==表中 jti → 发新 access + **新 refresh（新 jti）**并更新表；旧 refresh 即作废（需求 1）
- **重放检测**：refresh JWT 本身有效但 jti 对不上（已被轮换过的旧票）→ 视为泄漏重放，`token_version+1` 全链失效，401
- **access 校验**：JWT 有效且 ver==当前版本；版本不符 401（旧链被顶掉）
- **接口范围**（需求 2）：`allowed_paths` 存 Ant 模式（换行/逗号分隔），ProxyFilter 用 AntPathMatcher 匹配请求 path，命中任一放行；**空/无行 = 全放行**（向后兼容，未配置用户行为与现状一致）；不命中 403 `{"error":"forbidden","message":"该接口不在当前用户的授权范围内"}`
- 策略读取走 **60s 缓存**（可配 `auth.policy.cache-ttl-seconds`）；登录/续期不走缓存（强一致）
- 无 PG 数据源时用进程内实现（本地演练；重启失效）——与 BehaviorRecorder 同款双实现装配
- 不做：用户管理 CRUD（范围直接改表）、方法级（method）控制、标准 OAuth 端点形态（grant_type 等）、revoke 端点

### Sub-goals

1. policy 存储（接口 + PG/内存双实现 + 自动建表 + 缓存）与 JwtService ver/jti —— 单测：默认全放行、缓存
2. 登录顶号 + 轮换 + 重放检测（AuthController）—— 单测：二次登录旧 token 全失效、旧 refresh 作废、重放触发全链失效、并发竞态（rotate 失败 401）
3. ProxyFilter 版本校验 + 范围 403 —— 单测：越权 403、旧 ver 401、范围内放行
4. 配套：ag-token 保存轮换后的新 refresh、登录页文案、README/API 文档/k8s 说明

### 交付记录（2026-10-10）

| Sub-goal | commit | 验证 |
|---|---|---|
| 1~4 全部 | aa6e429f | 40/40 全绿（新增轮换/顶号/重放/竞态/越权/旧ver 6 用例）；API 文档升 v1.1.0 |
| 设计补充 | — | 拿 access 换 refresh 只 401 **不**触发全链失效（防恶意掐会话），实现与 spec 同步 |

### 审查轮（2026-10-10）修复记录

- **Critical 已修**：白名单点段穿越（`/api/v1/metadata/../ops/x` 网关匹配面≠nginx 归一化路由面，实测确认）——ProxyFilter 增加 `hasSuspiciousSegments`（空段/点段/`%2e` 一律 400 bad_request）+ 穿越回归测试
- Important 已修：rotate CAS 双比对（版本+当前 jti）——同一旧票并发续期只允许一个赢家；/auth/login、/auth/refresh 策略库异常统一 503 policy_unavailable（不再裸 500）；k8s 注释「无状态」改为有状态+扩容窗口警示+连接预算 4 池 9 连接；README 补多副本语义与发版 smoke 四连
- 偏差注记：**远古旧链重放**（ver 已落后）只 401 不触发全链失效——比 spec 字面更安全（旧泄漏不掐现会话），后人勿当 bug 修回
- 已知缺口：PG 策略链路（建表/UPSERT/CAS）无自动化单测（PG 特有语法，testcontainers 未引入），以 dev 发版 smoke 四连代替
- Minor 已修：ag-token 原子写回（mktemp+mv）+ 超时 30s + 「超时请重登勿重试」提示；403 测试补 message 断言；`*` 不跨段注记；refresh 节错误文案对齐


## 扩展 Goal（2026-10-21 /goal）：公网不开放面拒绝表 + 店铺范围鉴权

### 需求（用户口径）

1. 接口面排查后拍板三块「公网怎么都不该到」的面关掉：调度面全部操作 / data-service 万能代理口 / 内部批量任务生命周期
2. shopCode 级鉴权：每个账号负责的店铺不一样；「接口层面直接所有带 shopCode 的，全部做鉴权过滤」；**配置的权限默认在数据库中配置**

### 设计（拍板）

- **denied-paths（需求 1）**：`auth.gateway.denied-paths`（Ant，默认内置 35 条 = `GatewayProperties.DefaultDenyList`，配置覆盖为**整体替换**），在路径安全门之后、Bearer 鉴权之前命中 → 403 `{"error":"forbidden","message":"该接口未对外开放"}`（无 token 也 403，不留探测歧义）。内部访问走 nginx 8081 直连不受影响。`/api/v1/admin/**` 不整体拉黑（prompt-templates→content-gen、es-sync→agent-hub 走 `/api/` 兜底），按 nginx.conf 逐前缀枚举；tasks/dump/ops-report/simple-scheduler 裸路径与 `/**` 双写钉死两种形态。
- **店铺范围（需求 2）**：`t_gateway_user_policy` 加 `allowed_shops TEXT`（换行/逗号分隔店铺编码；**空/NULL = 不限店铺**；与 allowed_paths 同 60s 缓存；建表 DDL 含列 + `ALTER … ADD COLUMN IF NOT EXISTS` 兼容存量表）。
  - 请求面提取（`ShopExtractor`）：query 参数 + JSON body **任意层递归** + form-urlencoded；键归一（小写、去 `-_`）命中 `shopcode/shop/dpbh/shops/shopcodes`；值逗号拆分、重复键累计；**只收纯数字值**（编码全数字；店名等非编码字段不参与判定，避免误伤——代价：按店名选店的接口不在覆盖内，靠 allowed_paths 收口）。
  - 判定：受限用户提取到的店铺**全部** ∈ allowed_shops 才放行；一个都没有 = 无店铺维度接口，放行。403 message「请求涉及的店铺不在当前用户的授权范围内」。
  - **fail-closed**：非 GET/HEAD 且 body 无法核对（无 CL / 超 max-buffer）→ 403「请求体无法核对店铺范围」。可核对时读走 body 挂 request attribute，proxy 复用不二读。
  - 已知留白：URL 内部 id 寻址（`/metadata/shops/{id}`）与 taskId/batchId 间接寻址不在请求面覆盖内——后者生命周期端点已进 denied-paths，创建入口 body 店铺参数仍受本门校验。

### 交付记录（2026-10-21）

| 项 | 验证 |
|---|---|
| denied-paths 拒绝门 + 默认表 35 条 | 59/59 全绿（拒绝门 5 用例：无 token 403 / 有 token 403 / 不误伤相邻 / 裸路径 / 整体替换） |
| allowed_shops 列 + ShopExtractor + 店铺门 | 59/59 全绿（店铺门 10 用例：query 范围内外 / 多店含未授权 / 键归一 / 非数字忽略 / JSON 一层+嵌套 / form / 无店铺参数放行 / fail-closed / 非受限零影响） |

### 二轮补口（2026-10-21 下午，接口全景调研驱动）

全景调研（8 服务 479 端点，沉淀于 `tools/docs/api-inventory.md`）暴露三个店铺门绕过面 + 三块漏关的公网不开放面，同日定案补齐：

- **path 段店铺**：store-patrol 写操作主导寻址是 `/api/v1/ops/shops/{shopCode}/items/{id}/title`（33 端点），店铺不在 query/body，一轮门完全看不见。→ `auth.gateway.shop-path-templates`（Ant + `{shopCode}` 占位符，默认 5 模板；`pathMatcher.match` 前置守卫 + `extractUriTemplateVariables` 抽段值，数字口径与 ShopExtractor 同源；非数字段如 `/ops/shops/health` 自然滤掉不误伤）。
- **隐式默认店**：data-service/content-gen/store-patrol 26 个端点店铺参数可选、不传回落服务端配置默认店（TMALL 1000037 / PDD 1000238 / aimd 1000037）或跨店聚合（BI）——受限用户不传店即可绕过范围。→ `auth.gateway.shop-required-paths`（默认 26 条；受限用户命中且提取不到任何店铺 → 403「该接口要求显式指定店铺编码（shopCode），不允许使用服务端默认店铺」；非受限用户不受影响；名单外的无店接口照常放行）。
- **multipart fail-closed**：import/upload 类端点店铺在 multipart 表单字段（batch-title/import、bi/traffic/upload、analysis/upload 等 5 个），边界解析不可靠、漏看即洞。→ `ShopExtractor.fromBody` 对 multipart 返回 null，受限用户 403「请求体无法核对店铺范围」（不猜）。
- **denied 二轮 +13 条（35→48）**：`internal/**`（agent-hub 机器回调 7）、`admin/es-sync(/**)` + `es/**`（ES 重建触发 18，含 GET /test 实为写）、store-patrol 全局无店写面 8 模式 10 端点（price-limit-refresh / blacklist / limit-audit / break run-hourly+rules / global-config / auto-stock/run / new-product-migrate/run / analysis/cleanup——作用域全店或全局，无店铺参数可校验）。
- 核实**不是洞**的两个面：agent-hub MCP（`/sse`、`/mcp/message` 无 /api 前缀）与 hot-topic-classifier（`/api/hot-topic` 无 /api/v1）——nginx `location /` 返回 404，L2 即不可达，不加冗余拒绝条目。

二轮交付验证：67/67 全绿（新增 8 用例：path 段范围内透传 / path 段越界 403 / 非数字段不误伤 / 默认店口不传店 403×2 / 默认店口传店透传 / 非受限不传店照常 / multipart 403 / 二轮拒绝面 5 路径 + 不误伤 401）。

二轮已知留白（暂缓，见 api-inventory.md §4）：taskId 间接寻址的**读**口约 20 个（店铺在服务端任务表）、按店名传参（metadata/shops/by-name 等）、query 可选缺省=跨店列表读约 15 个（BI/aimd/manual 已进 shop-required，其余待补）。

### 三轮：编码/矩阵走私收敛（2026-10-21 发版前 code review 驱动）

根因：全部路径门在 `req.getRequestURI()`（**原始未解码**）上做 Ant 匹配，转发也发原始 URI；下游 nginx 透传、Tomcat 解码 %XX 并剥段内 `;` 矩阵参数后路由——网关匹配面 ≠ 上游路由面。三处表现：编码/矩阵 path 段走私店铺门（`/ops/shops/%31…/`、`/ops/shops/1000061;x/` 段值非纯数字被丢弃→放行，下游却路由到红线店）；query/form **键名**不做 URL 解码（`?%73hopCode=` 收集不到）；编码路径躲拒绝表字面模式（`/data/taobao/%70roxy`）。

修法（一处根因收敛）：

- **路由视野 routeView**（ProxyFilter 包级静态，与单测同源）：逐段**先剥 `;` 再解码 %XX**（字符级即可，匹配面只关心 ASCII 结构与数字段；%3B 解码后是字面量不剥——与 Tomcat「对原始 URI 扫 ;」同视野）；坏 %XX / 剥后空段 / 解码出点段（`..;x` 型穿越）/ 段首 `;` → 400 `请求路径含非法编码序列`；无 `%` 且无 `;` 原样返回（零开销）。所有路径门（deny / allowed_paths / shop-required / shop-path-templates / audit）一律改在 routeView 上匹配；**转发仍发原始 URI**——中文 by-name 等合法编码路径不受影响（上游自行解码，两侧视野一致）。
- **query/form 键名先 URL 解码再归一**（ShopExtractor.fromQuery）：`?%73hopCode=` 与 `?shopCode=` 同等收集。
- 实现期自查出的附带洞：矩阵包裹点段 `..;x` 原始层安全门（只认整段 `..`）拦不住，routeView 解码层点段判定一并关死。

三轮交付验证：76/76 全绿（新增 9 用例：routeView 解码/矩阵归一 + 拒绝面直测 / 编码键收集 / form 编码键 403 / 编码店铺段 403 / 矩阵店铺段 403 / 编码+矩阵 deny 面 403 / 坏编码 400 端到端 / 中文 by-name 原始 URI 转发 wire 断言）。编码/矩阵变体 MockMvc 会再编码，走 MockHttpServletRequest 直调 doFilter 与直测函数（与 %2e 变体同约束）。

#### 三轮 CR 加固（2026-10-21 发版前独立 reviewer，无 HIGH）

reviewer 结论：无 HIGH；1 MED + 3 LOW，全部随本轮落盘，84/84 全绿（新增 8 用例）。

- **MED-1 解码出的分隔符（fail-open 加固）**：`%2F`/`%5C` 解码出 `/`、`\` 后不得再当分隔符重切段——原实现放行会让「网关看到的段结构」与「解码后重切分的段结构」再次分裂。修法：routeView 段解码后见 `/` 或 `\` → null（400）。不解码出的 `;`（`%3B`）仍保持字面量，与 Tomcat「只对原始 URI 扫 ;」一致。上游 Tomcat 对 `%2F` 默认 400，网关同向；`\` 一并 fail-closed 防中间代理归一出岔。
- **LOW-1 裸 `#`**：转发用 `URI.create(upstream + 原始 URI [+ ?query])` 拼接，raw `#` 会被当 fragment 起点、丢弃其后内容——门在完整串上匹配、上游只收到截断串。修法：doFilter 最前对 path 与 query 中的 raw `#` → 400。正规客户端不会发，Tomcat 收到也 400，属解析面兜底。
- **LOW-2 尾斜杠误杀**：含编码/矩阵的尾斜杠路径（`/agents%41/`、`/agents;x/`）末段剥后为空，原实现一律 400；上游路由面视其为合法尾斜杠。修法：**只放行最后一个空段**，内部空段仍 400（Tomcat 折叠 `//`，网关不猜）。尾斜杠放行不构成拒绝面绕过：Spring 6.2.3 `PathPatternParser` 与 `AntPathMatcher` 双实证——精确模式不匹配尾斜杠；nginx 仅 `location /api/v1/admin/tasks` 有尾斜杠 rewrite，而该面已被 `/**` 条目覆盖；其余精确-only 拒绝条目的尾斜杠形态上游根本不路由。
- **LOW-3 测试缺口补齐**：`%2F`/`%5C` → 400；raw `#`（path/query）→ 400；尾斜杠编码路径放行 + 原始 URI wire 断言；`/admin/tasks;x/` 仍 403；allowed_paths 在路由视野命中/不命中（`%6d`/`%6f`）；矩阵段放行后转发保留原始 URI；店铺值编码口径（值也解码；`%2B`/前导零/Unicode 数字按 String 绑定语义、非绕过——全仓 shopCode 与 `@PathVariable` 均为 String，列 VARCHAR，无数值绑定，2026-10-21 核实）。
- 自查已排除的两个候选（**不可利用，不改码**）：①尾斜杠绕拒绝表——上游不路由，见上；②店铺值数值等价写法——无 Long/Integer 绑定、无 parseLong，`+1000061`/前导零/Unicode 数字到下游均不等价于 `1000061`，网关忽略或过拦都是安全方向。若未来引入数值型店铺绑定，需把 `ShopExtractor.addNumeric` 升级为 `Long.parseLong` 口径（含 `+`/前导零/Unicode 数字）并在 spec 记一笔。
