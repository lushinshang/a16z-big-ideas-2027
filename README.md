# 答案變便宜之後：a16z 的 25 個 2027 前沿觀點｜深度導讀

本目錄收錄對 a16z Frontier〈[A few of the things we’re excited about at the frontier (2027)](https://a16zfrontier.com/posts/article/big-ideas-2027/)〉（2026-12-16）的非官方繁體中文深度導讀與全文譯本。

> 本導讀的分析、翻譯、撰稿、查證、審稿與插圖皆由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

## 線上閱讀
- 深度導讀：<https://lushinshang.github.io/a16z-big-ideas-2027/>
- 全文繁中譯本（非官方）：<https://lushinshang.github.io/a16z-big-ideas-2027/translation-zh.html>

## 模型與工具分工
- **規劃**：`agy`（`gemini-4-hydrogen-high` 完整拆讀 16 位作者、6 主題、25 觀點）＋ `claude code`（`opus` 決定 `blueprint` 風格、`ai-mentor-agents` 主透鏡＋`is-mentor` 輔透鏡與非模板大綱）
- **執行建置**：`codex exec`（高推理查證 Navier–Stokes、Mira Dot、費馬最後定理、電路下界、METR 1,200 代理事件等 10 項優先主張、撰寫導讀、`imagegen` 生成 16:9／9:16 無文字 Hero 封面）、`agy`（完整繁中譯文）、主控製作雙版動態 SVG 與 25 觀點證據篩選探索器
- **審查與事實查核**：`claude code`（`opus` 依 `editor-in-chief` 準則執行雙軌審查並落實紅燈修訂）
- **驗收封存與發布**：Playwright 雙尺寸驗收、`seal_delivery.py` 封存、推送 GitHub Pages

## 檔案清單
- `index.html` / `a16z-big-ideas-2027.md`：深度導讀
- `translation-zh.html` / `translation-zh.md`：非官方繁中全文譯本
- `images/`：自製 16:9／9:16 Hero 封面、`og-hero.jpg`、官方封面 `official-cover.png`、2 組雙版動態 SVG
- `share_post.md`：5 則純文字 LINE 分享文
- `research/`：需求確認、Opus 規劃、查證帳本、總編審查、QA 報告與建置設定（僅留本機）
