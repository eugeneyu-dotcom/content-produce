# Session 交接（最後更新 2026-12-10，Legend 與 Desk 偏薄文章擴寫）

這份文件記錄目前進行中的工作與待辦。專案架構與固定流程看 `CLAUDE.md`；每次決策的完整紀錄看
`SEO_Strategy_Log.html`（線上版：https://claude.ai/artifact/VmHeP9FcXiuWm9CtGH18GB，目前第 35 版。
12-07 之後的紀錄（Pending 新字、AdSense、Legend／Desk 擴寫）只寫進本機檔，線上版還沒同步——那次的 session 帳號跟 artifact 擁有者
不同組織，沒有權限更新）。接手後如果做了新的決定或改動，記進 SEO_Strategy_Log.html，
並把這份文件的「待辦」更新掉，不要讓兩邊說法不同。

---

## 1. 現況摘要

- **最近的推送**：`ae65bf1`（Desk 最後 3 篇擴寫，Desk 偏薄歸零）、`0f12721`（Desk 第四批 4 篇擴寫）、`93bd0a2`（Desk 第三批 4 篇擴寫）、`3966d96`（Desk 第二批 4 篇擴寫）、`f5aeb29`（Desk 4 篇偏薄文章擴寫）、`8a56422`（Legend 13 篇偏薄文章擴寫）、`e168631`（Legend 加 AdSense 程式碼）、`1f173f4`（清理檔案＋這份交接文件）。
- **AdSense／偏薄文章**（12-09～12-10）：擴寫方式改成「HC 與既有段落一字不改，只新增附來源的快答、時間線、比較表」，
  Eugene 已同意。Legend 13 篇完成、偏薄歸零；Legend 已放 AdSense 程式碼，建議 Legend 單站先重新申請。
  Desk 字數最少的 4 篇（creator-streamer、web-kaigi、student-budget、semai-heya）也完成（f5aeb29），第二批 notepc-stand、minimal-desk、desk-ergonomics、dual-monitor 完成（3966d96），第三批 ultrawide、sansevieria、pomodoro、dendou-shoukou 完成（93bd0a2），第四批 desk-mat、desktop-icon-hide-mac、gaming-chair、footrest 完成（0f12721），最後 3 篇也完成（ae65bf1），Desk 偏薄歸零（19 篇全做完，12-10 共送 Indexing API 19 個網址）；gaming-chair 的康乃爾引文出處待 Eugene 確認；Dream 4 篇、joaillerie 9 篇
  等核心更新穩定。四站近 28 天合計只有 37 次點擊，任何變現現在都接近零收入；之後若做聯盟行銷，Desk（日本商品）最適合。
- **11 月中的大跌**：Dream、joaillerie 從 11-13～11-15 起曝光大跌（Dream 週曝光 1,270 → 256），
  比 11-17、11-19 的改寫還早，沒動過的文章也一起掉，判斷是 11-10 核心更新的後段，不是改寫造成。
  Legend、Desk 沒受影響。**核心更新穩定前，Dream 與 joaillerie 的既有文章不要動**，否則分不出效果。
- **選題原則**（11-27 分類標籤分析，12-03 用到 12-01 的資料重跑後結論不變）：
  1. 收錄是最大的差別，先處理收錄再加新文章。
  2. 選站內排得起來的分類：joaillerie Rites de Passage、Dream Jungian、Legend Rituals 與 Moral Panics。
     避開 joaillerie 寶石、Dream 單一夢境意義、Legend Cryptids。Desk 各分類看不出差別。
  3. 角度偏向「起源／為什麼／真假」或「比較」（弱正向訊號）。
  4. KD 預測不了成效，只當參考。
  5. 內鏈數量看不出幫助收錄，也看不出有害（只看新文章時沒有關係；之前看到的負相關來自遷移老文章，
     以及 11-27／28 補內鏈造成的反向因果）。
- **標題策略輪替**：下一篇是 **question**（讀 `Search_Console_Check/title_experiments.csv` 最後幾列確認）。

## 2. 待 Eugene 決定

- **等 Eugene 補 HC（12-07 已加進 Sheet，Status = Pending）**：Dream「dream work freud」、
  joaillerie「croix huguenote signification」，兩個都是 KD 35。HC 骨架在根目錄 `HC_skeletons_20261207.txt`。
  Eugene 把 HC 貼進 Sheet 後：用 setStatus 改 Active（先確認關鍵字只有一列）→ `--prepare` → 寫文章 → `--finish`。
  標題策略：Dream 用 question、joaillerie 用 contrast（接在 médaille 的 number 之後）。
  新文章連到 manifest-vs-latent／wish-fulfillment／medaille-miraculeuse，不改那些舊文。
  Dream 備選 continuity hypothesis（第二順位）。
- **Dream 合併篇的立場**：threat-simulation-theory 合併了兩份立場相反的 HC，寫成「我也曾主張的另一種解釋」，
  等 Eugene 確認。

## 3. 有日期的待辦

| 時間 | 事項 |
|---|---|
| ~~約 12-11~~ 12-11 已做（結果見 SEO_Strategy_Log 12-11 段、`article_tags/inspect_20261211.json`；12-10 擴寫的頁面都還沒被重爬，約 12-18 再查一次） | URL Inspection 重查收錄：Legend 卡住的 7 篇（bigfoot、kuchisake、jersey-devil、light-as-a-feather、loch-ness、yeti、midnight-game）、Desk 11-28 送出的 13 篇、11-28 的 2 篇新文章（active-imagination-jung、medaille-miraculeuse-signification）、月光石、掉牙（spiritual-meaning-of-teeth）。網址清單在 `Search_Console_Check/article_tags/urls_20261127.txt`、`urls_desk_idx_20261128.txt`；跑 `venv/bin/python article_tags/inspect_batch.py <urls.txt> <out.json>`。 |
| 約 12-11 之後 | Legend 擴寫的 13 篇被重爬後（URL Inspection 看 lastCrawl 晚於 12-10），Eugene 在 AdSense 後台只替 Legend 重新申請。 |
| 約 2027-01-07（12-24 查過：10 篇與 12-10 擴寫的 Legend 文章都還沒重爬，見 `article_tags/inspect_20261224.json`） | Legend 舊文分流後續（12-14 已做 Mothman 合併 68ec115 與 cryptids-map noindex）：URL Inspection 看 historical-evidence-of-the-mothman 是否重爬／收錄；internet-horror、lost-media 已於 12-15 補完有來源段落（251d838、c44eaba），一併看是否重爬；legend-tripping、mirror-rituals、spirit-summoning 已於 12-15 在 Sheet 改成 `Modify Pending`，等 Eugene 補 HC（不要 noindex，它們是先前合併的承接頁）；HC 補好改 `Modify Active` 後原地改寫，mirror-rituals 建議改寫成 Bloody Mary 專文。 |
| 約 12-11 | felt-desk-mat-non-slip-guide-japan 如果還沒收錄，提議併入 desk-mat-felt-demerit（301）。 |
| 核心更新穩定後 | 重看 Dream／joaillerie：manifest-vs-latent（最近第 40 名上下）、oeil-bleu-grec、掉牙、jungian-dream-symbols-guide。11-19 補快答的前後比較目前無法歸因，快答不要拿掉。 |
| 持續 | jungian-shadow-dreams 與 same-house 維持觀察期：不改標題、不重送 Indexing API。 |
| 持續 | Desk「デスク 人間工学」是分類頁排第 19 名、有點擊；專篇 desk-ergonomics-basics 還沒收錄，等收錄，不動分類頁。 |

SEO_Strategy_Log.html 最上方「目前待處理」區塊還有較長期的項目（joaillerie 遷移文章收錄、Legend 舊 sitemap、
dream-about-death 意圖、差異化模組成效、Julian 那篇 HC、AdSense 偏薄文章），以那裡為準。

## 4. 分析工具與資料（`/Users/eugeneyu/Desktop/Routine_work/Search_Console_Check/article_tags/`）

這個資料夾在 Search_Console_Check repo 裡還是 untracked。

| 檔案 | 用途 |
|---|---|
| `pull_daily.py` | 拉 date×page 的 GSC 資料 → `gsc_daily_YYYYMMDD.json`（格式 `{end, rows:{site:[{d,p,c,i,pos}]}}`） |
| `pull_queries.py` | 拉 page×query，兩個 28 天窗口 → `gsc_queries_YYYYMMDD.json` |
| `tag_analysis.py` | 分類標籤 × 成效分析，讀最新的 gsc_daily／kd／sheet → `articles_tagged.csv`、`result.json` |
| `inbound_at_snapshot.py` | 用 10-29 的 repo（commit 413a6c8）重算當時內鏈數，對照 10-30 收錄快照 |
| `inspect_batch.py` | URL Inspection 批次查收錄 |
| `report_20261127.md` | 分析報告（12-03 重跑的結果記在策略日誌，報告本身沒改） |
| `result_20261127.json`、`articles_tagged_20261127.csv` | 11-27 版結果，留著對照 |

已知限制：
- `tag_analysis.py` 的內鏈數用的是「現在」的 repo，不是收錄快照當天的；要看內鏈與收錄的關係改用
  `inbound_at_snapshot.py`。
- 收錄狀態用的是 `Old_Content_Farm/index_audit_20261030.csv`（10-30 快照），12-11 重查後要更新。
- 成效指標是發佈以來的平均每日曝光，看不出最近幾週的變化；看短期變化要另外比前後窗口。

執行環境：
- 系統 `python3` 是 3.6，沒有 `date.fromisoformat`，中文輸出要加 `PYTHONIOENCODING=utf-8`。
  需要 GSC 認證或新語法時用 `Search_Console_Check/venv/bin/python`（3.9）。
- bash 3.2，前景 `sleep` 會被擋，要等待就寫 Python `time.sleep` 迴圈（例如等 Vercel 部署後輪詢線上網址）。

## 5. 這次清理刪掉了什麼

- **git 追蹤的（commit `1f173f4`）**：`bustling-bar/`、`cyan-chaos/`、`irregular-inclination/`
  （三個沒用到的 Astro blog 範本，6-16 Initial Launch 後沒改過，連 node_modules 共約 370 MB）；
  根目錄一次性腳本 `test_google_sheet.js`、`test_imagen.js`、`test_models.js`、`run_agent_test.js`、
  `fix_seo.js`、`add_ga_gsc.js`、`fill_ga_gsc.js`、`fix_manual_image_exts.js`、`check_missing_manual_images.js`
  （沒有任何文件或程式引用）。需要時可從 git 歷史找回。
- **未追蹤的（直接刪除）**：已寫完的 HC 骨架檔 6 個（對應文章都已發佈，HC 本身在 Sheet 裡）、
  兩份 8 月的舊關鍵字分析（最新版在 `Search_Console_Check/gsc_keyword_analysis_other_content_20261202.md`）、
  `.DS_Store`；article_tags 裡的臨時腳本與被新檔取代的 `gsc_daily_20261124.json`。
- **刻意保留**：`GKP/`（Keyword Planner 匯出）、`content-followups.md`、`new-keywords.csv`（CLAUDE.md 有列）、
  `wordpress_to_astro/`（含 Apps Script 原始碼 `apps_script_updated.gs`）、`N8N_work - Workflow_Config.csv`
  的本機修改（從 Sheet 下載的版本，沒有 commit）。

## 6. 容易出錯的地方

- 固定流程與安全規則以 `CLAUDE.md` 為準（不 commit `API_Key`／`.env`／`dist/`、`git add` 指定檔案、
  推送後對新文章或實質改寫送 Indexing API、Sheet 的 setStatus／delete 先確認關鍵字只有一列）。
- HC 照寫不改，只修明確的事實錯誤，修了要告訴 Eugene。
- Sheet 下載與寫回的小腳本（dlsheet.js、setstatus.js、append.js、delrow.js、regen.js）放在上一個 session 的
  scratchpad，可能已經被清掉；需要時照 CLAUDE.md 的 Apps Script 動作格式重寫即可。
- 其他三站也有同一分類用兩種名稱的情況（例如 joaillerie「Énergie des Pierres」與
  「L'Énergie des Pierres et la Guérison」），不是錯字，還沒統一；統一前會影響 `tag_analysis.py` 的分類分組。
- Bitbucket 同步只在 Eugene 要求時做。
