# 客家話計算語言學工作組 · HakkaCL

致力於客家話的音韻規範、開源字詞語料庫、歷時音韻推導與客家話的計算語言學工具建設。  
*Open-source phonological standards, lexical datasets, historical derivations, and computational linguistics toolkits for Hakka Languages.*

---

## 專案導覽 · Repositories

### 工具庫 · Toolkits

| 倉庫 | 定位 | 核心內容 |
|---|---|---|
| [`to-hakka`](https://github.com/HakkaCL/to-hakka) | **客家話漢字轉拼音工具** | 標準惠陽腔漢字注音（11,855 字 / 26,348 詞），支援簡繁輸入、詞級多音消歧、HPS-Ext 與 IPA 輸出；Python / npm / Rust 零依賴 |
| [`hakka`](https://github.com/HakkaCL/hakka) | **客家話計算語言學工具庫** | HPS-Ext / IPA / 廣東客拼 / 香港羅馬字無損互轉、多點連讀變調引擎，以及 229 個客家方言點音系與字詞典；`PyHakka` / `@hakkacl/hakka` / `hakka` |

### 語言數據庫 · Datasets

| 倉庫 | 定位 | 規模與覆蓋 |
|---|---|---|
| [`Hakka-Char-Tables`](https://github.com/HakkaCL/Hakka-Char-Tables) | **客家話字音表** | 10 個方言點、64,855 條讀音記錄（簡繁兼收，含 HPS-Ext 客拼、聲韻調切分與 IPA，CC BY 4.0） |
| [`Hakka-Word-Tables`](https://github.com/HakkaCL/Hakka-Word-Tables) | **客家話詞音表** | 9 個方言點、120,189 條／111,692 詞形（涵蓋一般多字詞、熟語、諺語、歇後語與語法框式） |

### 歷時推導與工具鏈 · Historical Phonology & Tooling

| 倉庫 | 定位 | 核心內容 |
|---|---|---|
| [`Hakka-TshetUinh`](https://github.com/HakkaCL/Hakka-TshetUinh) | **客家話《切韻》推導庫** | 覆蓋 10 個客家方言點的可執行 `tshet-uinh` 歷時音韻推導器、《廣韻》語音畫像、嚴格例外字庫與跨點音變總矩陣 |
| [`Sinitic-Lexicon-Skills`](https://github.com/HakkaCL/Sinitic-Lexicon-Skills) | **方言計算語言學通用 Agent Skills** | 面向漢語各主要方言的 Agent Skills 與獨立 CLI：紙本 OCR 建表、多引擎校勘、多音詞表消歧、簡繁校驗與《切韻》推導 |

---

## 套件發佈 · Packages

| 專案 | npm | crates.io | Python |
|---|---|---|---|
| **`to-hakka`** | [![npm](https://img.shields.io/npm/v/to-hakka)](https://www.npmjs.com/package/to-hakka) | [![crates.io](https://img.shields.io/crates/v/to-hakka)](https://crates.io/crates/to-hakka) | [`to-hakka` (source)](https://github.com/HakkaCL/to-hakka/tree/main/python) |
| **`hakka`** | [![npm](https://img.shields.io/npm/v/@hakkacl/hakka)](https://www.npmjs.com/package/@hakkacl/hakka) | [![crates.io](https://img.shields.io/crates/v/hakka)](https://crates.io/crates/hakka) | [`PyHakka` (source)](https://github.com/HakkaCL/hakka/tree/main/python) |

---

## 核心規範與文檔 · Specifications

- **[客家語拼音擴展方案規範（HPS-Ext）](https://github.com/HakkaCL/hakka/blob/main/docs/hps-ext-spec.md)** — 統一覆蓋各客家方言點的音位拼寫與 IPA 對應規範
- **[標準惠陽腔音系規範](https://github.com/HakkaCL/to-hakka/blob/main/docs/huiyang-standard.md)** — `to-hakka` 與 `hakka` 預設標準腔調（六調 `44/11/31/53/1/5`，泥來分立）
- **[連讀變調與音段同化規則](https://github.com/HakkaCL/hakka/blob/main/docs/sandhi-rules.md)** — 梅縣、五華、長汀、臺灣四縣、臺灣海陸與大埔百侯變調規則形式化說明
- **[字音表欄位規範](https://github.com/HakkaCL/Hakka-Char-Tables/blob/main/docs/schema.md)** · **[詞音表欄位規範](https://github.com/HakkaCL/Hakka-Word-Tables/blob/main/docs/schema.md)** — 統一 TSV 欄位結構、繁簡標記與出處體例
- **[跨十點中古至現代音變對照總矩陣](https://github.com/HakkaCL/Hakka-TshetUinh/blob/main/synthesis/sound_laws.md)** — 調類、聲母與各韻攝之跨方言點演變對照
