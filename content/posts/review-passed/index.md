---
title: "審查通過了，有人看懂嗎"
description: "Linux 上的小程式 Anacron 被放了後門，大約一年才被發現，而那段程式碼當時有人看過。這讓我想到自己開發時，也有過 AI 問我要怎麼做，我直接選全部按照建議。"
date: "2026-12-31T14:00:00+08:00"
tags:
  - security
  - code-review
  - ai
---

最近看到一個案子，有個後門藏在 Linux 上一個叫 Anacron 的小程式裡，待了大約一年才被發現。我最在意的是，那段程式碼當時有人看過。

![一份全部打勾、蓋了「已審查」的清單，其中一行是附了長串亂碼的錯誤訊息](review-passed.png)

## 一個聽起來很合理的建議

Anacron 會補做電腦關機時錯過的排程工作，通常用 root 權限執行。

2025 年 11 月，有人向 Debian 提了一個建議：萬一排程要跑的檔案被人偷換了，Anacron 應該要看得出來。聽起來很有安全意識，提的人連程式碼都寫好了。12 月，這段修改跟著 2.3-46 版送了出去。

新功能是真的，後門也混在裡面。

## 藏在錯誤訊息裡

新功能會檢查檔案的雜湊值，所以多了一句「雜湊格式不對」的錯誤訊息，教使用者怎麼產生正確的值，後面還附了一長串範例：

```c
"%s: invalid hash information on line %d, skipping. Use -H to generate:\n"
  "$ anacron -H /usr/sbin/anacron\n"
  "Hash for anacrontab:\n"
  "AAAAAAABKCDX8ts7Ik86X-Q2..."  // 後面省略
```

那串範例裡藏了一個 SHA-256 雜湊值。程式會先看 `/tmp` 底下有沒有特定檔名、大小剛好 4 KB 的檔案，有的話才把雜湊值解出來，跟檔案內容比對。比對成功，就把檔案內容當成指令，用 root 權限執行，而且 Anacron 自己的 log 不會列出這件工作。

所以要用這個後門，得先有辦法在那台電腦上放檔案，也要知道檔案裡該寫什麼。

2026 年 12 月 23 日，Google 的資安人員通知 Debian，說他們檢查套件時發現了這個後門。檔案裡原本要放什麼，Google 也不知道。報告沒有提到有人受害，不過這不代表沒有人用過。

## 有人看過，還是沒擋下來

資安開發者 Matthew Garrett 寫了一篇文章談這件事。他說這段程式碼合併前有另一個人審過，但後門藏得很怪，審的人不一定看得出來，不該怪維護的人。

他也不覺得規定多找幾個人審就行得通。光是要讓每個套件的每次修改都有兩個人看過，人手就不夠了。

## 我也選過「全部按照建議」

我不是覺得對方沒認真看，只是這件事讓我想到自己。

我自己用 AI 開發的時候，它會列出幾個問題要我決定，每一題都附上它的建議。我也有過沒有一題一題看，就直接選全部按照建議。看起來每一題都是我決定的，其實我只是同意了它的建議。

Anacron 是對方刻意藏起來，認真看也不一定看得出來。我那次是根本沒仔細看。可是從外面看，兩種都是「通過」。

所以現在看到「已審查」，我會多想一下：是有人看懂了，還是像我那樣，只是按了通過？

## 認知債和意圖債

Margaret-Anne Storey 有一篇論文，裡面有兩個詞剛好可以講這件事。她說 AI 寫程式的速度比團隊看懂的速度快，除了技術債，還會多欠兩種債：

- 認知債（cognitive debt）：團隊對系統的共同理解慢慢流失，之後要改就越來越沒把握。
- 意圖債（intent debt）：為什麼這樣做、目標和限制是什麼，沒有寫下來，後面接手的人和 AI 都看不到。

論文講的是整個團隊，我借來看自己那次全部按照建議，兩種都欠了一點。沒有一題一題看，所以我不清楚自己同意了什麼，每次都這樣的話，認知債就會越欠越多。我也沒有寫下為什麼這樣選，之後有人問起，大概只能回答「因為 AI 建議」，這是意圖債。

Anacron 這個案子跟意圖債也有一點像。放後門的人當然不會寫出真正的目的，但 Garrett 說，外人看得到那個建議底下的討論，看不到是什麼對話促成了這次修改。我不知道維護的人手上有沒有其他紀錄，只是程式碼都公開了，外面的人還是查不到完整的經過。

## 那交給 AI 審呢

Garrett 事後把同一段修改拿給一個中階的模型看，它馬上說可疑。他又把編譯好的執行檔拿給同一家最低階的模型，沒有給原始碼，它也找到了後門。

不過這只是他事後自己做的測試，測的時候已經知道裡面有後門，文章裡也沒寫他怎麼問模型。他自己也說，因為他任職的公司，大家對他提出用 AI 來找後門有疑慮很合理。

我自己開發時也會讓另一個 AI 審，但不會因此覺得交給 AI 審就夠了。哪些一定要自己看，還是得先想清楚。

## 如果你也用 Linux

Debian 穩定版和 Ubuntu LTS 都不受影響。有問題的是 Anacron 2.3-46 到 2.3-53，會碰到的主要是 Ubuntu 26.10、Kali，還有 Debian 的 testing 和 unstable，這幾個都已經有修正版。用這些版本改出來的其他 Linux 要另外查。

可以用 `dpkg -l anacron` 看版本。Debian testing 和 unstable 的修正版是 `2.3-53.1`。Ubuntu 26.10 的修正版是 `2.3-50ubuntu1.1`，看起來還在有問題的範圍裡，所以版本號要看到最後面，沒有 `.1` 的 `2.3-50ubuntu1` 才是有問題的。

## 參考

- Google Security，[backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12)，2026-12-24
- Matthew Garrett，[Anacron was backdoored, what now](https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/)，2026-12-24
- Margaret-Anne Storey，[From Technical Debt to Cognitive and Intent Debt](https://arxiv.org/abs/2603.22106)，2026-03-23
- Tenable，[CVE-2026-159651 FAQ](https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor)
- [Debian](https://security-tracker.debian.org/tracker/CVE-2026-159651) 和 [Ubuntu](https://ubuntu.com/security/CVE-2026-159651) 的修正狀態
