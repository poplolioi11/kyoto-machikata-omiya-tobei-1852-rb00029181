# 京都大學附屬圖書館藏《宗門證状（近江屋藤兵衛）》忍性寺證書與包紙（嘉永五年，RB00029181）

A certificate of religious affiliation for Ōmiya Tōbei in Kyoto and its wrapper, 1852 (Kyoto University Main Library, RB00029181)

**v0.2.0 · 曲宸宇 / Chu, Chen-Yu** · [ORCID](https://orcid.org/0009-0003-9738-6914)

忍性寺向年寄與町中出具的宗門證狀，把住所、借屋關係和人名寫成三行階梯狀的墨書。包紙另有兩短行記錄同一屋號和姓名。本版依京都町方文書的兩幅影像轉錄，對照姓名首字與年記月份的不同讀法，並把印記與正文分開，便於查考京都町內的借住與宗門證明。

A Kyoto certificate from the temple 忍性寺 sets out a street address, tenancy and personal name in three descending lines. The wrapper repeats the house name and given name on separate lines. This dataset transcribes the wrapper and the certificate, locates the seal and records alternative readings of the personal name and the month.

## 查讀順序 / Reading the documents

| 影幅 | Document | 館藏定位 |
| --- | --- | --- |
| [p001](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029181/canvas/p1) | 包紙 · Wrapper | GB/374/キ1/F-106 |
| [p002](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029181/canvas/p2) | 宗門證狀 · Certificate | GB/374/キ1/F-106 |

2 幅，20 個轉錄單元，12 筆疑讀，1 筆缺口。此數量按標記計，不能推算字元正確率。

2 image(s), 20 transcription units, 12 uncertainty annotations and 1 gaps. Annotation counts do not measure character accuracy.

以同一組固定影像作兩次互不參照的 AI 讀錄，兩稿分別保存後逐幅對圖，核對欄序、署名、印記，以及兩次讀錄相同但仍可能誤判的字。辨讀使用 Google Gemini 經 Antigravity 執行，整理及圖文查核由 OpenAI Codex 輔助。保留疑讀與缺口，未經人工全文校勘。

Google Gemini via Antigravity produced two independent readings of the same source material. After the readings were frozen, each image was checked against both accounts, including agreements, column order, signatures and seals. OpenAI Codex assisted with verification and editing. Uncertain readings remain explicit. The transcription has not undergone full human collation.

## 檔案 / Files

- `document.json` 依影幅列出欄位、來源、位置及疑讀。Use the column ID and canvas link to locate a reading.
- `text.txt` 保留各層文字。`text-reading.txt` 依讀序顯示文書文字，另層標籤及印記見原字版。引用前請先查 NOTES.md 的逐欄疑讀表。See NOTES.md for the annotated readings before quoting.
- `text.tei.xml` 以 pb、seg 連結影幅和欄號。The TEI and JSON share column identifiers.
- `source-annotations.tsv` 僅列另編碼的原件句讀，無獨立編碼時只留表頭。Seals are separate text units or described in the image notes.
- `NOTES.md`、`METHODS.md`、`RIGHTS.md` 記錄底本、限制和權利。See these files for scope, method and rights.
- `CITATION.cff`、`SHA256SUMS` 提供引用資訊和檔案檢查碼。Cite the version and column. Check the extracted files with `shasum -a 256 -c SHA256SUMS`.

[京都大学附属図書館所蔵 / Source](https://rmda.kulib.kyoto-u.ac.jp/item/rb00029181) · [IIIF](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00029181/manifest.json) · [訂正 / Corrections](https://github.com/poplolioi11/kyoto-machikata-omiya-tobei-1852-rb00029181/issues)

訂正請附欄號、影幅與字形依據。For corrections, identify the column, source image and visible evidence.
