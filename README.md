# 《銀海金針眼科新説》三冊（越智高崧，文久元年，千葉大學附屬圖書館亥鼻分館，國書 300054852） / Ginkai kinshin, Ganka shinsetsu — A Japanese Work on Ophthalmology in Three Volumes (1861)

《銀海金針眼科新説》是日本江戶末期的眼科譯述，文久元年（1861）刊，千葉大學亥鼻分館藏上、中、下三冊。卷首題《眼科新説》，小字另題「一名銀海金針」。卷一從〈眼焮衝總論〉說起，依眼部位置、病程及外觀區分諸症。序用漢文，正文夾寫漢字、片假名和外來語音譯，可供研究眼科知識的翻譯、分類與術語演變。

三冊 90 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ginkai kinshin, Ganka shinsetsu is a Japanese work on ophthalmology published in 1861 and held in three volumes at Chiba University. The opening rubric gives Ganka shinsetsu as the title and Ginkai kinshin as an alternative. The first volume classifies ocular inflammation by anatomical site, duration and visible signs. A preface in literary Chinese precedes Japanese text in kanji and katakana. Transliterated terms offer evidence for the study of translation and historical ophthalmic terminology.

All 90 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054852-ginkai-kinshin-ganka-shinsetsu/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054852) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054852/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054852-ginkai-kinshin-ganka-shinsetsu)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

本書三冊共 90 幅。原書各面由右向左，先讀右面 R，再讀左面 L。002 為書衣，004 右面為扉頁，左面起序，006 右面序末題「安政丁巳初夏老友岩名好謙〖子〗光武撰」。卷題與尾題各循本版原字。

| 冊 | 卷首 | 卷末 |
|---|---|---|
| 上 | 006L01　眼科新説卷之一　〔一名銀海金針〕 | 033R08　眼科新説卷之一畢 |
| 中 | 036L01　眼科新説卷之二〔一名銀海金針〕 | 062R01　眼科新説卷之二畢 |
| 下 | 065L01　眼科新説卷之三〔一名銀海金針〕 | 089R01　眼科新説卷之三畢 |

逐欄本共 1556 個轉錄單位，其中 1,552 個對應版面直欄。書衣三欄（002R01–03）及刊記橫題「三都書林」（089L04）另計四項。因此 089L05–13 對應左面第 4 至 12 直欄。書衣與扉頁的橫題紀年、版心、印記及無正文各幅的說明見[逐幅註](frames.tsv)。

逐欄本以〔 〕標小字、旁訓與返點。閱讀本略去小訓和返點，保留正文假名、漢字異體、合文、重文、句讀、數字與短直畫（‐）。圓括號標註文，｜隔開雙行。〖 〗表暫讀，□ 表未辨。 [小字索引](small-text.tsv)可查原位置。019L06–07、045L10–046R01 的夾註分欄保留，後者跨幅。閱讀本收 002、004–033、036–062、065–089，共 83 幅。PDF 每幅一頁，頁首連至原圖，頁邊標單位編號，長欄分行。

The index covers all 90 frames in three volumes. Read the right side before the left, moving from right to left on each. The preface begins in 004 and ends in 006. The table pairs the opening and closing titles of each volume in this edition.

The 1,556 transcription units comprise 1,552 indexed vertical columns, three wrapper entries in 002, and the horizontal heading in 089L04. Entries 089L05–13 correspond to vertical columns 4–12 on the left. The frame notes record fold titles, dates, stamps and other features. The reading PDF links each of the 83 transcribed frames to its scan.

Small writing is marked with 〔 〕 in the column edition. The reading edition omits pronunciation glosses and reading-order marks. It retains kanji, inline kana, ligatures, punctuation, repetition signs, linking strokes (‐), and annotations in parentheses. The divider ｜ separates paired subcolumns. Notes continue across 019L06–07 and 045L10–046R01. Tentative readings use 〖 〗 and unread characters use □.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 300 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 127 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 127 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054852-ginkai-kinshin-ganka-shinsetsu/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依原欄轉錄，分記雙行小注、版心、印記及卷冊界線。保留可辨的句讀、返點、片假名、合文和漢字間短直畫。反面透字不作本面正文。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows the printed columns and distinguishes small double lines, fold titles, seals and volume boundaries. Visible punctuation, reading marks, katakana, ligatures and short vertical linking strokes are retained. Show-through is excluded from the text of the facing surface.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，72562–72564，DIG-CBUL-10455。國書資料庫著者欄列越智高崧。第 002、004 幅題「文久紀元辛酉夏新雕」，第 006 幅序末署安政丁巳（1857），兩者分記。館藏影像未附。</p><p>Chiba University Library, Inohana Branch, 72562–72564, DIG-CBUL-10455. Source DOI 10.20730/300054852. The catalogue credits 越智高崧. The date on the wrapper and title page (1861, frames 002 and 004) is distinct from the preface date (1857, frame 006). No library images are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《銀海金針眼科新説》三冊（越智高崧，文久元年，千葉大學附屬圖書館亥鼻分館，國書 300054852） / Ginkai kinshin, Ganka shinsetsu — A Japanese Work on Ophthalmology in Three Volumes (1861)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054852-ginkai-kinshin-ganka-shinsetsu/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054852-ginkai-kinshin-ganka-shinsetsu/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
