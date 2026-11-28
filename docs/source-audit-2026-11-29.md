# 2026-11-29 来源巡检与后续证据复核

本轮维护复核三项遗留问题：混合依据罚款是否出现官方金额拆分、自动巡检中的 HTTP 403 是否有安全替代地址，以及 Massimo Dutti 直接决定是否能提供精确日期。来源可达性只用于维护提醒，不改变人工证据状态、法律依据或金额归属。

## 1. 来源巡检

2026-11-29（Asia/Shanghai；快照时间为 `2026-11-28T16:43:53.535Z`）联网快照来自 [`public/source-status.json`](../public/source-status.json)，历史记录来自 [`public/source-status-history.json`](../public/source-status-history.json)：

- 33 个去重后的官方来源 URL；
- 21 个返回 2xx；
- 12 个返回 HTTP 403，标记为 `needs_review`；
- 0 个确认失效或无法连接；
- 历史文件当前保留 5 个真实快照（上限为 12 个）。

本轮 12 个 403 包括 3 个 CNIL 页面（Orange 后续禁令、Orange 邮箱广告、COSMOSPACE/TELEMAQUE 公告）和 9 个 Légifrance 决定页。CALOGA 的 CNIL 官方公告本轮返回 200。Légifrance 决定页仍保留为原始决定入口；没有发现可安全替换且能代表同一决定的更稳定官方地址。403 仍不覆盖人工 `verificationStatus = verified`。

## 2. SOLOCAL 与 CALOGA 金额复核

- [SOLOCAL SAN-2025-001](https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000051630617) 的决定主文将 €900,000 表述为同时针对 CPCE Article L.34-5 与 GDPR Article 7 的一笔行政罚款，没有给出两套依据之间的金额分配。
- [CALOGA SAN-2025-002](https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000051660380) 的决定主文将 €80,000 表述为同时针对 CPCE Article L.34-5 与 GDPR Articles 5(1)(e)、6 的一笔行政罚款，同样没有给出金额分配。

因此两案继续保持 `fineEur = null`、`amountAllocation = unresolved`、`trackerTreatment = needs_review`，不把整笔罚款计入 ePrivacy 总额。后续只有官方决定、复议或法院文书明确分配金额时才重新计算。

## 3. Massimo Dutti 日期复核

[AEPD PS/00051/2023](https://www.aepd.es/documento/ps-00051-2023.pdf) 的 24 页 PDF 再次确认主体 `GRUPO MASSIMO DUTTI, S.A.`、程序号 `EXP202210347 (PS/00051/2023)`、LSSI Article 22(2) 和 €5,000 罚款。公开 PDF 正文、PDF 元数据和 AEPD 公开检索页没有提供可确认的签署/作出日期；文件的 HTTP `Last-Modified` 仅是服务端文件元信息，不能推断为法律决定日期。

因此案件继续使用 `2023-12-31` 作为年份归档占位，金额和证据级别不变。后续发现 AEPD 可核验精确日期时，再单独更新 `decisionDate`、`latestDate` 和对应事件。

## 4. 当前影响

- 案件数据仍为 21 个案件、35 条案件—来源记录、33 个去重来源；
- ePrivacy 纳入案件仍为 18 条，纳入金额仍为 €1,684,355,500；
- 复核队列仍为 SOLOCAL 与 CALOGA 两条；
- 没有新增满足“官方明确 SDK 事实 + ePrivacy 法律依据”的处罚。

