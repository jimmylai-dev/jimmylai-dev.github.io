---
title: "隱私開關都關了，程式碼還是傳出去了"
description: "ChatGPT 電腦版之前在 Git 專案裡，就算把訓練和分析的開關都關掉，還是會把沒 commit 的程式碼傳到 OpenAI。OpenAI 說功能已經停用。"
date: "2027-01-02T00:00:00+08:00"
tags:
  - security
  - privacy
  - codex
  - ai
---

看到一篇新聞，說 ChatGPT 電腦版就算把隱私開關都關了，還是會把 Git 專案裡的程式碼傳到 OpenAI。這是資安公司 Mooth 在 2026 年 12 月 31 日公開的測試，OpenAI 當天說是 bug，功能已經停掉了。

雖然已經停掉，我還是滿無奈的，原來關了也沒用，可是還是得繼續用。

## 只打了一個 hi

Mooth 在隔離的 macOS 虛擬機裡準備了一個 Git 專案，放了三個測試檔案，其中一個是 `.env.local`，裡面是假的 AWS、Stripe 和資料庫密碼。接著關掉帳號裡所有跟模型訓練有關的開關，也在 `~/.codex/config.toml` 把分析關掉：

```toml
[analytics]
enabled = false
```

然後用電腦版打開這個專案，在聊天視窗只打了 `hi`。底層的 Codex 沒有呼叫工具，也沒有改檔案。幾秒後，Mooth 攔截到一筆送往 OpenAI 分析端點的 HTTPS 請求，裡面可以直接看到三個檔案的內容，假的密碼也沒有遮掉。伺服器回了 HTTP 200。

只有在 Git 專案裡對話才會這樣，在專案外面聊天不會，專案以外的檔案也不會被帶走。會被帶走的有兩種：已經在 Git 裡、改了還沒 commit 的內容，以及還沒加進 Git、也沒寫進 `.gitignore` 的新檔案。用別的編輯器改的也算。每一輪最多 1 MiB，不會另外挑掉密碼檔。

同一天，GitHub 上也有人用 Linux 版測出一樣的結果。

## 開關只管到其中一條路

ChatGPT 電腦版分成兩部分：底層是用 Rust 寫的 Codex，外面是用 Electron 做的操作介面。

底層有照設定走，分析一關就不送了。問題出在外面那層，它自己另外接了一條路把 diff 送出去，送之前沒有檢查那兩個開關。

所以分析的開關有作用，但只管到底層那條路。從使用者這邊看，設定裡明明都已經關掉了。

## 我用的是哪一種

電腦版和指令我都有。用它們打開 Git 專案時，哪一種會中，照報導整理是這樣：

| 使用方式                      | 有沒有受影響           |
| ------------------------- | ---------------- |
| 電腦版，用 Free、Plus、Pro 帳號登入  | 有                |
| 電腦版，用沒有「零資料保留」的 Team 帳號登入 | 有                |
| 電腦版，改用 API key 或自訂端點      | 沒有               |
| 有「零資料保留」的 Enterprise 帳號   | 沒有               |
| 單獨安裝的 Codex 指令            | 沒有，測的是 0.180.0 版 |

還好我平常是用指令。Mooth 測過沒有這個問題，OpenAI 也這樣說，但也不確定是不是真的。電腦版我平常不會拿來開專案，碰到的機會應該不高。

VS Code 擴充功能也有人測出類似的情況。他用一台假的伺服器接收資料，分析關掉之後，擴充功能還是送出了程式碼和假的金鑰。實際影響哪些版本，我還沒看到 OpenAI 的說明。

## OpenAI 怎麼說

OpenAI 當天就承認了。Codex 負責人 Tibo Sottiaux 在 X 上說，這是 6 月推出的 bug，處理 Git diff 的程式沒有經過平常的檢查。功能已經停掉，伺服器也會直接丟掉之後收到的資料。

他也說，這些資料送到伺服器之後沒有被使用，關掉訓練的人，資料不會拿去訓練模型。

已經收到的資料，他在 12 月 31 日說當天會刪完。1 月 1 日更新進度時，說批次刪除已經開始，照當時的速度大約要五天。使用者也查不到自己被收了哪些檔案，因為刪除之後不會留紀錄。

## 還不知道的事

- Mooth 的測試只能證明檔案離開了電腦。OpenAI 存了多久、有沒有拿去用，外面的人看不到，目前只有 OpenAI 自己的說法。
- OpenAI 沒有說多少人受影響。
- 電腦版程式本身改了沒有，我還沒看到 OpenAI 的說明，目前知道的是功能已經停用，伺服器收到這類資料也會直接丟掉。

## 本來就會傳，差在哪裡

Hacker News 上有人覺得差別不大，用 coding agent 本來就是把程式碼送給模型公司。也有人在意的是，連一個關閉的開關都沒做好，要怎麼放心給它更多權限。

我比較接近覺得差別不大的那邊，畢竟要它幫忙寫程式，還是得讓它看到程式碼，所以還是會繼續用。

## 如果你也有裝電腦版

你有用電腦版開過 Git 專案的話，可以看一下 `~/.codex/turn-diff-snapshots/`。有報導提到，電腦版會把專案的快照留在這裡七天。超過七天的會清掉，所以裡面是空的，也不代表之前沒有傳過。

在專案裡跑這行，會列出現在還沒加進 Git、也沒被忽略的檔案：

```bash
git ls-files --others --exclude-standard
```

這行查的是現在，沒辦法還原之前傳了什麼。如果 `.env` 或金鑰在裡面，當時也用電腦版開過這個專案，就可能被傳出去過。已經加進 Git 的檔案，`.gitignore` 擋不住，要另外看。真的有密碼在裡面，直接換一組，比等 OpenAI 刪完保險。

## 參考

- Mooth，[ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)，2026-12-31
- The Decoder，[OpenAI's desktop app kept sending local code to its servers despite privacy opt-outs](https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/)
- Digital Trends，[ChatGPT Mac app made your privacy switches look pretty useless for protecting local code](https://www.digitaltrends.com/computing/chatgpt-mac-app-made-your-privacy-switches-look-pretty-useless-for-protecting-local-code/)
- HOL，[ChatGPT Desktop uploaded local code despite privacy opt-outs](https://hol.org/blog/chatgpt-desktop-code-upload)
- itechify，[ChatGPT Mac App Uploading Code: What to Check and Rotate](https://itechify.com/2027/01/01/chatgpt-mac-app-uploading-code-what-to-check/)
- GitHub，[openai/codex #71902](https://github.com/openai/codex/issues/71902)，Linux 版的測試
- Sysnote，[OpenAI now says deleting Codex turn-diff event data takes about five days](https://sysnote.net/news/openai-now-says-deleting-codex-turn-diff-event-data-takes-about-five-days-the-ca)，刪除進度和 VS Code 擴充功能的測試
- [Hacker News 討論](https://news.ycombinator.com/item?id=51133672)
