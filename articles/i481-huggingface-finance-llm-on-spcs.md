---
title: "Hugging Faceの金融特化LLMを、2つのコマンドでSnowflakeの中に置いて推論する"
emoji: "💹"
type: "tech"
topics: ["snowflake", "huggingface", "spcs", "llm", "snowparkml"]
published: false
---

## この記事で分かること

Hugging Face の金融特化 LLM を、Snowflake の中の操作だけで GPU にデプロイし、推論まで通しました。分野特化のモデルも自社の Snowflake の中で動かせることを示すのが目的です。

使ったのは `log_model` と `create_service` の 2 つのコマンドだけです。モデルのダウンロードも推論用イメージのビルドも、Snowflake 側で行われます。英語の決算資料の文を解説させ、回答をテーブルに書き戻すところまで確認しました。

公式ドキュメント: [Hugging Face pipeline](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)

:::message
内容は記事作成時点のものです。
仕様は変わる可能性があるため、最新の公式ドキュメントもご確認ください。
Hugging Face のモデルをレジストリに登録する機能（`TransformersPipeline`）は Preview 機能です。
記事中のモデルの出力は、そのまま金融の判断に使えるものではありません。
モデルカードにも、重要な金融データは公式の情報源で確認するよう書かれています。
:::

![](/images/i481-huggingface-finance-llm-on-spcs/cover.png)

## 分野特化の LLM を自分で動かすには、用意するものが多い

Snowflake で LLM を使う一番手軽な方法は、AI_COMPLETE で提供モデルを呼ぶことです。ただし、選べるのは Snowflake が用意したモデルだけです。金融や法務などの分野特化モデルも、提供リストに無ければ使えません。

リストに無いモデルを動かすには、推論の環境を自分で用意します。Snowflake の外で動かす場合、用意するものは次の 4 つです。

- **GPU の実行環境**
  ECS や SageMaker などで GPU のインスタンスを用意し、推論サーバーを動かします
- **推論サーバーのイメージ**
  vLLM などで推論サーバーを組み、Docker イメージにしてレジストリへ push します
- **モデルの取得と保管**
  Hugging Face のトークンを管理し、ダウンロードした重みを S3 などに置きます
- **Snowflake とのつなぎ込み**
  推論したいデータを外へ渡し、結果を Snowflake に書き戻す経路と認証を作ります

Snowflake の中で動かすなら、Snowpark Container Services（SPCS）を使えます。ただ、以前は SPCS でも、Docker イメージを手元でビルドして push し、サービス仕様の YAML を書く必要がありました。Docker と推論サーバーの知識が前提で、気軽には試せませんでした。

## 2 つのコマンドで、Hugging Face のモデルを Snowflake の中で動かせる

今は Snowflake ML の 2 つのコマンドで、Hugging Face のモデルを SPCS で動かせます。

- **`log_model`**
  Hugging Face のモデルを、Snowflake のモデルレジストリに登録します。`compute_pool_for_log` にコンピュートプールを指定すると、ダウンロードと登録が Snowflake 側で行われます
- **`create_service`**
  登録したモデルを、SPCS のサービスとして起動します。推論用イメージのビルドも Snowflake 側で行われ、推論サーバーには vLLM が自動で選ばれました

手元には、Docker の環境も推論サーバーのコードも用意していません。

今回使ったモデルは次のとおりです。

- **モデル**
  [OVHaiLLM/Qwen-Open-Finance-R-8B](https://huggingface.co/OVHaiLLM/Qwen-Open-Finance-R-8B)（Dragon LLM による金融・経済向けのモデル）
- **ベースモデル**
  Qwen3-8B
- **ライセンス**
  Apache-2.0
- **対応言語**
  英語・フランス語・ドイツ語（日本語は対象外のため、題材は英語の文にしました）
- **アクセス制限**
  ゲート付きです。Hugging Face で利用条件に同意し、トークンを使って取得します

なお、この記事は AI_COMPLETE より性能が上だと示すものではありません。

## Snowflake の外に作るものがなくなる

Snowflake の外で推論環境を作る場合の構成は、たとえば次のようになります。

![Snowflake の外で推論環境を作る場合の構成例](/images/i481-huggingface-finance-llm-on-spcs/arch_outside.png)

今回の構成は次のとおりです。

![Snowflake の中で動かす今回の構成](/images/i481-huggingface-finance-llm-on-spcs/arch_inside.png)

外で動かす構成では、GPU の環境、イメージのレジストリ、モデルの保管場所を別に持ちます。さらに、Snowflake とデータを受け渡す経路と認証を作り、運用し続ける必要があります。

今回の構成では、モデルの取得からデプロイ、推論、結果の書き戻しまでが Snowflake の中で終わります。データを外に出さないので、つなぎ込みの経路や認証も要りません。

## 実際に動かしてみよう

ここからは、ノートブックで実行したコードと結果を順に示します。

:::details 準備：データベース・シークレット・GPU プール・入力テーブルを作る

```sql
CREATE DATABASE IF NOT EXISTS HF_FIN_DB;
CREATE SCHEMA IF NOT EXISTS HF_FIN_DB.DEMO;

-- Hugging Face のトークンを入れるシークレット（値は自分で設定する）
CREATE SECRET IF NOT EXISTS HF_FIN_DB.DEMO.HF_TOKEN
  TYPE = GENERIC_STRING
  SECRET_STRING = '<Hugging Faceのトークン>';

-- 推論用の GPU プール（停止状態で作成し、最大 1 ノードに抑える）
CREATE COMPUTE POOL IF NOT EXISTS HF_GPU_POOL
  MIN_NODES = 1
  MAX_NODES = 1
  INSTANCE_FAMILY = GPU_NV_S
  AUTO_RESUME = TRUE
  AUTO_SUSPEND_SECS = 300
  INITIALLY_SUSPENDED = TRUE;

-- 解説させる英文（この検証のために作った架空の文）
CREATE OR REPLACE TABLE HF_FIN_DB.DEMO.EARNINGS_TEXT (ID INT, TEXT STRING);
INSERT INTO HF_FIN_DB.DEMO.EARNINGS_TEXT VALUES
 (1, 'Revenue for the third quarter was $4.2 billion, up 12% year over year, while operating margin declined 150 basis points to 18.5% due to higher freight costs and a less favorable product mix.'),
 (2, 'We are lowering our full-year adjusted EPS guidance to a range of $3.10 to $3.25 from $3.40 to $3.55, reflecting softer demand in Europe and a stronger U.S. dollar.'),
 (3, 'Free cash flow was $610 million in the quarter, and we returned $450 million to shareholders through dividends and share repurchases while keeping net leverage at 1.8x EBITDA.');
```

:::

### ステップ1: Hugging Face のモデルをレジストリに登録する

ゲート付きのモデルなので、`token_or_secret` にシークレットの完全修飾名を渡します。重みは F32 で公開されているため、`model_kwargs` で bf16 を指定しました。

```python
from snowflake.ml.registry import Registry
from snowflake.ml.model.models import huggingface

reg = Registry(session=session, database_name="HF_FIN_DB", schema_name="DEMO")

model = huggingface.TransformersPipeline(
    model="OVHaiLLM/Qwen-Open-Finance-R-8B",
    task="text-generation",
    token_or_secret="HF_FIN_DB.DEMO.HF_TOKEN",
    model_kwargs={"torch_dtype": "bfloat16"},
    compute_pool_for_log="SYSTEM_COMPUTE_POOL_CPU",
)
mv = reg.log_model(model, model_name="QWEN_OPEN_FINANCE_R_8B", version_name="V1")
```

登録は約 13 分で終わりました。登録されたモデルの関数を確認します。

```sql
SHOW FUNCTIONS IN MODEL HF_FIN_DB.DEMO.QWEN_OPEN_FINANCE_R_8B VERSION V1;
```

実行結果（`name` と `arguments` のみ抜粋）:
```
name: __CALL__
arguments: (MESSAGES ARRAY, TEMPERATURE FLOAT, MAX_COMPLETION_TOKENS NUMBER, STOP ARRAY, N NUMBER, STREAM BOOLEAN, TOP_P FLOAT, FREQUENCY_PENALTY FLOAT, PRESENCE_PENALTY FLOAT, RESPONSE_FORMAT OBJECT, MODEL VARCHAR)
```

`text-generation` で登録すると、入出力は OpenAI のチャット形式になりました。`MESSAGES` にチャットの履歴を渡し、生成の設定は別の引数で指定します。

ステップ1が終わった時点の状態は次のとおりです。

![ステップ1が終わった時点の状態](/images/i481-huggingface-finance-llm-on-spcs/step1.png)

### ステップ2: GPU プールにデプロイする

`create_service` でサービスを作ります。イメージのビルドは CPU プールで行い、GPU プールはサービスの起動だけに使いました。`inference_engine_options` を指定した理由は、後の「デプロイでつまずいた 2 つの点」で説明します。

```python
SERVICE = "HF_FIN_DB.DEMO.QWEN_FIN_SVC"
mv.create_service(
    service_name=SERVICE,
    service_compute_pool="HF_GPU_POOL",
    image_build_compute_pool="SYSTEM_COMPUTE_POOL_CPU",
    gpu_requests="1",
    min_instances=1,
    max_instances=1,
    inference_engine_options={"engine": "vllm", "engine_args_override": ["--max-model-len=16384"]},
)
```

`create_service` は約 10 分で返りました。ただし、この時点では推論コンテナがまだモデルを読み込んでいます。推論を呼ぶ前に、コンテナが READY になったことを確認します。

```sql
SHOW SERVICE CONTAINERS IN SERVICE HF_FIN_DB.DEMO.QWEN_FIN_SVC;
```

実行結果（`container_name` と `status` のみ抜粋）:
```
model-inference:READY
prometheus-otel-collector:READY
proxy:READY
```

`create_service` が返ってから約 1 分で、`model-inference` が READY になりました。

ステップ2が終わった時点の状態は次のとおりです。

![ステップ2が終わった時点の状態](/images/i481-huggingface-finance-llm-on-spcs/step2.png)

### ステップ3: 決算資料の文を解説させ、結果をテーブルに書き戻す

テーブルの英文をチャット形式のメッセージにして渡します。生成の設定は `params` で渡します（理由は後の「デプロイでつまずいた 2 つの点」で説明します）。

```python
import json
import pandas as pd

src = session.table("EARNINGS_TEXT").to_pandas()
instr = ("You are a financial analyst. Explain the following excerpt from a company's "
         "earnings release to a non-specialist reader. Summarize what it says, "
         "the key figures, and what it may imply. Answer in English. Excerpt: ")
msgs = [[{"role": "user", "content": [{"type": "text", "text": instr + t}]}] for t in src["TEXT"]]

out = mv.run(pd.DataFrame({"messages": msgs}), service_name=SERVICE,
             params={"max_completion_tokens": 3000, "temperature": 0.6, "top_p": 0.95})

rows = []
for i, r in out.reset_index(drop=True).iterrows():
    ch = r["choices"]; ch = json.loads(ch) if isinstance(ch, str) else ch
    us = r["usage"]; us = json.loads(us) if isinstance(us, str) else us
    rows.append({"ID": int(src.loc[i, "ID"]),
                 "ANSWER": ch[0]["message"]["content"],
                 "USAGE": json.dumps(us, default=str)})
session.create_dataframe(pd.DataFrame(rows)).write.mode("overwrite").save_as_table("EARNINGS_EXPLAINED")
```

3 件の推論は 30 秒で返りました。書き戻したテーブルを確認します。

```sql
SELECT ID, USAGE FROM HF_FIN_DB.DEMO.EARNINGS_EXPLAINED ORDER BY ID;
```

実行結果:
```
+----------------------------------------------------------------------------+
| ID | USAGE                                                                 |
|----+-----------------------------------------------------------------------|
| 1  | {"completion_tokens": 585, "prompt_tokens": 105, "total_tokens": 690} |
| 2  | {"completion_tokens": 624, "prompt_tokens": 105, "total_tokens": 729} |
| 3  | {"completion_tokens": 587, "prompt_tokens": 98, "total_tokens": 685}  |
+----------------------------------------------------------------------------+
```

回答は、`<think>` から始まる思考部分のあとに最終的な解説が続く形でした。ID 2（通期の EPS 見通しの引き下げ）の解説は次のとおりです。

```
The company is reducing its projected profit per share (EPS) for the year to between $3.10 and $3.25, down from $3.40 to $3.55. This change reflects weaker sales in Europe and the impact of a stronger U.S. dollar.

**Key points:**
- **Lower EPS range**: The company now expects profits per share to be lower than previously anticipated.
- **Europe demand**: Sales in Europe are weaker, likely due to slower economic activity or reduced consumer spending.
- **Stronger dollar**: A stronger dollar makes the company's products more expensive for international buyers, reducing revenue when converted back to U.S. dollars.
```

数値を正しく読み取り、引き下げの理由も整理できています。

ステップ3が終わった時点の状態は次のとおりです。

![ステップ3が終わった時点の状態](/images/i481-huggingface-finance-llm-on-spcs/step3.png)

## デプロイでつまずいた 2 つの点

手順どおりに進めても、つまずいた点が 2 つありました。どちらも、このモデルに限らず起こりえます。

### GPU_NV_S では、コンテキスト長の既定値のままだと起動できない

最初は `inference_engine_options` を指定せずにデプロイしました。すると推論コンテナが起動に失敗して再起動を繰り返し、ログに次のエラーが出ました。

```
ValueError: To serve at least one request with the model's max seq len (40960), (5.62 GiB KV cache is needed, which is larger than the available KV cache memory (3.16 GiB). Based on the available memory, the estimated maximum model length is 22992.
```

vLLM は起動時に、モデルの最大コンテキスト長（このモデルは 40960 トークン）で 1 リクエスト分の KV キャッシュを確保しようとします。GPU_NV_S の GPU は A10G（24GB）1 枚です。bf16 のモデル本体（15.27 GiB）を載せると、残りのメモリでは足りませんでした。

`--max-model-len=16384` を渡すと、再起動なしで READY になりました。長いコンテキストに対応したモデルを小さい GPU で動かすときは、同じことが起こりえます。

### 生成の設定は、DataFrame の列ではなく params で渡す

最初は `max_completion_tokens` などを、メッセージと同じ DataFrame の列として渡していました。エラーにはなりませんでしたが、3 件とも `completion_tokens` が 250 で止まり、回答は思考部分の途中で切れていました。

このモデルは、生成の設定を `params` で受け取る形で登録されていました。列で渡した値は使われず、`max_completion_tokens` の既定値 250 が使われたと考えられます。

`mv.run(..., params={...})` で渡すと、指定した上限が効きました。`params` は呼び出しごとに指定するので、サービスを作り直す必要はありません。

## まとめ

Hugging Face の金融特化モデルを、`log_model` と `create_service` の 2 つのコマンドで Snowflake の中にデプロイし、推論結果をテーブルに書き戻せました。GPU の環境、イメージ、Snowflake とのつなぎ込みは、どれも自分で用意していません。

提供モデルに無い分野特化のモデルを、データのそばで動かしたいときに使える手順です。詳しい仕様は、[Snowflake 公式ドキュメントの「Hugging Face pipeline」](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)をご確認ください。

## 検証コード

この記事のハンズオンで使用したコードを Jupyter Notebook（.ipynb）形式で公開しています。

Snowflake Notebooks にインポートして、そのまま自分の環境で実行できます。

[📓 検証ノートブックを開く（GitHub）](https://github.com/GTK0326/zenn-content/blob/main/notebooks/i481-huggingface-finance-llm-on-spcs.ipynb)

## 参考リンク

- [Hugging Face pipeline](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)
