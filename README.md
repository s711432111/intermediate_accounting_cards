# 中級會計學單頁教學圖卡系列 (Intermediate Accounting Visual Cards)

> **結構化、高顏值、分階段協作** 的中級會計學單頁視覺學習圖卡專案。  
> 融合「現代模組化管線排版」與「經典新聞紙財經配色」，每單元皆包含單頁 A4 直式 HTML 結構圖卡與日系手帳生動圖卡 (PNG)。

---

## 🌟 專案精華一覽 (Gallery)

| 編號 | 準則章節 | 知識點主題 | 單頁 A4 結構圖卡 (HTML) | 日系手帳生動圖卡 (PNG) |
| :---: | :---: | :--- | :---: | :---: |
| **01** | **IFRS 15** (第18章) | [客戶合約收入：五步驟模型與交易價格分攤](html/01_ch18_revenue_five_steps.html) | [📄 A4 網頁預覽](html/01_ch18_revenue_five_steps.html) | [🖼️ 手帳圖卡檢視](png/01_ch18_revenue_five_steps.png) |
| **02** | **IFRS 9** (第6章) | [金融資產三分類決策樹：AC、FVOCI、FVPL](html/02_ch06_financial_assets_classification.html) | [📄 A4 網頁預覽](html/02_ch06_financial_assets_classification.html) | [🖼️ 手帳圖卡檢視](png/02_ch06_financial_assets_classification.png) |
| **03** | **IAS 41** (第10章) | [生物資產與農產品：生長、收穫與衡量](html/03_ch10_biological_assets_ias41.html) | [📄 A4 網頁預覽](html/03_ch10_biological_assets_ias41.html) | [🖼️ 手帳圖卡檢視](png/03_ch10_biological_assets_ias41.png) |

> 💡 **首頁入口**：開啟專案根目錄的 [`index.html`](index.html)，即可享有統一整合的瀏覽體驗，支援一鍵跳轉與線上預覽！

---

## 🎨 兩大專屬圖卡規格 (Visual Card Specifications)

1. **單頁 A4 直式 HTML 圖卡 (`html/`)**
   - 遵循專案專屬 Skill `accounting-html-card`。
   - 固定 A4 直式比例（$1 : 1.414$），外容器 `794px × 1123px` 且 `overflow: hidden`，絕不跑版或出現捲軸。
   - **現代模組化排版 ＋ 經典財經配色**（新聞紙米白 `#fdfbf7`、深藏青 `#1c2d42`、酒紅 `#8b1e1e`、暖金 `#735a3a`）。
   - 無外連插圖，所有圖表皆由純 CSS/SVG/KaTeX 排版。
2. **AI 日系手帳生動圖卡 (`png/`)**
   - 遵循專案專屬 Skill `accounting-png-card`。
   - 定稿為 **風格 A 日系淡雅手帳風（Gentle Pastel Stationery）**：燕麥奶底、淡櫻花粉紙膠帶、便條紙、呆萌 Q 版 Chibi 會計吉祥物小助手。
   - 語言嚴格落實**繁體中文為主、專業準則代碼使用英文**。

---

## 📁 專案目錄結構

```text
intermediate_accounting_cards/
├── index.html       # 專案首頁導覽（支援 GitHub Pages 線上瀏覽）
├── README.md        # 專案說明文件
├── AGENTS.md        # 專案規範與 AI 代理人標準工作流守則
├── .agent/          # 專案專屬 Skills 定義
│   └── skills/
│       ├── accounting-html-card/   # 階段 2 HTML 專屬規範手冊
│       └── accounting-png-card/    # 階段 3 PNG 專屬提示詞手冊
├── html/            # 單頁 A4 直式 HTML 圖卡
│   ├── 01_ch18_revenue_five_steps.html
│   ├── 02_ch06_financial_assets_classification.html
│   └── 03_ch10_biological_assets_ias41.html
└── png/             # AI 日系手帳風生動圖卡
    ├── 01_ch18_revenue_five_steps.png
    ├── 02_ch06_financial_assets_classification.png
    └── 03_ch10_biological_assets_ias41.png
```

---

## 🚀 部署至 GitHub Pages 方式

1. 將本專案上傳至您的 GitHub 儲存庫（Repository）。
2. 進入儲存庫的 **Settings** $\rightarrow$ **Pages**。
3. 在 **Build and deployment** 下的 **Branch** 選擇 `main` 分支與 `/(root)` 目錄，點擊 **Save**。
4. 稍等數十秒後，即可透過 GitHub 給予的專屬網址直接線上瀏覽全系列圖卡！

---

## 📜 專案版權與授權

本專案之會計準則說明遵循國際財務報導準則（IFRS）與國際會計準則（IAS），內容以教學與學術研究用途為主。
