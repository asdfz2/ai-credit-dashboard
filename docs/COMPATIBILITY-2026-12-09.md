# 2026-12-09 三平台新版复核

复核日期：2026-12-09
复核对象：`trae-dashboard-enhancer.user.js` v1.15.2（线上已发布版本）
结论：**三个平台的核心锚点（识别、挂载点、接口、请求体、响应字段、DOM 结构）全部未变，不需要为新版做适配性改动**；但复核中确认了两处此前就存在、会被新版结构放大的边界风险，已在 v1.16.0 加固（同版另含性能与健壮性优化，见 CHANGELOG）。

## 1. 复核对象与证据

三平台在 v1.15.2 发布（2026-11-22）后均有新构建：

| 平台 | 复核入口 | 构建文件 | Last-Modified（UTC） |
| --- | --- | --- | --- |
| Trae | `www.trae.cn/dashboard` | `static/js/async/dashboard/page.b5fdaa80a5.js`（页面内联 chunk 映射 73190→`b5fdaa80a5`） | 主包 `main.38757fe2ee.js` 2026-12-09 03:55 |
| WorkBuddy | `www.workbuddy.cn/profile/{plans,credits}-usage` | `assets/index-BHMN1Fg9.js` | 2026-12-08 06:51（HTML 07:47/07:48） |
| QwenWork | `qwenwork.cn/app/settings/usage` | `assets/index-DBID_dp0.js` → `assets/usage-page-6mjYFC5Q.js` | HTML 2026-12-09 02:42 |

本机安装版本：TRAE CN `3.4.7`（与 2026-11-22 复核时相同）、WorkBuddy `5.12.1`（11-22 时为 5.11.3）。

方法：拉取线上 HTML 与 JS bundle（含懒加载 chunk），逐项核对脚本依赖的锚点；再用 Playwright 加载完整 userscript 配 mock 页面跑回归。未使用真实登录账号。

## 2. 逐平台核对

### Trae

- 挂载点 `[data-testid="user-entitlement-usage-management-content"]` 在 credits 与 legacy 两个分支都还在（各出现一次）；旧版 `[id$="-content-usage"]` 的回退选择器已不存在，但新版选择器是第一优先级，不受影响。
- 请求构造未变：`start_time`/`end_time` 秒级数字、`page_size` 默认 20、`page_num`、credits 计费才带 `usage_type:[7]`；`cn_credits_billing_status` 仍在 `/trae/api/v2/pay/` 下，`is_credits_billing` 字段未变。
- 响应字段 `user_usage_group_by_sessions` / `total` / `credits_float` / `model_name` / `usage_time` / `usage_group_details`（含 `model_display_name`）/ `user_input_preview` 全部还在。页面本身现在会自己按 `total` 翻完全部页（带完整性校验），脚本的拦截与自动翻页仍兼容，只是与页面请求部分重叠。
- **新增 `doubao_credits` 字段的定性结论**（回答 2026-11-22 文档 §5 的待确认项）：行级与 `usage_group_details` 组级都带 `doubao_credits`，但它是同一条记录上的展示字段——页面金额组件在扣费来源（breakdown）含 doubao 时才用它显示原豆包侧金额（`originalDoubaoAmount`），实际扣费金额始终是 `credits_float`。脚本按 `credits_float` 汇总与页面金额列同口径，不需要产品维度扩展，也不存在独立的豆包记录会漏计/重计。

### WorkBuddy

- `main` 的 `plans-usage` / `credits-usage` 类名都在；「积分概览 / 消耗明细」两个 tab 文本未变（两个入口各自一套实现，文案相同）。
- 接口仍是 `/billing/meter/get-user-request-usage`；v1（`pageNum`/`pageSize`）与 v2（`version:2` + `pageToken`/`nextPageToken`）两条路径都还在。v2 请求新增 `timezone:"Asia/Shanghai"`（硬编码常量），脚本拦截到页面请求时整份复用请求体，该字段原样保留；脚本首屏主动采集走的 v1 路径在页面代码里仍然存在，不受影响。
- 响应字段 `requestId` / `requestTime` / `credit` / `model` / `client` / `appType` / `inputTrunc` 都在（表格列定义与导出代码里逐一核对过）。
- **`agentPurpose` 已不在新版包内**：用量区域与配置包里都没有这个字段，`purpose` 只出现在下单流程。脚本里 `purpose` 只是归一化时写入一个字段，统计与渲染从未读取（全仓仅两处赋值、无任何消费点），字段消失对面板零影响，不做处理。
- 企业头链路未变：`sessionStorage.profile-enterpriseId` 仍由用户信息写入、axios 拦截器仍据此补 `X-Enterprise-Id`。
- **新确认的 31 天钳制**：日期范围的 UI 处理函数在起止相差超过 31 天时截断到「起始日 +31 天」并提示「日期范围不能超过 31 天」。这是页面选择器的行为；服务端是否对直接调接口的长区间同样拒绝，未经登录态实测（见 §5）。

### QwenWork

- `#usage-history-heading`、`role="tablist"` 且 `aria-label="积分历史类型"`、三个 tab（积分消耗/积分扣减/获得积分/过期积分，文案随视图切换）都未变；脚本的文案清单覆盖全部四种形态。
- 视图切换器仍是 `aria-label="积分历史视图"`，菜单项仍是 Radix 的 `MenuRadioItem`（渲染为 `role="menuitemradio"` + `aria-checked`），2026-11-22 加入的 `menuitemradio` 选择器继续命中；默认视图仍是 `transactions`（原始流水）。
- 行结构未变：时间（`hidden sm:block`）/ 来源（条件渲染）/ 详情（窄屏 `sm:hidden` 摘要行仍在）/ 金额（含正负号着色），按日期切段 + 段内找金额的解析继续适用。主列表分页 nav 的 `aria-label` 默认「积分历史分页」、按钮文案「上一页/下一页」未变。
- 展开会话内的「扣费明细」有独立分页（「上一页明细/下一页明细」），它在 DOM 里排在主分页之前——这正是本次要加固的边界（见 §3）。

## 3. 本次修正

| 问题 | 影响 | 处理 |
| --- | --- | --- |
| WorkBuddy 区间补拉可能整单被拒 | 页面选择器把跨度钳在 31 天内，脚本自定义长区间直接调接口时若服务端同样限死会返回失败，区间内数据静默停留在本地存量 | 平台适配表新增 `maxRangeDays: 31`，`requestUsageRange()` 按自然日分段 sequential 拉取（每段至多 31 个日历日），某段失败即停并在状态行说明；未声明上限的平台行为不变。服务端是否真的拒绝长区间未经登录态实测，分段在放行时也只是多几次请求 |
| QwenWork 分页容器可能误选扣费明细分页 | 会话处于展开态时，明细分页的 nav 在 DOM 里排在主分页之前，全页 `nav[aria-label*="分页"]` 首命中会落到它身上；其按钮文案为「下一页明细」，找不到精确匹配时翻页循环会误判已到最后一页并标记完整，后续页永远补不回来 | `findPaginationContainer()` 优先认「积分历史」section 内的主分页（先精确认「积分历史分页」，再认不带「明细」的分页 nav），全页通用选择器同步排除带「明细」的 nav；`findNextPageButton()` / `findPreviousPageButton()` 跳过文案含「明细」的候选按钮 |

## 4. 回归验证

Playwright + 本地 mock 页面，共 15 项断言（另加 `node --check`），全部通过：

1. WorkBuddy 首屏主动采集：30 天数据正常入库。
2. WorkBuddy 45 天自定义区间（mock 服务端对跨度 >31 天的请求返回 400）：脚本发出两段请求（`2026-09-01~10-01`、`2026-10-02~10-15`），45 天记录全量入库，面板区间总数 45.00、与区间内记录数一致，状态行写明新增 45 条。用修复前的 v1.15.2 跑同一 mock，45 天区间会整单失败、停留在本地存量——修正的必要性由此确认（服务端真实行为仍以 §5 为准）。
3. QwenWork：明细分页 nav 排在主分页之前时，新版脚本仍能翻到第 2 页（5 条 / 合计 12.00），且明细分页按钮零点击；同一 mock 跑 v1.15.2 只采到第 1 页（3 条 / 7.50），复现了误判「已到最后一页」的路径。
4. Trae 冒烟：秒级请求体、`usage_type:[7]`、`user_input_preview` 不落盘、面板挂载在 `data-testid` 容器，全部符合预期。

## 5. 仍需线上复核

- 真实登录态下的接口鉴权、限流与视觉对齐（本复核未使用账号数据），三平台同此。
- WorkBuddy 服务端是否真的拒绝跨度 >31 天的用量请求：本次分段是基于页面选择器钳制的保守加固，未实测服务端。若登录态确认服务端放行长区间，分段逻辑无害、可保留。
- QwenWork 真实页面在会话展开态时脚本翻页是否稳定：本次用 mock 复现了 DOM 顺序与按钮文案，但真实渲染的类名/层级以线上为准，仍建议展开一个会话后打开用量页人工确认一次采集完整。
- Trae 页面自带全量翻页后，脚本与页面的请求是否会叠加放大：合并按记录 ID 去重，总数不受影响；如后续页面改为服务端游标分页，再同步复核。

## 6. 2026-12-11 更正记（登录态实测）

第 1–5 节的方法是没有登录态的包内静态核对。2026-12-11 用真实登录账号在仪表盘上实测后，两处结论需要更正，且第 5 节第一个待确认项已结案：

1. **Dec 版仪表盘的消耗明细表格不再调用 `query_user_usage_group_by_session`**，改用 `query_user_usage_primary`（按项目聚合，`items[].usage_amount` / `models` / `last_occurred_at`）+ `query_user_usage_window` + `query_user_usage_primary_types`。老接口在包里还存在，但仪表盘主路径上页面不调它——脚本拦截不到新记录，只能靠主动拉取。老接口仍可用：只带 cookie、页面默认页长 20 时返回 200（根级 `{total, user_usage_group_by_sessions}`），与页面显示金额一致；脚本继续以逐条会话口径采集它，不混入 primary 的聚合记录（同一笔消耗会双计）。
2. **v1.16.0 把 Trae 页长抬到 100 是错的，已回退（v1.16.1）**：登录态实测服务端对 `page_size=100` 整单拒绝（HTTP 400 / 9004），20 正常。此前「钳制时自动校正」的说法只覆盖返回条数被钳小的情形，不覆盖整单拒绝；且当时双保险也不成立——页面已不调老接口，没有可拦截的响应兜底。教训：页长跟页面口径走，未经登录态实测确认服务端上限前不放大。
3. 免费方案分支没有 `data-testid` 挂载点，面板实际落在 Radix 生成的 `[id$="-content-usage"]` 容器内（兜底选择器命中，位置无碍），与第 2 节「testid 两分支都在」的静态结论不符，仅影响定位描述、不影响功能。
4. 登录态验收（干净存储、修复版）：首屏补拉新增当日 1 条会话、面板合计与页面显示一致；近 30 天区间补拉成功刷新已有记录，无 400。

后续构建复核继续沿用此节的方法：登录态下看页面实际调用了哪些接口，再判断脚本的拦截面是否还覆盖数据源。
