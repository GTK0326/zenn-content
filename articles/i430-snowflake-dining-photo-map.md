---
title: "写真の取り込みからアプリまでSnowflakeで完結——外食の記録をAIで分類して地図で振り返る"
emoji: "🍜"
type: "tech"
topics: ["snowflake", "cortex", "streamlit", "googlemaps", "python"]
published: false
---

## この記事で分かること

スマホで撮った外食の写真を Snowflake に取り込み、AI で料理を分類し、店名を付けて地図で振り返るアプリを作りました。
画像の縮小、AI による分類、Google の API の呼び出し、地図アプリ、アプリ上での手直しまで、すべて Snowflake の中で動いています。
画像のような非構造データを Snowflake でどこまで扱えるかを知りたい方に向けて、構成と作り方をまとめます。

:::message
内容は記事作成時点のものです。
仕様は変更され得るため、最終的には最新の公式ドキュメントで確認ください。
:::

![](/images/i430-snowflake-dining-photo-map/cover.png)

## やってみたかったこと

私は外食すると、料理を iPhone で撮ることが多いです。
あとでフォトライブラリを見返して、どんなものを食べたかを振り返るためです。

行った店は、Google マップの「行った」リストに入れています。
近くに寄ったときに、ここの店はおいしかったなと思い出すのに使っています。

撮った写真は、Google フォトに自動でバックアップされるようにしています。
その結果、写真には撮影日時と位置が残り、店は「行った」リストに残ります。

記録はそろっているのに、「いつ・どこで・何を食べたか」をまとめて振り返るのは難しいままでした。
写真は撮った順に並ぶだけで、店名や料理の種類と合わせて見ることはできません。
そこで、写真と「行った」リストを合わせて地図の上に並べ、外食の記録を振り返れるようにしてみました。

### 同じことを試すのに必要なもの

次の3つがあれば、同じことを試せます。

- **自分が食べた料理や行った店の写真（位置情報付き）**
  地図に置くため、撮影位置が記録されている必要があります。位置情報があれば、どこに保存した写真でも使えます。
- **Google マップの「行った」リスト**
  写真に店名を付けるときに使います。
- **Google Places API のキー**
  「行った」の店の位置を調べるときに使います。

## Snowflake の中だけで完結する構成

Snowflake の中のオブジェクトと、それぞれの読み書きの関係は次のとおりです。

![システム概要図](/images/i430-snowflake-dining-photo-map/overview.png)

処理の流れで並べると、次のようになります。

```mermaid
flowchart LR
  T[Google Takeout] -->|手元で JPEG にして PUT| S1
  subgraph SF[Snowflake]
    S1[1. 格納<br>stage] --> S2[2. 加工<br>Python ストアド<br>プロシージャ]
    S2 --> S3[3. AI による分類<br>AI_CLASSIFY]
    S3 --> S4[4. 外部 API<br>外部アクセス統合]
    S4 --> S5[5. Marketplace<br>Overture Maps]
    S5 --> S6[6. アプリ<br>Streamlit in Snowflake]
    S6 <--> S7[7. 書き戻し<br>確定した店の表]
  end
  S4 <-->|店名で検索| G[Google Places API]
```

写真を stage に置いてからは、処理はすべて Snowflake の中で進みます。
手元で行うのは、Takeout の zip から写真を取り出し、iPhone の HEIC 形式を JPEG に変えて stage に上げるところまでです。

画像のような非構造データを分析するときによく使う工程を、すべて Snowflake の機能でまかなっています。
工程ごとに使った機能は、次の7つです。

1. **非構造データの格納：stage とディレクトリテーブル**
   写真を stage に置き、ディレクトリテーブルでファイルの一覧を SQL から引けるようにします。
2. **非構造データの加工：Python のストアドプロシージャ**
   stage の写真を Pillow で読み、AI に渡す大きさに縮小して stage に書き戻します。
3. **AI による分類：AI_CLASSIFY**
   stage の画像を `TO_FILE` で渡し、写真に写っている料理を分類します。
4. **外部 API へのアクセス：外部アクセス統合とシークレット**
   Snowflake の中から Google Places API を呼び、「行った」の店の位置を調べます。API キーはシークレットに入れます。
5. **Marketplace のデータ利用：Overture Maps**
   写真の近くにある飲食店を `ST_DWITHIN` で探します。「行った」に入れていない店にも名前を付けられます。
6. **アプリ：Streamlit in Snowflake**
   写真の位置を地図に並べ、点を選ぶとその場所の写真と店名を表示します。
7. **アプリからの書き戻し：表への MERGE**
   自動で付いた店名をアプリ上で確定したり選び直したりして、その結果を表に保存します。

Snowflake から外へ通信するのは、4番目で Google に店名を送るときだけです。
写真そのものは Snowflake の外に出しません。

## 作るときに工夫したところ

作るときに工夫したのは次の4点です。

- AI による分類を2段階に分ける
- AI に渡す画像を Snowflake の中で縮小する
- 「行った」リストと Places API の結果を店の ID で突き合わせる
- 位置だけで店名を決めない

### AI による分類を2段階に分ける

AI_CLASSIFY に一度で21分類をかけるのではなく、2回に分けました。
1段目では全部の写真に「食べ物か、食べ物以外か」だけを判定させ、2段目では食べ物と判定された写真だけを21分類にかけます。

![2段階で分類する](/images/i430-snowflake-dining-photo-map/kufu_two_stage.png)

2段階にしたのは、1枚あたりの料金が分類の数で大きく変わったからです。
50枚で試したところ、2択は1枚851トークン、21分類は1枚1,882トークンでした。
2,547枚で見積もると、全件を21分類にかける場合の約7.8クレジットに対して、2段階では約5.5クレジットになり、約3割減ります。

カテゴリを直して分類し直すときも、2段目だけを流せば済みます。
実際に一度カテゴリの説明文を直し、食べ物と判定された742枚だけを分類し直しました。

1段目で食べ物以外とされた写真から無作為に90枚を確認したところ、食べ物の見落としは0枚でした。
21分類のカテゴリそのものは、料理名の一覧を全部どこかのカテゴリに割り当てられるかをスクリプトで確かめた程度で、簡易的に作っています。

### AI に渡す画像を Snowflake の中で縮小する

iPhone の写真は 4284×5712 などの大きさがあり、そのまま AI に渡すとトークンを多く使います。
そこで、地図アプリで見せる原寸の写真とは別に、AI_CLASSIFY に渡す長辺384pxの JPEG を作りました。

同じ5枚の写真を「食べ物 / 食べ物以外」の2択で分類して比べたところ、原寸では1枚あたり約3,490トークン、384pxでは約815トークンでした。
消費したクレジットも、0.0283 から 0.0066 へと約4分の1になりました。
5枚とも、分類の結果は同じでした。

![AI に渡す画像を縮小する](/images/i430-snowflake-dining-photo-map/kufu_resize.png)

縮小は Python のストアドプロシージャで、stage の写真を読んで stage に書き戻します。
手元の Python で縮小した結果と20枚で比べたところ、寸法は20枚すべてで一致し、画素の差は平均 1.03/255 でした。
AI_CLASSIFY の結果も、20枚中19枚で完全に一致しました。

XS のウェアハウスで、20枚の縮小に15.4秒かかりました。
今回 Snowflake の中で縮小したのはこの20枚で、残りは手元で同じ条件で縮小したものを使っています。

### 「行った」リストと Places API の結果を店の ID で突き合わせる

Takeout で書き出した「行った」リストには、緯度経度が入っていません。
入っているのは店名と、Google マップの URL に含まれる `0x...:0x...` という形の ID だけです。

そこで、店名で Places API を検索し、返ってきた店の位置を使うことにしました。
ただし、店名だけで検索すると、同じチェーンの別の支店が返ってくることがあります。

この ID の後半は、Google マップの店の ID（CID）を16進数で表したものです。
Places API が返す `googleMapsUri` の `?cid=` の値（10進数）と一致したときだけ、同じ店と判定しました。

![店の ID で突き合わせる](/images/i430-snowflake-dining-photo-map/kufu_cid.png)
360件の「行った」の店のうち、331件で ID が一致しました。

### 位置だけで店名を決めない

写真の位置の近くに店が1軒しかなければ、その店で食べたと考えてよさそうです。
しかし実際には、写真から50m 以内にある飲食店は中央値で10.5軒あり、多い写真では118軒ありました。
これだけ店があると、一番近い店を機械的に付けても、隣の店の名前が付いてしまいがちです。

そこで、店名は次の順に判定し、決められないときは「店名なし」にしました。

![位置だけで店名を決めない](/images/i430-snowflake-dining-photo-map/kufu_store_name.png)

範囲は、写真に記録された GPS の誤差を使って30m〜100m で変えています。
この方法で、639枚の外食の写真のうち329枚に店名が付きました。
残りの310枚は、アプリ上で近くの店から選べるようにしています。

自動で付けた店名は、アプリでは「自動」と表示し、なぜその店になったかも出します。
自分で OK を押した店だけを「確定」として扱います。

## 実際に動かしてみよう

前半でアプリを構築し、後半で実際に使ってみます。
SQL はそれぞれ要点だけを載せています。
全部の SQL と手順は、記事の最後に載せたリポジトリにあります。

### アプリを構築する

#### ステップ1: 写真を stage に取り込む

[AI_CLASSIFY](https://docs.snowflake.com/en/sql-reference/functions/ai_classify) は、`SNOWFLAKE_FULL` で暗号化した内部 stage のファイルを扱えないため、`SNOWFLAKE_SSE` で stage を作ります。
ディレクトリテーブルを有効にしておくと、stage のファイルを SQL で一覧にできます。

:::details stage を作る SQL

```sql
CREATE STAGE FOOD_PHOTO_MAP.CORE.PHOTOS
  ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')
  DIRECTORY = (ENABLE = TRUE);
```

:::

手元で JPEG に変えた写真を PUT で上げたあと、ディレクトリテーブルで件数を確かめます。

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

原寸の写真は約8GB ありますが、AI に渡す縮小版は64MB に収まっています。

#### ステップ2: Python のストアドプロシージャで縮小する

stage の写真を `session.file.get_stream` で読み、縮小して `put_stream` で書き戻します。

:::details 縮小するストアドプロシージャ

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

#### ステップ3: AI_CLASSIFY で料理を分類する

1段目は、食べ物かどうかの2択です。
画面やポスターに映った料理は、EXIF では見分けられないため、説明文で「食べ物以外」に入れるよう指示しています。

:::details 1段目の分類を実行する SQL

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

結果を集計します。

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

XS のウェアハウスで、2,547枚の判定は1分33秒で終わりました。
2段目は、この742枚だけに21分類をかけます。
SQL の形は同じで、カテゴリを21個並べ、`output_mode` を `multi` にしています。

#### ステップ4: Snowflake の中から Places API を呼ぶ

外に出られる先を `places.googleapis.com` だけに絞ったネットワークルールを作り、外部アクセス統合に登録します。
API キーはシークレットに入れ、統合から使えるようにします。

:::details 外部アクセスの設定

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

プロシージャの中では、`_snowflake.get_generic_secret_string` でキーを取り出して Text Search を呼びます。
返ってきた店のうち、「行った」の ID と CID が一致したものだけを採用します。

:::details Places API を呼ぶストアドプロシージャ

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
    # （全文はリポジトリの sql/17_visited_geo.sql）
    ...
$$;

CALL FOOD_PHOTO_MAP.CORE.FETCH_VISITED_GEO(400);
```

:::

突き合わせの結果を確かめます。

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

#### ステップ5: Overture Maps で近くの飲食店を探す

Marketplace で Overture Maps の Places のデータを取得すると、`OVERTURE_MAPS_PLACES` というデータベースとして使えます。
写真ごとに、200m 以内にある場所を `ST_DWITHIN` で集めます。

:::details 近くの店を集める SQL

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

この候補と、ステップ4で位置が分かった「行った」の店を使って、工夫の章で示した順に店名を付けます。
付け方ごとの枚数は次のとおりです。

```sql
SELECT store_method, COUNT(*) AS n
FROM FOOD_PHOTO_MAP.APP.FOOD_PHOTOS
GROUP BY 1 ORDER BY 2 DESC;
```

実行結果:

```
+-------------------+-----+
| STORE_METHOD      | N   |
|-------------------+-----|
| none              | 310 |
| auto_visited_geo  | 234 |
| single_nearby     | 44  |
| auto_visited_name | 24  |
| visited_ambiguous | 22  |
| confirmed         | 5   |
+-------------------+-----+
```

`auto_visited_geo` は範囲内に「行った」の店が1軒だけあった写真、`visited_ambiguous` は2軒以上あって決めきれなかった写真です。
`confirmed` は、アプリ上で私が OK を押した写真です。

#### ステップ6: Streamlit in Snowflake で地図にする

地図は pydeck の `ScatterplotLayer` で描きます。
`st.pydeck_chart` に `on_select="rerun"` を渡すと、選んだ点をアプリ側で受け取れます。

```python
deck = pdk.Deck(
    layers=[layer],
    initial_view_state=initial,
    tooltip={"text": "{store_text}\n{taken_text}\n{label_text}"},
)
event = st.pydeck_chart(deck, on_select="rerun", selection_mode="single-object", key="map", height=560)
```

#### ステップ7: アプリから確定した店を書き戻す

OK を押した店は、`MERGE` で表に保存します。
表示用のビューでは、この表にある店を自動で付けた店より優先します。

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

写真の欄は `@st.fragment` の中に置き、保存したあとは `st.rerun(scope="fragment")` でその欄だけを描き直します。
ページ全体を描き直さないので、地図で選んだ点が外れません。

### アプリを使ってみる

アプリを開くと、外食の写真が日本地図の上に点で並びます。
639枚の写真が、309か所に分かれて表示されています。

![日本全体の地図](/images/i430-snowflake-dining-photo-map/map_overview.png)

サイドバーでカテゴリを選ぶと、そのカテゴリの写真だけが地図に残ります。
「ラーメン・つけ麺」を選ぶと、147枚・105か所に絞られました。

![カテゴリをラーメンに絞った地図](/images/i430-snowflake-dining-photo-map/map_ramen.png)

点を選ぶと、その場所で撮った写真と店名が表示されます。
店名の下には、なぜその店になったかが出ます。
千葉のラーメン山岡家で撮った次の写真は、写真から30m 以内にある「行った」の店が1軒だけだったので、その店が自動で付いています。

![写真と店名、理由の表示](/images/i430-snowflake-dining-photo-map/place_detail.png)

自動で付いた店が合っていれば、「この店で OK」を押して確定します。
同じ場所で前後3時間以内に撮った未確定の写真があるときは、同じ食事とみなして「この店で OK（3 枚）」のようにまとめて確定できます。

店が違っていたときは、「店を選び直す」を開いて近くの店の一覧から選びます。
一覧には、写真から200m 以内にある Overture の飲食店が近い順に並びます。
この写真では16件が候補になり、Overture のデータでも同じ店が一番近く（8m）にありました。

![店を選び直す一覧](/images/i430-snowflake-dining-photo-map/choose_store.png)

## 注意点

### Places API で取った緯度経度は30日までしか保存できない

Places API で取得した内容は、そのままずっと保存してよいわけではありません。
[Places API のポリシー](https://developers.google.com/maps/documentation/places/web-service/policies)では、place ID は期限なく保存できますが、緯度経度は30日までの一時保存に限られています。
Google が返した店名や住所は、保存してよい例外に入っていません。

そこで、店名を付け終えたら、Google から取った緯度経度・店名・住所を表から消しました。
残しているのは、place ID と、写真と店を結び付けた結果だけです。
アプリで「行った」の店から選び直す候補が要るのは、近くに「行った」の店が2軒以上あった写真だけなので、その写真の分だけ候補を別の表に残しています。

```sql
UPDATE FOOD_PHOTO_MAP.CORE.VISITED_GEO
SET latitude = NULL, longitude = NULL, display_name = NULL, address = NULL;
```

結び付けた結果は残っているので、写真を追加しない限り Places API を呼び直す必要はありません。
写真を追加したときは、位置を取り直して店名を付け、また消す、という順で動かします。

## ソースコード

このアプリの SQL と Streamlit のコードは、次のリポジトリで公開しています。

https://github.com/GTK0326/snowflake-food-photo-map-public

## まとめ

撮りためた外食の写真と「行った」リストを、Snowflake の中だけで地図アプリにしました。
自分が行った店が、日付と写真付きで地図に並び、あのときあそこで何を食べたかをすぐに振り返れるようになりました。
もともとやってみたかったことが形になり、旅行先で食べたものを思い出すのにも役立っています。

## 参考リンク

- [Directory tables](https://docs.snowflake.com/en/user-guide/data-load-dirtables)
- [Writing stored procedures with SQL and Python](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-overview)
- [AI_CLASSIFY](https://docs.snowflake.com/en/sql-reference/functions/ai_classify)
- [TO_FILE](https://docs.snowflake.com/en/sql-reference/functions/to_file)
- [External network access overview](https://docs.snowflake.com/en/developer-guide/external-network-access/external-network-access-overview)
- [ST_DWITHIN](https://docs.snowflake.com/en/sql-reference/functions/st_dwithin)
- [About Streamlit in Snowflake](https://docs.snowflake.com/en/developer-guide/streamlit/about-streamlit)
