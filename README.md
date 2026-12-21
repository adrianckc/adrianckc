[![SOC Investigation Portfolio · SOC 調查作品集 · @adrianckc](soc-investigation.png)](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme)

[**English portfolio →**](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [**繁體中文作品集 →**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

I built eight Python tools to help SOC analysts investigate alerts and hand over open cases. The tools share one dashboard.

我開發了八個 Python 工具，讓 SOC 分析員在同一個儀表板調查警報，並把未完成的工作交給下一更。

**Offline simulation · 離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic

I used simulated data only. No live SIEM was connected.<br>四個平台的測試都只用模擬資料，沒有連接實際運作的 SIEM。

[Run the eight-tool demo](https://github.com/adrianckc/ClosureLens-Public#readme) · [啟動八個工具的整合示範](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md) · **Local AI optional · 本機 AI 可選用**

## What each tool does · 八個工具各自做甚麼？

| Tool · 工具 | How it helps · 解決甚麼問題？ | Code · 原始碼 |
| --- | --- | --- |
| [**MissedSignal**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.md)<br>[漏報排查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.zh-HK.md) | Helps analysts find out why the SIEM did not trigger an alert.<br>協助分析員查明 SIEM 為何沒有發出警報。 | [GitHub](https://github.com/adrianckc/MissedSignal-Public) |
| [**ClosureLens**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md)<br>[結案證據覆核](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) | Checks whether there is enough evidence to close a case.<br>檢查現有證據是否足以結案。 | [GitHub](https://github.com/adrianckc/ClosureLens-Public) |
| [**ExposureLedger**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.md)<br>[外寄電郵追查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.zh-HK.md) | Traces emails to confirm which ones reached an external address.<br>追查哪些電郵已送達外部地址。 | [GitHub](https://github.com/adrianckc/ExposureLedger-Public) |
| [**BlockImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.md)<br>[封鎖影響評估](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.zh-HK.md) | Shows which systems could be affected by blocking a domain or IP address.<br>列出封鎖網域或 IP 地址後可能受影響的系統。 | [GitHub](https://github.com/adrianckc/BlockImpact-Public) |
| [**SightImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.md)<br>[日誌保留試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.zh-HK.md) | Shows which alerts could be missed if logs are deleted sooner.<br>指出提早刪除日誌可能令哪些警報無法觸發。 | [GitHub](https://github.com/adrianckc/SightImpact-Public) |
| [**QueueTwin**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.md)<br>[人手與積壓試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.zh-HK.md) | Estimates how team size affects the number of alerts waiting for review.<br>估算不同人手安排下，會有多少警報仍待處理。 | [GitHub](https://github.com/adrianckc/QueueTwin-Public) |
| [**SecondLook**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.md)<br>[結案判斷演練](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.zh-HK.md) | Tests whether pressure to close a case changes an analyst’s decision.<br>測試催促結案會否改變分析員的判斷。 | [GitHub](https://github.com/adrianckc/SecondLook-Public) |
| [**ShiftTrace**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.md)<br>[交更工作追蹤](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.zh-HK.md) | Shows the next shift who owns each open task and when it is due.<br>列出每項未完成工作的負責人和限期，方便下一更跟進。 | [GitHub](https://github.com/adrianckc/ShiftTrace-Public) |

## One case, one decision · 這宗個案可以結案嗎？

A forwarded email reached an external address **14 minutes before** the recorded sign-in. I would keep the case open, check earlier sessions and hand the remaining tasks to the next shift.

第一封轉寄電郵比日誌記錄的登入時間早 **14 分鐘** 送達外部地址。我會暫緩結案，翻查更早的登入紀錄，再把未完成的工作交給下一更。

[Follow the investigation](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [查看中文調查示範](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

**Source and license · 原始碼及授權**

Each `-Public` repository includes the core code, tests, Docker setup and bilingual guides. The original repositories and their histories remain private.

每個 `-Public` 版本提供核心原始碼、測試、Docker 部署及中英文技術文件。原有儲存庫及提交歷史維持私人。

My code in the eight public editions is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). When sharing, include the terms or their URL and the required notice. Contact me separately about commercial use.<br>八個公開版本的原創程式碼採用上述非商業授權。分享時請保留指定署名並附上條款或網址。商業用途請先與我另議。

## SOC experience · SOC 實戰經驗

I’m a Systems Analyst in a SOC. **IBM QRadar is the only SIEM I’ve administered in production.** I review detection rules and lead Analyst Programmers in troubleshooting SIEM issues and responding to security incidents. My experience with **Elastic** is as an end user. Microsoft Sentinel and Splunk appear here only in simulations.

我在 SOC 擔任系統分析員，負責覆核偵測規則，並帶領分析程式員排查 SIEM 故障及處理資訊保安事故。我在正式環境管理過的 SIEM 只有 **IBM QRadar**。**Elastic** 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。
