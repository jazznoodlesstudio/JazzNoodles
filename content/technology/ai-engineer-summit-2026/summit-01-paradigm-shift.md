---
title: Summit 解讀 01｜2026 AI 工程三大典範轉移總整理
description: 26 場演講的共同結論：問題已經不是 AI 能不能寫程式，而是怎麼讓上百個 Agent 低延遲、低成本、可靠地 24/7 運作。
date: 2026-12-03
tags:
  - ai-engineering
  - agent-architecture
  - 系列/ai-engineer-summit-2026
series: AI Engineer Code Summit 2026 解讀
order: 1
draft: false
---

![[summit-01-cover.svg]]

> [!abstract] 這篇的重點
> 2026 AI Engineer Code Summit 有 26 場演講，講者來自 Google DeepMind、Anthropic、Meta、AWS、Databricks、Cloudflare、SpaceXSI 等團隊。討論重點已經不是「AI 能不能寫程式」，而是==如何讓數百個 Agent 以低延遲、低成本、高可靠度 24/7 運作==。這篇是系列的總整理：先看過去 12 個月的三個轉折點，再拆解三個架構層面的典範轉移。

## 一、過去 12 個月的三個轉折點

Django 共同創辦人 Simon Willison 在壓軸演講中，用三個轉折點總結過去一年的變化。

![[summit-01-turning-points.svg]]

| 轉折點 | 代表模型／事件 | 改變了什麼 |
|---|---|---|
| Coding Agent 日常化（2025 年 11 月） | Claude Opus 4.5、GPT 5.1 | 跨過可用性門檻，從偶爾試用的工具變成每天依賴的生產力工具 |
| Fable 級長程自主模型 | Claude Fable 5、GPT 5.6、Gemini 4 Carbon | 目標定義清楚、給足工具後，能用數小時試錯解決複雜問題，例如找出數學證明，或寫程式在 40 個紙箱裡定位發出異音的一氧化碳偵測器 |
| Vibe-coded 產品跨過體驗門檻 | — | 不再只產出「能跑但無聊」的 Slop；要求「把遊戲改得更好玩」，模型會自行模擬上千場對戰、迭代 12 小時，交出有可玩性的 3D 成品 |

## 二、典範轉移一：System One 決策模型

### 問題：自動化流程裡大多是「有邊界的決策」

TypeSafe（Jev 模型）在演講中指出，目前主流 LLM 都經過 RLHF 最佳化，本質上是為人類對話而生的聊天助理，屬於慢速、深度推理的 System Two。但在實際的軟體自動化流程中，==約 90% 的步驟其實是有邊界的決策==：意圖分類、工具路由、日誌擷取、判斷某一步是否成功。

用自迴歸生成的大型 LLM 處理這些決策，有三個成本：

> [!failure] 延遲
> 逐 token 生成，輸出越長越慢；一個是非題也要等完整回答。

> [!failure] 成本
> 每次判斷都帶著完整 Context 呼叫前沿模型，Token 費用隨呼叫次數線性成長。

> [!failure] 可靠度
> 輸出是自由文本，可能出現幻覺或格式錯誤，下游程式需要額外解析與防呆。

### 解法：System 1 ＋ System 2 混合架構

System One 決策模型的共同特性是：==單次前向傳遞、延遲約 150–250 ms、直接輸出選項機率或結構化 JSON==。代表模型包括 TypeSafe 的 Jev、Cloudflare 的 KFF（決策）與 Cleric（資料擷取），以及 Google DeepMind 發表的 Gemini Decision 1 API。

![[summit-02-system1-system2.svg]]

架構上的分工：

1. **System One 擷取層**：把日誌、郵件、請求等非結構化輸入轉成嚴格型別的 JSON。
2. **System One 決策層**：做意圖分類、工具篩選、風險評分。高信心度的常規任務直接交給確定性程式碼、RPA 或 UI 渲染。
3. **System Two 層**：只有需要複雜推理或生成的任務才送進前沿 LLM，而且送進去的 Context 已經過前兩層縮減。
4. **System One 裁判**：用是非題檢核工具回執（Receipts），通過才交付，否則退回 System Two 重做。

實測數字：

| 團隊 | 做法 | 結果 |
|---|---|---|
| Cloudflare | 決策與擷取改由 System One 模型處理 | 成本 −72%，Token 消耗 −94% |
| ZoomInfo | LLM 裁判拆成 7 個是非題交給 Jev | 速度 10 倍，成本降為 1/40 |

這一段的完整拆解（Cloudflare、ZoomInfo、UiPath、Glean、Workday 的架構與選型指南）在[[summit-02-system-one|下一篇]]。

## 三、典範轉移二：模型吞噬框架（Models Eat the Harness）

過去兩年，AI 工程師花大量時間設計 Agent 框架（Harness）：為模型準備 20 個細粒度的檔案讀寫工具、撰寫數千字的行為規範 Prompt、建構固定的多 Agent 有向無環圖（DAG）。這次大會上有幾場演講得出相反的結論：==把「電腦」交給模型，而不是「工具箱」==。

### DeepMind：單一 bash 工具

Google DeepMind 用 Gemini 4 Carbon 跑 350 項任務，比較「20 種專用工具」與「只提供單一 bash 工具」兩種設定。

![[summit-03-bash-vs-tools.svg]]

兩者準確率幾乎相同，但 bash-only 的設定下，模型會直接寫一支 Python 腳本批次完成所有修改，對話輪數大幅減少，Token 消耗與成本約減半，部分情境省到 3 倍。

### Factory：Code Mode

Factory 驗證了同一個趨勢：讓 Agent 寫一段程式一次呼叫 150 個 API，而不是來回發 30 次推論請求。

![[summit-04-code-mode.svg]]

差別在於中間資料留在哪裡。逐次呼叫時，每個 API 回傳都會塞回模型的 Context；Code Mode 的中間資料留在執行環境，只把摘要交還模型。結果是速度快上數十倍，Token 消耗從百萬級降到約 6 萬。

### 遞迴自我改善（RSI）

Klein 團隊展示了 GPT 5.6 Soul 自動執行評測、分析失敗原因、修改 Agent 框架程式碼，再用分數驗證改動的「爬山」流程。另一個案例是模型自主重寫 GPU 推論核心（kernels），省下約 20% 的伺服器成本。

![[summit-05-rsi-loop.svg]]

### 對架構設計的影響

| 過去的做法 | 調整方向 |
|---|---|
| 為每種動作設計專用工具 | 優先提供通用執行環境（bash、程式執行），讓模型自己組合 |
| 只看 Accuracy 評估框架 | 同時追蹤 Token 效率（$ / Task）與對話輪數 |
| 新模型上線後沿用舊框架 | 重新評估為了彌補舊模型缺陷而寫的膠水程式碼，能刪就刪 |

這一段的完整拆解（bash-only 評測、Code Mode ＋ MCP、Skill 瘦身、RSI）在[[summit-03-harness|第三篇]]。

## 四、典範轉移三：從單一 Agent 到安全軟體工廠

當一位工程師透過 Agent 每月能合併數千個 Pull Request（SpaceXSI 的 Grockbot 團隊單月約 11,000 個），開發瓶頸已經從「寫程式」轉移到==環境隔離、排隊調度、自動驗證與生產維運==。

綜合 Harvey、Databricks、SpaceXSI、AWS、Microsoft 與 Meta 的分享，一座能穩定運轉的軟體工廠需要四層：

![[summit-06-software-factory.svg]]

| 層 | 解決的問題 | 演講中的實作 |
|---|---|---|
| 1. 事前防護與調度 | 規格本身有矛盾、任務互相搶資源、Sub-agent 之間資料不一致 | AWS 用 SMT Solver 驗證規格邏輯；Harvey 的公平任務佇列與並發上限；Microsoft SAFE 一致性模型 |
| 2. 可分支基礎設施 | 多個 Agent 平行試錯時互相污染環境 | Lovable 的 Rust + Vite 沙盒，冷啟動約 3 秒；Databricks + Neon 的可分支資料庫與檔案系統 |
| 3. 確定性驗證 | Agent 產出品質不穩定（Slop） | SpaceXSI 以 Lint 禁止反模式；TLA+、Lean 形式化驗證與屬性測試；AI Code Review + Sonar 證據導向合併閘道。低風險（L3/L4）自動合併，高風險送人類審查 |
| 4. 事後韌性與維運 | 上線後的故障與回復 | Meta 的 AI 值班隊友與自治階梯 L1–L3；Evo Undo 的狀態憑證精準回滾；Pinter AI 監控推論層 KV Cache 異常 |

第 4 層累積的經驗會回饋到團隊共享記憶，成為下一輪的輸入訊號。調度、可分支沙盒與驗證層的完整拆解在[[summit-04-factory-infra|第四篇]]。

### 三個設計原則

**程式碼庫要像花園一樣維護（SpaceXSI）。** Agent 會模仿現有程式碼，技術債和反模式會被快速複製。與其寫沒有強制力的 Markdown 規則，不如用 Lint 規則與架構隔離，讓錯誤在分類上就無法出現。

**多 Agent 本質上是分散式系統（Microsoft）。** Sub-agent 之間會發生髒讀、重複寫入與無限展開。SAFE 一致性模型的對策是：追蹤資料來源與時間、用冪等性防止重試造成重複寫入、設定並發預算、明確回報失敗狀態。完整拆解在[[summit-05-multi-agent-resilience|第五篇]]。

**驗證成本下降，測試進入黃金時代（Duolingo、SpaceXSI）。** 過去因為太貴而難以落地的形式化驗證與大規模單元測試，現在可以交給 Agent 執行；Duolingo 用 Agent 補齊了 20 萬行 iOS 測試。頂尖團隊==每天約 70% 的 Token 花在驗證，而不是寫碼==。

## 五、瓶頸搬家：Agent 越多，越需要人類把關

產出速度提高之後，限制條件會移到下游。

![[summit-07-bottleneck-shift.svg]]

獨立 AI 顧問 Steve Yegge 用 20 個 Agent 營運一款 25 年的老遊戲：工廠一天產出約 100 個新功能，玩家測試與營運團隊跟不上，Agent 之間還出現互相推卸責任的情況。他的結論是：==部署越多 Agent，反而需要越多人類管理與把關。==

Ramp 的做法提供了另一個方向：約 75% 的程式碼由內部 Agent（Inspect）撰寫，工程師公開 Agent 的對話與排錯軌跡，一起審查架構、建立信任，把時間放在更大的產品方向上。

## 速查表

| 典範轉移 | 核心做法 | 關鍵指標 |
|---|---|---|
| System One 決策模型 | 有邊界的決策交給單次前向傳遞的小模型，生成與深度推理才用前沿 LLM | 延遲 150–250 ms；Cloudflare 成本 −72% |
| 模型吞噬框架 | 給模型通用執行環境（bash、Code Mode），刪掉補舊模型缺陷的膠水碼 | $ / Task；Token 從百萬級降到約 6 萬 |
| 安全軟體工廠 | 調度、可分支環境、確定性驗證、維運四層 | 驗證佔約 70% Token；單月上萬 PR |

> [!tip] 一句話記住
> 環法冠軍 Greg LeMond 說過：「It doesn't get easier, you just get faster.」導入 AI 軟體工廠之後，工作並沒有變輕鬆，只是變快了。

## Sources

- AI Engineer Code Summit 2026 演講：Simon Willison（壓軸）、TypeSafe、Cloudflare、Google DeepMind、ZoomInfo、Factory、Klein、Harvey、Databricks、Lovable、SpaceXSI、AWS、Microsoft、Meta、Duolingo、Steve Yegge、Ramp
- 文中數字皆為講者在演講中公布的實測結果，測試條件以各場演講為準

---

下一篇：[[summit-02-system-one|Summit 解讀 02｜System One 決策模型如何重塑軟體架構]]
