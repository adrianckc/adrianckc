# Adrian Choy · SOC Systems Analyst｜SOC 系統分析員

**IBM QRadar Administration · Detection Engineering · Incident Response**<br>
**QRadar 生產環境管理 · 偵測工程 · 事故應變**

I lead four Analyst Programmers in SIEM troubleshooting and incident response. I wrote most of our SOC’s QRadar detection rules and worked with our vendor on two upgrades that resolved a processing bottleneck.

我帶領四位分析程式員排查 SIEM 故障及處理事故，編寫了 SOC 大部分 QRadar 偵測規則，並與供應商合作，透過兩次升級解決事件處理容量不足的問題。

QRadar is the only SIEM I administer in production. I use Elastic as an end user. Microsoft Sentinel and Splunk appear here only in offline simulations.<br>
我在正式環境只管理過 QRadar，使用 Elastic 的經驗限於用戶操作。Microsoft Sentinel 和 Splunk 只用於作品集的離線模擬。

[**English portfolio →**](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [**繁體中文作品集 →**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

[Watch the 55-second ClosureLens v2.2.0 demo · 觀看 55 秒示範](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_LinkedIn_55s.mp4)

## Four independent projects · 四個個人作品

**Offline SIEM exercises · SIEM 離線練習**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
The four SIEM views use synthetic records only. 四平台以合成資料模擬，沒有連接正式 SIEM。

- **[ClosureLens](https://github.com/adrianckc/ClosureLens-Public)** · Is the evidence enough to close an alert? Check what changes when a late record arrives.<br>新紀錄到達後，原先的結案判斷是否仍有證據支持？
- **[Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph)** · Find the rules to retest after a shared condition changes.<br>修改共用條件後，找出需要重測的偵測規則。
- **[SentinelTrace](https://github.com/adrianckc/SentinelTrace) · Windows DFIR** · Trace file writes and network connections to the processes behind them.<br>從檔案寫入和網絡連線追查相關 Windows 程序。
- **[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) · AI Security Validation** · Compare AI-generated parsers with a manual baseline on unseen logs.<br>用未見過的日誌測試 AI 產生的解析器，與手寫基準比較。

[![SOC Investigation Portfolio · SOC 調查作品集 · @adrianckc](soc-investigation.png)](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme)

**Engineering evidence · 驗收證據:** [Version-pinned validation, CI and benchmarks](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/VALIDATION.md)

<details>
<summary>SOC experience and other independent projects · 實戰經驗及其他個人作品</summary>

## SOC experience · SOC 實戰經驗

I worked with our vendor on two QRadar architecture upgrades to resolve an event processing bottleneck. I analysed event rates, coordinated acceptance tests and monitored throughput after rollout.<br>
我與供應商合作，透過兩次 QRadar 架構升級解決事件處理容量不足的問題。我負責分析事件量、統籌驗收測試及監察升級後的處理量。

For three consecutive years, I took part in Hong Kong-wide cyber defence exercises, leading SOC colleagues in threat hunting and real-time rule tuning.<br>
我連續三年參與全港攻防演練，帶領 SOC 同事進行威脅狩獵及即時調校偵測規則。\n\n## Independent projects｜個人作品

- **DFIR · 數碼鑑證及事故應變** — [SentinelTrace](https://github.com/adrianckc/SentinelTrace) links Windows file writes and connections to processes. [Linux DFIR Lab](https://github.com/adrianckc/DFIR-Lab-Rust) verifies exported Linux case records offline.<br>用 SentinelTrace 追查寫入檔案或建立連線的 Windows 程序，用 Linux DFIR Lab 離線核對個案紀錄。
- **AI Security Validation · AI 安全驗證** — [AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) checks AI-generated parsers for misread fields. [SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public) lets analysts challenge scripted AI advice against conflicting logs.<br>用新日誌檢查 AI 產生的解析器有否讀錯欄位，亦可在 SignalGuard AI 用互相矛盾的紀錄覆核預設建議。

</details>

<details>
<summary>Windows and Linux DFIR, SIEM labs and downloads · 數碼鑑證、SIEM 實驗及下載</summary>

## Windows DFIR & SIEM engineering · Windows 鑑證與偵測工程

- **[SentinelTrace](https://github.com/adrianckc/SentinelTrace)** · Trace a Windows alert back to the process that wrote a file and the child process that connected to the network.<br>由 Windows 警報追查哪個程序寫入檔案、哪個子程序連上網絡。
- **[SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor)** · Check whether a registered source is still sending logs before investigating a missed alert.<br>排查漏報前，先查已登記的來源有否持續送出日誌。
- **[Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph)** · Find which detection rules to retest when a shared condition changes.<br>修改共用條件後，列出需要重新測試的偵測規則。
- **[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab)** · Test AI-generated parsers on unseen logs for wrong field values and false matches.<br>用未參與設計的日誌樣本，檢查 AI 草擬的解析器有否讀錯欄位或錯配紀錄。

[Try SentinelTrace v1.1.0 on Windows x64](https://github.com/adrianckc/SentinelTrace/releases/tag/v1.1.0) · Open **ST-007** and follow its six evidence links. The three SIEM labs are separate release candidates. [See the synthetic reports](https://github.com/adrianckc/SOC-Investigation-Portfolio#investigation-labs).<br>
[下載 Windows 版](https://github.com/adrianckc/SentinelTrace/releases/tag/v1.1.0)，在「告警中心」選取 **ST-007**，逐項核對六項證據。三個 SIEM 工具均為獨立候選版，可直接[查看合成案例報告](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md#investigation-labs)。

## Eight SOC tools, one dashboard · 八個 SOC 工具共用一個儀表板

[Watch the 55-second ClosureLens v2.2.0 demo · 觀看 55 秒示範](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_LinkedIn_55s.mp4)

[Full walkthrough · 完整示範 (3:50)](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_Full_Demo.mp4) · [Captions and checksums · 字幕及校驗碼](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.2.0-cinetic) · [v2.1.0 archive · 舊版](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.1.0)

**Technical article · 技術文章:** [When AI Says an Alert Is Safe: Why SOC Closure Still Needs Evidence](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/WHEN_AI_SAYS_AN_ALERT_IS_SAFE.md) (English)

**Engineering evidence · 驗收證據:** [Version-pinned validation, CI and benchmarks](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/VALIDATION.md)

## Start here · 精選項目

| Project · 項目 | Start here · 如何開始 | Public scope and verification · 公開範圍與驗證 |
| --- | --- | --- |
| [SOC Investigation Portfolio](https://github.com/adrianckc/SOC-Investigation-Portfolio) | [中文案例](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/CASE_STUDY.zh-HK.md) · [English](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/CASE_STUDY.md) | Eight tools under PolyForm Noncommercial; simulated evidence, no live SIEM |
| [SignalGuard AI v1.10](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.10-demo) | [Offline HTML demo](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html) | Scripted suggestions, public demo terms; README documents 120 browser test combinations, not AI accuracy |
| [Signal Desk](https://github.com/adrianckc/SignalDesk-Public) | [Offline demo ZIP](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip) | No software license granted for public demo; six public historical recount tests; 251 tests and 23 sources refer to private v1.4.6 as reported |
| [ClosureLens dashboard v2.2.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) | [Source ZIP](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) | PolyForm Noncommercial · Human review / 人手覆核 |
| [ClosureLens Review Engine v2.2.0](https://github.com/adrianckc/ClosureLens-Review-Engine/releases/tag/v2.2.0) | [Local MCP + Skill](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/MCP.md) · [Python CLI/library](https://github.com/adrianckc/ClosureLens-Review-Engine#quick-start) | Apache-2.0 standalone source; [Windows/Linux, MCP and supply-chain checks](https://github.com/adrianckc/ClosureLens-Review-Engine/actions/runs/52415064509); [actual Codex invocation](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/CODEX_SMOKE.md); separate from dashboard |
| [SOC MCP Hub v1.0.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) | [Local MCP + Skill](https://github.com/adrianckc/ClosureLens-Public/blob/soc-mcp-v1.0.0/soc_mcp/README.md) | Four pinned standalone analyzers, eight read-only tools; [Windows/Linux CI](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52422402856), 17 full synthetic case comparisons and actual GPT-6.3 Astra calls; lab only |
| [SOC Event Gateway v1.0.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.0) | [Local signed webhook setup](https://github.com/adrianckc/ClosureLens-Public/blob/soc-events-v1.0.0/soc_events/README.md) | Five pinned analyzers; 34 full synthetic HTTP cases, [Windows/Linux CI](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52435269839), HMAC, replay protection, durable deduplication, queues and native DFIR receipts; local lab only |
| [DFIR Lab Rust v0.3.1](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/v0.3.1) · [MCP + Skill](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/mcp-v1.0.0) | [Build from source](https://github.com/adrianckc/DFIR-Lab-Rust#build-and-try-the-offline-demo) | Apache-2.0 offline source-only lab; [Windows/Linux checks](https://github.com/adrianckc/DFIR-Lab-Rust/actions/runs/52346728368); bounded synthetic journal, auth and audit exports |

All checks refer to the stated editions and test scenarios. They do not establish production effectiveness or a guarantee of security. No licensing changes are implied.
以上只反映所列版本及測試情境；公開示範、私人完整版及 Apache-2.0 獨立引擎的驗證與授權分開，不代表正式環境成效或安全保證。

**Engineering update · 工程更新 (2026-12-29):** [MissedSignal v1.0.1](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.0.1) now integrates indexed Python (no Rust). Windows replay-only benchmarks measured 9.90× sparse and 3.54× dense speedups; small cases are nearly unchanged. [192 regression tests per OS, 3,131 frozen report comparisons, browser and Docker](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52411118276). Synthetic results are not end-to-end speed claims.<br>[MissedSignal v1.0.1](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.0.1) 採用 Python 索引，沒有加入 Rust。Windows 合成重播實測稀疏情境快 9.90 倍、密集快 3.54 倍，小型接近原速；[Windows/Linux 各 192 項測試、3,131 組完整報告對照，以及瀏覽器和 Docker 驗收](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52411118276)。並非整個應用程式速度保證。

</details>

<details>
<summary>SignalGuard AI and Signal Desk · AI 建議與漏洞覆核示範</summary>

## [SignalGuard AI v1.10](https://github.com/adrianckc/SignalGuard-AI-Public) · SOC evidence review / SOC 證據覆核

**Can you trust a suggestion to close an alert?** I built a bilingual exercise where a gateway reports a block and a late proxy record shows an allow. Check the scripted AI suggestion, cite the evidence and save a handover for the next analyst.<br>
**AI 建議結案，證據足夠嗎？** 閘道顯示已攔截，遲來的代理紀錄卻顯示放行。我設計了中英文練習，讓分析員核對預設的 AI 建議、引用證據，再匯出交接摘要。

[**Download the offline demo · 下載離線示範**](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html) · [English](https://github.com/adrianckc/SignalGuard-AI-Public) · [繁體中文](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/README.zh-HK.md) · [Terms · 使用條款](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/NOTICE.md)

Two synthetic cases across four simulated SIEM views. No live AI runs in the demo. The full version with optional local AI stays private.<br>
兩個合成案例提供四平台離線模擬。示範不會執行模型。支援選用本機 AI 的完整版維持私人。

<details>
<summary>View the evidence timeline · 查看證據時間線</summary>

![SignalGuard AI v1.10 · Four simulated SIEMs and a late proxy record · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/main/preview.png)

![SignalGuard AI v1.10 · 四平台離線模擬及人工證據覆核 · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/main/preview-zh-HK.png)

</details>

## [Signal Desk](https://github.com/adrianckc/SignalDesk-Public) · Vulnerability triage / 漏洞與修補評估

**Does this advisory affect us?** I built Signal Desk as a separate tool to compare public advisories with authorised software inventories, flag missing version evidence and draft bilingual updates for managers.<br>
**這份公告涉及我們的系統嗎？** 我另外開發了 Signal Desk，在本機比對公開公告與獲授權的軟件清單，指出還欠哪些版本證據，並草擬給管理層的中英文回覆。

**Private v1.4.6 · 私人完整版**　On 27 Dec 2026, a clean local run synced all **23 sources**, including seven news feeds, and indexed **137,401 distinct CVEs**. The build passed **251 automated tests**.<br>
2026 年 12 月 27 日，本機從空白資料庫開始測試，成功同步 **23 個來源**，包括七個 RSS 新聞來源，收錄 **137,401 個不重複 CVE**。私人版通過 **251 項自動測試**。

I added checks for missing or repeated records during NVD imports. Two reads of the same 90-day window using different page sizes returned the same **112,342 CVE IDs**.<br>
我為 NVD 匯入流程加入漏項及重複紀錄檢查。以不同分頁大小讀取同一個 90 日時段，兩次均取得相同的 **112,342 個 CVE 編號**。

<a href="https://github.com/adrianckc/SignalDesk-Public#readme">
<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SignalDesk-Public/main/docs/v1.4.6-validation-mobile.png">
  <img src="https://raw.githubusercontent.com/adrianckc/SignalDesk-Public/main/docs/v1.4.6-validation.png" width="640" alt="Signal Desk v1.4.6 private validation · 私人版測試結果 · © Adrian Choy">
</picture>
</a>

**Public offline demo · 公開離線示範**　Try three fictional cases and see how the decision changes when the exact build is missing. The full application stays private.<br>
以三個虛構案例比較版本資料如何影響修補決定。公開下載只含離線示範及歷史統計重算資料，完整版維持私人。

[English guide](https://github.com/adrianckc/SignalDesk-Public#readme) · [繁體中文說明](https://github.com/adrianckc/SignalDesk-Public/blob/main/README.zh-HK.md) · [Demo ZIP / 下載示範](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip) · [Use and licensing / 使用及授權](https://github.com/adrianckc/SignalDesk-Public/blob/main/NOTICE.md)

<details>
<summary>Preview the offline demo · 預覽中英文離線示範</summary>

**The advisory names 2.4.1. The inventory only says 2.4.** The analyst asks for the exact build before deciding whether the device needs a patch.

![Signal Desk offline demo with fictional software data · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalDesk-Public/main/docs/demo-en.png)

**公告列明受影響版本是 2.4.1，清單卻只寫了 2.4。** 分析員會先索取完整版本號，再判斷裝置是否需要修補。

![Signal Desk 中文離線示範，使用虛構軟件資料 · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalDesk-Public/main/docs/demo-zh-HK.png)

</details>

</details>

<details>
<summary>ClosureLens, investigation graph and all eight tools · 結案覆核、關聯圖及八個工具</summary>

## ClosureLens v2.2.0 Stable · 正式版

**Can we close the case?** ClosureLens traces each claim to its evidence and flags conclusions that change when records arrive late. A human reviewer decides whether to close the case.<br>
**這宗個案可以結案嗎？** ClosureLens 讓覆核員逐項核對結論和證據，指出哪些判斷會因補交紀錄而改變。最終由覆核員決定是否結案。

[**Download source ZIP · 下載原始碼**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) · [SHA-256](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/SHA256SUMS.txt) · [Release notes · 中英文版本說明](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0)

[Version-specific release checks · 各版本驗證紀錄](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/VALIDATION.md)


### Interactive Investigation Graph · 互動調查關聯圖

<a href="https://github.com/adrianckc/adrianckc/blob/main/closurelens-v2-graph.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/adrianckc/main/closurelens-v2-graph-mobile.png">
    <img src="closurelens-v2-graph.png" alt="ClosureLens graph preview (v2.0) · Four simulated SIEM sources converge on three events. 四平台離線模擬，兩份登入紀錄指向同一事件。">
  </picture>
</a>

Select **Sign-in** in the local dashboard to see how QRadar and Elastic recorded the same event. A forwarded email arrived **14 minutes earlier**. I would keep the case open and check earlier sessions.

在本機的 **互動調查關聯圖** 選取「成功登入」，就能看到 QRadar 和 Elastic 的兩份紀錄指向同一次登入。轉寄郵件早了 **14 分鐘** 送達，我會暫緩結案，翻查更早的工作階段紀錄。

[Explore the eight-tool graph](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md) · [查看八個工具的關聯圖](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) · [90-second demo / 90 秒示範](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/INVESTIGATION_GRAPH.md)

**Local AI optional · 本機 AI 可選用**　[Run locally](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.md) · [本機啟動說明](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.zh-HK.md)

## What each tool does · 八個工具各自做甚麼？

| Tool · 工具 | How it helps · 解決甚麼問題？ | Code · 原始碼 |
| --- | --- | --- |
| [**MissedSignal**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.md)<br>[漏報排查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.zh-HK.md) | Helps analysts find out why the SIEM did not trigger an alert.<br>協助分析員查明 SIEM 為何沒有發出警報。 | [GitHub](https://github.com/adrianckc/MissedSignal-Public) · [v1.1.0](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [v1.0.2 archive](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.0.2) · [CI](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52427121040) · [MCP + Skill](https://github.com/adrianckc/MissedSignal-Public/releases/tag/mcp-v1.0.0) · [Security maintenance](https://github.com/adrianckc/MissedSignal-Public/blob/v1.0.2/docs/DEPENDENCY_SECURITY.md) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.0) |
| [**ClosureLens v2.2.0**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md)<br>[結案證據覆核](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) | Links findings to evidence so a reviewer can decide whether to close the case.<br>把調查結論連到相關證據，讓覆核員判斷能否結案。 | [GitHub](https://github.com/adrianckc/ClosureLens-Public) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.0) |
| [**ExposureLedger**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.md)<br>[外寄電郵追查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.zh-HK.md) | Traces emails to confirm which ones reached an external address.<br>追查哪些電郵已送達外部地址。 | [GitHub](https://github.com/adrianckc/ExposureLedger-Public) · [v1.0.1](https://github.com/adrianckc/ExposureLedger-Public/releases/tag/v1.0.1) · [CI](https://github.com/adrianckc/ExposureLedger-Public/actions/runs/52407761511) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.0) |
| [**BlockImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.md)<br>[封鎖影響評估](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.zh-HK.md) | Shows which systems could be affected by blocking a domain or IP address.<br>列出封鎖網域或 IP 地址後可能受影響的系統。 | [GitHub](https://github.com/adrianckc/BlockImpact-Public) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) |
| [**SightImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.md)<br>[日誌保留試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.zh-HK.md) | Shows which alerts could be missed if logs are deleted sooner.<br>指出提早刪除日誌可能令哪些警報無法觸發。 | [GitHub](https://github.com/adrianckc/SightImpact-Public) · [v1.1.0](https://github.com/adrianckc/SightImpact-Public/releases/tag/v1.1.0) · [CI](https://github.com/adrianckc/SightImpact-Public/actions/runs/52346863506) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) |
| [**QueueTwin**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.md)<br>[人手與積壓試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.zh-HK.md) | Estimates how team size affects the number of alerts waiting for review.<br>估算不同人手安排下，會有多少警報仍待處理。 | [GitHub](https://github.com/adrianckc/QueueTwin-Public) · [v1.1.0](https://github.com/adrianckc/QueueTwin-Public/releases/tag/v1.1.0) · [CI](https://github.com/adrianckc/QueueTwin-Public/actions/runs/52408237455) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) |
| [**SecondLook**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.md)<br>[結案判斷演練](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.zh-HK.md) | Tests whether pressure to close a case changes an analyst’s decision.<br>測試催促結案會否改變分析員的判斷。 | [GitHub](https://github.com/adrianckc/SecondLook-Public) · [v1.0.0](https://github.com/adrianckc/SecondLook-Public/releases/tag/v1.0.0) · [Skill](https://github.com/adrianckc/SecondLook-Public/blob/v1.0.0/.agents/skills/secondlook-decision-rehearsal/SKILL.md) · [CI](https://github.com/adrianckc/SecondLook-Public/actions/runs/52423614386) |
| [**ShiftTrace**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.md)<br>[交更工作追蹤](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.zh-HK.md) | Shows the next shift who owns each open task and when it is due.<br>列出每項未完成工作的負責人和限期，方便下一更跟進。 | [GitHub](https://github.com/adrianckc/ShiftTrace-Public) · [v1.0.0](https://github.com/adrianckc/ShiftTrace-Public/releases/tag/v1.0.0) · [Skill](https://github.com/adrianckc/ShiftTrace-Public/blob/v1.0.0/.agents/skills/shifttrace-handover/SKILL.md) · [CI](https://github.com/adrianckc/ShiftTrace-Public/actions/runs/52424412901) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.0) |

**Source and license for the eight SOC tools · 八個 SOC 工具的原始碼及授權**

Each of the eight SOC repositories listed above includes the core code, tests, Docker setup and bilingual guides. The original repositories and their histories remain private.

上表八個 SOC 工具的公開版本均提供核心原始碼、測試、Docker 部署及中英文技術文件。原有儲存庫及提交歷史維持私人。

My code in the eight public editions is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). When sharing, include the terms or their URL and the required notice. Contact me separately about commercial use.<br>八個公開版本的原創程式碼採用上述非商業授權。分享時請保留指定署名並附上條款或網址。商業用途請先與我另議。

</details>
