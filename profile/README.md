# 客家話計算語言學工作組 · HakkaCL

致力於客家話開源語料、音韻研究與計算語言學工具建設。  
*Open-source corpora, phonological research, and computational tools for Hakka varieties.*

### 加入我們 · Join Us

我們正在招募志願者！歡迎流利講客家話（不限腔調）、願以客家話打字寫客文的夥伴加入；具程式開發、NLP 或語音技術背景更佳。

*We are looking for fluent Hakka speakers (any variety) willing to type and write in Hakka. Backgrounds in coding, NLP, or speech processing are a plus.*

---

## 專案導覽 · Repositories

### 工具庫 · Toolkits

- **[`to-hakka`](https://github.com/HakkaCL/to-hakka) · 客家話漢字轉拼音工具程式庫**<br>
  標準惠陽腔漢字注音（11,855 字 / 26,348 詞），支援簡繁輸入、詞級多音消歧、擴展客拼與 IPA 輸出；Python / npm / Rust 零依賴
- **[`hakka`](https://github.com/HakkaCL/hakka) · 客家話計算語言學工具程式庫**<br>
  擴展客拼 / IPA / 廣東客拼 / 香港羅馬字無損互轉、多點連讀變調引擎，以及 229 個客家方言點音系與字詞典；`PyHakka` / `@hakkacl/hakka` / `hakka`

### 輸入法 · Input Methods

- **[`rime-hakka`](https://github.com/HakkaCL/rime-hakka) · 客家話 Rime 輸入方案**<br>
  標準惠陽腔客家話輸入方案（9,852 單字 / 26,634 詞彙），採用擴展客拼，支援民間拼寫、普通話反查與東風破一鍵安裝
- **[`rime-hakka-web`](https://github.com/HakkaCL/rime-hakka-web) · 客家話網頁輸入法**<br>
  免安裝的網頁試打版；沿用 `rime-hakka` 詞典與 `.gram` 語法模型，支援十個方言點、帶調候選與智慧整句（[線上試打](https://hakkacl.github.io/rime-hakka-web/)）

### 語言數據庫 · Datasets

- **[`Hakka-Char-Tables`](https://github.com/HakkaCL/Hakka-Char-Tables) · 客家話字音表**<br>
  10 個方言點、64,855 條讀音記錄（簡繁兼收，含擴展客拼、聲韻調切分與 IPA，CC BY 4.0）
- **[`Hakka-Word-Tables`](https://github.com/HakkaCL/Hakka-Word-Tables) · 客家話詞音表**<br>
  9 個方言點、120,189 條／111,692 詞形（涵蓋一般多字詞、熟語、諺語、歇後語與語法框式）

### 歷時推導與工具鏈 · Historical Phonology & Tooling

- **[`Hakka-TshetUinh`](https://github.com/HakkaCL/Hakka-TshetUinh) · 客家話《切韻》推導庫**<br>
  覆蓋 10 個客家方言點的可執行 `tshet-uinh` 歷時音韻推導器、《廣韻》語音畫像、嚴格例外字庫與跨點音變總矩陣
- **[`Sinitic-Lexicon-Skills`](https://github.com/HakkaCL/Sinitic-Lexicon-Skills) · 方言計算語言學通用 Agent Skills**<br>
  面向漢語各主要方言的 Agent Skills 與獨立 CLI：紙本 OCR 建表、多引擎校勘、多音詞表消歧、簡繁校驗與《切韻》推導

---

## 套件發佈 · Packages

- **`to-hakka`**<br>
  [![PyPI](https://img.shields.io/pypi/v/to-hakka)](https://pypi.org/project/to-hakka/) [![npm](https://img.shields.io/npm/v/to-hakka)](https://www.npmjs.com/package/to-hakka) [![crates.io](https://img.shields.io/crates/v/to-hakka)](https://crates.io/crates/to-hakka)
- **`hakka`** (`PyHakka` / `@hakkacl/hakka` / `hakka`)<br>
  [![PyPI](https://img.shields.io/pypi/v/PyHakka)](https://pypi.org/project/PyHakka/) [![npm](https://img.shields.io/npm/v/@hakkacl/hakka)](https://www.npmjs.com/package/@hakkacl/hakka) [![crates.io](https://img.shields.io/crates/v/hakka)](https://crates.io/crates/hakka)
- **`rime-hakka`** (Rime / 東風破 Plum)<br>
  [![GitHub Release](https://img.shields.io/github/v/release/HakkaCL/rime-hakka)](https://github.com/HakkaCL/rime-hakka/releases)

---

## 核心規範與文檔 · Specifications

- **[擴展客家語拼音方案（擴展客拼，H++）](https://github.com/HakkaCL/hakka/blob/main/docs/hpp-spec.md)** — 統一覆蓋各客家方言點的音位拼寫與 IPA 對應規範
- **[標準惠陽腔音系規範](https://github.com/HakkaCL/to-hakka/blob/main/docs/huiyang-standard.md)** — `to-hakka` 與 `hakka` 預設標準腔調（六調 `44/11/31/53/1/5`，泥來分立）
- **[連讀變調與音段同化規則](https://github.com/HakkaCL/hakka/blob/main/docs/sandhi-rules.md)** — 梅縣、五華、長汀、臺灣四縣、臺灣海陸與大埔百侯變調規則形式化說明
- **[字音表欄位規範](https://github.com/HakkaCL/Hakka-Char-Tables/blob/main/docs/schema.md)** · **[詞音表欄位規範](https://github.com/HakkaCL/Hakka-Word-Tables/blob/main/docs/schema.md)** — 統一 TSV 欄位結構、繁簡標記與出處體例
- **[跨十點中古至現代音變對照總矩陣](https://github.com/HakkaCL/Hakka-TshetUinh/blob/main/synthesis/sound_laws.md)** — 調類、聲母與各韻攝之跨方言點演變對照
