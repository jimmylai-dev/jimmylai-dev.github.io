---
title: "ai-team-state：讓多個 coding agent 分工開發"
description: "agent 說做完了不算數：用乾淨複本重跑驗證、版本 hash 比對、唯讀 review 和教訓回流，讓 Codex、Claude Code、Antigravity 在 tmux 裡分工。"
date: "2026-12-09"
tags:
  - ai-agent
  - claude-code
  - codex
  - antigravity
  - tmux
---

這一個月我在做一個小框架 [ai-team-state](https://github.com/jimmylai-dev/ai-team-state)，讓好幾個 coding agent（Codex、Claude Code、Antigravity）在 tmux 裡分工開發。到 12 月 11 日，它在三個個人專案上結案了 41 個任務，跑了 55 次 review。其中一個專案就是這個部落格，首頁、頁首和文章下面的留言區都是 agent 分工做的。

LinkedIn 那篇只放得下重點，這篇補上流程細節和踩過的坑。

## 一開始碰到的問題

一開始我只是同時開幾個 agent，很快就碰到三種狀況：

1. agent 回報做完了，結果編譯不過。
2. reviewer 看的程式碼，跟最後交出來的不是同一版。
3. 需求沒寫清楚的地方，agent 會自己猜一個業務規則。

這三個問題都出在同一件事上：我只能相信 agent 自己的回報。所以後來的設計，大部分是在補上不用相信它也能確認的方法。

## 角色和檔案

![ai-team-state 流程圖](ai-team-flow.png)

框架裡有四種角色：

- **lead**：一個 Claude Code，負責拆任務、派工、彙整結果、回報給我。它不寫專案的程式。
- **開發 agent**（`<proj>-rd`）：每個專案一個，引擎可以選 Codex、Claude Code 或 Antigravity，只改自己負責的專案。
- **review-rd**：唯讀審查，每次 review 都開一個新的。
- **logic-rd**：選用的唯讀查核，lead 需要追程式邏輯時才派，只回答問題並附上 `檔案:行號`，不判定通過與否。

角色之間不靠對話溝通，全部透過檔案。每種檔案誰寫、誰讀都先定好：

| 檔案 | 誰寫 | 誰讀 |
|---|---|---|
| 任務書 `tasks/<proj>-<slug>.md` | lead | 開發 agent |
| 交件報告 `handoff/<proj>-rd-<slug>.md` | 開發 agent | review-rd、lead |
| 驗證報告 `handoff/verify-…` | `bin/verify` | 所有人 |
| 審查報告 `handoff/review-…` | `bin/review` | lead、開發 agent |
| `EVENTS.log` | 所有人，只能追加 | lead 用 `bin/watch` 監看 |

`EVENTS.log` 一行一個事件，長這樣：

```
2026-01-01 14:32:05 DONE api-rd api login-timeout handoff/api-rd-login-timeout.md 新增逾時設定，已編譯與測試通過 fp=3f2a9c01be47
2026-01-01 14:40:12 DONE verify api login-timeout handoff/verify-api-login-timeout.md PASS exit=0 fp=3f2a9c01be47
2026-01-01 15:10:41 DONE review-rd api login-timeout handoff/review-api-login-timeout.md FAIL 1 Blocker 0 Major 2 Minor fp=3f2a9c01be47
```

lead 在背景跑 `bin/watch`，看到 DONE 或 BLOCKED 就接手下一步。`bin/watch` 早期有個 bug：它在啟動時才記住讀到第幾行，lead 處理事件的那段空檔裡寫進來的 DONE 會被漏掉。後來把讀取位置存成檔案，回報完事件才往前推。

## 交件不算數，要重跑

開發 agent 交件時寫的「測試通過」，在流程裡只當作它自己的說法。lead 收到 DONE 之後，先跑 `bin/verify`：把交件的工作區複製到暫存目錄，在乾淨的複本上重跑這個專案的驗證腳本（編譯加測試）。

驗證腳本放在 agent 也寫得到的資料夾，所以多了一道保護：腳本要先由我讀過，用 `bin/verify <proj> --approve` 把 hash 登記在 agent 寫不到的地方。腳本被改過，`bin/verify` 就拒跑。不然 agent 只要把測試從腳本裡拿掉，就能讓驗證永遠通過。

verify 失敗而且是程式的問題，直接退回開發 agent，不浪費一次 review。

## 版本 hash 對得上才能結案

第二個問題（review 看的不是最後那一版）用版本 hash 解決。開發 agent 寫 DONE 時，`bin/event` 會自動算一個 12 碼的工作區指紋，來源是目前的 HEAD、相對派工基準的 diff，以及未追蹤的檔案。verify 和 review 開跑前後也各算一次，寫在自己的事件裡。

結案前要跑 `bin/fingerprint`，比對目前工作區、DONE、verify、review 四個地方的 hash，全部一致才會印 `OK`。只要有人在中間動過檔案，hash 就對不上，要從 DONE 重來一輪。

這條規則一度跟另一條規則打架。框架早期寫過一條捷徑：「如果只改註解或測試強度，lead 看過 diff 就好，不用重跑 review」。加了 hash 比對之後，照這條捷徑做的任務永遠結不了案，因為 review 的 hash 停在修改前。後來我用工具檢查設定檔時才發現這兩條矛盾，最後把捷徑拿掉：就算只改一行註解，也要重新 DONE、verify、review。

另一個例子是 symlink。有一次工作區裡有一個指向資料夾、還沒追蹤的 symlink，指紋算不出來，symlink 改指到別處也偵測不到。後來改成記錄 symlink 指向的路徑。

## review 唯讀，而且每次都是新的

review-rd 預設用 `codex exec -s read-only` 執行。用 Claude Code 或 Antigravity 時，在 Linux／WSL 上會放進 bubblewrap 做成的唯讀沙箱。它只能讀，報告由 `bin/review` 代為存檔、寫事件。

每輪 review 都開一個新的 agent，不沿用上一輪的對話，上一輪的討論不會影響這一輪的判斷。

review 的意見分兩類處理：

- 缺測試、註解不清、命名、資源沒釋放這類問題，不管嚴重程度，直接退回同一個開發 agent 修。
- 牽涉邏輯或業務規則的問題，回到 lead。lead 判斷不了，就來問我。

這個分法處理的是第三個問題。agent 猜錯業務規則時，讓另一個 agent 來判斷誰對沒有意義，兩邊都是猜的。這種問題只能由人決定。

## 程式碼對了，還要逐項驗收

版本 hash 一致、review 也 PASS，只能說明程式碼沒問題。任務書要的每一項有沒有做到、誰確認過，原本沒有人追。最容易漏的是只有我能驗的項目，例如瀏覽器上的畫面，任務一結案就沒人記得。

任務書本身也會跟不上。做這個部落格的首頁大頭照時，我中途改了裁切方式，lead 只寫在退回給開發 agent 的說明檔裡，任務書還是舊的參考值。reviewer 照任務書審，查不到新的要求。

所以任務書的「目標」那一節多了一份驗收清單，由 lead 派工時寫好：

| # | 驗收項目與預期結果 | 誰驗 | 證據 | 結果 |
|---|---|---|---|---|
| 1 | token 逾時 30 分鐘後呼叫 `refreshToken()` 回傳新 token | verify | 單元測試，看 verify 報告 | |
| 2 | 逾時前呼叫不換 token | review | diff 與測試 | |
| 3 | 登入頁在 375px 寬的手機畫面不跑版 | 使用者 | 我在瀏覽器確認 | |

目標裡的每個要求都要對應到至少一項，而且要寫得出預期結果。寫不出來，代表需求還不清楚，lead 要先來問我。「誰驗」盡量填 verify，能用測試證明的就不要留給人看；只有真實的瀏覽器畫面、連不到的外部系統這類東西才填「使用者」。

開發 agent 的交件報告和 review 報告都要逐項對照這份清單。漏列項目，或寫了「做到」但 diff 裡沒做到，都算 Major。

![結案前的逐項驗收](ai-team-accept-flow.png)

`bin/fingerprint` 印出 `OK` 之後，lead 還要自己逐項驗收：打開每一項的證據，確認做出來的東西真的解決了原本的問題，再在結果欄填 ✅、❌ 或 ⏳。有 ❌ 就退回開發 agent。只剩 ⏳ 的時候，任務停在「待使用者驗收」，lead 列出我要做的驗證步驟和預期結果，等我確認了才結案。

派工後我改了要求，lead 要回頭改驗收清單，在那一項註明哪天補記。這樣 reviewer 拿到的才是新的標準。

## 教訓要變成規則

每個任務結案時，lead 要把交件報告裡的「教訓」和 review 抓到的 Blocker、Major 整理成一行，寫進 `LESSONS.md`，同時決定它的去向。去向有先後順序，越前面越好：

1. 專案的「硬規範」。這份文件同時是 review-rd 的檢查清單，寫進去之後每次 review 都會查。
2. 專案的「不准做」清單。
3. 任務書範本或 lead 的流程文件。
4. 修改 `bin/` 腳本，讓這件事不可能再發生。

還有一條規則：同一條教訓第二次出現，代表上次的去向沒用，要換一個更前面的去向，或改成腳本直接擋。

最有感的例子是 tmux 浮動視窗的概念驗證。這個任務 review 跑了 9 輪才過：背景程式每秒對 tmux 下指令，會洗掉訊息紀錄；查詢類指令會觸發使用者自己設定的 hook，review 連續 5 輪才把這類問題挖完。任務書假設 tmux 支援某個參數，實際上 tmux 3.8 沒有。每一個坑都寫成了那個專案的硬規範或開工前必讀，之後的任務，review 一開始就會檢查。

也有改成腳本的例子。macOS 內建的 bash 3.2 會把緊接在 `$var` 後面的全形字元當成變數名的一部分，例如 `$verify（` 會被讀成另一個變數，`bin/watch` 因此當掉。這種錯寫在規則裡也很容易忘記，所以我加了 `bin/lint` 專門檢查，每次改完 `bin/` 都跑一次。

還有一次出錯的是 lead 自己。它在開發 agent 交件之後、review 之前，改了任務相關的檔案。reviewer 發現交件說明跟檔案對不上，判了 FAIL，後來才確認是 lead 改的。這件事記成 lead 自己的一條教訓：從交件到 review 結束，不動任務相關的檔案。

## 還沒解決的事

- 指紋涵蓋整個工作區。我自己在 verify 或 review 期間改了專案，也會被擋下來。
- 開發 agent 在 DONE 之後其實還改得動檔案，指紋只能在下一步比對時抓到，抓到就整輪重來。
- `bin/watch` 靠比對 tmux 畫面上的文字判斷 agent 是在工作還是在等核准。Codex 改一下介面文字，判斷就會出錯。
- 驗收清單是 12 月 10 日才加的，還沒在任務上跑過。要等跑過幾個任務，才知道清單好不好寫。

我正在考慮讓每個任務開一個獨立的 git worktree 和分支，指紋直接用 commit hash，同一個專案也能同時跑好幾個任務。這是目前改動最大的一項，還沒動手。

## 參考

部分做法參考了 Garry Tan 的 [gstack](https://github.com/garrytan/gstack)，例如交件契約、教訓回流，以及「不能自己認證自己」的原則。這個框架的 agent 不 commit 也不開 PR，所以 gstack 的 merge train 和版本戳記沒有照搬。

程式碼在 GitHub：<https://github.com/jimmylai-dev/ai-team-state>。如果你也在用多個 agent 開發，歡迎拿去改。
