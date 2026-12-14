---
title: "被主管問到之後，我重新整理了 AI 開發架構"
description: "把 ai-team-state 的 tmux 配置畫成圖，對照 Anthropic 的 orchestrator-workers 模式：lead 派工、verify 和 review 把關，以及多 agent 約 15 倍 token 的代價和適合的任務。"
date: "2026-12-14"
tags:
  - ai-agent
  - multi-agent
  - claude-code
  - codex
---

今天主管突然跑來問我平常怎麼用 AI，請我分享一下架構。我手邊沒有架構圖，也沒準備資料，只能口頭講，講到哪算到哪。之後覺得沒講好，所以把筆記補齊，順便對照這個做法原本的出處，整理成這篇。

我用的框架是 [ai-team-state](https://github.com/jimmylai-dev/ai-team-state)，細節寫在 [上一篇](https://jimmylai-dev.github.io/posts/ai-team-state/)。這篇只講它的骨架：orchestrator-workers 模式。

## 這個模式叫什麼

Anthropic 在 2024 年 12 月的 [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) 把它叫做 orchestrator-workers：

> a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results.

也就是一個中央的 LLM 負責拆任務、派給 worker，最後彙整結果。它跟「平行化」的差別是子任務不是事先寫死的，由 orchestrator 看了需求才決定要拆成幾份、派給誰。文章舉的例子剛好是寫程式：一次要改哪些檔案，要看是什麼任務。

這個名字我一開始不知道。最早是看同事示範怎麼用 AI：一個 agent 分派工作給其他 agent，agent 之間甚至會互相對話。我覺得很有趣，想到 tmux 剛好做得到類似的事，就動手做了 ai-team-state，邊做邊查資料，才發現這種做法叫 orchestrator-workers。

做法如下圖：lead 待在自己的 session，開發 agent 放在另一個 session，每個 agent 佔一個 pane，審查時 review-rd 也會在那裡多開一個。

![lead 和開發 agent 分在兩個 tmux session](ai-team-tmux.png)

沒用過 tmux 的話，可以把 session 想成一個房間，pane 是房間裡的座位，每個座位坐一個 agent。`tmux send-keys` 就像走到某個座位前替它打字，所以 lead 不用跟開發 agent 待在同一個房間，也能把工作交過去。開發 agent 做完就在 `EVENTS.log` 寫一行 DONE，像在公布欄貼紙條，lead 那邊的 `bin/watch` 看到新的一行，就接手下一步。

## 對到我的架構

![左邊是 Anthropic 的 orchestrator-workers，右邊是 ai-team-state](orchestrator-compare.png)

左邊是 Anthropic 文章裡的模式，右邊是我的。骨架一樣：一個 orchestrator 拆任務、派給 worker，最後再彙整結果。差別在 worker 怎麼分。Anthropic 是把同一個任務拆成幾份，讓好幾個 worker 同時做；我是一個專案只派一個開發 agent，lead 再依需要派不同角色的 worker：review-rd 審查，logic-rd 在 lead 需要追程式邏輯時回答問題。黃色的兩格是我多加的，開發 agent 交件之後要先過 verify 和 review，沒過就退回去重做。

Anthropic 同一篇文章還有一個 evaluator-optimizer 模式：一個 LLM 產出，另一個評估並給回饋，來回修到過關。我的 review 退回開發 agent 修，就是這一段。所以準確地說，ai-team-state 是 orchestrator-workers 外面再套一層 evaluator-optimizer。

## 帶來的好處

### 不用相信 agent 的自我回報

一開始我只同時開幾個 agent，最常碰到的是 agent 說做完了，結果編譯不過。

拆成 orchestrator 和 worker 之後，開發 agent 說的「做完」只是交件，lead 要檢查過才算數。開發 agent 交件後，lead 先跑 `bin/verify` 在乾淨的複本上重跑測試，再交給唯讀的 review。交件、verify、review 三邊的版本 hash 都對得上才能結案。派工的人和做事的人分開了，中間才有地方放這些檢查。

### 混用不同模型，讓它們互相討論

worker 用什麼引擎，lead 派工時決定。常見的組合是一個引擎寫，另一個引擎審。review 的意見寫成報告退回給開發 agent，開發 agent 修完再交，等於兩個模型透過檔案來回討論，一直到 review 通過。

我的想法是，不同模型的盲點不太一樣，同一個模型審自己寫的東西，比較容易看不出問題。不過討論也有上限：牽涉業務規則的爭議，兩邊其實都是猜的，這時候 review 會把問題交回 lead，lead 判斷不了就來問我。

## 代價和適合的任務

Anthropic 在 2025 年 6 月的 [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) 寫了他們研究功能的數字：用 Opus 4 當 lead、Sonnet 4 當 subagent，在內部評測上比單一 Opus 4 好 90.2%。代價是 token：

> multi-agent systems use about 15× more tokens than chats

一般 agent 大約是聊天的 4 倍，多 agent 大約 15 倍，這個數字我之前不知道。所以這個模式不是什麼任務都划算，照 Anthropic 這兩篇文章的說法，適合的情況有這些：

- 事先說不準要拆成哪些子任務的工作。Anthropic 舉的例子是一次改很多檔案的程式修改，要改哪些檔案得看任務。
- 能平行做的工作。他們的 lead 一次派 3 到 5 個 subagent 同時查，複雜查詢的研究時間最多縮短 90%。
- 資訊量大到一個 context 裝不下，或要用到很多工具的工作。每個 worker 有自己的 context，不用全部塞進同一個。
- 值得多花 token 換品質的任務。

不適合的情況：

- 簡單的查詢。一個 agent 呼叫 3 到 10 次工具就夠了，他們早期還出過簡單問題也派出 50 個 subagent 的錯。
- 每個 agent 都要看同一份 context、彼此依賴很多的工作。

寫程式介於兩者中間。同一個專案的修改常常互相牽動，能真正平行的部分比研究少。ai-team-state 也是一個專案同時只有一個開發 agent（框架用專案鎖擋住），平行發生在不同專案之間。我自己沒有算過 ai-team-state 用了多少 token，這部分還沒辦法給數字；我的推論是，任務小到一個 agent 就做得完的時候，直接叫一個 agent 做比較划算。

成本也不只 token。派工要寫清楚，Anthropic 建議每個 subagent 都要拿到目標、輸出格式、可用的工具和來源，以及任務邊界，不然會重複做同一件事。我的任務書同樣規定每一欄都要填，沒填的地方 agent 會自己發明。流程本身還要維護：驗證腳本要我讀過才能用，版本 hash 要比對，`bin/watch` 出過漏接事件的 bug。

## 好的模式值得學

這篇講到的不少做法都不是我發明的。orchestrator-workers 來自 Anthropic 的整理，交件契約和「不能自己認證自己」參考了 Garry Tan 的 [gstack](https://github.com/garrytan/gstack)。

我覺得好的模式值得學，不要因為不是自己想出來的就看不起它。我是先看同事示範，再邊做 ai-team-state 邊查資料，才找到這個名字。回頭讀 Anthropic 的文章，拿裡面講的分工對照自己踩過的坑，像是 agent 回報不實、review 看錯版本，很多地方都對得上。光讀文章只會知道名字，自己實作一遍，才知道每一道檢查是為了什麼，這個模式也才算變成自己的。

如果你也在用 AI 開發，或想開始試多 agent，歡迎來找我聊，或直接拿 [ai-team-state](https://github.com/jimmylai-dev/ai-team-state) 去改。下次再被問到，我應該能直接把這兩張圖拿出來了。

## 參考

- Anthropic，[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)，2024-12-19
- Anthropic，[How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)，2025-06-13
- [ai-team-state：讓多個 coding agent 分工開發](https://jimmylai-dev.github.io/posts/ai-team-state/)
