# 交付狀態與執行紀錄

## 已完成並發布至 GitHub
- 6 項來源書目／摘要頁（S01–S06），含取得狀態與研究限制。
- 4 個概念頁、2 個主題頁、跨來源初步綜合與 Wiki 索引。
- AGENTS.md：規範 Ingest、Query、Lint、教學簡報生成與證據界線。
- 8 頁互動式 HTML 教學簡報，可鍵盤／觸控翻頁並列印成 PDF。
- LLM Wiki Loop／Graph 設計與專題反思文件。
- Codex 至少五篇來源 Ingest 操作手冊。
- GitHub 已發布檔案結構檢查：讀取 16 份 Markdown；檢查 25 個相對連結，全部可對應；確認 S01–S06 來源標記及 8 張 HTML 投影片。
- 上述檢查與提交已記錄於 logs/log.md。

## 尚未完成／不得宣稱已完成
- 尚未在使用者 Codex 環境實際完成至少五篇來源的逐篇討論與 Ingest。
- 尚未由 Codex 執行完整 Lint，也尚未記錄真實的 Codex 執行結果。
- raw/ 是來源清單與擷取紀錄，不是六項來源完整全文；部分來源整理依公開摘要／官方頁面。
- HTML 尚未經課堂講授或目標使用者測試；GitHub 端的靜態檔案檢查不等同瀏覽器實際互動測試。

## 最短驗收流程
1. 在 OpenAI Codex 開啟此 Repository。
2. 依 outputs/CODEX_INGEST_RUNBOOK.md，至少完成五篇來源的「先討論、後 ingest」。
3. 由 Codex 執行 AGENTS.md 規定的 Lint，將真實結果追加至 logs/log.md。
4. 開啟 outputs/teaching-slides.html，檢查字級、來源標註與課堂時間。
5. 保留 Codex 對話紀錄或截圖，作為實際執行佐證。
