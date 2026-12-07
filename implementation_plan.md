# 墨與幀工作室 Frame & Ink Studio — 官方網站架構實作計畫書 (`implementation_plan.md`)

**對應 PRD 版本**：v1.0  
**階段目標**：純靜態多頁網站前端架構設計（零框架、零編譯工具、零外部 UI 套件）  
**預定專案位置**：`frame-and-ink-studio/`

---

## 1. 專案多頁檔案目錄結構樹

專案採用扁平化單層根目錄架構，所有頁面、樣式、腳本與視覺資產皆透過**同層相對路徑**互相引用（嚴禁使用 `/` 開頭之根目錄絕對路徑，確保本機雙擊開啟及 GitHub Pages 子目錄部署皆可正常瀏覽）。

    frame-and-ink-studio/
    ├── index.html          # 首頁：品牌 10 秒定位、核心優勢、精選 3 件作品與委託導流
    ├── team.html           # 創作團隊：雙軌協作理念、3 位核心創作者分工與版權保密承諾
    ├── services.html       # 服務項目：3 大報價方案、4 階段流程、4 題 FAQ 手風琴與 CTA
    ├── contact.html        # 聯絡方式：接案檔期與對焦卡、7 欄詢價表單與前端模擬送出回饋
    ├── style.css           # 全站共用外部樣式表（原生效能 CSS3，含 :root 系統與 RWD 斷點）
    ├── script.js           # 全站共用外部原生腳本（ES6+，具跨頁 DOM 防錯護欄）
    └── assets/             # 全站唯一圖片與視覺資產資料夾（禁止混用 img/ 等其他目錄）
        ├── hero-storyboard.png
        ├── work-01-dining.png
        ├── work-02-music.png
        ├── work-03-exhibition.png
        ├── team-01-lead-illustrator.png
        ├── team-02-storyboard-artist.png
        └── team-03-frame-animator.png

### 技術合規確認（負向約束檢核）
- **絕無建置與套件產物**：目錄內嚴禁出現 `package.json`、`package-lock.json`、`node_modules/`、Vite/Webpack 設定檔或任何前端框架原始碼。
- **絕無第三方 CSS/JS 框架**：不使用 Tailwind CSS、Bootstrap、SCSS/Sass、jQuery 或外部動畫函式庫。
- **HTML 純淨分離規範**：4 份 `.html` 檔僅允許引用 Google Fonts 字體樣式表、`style.css` 與 `script.js`（搭配 `defer`），嚴禁出現任何行內 `style` 屬性、內嵌樣式區塊或內嵌腳本區塊。

---

## 2. 全站色彩計畫、`style.css` `:root` 變數命名規範與 RWD 斷點規劃

### 2.1 全站色彩計畫與 `:root` CSS 變數命名規範

全站視覺定調為「**亮底墨線編輯感（Light Editorial Paper & Ink）**」，統一採用 `0px` 俐落直角與 `1px` 細墨線分隔結構。`style.css` 檔案頂端將統一宣告以下 `:root` 設計系統變數：

| 變數分類 | 變數名稱 | 規劃數值／定義基準 | 職責與使用規範 |
| :--- | :--- | :--- | :--- |
| **核心色彩** | `--bg-paper` | `#F5F1E8`（畫紙底色 Warm Rice Paper） | 全站主要背景色，營造暖紙手繪閱讀亮度 |
| **核心色彩** | `--ink-primary` | `#1C1B19`（濃墨主色 Sumi Ink Black） | 主標題、內文、導覽列與 `1px` 結構格線主色 |
| **核心色彩** | `--accent-vermilion` | `#C84B31`（朱砂紅強調色 Vermilion Seal） | 主 CTA 實心按鈕、分鏡編號高亮、`.active` 標記與表單錯誤提示 |
| **衍生輔色** | `--ink-muted` | `rgba(28, 27, 25, 0.68)`（淡墨輔色） | 副標、欄位說明文字、次要註解（維持高對比度） |
| **衍生輔色** | `--ink-hairline` | `rgba(28, 27, 25, 0.22)`（淡墨細線） | 卡片內部次級分隔線、表格橫線與輸入框預設底線 |
| **衍生輔色** | `--paper-elevated` | `#FBF9F4`（微亮畫紙色） | 表單輸入區底色、模擬送出確認卡片與選中方案之輕微層次區隔 |
| **衍生輔色** | `--accent-vermilion-hover` | `#AE3D26`（深朱砂互動色） | 主 CTA 按鈕 Hover / Focus 狀態回饋 |
| **字體家族** | `--font-serif` | `'Noto Serif TC', 'Cormorant Garamond', Georgia, serif` | 頁面主標、區塊標題、引文與創作理念 |
| **字體家族** | `--font-sans` | `'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif` | 正文段落、方案規格、FAQ 內文與表單控制項 |
| **字體家族** | `--font-mono` | `'JetBrains Mono', ui-monospace, monospace` | 分鏡標記（如 `FRAME 01`）、工期數據、交付格式與頁碼標籤 |
| **幾何框線** | `--radius-none` | `0px` | 全站所有卡片、按鈕、圖片框、輸入欄位強制套用直角 |
| **幾何框線** | `--border-ink` | `1px solid #1C1B19` | 卡片外框、格線分隔與次要按鈕框線 |
| **幾何框線** | `--border-accent` | `1px solid #C84B31` | 錯誤輸入框強調、重點標籤與精選邊框 |
| **容器與間距** | `--container-max` | `1200px` | 全站主容器最大寬度（水平置中） |
| **容器與間距** | `--gutter-x` | `24px`（手機斷點調整為 `16px`） | 容器左右安全內距 |
| **容器與間距** | `--space-section` | `72px`（手機斷點調整為 `48px`） | 各主要內容區塊上下垂直留白 |
| **容器與間距** | `--space-card` | `28px`（手機斷點調整為 `20px`） | 卡片與資訊框標準內距 |
| **逐幀動態** | `--transition-step` | `180ms steps(4, end)` | 僅供卡片 Hover 位移、導覽墨線展開使用，呼應逐幀定格感 |

### 2.2 RWD 媒體查詢斷點規劃與版面配置策略

全站採用 Flexbox 與 CSS Grid 搭配兩階明確斷點，確保所有裝置維持紙本分鏡般的閱讀秩序：

1. **桌面寬螢幕基準（`> 1024px`）**
   - 主容器寬度上限 `1200px`，左右保留 `24px` 安全邊距。
   - **首頁 Hero**：雙欄非對稱配置（左側文案與雙 CTA 約佔 55%，右側分鏡主視覺佔 45%）。
   - **多欄卡片網格**：核心優勢（3 欄）、精選代表作品（3 欄）、創作團隊（3 欄）、服務方案（3 欄）均採 3 欄等高 Grid，卡片之間以 `1px` 墨線邊框與間距區隔。
   - **合作流程**：4 欄橫向步驟格線（`01` 至 `04`）。
   - **聯絡頁主體**：雙欄配置（左側約 38% 為檔期與預約 `aside` 資訊卡，右側約 62% 為 7 欄位表單）。
   - **導覽列**：水平單列呈現，左側品牌識別、右側完整顯示 4 個分頁連結。

2. **平板過渡斷點（`@media (max-width: 1024px)`）**
   - 3 欄卡片網格（優勢摘要、代表作品、創作團隊、服務方案）降為 **2 欄排列**，避免單卡過窄導致中文字行斷行破碎。
   - 4 階段合作流程降為 **2 × 2 網格排列**。
   - 首頁 Hero 調整為 1 : 1 雙欄或緊湊排版；聯絡頁資訊卡與表單調整欄寬比例（42% / 58%）或依視窗寬度準備堆疊。

3. **手機單欄強制斷點（`@media (max-width: 768px)`）**
   - **全面單欄垂直堆疊**：首頁 Hero、3 欄網格、4 階段流程、聯絡頁雙欄與表單內並排欄位**一律強制轉為單欄（1fr）**。
   - **導覽列切換為漢堡抽屜**：隱藏桌面橫向清單，顯示漢堡選單按鈕（含 `aria-expanded` 狀態切換），展開後以 `1px` 墨線隔開 4 個垂直導覽項目，確保指尖觸控面積（最小高度 `44px`）。
   - **字級與留白收斂**：縮減主標題字級與區塊上下間距（`--space-section` 降至 `48px`、`--gutter-x` 降至 `16px`），避免水平捲動溢位。

4. **動態邊界與穩定性規範**
   - **動態表現區**：作品與服務卡片在 Hover 或捲動進場時套用 `steps()` 階梯微幅位移或墨線強調；捲動進場僅針對 `.reveal-on-scroll` 區塊在進入視窗後加上 `.is-visible`。
   - **絕對穩定區**：`services.html` 方案規格數據與 FAQ 手風琴展開內文、`contact.html` 表單輸入框與驗證提示區**嚴禁任何閃爍、跳動或自動位移動畫**。
   - **減少動態偏好支援**：當系統開啟減少動態設定（`prefers-reduced-motion: reduce`）時，停用階梯轉場並直接顯示所有進場區塊。

---

## 3. 四個分頁區塊拆解、跨頁導航規範與 `script.js` 互動規劃

### 3.1 跨頁共用導覽列（Navbar）與頁尾（Footer）語意結構與 Class 命名規範

#### 共用頁首導覽結構（`header.site-header`）
- **結構階層**：
  - 外層語意容器：`header.site-header`（置頂固定或黏貼導覽，底部帶 `1px solid #1C1B19` 細墨線）
  - 內層對齊容器：`.container.header-inner`（Flexbox 兩端對齊）
  - 左側品牌識別：`a.brand-mark`（指向 `index.html`），內部包含兩組標籤：`span.brand-seal`（朱砂紅印章方塊或紋章標記）與 `span.brand-name`（「墨與幀工作室 Frame & Ink Studio」）
  - 手機版開合按鈕：`button.nav-toggle`（預設 `type="button"`、`aria-expanded="false"`、`aria-controls="primary-nav"`、`aria-label="開啟或關閉主導覽選單"`），內部包含三條 `span.nav-toggle-bar` 墨線構成漢堡圖示
  - 導覽容器：`nav.site-nav#primary-nav`（含 `aria-label="主導覽列"`）
  - 導覽清單：`ul.nav-list` > 4 組 `li.nav-item` > `a.nav-link`：
    1. `首頁` → `index.html`
    2. `創作團隊` → `team.html`
    3. `服務項目` → `services.html`
    4. `聯絡方式` → `contact.html`
- **跨頁 `.active` 規範**：
  - 每個 HTML 檔案各自於當前對應的 `a.nav-link` 手動加上 `class="nav-link active"` 與 `aria-current="page"`。
  - `.nav-link.active` 樣式規範：呈現朱砂紅（`#C84B31`）文字高亮與底部實線標記（或左側朱砂標點），讓訪客一眼辨識所在分頁。

#### 共用頁尾結構（`footer.site-footer`）
- **結構階層**：
  - 外層語意容器：`footer.site-footer`（頂部帶 `1px solid #1C1B19` 墨線）
  - 內層格線：`.container.footer-grid`（桌面 3 欄配置：品牌定位欄、4 頁快速導覽欄、聯絡與社群欄）
    - 品牌定位欄：工作室名稱與定位標語「手繪墨線質感 × 逐幀動態敘事」
    - 快速導覽欄：`nav.footer-nav`（含 `index.html`、`team.html`、`services.html`、`contact.html`）
    - 聯絡與社群欄：Email 連結 `hello@frameandink.studio`、社群連結（Instagram / Behance，標註外部連結無障礙屬性）
  - 頁尾底部列：`.container.footer-bottom`
    - 左側版權宣告：`© 2026 墨與幀工作室 Frame & Ink Studio`
    - 右側固定返回連結：`a.footer-back-link`，文字固定為 **「返回作品集」**，路徑採用相對路徑 `../index.html`（待確認是否需暫時改為 `#portfolio`）。

---

### 3.2 四個分頁 Section 階層拆解

#### Page 1：`index.html`（首頁）
`main#main-content` 下依序包含 4 個核心 `section`：
1. **`section.hero-section`**（頂部 Hero 主視覺區）
   - 左側內容欄（`.hero-copy`）：
     - 分鏡標記 `p.frame-tag`（等寬字體 `FRAME 01 / STORYBOARD`）
     - 主標題 `h1.hero-title`（清楚傳遞「手繪墨線質感 × 逐幀動態敘事」）
     - 10 秒核心定位導言 `p.hero-lead`（說明手繪溫度結合商業交期與逐幀動態的價值主張）
     - 雙 CTA 按鈕組 `.cta-group`：主 CTA `a.btn.btn-primary`（「立即洽詢委託」，朱砂紅實心，導向 `contact.html`）、次 CTA `a.btn.btn-secondary`（「瀏覽服務與報價」，墨線框，導向 `services.html`）
   - 右側視覺欄（`figure.hero-visual`）：
     - 引用 `./assets/hero-storyboard.png`，搭配分鏡圖框標記 `figcaption.frame-caption`
2. **`section.advantages-section`**（核心優勢 3 欄摘要區）
   - 區塊標頭 `.section-header`（分鏡標記 `FRAME 02 / CORE PROMISE` + `h2` 標題）
   - 3 欄網格 `.grid-3` 放置 3 張 `article.advantage-card`（`1px` 細墨線直角框）：
     - 優勢 01：手繪紙感與逐幀節奏
     - 優勢 02：商業交期控管與雙重品管
     - 優勢 03：多平台比例與無縫循環交付
3. **`section.featured-works-section`**（精選代表作品區，固定 3 件）
   - 區塊標頭 `.section-header`（分鏡標記 `FRAME 03 / SELECTED WORKS` + `h2` 標題）
   - 3 欄網格 `.grid-3` 放置 3 張 `article.work-card`，每張必須結構化包含 **5 項固定欄位**：
     1. 作品縮圖／模擬分鏡預覽（`figure.work-thumb` 引用 `./assets/work-01~03.png`）
     2. 專案名稱（`h3.work-title`）
     3. 客戶／產業類型（`dd`：生活風格餐飲、獨立音樂發行、藝文策展）
     4. 專案媒材（`dd`：如「墨線插畫＋15 秒逐幀 Loop 動態」）
     5. 預估工期（`dd`：如「3～4 週」）
   - 區塊底部導流列 `.section-footer-note`：簡潔說明專案皆可客製規格，附連結 `a.text-link` 前往 `services.html` 查看詳細報價方案。
4. **`section.cta-banner`**（底部轉換 CTA 橫幅）
   - 標記 `FRAME 04 / START A PROJECT` + 標題與副標引導 + 導向 `contact.html` 的主 CTA 按鈕（「填寫委託詢價或預約 15 分鐘線上對焦」）。

#### Page 2：`team.html`（創作團隊）
`main#main-content` 下依序包含 3 個核心 `section`：
1. **`section.page-hero`**（頁面主標與創作理念區）
   - 分鏡標記 `FRAME 01 / CREATIVE TEAM`
   - 主標題 `h1` 與雙軌創作理念說明（闡明「手繪插畫與角色」與「分鏡腳本與逐幀動態」雙軌並重、非一人單打獨鬥的穩定產製架構）。
2. **`section.team-section`**（核心創作者卡片區，共 3 位）
   - 3 欄網格 `.grid-3` 放置 3 張 `article.member-card`，每張包含專屬插畫肖像（`./assets/team-01~03.png`）、分鏡編號標籤、職稱分工、擅長媒材／技術、負責環節與創作者簡介：
     1. **主創插畫與視覺指導（1 位）**：主視覺構圖、手繪墨線質感與色彩設定。
     2. **角色設定與分鏡腳本師（1 位）**：角色 IP 造型、動態分鏡腳本（Storyboard）與敘事節奏。
     3. **逐幀動態與後製合成師（1 位）**：Frame-by-Frame 動畫繪製、節奏微調與多平台規格輸出。
3. **`section.standards-section`**（跨職能協作準則與版權授權承諾區）
   - 採 2 欄條列式直角規格卡 `.grid-2`：
     - 左卡（`article.standard-card`）：**跨職能雙重品管機制**（說明分鏡草圖到完稿輸出各階段的內部交叉檢核流程，確保商業檔期不失控）。
     - 右卡（`article.standard-card`）：**原創版權與商業保密承諾**（明確保障客戶商業用途授權範圍及未公開專案之檔案保密原則）。
   - 區塊底部附前往 `services.html` 與 `contact.html` 的輔助行動按鈕。

#### Page 3：`services.html`（服務項目）
`main#main-content` 下依序包含 5 個核心 `section`：
1. **`section.page-hero`**（頁面主標與報價透明度導言）
   - 分鏡標記 `FRAME 01 / SERVICES & PRICING`
   - 主標題 `h1` 與透明度導言（說明公開起步級距、交付規格與修改上限的目的，協助客戶於洽詢前快速對齊預期）。
2. **`section.pricing-section`**（3 大核心服務方案卡片區）
   - 3 欄網格 `.grid-3` 放置 3 張 `article.plan-card`，每張卡片內部以定義清單（`dl.spec-list`）結構化列出 **5 項固定欄位**（適用對象、起步預算級距、預估製作週數、交付檔案規格、修改次數上限）：
     - **方案 A｜品牌主視覺與插畫設計**：新創商品上市／書封／活動海報；`NT$35,000 起`；`2～3 週`；高解析印刷檔（AI/PSD/PDF）與社群裁切圖；`2 次` 階段性微調修改。
     - **方案 B｜角色與逐幀動態短片（15～30 秒）**：社群 Reels/Shorts 宣傳／音樂與展覽動態預告；`NT$55,000 起`；`3～5 週`；`16:9 橫式、9:16 直式與無縫 Loop 循環` MP4/MOV 檔；草圖與動態測試階段共 `2 次` 修改。
     - **方案 C｜品牌視覺延伸與完整套組**：完整季度行銷企劃／品牌重塑；`NT$85,000 起`；`4～6 週`；靜態主視覺、角色貼圖／元件庫與 `2 支短動態`；`3 次` 階段修改。
3. **`section.workflow-section`**（製作合作流程 4 階段時間軸）
   - 4 欄橫向步驟格 `.grid-4`（依序編排 `article.step-card`，標註 `STEP 01`～`STEP 04`）：
     - `01` 需求對焦與報價確認
     - `02` 風格定調與動態分鏡草圖（第一次確認）
     - `03` 正式繪製與逐幀動態製作（第二次微調）
     - `04` 完稿驗收與多規格交付
4. **`section.faq-section`**（FAQ 手風琴摺疊區，固定 4 題）
   - 以 `.faq-list` 容納 4 組 `article.faq-item`（標題按鈕 `button.faq-trigger` 搭配 `aria-expanded`、`aria-controls` 與摺疊回答容器 `.faq-panel`）：
     1. 什麼情況算「微調修改」，什麼情況算「大改」與額外計費？
     2. 商用授權範圍包含哪些平台？買斷原始檔如何計算？
     3. 如果有急件需求（2 週內上線），工作室可以承接嗎？
     4. 我們還沒有完整腳本，只有初步產品想法也能委託嗎？
5. **`section.cta-banner`**（頁尾引導 CTA）
   - 引導客戶帶著選定方案前往 `contact.html` 填寫委託詢價表單。

#### Page 4：`contact.html`（聯絡方式）
`main#main-content` 下依序包含頁面主標區與雙欄主內容網格：
1. **`section.page-hero`**（聯絡頁面主標區）
   - 分鏡標記 `FRAME 01 / BOOKING & INQUIRY`
   - 主標題 `h1` 與簡短說明（引導客戶填寫關鍵時程與預算，或預約 15 分鐘線上需求對焦）。
2. **`div.contact-layout`**（雙欄主內容佈局，左側為資訊卡 `aside`，右側為表單 `section`）
   - **左側：`aside.schedule-card`**（檔期狀態與線上對焦資訊卡）
     - 醒目檔期狀態標籤 `.status-badge`（例如：「目前開放預約下個月製作檔期」）
     - 工作室所在區域說明、15 分鐘線上視訊／文字對焦流程簡介
     - 直接聯絡 Email（`hello@frameandink.studio`）與社群管道（Instagram / Behance）
   - **右側：`section.inquiry-section`**（委託詢價表單與回饋區）
     - 表單 `form#inquiry-form`（設定 `novalidate` 由原生 JS 統一呈現一致風格的錯誤驗證），嚴格包含 **7 項明確欄位**，每項均具對應的 `label`（含 `for` 屬性）與錯誤訊息槽 `.field-error`：
       1. **聯絡人姓名／品牌名稱**：單行文字輸入框（必填）
       2. **聯絡 Email**：Email 輸入框（必填，格式驗證）
       3. **專案類型**：下拉選單（必填；`品牌主視覺與插畫設計`、`角色與逐幀動態短片`、`品牌視覺延伸套組`、`其他客製合作`）
       4. **預算級距**：下拉選單（必填；`NT$35,000 – 50,000`、`NT$50,000 – 80,000`、`NT$80,000 – 120,000`、`NT$120,000 以上 / 尚待評估`）
       5. **預計交件時程**：日期輸入框（選填或依規格選擇預計上線／交件日）
       6. **專案背景與需求簡述**：多行文字框（供填寫產品用途、平台規格與參考氛圍）
       7. **附加選項勾選框**：複選框（「我希望先預約 15 分鐘線上需求對焦會議」）
     - 送出按鈕：`button.btn.btn-primary`（「送出委託需求摘要」）
     - **純前端送出回饋容器 `#form-success-card`**（初始設定 `hidden` 屬性隱藏）：
       - 驗證通過後由 `script.js` 填入訪客剛提交的專案類型、預算級距、預計交件時程與是否預約 15 分鐘對焦摘要，顯示「模擬送出成功確認卡片」。
       - 卡片內建兩個操作控制項：「一鍵開啟 `mailto:` 寄送需求摘要」連結按鈕（動態帶入主旨與格式化需求內容）、「重新填寫表單」按鈕（重置表單並還原輸入視圖）。

---

### 3.3 外部共用 `script.js` 功能模組與基礎導覽列選單開合規劃

`script.js` 採單一 IIFE 或 `DOMContentLoaded` 統一入口架構，遵循**跨頁防錯護欄原則**：所有模組初始化前必先檢查目標 DOM 節點是否存在，若為 `null` 則立即略過，確保 4 個分頁在無對應元件時 Console 零報錯。

1. **模組一：手機版導覽列選單開合（全站共用）**
   - **目標元素**：`.nav-toggle` 按鈕與 `#primary-nav`（`.site-nav`）導覽清單。
   - **互動邏輯**：
     - 點擊 `.nav-toggle` 時，切換 `#primary-nav` 的展開狀態類別（`.is-open`），並同步反轉按鈕的 `aria-expanded` 屬性（`'true'` / `'false'`）與更新螢幕報讀標籤。
     - 點擊導覽列內任意 `.nav-link` 時，自動收合選單並重設 `aria-expanded="false"`。
     - 監聽鍵盤 `Escape` 鍵：若選單處於開啟狀態，按下 `Escape` 立即關閉並將焦點返回 `.nav-toggle` 按鈕，確保無障礙鍵盤操作體驗。
     - 監聽視窗尺寸變化（`resize` 或 `matchMedia('(min-width: 769px)')`）：當視窗從手機寬度拉寬回桌面寬度時，自動清除 `.is-open` 並重設 `aria-expanded="false"`，避免殘留異常狀態。

2. **模組二：FAQ 手風琴摺疊開合（僅 `services.html` 啟動）**
   - **目標元素**：`.faq-trigger` 按鈕集合與對應 `.faq-panel`。
   - **互動邏輯**：
     - 先檢查頁面上是否存在 `.faq-trigger`，無則直接返回。
     - 點擊問題按鈕時，切換該項目的展開狀態與 `aria-expanded` 布林值，並同步切換對應回答容器 `.faq-panel` 的 `hidden` 屬性（確保平穩展開／收合，內文絕不閃爍或跳動）。

3. **模組三：委託詢價表單驗證與純前端模擬回饋（僅 `contact.html` 啟動）**
   - **目標元素**：`#inquiry-form`、各表單欄位、`#form-success-card`、`#mailto-summary-link` 與 `#reset-form-btn`。
   - **互動邏輯**：
     - 攔截 `submit` 事件預設行為。
     - 依序檢查必填欄位（姓名／品牌名稱、Email、專案類型、預算級距）是否為空，並以標準正規表示式驗證 Email 格式；欄位有效時清除既有錯誤狀態，無效時於對應 `.field-error` 顯示 `--accent-vermilion` (`#C84B31`) 提示文字，並於輸入框加上無效標記（`aria-invalid="true"`）。
     - 若存在驗證錯誤，將視窗聚焦（`focus()`）至**第一個錯誤欄位**並中止送出。
     - 全部驗證通過後：隱藏表單（或收合為已完成狀態）、將填寫欄位摘要寫入 `#form-success-card` 對應佔位標籤、即時組裝帶入主旨與本文的 `mailto:hello@frameandink.studio?...` 連結，最後顯示確認卡片並移動焦點至卡片標題以利閱讀。
     - 點擊「重新填寫表單」時重置欄位、清除錯誤狀態、隱藏確認卡片並恢復表單輸入狀態。

4. **模組四：輕量捲動進場視覺（全站預留擴充架構）**
   - **目標元素**：帶有 `.reveal-on-scroll` 類別之卡片與區塊。
   - **互動邏輯**：
     - 偵測瀏覽器是否支援 `IntersectionObserver` 及使用者是否開啟 `prefers-reduced-motion: reduce`。
     - 若不支援或偏好減少動態，直接為所有目標元素加上 `.is-visible`；反之透過觀察器於元素進入視窗門檻時加上 `.is-visible` 並取消觀察，維持高效能與優雅降級。

---

## 4. 網站所需生成的專屬圖片素材清單

為完整呈現「暖米畫紙底色 `#F5F1E8`、濃墨線條 `#1C1B19`、朱砂紅印章點綴 `#C84B31`」的手繪編輯感，以下 7 張專屬視覺素材皆須生成並儲存於 `./assets/` 目錄中（統一採 `.png` 格式保存線條銳利度與紙紋細節）：

| 序號 | 儲存檔名（相對於專案根目錄） | 套用頁面與位置 | 畫面視覺描述（風格與色調規範） | 建議長寬比 |
| :---: | :--- | :--- | :--- | :---: |
| **1** | `./assets/hero-storyboard.png` | `index.html` 頂部 Hero 右側視覺區 | 編輯誌分鏡稿拼貼構圖：暖米色宣紙畫紙底（`#F5F1E8`）上排列三格連續逐幀動態分鏡線稿，描繪一隻手繪墨線茶杯與飄散墨韻蒸氣的連續動作，旁側點綴細微格線標尺與一枚小巧朱砂紅印章（`#C84B31`），炭墨毛筆與針筆質感，俐落無圓角構圖。 | `4:3` |
| **2** | `./assets/work-01-dining.png` | `index.html` 精選作品卡片 1（生活風格餐飲） | 現代生活風格茶室／餐飲品牌季刊海報插畫：以精細 sumi-ink 濃墨線條繪製手沖茶壺、器皿與窗邊植物光影，暖紙底色結合局部淡墨暈染與一枚朱砂紅限定季節標籤印記，呈現出版級商業主視覺質感。 | `4:3` |
| **3** | `./assets/work-02-music.png` | `index.html` 精選作品卡片 2（獨立音樂發行） | 獨立音樂人單曲專輯封面與動態循環定格畫面：一隻帶有人格化筆觸的手繪墨線黑膠唱盤與飛舞音符軌跡，表現逐幀殘影（onion-skinning）動態節奏，暖米紙底搭配濃墨筆刷與朱砂紅圓形唱針焦點。 | `4:3` |
| **4** | `./assets/work-03-exhibition.png` | `index.html` 精選作品卡片 3（藝文策展） | 城市藝文展覽主視覺插畫：極簡建築幾何與穿梭其中的手繪行者剪影，結合分鏡時間軸標記線條、紙張纖維質感與朱砂紅展演日期方章，展現細膩的平面構成與故事張力。 | `4:3` |
| **5** | `./assets/team-01-lead-illustrator.png` | `team.html` 創作者卡片 1（主創插畫與視覺指導） | 編輯誌風格手繪墨線創作者半身側寫肖像：藝術指導專注俯身於繪圖桌前以沾水筆／毛筆勾勒草圖，周邊散落分鏡紙張，暖米紙底、濃墨線描搭配右下角小幅朱砂紅印章落款。 | `1:1` |
| **6** | `./assets/team-02-storyboard-artist.png` | `team.html` 創作者卡片 2（角色設定與分鏡腳本師） | 編輯誌風格手繪墨線創作者半身側寫肖像：角色與分鏡師手持鉛筆與分鏡夾板，身後牆面貼著角色表情設定草稿與格線，暖米紙底、細緻炭墨線條搭配朱砂紅分鏡編號點綴。 | `1:1` |
| **7** | `./assets/team-03-frame-animator.png` | `team.html` 創作者卡片 3（逐幀動態與後製合成師） | 編輯誌風格手繪墨線創作者半身側寫肖像：動態師於透寫台／數位繪圖螢幕前檢視多張重疊的逐幀動畫草圖（呈現疊影層次），暖米紙底、俐落墨線與朱砂紅時間軸游標點綴。 | `1:1` |

---

## 5. 規格待確認細節提問（於動工切版前與您核對）

在正式生成圖片與撰寫 HTML/CSS/JS 程式碼之前，以下 5 項 PRD 中尚未定案的細節想先向您確認：

1. **團隊成員與精選作品的具體文案命名**：
   - `team.html` 的 3 位核心創作者，是否已有指定的筆名／姓名（或需要由我們擬定一組符合工作室調性的台灣創作者稱謂與經歷）？
   - `index.html` 的 3 件精選代表作品，是否已有指定的真實合作品牌與專案名稱，抑或採用具象化的擬真商業專案案例名稱（例如「山霧茶室 2026 春季企劃」等）？

2. **工作室所在區域、檔期月份與社群連結網址**：
   - `contact.html` 資訊卡需顯示的「工作室所在區域」（例如「台北／可遠端協作」）與「目前可接案月份」（例如「目前開放預約 2027 年 1 月製作檔期」）是否有指定文字？
   - 頁尾與聯絡頁的 Instagram、Behance 社群連結，是否已有確切網址，或先以占位連結（如 `#` 搭配明確無障礙說明或正式佔位 URL）呈現？

3. **頁尾固定「返回作品集」連結路徑確認**：
   - PRD 4.1 載明頁尾「返回作品集」連結路徑為 `../index.html`（或暫以 `#portfolio` 作為佔位符）。請確認本專案正式交付時是採 **`../index.html`**（預設上層存在母作品集頁面）還是改用 **`#portfolio`** 佔位？

4. **`contact.html`「預計交件時程」欄位互動形式**：
   - PRD 4.2 提到 `<input type="date">`（或預計上線月份輸入）。請問偏好使用精確的「年月日日期選擇器」，還是「年月選擇／文字輸入」？另外，是否需要限制不得選擇過去日期（例如動態設定 `min` 為今日），並在距離今日 14 天內時自動顯示「急件提醒小字」？

5. **標題與品牌印章細節確認**：
   - Header 左側品牌識別除了文字「墨與幀工作室 Frame & Ink Studio」外，是否建議搭配一個簡約的朱砂紅方印 SVG 幾何圖標（印刻「墨幀」或幾何畫框線條，純無行內樣式寫法）來強化「紙本編輯與印章落款」的品牌記憶點？