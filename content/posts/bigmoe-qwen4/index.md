---
title: "用 BigMoeOnEdge 在 MacBook Pro M3 Pro 跑 Qwen4"
description: "上一篇說 36 GB 的 Mac 放不下 Qwen4，朋友建議我改用 BigMoeOnEdge。這篇記錄在 M3 Pro 上接 OpenCode 跑 Qwen4 35B：首字從 97 秒降到 10.6 秒，規劃器卻選了 CPU，還有 OpenCode 第一句就觸發壓縮。"
date: "2026-12-14T00:00:00+08:00"
tags:
  - local-ai
  - llama-cpp
  - moe
  - opencode
  - benchmark
---

[RSS Sentinel](https://jimmylai-dev.github.io/posts/rss-sentinel/) 那篇剛發完沒多久，我跟朋友分享用本機 Ollama 跑 RSS 研究 Agent 的心得，講到換成比較新的 `qwen3.8:27b` 之後，報告是比較穩，但平均要等 129 秒，比原本的 76 秒多了快一倍。朋友建議我改用現在最潮的 BigMoeOnEdge 跑 Qwen4。

那篇比較模型時我也寫到，本來想試最新的 Qwen4，但目前開放下載的只有 `qwen4:35b-a3b`，最小的版本也要 36 GB，我的 36 GB Mac 放不下。所以當天我就照朋友的建議試了一輪。

## BigMoeOnEdge 是什麼

一般在本機跑模型，整個模型都要塞進記憶體。Ollama 也是這樣，所以 36 GB 的 Mac 跑不動 36 GB 的模型。

[BigMoeOnEdge](https://github.com/Helldez/BigMoeOnEdge) 專門跑一種叫 MoE（Mixture-of-Experts，混合專家）的模型。MoE 模型裡面有很多個「專家」，每產生一個 token（大約一個字），會由一個分派員（router）挑其中幾個出來做事。Qwen4-35B-A3B 就是這種模型，總共 350 億個參數（模型裡存的數字，大致代表模型的大小），名字裡的 A3B 是說每次只會用到大約 30 億個。

BigMoeOnEdge 就是利用這點。可以想成一間圖書館：整套書（完整模型）留在書庫，也就是 SSD；最常翻的幾本放在桌上，也就是記憶體；要用到別本再去書庫拿。去書庫拿書比較慢，但換來的是能跑比記憶體還大的模型，如下圖。

![MoE 模型的圖書館比喻](moe-library.png)

有線的是這次被叫到的專家（黃色），沒有線的這次用不到。

BigMoeOnEdge 啟動時會先量一下這台電腦：記憶體多大、SSD 讀多快、CPU 和 GPU 各有多快，再自己決定模型放哪裡、哪些工作交給 CPU、哪些交給 GPU。負責這件事的叫規劃器，後面會看到，它的決定不一定最好。

它還附一個 `bmoe-server`，對外的 API 跟 OpenAI 長得一樣，所以 OpenCode 這類 coding agent 不用改程式，把網址指過來就能用。

README 上有作者在 16 GB Mac 跑 125B 模型、每秒產生 14 個 token 的數據。我還沒測到那一步，這篇只有 35B。

## 放不下的模型跑起來了

我用的模型是從 Hugging Face 下載的 Qwen4-35B-A3B，GGUF 格式（本機跑模型常用的檔案格式），分成兩個檔案：

| 檔案 | 大小 |
|---|---:|
| `Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-abliterated-00001-of-00002.gguf` | 15.5 GB |
| `Qwen4-35B-A3B-ngram-Q8_0.gguf` | 21.8 GB |

檔名裡的 IQ3_XXS 和 Q8_0 是量化等級，也就是模型裡的數字存得多粗：存得越粗檔案越小，答案可能越不準。第二個檔案要用符號連結改名成 `...-00002-of-00002.gguf`，啟動時只指定第一個檔案，BigMoeOnEdge 會自己找到第二個。

我的電腦是 MacBook Pro M3 Pro、36 GB 記憶體，BigMoeOnEdge 用 v0.55.1，操作介面用 OpenCode v2.5.1 和 BigMoeOnEdge 自己的介面。

先在 OpenCode 的設定檔裡加一個模型來源（provider），API 位址指向 `http://127.0.0.1:8765/v1`。接著開兩個 terminal，一個跑 server，一個跑 OpenCode。

下面是我最後用的指令。`-c 32768` 是 context（模型一次能讀進多少 token），`--gpu-layers 42` 後面會講：

```bash
# 第一個 terminal
bmoe-server --autoload -c 32768 --gpu-layers 42

# 第二個 terminal
curl -sS http://127.0.0.1:8765/health
opencode
```

跑起來之後才發現，規劃器判定整個模型放得進記憶體，畫面寫著「nothing streams」。兩個檔案加起來 37.3 GB，換成截圖用的單位約是 34.7 GiB，只比 36 GiB 的記憶體小一點，而截圖上當下能給模型用的只有 21.9 GiB。實際怎麼放進去的，我還沒弄清楚。

## 規劃器選了 CPU

第一次只用 `bmoe-server --autoload` 啟動，讓規劃器自己決定。

![只用自動規劃時的規劃器畫面](bigmoe-planner-cpu.png)

如圖，模型從 Storage 讀進記憶體後，prompt（送給模型的輸入）和生成答案都交給 CPU。下面那塊 GPU（畫面上寫 MTL，指 Apple 的 Metal）沒有連線，標成「Not used」，代表規劃器完全沒用它。但同一個畫面底下又寫著，它量到 GPU 處理 prompt 是 CPU 的 32 倍。為什麼還選 CPU，我到現在還不知道。

OpenCode 送出約 4,500 tokens 的請求，用 CPU 要等 97 秒才看到第一個字，之後每秒大約生成 13 個 token。截圖上的 15.8 tok/s 是另一次回答，輸入長度和 context 設定可能不一樣。

## 手動交給 GPU：97 秒變 10.6 秒

模型的運算是一層一層疊起來的，Qwen4 35B 有 42 層，`--gpu-layers` 決定其中幾層交給 GPU。我一段一段往上加，每組都是約 4,500 tokens 的輸入。表裡的 Prefill 是模型讀完你送進去的內容的速度，決定要等多久才看到第一個字；Decode 是之後一個字一個字吐出答案的速度。

| Server 配置 | Prefill tok/s | Decode tok/s | 首字秒數 |
|---|---:|---:|---:|
| CPU | 46 | 12.9 | 97.0 |
| GPU 10 層 | 155 | 12.7 | 35.3 |
| GPU 30 層 | 259 | 22.1 | 17.3 |
| GPU 42 層 | 422 | 35.1 | 10.6 |

速度取自 server log，首字秒數取自 OpenCode 的紀錄。42 層全部交給 GPU 後，首字從 97 秒降到 10.6 秒，生成速度是 CPU 的 2.7 倍。

![手動指定 42 層 GPU 之後的規劃器畫面](bigmoe-planner-gpu42.png)

如圖，加了 `--gpu-layers 42` 之後，規劃器畫面幾乎沒變，一樣寫 CPU，一樣寫「The loaded model runs this plan」，只有右邊的速度從 15.8 變成 34.7 tok/s。

但 server 的 log 寫著 `offloaded 42/42 layers to GPU`，42 層確實都交給 GPU 了，速度也對得上。所以我猜這個頁面顯示的是規劃器自己建議的方案，不一定會跟著手動指定的參數更新。至少這次畫面和 server log 對不上，我是以 log 為準。

規劃器兩次量到的 GPU 倍數也不一樣，一次 32 倍、一次 26 倍。我自己量到的 prefill 是 46 對 422 tok/s，大約 9 倍。

32K 和 64K context 我都試了。輸入只有 4,500 tokens 左右時，兩者首字都在 10 到 11 秒，生成都是 35 tok/s，也都沒用到 Swap（記憶體不夠時拿硬碟頂替的空間），所以我平常先開 32K。

## OpenCode 打「測試」就壓縮

其實還沒調 GPU 之前，我先撞到另一個問題：新開一個對話，只打「測試」兩個字，OpenCode 就開始 Compaction，畫面只剩等待動畫。Compaction 是對話太長、塞不進 context 時，先把前面的內容摘要壓短再繼續。

查下來是 Skills，也就是寫給 AI 看的操作說明。我的 `~/.claude/skills` 和 `~/.agents/skills` 指向同一個資料夾，OpenCode 把裡面 113 個 skill 的名稱和說明都收進請求，合計 3 萬多字元。我當時 OpenCode 的 context 設 16K，第一句話就超過上限了。

我寫了一個只收請求、不跑模型的假 server 給 OpenCode 連，量它第一句話送出多大的請求：

| Context 上限 | Skills | 請求大小（bytes） | 自動壓縮 |
|---|---|---:|---|
| 16K | 開 | 49,419 | 是 |
| 16K | 關 | 18,728 | 否 |
| 32K | 開 | 60,126 | 否 |

解法是啟動時只停用這一次的 Skills，不用動共用資料夾：

```bash
OPENCODE_CONFIG_CONTENT='{"permission":{"skill":"deny"}}' opencode --standalone
```

關掉 Skills 後就能正常問答了，只是那時還在用 CPU，處理 4,471 tokens 還是花了 96.8 秒，我才回頭去調 GPU。

## 還沒做的事

- 這篇的數字每組只跑了一次，輸出長度和快取狀態也不一樣，只能看趨勢，不是正式的 benchmark。
- 有一次我只把 prefill（讀輸入）交給 GPU，server 讀完 prompt 花 14.3 秒，OpenCode 卻等了 46.4 秒才看到第一個字，中間的時間去哪了還沒查到。
- 目前只做了一般問答。OpenCode 能不能穩定讀檔、改檔、跑測試，還沒驗證。
- 還沒拿同一份模型檔跟 Ollama、llama.cpp（BigMoeOnEdge 底層用的開源推論引擎）比，也還沒把 RSS Sentinel 接到 `bmoe-server` 上跑。
- 可用記憶體只有 21.9 GiB，34.7 GiB 的模型為什麼還被判定成「放得進記憶體」，還沒查清楚。
- 比記憶體大的 125B 模型還沒下載，一直要去書庫（SSD）拿專家時到底能跑多快，要等那一步。

## 心得

這篇只是我一個小小的測試心得，數字都是在我這台 M3 Pro 上各跑一次量到的，換一台電腦、換一個模型檔，結果可能完全不一樣。

這次得到的經驗：

- 自動規劃不一定最好。規劃器自己量到 GPU 快很多還是選了 CPU，我手動改成 GPU 之後，首字從 97 秒變成 10.6 秒。工具給的預設值，值得自己再量一次。
- 畫面顯示的不一定是實際狀態。規劃器頁面一直寫 CPU，實際上 42 層都在 GPU 上跑，要看 server log 才知道。
- 本機模型慢的時候，先看送進去的東西有多大。第一句話就觸發壓縮，原因是 OpenCode 把 113 個 Skills 的說明一起塞進請求。
- README 上的數字是作者的電腦量的。作者寫 16 GB Mac 跑 125B 有 14 tok/s，我這次連 35B 都要自己調過才順，125B 要等我自己測過才算數。

## 參考

- [BigMoeOnEdge](https://github.com/Helldez/BigMoeOnEdge)
- 上一篇：[RSS Sentinel：在本機用 Ollama 做 RSS 研究 Agent](https://jimmylai-dev.github.io/posts/rss-sentinel/)
