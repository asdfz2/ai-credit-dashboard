# 2026-12-24 最新用量缺失与 37.61 / 37.60 复核

复核日期：2026-12-24
复核对象：`trae-dashboard-enhancer.user.js` v1.17.0 → 修复版 v1.17.1
结论：两个问题都属实并已修复。① 旧逐条接口 `query_user_usage_group_by_session` 不再包含 2026-12-21 之后的新版用量（最新 2026-12-23 的 9.17 积分只在按项目聚合的新接口里），v1.17.0 只拉老接口所以缺最新记录、刷新无效；v1.17.1 增加新版 `primary` + `detail` 同步并按 ID 去重合并。② 面板 37.61 来自逐条先取整到「分」再累加的舍入误差，官方 37.60 是原始值合计后四舍五入；改用微积分整数精确累加后一致。

## 1. 问题 1：最新记录缺失

### 1.1 登录态接口对照（2026-12-24，真实账号）

| 接口/范围 | 请求 | HTTP | 结果 |
| --- | --- | --- | --- |
| 旧逐条 `query_user_usage_group_by_session` `2026-12-18 ~ 2026-12-24` | `page_size:20/50, page_num:1, usage_type:[7]` | 200 | `total=4`，合计 **37.6028**，时间 2026-12-21 22:20:29 ~ 22:59:34（**不含 12-23**） |
| 旧逐条 `2026-12-22 ~ 2026-12-24` / `2026-12-23` | 同上 | 200 | `total=0` |
| 旧逐条 `2024-01-01 ~ 2026-12-24` | `page_size:50, page_num:1` | 200 | `total=692`，最后一条停在 2026-12-21 22:59:34（本地 v1.17.0 存量也是 692） |
| 新版聚合 `query_user_usage_primary` `2026-12-18 ~ 2026-12-24` | `page_size:20, page_num:1, sort_order:"desc"` | 200 | `total=2`：12-23「参加TRAE-LAND活动一与活动二」**9.1728**（`last_occurred_at` 23:53:18）、12-21 项目 **37.6028** |
| 新版 `query_user_usage_detail` 12-23 项目 | `source_product:1, primary_aggregation_type:3, primary_aggregation_id:6b2bdbce00d559f294e6a135, start_date/end_date, page_size:20, page_num:1` | 200 | 3 条会话：1.8384 + 2.4416 + 4.8928 = **9.1728**，`secondary_aggregation_id` 为 `6b2bee2c...` / `6b2be8dd...` / `6b2bdbce...` |
| 新版 `query_user_usage_detail` 12-21 项目 | 同上 | 200 | 4 条会话，`secondary_aggregation_id` 为 `6b293ec5...` / `6b293c34...` / `6b2936fb...` / `6b293599...`，与旧逐条接口 4 条 `session_id` **完全一致**，金额一致 |
| 新版 `query_user_usage_window` `2026-12-18 ~ 2026-12-24` | `{start_date,end_date}` | 200 | `total_usage_amount=46.7756`（官方页面顶部「已消耗 46.78」） |
| 新版 `query_user_usage_window` `2026-12-11 ~ 2026-12-17` | 同上 | 200 | 1.86（2026-12-11 记录，旧逐条也返回同一 `session_id=6b1c08d7...6621`） |
| 新版接口窗口限制 | `31d` | 200 | 允许（2026-11-24 ~ 12-24 返回 48.6356） |
| 新版接口窗口限制 | `60d / 90d / 92d` | 400 / code=4001 | `the param is invalid` |
| 新版接口数据起点 | 2026-08 / 2026-09 / 2026-10 / 2026-11 / 2026-12-01~10 | 200 | 均为 0；数据从 **2026-12-11** 开始，早于 12-11 的逐条明细只在旧接口 |
| 分页 | `primary` 用 `cursor=next_cursor`（`page_num:2` 返回 4001）；`detail` 在 `page_size:20` 时 `page_num:1`，多页用 `next_cursor` 继续（`page_size:2` + `cursor` 验证返回后续两条） | 200 | 成功 |

### 1.2 根因

- v1.17.0 的 `scheduleAutoSync()` 与 `runHistoryBackfill()` 只调用旧逐条接口；该接口在 2026-12-21 22:59 之后没有新记录，2026-12-23 的最新 9.1728 只在按项目聚合的新接口及明细接口里。
- 面板只有在状态行显示「历史逐条明细已补齐」；之后增量采集返回 0 条不会报错，所以用户看到「所下载本地 692 条 + 最近 7 天 37.61」，而官方页面是 46.78（37.60 + 9.17），多次刷新也无法补上 9.17。

### 1.3 修复（v1.17.1）

- 适配表 Trae 新增 `primarySync = { version:1, metaKey:'traePrimarySync', apiBase:'https://api.trae.cn/trae/api/v1/pay/', floorDay:'2026-12-11', maxRangeDays:31, pageSize:20, maxPages:50 }`。
- `runTraePrimarySync()`：每次用量页可见时触发（`scheduleAutoSync()` 末尾；「刷新数据」按钮同样调用）。起点取 `max(floorDay, 上次 through 前 1 天)`，终点今天，按 `splitRangeDays(..., 31)` 分段（2026-12-11 ~ 12-24 为 1 段）。
- 对每段：`traeFetchPrimaryProjects()` 用 `query_user_usage_primary` 的 `cursor` 翻页枚举项目；对每个项目 `traeFetchPrimaryDetails()` 用 `query_user_usage_detail` 的 `next_cursor` 翻页取会话明细；`traeDetailToRecord()` 映射为与旧接口同形的记录：
  - `session_id = secondary_aggregation_id`（与旧 `session_id` 相同，因此按 ID 去重）；
  - `credits_float = usage_amount`；`usage_time = Math.round(first_occurred_at / 1000)`；
  - `usage_group_details` 由 `pricing_details[].user_selected_model_display_name` / `usage_amount` 汇总，无模型名的定价项并入首个具名模型，总额差额补到首组；
  - **不保存** `secondary_display_name`、`pricing_details` 等用户输入/标题原文。
- `mergeTraePrimaryRecords()`：对已有同 `session_id` 的记录，若金额与所在自然日都相同则跳过（保留旧接口更完整字段，避免把旧记录回写成简版或误报「刷新 N 条」）；金额/日期变化或新 ID 才调用 `mergePayload(..., { records, skipPagination:true })`（`mergePayload` 新增 `opts.records` 直接合并）。
- 每段成功后写 `meta.traePrimarySync = {version, through, at}`；任一段/项目/明细分页失败即停、不写该段 through、状态行提示「新版用量明细同步失败（HTTP xxx / 接口返回 code=xxxx），下次打开或点「刷新数据」会重试」，下次从上次完成的 through 继续。
- `rangeStatusLines()` 显示 `_primaryHint`（正在同步 / 已同步新增 N 条 / 失败原因），渲染指纹包含 `_primaryHint`。
- 重置清空 `usage_sessions` 时同时删除 `traeHistoryBackfill` 与 `traePrimarySync` 标记，重载后先老接口补齐历史、再新版同步补齐 2026-12-11 起的新版明细。

## 2. 问题 2：37.61 vs 37.60

- 旧 `computeStats()` 逐条 `Math.round(s.credit * 100)` 到「分」再累加：4 条 `11.3284 + 2.0872 + 21.8472 + 2.34 = 37.6028` 被算成 `11.33 + 2.09 + 21.85 + 2.34 = 37.61`；官方按原始值求和显示 `37.60`（37.6028 保留两位小数）。
- 修复：新增 `CREDIT_SCALE = 1000000`，`computeStats()` 全部改用微积分整数累加（`units = Math.round(s.credit * 1e6)`），`allocateGroupUnits()` 同精度按最大余数法分配模型组；`renderTrendChart()` 使用 `d.units / CREDIT_SCALE`；`formatNumber()` 展示时四舍五入到两位。`37.6028 → 37.60`，`46.7756 → 46.78`。官方两行显示 `37.60 + 9.17 = 46.77` 与头部 `46.78` 的 0.01 差来自逐行舍入；面板头部与区间合计与官方头部一致。

## 3. 验收

### 3.1 真实账号（登录态）

| 场景 | 结果 |
| --- | --- |
| v1.17.0 存量（旧接口 692 条 + `traeHistoryBackfill done`，无 `traePrimarySync`）注入 v1.17.1 | 约 2 秒同步完成：取 8 条新版会话明细（12-11:1、12-21:4、12-23:3），按 ID 跳过已存在 5 条、新增 3 条（9.1728）；本地 **695 条 / 695 唯一 ID**，合计 **11200.6296**（显示 11200.63）；2026-12-18 ~ 12-24 共 7 条合计 **46.7756 → 46.78**；12-21 显示 **37.60**、12-23 显示 **9.17**；无 `user_input_preview` / `secondary_display_name` / `pricing_details` 字段；`meta.traePrimarySync.through = 2026-12-24`；状态行「新版用量明细已同步：新增 3 条、刷新 0 条…本地共 695 条」 |
| 随后二次打开（保留存储） | 旧接口仍只增量 1 次；新版同步从 12-23 ~ 12-24 只取最近项目/明细；记录仍 695、合计不变、无重复 |
| 清空存储冷启动 | 老接口历史补齐 692 条（约 7 秒）→ 新版同步新增 3 条 → 695 条 / 46.78 显示一致，全程约 9.6 秒 |

### 3.2 本地 mock 回归（Playwright）

12 项断言全部通过：

1. 4 条老记录合计 37.6028 显示 37.60（不是 37.61）；
2. 旧接口 4 条 + 新版重叠 4 条不重复（仍 4 条唯一）；
3. 新版同步写入 `traePrimarySync`，无私有字段；
4. 旧接口 4 条 + 新版 3 条新记录 = 7 条唯一；
5. 7 条合计 46.7756 显示 46.78；
6. 面板显示「新增 3 条、刷新 0 条」提示；
7. 响应 `secondary_display_name` / 标题未落盘；
8. 首次 primary/detail 请求为 `start_date=2026-12-11`、`page_size=20`；
9. 二次打开不重复累加（仍 7 条 / 46.7756）；
10. 新版明细 500 时保留旧历史 4 条、不写 `traePrimarySync`；
11. 失败提示包含 `HTTP 500`；
12. 恢复后重试补齐 7 条且无重复。

另：WorkBuddy 冒烟通过（2.25 显示正常）；`node --check trae-dashboard-enhancer.user.js` 通过。

## 4. 边界

- 新版接口数据起点 2026-12-11、单次窗口 ≤31 天；`primarySync` 每次按 `through - 1 天` 重叠增量，最多 50 页游标保护。若未来正式接口调整字段/路径，仍需重新复核。
- 新版明细的 `secondary_aggregation_id` 当前与旧接口 `session_id` 同源；若未来官方改成新 ID，需要在 `traeDetailToRecord()` 单独映射去重键（当前已用 `sameAmount + sameDay` 跳过旧记录，不会重复累加同金额旧记录）。
- 本地仍最多保留最近 5000 条记录；重置会清空本地并重新自动补齐（老历史 + 新版明细，以服务端保留为准）。
- 验证使用了离屏诊断 Chrome 临时 profile，登录态不写入仓库；验证结束后已停止该浏览器并删除临时 profile。
