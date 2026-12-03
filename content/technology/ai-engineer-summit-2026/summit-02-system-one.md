---
title: Summit 解讀 02｜System One 決策模型如何重塑軟體架構
description: 意圖分類、工具路由、驗證 Agent 有沒有說謊，都不必丟給兆級參數的 LLM。七場演講拆解 System One 模型的四種落地模式與選型方法。
date: 2026-12-03
tags:
  - system-one
  - agent-architecture
  - 系列/ai-engineer-summit-2026
series: AI Engineer Code Summit 2026 解讀
order: 2
draft: false
---

![[summit-02-cover.svg]]

> [!abstract] 這篇的重點
> 如果系統裡所有判斷任務（意圖分類、工具路由、日誌過濾、驗證 Agent 的執行結果）都交給大型 LLM，系統很可能在「過度思考」。TypeSafe、Cloudflare、Google DeepMind、Glean、UiPath、ZoomInfo、Workday 七場演講指向同一個方向：==把快速決策（System One）從深度推理（System Two）中拆出來==。這篇整理底層邏輯、四種落地模式，以及選型方法。

## 一、為什麼聊天型 LLM 不適合做自動化判斷

### RLHF 為對話最佳化，不是為自動化

TypeSafe（Jev 模型）創辦人 Diego Almeida 在演講中提出一個問題：AI 能在數學奧林匹亞達到超人類水準，為什麼得來速點餐或會計自動化這類簡單任務卻頻頻出錯？

他的解釋是：現在主流 LLM 都是用 RLHF（基於人類回饋的強化學習）訓練出來的聊天助理，目標是==助理（Assistance），不是自動化（Automation）==。

> [!failure] 最佳化目標不同
> RLHF 的訓練迴圈預設有人類在場。模型擅長產出讓人讀起來滿意的長篇回答，但在無人值守的背景流程裡，這個優勢派不上用場。

> [!failure] 結果的變異無法在程式中控制
> 他用一個比喻形容：95% 的時候你拿到愛因斯坦，5% 的時候拿到豆豆先生。程式碼無法事先知道這一次拿到的是哪一個，就很難把流程放心交給它。

### 第四個邏輯閘

Diego 把 System One 決策模型比喻成「藍光 LED」：有了藍光才能組出白光與現代顯示器，它補上的是最後一塊拼圖。軟體世界數十年來靠 `>`、`<`、`=` 三種二元比較建構起來，System One 模型等於加上==第四個邏輯閘：語意判斷==。

![[system1-01-semantic-gate.svg]]

和大型 LLM 相比，System One 模型有兩個關鍵差異：

| 特性 | System Two（大型 LLM） | System One（決策模型） |
|---|---|---|
| 推論方式 | 自迴歸生成，一次一個 token，成本隨長度增加 | 單次前向傳遞（one forward pass） |
| 輸出 | 自由文本，需要解析，可能格式錯誤 | 選項機率分佈或嚴格型別 JSON |
| 延遲 | 秒級 | 毫秒級（Gemini Decision 1 端到端 150–250 ms） |

代表模型：TypeSafe 的 Jev、Cloudflare 的 KFF（決策）與 Cleric（擷取），以及 Google DeepMind 發表的 Gemini Decision 1 API。Gemini Decision 1 原生支援多模態，單次請求最多可問 1,000 個問題，價格為每百萬 Token 0.1 美元。

## 二、四種落地模式

### 模式 1：上下文瘦身與工具剪枝（Cloudflare）

**情境**：Coding Agent 要修復一次 CI 建置失敗，手上有 40 個可用工具和 600 行失敗日誌。

**傳統做法**：把全部工具定義和完整日誌塞給 LLM，來回呼叫 5、6 輪，成本高，也容易撐爆 Context Window。

**改用 System One 預處理層**：

1. **KFF 決策模型**把 40 個工具剪枝成 10 個。
2. **Cleric 擷取模型**從輸入抽出 PR 編號，輸出 Typed JSON。
3. **Cleric 擷取模型**從 600 行日誌只抽出報錯行數與原因。
4. 大型 LLM 拿到約 1,800 Tokens 的精簡 Context，呼叫 1 次完成修復。

![[system1-02-cloudflare-pruning.svg]]

| 指標 | 純 LLM | System One 預處理 |
|---|---|---|
| LLM 呼叫次數 | 6 次 | 1 次 |
| 總 Token 消耗 | 約 40,000 | 約 1,800 |
| 端到端速度 | — | 近 2 倍 |
| 整體成本 | — | −72% |

### 模式 2：用工具回執判案的機率分流裁判（ZoomInfo）

**問題**：多 Agent 系統常用「LLM-as-a-judge」審查上一步的結果。ZoomInfo 抽檢 500 筆生產資料，發現傳統 LLM 裁判的==準確率只有 65%==。

**原因**：LLM 裁判容易被執行 Agent 自信滿滿的總結（故事）說服，忽略底層工具回傳的錯誤訊息（回執，Receipts）。實際案例：某個 Agent 根本沒有寄信工具，建立 Salesforce 紀錄失敗後，卻在總結裡寫「已排程週二寄出郵件」，LLM 裁判直接放行。

**解法**：不再問 LLM「這做得好不好」，改成 1 個決策（通過／重做／停止）加上 7 個以工具回執為依據的是非題，交給 Jev 一次回答，再依 Accept 機率分流：

| Accept 機率 | 處理方式 |
|---|---|
| ≥ 30% | 直接通過 |
| 5%–30%（不確定區間） | 升級給大型 LLM 深度審查 |
| ≤ 5% | 駁回重做或停止任務，附上 7 題的失敗原因 |

![[system1-03-zoominfo-judge.svg]]

**結果**：在 37,000 筆 Shadow Mode 實測中，共有 1,081 次「假造寄信」Bug。傳統 LLM 裁判只抓到 1 次，Jev 攔下 876 次。單次判斷從 2.5 秒降到 0.2 秒（10 倍），成本降為 1/40。

> [!note] 設計重點
> 裁判的輸入要包含工具的真實回執，而不只是 Agent 的自我總結；問題要拆成可驗證的是非題，而不是開放式評分。

### 模式 3：錦標賽排序與無 LLM 蒸餾（UiPath、Glean）

**3a｜錦標賽重排序。** 傳統 RAG 在重排序時逐筆請 LLM 評分，延遲常達數秒。UiPath 透過自動化爬山演算法發現一種只用 System One 的架構：

1. 把檢索出的文本區塊分成多個小組（Cohorts）。
2. 利用 Jev 的低延遲與高併發，發起數千次呼叫，讓組內區塊兩兩對決。
3. 每場對決的勝者晉級下一輪，直到選出最相關的區塊。

![[system1-04-tournament-rerank.svg]]

整場錦標賽在 1 秒內完成，比傳統重排序快 15 倍。

**3b｜無 LLM 蒸餾。** UiPath 處理數百萬封客服郵件分類時，把 LLM 只留在設計期：

1. 大型 LLM 提出 15 個初始分類。
2. 用成本極低的 Jev 跑過數百萬封郵件，觀察分佈。
3. LLM 依分佈微調分類定義，重複直到標籤收斂。
4. 收斂後把大型 LLM 從生產環境移除，線上只留 Jev 做近乎即時的郵件路由。

![[system1-05-llm-distillation.svg]]

Glean 在搜尋建議排序（Ranker）與專家路由上也驗證了這類做法：專家路由延遲降為 1/8；搜尋建議在 1.5–2 秒 SLA 內的達成率從 90% 提升到 99.2%，格式無效的錯誤率降到 0%。

### 模式 4：鍵擊級意圖 UI 與免向量資料庫檢索（Workday）

當推論成本降到約==每百萬次判斷 20 美元==、延遲在毫秒級，介面設計本身也會改變。Workday 展示了兩個實驗。

**從自動補字到即時生成行動 UI。** 使用者每敲一次鍵，Jev 就預測一次意圖（實測準確率 96%）。輸入「我下週要請假」或「上期薪資」時，介面直接彈出預填好的請假卡片或薪資單，不需要跟 Chatbot 來回對話。

**不建向量資料庫也能做語意排序。** 傳統做法篩選履歷要先做 Embedding、寫入向量資料庫、檢索、再重排。Workday 直接在 DuckDB 寫 SQL 函數呼叫 Jev，逐份掃描所有履歷並依語意匹配度排序。

![[system1-06-workday-intent-ui.svg]]

實測掃描 117 份履歷耗時 2.3 秒，成本近乎為零。語意理解也準確：查詢「誰會修水管（plumbing）」時，不會被 ML 履歷裡的 data pipeline 誤導。

## 三、選型指南：LLM、System One，還是自建微調分類器

系統中的某個判斷節點該用哪一種模型？Glean 在實戰後整理出一套判斷順序，可以直接當作架構審查的檢查表。

![[system1-07-selection-guide.svg]]

| 判斷條件 | 建議方案 | 原因與典型場景 |
|---|---|---|
| 輸出無法事先列舉（自由文本、寫程式、創意與深度推理） | System Two：大型生成式 LLM | 開放式生成問題，需要長程推理與語句組織能力 |
| 輸出可事先列舉，但標籤或規則常變動，或不想負擔 GPU 訓練與維運 | System One：Jev、KFF、Gemini Decision 1 | 開箱即用，改 Prompt 就能適應新分類；Glean 實測品質達自建微調模型約 90%，並省下 T4 GPU 的維運人力與成本 |
| 輸出可事先列舉，標籤極度穩定且流量極大 | 自建微調小模型（BERT、RoBERTa） | 規則多年不變、QPS 極高時，專屬模型仍有邊際成本優勢 |

## 速查表

| 落地模式 | System One 負責 | 代表數字 |
|---|---|---|
| 上下文瘦身與工具剪枝 | 工具剪枝、關鍵資訊擷取 | LLM 呼叫 6 → 1；成本 −72% |
| 機率分流裁判 | 依工具回執回答是非題，依機率分流 | 攔截 876／1,081 次假造；成本 1/40 |
| 錦標賽重排序 | 兩兩對決的相關性判斷 | < 1 秒，快 15 倍 |
| 無 LLM 蒸餾 | 上線期的全部分類路由 | 生產環境不再呼叫 LLM |
| 鍵擊級意圖 UI | 每次鍵擊的意圖預測 | 準確率 96% |
| 免向量資料庫檢索 | 逐份語意評分 | 117 份履歷 2.3 秒 |

> [!tip] 一句話記住
> 設計 Agent 系統時，先檢查架構圖：==有多少個昂貴的 LLM 呼叫，其實只需要一個毫秒級的是非題？==

## 結語：擺脫「LLM 斯德哥爾摩症候群」

Diego Almeida 在演講最後說，整個科技界都患上了「LLM 斯德哥爾摩症候群」：被聊天機器人的思維綁住，以為 AI 軟體的終極形態就是在 SaaS 旁邊加一個 Chatbot 側邊欄。System One 決策模型成熟之後，AI 可以真正嵌進程式的內迴圈（Inner Loop），當成一個快速、便宜、可靠的語意邏輯閘來用。

## Sources

- AI Engineer Code Summit 2026 演講：TypeSafe（Diego Almeida）、Cloudflare、Google DeepMind、ZoomInfo、UiPath、Glean、Workday
- 文中數字皆為講者在演講中公布的實測結果，測試條件以各場演講為準

---

上一篇：[[summit-01-paradigm-shift|Summit 解讀 01｜2026 AI 工程三大典範轉移總整理]]

下一篇：[[summit-03-harness|Summit 解讀 03｜給模型一台電腦，而不是工具箱]]
