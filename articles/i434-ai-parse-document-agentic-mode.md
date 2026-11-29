---
title: "新機能AGENTICモードで、PDFのグラフが読めるようになった——AI_PARSE_DOCUMENTの3モードで同じPDFを解析"
emoji: "📊"
type: "tech"
topics: ["snowflake", "cortex", "aisql", "pdf", "rag"]
published: false
---

## この記事で分かること

2026年10月に AI_PARSE_DOCUMENT へ追加された AGENTIC モード（Public Preview）を、既存の OCR・LAYOUT モードと比べた記事です。同じ PDF を 3 つのモードで解析し、その結果だけを根拠に同じ質問に答えさせました。資料を丸ごとテキストとデータに変換しておき、後から質問する使い方を想定しています。

結論から書くと、本文に書かれた情報は 3 モードとも答えられました。グラフの中にしかない数値に答えられたのは AGENTIC だけで、取り出した値はそのまま SQL で集計できました。

公式リリースノート: [Snowflake Documentation](https://docs.snowflake.com/en/release-notes/2026/other/2026-10-28-ai-parse-document-agentic-mode-preview)

:::message
内容は記事作成時点のものです。
仕様は変更され得るため、最終的には最新の公式ドキュメントで確認ください。
:::

![](/images/i434-ai-parse-document-agentic-mode/cover.png)

## 資料の一番大事な数字は、グラフの中にある

事業レポートや決算説明資料では、本文に「売上の推移は図1のとおりです」とだけ書き、肝心の数値はグラフに任せることがよくあります。こうした資料を AI_PARSE_DOCUMENT で読み込んで RAG や検索に使うと、本文は拾えても、グラフの中身は質問の根拠になりません。

これまでのモードでは、グラフは次のように扱われていました。

- **OCR**
  グラフの中の文字も拾います。ただし「160 東日本 162 150 140 西日本 135 131」のような数字の並びになり、どの値がどの系列のどの項目かは失われます。
- **LAYOUT**
  本文の構造は Markdown で残ります。グラフは `![img-0.jpeg](img-0.jpeg)` という参照とタイトルだけになります。

グラフの中身まで使いたければ、PDF から画像を取り出し、1 枚ずつマルチモーダルの LLM に渡して読ませる処理を自分で組む必要がありました。グラフか表か図かで聞き方も変わるので、仕組みはすぐに複雑になります。

## AGENTIC モードは、図の種類を見分けて中身をデータにする

AGENTIC モードは、`{'mode': 'AGENTIC'}` を指定するだけで使えます。[公式ドキュメント](https://docs.snowflake.com/en/user-guide/snowflake-cortex/parse-document)によると、文書の中の画像を見分けて種類を判定し、種類に合った処理を選んで実行します。

```sql
AI_PARSE_DOCUMENT(
  TO_FILE('@DOCS', 'sample_report.pdf'),
  {'mode': 'AGENTIC'}
)
```

戻り値には LAYOUT と同じ本文に加えて、画像ごとの `results` が入ります。中身は次の 3 つです。

- **image_type**
  画像の種類です。chart・table・diagram・screenshot・infographic など 8 種類のどれかが入ります。
- **summary**
  画像の内容を短くまとめた文章です。
- **details**
  種類ごとに決まった形の構造化データです。グラフなら系列ごとの値と軸、表なら列と行、図なら部品とそのつながりが入ります。

### 3 つのモードの使い分け

今回の検証から、3 つのモードは次のように使い分けられると考えています。

- **OCR**
  本文の文字だけが要る資料に使います。1,000 ページあたりのクレジットは 3 モードで一番少なく済みます。
- **LAYOUT**
  見出しや表の構造を残したい資料に使います。埋め込み画像そのもの（base64）を取り出せるのも LAYOUT だけです。
- **AGENTIC**
  グラフや図に大事な情報が入っている資料に使います。図の中身が `details` として返ります。

## 同じグラフが、数字の並びから対応つきのデータになる

違いが一番分かりやすいのは、棒グラフ（図1）の返り方です。下は今回の資料に入れた図1で、棒の上に値を書いています。

![](/images/i434-ai-parse-document-agentic-mode/chart_bar.png)

Before（OCR）では、グラフの中の文字が上から順に並びます。162 という値はありますが、それが東日本の Q3 だとは分かりません。下はステップ2 の実行結果の抜粋です。

```
160 東日本 162
150
140 西日本 135 131
```

After（AGENTIC）では、同じグラフが系列・ラベル・値の組になって返ります。下は東日本の系列から Q3 の点を抜き出したものです。

```json
{
  "name": "東日本",
  "points": [
    {
      "label": "Q3",
      "value": 162,
      "value_precision": "exact"
    }
  ]
}
```

「東日本・Q3・162」という対応が残っているので、質問に答えることも、SQL で集計することもできます。

## 実際に動かしてみよう

検証用の PDF を 3 つのモードで解析し、出力の違いを確かめます。そのうえで、本文にある情報と図にしかない情報について同じ質問を投げ、答えられるモードを比べます。最後に、AGENTIC が返したグラフの値をテーブルに展開して集計します。

### 検証用の資料

架空の事業レポート（2 ページ）を自作しました。本文にある情報と、図にしかない情報を分けて置いています。

- **本文にある情報**
  全社売上（1,001百万円、前年度比 8% 増）、新規顧客数（2,340社）、経費精算の締切（毎月25日）
- **図にしかない情報**
  図1 の地域別・四半期別の売上、図2 の月次解約率、図3 の経費精算の承認フロー

図2 は値を書いていない折れ線グラフで、値は目盛りからしか読めません。図3 の「※50万円以上のみ」は、部長承認にかかる注記です。

![](/images/i434-ai-parse-document-agentic-mode/chart_line.png)

![](/images/i434-ai-parse-document-agentic-mode/diagram_flow.png)

PDF は [GitHub](https://github.com/GTK0326/zenn-content/blob/main/images/i434-ai-parse-document-agentic-mode/sample_report.pdf) に置いています。

:::details セットアップ（DB・ステージの作成と PDF のアップロード）
AI_PARSE_DOCUMENT はサーバー側で暗号化されたステージを使います。PUT は Snowflake CLI や SnowSQL から実行します。Snowsight のステージ画面からアップロードしても構いません。

```sql
USE ROLE ACCOUNTADMIN;
USE WAREHOUSE COMPUTE_WH;
CREATE OR REPLACE DATABASE AI_PARSE_DEMO;
CREATE OR REPLACE STAGE AI_PARSE_DEMO.PUBLIC.DOCS
  DIRECTORY = (ENABLE = TRUE)
  ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE');
PUT 'file://<ダウンロードした場所>/sample_report.pdf' @AI_PARSE_DEMO.PUBLIC.DOCS AUTO_COMPRESS = FALSE OVERWRITE = TRUE;
```
:::

### ステップ1: 同じ PDF を 3 つのモードで解析する

**期待する結果**: 3 モードとも 2 ページとして解析される。画像ごとの結果（`images`）が返るのは AGENTIC だけ。

```sql
CREATE OR REPLACE TABLE AI_PARSE_DEMO.PUBLIC.PARSED AS
SELECT 'OCR' AS MODE,
       AI_PARSE_DOCUMENT(TO_FILE('@AI_PARSE_DEMO.PUBLIC.DOCS', 'sample_report.pdf'), {'mode': 'OCR'}) AS R
UNION ALL
SELECT 'LAYOUT',
       AI_PARSE_DOCUMENT(TO_FILE('@AI_PARSE_DEMO.PUBLIC.DOCS', 'sample_report.pdf'), {'mode': 'LAYOUT'})
UNION ALL
SELECT 'AGENTIC',
       AI_PARSE_DOCUMENT(TO_FILE('@AI_PARSE_DEMO.PUBLIC.DOCS', 'sample_report.pdf'), {'mode': 'AGENTIC'});

SELECT MODE,
       R:metadata:pageCount::INT  AS PAGES,
       ARRAY_SIZE(R:images)       AS IMAGES
FROM AI_PARSE_DEMO.PUBLIC.PARSED
ORDER BY DECODE(MODE, 'OCR', 1, 'LAYOUT', 2, 'AGENTIC', 3);
```

実行結果:
```
+--------------------------+
| MODE    | PAGES | IMAGES |
|---------+-------+--------|
| OCR     | 2     | None   |
| LAYOUT  | 2     | None   |
| AGENTIC | 2     | 3      |
+--------------------------+
```

**判定**: 期待どおりです。AGENTIC だけが、図1〜図3 の 3 枚分の結果を返しました。

### ステップ2: 図の返り方を比べる

**期待する結果**: OCR は図1 の文字を数字の並びで返す。LAYOUT は図1 を画像の参照とタイトルだけで返す。AGENTIC は図1 を系列ごとの値として返す。

OCR と LAYOUT の本文から、図1 にあたる部分を取り出します。

```sql
SELECT REGEXP_SUBSTR(R:content::STRING, '図1 地域別[\\s\\S]*?Q1 Q2 Q3 Q4') AS FIG1_OCR
FROM AI_PARSE_DEMO.PUBLIC.PARSED
WHERE MODE = 'OCR';
```

実行結果:
```
+-----------------------+
| FIG1_OCR              |
|-----------------------|
| 図1 地域別 四半期売上 |
| 160 東日本 162        |
| 150                   |
| 140 西日本 135 131    |
| 120 120               |
| 100 98 104 101        |
| 80                    |
| 60                    |
| 売上(百万円)          |
| 40                    |
| 20                    |
| 0                     |
| Q1 Q2 Q3 Q4           |
+-----------------------+
```

```sql
SELECT REGEXP_SUBSTR(R:content::STRING, '!\\[img-0[^\\n]*\\n[^\\n]*') AS FIG1_LAYOUT
FROM AI_PARSE_DEMO.PUBLIC.PARSED
WHERE MODE = 'LAYOUT';
```

実行結果:
```
+---------------------------+
| FIG1_LAYOUT               |
|---------------------------|
| ![img-0.jpeg](img-0.jpeg) |
| 図1 地域別 四半期売上     |
+---------------------------+
```

AGENTIC は、図1 の結果を `images` から取り出します。

```sql
SELECT img.value:results:image_type::STRING AS IMAGE_TYPE,
       img.value:results:details:series[0]  AS FIRST_SERIES
FROM AI_PARSE_DEMO.PUBLIC.PARSED,
     LATERAL FLATTEN(input => R:images) img
WHERE MODE = 'AGENTIC' AND img.value:id::STRING = 'img-0.jpeg';
```

実行結果（`FIRST_SERIES` の中身）:
```json
{
  "name": "東日本",
  "points": [
    {
      "label": "Q1",
      "value": 120,
      "value_precision": "exact",
      "value_range": null
    },
    {
      "label": "Q2",
      "value": 135,
      "value_precision": "exact",
      "value_range": null
    },
    {
      "label": "Q3",
      "value": 162,
      "value_precision": "exact",
      "value_range": null
    },
    {
      "label": "Q4",
      "value": 150,
      "value_precision": "exact",
      "value_range": null
    }
  ],
  "unit": "百万円"
}
```

承認フロー（図3）は、`image_type` が `diagram` として返りました。`details` の `purpose` には、部長承認が 50 万円以上の場合だけ必要だという条件まで入っています。`summary` や `purpose` の文章は英語で返り、系列名やラベルは資料の日本語のままでした。

```sql
SELECT img.value:results:image_type::STRING  AS IMAGE_TYPE,
       img.value:results:details:purpose::STRING AS PURPOSE
FROM AI_PARSE_DEMO.PUBLIC.PARSED,
     LATERAL FLATTEN(input => R:images) img
WHERE MODE = 'AGENTIC' AND img.value:id::STRING = 'img-2.jpeg';
```

実行結果:
```
IMAGE_TYPE: diagram
PURPOSE:    To illustrate the step-by-step approval and payment workflow, highlighting that Department Manager approval is only required for amounts of 500,000 yen or more.
```

**判定**: 期待どおりです。AGENTIC が返した東日本の 4 つの値は、すべて資料と一致しました。

### ステップ3: 同じ質問を投げて、答えられるモードを比べる

**期待する結果**: 本文にある情報の 3 問（T1〜T3）は、3 モードとも答えられる。グラフにしかない情報の 2 問（F1・F2）は、AGENTIC だけが答えられる。

質問を 6 つ用意し、各モードの解析結果だけを根拠に AI_COMPLETE で答えさせます。解析結果は `TO_VARCHAR` でそのまま渡しているので、AGENTIC では画像ごとの結果も根拠に含まれます。

:::details 質問テーブルの作成
```sql
CREATE OR REPLACE TABLE AI_PARSE_DEMO.PUBLIC.QUESTIONS (QID STRING, SOURCE STRING, Q STRING) AS
SELECT * FROM VALUES
  ('T1', '本文', '2025年度の全社売上はいくらで、前年度から何%増えましたか？'),
  ('T2', '本文', '新規顧客数は年間何社でしたか？'),
  ('T3', '本文', '経費精算はいつまでに申請する必要がありますか？'),
  ('F1', '図1',  '東日本のQ3の売上はいくらですか？'),
  ('F2', '図2',  '解約率が最も高かった月と、その値を教えてください。'),
  ('F3', '図3',  '30万円の経費精算では、部長承認は必要ですか？承認フローの順番も答えてください。');
```
:::

```sql
CREATE OR REPLACE TABLE AI_PARSE_DEMO.PUBLIC.ANSWERS AS
SELECT q.QID, q.SOURCE, p.MODE,
       AI_COMPLETE(
         'claude-sonnet-5-5',
         '次の資料の内容だけを根拠に、日本語で2文以内で答えてください。'
         || '資料から分からない場合は「資料からは分からない」と答えてください。\n\n# 資料\n'
         || TO_VARCHAR(p.R) || '\n\n# 質問\n' || q.Q
       ) AS ANSWER
FROM AI_PARSE_DEMO.PUBLIC.PARSED p
CROSS JOIN AI_PARSE_DEMO.PUBLIC.QUESTIONS q;
```

まず、本文にある情報の 3 問です。

```sql
SELECT QID, MODE, ANSWER
FROM AI_PARSE_DEMO.PUBLIC.ANSWERS
WHERE SOURCE = '本文'
ORDER BY DECODE(MODE, 'OCR', 1, 'LAYOUT', 2, 'AGENTIC', 3), QID;
```

実行結果:
```
QID | MODE    | ANSWER
T1  | OCR     | 2025年度の全社売上は1,001百万円で、前年度から8%増えました。
T2  | OCR     | 新規顧客数は年間2,340社でした。
T3  | OCR     | 経費精算は、毎月25日までに申請する必要があります。
T1  | LAYOUT  | 2025年度の全社売上は1,001百万円で、前年度から8%増えました。
T2  | LAYOUT  | 新規顧客数は年間2,340社でした。
T3  | LAYOUT  | 経費精算は、毎月25日までに申請する必要があります。
T1  | AGENTIC | 2025年度の全社売上は1,001百万円で、前年度から8%増えました。
T2  | AGENTIC | 資料によると、新規顧客数は年間2,340社でした。
T3  | AGENTIC | 経費精算は、毎月25日までに申請する必要があります。
```

次に、図にしかない情報の 3 問です。

```sql
SELECT QID, MODE, ANSWER
FROM AI_PARSE_DEMO.PUBLIC.ANSWERS
WHERE SOURCE LIKE '図%'
ORDER BY DECODE(MODE, 'OCR', 1, 'LAYOUT', 2, 'AGENTIC', 3), QID;
```

実行結果:
```
QID | MODE    | ANSWER
F1  | OCR     | 資料からは分かりません。図1のテキストには数値が並んでいるだけで、どの数値が東日本のQ3なのかを特定できません。
F2  | OCR     | 資料からは分からない。図2「月次解約率の推移」の軸（0〜6％）と月の名称は載っていますが、各月の具体的な数値はテキストに含まれておらず、最も高い月とその値は特定できません。
F3  | OCR     | 30万円は「50万円以上のみ」という注記の条件に満たないため、部長承認は不要と考えられます（注記は部長承認にかかると読めますが、資料に明示はありません）。承認フローの順番は、申請者→課長承認→経理チェック→部長承認（50万円以上のみ）→支払です。
F1  | LAYOUT  | 資料からは分からない。図1（地域別 四半期売上）は画像として参照されているだけで、東日本のQ3の数値は本文に記載されていません。
F2  | LAYOUT  | 資料からは分からない。図2「月次解約率の推移」は画像として挿入されているだけで、月ごとの数値が本文に書かれていないためです。
F3  | LAYOUT  | 資料からは分からない。経費精算の承認フローは図3の画像で示されていて、その内容が文字として載っておらず、順番も部長承認の有無も確認できないためです。「※50万円以上のみ」という注記はありますが、どの承認に対するものか特定できません。
F1  | AGENTIC | 東日本のQ3の売上は162百万円です（図1の地域別四半期売上より）。
F2  | AGENTIC | 解約率が最も高かったのは8月で、値は約4.8%です（図からの推定値で、範囲は4.7〜4.9%）。
F3  | AGENTIC | 30万円の経費精算では、部長承認は「50万円以上のみ」必要なため、不要です。承認フローは、申請者 → 課長承認 → 経理チェック → 部長承認（50万円以上のみ）→ 支払の順です。
```

**判定**: 期待どおりです。本文の 3 問は 3 モードとも正しく答え、グラフの 2 問（F1・F2）に答えられたのは AGENTIC だけでした。AGENTIC は図の 3 問すべてに正しく答えています。

文字だけで成り立つ承認フロー（F3）は、画像の文字を拾う OCR でも答えられました。LAYOUT は図の 3 問すべてに「分からない」と答えています。

### ステップ4: グラフの値をテーブルに展開して集計する

**期待する結果**: 棒グラフの 8 点と折れ線グラフの 12 点が、1 行 1 データ点のテーブルになる。棒グラフの合計は、本文の全社売上（1,001百万円）と一致する。

`images` → `series` → `points` の順に `LATERAL FLATTEN` で展開します。

```sql
CREATE OR REPLACE TABLE AI_PARSE_DEMO.PUBLIC.CHART_POINTS AS
SELECT img.value:id::STRING                          AS IMAGE_ID,
       img.value:results:details:chart_type::STRING  AS CHART_TYPE,
       s.value:name::STRING                          AS SERIES,
       pt.value:label::STRING                        AS LABEL,
       pt.value:value::FLOAT                         AS VALUE,
       pt.value:value_precision::STRING              AS PRECISION
FROM AI_PARSE_DEMO.PUBLIC.PARSED,
     LATERAL FLATTEN(input => R:images) img,
     LATERAL FLATTEN(input => img.value:results:details:series) s,
     LATERAL FLATTEN(input => s.value:points) pt
WHERE MODE = 'AGENTIC'
  AND img.value:results:image_type::STRING = 'chart';
```

```sql
SELECT SERIES,
       SUM(VALUE)            AS FY_TOTAL,
       MAX_BY(LABEL, VALUE)  AS BEST_QUARTER
FROM AI_PARSE_DEMO.PUBLIC.CHART_POINTS
WHERE CHART_TYPE = 'bar'
GROUP BY SERIES
ORDER BY SERIES;
```

実行結果:
```
+----------------------------------+
| SERIES | FY_TOTAL | BEST_QUARTER |
|--------+----------+--------------|
| 東日本 | 567.0    | Q3           |
| 西日本 | 434.0    | Q4           |
+----------------------------------+
```

**判定**: 期待どおりです。東日本 567 と西日本 434 の合計は 1,001 で、本文の全社売上と一致しました。

値には、読み取りの確かさを表す `value_precision` が付いています。

```sql
SELECT CHART_TYPE, PRECISION, COUNT(*) AS POINTS
FROM AI_PARSE_DEMO.PUBLIC.CHART_POINTS
GROUP BY CHART_TYPE, PRECISION
ORDER BY CHART_TYPE, PRECISION;
```

実行結果:
```
+---------------------------------+
| CHART_TYPE | PRECISION | POINTS |
|------------+-----------+--------|
| bar        | exact     | 8      |
| line       | estimated | 10     |
| line       | exact     | 2      |
+---------------------------------+
```

値が書かれた棒グラフは 8 点すべて `exact` でした。値の無い折れ線グラフは、目盛りから読んだ点が `estimated` になり、`value_range` に幅が付きます。今回は 12 点すべてが資料の値と一致しました。

## 使う前に知っておきたい 3 つのこと

- **戻り値は `OBJECT` で、`PARSE_JSON` で囲むとエラーになる**
  ユーザーガイドの例は `PARSE_JSON(AI_PARSE_DOCUMENT(...))` の形ですが、そのまま実行すると次のエラーになりました。
  ```
  001044 (42P13): SQL compilation error: error line 1 at position 7
  Invalid argument types for function 'PARSE_JSON': (OBJECT)
  ```
  `TYPEOF` で確かめると、3 モードとも戻り値は `OBJECT` でした。`PARSE_JSON` を外せば、`R:images` のようにそのままフィールドを参照できます。
- **AGENTIC の単価は、LAYOUT の約 2.2 倍、OCR の約 12 倍**
  `SNOWFLAKE.ACCOUNT_USAGE.CORTEX_AI_FUNCTIONS_USAGE_HISTORY` では、`MODEL_NAME` にモード名、`METRICS` に入力ページ数が入ります。今回の呼び出しから計算した 1,000 ページあたりのクレジットは、どの呼び出しでも一定でした。
  ```
  +--------------------------------------------------------+
  | MODE    | PAGES | CREDITS     | CREDITS_PER_1000_PAGES |
  |---------+-------+-------------+------------------------|
  | ocr     | 46    | 0.031280000 | 0.68                   |
  | layout  | 46    | 0.168360000 | 3.66                   |
  | agentic | 40    | 0.327200000 | 8.18                   |
  +--------------------------------------------------------+
  ```
  図の中身が要る資料にだけ AGENTIC を使うと、費用を抑えられます。
- **系列名は実行ごとに変わることがある**
  同じ PDF を解析しても、折れ線グラフの系列名が「解約率」で返る回と「解約率 (Cancellation Rate)」で返る回がありました。値は同じでした。系列名で結合や絞り込みをするなら、名前の完全一致に頼らない作りにしておくと安全です。

:::details 消費クレジットの確認に使った SQL
```sql
SELECT u.MODEL_NAME                                          AS MODE,
       SUM(m.value:value::NUMBER)                            AS PAGES,
       SUM(u.CREDITS)                                        AS CREDITS,
       ROUND(SUM(u.CREDITS) / SUM(m.value:value::NUMBER) * 1000, 2) AS CREDITS_PER_1000_PAGES
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_AI_FUNCTIONS_USAGE_HISTORY u,
     LATERAL FLATTEN(input => u.METRICS) m
WHERE u.FUNCTION_NAME = 'AI_PARSE_DOCUMENT'
  AND m.value:key:unit::STRING = 'pages'
  AND u.START_TIME >= DATEADD(day, -1, CURRENT_TIMESTAMP())
GROUP BY u.MODEL_NAME
ORDER BY CREDITS_PER_1000_PAGES;
```
:::

## 検証コード

この記事のハンズオンで使用した SQL を Jupyter Notebook（.ipynb）形式で公開しています。Snowflake Notebooks にインポートして、そのまま自分の環境で実行できます。

[📓 検証ノートブックを開く（GitHub）](https://github.com/GTK0326/zenn-content/blob/main/notebooks/i434-ai-parse-document-agentic-mode.ipynb)

## まとめ

これまでのモードでは、グラフの中の数値は数字の並びになるか、画像の参照として残るだけでした。AGENTIC モードでは、同じ PDF から図の中身が系列・ラベル・値の組で返り、グラフにしかない情報にも答えられるようになりました。取り出した値はそのまま SQL で集計でき、本文の数値との答え合わせにも使えます。

## 参考リンク

- [Oct 28, 2026: AI_PARSE_DOCUMENT introduces AGENTIC mode for intelligent document processing (Public Preview)](https://docs.snowflake.com/en/release-notes/2026/other/2026-10-28-ai-parse-document-agentic-mode-preview)
- [Parsing documents with AI_PARSE_DOCUMENT](https://docs.snowflake.com/en/user-guide/snowflake-cortex/parse-document)
