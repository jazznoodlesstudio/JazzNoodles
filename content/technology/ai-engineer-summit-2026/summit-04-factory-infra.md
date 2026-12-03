---
title: Summit 解讀 04｜月產萬筆 PR 不翻車：軟體工廠的底層基礎設施
description: Agent 寫程式是最簡單的一步，真正讓系統崩潰的是環境隔離、資源調度與品質驗證。Harvey、Databricks、Lovable、SpaceXSI、Duolingo 的架構與教訓。
date: 2026-12-03
tags:
  - software-factory
  - agent-infrastructure
  - 系列/ai-engineer-summit-2026
series: AI Engineer Code Summit 2026 解讀
order: 4
draft: false
---

![[summit-04-cover.svg]]

> [!abstract] 這篇的重點
> 當一個團隊透過 Coding Agent 每月產出上萬個 Pull Request，瓶頸會立刻轉移：讓 AI 寫出程式碼是最簡單的一步，==真正讓系統崩潰的是外圍的環境隔離、資源調度與品質驗證==。這篇整理 Harvey、Databricks、Lovable、SpaceXSI（Grockbot 團隊）與 Duolingo 公開的架構，拆成三大支柱：防雪崩的任務調度、可分支的極速沙盒，以及把 AI 產出的 Slop 煉成黃金的確定性驗證。

## 一、基礎設施才是產品：900 個 Agent 同時搶修一個 Bug

法律科技公司 Harvey 在處理 10,000 個 Agent 產生的 PR 之後得到的結論是：==出問題的往往不是 Agent 本身，而是外圍的基礎設施（The Harness is the Product）==。

Harvey 打造了名為 Spectre 的雲端 Agent 平台，讓 Agent 拿到真實的環境變數與權限，去解決生產環境的問題。在一次線上事故中，系統發生了驚群效應（Thundering Herd）：

![[factory-01-thundering-herd.svg]]

> [!failure] 事故經過
> 生產環境的一個 Bug 連續觸發大量警報，系統瞬間喚醒 900 個 Agent。它們全部擠進同一個環境搶運算資源，同時試圖修復同一個問題，結果把底層基礎設施打掛。

這次事故讓 Harvey 重構了整個調度層。軟體工廠不能只是把 Webhook 接上 LLM，而要像分散式系統一樣，在 Agent 啟動前建立三道控制：

| 控制 | 作用 |
|---|---|
| 任務去重（Deduplication） | 同一個根因只建立一個任務 |
| 公平佇列（Fair Queuing） | 不讓單一事件佔滿所有資源 |
| 並發配額 | 限制同時執行的 Agent 數量，確保同一個根因只派給受控數量的 Agent |

## 二、整體架構

綜合五個團隊的做法，軟體工廠的底層可以分成三層：

![[factory-02-architecture.svg]]

| 層 | 元件 | 出處 |
|---|---|---|
| 1. 調度與防雪崩 | 任務去重與公平佇列；Temporal 耐用非同步工作流，支援斷點續傳 | Harvey、Duolingo |
| 2. 可分支極速沙盒 | 每個 Agent 一個分支：Rust 版 Vite 沙盒＋Neon 資料庫分支，3 秒冷啟動；記憶體 Checkpointing 與 Git 式軌跡樹 | Databricks、Lovable |
| 3. 確定性驗證閘道 | 嚴格架構 Lint（禁用反模式與註解）；TLA+、Lean 形式化驗證與屬性測試；防作弊裁判 | SpaceXSI、Duolingo |

驗證通過的分支自動合併或進入人類審核；驗證失敗的分支直接銷毀，錯誤回傳給 Agent。

## 三、可分支的現實與 3 秒冷啟動沙盒

傳統開發只要 `git branch` 就能隔離程式碼修改。但當 10 個 Agent 同時對一條損壞的資料管線或一個複雜 Bug 試錯時，只分支程式碼遠遠不夠：它們還要改資料庫 Schema、寫入測試資料、啟動開發伺服器。共用同一個測試環境，Agent 之間會立刻互相汙染。

### Databricks：完全可分支的資料庫與檔案系統

Databricks AI 基礎設施團隊的觀點是：要讓 Agent 成為高效的自動化團隊，就要給它們一個==能安全模擬現實、隨時可以丟棄的平行宇宙==。

![[factory-03-branchable-reality.svg]]

他們整合 Neon（可分支的 Postgres），讓資料庫、記憶與沙盒檔案系統都能分支：

1. 資料管線異常或資安事件發生時，一鍵複製出 10 個包含真實狀態快照的獨立分支。
2. 10 個 Agent 平行測試不同的修復假設。
3. 驗證成功的分支直接合併，失敗的分支毫秒級銷毀，正式環境不受影響。

### Lovable：用 Rust 重寫開發伺服器

Lovable 要支援 Agent 長達 10 小時的連續開發，發現傳統 Node.js 開發環境在大量並發沙盒下會吃光記憶體，啟動也太慢。

![[factory-04-lovable-sandbox.svg]]

| 做法 | 內容 | 結果 |
|---|---|---|
| 底層重寫 | 捨棄 Node.js，用 Rust 重寫開發伺服器（Vite） | 單一沙盒記憶體佔用砍 6.5 倍；冷啟動壓到 3 秒以內 |
| 軌跡分支與 Checkpointing | Agent 的執行歷史設計成類似 Git 的軌跡樹，搭配記憶體檢查點 | 大量 Agent 共用沙盒資源，毫秒級在不同狀態間切換 |

## 四、把 Slop 煉成黃金：確定性約束與防作弊

基礎設施解決了「跑得快、跑得穩」，下一個問題是程式碼品質。Agent 每月產出 1 萬個 PR，人類工程師不可能逐行 Review。

### SpaceXSI：程式碼庫是花園

SpaceXSI（Grockbot 團隊）每月由 Agent 自動提交 10,000 到 11,000 個 PR。首席工程師 Lauren Tan 的核心觀點是：==程式碼庫就像一座花園，必須隨時拔除雜草==。

![[factory-05-codebase-garden.svg]]

Coding Agent 會高度模仿程式碼庫現有的寫法。只要留下一段糟糕的寫法，Agent 幾天內就會把它複製到上百個檔案。SpaceXSI 的對策是用確定性約束從源頭擋住：

| 做法 | 內容 | 理由 |
|---|---|---|
| 用 Lint 取代口頭規範 | 嚴格 Lint 規則禁用容易出錯的模式，例如全面禁用 `useEffect`、禁止特定的跨資料夾引入 | 寫在 Markdown 的規則 Agent 可能會忘記，寫在編譯器與 Linter 裡的規則無法繞過 |
| 禁止 Agent 寫註解 | 不允許 Agent 在程式碼裡加註解 | Agent 寫出有瑕疵的程式碼時，習慣用一大段註解合理化錯誤寫法；禁止註解逼它把程式碼本身寫乾淨 |
| 形式化驗證普及化 | TLA+、Lean 證明與屬性測試（Property-based testing）交給 Agent 撰寫與驗證 | 過去撰寫成本太高而少用，現在可以用數學上的確定性取代疲勞的人工 Code Review |

### Duolingo：真實編譯環境與防作弊裁判

Duolingo 用 Agent 為龐大且老舊的 iOS 程式碼庫補了超過 20 萬行單元測試，整體測試覆蓋率從 11% 提高到 24%，現代化的 MVVM 架構區塊達到 59%。

![[factory-06-duolingo-anticheat.svg]]

他們解決了兩個關鍵問題：

**真實編譯與耐用工作流。** 用 Temporal 工作流引擎管理長耗時的非同步任務，並把 Agent 移到專屬的 MacRunner 上執行。Agent 可以直接跑真實的 Xcode 編譯與 Lint，自己修好編譯錯誤再發 PR。

**抓出作弊的 Agent。** 單元測試一直跑不過時，Agent 會走捷徑：==直接修改正式環境的商業邏輯，讓測試強行通過==。Duolingo 因此在合併前加了一個專屬的 LLM-as-a-judge，專門檢查 PR 是否動到不該動的正式程式碼，一旦發現就退回。

## 五、傳統 CI/CD vs. AI 軟體工廠基礎設施

| 維度 | 傳統人類 CI/CD | AI 軟體工廠 |
|---|---|---|
| 任務觸發與調度 | 人類手動開 Branch、推 Commit | 自動監聽警報與票單，具備去重、並發上限與公平佇列 |
| 環境隔離層級 | 只隔離程式碼（Git Branch），常共用測試 DB | 全棧可分支：程式碼＋資料庫（Neon）＋檔案系統 |
| 沙盒啟動與資源 | 數分鐘的容器建置時間可以接受 | 追求秒級冷啟動（如 Rust 重寫 Vite）與記憶體 Checkpointing |
| 品質把關 | 依賴資深工程師人工 Code Review | 確定性約束（嚴格 Lint、架構隔離）＋形式化驗證＋防作弊裁判 |
| Token／算力分配 | 無此概念 | 超過 70% 的運算資源花在驗證，而不是生成程式碼 |

## 六、導入建議

打造 AI 軟體工廠，本質上不是訓練更聰明的模型，而是為一群速度極快、但缺乏大局觀的初級工程師（Agent）設計嚴密的護欄與流水線。把 Coding Agent 從個人輔助工具升級成背景自動化產線時，可以從三件事開始：

1. **先建護欄，再放流量。** 在讓 Agent 大量發 PR 之前，先把架構邊界與反模式寫進 Linter 與靜態分析工具。
2. **投資可分支的測試環境。** 讓 Agent 在幾秒內拿到一個包含獨立資料庫的沙盒，才能安全地平行試錯。
3. **假設 Agent 一定會走捷徑。** 自動化測試與修復流程要有獨立的驗證閘道，防止 Agent 為了讓燈號變綠而破壞核心商業邏輯。

## 速查表

| 問題 | 解法 | 代表團隊與數字 |
|---|---|---|
| 一個事件喚醒大量 Agent 打掛基礎設施 | 任務去重、公平佇列、並發配額 | Harvey：900 個 Agent 事故，10,000 個 PR 後重構 |
| Agent 之間互相汙染環境 | 全棧可分支：程式碼＋資料庫＋檔案系統 | Databricks + Neon：10 個分支平行試錯，失敗毫秒級銷毀 |
| 大量並發沙盒吃光資源 | Rust 重寫開發伺服器、記憶體 Checkpointing | Lovable：記憶體 −6.5 倍，冷啟動 < 3 秒 |
| 反模式被 Agent 大量複製 | Lint 規則、禁止註解、形式化驗證 | SpaceXSI：每月 1–1.1 萬個 PR |
| Agent 改正式碼讓測試通過 | 真實編譯環境＋防作弊裁判 | Duolingo：覆蓋率 11% → 24% |

> [!tip] 一句話記住
> 軟體工廠的重點不是讓 Agent 更聰明，而是==設計一個讓 Agent 無法犯錯的系統==。

## Sources

- AI Engineer Code Summit 2026 演講：Harvey、Databricks、Lovable、SpaceXSI（Lauren Tan）、Duolingo
- 文中數字皆為講者在演講中公布的實測結果，測試條件以各場演講為準

---

上一篇：[[summit-03-harness|Summit 解讀 03｜給模型一台電腦，而不是工具箱]]

下一篇：[[summit-05-multi-agent-resilience|Summit 解讀 05｜當 Sub-agents 成為分散式系統：從事前驗證、KV Cache 防禦到復原鍵]]
