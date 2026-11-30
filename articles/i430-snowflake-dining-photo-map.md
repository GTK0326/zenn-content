---
title: "非構造データの取り込みからアプリまでSnowflakeで完結——外食の記録をAIで分類して地図で振り返る"
emoji: "🍜"
type: "tech"
topics: ["snowflake", "cortex", "streamlit", "googlemaps", "python"]
published: true
---

## この記事で分かること

スマホで撮った外食の写真（非構造データ）を Snowflake に取り込み、AI で料理を分類して地図で振り返るアプリを作りました。

写真を stage に上げたあとは、すべて Snowflake の中で動きます。
縮小、AI による分類、外部 API の呼び出し、地図アプリまでです。
手元で行うのは、写真と「行った」リストを整えて上げるところまでです。

非構造データを Snowflake でどこまで扱えるかを知りたい方に向けて、構成と作り方をまとめます。

:::message
内容は記事作成時点のものです。
仕様は変更され得るため、最終的には最新の公式ドキュメントで確認ください。
:::

![](/images/i430-snowflake-dining-photo-map/cover.png)

作ったアプリの画面です。
外食の写真が、撮った場所に合わせて地図の上に並びます。

![作ったアプリの画面](/images/i430-snowflake-dining-photo-map/map_overview.png)

## やってみたかったこと

私は外食すると、料理を iPhone で撮ります。
あとでフォトライブラリを見返して、何を食べたかを振り返るためです。

行った店は、Google マップの「行った」リストに入れています。
近くに寄ったときに、おいしかった店を思い出すのに使っています。

撮った写真は、Google フォトに自動でバックアップされます。
その結果、写真には撮影日時と位置が、店は「行った」リストに残ります。

記録はそろっているのに、「いつ・どこで・何を食べたか」をまとめて振り返るのは難しいままでした。
そこで、写真と「行った」リストを合わせ、外食の記録を地図で振り返れるようにしてみました。

### 同じことを試すのに必要なもの

次の3つがあれば、同じことを試せます。

- **自分が食べた料理や行った店の写真**
  地図に置くため、撮影位置の情報が必要です。スマホで撮った写真には、たいてい位置情報がメタデータとして入っていると思います。私は iPhone で撮っています。
- **Google マップの「行った」リスト**
  写真に店名を付けるときに使います。
- **Google Places API のキー**
  「行った」の店の位置を調べるときに使います。

## Snowflake の中だけで完結する構成

写真を stage に置いてからは、非構造データの分析でよく使う工程を Snowflake の機能でまかなっています。
手元で行うのは、写真から撮影日時と位置を取り出し、JPEG に変えるところまでです。
写真と「行った」リストも、手元から Snowflake に上げます。

![システム概要図](/images/i430-snowflake-dining-photo-map/overview.png)

図の①〜⑥は、次の6つの機能に対応します。

1. **stage**（非構造データの格納）
   写真を置き、ディレクトリテーブルでファイルの一覧を SQL から引けるようにします。
2. **Stored Procedure**（非構造データの加工）
   Python で写真を読み、AI に渡す大きさに縮小して stage に書き戻します。
3. **AI_CLASSIFY**（AI による分類）
   stage の画像を `TO_FILE` で渡し、写っている料理を分類します。
4. **External Access Integration**（外部 API へのアクセス）
   Google Places API を呼び、「行った」の店の位置を調べます。API キーはシークレットに入れます。
5. **Marketplace Data**（Marketplace のデータの利用）
   Overture Maps のデータから、写真の近くの飲食店を `ST_DWITHIN` で探します。
6. **Streamlit in Snowflake**（アプリ）
   写真を地図に並べて表示し、アプリ上で確定した店名を表に書き戻します。

Snowflake の外へ通信するのは、④で Google に店名を送るときだけです。

## 作るときに工夫したところ

工夫したのは次の3点です。
1つ目は料金を抑えるため、残りの2つは店名の精度を上げるためです。

- AI に渡す画像を Snowflake の中で縮小する
- 「行った」リストと Places API の結果を店の ID で突き合わせる
- 位置だけで店名を決めない

### AI に渡す画像を Snowflake の中で縮小する

- **課題**
  iPhone の写真（4284×5712 など）を原寸のまま AI_CLASSIFY に渡すと、トークンを多く使います。
- **工夫**
  表示用の原寸とは別に、長辺384pxの画像を Stored Procedure で作って AI に渡しました。
- **結果**
  同じ5枚で比べると、1枚あたり約3,490トークンが約815トークンになり、クレジットは**約4分の1**になりました。分類の結果は同じでした。

![AI に渡す画像を縮小する](/images/i430-snowflake-dining-photo-map/kufu_resize.png)

Snowflake の中での縮小は20枚で試しました。
手元で縮小した画像と比べ、分類結果は20枚中19枚で一致しています。

### 「行った」リストと Places API の結果を店の ID で突き合わせる

- **課題**
  Takeout の「行った」リストには、緯度経度が入っていません。店名で Places API を検索すると、同じチェーンの別の支店も返ってきます。
- **工夫**
  「行った」の URL には `0x...:0x...` という ID があります。その後半は、Google マップの店の ID（CID）を16進数で表したものです。Places API が返す `googleMapsUri` の `?cid=` と一致した店だけを採用しました。
- **結果**
  **360件中331件**で一致しました。行った店の正しい位置が分かり、別の支店と取り違えずに写真と紐付けられます。

![店の ID で突き合わせる](/images/i430-snowflake-dining-photo-map/kufu_cid.png)

### 位置だけで店名を決めない

- **課題**
  写真から50m 以内の飲食店は、中央値で**10.5軒**、多い写真では**118軒**ありました。一番近い店が、食べた店とは限りません。
- **工夫**
  「行った」の店を優先して順に判定し、決められないときは店名なしにしました。判定の範囲は、写真に記録された GPS の誤差に合わせて30m〜100m で変えています。アプリで選び直す候補は、200m 以内から出します。
- **結果**
  639枚のうち、**決定263枚・推定44枚**に自動で店名が付きました。候補が2軒以上あった22枚は一番近い店を仮に付け（仮付け）、残りの310枚は店名なしです。自動の店名は理由と一緒に表示し、自分で OK を押した店だけを「確定」とします。

![位置だけで店名を決めない](/images/i430-snowflake-dining-photo-map/kufu_store_name.png)

## 実際に動かしてみよう

ステップ1〜7でアプリを構築し、最後に使ってみます。
各ステップでは、作成のコードを折りたたみ、確認の SELECT と結果だけを見せます。
全部の SQL は、記事の最後のリポジトリにあります。

### ステップ1: stage に写真を取り込む

stage は、[AI_CLASSIFY](https://docs.snowflake.com/en/sql-reference/functions/ai_classify) で読めるよう `SNOWFLAKE_SSE` で暗号化し、ディレクトリテーブルを有効にして作ります。
そこに写真を PUT します。

:::details stage の作成

```sql
CREATE STAGE FOOD_PHOTO_MAP.CORE.PHOTOS
  ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')
  DIRECTORY = (ENABLE = TRUE);
```

:::

確認:

```sql
SELECT SPLIT_PART(relative_path, '/', 1) AS folder,
       COUNT(*) AS files,
       ROUND(SUM(size) / 1024 / 1024) AS mb
FROM DIRECTORY(@FOOD_PHOTO_MAP.CORE.PHOTOS)
WHERE folder IN ('display', 'classify')
GROUP BY 1;
```

実行結果:

```
+----------+-------+------+
| FOLDER   | FILES | MB   |
|----------+-------+------|
| classify | 2547  | 64   |
| display  | 2547  | 7972 |
+----------+-------+------+
```

原寸は約8GB ありますが、AI に渡す縮小版は**64MB** に収まっています。

撮影日時と位置は手元で EXIF などから取り出し、CSV にして表に入れています。
「行った」リストも、Takeout の CSV を表に入れます（360件）。

### ステップ2: Stored Procedure で画像を縮小する

stage の原寸画像を `session.file.get_stream` で読み、384pxに縮小して `put_stream` で書き戻します。

:::details Stored Procedure の作成（画像の縮小）

```sql
CREATE OR REPLACE PROCEDURE FOOD_PHOTO_MAP.CORE.RESIZE_FOR_CLASSIFY(PHOTO_IDS ARRAY, OUT_FOLDER STRING)
RETURNS VARIANT
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
PACKAGES = ('snowflake-snowpark-python', 'pillow')
HANDLER = 'run'
AS $$
import io
from PIL import Image, ImageOps

STAGE = "@FOOD_PHOTO_MAP.CORE.PHOTOS"

def run(session, photo_ids, out_folder):
    done = []
    for pid in photo_ids:
        with session.file.get_stream(f"{STAGE}/display/{pid}.jpg") as f:
            im = ImageOps.exif_transpose(Image.open(f)).convert("RGB")
        im.thumbnail((384, 384))
        buf = io.BytesIO()
        im.save(buf, format="JPEG", quality=85)
        buf.seek(0)
        session.file.put_stream(buf, f"{STAGE}/{out_folder}/{pid}.jpg", auto_compress=False, overwrite=True)
        done.append({"photo_id": pid, "width": im.width, "height": im.height})
    return done
$$;
```

:::

### ステップ3: AI_CLASSIFY で料理を分類する

料金を抑えるため、全部の写真をまず「食べ物 / 食べ物以外」の2択で分け、食べ物だけを21分類にかけます。

:::details AI_CLASSIFY の実行（1段目）

```sql
INSERT INTO FOOD_PHOTO_MAP.CORE.PHOTO_LABELS (photo_id, labels, raw_result, error, run_name)
WITH r AS (
  SELECT m.photo_id,
         AI_CLASSIFY(
           TO_FILE('@FOOD_PHOTO_MAP.CORE.PHOTOS', 'classify/' || m.photo_id || '.jpg'),
           ARRAY_CONSTRUCT(
             OBJECT_CONSTRUCT('label', 'food', 'description', 'Real food or drink served or eaten in front of the photographer is a main subject.'),
             OBJECT_CONSTRUCT('label', 'not food', 'description', 'No real food is a main subject, or food only appears on a screen, monitor, poster or printed image.')
           ),
           OBJECT_CONSTRUCT('task_description', 'Decide whether a phone photo shows real food or drink as a main subject.', 'output_mode', 'single'),
           TRUE
         ) AS res
  FROM FOOD_PHOTO_MAP.CORE.PHOTOS_META m
)
SELECT photo_id, res:value:labels::ARRAY, res::VARIANT, res:error::STRING, 'stage1' FROM r;
```

:::

確認:

```sql
SELECT l.value::STRING AS label, COUNT(*) AS n
FROM FOOD_PHOTO_MAP.CORE.PHOTO_LABELS p, LATERAL FLATTEN(p.labels) l
WHERE run_name = 'stage1'
GROUP BY 1;
```

実行結果:

```
+----------+------+
| LABEL    | N    |
|----------+------|
| not food | 1805 |
| food     | 742  |
+----------+------+
```

2,547枚の2択は、XS のウェアハウスで1分33秒でした。
2段目は、この**742枚**だけを簡易的に作った21分類にかけます。
2段目でも「食べ物以外」だけになった103枚を除き、**639枚**を地図に載せます。

### ステップ4: External Access Integration で Places API を呼ぶ

`places.googleapis.com` だけに出られる External Access Integration と、API キーのシークレットを作ります。
「行った」の店名で Text Search を呼ぶプロシージャから、この2つを使います。

:::details External Access Integration の作成

```sql
CREATE NETWORK RULE FOOD_PHOTO_MAP.CORE.GOOGLE_PLACES_RULE
  MODE = EGRESS TYPE = HOST_PORT VALUE_LIST = ('places.googleapis.com');

CREATE SECRET FOOD_PHOTO_MAP.CORE.GOOGLE_PLACES_KEY
  TYPE = GENERIC_STRING SECRET_STRING = '<API キー>';

CREATE EXTERNAL ACCESS INTEGRATION GOOGLE_PLACES_ACCESS
  ALLOWED_NETWORK_RULES = (FOOD_PHOTO_MAP.CORE.GOOGLE_PLACES_RULE)
  ALLOWED_AUTHENTICATION_SECRETS = (FOOD_PHOTO_MAP.CORE.GOOGLE_PLACES_KEY)
  ENABLED = TRUE;
```

:::

:::details Stored Procedure の作成（Places API の呼び出し）

```sql
CREATE OR REPLACE PROCEDURE FOOD_PHOTO_MAP.CORE.FETCH_VISITED_GEO(MAX_CALLS INT)
RETURNS VARIANT
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
PACKAGES = ('snowflake-snowpark-python', 'requests')
EXTERNAL_ACCESS_INTEGRATIONS = (GOOGLE_PLACES_ACCESS)
SECRETS = ('key' = FOOD_PHOTO_MAP.CORE.GOOGLE_PLACES_KEY)
HANDLER = 'run'
AS $$
import re
import _snowflake
import requests

URL = "https://places.googleapis.com/v1/places:searchText"
FIELDS = "places.id,places.displayName,places.formattedAddress,places.location,places.googleMapsUri"

def cid_of(feature_id):
    # 「行った」の ID（0x...:0x...）の後半を 10 進数の CID に変える
    m = re.match(r"0x[0-9a-f]+:0x([0-9a-f]+)$", feature_id or "")
    return str(int(m.group(1), 16)) if m else None

def run(session, max_calls):
    key = _snowflake.get_generic_secret_string("key")
    # 「行った」の店ごとに店名で検索し、googleMapsUri の cid が一致した結果を VISITED_GEO に保存する
    # （全文はリポジトリの sql/10_visited_geo.sql）
    ...
$$;

CALL FOOD_PHOTO_MAP.CORE.FETCH_VISITED_GEO(400);
```

:::

確認:

```sql
SELECT COUNT(*) AS total,
       COUNT_IF(cid_match) AS cid_match,
       COUNT_IF(error IS NOT NULL) AS errors
FROM FOOD_PHOTO_MAP.CORE.VISITED_GEO;
```

実行結果:

```
+-------+-----------+--------+
| TOTAL | CID_MATCH | ERRORS |
|-------+-----------+--------|
| 360   | 331       | 0      |
+-------+-----------+--------+
```

**360件中331件**で CID が一致しました。

### ステップ5: Marketplace Data で近くの飲食店を探す

Marketplace の Overture Maps（`OVERTURE_MAPS_PLACES`）から、写真ごとに200m 以内の場所を `ST_DWITHIN` で集めます。
この候補とステップ4の結果から、工夫の章の順に店名を付けます（判定の SQL はリポジトリの `sql/11_photo_store.sql`）。

:::details Marketplace Data の参照（近くの店を集める）

```sql
CREATE OR REPLACE TABLE FOOD_PHOTO_MAP.CORE.STORE_CANDIDATES AS
SELECT f.photo_id,
       p.id AS overture_id,
       p.names:primary::STRING AS place_name,
       p.basic_category,
       ST_DISTANCE(p.geometry, ST_MAKEPOINT(f.longitude, f.latitude)) AS distance_m
FROM FOOD_PHOTO_MAP.CORE.FOOD_PHOTOS_BASE f
JOIN OVERTURE_MAPS_PLACES.CARTO.PLACE p
  ON ST_DWITHIN(p.geometry, ST_MAKEPOINT(f.longitude, f.latitude), 200);
```

:::

確認:

```sql
SELECT auto_method, COUNT(*) AS n
FROM FOOD_PHOTO_MAP.APP.FOOD_PHOTOS
GROUP BY 1 ORDER BY 2 DESC;
```

実行結果:

```
+-------------------+-----+
| AUTO_METHOD       | N   |
|-------------------+-----|
| none              | 310 |
| auto_visited_geo  | 239 |
| single_nearby     | 44  |
| auto_visited_name | 24  |
| visited_ambiguous | 22  |
+-------------------+-----+
```

値と、工夫の章の図との対応は次の5つです。
これらをまとめて「自動」と呼び、アプリで OK を押したものだけを「確定」と呼びます。

- **auto_visited_geo**
  決定。範囲内の「行った」の店が1軒だけ
- **auto_visited_name**
  決定。範囲内の Overture の店名が「行った」と一致
- **single_nearby**
  推定。範囲内の飲食店が1軒だけ
- **visited_ambiguous**
  仮付け。範囲内の「行った」の店が2軒以上
- **none**
  店名なし

### ステップ6: Streamlit in Snowflake で地図にする

pydeck の `ScatterplotLayer` で地図を描き、`on_select="rerun"` で選んだ点を受け取ります。

:::details Streamlit in Snowflake のコード（地図）

```python
deck = pdk.Deck(
    layers=[layer],
    initial_view_state=initial,
    tooltip={"text": "{store_text}\n{taken_text}\n{label_text}"},
)
event = st.pydeck_chart(deck, on_select="rerun", selection_mode="single-object", key="map", height=560)
```

:::

### ステップ7: Streamlit in Snowflake から確定した店を書き戻す

OK を押した店を `MERGE` で表に保存します。
`@st.fragment` で写真の欄だけを描き直すので、地図で選んだ点は外れません。

:::details Streamlit in Snowflake のコード（書き戻し）

```python
session.sql("""
    MERGE INTO FOOD_PHOTO_MAP.CORE.PHOTO_STORE_CONFIRMED t
    USING (SELECT ? AS photo_id, ? AS overture_id, ? AS google_place_id, ? AS store_name) s
      ON t.photo_id = s.photo_id
    WHEN MATCHED THEN UPDATE SET overture_id = s.overture_id, google_place_id = s.google_place_id,
                                 store_name = s.store_name, confirmed_at = CURRENT_TIMESTAMP()
    WHEN NOT MATCHED THEN INSERT (photo_id, overture_id, google_place_id, store_name)
                          VALUES (s.photo_id, s.overture_id, s.google_place_id, s.store_name)
""", params=[pid, overture_id, google_place_id, store_name]).collect()
```

:::

### アプリを使ってみる

カテゴリで絞り込むと、そのカテゴリの写真だけが地図に残ります。
「ラーメン・つけ麺」では、**147枚・105か所**になりました。

![カテゴリをラーメンに絞った地図](/images/i430-snowflake-dining-photo-map/map_ramen.png)

点を選ぶと、写真と店名、その店になった理由が出ます。
千葉のラーメン山岡家の写真では、30m 以内の「行った」の店が1軒だけだったため、自動で店名が付きました。

![写真と店名、理由の表示](/images/i430-snowflake-dining-photo-map/place_detail.png)

合っていれば「この店で OK」で確定します。
前後3時間以内に同じ場所で撮った写真は、まとめて確定できます。
違っていれば「店を選び直す」で、200m 以内の飲食店（この写真では16件）から選びます。

![店を選び直す一覧](/images/i430-snowflake-dining-photo-map/choose_store.png)

理由に出る距離（19m）は、Places API の位置から測っています。
一覧の距離（8m）は、Overture の位置からです。

## 注意点

Places API で取った緯度経度は、[Places API のポリシー](https://developers.google.com/maps/documentation/places/web-service/policies)で30日までの一時保存に限られています。
place ID は期限なく保存できますが、店名や住所も保存してよい例外には入っていません。

そこで、写真と店を結び付けた結果と、アプリで選び直す候補だけを残しました。
Google から取った緯度経度・店名・住所は消しています。
結果は残るので、写真を追加しない限り Places API を呼び直す必要はありません。

## ソースコード

このアプリの SQL と Streamlit のコードは、次のリポジトリで公開しています。

https://github.com/GTK0326/snowflake-food-photo-map-public

## まとめ

撮りためた外食の写真と「行った」リストを、stage に上げたあとは Snowflake の中だけで地図アプリにしました。
自分が行った店が、日付と写真付きで地図に並び、あのときあそこで何を食べたかをすぐに振り返れるようになりました。
もともとやってみたかったことが形になり、旅行先で食べたものを思い出すのにも役立っています。

## 参考リンク

- [Places API のポリシー](https://developers.google.com/maps/documentation/places/web-service/policies)
- [About Streamlit in Snowflake](https://docs.snowflake.com/en/developer-guide/streamlit/about-streamlit)
