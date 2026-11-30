# LLM Wiki Operation Log

> Append-only。每次 Ingest、Query、Lint、Generate 都追加紀錄，不回頭改寫舊紀錄。

## [2026-11-30] project-init | Aging × Smart Ordering
- 建立專案骨架：README、AGENTS、raw、wiki、outputs、logs。
- 建立 6 筆來源紀錄（S01–S06），來源類型涵蓋政府調查、國際組織、UX 專業報告、設計原則與同儕審查研究。
- 建立概念頁、主題頁及初步跨來源綜合。
- 注意：這是初始化建置紀錄，不代表已在使用者的 Codex 環境實際執行過 Codex ingest。
- 待辦：使用 Codex 逐篇討論與 ingest；下載並保存可合法取得的原文；執行首次 lint。

## [2026-11-30] repository-review | GitHub read-only structural validation
- 已確認 GitHub Repository 可讀寫，預設分支為 main，專案檔案可正常讀取。
- 逐一讀取 16 份 Markdown 文件（含索引、概念、主題、6 份來源頁與綜合頁）。
- 自動檢查上述文件中的 25 個相對 Markdown 連結，全部可對應至已發布檔案。
- 確認來源標記涵蓋 [S01]–[S06]，並存在 6 份對應來源頁。
- 檢查 outputs/teaching-slides.html：含 8 張投影片、鍵盤導覽、觸控事件、列印樣式與完整 HTML 結尾。
- 限制：此為透過 GitHub 已發布檔案進行的結構檢查，不等同在 Codex 執行 LLM Wiki ingest，也不等同瀏覽器實際互動測試或課堂使用者測試；尚未執行 Codex 專屬語意 lint。

## [2026-11-30] assignment-packaging | Workflow and reflection
- 新增 outputs/WORKFLOW_AND_REFLECTION.md：說明 Read → Summarize → Compare → Discuss → Ingest → Index/Log → Lint → Query → Generate 的 Loop 與 Graph，整理目前已完成檢查、研究限制、流程調整與反思。
- 新增 outputs/CODEX_INGEST_RUNBOOK.md：提供在 OpenAI Codex 逐篇討論並至少 ingest 五篇來源、執行 Query 與 Lint 的操作提示及驗收清單。
- 更新 README.md 與 outputs/DELIVERY_STATUS.md，清楚區分已發布交付物與仍需在使用者 Codex 環境完成的工作。
- 本次新增文件與操作手冊已發布；不代表 Codex ingest 已經執行。
