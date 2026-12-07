# Content Farm — Claude Code 移交文件

本文件供 Claude Code session 轉移時使用，記錄專案架構、運作邏輯、已實作功能、以及重要約束。

---

## 專案概覽

這是一個 **AI 自動生成部落格文章** 的 Content Farm 系統。  
核心腳本為 `ai_agent.js`，從 Google Sheet 讀取任務，呼叫 Gemini AI 生成文章與配圖，並寫入 4 個 Astro SSG 站台。

### 4 個站台

| 站台目錄 | 域名 | 語言 | 主題 |
|---|---|---|---|
| `joaillerie/` | joaillerie-et-symbolique.com | 法文 | 珠寶象徵學 |
| `Dream/` | encyclopedia-of-dreams.com | 英文 | 夢境解析 |
| `Desk/` | minimal-desk-studio.com | 日文 | 極簡桌面設置 |
| `Legend/` | global-urban-legends.com | 英文 | 都市傳說 |

全部部署於 **Vercel**（同一個 GitHub repo，4 個 Vercel 專案各自指定 Root Directory）。

---

## 如何執行

```bash
# 在專案根目錄執行
node ai_agent.js
```

Agent 自動完成以下流程：
1. 從 Google Sheet 下載最新 CSV（`N8N_work - Workflow_Config.csv`）
2. 找出 `Status=Active` 的列
3. 對每篇文章依序：搜尋(Serper) → Scout(Gemini) → 內部連結選擇 → HC解析翻譯 → Writer(Gemini) → 圖片生成(Imagen) → 儲存 .md
4. 完成後 batch 寫回 Google Sheet（Status=USED、Post_Url）

建置與部署：
```bash
cd joaillerie && npm run build
cd Dream && npm run build
cd Desk && npm run build
cd Legend && npm run build
git add [articles and images] && git commit -m "..." && git push origin main
```

**push 完之後，一定要主動通知 Google 收錄**（2026-09-03 新增，Eugene 要求的固定流程，
不是可選步驟）：對每一個新發表或有實質改版（標題/內容重寫）的網址，呼叫
`Search_Console_Check/gsc_request_indexing.py` 送出 Google Indexing API 通知，插隊
到 Google 自然爬取排程前面，不要傻等：

```bash
cd "/Users/eugeneyu/Desktop/Routine_work/Search_Console_Check"
venv/bin/python gsc_request_indexing.py --url "https://www.xxx.com/blog/slug/"
# 多個網址：--url 可重複指定多次，或用 --urls-file urls.txt（每行一個網址）
```

- 適用範圍：新文章、新分類頁、以及標題/描述有實質重寫的既有文章（純內文小改不必送）。
  只改了 alt text、schema 這類不影響 SERP 呈現的技術微調不用送。
- 憑證跟設定已經備妥（`indexing-service-account.json`），不需要額外設定，直接呼叫即可。
- 每個 GCP 專案每天預設額度 200 次，這個專案規模離上限還很遠，不用特別省著用。
- 送完之後結果會自動附加寫進 `gsc_indexing_requests_log.json`，不用另外手動記錄。

---

## API Key 檔案格式

根目錄的 `API_Key` 檔（**已加入 .gitignore，絕對不可 commit**）：

```
Serper: [Serper API key]
Serp: [備用 SerpAPI key]
Gemini: [Google Gemini API key]
GoogleSheet: https://docs.google.com/spreadsheets/d/[DOC_ID]/edit?gid=[GID]
SheetWriteUrl: https://script.google.com/macros/s/[DEPLOYMENT_ID]/exec
SheetWriteSecret: [任意隨機字串，需與 Apps Script 中的 SECRET 一致]
```

`.env` 同樣在 `.gitignore`，不可 commit。

---

## Google Sheet 結構

CSV 欄位順序（`N8N_work - Workflow_Config.csv`）：

```
Topic, Site_Url, Pillar Post Title, Pillar Post Dimesion, Pillar Post Url,
Keyword Cluster, Keyword, Language, Used, API Key,
Status, Post_Url, Post_ID, Human_Context
```

- `Status=Active` → agent 會處理這一列
- `Status=USED` → 已處理，agent 跳過
- 其他 Status 值（`Pending`、`Modify Pending`、`Modify Active`）agent 一律不認得、會跳過，
  它們是給人跟 Claude 看的標記，見下方「Status 值約定」。
- `Human_Context` 欄位是**多行 quoted CSV 欄位**，格式如下：

```
觸發：[觸發點描述]
痛點：[讀者痛點]
細節：[具體人事物細節]
結論（偏見）：[作者個人觀點]
證據：[佐證資料或連結]
```

### Status 值約定（2026-10-13 起）

關鍵：**`ai_agent.js` 的 `--prepare` 只挑 `Status=Active`，而且不分新舊文章**。`--finish`
一律當成新文章處理——用新 slug 寫新的 `.md`、`pubDate` 設成「現在」、重新生圖、把 Post_Url
改成 `/blog/新slug/`。所以「要改既有文章」絕對不能用 `Active`，否則會蓋掉原本的發佈日期、
留下孤兒圖檔、甚至多出一個跟舊文章互搶關鍵字的新網址。

| Status | 意思 | 誰處理 |
|---|---|---|
| （空白） | 新候選關鍵字，還沒決定要不要寫 | — |
| `Pending` | 新關鍵字，已決定要寫，等 HC | Eugene 補 HC |
| `Active` | 新關鍵字，HC 備妥 | 走 `--prepare` / `--finish`，產生新文章 |
| `Modify Pending` | **既有文章**要改，等 HC | Eugene 補 HC |
| `Modify Active` | **既有文章**要改，HC 備妥 | Claude 直接改既有檔案（流程不會抓） |
| `USED` | 已完成 | — |

**`Modify Active` 的處理方式**（這種列在 Sheet 上原本就是 `USED` 狀態的舊文章）：

1. 直接編輯既有的 `.md`，**保留原 slug、`pubDate`、圖片與 Post_Url**，只重寫內容（以及視需要改標題/描述）。
2. 標題有改就照常讀 `title_experiments.csv` 的輪替策略並記錄一列；內文開頭若有跟 frontmatter
   標題重複的 hero `<h1>`（WordPress 遷移文常見），兩處要同步改。
3. 建置該站、commit、push，並送 Google Indexing API 通知（這是實質改寫，不是純技術微調）。
4. 完成後用 `setStatus` 把該列改回 `USED`。

注意事項：

- `setStatus` 是按 Keyword **文字**比對，改之前先確認該關鍵字在 Sheet 只有一列。
- Status 必須拼對：Sheet 上曾被手誤打成 `Actvie`，agent 只認精確的 `Active`，打錯只會被默默跳過。
- 如果之後要大量重寫舊文章，可以考慮讓 `ai_agent.js` 原生支援 `Modify Active`（brief 帶入現有內文、
  `--finish` 原地更新並保留 slug 與 pubDate）；目前沒有，所以一律手動原地改。

---

## Human Context (HC) 架構

HC 是讓文章有「人味」的核心機制，分為 5 個部分：
- **觸發**：什麼情境觸發了作者關注這個主題
- **痛點**：讀者面臨的具體問題
- **細節**：具名人物、特定物件、地點等具體細節（AI 不可替換或刪除）
- **結論/偏見**：作者的主觀觀點
- **證據**：支持觀點的資料/連結

### Anchor Translator 架構
Agent 在 Writer 之前，先呼叫 Gemini Translator 將中文 HC 翻譯成目標語言（法/英/日），再傳給 Writer 使用。

Writer prompt 的關鍵規則：
- HC 必須**自然融入段落**，不可用粗體、引號、blockquote 包裝
- 具體細節（人名、物件名等）必須完整保留，不可泛化

---

## Google Sheet 自動寫回

使用 **Google Apps Script Web App** 接收 POST 請求更新 Sheet。

Apps Script 程式碼邏輯（2026-09-08 起支援 append，2026-09-11 起再加 delete/setStatus，
用 `action` 欄位區分）：
- **更新既有列**（預設行為，不帶 `action` 或 `action` 不是 `'append'`/`'delete'`/`'setStatus'`）：
  接收 `{token, items:[{keyword, post_url}]}`，按 Keyword 欄比對，設定 Status=USED 與 Post_Url。
- **新增列**（`action: 'append'`）：接收 `{token, action:'append', rows:[{...}]}`，`rows` 裡每個
  物件的 key 要跟 Sheet 現有欄位標題文字完全一致（`Topic`/`Site_Url`/`Pillar Post Title`/
  `Pillar Post Dimesion`/`Pillar Post Url`/`Keyword Cluster`/`Keyword`/`Language`/`Used`/
  `API Key`/`Status`/`Post_Url`/`Post_ID`/`Human_Context`），缺的欄位自動補空字串；已存在
  同一個 `Keyword` 的列會被跳過，不會重複新增。新增新關鍵字時 `Status` 留空，等真人補上
  `Human_Context` 之後才手動改成 `Active`，不要一次新增就直接是 `Active`。
- **刪除列**（`action: 'delete'`）：接收 `{token, action:'delete', keywords:['kw1','kw2',...]}`，
  按 Keyword 欄比對，找到的列整列刪除。**⚠️ 這個動作是照關鍵字文字比對，不是照列號比對**——
  如果同一個 `Keyword` 文字剛好對應到兩列（例如一列是已發表文章的正式紀錄、另一列是誤植的
  重複候選字），兩列會一起被刪掉。刪除前務必先查一次該關鍵字在 Sheet 裡是不是恰好只有一列
  （2026-09-11 就因為沒先查，刪除一個重複的候選字時，連同已發表文章那列的 Status=USED／
  Post_Url 紀錄也一起被誤刪，靠 `append` 動作手動重建才補回來，但原始的 Human_Context
  內容沒能完整復原）。
- **設定任意 Status**（`action: 'setStatus'`）：接收
  `{token, action:'setStatus', items:[{keyword, status}]}`，只改 Status 欄成指定的任意值
  （例如 `Pending`），不像預設的更新動作那樣寫死成 `USED`。
- 四種動作都要驗證 token（對應 `API_Key` 中的 `SheetWriteSecret`）
- Web App 部署設定：**執行身份=我、存取權限=所有人（Anyone）**
- `Pillar Post Dimesion` 只要是目標分類 `.astro` 檔案內容裡會出現的一段文字即可（不用整段
  精確符合分類標題），因為 `resolvePillarSlug()` 用的是 `content.includes(pillarDim)` 子字串
  比對；最保險的做法是照抄同一個分類底下已經驗證成功過的其他列的 `Pillar Post Dimesion` 值。

---

## Gemini API 使用

| 用途 | Model |
|---|---|
| Scout / Translator / Writer | `gemini-2.5-flash` |
| 圖片生成 | `imagen-4.0-generate-001` |

重要：各 API 呼叫之間有 rate limit 冷卻：
- Writer 完成後等 60 秒再生成圖片
- Header 圖片完成後等 60 秒再生成 Footer 圖片
- 每篇文章完成後等 30 秒再處理下一篇

---

## 已實作的重要修復

### 1. RFC 4180 CSV 解析
`Human_Context` 欄位是多行 quoted 欄位，舊的 `content.split('\n')` 會截斷。
已改為字元逐一解析（`parseCSV()` 函式）。

### 2. UTF-8 亂碼修復
所有 HTTP response 改用 Buffer 收集，統一在 `end` 時解碼：
```javascript
// 正確做法
const chunks = [];
res.on('data', chunk => chunks.push(chunk));
res.on('end', () => resolve(Buffer.concat(chunks).toString('utf8')));
```

### 3. 圖片生成故障隔離
Header 和 Footer 圖片各自有獨立的 try/catch，任一失敗只 fallback 那張，不影響另一張。

### 4. Image fallback
如果圖片生成失敗，複製 `{site}/public/media-images/hero-bg.webp` 作為 placeholder。

### 5. 手機版相容性修復（2026-09-11，四站版面差異化改版時發現）
- **水平溢出**：四站首頁沿用「`width:100vw` + `margin-left/right: calc(-50vw + 50%)`」的
  跳脫全寬寫法（`.hero` 等區塊），在手機瀏覽器下會比真實 viewport 多跑出約 30 幾 px，造成
  不必要的水平捲動、右側露出底色——桌面版看不出來，只有實際切到手機寬度測試才會發現。
  四站 `global.css` 的 `body` 都加了 `overflow-x: hidden` 保險，不追根究柢是哪個瀏覽器的
  哪個像素差異造成的，直接把這類水平溢出攔下來。
- **`hidden` 屬性被共用 class 蓋掉**：Desk 手機版的分類展開面板一開始沒辦法收合，因為共用
  class（例如 `.spec-row`）設了 `display: flex`，在 CSS 特異度打平時因為原始碼順序在後而
  蓋掉了 `hidden` 屬性原本該有的 `display: none`。之後任何用 `hidden` 屬性做顯示/隱藏切換
  的地方，都要留意共用 class 有沒有無條件設 `display`。
- **`<span>` 縮圖忘記設 `display: block`**：Legend/Desk 各有縮圖元素用 `<span>` 承載
  `background-image`，但父層不是 flex/grid 容器時，`width`/`aspect-ratio` 完全不會生效、
  縮圖直接消失（寬高算出來是 0）。之後這類「背景圖當縮圖」的 span/div 元素，都要明確寫
  `display: block`，不要依賴父層剛好是 flex 容器的隱性行為。

---

## Astro 站台架構

每個站台的結構相同：
```
{site}/
  src/
    content/blog/       ← 文章 .md 檔案
    layouts/BlogPost.astro
    components/BaseHead.astro
    styles/global.css
    pages/
      index.astro
      category/*.astro
  public/
    media-images/posts/ ← 文章圖片（header + footer）
    robots.txt
```

### 已實作的 SEO 功能
- `robots.txt`（允許所有爬蟲，指向 sitemap）
- `og:image`（BlogPost 傳遞 heroImage 給 BaseHead）
- JSON-LD BlogPosting schema（在 `<head>` 內 inline）
- 描述性 image alt text

### 各站視覺設計
| 站台 | 主題 | 字體 |
|---|---|---|
| joaillerie | 奢華百科（紫金色，深色背景） | Playfair Display |
| Dream | Aurora Dreamscape（深夜靛藍，玻璃擬態） | Cormorant Garamond + Manrope |
| Desk | Japandi Minimalism（暖奶油色，細線邊框） | Shippori Mincho + IBM Plex Sans JP |
| Legend | Classified Archive（近黑背景，舊報紙卡片） | Special Elite + Courier Prime |

---

## 文章 Frontmatter 格式

```yaml
---
title: "文章標題"
slug: "url-friendly-slug"
pubDate: 2026-07-01T09:00:00.000Z
description: "meta description"
category: "分類名稱"
heroImage: "/media-images/posts/[slug].png"
---
```

圖片命名規則：
- Header：`/media-images/posts/[slug].png`
- Footer：`/media-images/posts/[slug]-footer.png`

---

## 安全約束（絕對禁止）

1. **不可 commit `API_Key` 檔案**（已在 `.gitignore`）
2. **不可 commit `.env` 檔案**（已在 `.gitignore`）
3. **不可 commit `*/dist/` 目錄**（各站建置輸出）
4. `git add` 時必須指定具體檔案，不可用 `git add -A` 或 `git add .`

---

## 常用指令速查

```bash
# 執行 agent（處理所有 Active 任務）
node ai_agent.js

# 建置單一站台
cd joaillerie && npm run build

# 建置 4 站（依序）
for site in joaillerie Dream Desk Legend; do cd "$site" && npm run build && cd ..; done

# 確認文章是否上線（替換 slug）
curl -s -o /dev/null -w "%{http_code}" "https://www.joaillerie-et-symbolique.com/blog/[slug]/"

# 查看 agent 執行紀錄（若用重導向跑）
tail -f /tmp/agent_run.log

# 同步備份到 Bitbucket（GitHub push 完之後照跑，不影響 Vercel 部署，只有 Eugene 自己做）
cd "/Users/eugeneyu/Desktop/eugeneyu-bitbucket"
./sync-all.sh
```

**Bitbucket 備份**（2026-07-23 新增，2026-07-24 改為腳本化）：GitHub（`origin`）依然是唯一
的部署來源，Vercel 只接 GitHub，不受影響。另外維護一份獨立的 umbrella repo 於
`/Users/eugeneyu/Desktop/eugeneyu-bitbucket`，對應 Bitbucket 上 `maxoraai/eugeneyu.git`，
底下用 `projects.txt` 登記好幾個個人專案（各自一個子資料夾備份，這個專案對應
`old-content-farm/`），跑 `./sync-all.sh` 就會照清單自動對每個登記的專案做
`git subtree add/pull`，有變更的話統一 push 一次。詳細操作見 `Editor_SOP.md` 步驟 5。

⚠️ 這個 umbrella repo **只存在 Eugene 自己的電腦上，是私人的跨專案備份，跟代班/協作同事的
工作流程無關**——代班交接時**不要**把 `eugeneyu-bitbucket` 資料夾、Bitbucket 帳號或 token
一併交給對方；同事只需要處理 GitHub（`origin`）這條線，Bitbucket 備份留給 Eugene 自己事後
補跑即可，不會卡到代班進度。

---

## 專案文件

- `SESSION_HANDOFF.md` — **新 session 接手先讀這份**：目前進度、待 Eugene 決定的事、有日期的待辦、
  分析工具位置與已知限制。做了新決定就同步更新它跟 `SEO_Strategy_Log.html`
- `SEO_Strategy_Log.html` — SEO 策略與每次改動的完整紀錄（線上版 artifact 見 SESSION_HANDOFF.md）
- `AGENTS.md` — AI agent 架構說明
- `Auto_Update_Blog.md` — 自動更新流程文件
- `Editor_SOP.md` — 編輯 SOP
- `Project_Migration_Plan.md` — 專案遷移計畫
- `N8N_work - Workflow_Config.csv` — 工作任務清單（從 Google Sheet 下載）
- `new-keywords.csv` — 全新關鍵字待寫清單（尚未派工到 Sheet 的候選關鍵字）
- `content-followups.md` — 既有文章待重寫/待重新定位的追蹤清單（跟 new-keywords.csv 不同，
  這裡是舊文章要修，不是新關鍵字要寫）
- `Site_Strategy_Log.md` — 四站差異化策略日誌（首頁結構/內容系列/互動功能等定位層級的決策，
  非單篇文章優化），每次定案新方向都要記錄，並在有足夠 GSC 數據後回頭補上成效驗證
