# Codex 實際執行手冊：至少五篇來源 Ingest

> 本文件是供使用者在 OpenAI Codex 中實際操作的步驟。只有在 Codex 中完成並看到真實結果後，才能把項目標示為完成；不可預先填寫虛構執行紀錄。

## 0. 開啟專案

在 Codex 開啟 GitHub repository：

https://github.com/lovejoanneliu/aging-smart-ordering-wiki

先要求 Codex 閱讀：
- AGENTS.md
- README.md
- wiki/index.md
- wiki/overview.md
- wiki/synthesis/initial-synthesis.md

## 1. 執行初始檢查

將以下指令貼給 Codex：

> 請遵循 AGENTS.md。先不要修改任何檔案。檢查 repository 結構、wiki/index.md 中列出的頁面、所有相對 Markdown 連結、[Sxx] 標記是否有對應來源頁，以及是否存在孤立頁面。將可自動確認的結果與需要人工判斷的問題分開列出。不要把語意正確性宣稱為已由程式驗證。

## 2. 逐篇討論與 Ingest（至少五篇）

請依序對 S01 至 S06 操作；至少完成其中五篇。每一篇都先討論，使用者確認後再更新 Wiki。

每次將下列提示中的來源編號替換為當次來源：

> 請先閱讀 wiki/sources/source-XX.md 與其引用的來源連結。先不要修改 Wiki。請整理：1. 研究／報告問題；2. 作者或機構與年份；3. 研究方法、資料或樣本（若來源未提供，請明確寫未知）；4. 主要發現；5. 限制；6. 可以支持 Wiki 哪些主張；7. 不可以推論什麼；8. 與現有 Wiki 相同、補充或矛盾之處。請標明你實際讀到的是全文、摘要或官方網頁。完成後等待我確認。

檢視摘要後，使用者確認納入時，再貼：

> 我確認將此來源納入 Wiki。請依照 AGENTS.md 執行 ingest：更新該來源頁必要資訊，將新證據整合進既有 concepts、topics 或 synthesis 頁，不要只新增孤立摘要；更新 wiki/index.md；在 logs/log.md 追加本次操作紀錄。raw/ 不可修改。完成後列出修改檔案、每項主張的來源標記，以及仍待查證的限制。

建議優先順序：
1. S01：台灣網路近用背景。
2. S02：高齡友善資訊與數位排除。
3. S03：高齡者 UX 與互動元件。
4. S04：通用設計七大原則。
5. S05：高齡者自助點餐機直接研究。
6. S06：語音助理接受度（可作為輔助證據，不能當成點餐成效研究）。

## 3. Query 測試

貼給 Codex：

> 請先讀 wiki/index.md，再只使用 Wiki 已有內容回答：如果要設計一套讓高齡者較容易完成餐廳自助點餐的介面，最有證據支持的三項設計方向是什麼？每項請區分來源明確指出、跨來源綜合與本專案推論，附上 [Sxx] 來源標記及限制。若證據不足，請明確指出。

## 4. Lint 與簡報檢查

貼給 Codex：

> 請執行 AGENTS.md 所定義的 Lint。分成自動檢查與人工檢查兩部分：相對連結、來源標記、索引完整性、孤立頁、重複概念、主張是否有證據、研究限制是否被保留。檢查 outputs/teaching-slides.html 是否所有主要主張都能回連 Wiki 與來源。不要修改 raw/。將真實檢查結果追加至 logs/log.md；若有問題，先提出修正計畫。

## 5. 最後驗收

- [ ] 至少五篇來源完成逐篇討論與 ingest。
- [ ] 每次 ingest 都更新既有 Wiki 頁，而非只建立摘要。
- [ ] wiki/index.md 與 logs/log.md 已更新。
- [ ] raw/ 沒有被修改。
- [ ] Lint 的自動結果與人工判斷分開記錄。
- [ ] HTML 簡報可開啟、翻頁、列印。
- [ ] 簡報中的數據、研究結果與推論均有來源或明確標示為假設。
- [ ] 保留 Codex 真實執行結果（例如 Codex 對話紀錄或截圖）作為作業佐證。
