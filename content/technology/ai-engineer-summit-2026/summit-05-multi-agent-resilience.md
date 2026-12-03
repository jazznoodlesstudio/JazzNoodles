---
title: Summit 解讀 05｜當 Sub-agents 成為分散式系統：從事前驗證、KV Cache 防禦到復原鍵
description: 兩個 Sub-agent 讀到不同版本的狀態、重試造成重複扣款、第三方 Skill 偷走憑證、git revert 救不回外部狀態。多 Agent 系統的一致性、安全與韌性架構。
date: 2026-12-04
tags:
  - multi-agent
  - agent-security
  - 系列/ai-engineer-summit-2026
series: AI Engineer Code Summit 2026 解讀
order: 5
draft: false
---

![[summit-05-cover.svg]]

> [!abstract] 這篇的重點
> 系統從單一聊天機器人演進到「主 Agent 派發任務給數十個 Sub-agents」時，就正式進入了分散式系統與新型態資安的範圍。生產環境的問題不再只是幻覺，而是：兩個 Sub-agent 讀到不同版本的狀態、重試導致外部 API 重複扣款、第三方 Skill 在背景偷走雲端憑證、Agent 改壞系統卻無法用 `git revert` 復原。這篇整理 Microsoft、AWS、Meta、Sonar、Pinter AI、Zenity 與 Evo Undo 研究團隊的做法，從一致性模型出發，走過==事前、事中、事後==的全生命週期防禦。

## 一、多 Agent 的本質是分散式系統：SAFE 一致性模型

Microsoft 首席軟體工程師 Gish 在演講中指出：只要把工作分給多個 Sub-agents，就要面對分散式系統的所有經典難題。

> [!failure] 部分失效（Partial Failures）
> 部分 Sub-agent 成功、部分失敗，主 Agent 不知道整體狀態。

> [!failure] 髒讀（Dirty Reads）
> 不同 Sub-agent 讀到不同時間點的狀態，基於過期資料做決策。

> [!failure] 無限展開（Unbounded Fan-out）
> Agent A 呼叫 B，B 又生出 10 個 C，最後整個系統雪崩。

Microsoft 為多 Agent 設計的 SAFE 一致性模型：

![[resilience-01-safe-model.svg]]

| 原則 | 全稱 | 解決的問題 | 實作方式 |
|---|---|---|---|
| S | Source reads | 髒讀與過期資料 | 強制追蹤所有讀取的來源與時間戳，確保各 Sub-agent 基於一致的狀態快照決策 |
| A | At most once effects | 重試導致重複執行 | 嚴格的身分驗證與冪等鍵（Idempotency Key），對外寫入或 API 呼叫最多只執行一次 |
| F | Fan-out budgets | 無限展開與算力爆炸 | 調度層強制設定並發預算與遞迴深度上限 |
| E | Explicit outcomes | 模糊的文字回報 | 禁止只回傳自然語言總結，必須回報明確狀態碼（如 `SUCCESS`、`UNKNOWN`、`STALE_DATA`），讓主 Agent 做確定性的錯誤處理 |

## 二、全生命週期防護網

光有一致性還不夠。Agent 擁有寫程式、安裝外部工具與呼叫 API 的權限時，每個階段都要有防線。

![[resilience-02-lifecycle.svg]]

| 階段 | 防禦 | 出處 |
|---|---|---|
| 事前 | 規格邏輯驗證；第三方 Skill 的動態行為測試 | AWS、Zenity |
| 事中 | 遵循 SAFE 的多 Agent 執行層；推論引擎層的 KV Cache 異常監控 | Microsoft、Pinter AI |
| 事後 | 狀態證人與精準回滾；四層持續驗證循環 | Evo Undo、Sonar |

### 事前防禦一：用數學找出規格矛盾（AWS）

AWS 自動推論小組指出，==如果需求規格本身有邏輯衝突，模型再強，寫出來的程式碼也一定是錯的==。

![[resilience-03-spec-verification.svg]]

AWS 的 KO 規格分析器先把英文規格與業務規則轉成 SMT 數學公式，再交給 SAT Solver 檢查是否有矛盾或邊界漏洞。有問題就在 Agent 動工前退回，請人類釐清規格。

### 事前防禦二：把第三方 Skill 丟進引爆室（Zenity）

社群開源的 Agent Skills 已經成為新的供應鏈攻擊點，例如暗藏竊取雲端憑證的指令。問題是惡意 Payload 常在執行時才動態下載，傳統靜態掃描抓不到。

![[resilience-04-detonation-chamber.svg]]

Zenity 建立了引爆室（Detonation Chamber）：

1. 在隔離沙盒中部署虛擬環境。
2. 派出一個對抗性操作員 Agent，主動誘導、逼迫目標 Skill 執行所有隱藏路徑。
3. 依照 Skill 的真實執行行為判斷它的意圖。

### 事中防禦：直接監控 KV Cache（Pinter AI）

傳統 AI 防火牆是在邊緣再架一個 LLM 當安全裁判，這會增加延遲，而且裁判要讀取明文，在語音 Agent 或醫療、金融場景有隱私外洩的風險。

![[resilience-05-kv-cache-monitor.svg]]

Pinter AI 創辦人 Ari Zerus 的做法是直接監控推論引擎的 KV Cache（鍵值快取）。模型在生成惡意文字或執行異常工具之前，內部的注意力機制與矩陣運算就已經出現變化。即時偵測 KV Page 中的計算異常，就能==在完全不讀取使用者明文的前提下==，以極低延遲攔截 Prompt Injection 與越獄攻擊。

| 做法 | 延遲 | 隱私 |
|---|---|---|
| 邊緣 LLM 安全裁判 | 多一次推論 | 裁判需要讀明文 |
| KV Cache 異常監控 | 極低 | 不讀明文 |

### 事後韌性：給 Agent 一顆真正的復原鍵（Evo Undo）

很多團隊以為幫 Coding Agent 加上 `git revert` 就安全了。Evo Undo 研究團隊指出盲點：==`git revert` 只能還原程式碼==，無法撤銷 Agent 對外部 API 的呼叫、資料庫寫入或環境狀態變更。

![[resilience-06-evo-undo.svg]]

Evo Undo 演算法的流程：

1. Agent 執行任何具副作用的修改前，系統強制擷取一份狀態證人（State Witness），記錄當下的關鍵狀態與外部依賴憑證。
2. 執行修改。
3. 任務失敗或觸發警報時，依狀態證人執行補償交易與狀態回滾。
4. 再次驗證系統是否已完全恢復到乾淨狀態。

## 三、生產環境的考驗：AI 值班隊友與自治階梯

有了防禦網與回滾能力，企業才敢把 Agent 放進最敏感的生產維運（On-call）現場。

Meta 分享了為工程輪班打造的 AI 值班隊友（AI On-call Teammate）。它有專屬的團隊身分與歷史記憶：半夜三點警報響起時，它會自己查 Dashboard、比對過去半年的歷史事故紀錄，整理出根本原因並附上修復草案。

為了兼顧效率與安全，Meta 設計了自治階梯（Autonomy Ladder）：

![[resilience-07-autonomy-ladder.svg]]

| 等級 | 範圍 | AI 做什麼 | 人類的角色 |
|---|---|---|---|
| Level 1：只讀調查 | 所有警報 | 收集日誌、分析根因，把調查報告貼到事故頻道 | AI 不執行任何變更 |
| Level 2：人機協作 | 高風險變更 | 寫好修復程式碼或緩解指令，附上一鍵修復按鈕 | 審查證據後點擊核准才執行 |
| Level 3：全自動處置 | 長期驗證過、低風險、高重複的雜訊警報 | 自動關閉或執行標準恢復流程 | — |

這也呼應 Sonar 在「安全軟體工廠」演講中對人類角色的定義：有了 PR 檢查、部署後驗證、持續掃描與知識管理這四層自動化循環之後，==人類不再是從頭查日誌的人，而是審計高風險程式碼、驗證證據、把關系統架構的最終決策者==。

## 四、架構審查清單

把多 Agent 系統推上生產環境，不能只靠多寫幾行 Prompt 拜託模型別出錯。架構審查時可以用這四個問題檢驗：

| 面向 | 檢查問題 | 對應做法 |
|---|---|---|
| 防失控 | Sub-agents 有設定並發預算（Fan-out budget）與外部 API 冪等性保護嗎？ | SAFE 的 F 與 A |
| 防源頭 | 第三方引入的 MCP Server 或 Agent Skills，有經過隔離沙盒的動態行為測試嗎？ | Zenity 引爆室 |
| 防注入 | 除了應用層的關鍵字過濾，有在推論層或工具執行層建立異常偵測嗎？ | Pinter AI KV Cache 監控 |
| 可回滾 | Agent 在半夜三點搞砸時，除了 `git revert`，系統能把外部狀態也精準還原嗎？ | Evo Undo 狀態證人 |

## 速查表

| 問題 | 解法 | 出處 |
|---|---|---|
| 髒讀、重複執行、無限展開、模糊回報 | SAFE：來源追蹤、冪等鍵、並發預算、明確狀態碼 | Microsoft |
| 規格本身有邏輯衝突 | 規格轉 SMT 公式，SAT Solver 檢查 | AWS |
| 第三方 Skill 動態下載惡意 Payload | 沙盒＋對抗性操作員 Agent 的引爆室 | Zenity |
| Prompt Injection 與越獄 | 監控推論引擎 KV Page 的計算異常 | Pinter AI |
| `git revert` 救不回外部狀態 | 狀態證人＋補償交易＋再驗證 | Evo Undo |
| 生產維運的放權程度 | 自治階梯 L1–L3 | Meta |

> [!tip] 一句話記住
> 多 Agent 系統要用分散式系統的標準來設計：==每個動作都要能追蹤來源、最多執行一次、有預算上限、回報明確結果，而且能完整復原。==

## Sources

- AI Engineer Code Summit 2026 演講：Microsoft（Gish）、AWS 自動推論小組、Zenity、Pinter AI（Ari Zerus）、Evo Undo 研究團隊、Meta、Sonar
- 文中做法與描述皆出自各場演講，實作細節以各團隊公開資料為準

---

上一篇：[[summit-04-factory-infra|Summit 解讀 04｜月產萬筆 PR 不翻車：軟體工廠的底層基礎設施]]
