---
title: Summit 解讀 03｜給模型一台電腦，而不是工具箱
description: 20 個專用工具、數千字 System Prompt、固定的 DAG，正在變成效能瓶頸。DeepMind、Factory、Klein 的實測：從單一 bash、Code Mode 到遞迴自我改善。
date: 2026-12-03
tags:
  - agent-harness
  - code-mode
  - 系列/ai-engineer-summit-2026
series: AI Engineer Code Summit 2026 解讀
order: 3
draft: false
---

![[summit-03-cover.svg]]

> [!abstract] 這篇的重點
> 過去兩年開發 Coding Agent 的標準做法是：設計 15 到 20 個細粒度工具（`read_file`、`edit_file`、`search_code`、`manage_todo`），寫數千字的 System Prompt，再把多個 Agent 綁進固定的有向無環圖（DAG）。Google DeepMind、Factory 與 Klein 的實測顯示，這套框架（Harness）正在成為效能瓶頸。DeepMind 講者的建議是：==在模型吃掉你的程式碼之前，先自己把它刪掉；給模型一台電腦，而不是一個工具箱。==

## 一、單一 bash 工具：為什麼工具越多反而越貴

### 實驗設計

Google DeepMind 每六個月會從頭重寫一次 Coding Agent 框架，用來測試哪些框架程式碼是模型真正需要的，哪些其實在幫倒忙。

這次的評測用 Gemini 4 Carbon，涵蓋 350 項編碼、知識工作與終端機任務，比較四種框架：傳統的多工具結構化框架，以及只給模型一個 `bash` 工具（外加讀取圖片用的 `view_media`）的極簡框架。

![[harness-01-toolbox-vs-bash.svg]]

### 結果

| 指標 | 結果 |
|---|---|
| 最終分數 | 四種框架相近。前沿模型夠強，框架設計得再笨重，模型也會想辦法繞過去完成任務 |
| 每任務成本（$/Task） | bash 框架便宜近 2 倍 |
| Token 消耗 | 部分任務省下 3 倍 |
| Prompt Cache 命中率 | 大幅提升 |

差異來自互動輪數。多工具框架每改一處就是一輪推論（讀 A、改 A、改 B……來回約 10 輪）；bash 框架通常先用 `ripgrep` 精準搜尋，再執行一支行內 Python 腳本，批次完成所有檔案修改與 Git 操作，約 2 輪結束。

### bash-only 的優勢要靠模型能力才會出現

![[harness-02-chaining-filesystem.svg]]

**強模型會串接指令。** DeepMind 比較了半年前的 Gemini 3.5 Flash 與最新的 Gemini 4 Carbon：

| 模型 | 每次 bash 呼叫串接的指令數 |
|---|---|
| Gemini 3.5 Flash | 1.3–1.8 個 |
| Gemini 4 Carbon | 2.2–3.7 個，甚至直接寫行內 Python 腳本，一個 Turn 做完所有修改 |

舊模型串得少，所以當時看不出 bash-only 的優勢。==同一個框架設計，換了模型之後結論可能完全不同。==

**檔案系統就是記憶體。** 模型有獨立的 Subshell，加上非同步執行參數（長任務自動轉到背景，回傳檔案句柄），就能自己讀寫日誌，甚至透過 CLI 呼叫自己來充當 Sub-agent。開發者不需要另外寫專屬的「規劃工具」或「記憶體管理工具」。

> [!failure] 只看準確率的評測盲點
> 只看 Accuracy，就不會發現精心設計的複雜框架正讓你多付 2 倍的帳單。講者預期 2027 年的競爭重點會是「解決同一個任務需要多少 Token」。

## 二、從 bash 到 Code Mode

Factory 在打造企業級軟體工廠時得到相同的結論。長程 Agent（Long-horizon Agents）動輒執行上千回合，多餘的推論請求、冗長的工具回傳、Prompt Cache Miss，都會在長回合中被放大。

Factory 因此把底層架構改成程式化工具呼叫（Programmatic Tool Calling），也就是 Code Mode：

1. 模型不再一次呼叫一個 API、等結果、再呼叫下一個。
2. 模型直接寫一段 TypeScript 或 Python，在沙盒中批次執行所有工具呼叫。
3. 程式內先過濾資料，只把模型真正需要的結果 print 出來。

![[harness-03-code-mode-mcp.svg]]

以「把 150 張 Linear 票單從 A 專案移到 B 專案」為例：

| 做法 | 推論請求 | Token 消耗 | 速度 |
|---|---|---|---|
| 傳統工具呼叫 | 30 次 | 約 1,000,000 | — |
| Code Mode | 1 支腳本 | 約 60,000 | 快數十倍 |

### Code Mode ＋ 結構化 MCP

DeepMind 預測下一階段的主流是 ==Code Mode 搭配結構化 MCP（Model Context Protocol）==。直接執行 bash 指令較難監控；改成讓模型用 TypeScript／Python 呼叫回傳結構化資料的 MCP Server，可以保留單回合多動作的效率，同時讓安全代理層（Security Proxy）更容易攔截與審計每一個動作。

| 執行方式 | 效率 | 可監控性 |
|---|---|---|
| 逐次工具呼叫 | 低：每個動作一輪推論 | 高：每個呼叫都是結構化事件 |
| 直接執行 bash | 高 | 低：任意指令難以逐一審查 |
| Code Mode ＋ MCP | 高：一段程式批次執行 | 高：MCP 呼叫可經由 Security Proxy 審計 |

## 三、Skill 瘦身：每一行指令都要證明自己有用

除了工具，塞進 Context 的 `AGENTS.md`、規則與 Agent Skills（技能指令包）也有膨脹問題。

講者 Nikolai Petro 分享了一套自動化評估方法：把 Skill 拆成原子知識點（類似 FactScore），比較「載入 Skill」與「不載入 Skill」時模型能否答對，把每一條指令歸到四個象限。

![[harness-04-skill-quadrant.svg]]

| 象限         | 不載入 | 載入  | 處理方式                         |
| ---------- | --- | --- | ---------------------------- |
| ① 模型已知（冗餘） | 正確  | 正確  | 刪除：浪費 Token 與 Context，沒有實質幫助 |
| ② 效能退化（有害） | 正確  | 錯誤  | 立即修復或刪除：指令寫得太差，干擾了模型原有能力     |
| ③ 有效賦能（理想） | 錯誤  | 正確  | 核心保留：真正教會模型新知識或專案專屬規範        |
| ④ 仍未掌握（無效） | 錯誤  | 錯誤  | 重寫指令：表達不夠精確，模型無法吸收           |

實驗還發現，前沿模型對一般概念的泛化理解約 70%，但對精確參數與合約細節的掌握度降到 22%。因此，==好的 Skill 不該教模型「怎麼寫好程式」，而該把篇幅集中在精確的 API 參數、環境變數與專屬業務合約上==。

## 四、遞迴自我改善（RSI）：模型自己改框架

精簡框架、提高評測分數，本身就是一個輸入輸出明確、可以自動驗證的工程任務。那麼這件事也可以交給模型。

Klein 創始工程師 Era 展示了遞迴自我改善（Recursively Self-Improving，RSI）的實際運作。他們在 Terminal Bench 2.1（89 個獨立沙盒任務）上，啟動一個長達 17 小時、完全自動化的爬山（Hill-climbing）循環：

![[harness-05-rsi-terminal-bench.svg]]

1. **平行沙盒評測**：由 Kimi K3 執行 Klein 框架，跑完 89 個任務。
2. **失敗歸類**：找出無窮迴圈、背景程序卡死、檔案索引錯誤等瓶頸。
3. **Meta-Agent 修改框架**：GPT 5.6 Soul 分析失敗軌跡，自主修改 Klein 框架程式碼。
4. **驗證沒有作弊**：排除 Reward Hacking 後進入下一輪。

整個過程沒有人類介入，13 小時後整體表現大幅提升。

### RSI 正在往下層滲透

![[harness-06-rsi-layers.svg]]

| 層級 | 案例 | 結果 |
|---|---|---|
| 應用層：Agent 框架 | Klein 的 Meta-Agent 自主修改框架 | 13 小時後整體表現大幅提升 |
| 推論基礎設施：GPU Kernels | OpenAI 的 GPT 5.6 自動重寫並最佳化生產環境的推論核心 | 端到端推論成本 −20%，Token 生成效率 +15% |
| 實體硬體：韌體 | 把帶鏡頭與麥克風的 AI 硬體接上電腦，讓 Coding Agent 整晚量測端到端延遲 | 自動迭代韌體、語音轉文字模型與工具呼叫邏輯 |

在近期的 GPU Kernel 編寫大賽中，冠軍表示自己沒有手寫過任何一行 GPU Operator，全部由 Agent 群產生。這些案例的共同條件是：==輸入與輸出明確、結果可以自動驗證==。

## 五、三個行動建議

![[harness-07-subtraction-experiment.svg]]

**1. 每次新模型發布，做一次框架減法實驗。** 把為舊模型寫的防呆規則、複雜 DAG 和專用工具拔掉，只給新模型一個 bash 或 Code Mode 沙盒，用同一套評測重跑一次，確認哪些程式碼已經變成拖累。

**2. 把 Token 效率（$/Task）列為核心指標。** 不只看準確率。建立自動化評測，找出讓模型多繞好幾圈的笨重工具與冗餘 Skill。

**3. 往 RSI 循環靠攏。** Klein 講者提醒，許多單純包裝 LLM 的應用，距離被下一代模型淘汰只差一次模型發布。把精力放在會隨模型變強而受益、甚至能推動模型自我改進的領域：高品質評測環境、資料管線、推論加速，以及與真實物理世界互動的系統。

## 速查表

| 做法 | 核心概念 | 關鍵數字 |
|---|---|---|
| 單一 bash 工具 | 給模型通用執行環境，讓它自己組合指令 | $/Task 便宜近 2 倍；部分任務省 3 倍 Token |
| 檔案系統當記憶體 | Subshell、非同步執行、CLI 自我呼叫取代專用工具 | Gemini 4 Carbon 每次呼叫串接 2.2–3.7 個指令 |
| Code Mode ＋ MCP | 一段程式批次呼叫工具，資料在沙盒內過濾 | 150 張票單：1,000,000 → 60,000 Tokens |
| Skill 四象限評估 | 每條指令比較載入與不載入的表現 | 一般概念 70%，精確參數 22% |
| 遞迴自我改善 | 模型自己跑評測、改框架、再驗證 | 17 小時無人介入；GPU 推論成本 −20% |

> [!tip] 一句話記住
> 框架是為了補舊模型的不足而寫的。==模型每變強一次，就該重新檢查一次哪些框架程式碼可以刪掉。==

## Sources

- AI Engineer Code Summit 2026 演講：Google DeepMind、Factory、Nikolai Petro、Klein（創始工程師 Era）
- GPU 推論核心案例為講者在演講中引用的 OpenAI GPT 5.6 實例
- 文中數字皆為講者在演講中公布的實測結果，測試條件以各場演講為準

---

上一篇：[[summit-02-system-one|Summit 解讀 02｜System One 決策模型如何重塑軟體架構]]

下一篇：[[summit-04-factory-infra|Summit 解讀 04｜月產萬筆 PR 不翻車：軟體工廠的底層基礎設施]]
