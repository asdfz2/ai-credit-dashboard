# 2026-12-17 历史逐条明细复核与自动补齐

复核日期：2026-12-17
复核对象：`trae-dashboard-enhancer.user.js`，复核版本 v1.16.1 → 修复版 v1.17.0
结论：**Trae 2026-12-11 改版后页面不再调用逐条老接口，v1.16.1 不会自动补齐历史明细（干净存储只采到最近 30 天内的 1 条，已有存储则停在旧数据）；v1.17.0 通过主动增量采集 + 首次/重置后自动全量补齐解决。**

## 1. 根因与证据

### 1.1 页面改版

- 线上 dashboard 页面 chunk：`static/js/async/dashboard/page.622920360e.js`（`www.trae.cn/dashboard`，2026-12-17 拉取）。
- 主列表组件改为调用 `query_user_usage_primary` / `query_user_usage_window` / `query_user_usage_detail` / `query_user_usage_primary_types`（按项目聚合），**不再调用 `query_user_usage_group_by_session`**。
- 页面底部提供「明细已按项目聚合，点击查看 2026.12.11 之前的 TRAE 逐条明细」入口（`data-testid="credit-legacy-details-link"`）：进入 `credit-legacy-details` 视图后显示的仍是逐条会话明细，调用 `query_user_usage_group_by_session`，日期上限 `maxDate = 2026-12-10`，代码常量 `co = "2026-12-11"`（`Date.parse("2026-12-11T00:00:00+08:00")` 作为 legacy 边界）。
- 新接口 `query_user_usage_window`（以及 `primary`）对 `2026-07-01 ~ 2026-12-17` 这类超过近 3 个月的区间返回 HTTP 400 / `code=4001`（`the param is invalid`）；`2026-12-11 ~ 2026-12-17` 正常返回 `total_usage_amount=1.86`。页面新明细视图的日历也限制「最近 3 个月 / 30 天跨度」。
- 结论：全量历史逐条明细只能从 `query_user_usage_group_by_session` 取；新聚合接口不能替代。

### 1.2 旧接口仍可取全量历史（登录态实测）

在真实登录账号的 Trae 页面上下文（cookie 鉴权）直接调用：

`POST https://api.trae.cn/trae/api/v1/pay/query_user_usage_group_by_session`

| 范围 | 请求 | HTTP | `total` | 说明 |
| --- | --- | --- | --- | --- |
| `2026-12-11 ~ 2026-12-17` | `page_size:20, page_num:1, usage_type:[7]` | 200 | 1 | 1.86 积分，2026-12-11 22:29:49（改版之后仍有逐条记录） |
| `2026-12-01 ~ 2026-12-10` | 同上 | 200 | 0 | 该账号此段没有消耗 |
| `2026-09-12 ~ 2026-12-10` | 同上 | 200 | 16 | 355.27 |
| `2024-01-01 ~ 2026-12-17` | 同上 | 200 | 688 | 接受超长区间，不要求 30 天分段 |
| `2024-01-01 ~ 2026-12-17` | `page_size:50`，逐页 1..14 | 200 ×14 | 688 | 14 页取齐、`session_id` 688 个唯一、无重复 |
| `2026-09-01 ~ 2026-10-20` | `page_size:50` / `page_size:30` | 200 | 125 | 页长 50 / 30 均被接受（此前 100 被拒 400/9004） |

全量 688 条的统计：`credits_float` 合计 **11153.85**，时间范围 **2026-07-31 15:20:59 ~ 2026-12-11 22:29:49**；模型分布含 MiniMax-M3 109 条、GLM-5.3 56 条、Qwen3.7-Plus 72 条、DeepSeek-V4-Flash 257 条等。

### 1.3 v1.16.1 为什么漏

1. 页面改调 `query_user_usage_primary` 后，`watchApi` 里的旧接口拦截再也收不到逐条响应；页面也不再有 `query_user_usage_group_by_session` 请求。
2. 本地已有记录（`DataStore.count() > 0`）时，`waitForDataAndRender()` 的 `check()` 直接返回，Trae 并没有像 WorkBuddy 那样的 `bootstrapOnLoad` 首屏主动采集；面板停在旧数据。
3. 干净存储时回退链虽会触发一次主动采集，但 `defaultBody()` 只取最近 30 天（`end - 29d`），也不分页拉全历史。
4. 实测对照（同一账号、清空 GM 存储）：修复前 v1.16.1 首屏只采到 **1 条 / 1.86**；修复后自动补齐 **688 条 / 11153.85**，缺的正是 687 条历史逐条明细。

## 2. v1.17.0 修复

| 问题 | 处理 |
| --- | --- |
| 页面不再调老接口、已有本地数据时不主动采集 | Trae 适配表新增 `autoSyncOnShow: true` / `reloadLabel: '刷新数据'`；`scheduleAutoSync()` 在用量页可见时自动触发（含首次加载与 SPA 从其它 Tab 切到 `#usage`）；页面右上角按钮改为「刷新数据」，点击直接主动拉取 |
| 只取最近 30 天、没有历史 | `runHistoryBackfill()`：`meta.traeHistoryBackfill` 缺失时自动以 `2024-01-01 ~ 今天` 发起全范围请求，按 `total` 顺序翻页到取齐（`page_size=50`，最多 `CONFIG.maxSessions=5000` 条），完成标记 `{version, done, from, through, total, at}` 落 `meta`；之后每次打开只做增量。进度/完成/失败提示显示在状态行（内存态 `_historyHint`） |
| 增量范围固定 30 天 | `defaultBody()` 改为从本地最近一条记录往前重叠 1 天拉到现在（无记录时最近 30 天），长时间未打开也能覆盖缺口 |
| 历史补齐与页面 legacy 请求体互相干扰 | `ignoreCapturedBody: true`：Trae 主动采集不使用页面捕获到的请求体（legacy 页签选的是自定义日期段）；`preferredPageSize: 50` 只从第 1 页发起时使用 |
| 已有记录的存储升级后仍缺历史 | 历史补齐按 `session_id` 去重合并；修复版在「已有 1 条记录的存量存储」上自动合并到 688 条、无重复 |
| 重置后丢历史 | 重置清空 `usage_sessions` 时一并删除 `meta.traeHistoryBackfill`，重载后重新自动补齐；`resetLossNote()` 同步说明 |
| 每次重采都误报「更新」 | Trae `normalize()` 合并前删除 `user_input_preview`，避免原始对象带该字段、本地已清除导致 `sessionChanged` 恒为真 |
| 回退链点击自家面板按钮 | `triggerTimeRangeButtons()` 跳过 `#trae-enhancer-root` 内的元素 |

## 3. 验收

### 3.1 登录态实测（真实账号，2026-12-17）

| 场景 | 结果 |
| --- | --- |
| 干净存储 + 修复版（注入真实页面） | 约 10 秒分 14 页补齐 **688 条**，合计 **11153.85**，时间范围 2026-07-31 15:20:59 ~ 2026-12-11 22:29:49；688 个 `session_id` 全唯一；`user_input_preview` 零命中；面板显示补齐提示与总积分 1.1万、会话总数 688 |
| 干净存储 + v1.16.1（对照） | 只采到 **1 条 / 1.86**，无历史补齐 |
| 已有 1 条记录的存量存储 + 修复版 | 自动合并到 688 条、合计 11153.85、无重复；提示「本次新增 687 条、刷新 1 条」（种子记录带旧版未清理的 `user_input_preview`） |
| 二次打开（保留存储） | 只发 1 次 `page_size=50` 的增量请求（起点 = 最近记录前 1 天，`2026-12-10 22:29` 起），不再全量重拉；记录仍 688 条、合计不变；`meta.traeHistoryBackfill.done=true` |
| 修复版干净存储（跳过增量、直接历史补齐） | 状态行实时显示 `已获取 N / 688 条`，结束时「新增 688 条、刷新 0 条」 |

### 3.2 本地 mock 回归（Playwright + 本地假页面/假接口）

10 项断言全部通过：

1. Trae 首屏自动补齐 3 页共 120 条；
2. 请求体 `page_size=50`、`page_num=1..3`，全量区间请求起点为 `floorDay`；
3. 面板出现「历史逐条明细已补齐」提示；
4. 私有字段 `user_input_preview` 不落盘；
5. 再次打开只做增量（1 次单页请求，无全量多页重拉）；
6. 再次打开不丢数据；
7. 第 2 页返回 500 时不写完成标记（`done=false`，保留已取到的 50 条）；
8. 失败时状态行提示「历史逐条明细自动补拉未完成（HTTP 500），下次打开会重试」；
9. 恢复后重新加载能补齐 120 条且无重复；
10. WorkBuddy 首屏主动采集与面板挂载冒烟通过。

另：`node --check trae-dashboard-enhancer.user.js` 通过。

### 3.3 实测用到的请求/响应要点（供后续复核）

- `query_user_usage_group_by_session` 响应：`{ total, user_usage_group_by_sessions: [{ session_id, usage_time, credits_float, amount_float, model_name, usage_source, usage_group_details, ... }] }`；`usage_time` 为秒级数字。
- 请求体：`{ start_time, end_time, page_size, page_num, usage_type: [7] }`（credits 账号带 `usage_type:[7]`，legacy 计费账号不带）。
- `2026-12-17` 时该账号最近一条记录是 `2026-12-11 22:29:49`（1.86 积分），2026-12-11 之后暂无新记录；旧接口能返回这条改版后的记录。

## 4. 边界与后续

- 自动补齐的 `floorDay` 固定为 `2024-01-01`（覆盖 Trae CN 上线以来的账号；更早记录不在范围）。若未来出现更早账号，调整 `PLATFORM.trae.historyBackfill.floorDay` 即可。
- 本地仍保留最近 `CONFIG.maxSessions = 5000` 条，超过时按时间截断最旧记录；历史补齐达到 5000 条即停止并标记完成（状态与 `meta.total` 会显示截断）。
- 历史补齐依赖旧接口 `query_user_usage_group_by_session` 仍可用且返回全量；若未来官方下线或限制该接口，面板会保留本地存量并可继续按区间补拉，但无法自动补齐更早历史。
- 新聚合接口（`primary`/`window`/`detail`）仅用于确认页面行为，脚本不把它们混入 `usage_sessions`，避免同一笔消耗与逐条记录双计。
- 验证结束后已清理离屏诊断浏览器及其临时 profile（登录态不残留）。
