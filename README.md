[![SOC Investigation Portfolio · SOC 調查作品集 · @adrianckc](soc-investigation.png)](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme)

[**English portfolio →**](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [**繁體中文作品集 →**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

**Offline simulation · 離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic

I built eight Blue Team tools and connected them in one SOC dashboard. I tested them offline with synthetic data in each platform’s export format. No live SIEM was connected.

我開發了八個藍隊工具，整合到同一個 SOC 儀表板。我按上述四個平台的匯出格式製作合成資料，全程離線測試，沒有連接實際運作的 SIEM。

## Eight tools, eight questions · 八個工具各自解決甚麼問題？

| Tool · 工具 | Question it answers · 調查問題 |
| --- | --- |
| [**MissedSignal**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.md)<br>[漏報排查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/MissedSignal/README.zh-HK.md) | Why did the rule miss a sign-in recorded in the logs?<br>日誌有登入紀錄，為何規則沒有發出警報？ |
| [**ClosureLens**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.md)<br>[結案證據覆核](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ClosureLens/README.zh-HK.md) | Does the evidence support closing the case?<br>哪些結案理由欠缺證據或與紀錄矛盾？ |
| [**ExposureLedger**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.md)<br>[外寄電郵追查](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ExposureLedger/README.zh-HK.md) | Which forwarded emails reached an external address?<br>哪些轉寄郵件確實送達外部地址？ |
| [**BlockImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.md)<br>[封鎖影響評估](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/BlockImpact/README.zh-HK.md) | Which services could a domain or IP block disrupt?<br>封鎖網域或 IP 會影響哪些業務服務？ |
| [**SightImpact**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.md)<br>[日誌保留試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SightImpact/README.zh-HK.md) | What would shorter log retention save, and which checks would we lose?<br>縮短日誌保留期能省多少錢，又會失去哪幾項偵測？ |
| [**QueueTwin**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.md)<br>[人手與積壓試算](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/QueueTwin/README.zh-HK.md) | How many alerts would still be waiting with this staffing level?<br>按這個人手安排，交更時還會積壓多少警報？ |
| [**SecondLook**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.md)<br>[結案判斷演練](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/SecondLook/README.zh-HK.md) | Would pressure to clear the queue change my decision?<br>證據不變，催促結案會否改變我的判斷？ |
| [**ShiftTrace**](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.md)<br>[交更工作追蹤](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/projects/ShiftTrace/README.zh-HK.md) | Who took over each task, and what proves it was completed?<br>誰接手了未完成的工作？有甚麼完成證明？ |

## One case across eight tools · 同一宗個案如何分工？

**The first email reached an external address 14 minutes before the sign-in.** Would you close the case?

**第一封電郵早在登入前 14 分鐘已送達外部地址。** 你會結案嗎？

- **Investigate · 調查**　MissedSignal replays the rule. ClosureLens finds a sign-in that contradicts the report. ExposureLedger confirms two external deliveries. BlockImpact finds two critical systems using the same domain.<br>MissedSignal 重播規則，ClosureLens 發現「沒有成功登入」的說法與證據矛盾。ExposureLedger 證實兩封郵件已送達外部，BlockImpact 查出兩個關鍵系統也曾連接同一網域。
- **Hand over · 交更**　I would keep the case open and look for an earlier session. ShiftTrace shows who owns the five remaining tasks.<br>我會繼續調查，翻查更早的登入紀錄。ShiftTrace 列明餘下五項工作由誰跟進。
- **Practise and plan · 演練及規劃**　SightImpact compares log retention options, QueueTwin tests staffing and SecondLook rehearses the closure decision. These exercises are separate from the evidence.<br>SightImpact 比較日誌保留方案，QueueTwin 試算人手，SecondLook 演練結案判斷。演練和試算結果不會當作個案證據。

**Interview demo · 面試示範**　[English walkthrough](https://github.com/adrianckc/SOC-Investigation-Portfolio#readme) · [中文示範](https://github.com/adrianckc/SOC-Investigation-Portfolio/blob/main/README.zh-HK.md)

Public guides and watermarked screenshots only. Source code and runnable builds stay private.<br>公開作品集只提供介紹和水印示範圖。原始碼及可執行版本均不公開。

## SOC experience · SOC 實戰經驗

I’m a Systems Analyst in a SOC. **IBM QRadar is the only SIEM I’ve administered in production.** I review detection rules and lead Analyst Programmers in troubleshooting SIEM issues and responding to security incidents. My experience with **Elastic** is as an end user. Microsoft Sentinel and Splunk appear here only in simulations.

我在 SOC 擔任系統分析員，負責覆核偵測規則，並帶領分析程式員排查 SIEM 故障及處理資訊保安事故。我在正式環境管理過的 SIEM 只有 **IBM QRadar**。**Elastic** 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。
