[![SOC Investigation Portfolio · SOC 調查作品集 · @adrianckc](soc-investigation.png)](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme)

[**English portfolio →**](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [**繁體中文作品集 →**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

I built eight Python tools that share one SOC dashboard, plus two standalone projects for AI review and vulnerability triage.<br>
我開發了八個共用同一個 SOC 儀表板的 Python 工具，另有兩個獨立項目，分別用於覆核 AI 建議和評估漏洞。

**Offline simulation · 離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
Synthetic data only, with no live SIEM connection. 四平台只用合成資料，沒有連接正式 SIEM。

## [SignalGuard AI v1.9](https://github.com/adrianckc/SignalGuard-AI-Public) · SOC evidence review / SOC 證據覆核

**Can you trust a suggestion to close an alert?** I built a bilingual exercise where a gateway reports a block and a late proxy record shows an allow. Check the scripted AI suggestion, cite the evidence and save a handover for the next analyst.<br>
**AI 建議結案，證據足夠嗎？** 閘道顯示已攔截，遲來的代理紀錄卻顯示放行。我設計了中英文練習，讓分析員核對預設的 AI 建議、引用證據，再匯出交接摘要。

[**Download the offline demo · 下載離線示範**](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.9-demo/demo.html) · [English](https://github.com/adrianckc/SignalGuard-AI-Public) · [繁體中文](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/README.zh-HK.md) · [Terms · 使用條款](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/NOTICE.md)

Two synthetic cases across four simulated SIEM views. No live AI runs in the demo. The full version with optional local AI stays private.<br>
兩個合成案例提供四平台離線模擬。示範不會執行模型。支援選用本機 AI 的完整版維持私人。

<details>
<summary>View the evidence timeline · 查看證據時間線</summary>

![SignalGuard AI v1.9 · Four simulated SIEMs and a late proxy record · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/main/preview.png)

![SignalGuard AI v1.9 · 四平台離線模擬及人工證據覆核 · © Adrian Choy](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/main/preview-zh-HK.png)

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

## ClosureLens v2.1.0 Stable · 正式版

**Can we close the case?** ClosureLens traces each claim to its evidence and flags conclusions that change when records arrive late. A human reviewer decides whether to close the case.<br>
**這宗個案可以結案嗎？** ClosureLens 讓覆核員逐項核對結論和證據，指出哪些判斷會因補交紀錄而改變。最終由覆核員決定是否結案。

[**Download source ZIP · 下載原始碼**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.1.0/ClosureLens-2.1.0-source.zip) · [SHA-256](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.1.0/SHA256SUMS.txt) · [Release notes · 中英文版本說明](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.1.0)

**Release checks · 2026-12-25** — All [146 ClosureLens tests](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705598828) passed on Windows and Linux. [CodeQL](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705191290) and Gitleaks reported no findings. Dependency scans reported no known vulnerabilities.<br>
**發佈驗證**　Windows 和 Linux 均通過同一套 146 項 ClosureLens 測試。CodeQL 和 Gitleaks 均無發現，依賴掃描亦未發現已知漏洞。

### Interactive Investigation Graph · 互動調查關聯圖

<a href="https://github.com/adrianckc/adrianckc/blob/main/closurelens-v2-graph.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/adrianckc/main/closurelens-v2-graph-mobile.png">
    <img src="closurelens-v2-graph.png" alt="ClosureLens graph preview (v2.0) · Four simulated SIEM sources converge on three events. 四平台離線模擬，兩份登入紀錄指向同一事件。">
  </picture>
</a>

Select **Sign-in** in the local dashboard to see how QRadar and Elastic recorded the same event. A forwarded email arrived **14 minutes earlier**. I would keep the case open and check earlier sessions.

在本機的 **互動調查關聯圖** 選取「成功登入」，就能看到 QRadar 和 Elastic 的兩份紀錄指向同一次登入。轉寄郵件早了 **14 分鐘** 送達，我會暫緩結案，翻查更早的工作階段紀錄。

[Explore the eight-tool graph](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md) · [查看八個工具的關聯圖](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) · [90-second demo / 90 秒示範](https://github.com/adrianckc/ClosureLens-Public/blob/v2.1.0/INVESTIGATION_GRAPH.md)

**Local AI optional · 本機 AI 可選用**　[Run locally](https://github.com/adrianckc/ClosureLens-Public/blob/v2.1.0/README.md) · [本機啟動說明](https://github.com/adrianckc/ClosureLens-Public/blob/v2.1.0/README.zh-HK.md)

## What each tool does · 八個工具各自做甚麼？

| Tool · 工具 | How it helps · 解決甚麼問題？ | Code · 原始碼 |
| --- | --- | --- |
| [**MissedSignal**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.md)<br>[漏報排查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.zh-HK.md) | Helps analysts find out why the SIEM did not trigger an alert.<br>協助分析員查明 SIEM 為何沒有發出警報。 | [GitHub](https://github.com/adrianckc/MissedSignal-Public) |
| [**ClosureLens v2.1.0**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md)<br>[結案證據覆核](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) | Links findings to evidence so a reviewer can decide whether to close the case.<br>把調查結論連到相關證據，讓覆核員判斷能否結案。 | [GitHub](https://github.com/adrianckc/ClosureLens-Public) |
| [**ExposureLedger**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.md)<br>[外寄電郵追查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.zh-HK.md) | Traces emails to confirm which ones reached an external address.<br>追查哪些電郵已送達外部地址。 | [GitHub](https://github.com/adrianckc/ExposureLedger-Public) |
| [**BlockImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.md)<br>[封鎖影響評估](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.zh-HK.md) | Shows which systems could be affected by blocking a domain or IP address.<br>列出封鎖網域或 IP 地址後可能受影響的系統。 | [GitHub](https://github.com/adrianckc/BlockImpact-Public) |
| [**SightImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.md)<br>[日誌保留試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.zh-HK.md) | Shows which alerts could be missed if logs are deleted sooner.<br>指出提早刪除日誌可能令哪些警報無法觸發。 | [GitHub](https://github.com/adrianckc/SightImpact-Public) |
| [**QueueTwin**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.md)<br>[人手與積壓試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.zh-HK.md) | Estimates how team size affects the number of alerts waiting for review.<br>估算不同人手安排下，會有多少警報仍待處理。 | [GitHub](https://github.com/adrianckc/QueueTwin-Public) |
| [**SecondLook**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.md)<br>[結案判斷演練](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.zh-HK.md) | Tests whether pressure to close a case changes an analyst’s decision.<br>測試催促結案會否改變分析員的判斷。 | [GitHub](https://github.com/adrianckc/SecondLook-Public) |
| [**ShiftTrace**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.md)<br>[交更工作追蹤](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.zh-HK.md) | Shows the next shift who owns each open task and when it is due.<br>列出每項未完成工作的負責人和限期，方便下一更跟進。 | [GitHub](https://github.com/adrianckc/ShiftTrace-Public) |

**Source and license for the eight SOC tools · 八個 SOC 工具的原始碼及授權**

Each of the eight SOC repositories listed above includes the core code, tests, Docker setup and bilingual guides. The original repositories and their histories remain private.

上表八個 SOC 工具的公開版本均提供核心原始碼、測試、Docker 部署及中英文技術文件。原有儲存庫及提交歷史維持私人。

My code in the eight public editions is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). When sharing, include the terms or their URL and the required notice. Contact me separately about commercial use.<br>八個公開版本的原創程式碼採用上述非商業授權。分享時請保留指定署名並附上條款或網址。商業用途請先與我另議。

## SOC experience · SOC 實戰經驗

I’m a Systems Analyst in a SOC. **IBM QRadar is the only SIEM I’ve administered in production.** I review detection rules and lead Analyst Programmers in troubleshooting SIEM issues and responding to security incidents. My experience with **Elastic** is as an end user. Microsoft Sentinel and Splunk appear here only in simulations.

我在 SOC 擔任系統分析員，負責覆核偵測規則，並帶領分析程式員排查 SIEM 故障及處理資訊保安事故。我在正式環境管理過的 SIEM 只有 **IBM QRadar**。**Elastic** 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。
