# Adrian Choy

**SOC Systems Analyst · SOC 系統分析員**

I administer IBM QRadar and lead four Analyst Programmers in SIEM troubleshooting and incident response. I wrote most of our SOC’s QRadar detection rules.

我負責管理 IBM QRadar，帶領四位分析程式員排查 SIEM 故障及處理事故，並編寫了團隊大部分偵測規則。

**[SOC Investigation Portfolio](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [繁體中文作品集](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)**

## [ClosureLens](https://github.com/adrianckc/ClosureLens-Public) · 結案覆核

A forwarded email arrived **14 minutes before** the first sign-in we could see. QRadar and Elastic both recorded that same sign-in. I’d keep the case open and check for an earlier session.

轉寄電郵送達後 **14 分鐘**，才出現第一筆登入紀錄。QRadar 和 Elastic 記錄的是同一次登入。我會暫緩結案，翻查更早的登入紀錄。

[**55-second demo · 55 秒示範**](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_LinkedIn_55s.mp4) · [LAB-008](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md#lab-008)

**Public demo · 公開示範**<br>
The video uses synthetic records from offline simulations of IBM QRadar, Microsoft Sentinel, Splunk and Elastic.<br>影片以合成紀錄離線模擬 IBM QRadar、Microsoft Sentinel、Splunk 及 Elastic。

**ClosureLens v3.5 · Private edition · 私人完整版**

I built a human validation workflow to compare manual review, evidence checks and optional local AI assistance. It measures decision accuracy, investigation completeness and time per case. **248 automated tests passed.** Human results are pending.

我設計了真人驗收流程，比較純人手、證據引擎輔助及本地 AI 輔助三種調查方式，記錄判斷準確度、調查完整性及每宗個案所需時間。**248 項自動化測試全部通過**，暫未有真人驗收結果。

[![SOC Investigation Portfolio · SOC 調查作品集](https://raw.githubusercontent.com/adrianckc/adrianckc/main/soc-investigation.png)](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme)

## Selected tools · 精選工具

- **[SentinelTrace](https://github.com/adrianckc/SentinelTrace)** · In Windows case ST-007, the parent process wrote the file. Which process opened the connection?<br>在 Windows 案例 ST-007 中，父程序寫入了檔案。哪個程序建立了網絡連線？
- **[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab)** · A regex matched `999.0.2.1`. See how the validator caught the invalid IPv4 address.<br>正規表示式接受了 `999.0.2.1`。看看驗證器如何識別這個無效的 IPv4 位址。
- **[Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph)** · Change one shared condition and trace which detection rules need retesting.<br>修改共用條件後，沿相依關係找出需要重測的偵測規則。
- **[LogSlice](https://github.com/adrianckc/LogSlice)** · Let a colleague verify the exact byte range of a log excerpt against the original file.<br>從大型日誌選取一段紀錄，讓同事用原檔核對該段的確切位元組範圍。

<details>
<summary>Production experience · 實務經驗</summary>

I worked with our vendor on two QRadar upgrades that resolved an event processing bottleneck. I analysed event rates, coordinated acceptance tests and monitored throughput after rollout. For three consecutive years, I led SOC colleagues in threat hunting and rule tuning during Hong Kong-wide cyber defence exercises.

我與供應商合作，透過兩次 QRadar 升級解決事件處理瓶頸，負責分析事件量、統籌驗收測試及監察升級後的處理量。我亦連續三年參與全港網絡攻防演練，帶領 SOC 同事進行威脅狩獵及即時調校偵測規則。

QRadar is the only SIEM I administer in production. I use Elastic as an end user. Microsoft Sentinel and Splunk appear here only in offline simulations.

我在正式環境只管理過 QRadar，使用 Elastic 的經驗限於用戶操作。Microsoft Sentinel 和 Splunk 只用於作品集的離線模擬。

</details>

<details>
<summary>More projects · 其他作品與驗證</summary>

- **SOC** · [Missed alert case · 漏報調查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/CASE_STUDY.md) · [SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor) · [ClosureLens Review Engine](https://github.com/adrianckc/ClosureLens-Review-Engine)
- **Offline demos · 離線示範** · [Signal Desk](https://github.com/adrianckc/SignalDesk-Public) · [SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public) (scripted advice · 預設建議)
- **Linux DFIR · Linux 數碼鑑證** · [DFIR Lab Rust](https://github.com/adrianckc/DFIR-Lab-Rust)
- **Windows utilities · Windows 實用工具** · [BeforeSend](https://github.com/adrianckc/BeforeSend) · [ArchiveIntake](https://github.com/adrianckc/ArchiveIntake) · [BugClipCheck](https://github.com/adrianckc/BugClipCheck) · [BuildFootprint](https://github.com/adrianckc/BuildFootprint)

[Validation and benchmarks · 驗證及效能測試](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/VALIDATION.md) · [When AI Says an Alert Is Safe](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/docs/WHEN_AI_SAYS_AN_ALERT_IS_SAFE.md)

My code in the eight public SOC dashboard tools uses [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). See each repository for its terms. Contact me separately for commercial use.<br>八個 SOC 儀表板工具公開版的原創程式碼採用上述非商業授權。各項目條款請參閱相關儲存庫。商業用途請另行聯絡我。

</details>
