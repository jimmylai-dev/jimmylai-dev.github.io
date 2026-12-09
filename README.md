# jimmylai-dev.github.io

Jimmy Lai 的技術部落格：<https://jimmylai-dev.github.io>

用 Hugo 加 PaperMod 主題（git submodule），push 到 `main` 後由 GitHub Actions 部署到 GitHub Pages。

```sh
git clone --recurse-submodules git@github.com:jimmylai-dev/jimmylai-dev.github.io.git
cd jimmylai-dev.github.io
hugo server        # http://localhost:1313
```

新文章放在 `content/posts/<英文 slug>/index.md`，圖片放同一個資料夾。設計說明和發文流程記在作者的 Obsidian 筆記。
