# 维护日志

## 2026-11-29

- 重新联网巡检 33 个官方来源：21 个返回 2xx、12 个 HTTP 403 待复核、0 个确认失效；来源历史现保留 5 个有界快照。12 个 403 为 3 个 CNIL 页面与 9 个 Légifrance 决定页；CALOGA 的 CNIL 官方公告本轮已返回 200。
- 修复总览来源新鲜度日期把 UTC 时间戳直接截成日期的问题；自动巡检时间现在按查看者本地时区显示，案件的日期型字段仍保持稳定的日期格式。
- 复核 [SOLOCAL SAN-2025-001](https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000051630617) 与 [CALOGA SAN-2025-002](https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000051660380)：两份决定都只给出混合依据总罚款，未给出 CPCE 与 GDPR 的金额分配，继续保持 `fineEur = null`、`amountAllocation = unresolved`、不计入 ePrivacy 总额。
- 重新读取 [AEPD PS/00051/2023](https://www.aepd.es/documento/ps-00051-2023.pdf)：金额、主体和 LSSI Article 22(2) 已确认，但公开 PDF 没有可核验的精确决定日期；文件的 HTTP `Last-Modified` 不作为法律日期，案件保留 2023 年年末日期占位。
- 通过 [AEPD PS/00051/2023 复议决定](https://www.aepd.es/documento/reposicion-ps-00051-2023.pdf)确认初次处罚决定日期为 2023-06-13；案件的 `decisionDate`、`latestDate` 和对应事件已移除年份末占位，金额和法律依据不变。
- 新增复议决定后，数据为 21 个案件、36 条案件—来源记录、34 个去重来源；来源巡检为 34 个 URL、20 个 2xx、14 个待复核、0 个 blocking。12 个 403 和 2 个 AEPD 503 只触发可达性维护，不覆盖人工证据状态。
- 来源监控新增边界：429/5xx 归为 `needs_review`，404/410/网络错误才归为 `unreachable`，避免临时服务错误被误报为官方来源移除。
- GitHub Actions 升级到官方当前 major：checkout/setup-node v7、configure-pages v6、upload-pages-artifact v5、deploy-pages v5、upload-artifact v7；任务触发器、权限和发布逻辑保持不变。
- 案件数据、金额总额和 App SDK 边界没有变化；没有发现新的“明确 SDK + ePrivacy 法律依据”处罚。

## 2026-11-21

- 通过联网巡检刷新 33 个官方来源：21 个返回 2xx、12 个 HTTP 403 待复核、0 个确认失效；来源历史保留 4 个有界快照。
- 核验并补挂 [AEPD PS/00051/2023 直接决定](https://www.aepd.es/documento/ps-00051-2023.pdf)：Massimo Dutti 因 LSSI Article 22(2) 被处以 €5,000，证据级别升级为 `primary_decision`，从复核队列移出并纳入 ePrivacy 总额。
- 本次数据结果为 21 个案件、35 条案件—来源记录、33 个去重来源、18 个纳入案件、€1,684,355,500 纳入总额、2 个复核案件；SOLOCAL €900,000 与 CALOGA €80,000 仍因混合依据未拆分而不计入。
- 复核 App SDK / 终端信息官方执法覆盖：现有 FNAC Darty（Article 82）与 Meta（Article 122）保持精确主题边界；没有新增可安全标记为 `app_sdk` 且基于 ePrivacy 的处罚。

## 2026-11-20

- 建立独立 ePrivacy 案件登记，保留 Cookie、电子营销、终端标识符和移动 App 主题。
- 按 Légifrance 决定拆分 COSMOSPACE / TELEMAQUE 的 ePrivacy 罚款份额；SOLOCAL / CALOGA 仍因金额未拆分留在复核队列。
- 新增意大利 Garante Privacy 对 Meta 的 €805m Article 122 终端相册访问处罚，补充移动 App / 设备信息覆盖。
- 新增 `amountAllocation`、来源官方域名校验、CSV 字段和来源巡检脚本。
- 将 4 个已失效的 CNIL PDF 地址切换为对应的 Légifrance 决定页；本轮 live source check 共 32 个来源，20 个可达、12 个被官方站点以 403 保护、0 个确认失效。
- 首次 GitHub Actions 运行暴露 Node 22 不支持 `--test tests` 目录导入，已改为显式 `tests/*.test.ts`，避免本地 Node 26 与 CI 行为分叉。
- 新增 Garante Foodinho / Glovo 的官方 GDPR-only SDK 参考记录；它显示在 App SDK 主题中，但明确排除在 ePrivacy 计数和金额之外。
- 上线后优化：将人工证据核验与自动 URL 可达性分离；当前快照为 32 个来源、20 个可达、12 个 403 待复核、0 个确认失效，并保留有界巡检历史。
- 完成 12 个 403 来源、13 条案件—来源关联的逐条审计：未发现可安全替换且能代表同一官方决定的稳定地址，因此保留原 URL 和人工 `verified` 状态；详见 [`docs/source-audit-2026-11-20.md`](source-audit-2026-11-20.md)。
- 完成 App SDK + ePrivacy 官方执法检索：目前仅有 CNIL SDK 合规指引和 Garante Foodinho / Glovo GDPR-only SDK 决定，没有新增可计入 ePrivacy 的 SDK 处罚；不作法律依据推断，不改变总额。
- 补充 CNIL / Légifrance `SAN-2026-012` SOLOCAL 整改禁令结案动作；保持 €900,000 混合 CPCE / GDPR 金额未拆分、不计入 ePrivacy 的处理。
- AEPD 官方年报确认 Massimo Dutti `PS/00051/2023` 为 €5,000、Article 22(2) LSSI Cookie 案件；因直接决定原文仍未稳定核验，继续留在复核队列。
- 补充跨视图筛选摘要、`⌘ / Ctrl K` 搜索快捷键、证据抽屉 Escape/焦点返回和中英文机构/国家筛选显示。
- CI 改用 `package-lock.json` 与 `npm ci`，来源巡检会更新 `public/source-status.json`、`public/source-status-history.json` 并保留 Actions artifact。
- 产品维护：增加独立 review queue、可分享 URL 筛选状态，并在来源登记中并排展示人工证据与自动可达性。

## 维护规则

每次案件更新都应记录：官方 URL、决定编号、法律依据、金额范围、证据级别、`DATA_AS_OF` 和是否进入复核队列。自动来源巡检发现不可达 URL 时，只触发维护动作，不改变法律依据或金额归属。
