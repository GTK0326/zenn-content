---
title: "Hugging Faceの金融特化LLMを、Snowflakeの中だけでGPUにデプロイして推論した"
emoji: "💹"
type: "tech"
topics: ["snowflake", "huggingface", "spcs", "llm", "snowparkml"]
published: false
---

## この記事で分かること

Hugging Face（HF）に公開されている金融特化の LLM を、Snowflake の中の操作だけで GPU にデプロイし、推論まで通した記事です。ローカルで Docker イメージを作る作業はしていません。

使った API は `log_model` と `create_service` の 2 つです。モデルのダウンロードもイメージのビルドも Snowflake 側で行われます。英語の決算資料の文を解説させ、回答をテーブルに書き戻すところまで確認しました。

公式リリースノート: [Snowflake Documentation](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)

:::message
内容は記事作成時点のものです。
仕様は変わる可能性があるため、最新の公式ドキュメントもご確認ください。
HF モデルのレジストリ登録（`TransformersPipeline`）は Preview 機能です。
:::

## Snowflake で使える LLM は、提供されているものに限られていた

Snowflake で LLM を使う一番手軽な方法は、AI_COMPLETE で提供モデルを呼ぶことです。ただし、選べるのは Snowflake が用意したモデルだけです。金融や法務のような特定分野に調整されたモデルを使いたくても、提供リストに無ければ使えません。

自分で選んだモデルを動かすには、Snowpark Container Services（SPCS）を使う方法がありました。これまでの手順は次の 3 段階です。

1. ローカルで Docker イメージをビルドする
2. Snowflake のイメージリポジトリに push する
3. サービス仕様の YAML を書いて `CREATE SERVICE` する

Docker の環境と、推論サーバーを組む知識の両方が必要でした。データ分析の担当者が気軽に試せる手順ではありません。

HF からのモデル取り込み自体は、すでに Snowsight の画面からも試せます。[クラスメソッドさんの記事](https://dev.classmethod.jp/articles/import-hugging-face-model-snowflake-model-registry-preview/)では、検証済みリストにあるモデルをレジストリへ取り込むところまでが紹介されています。この記事では、検証済みリストに無いモデルでデプロイと推論まで通します。

## log_model と create_service で、取り込みからデプロイまで済む

Snowflake ML の `TransformersPipeline` を使うと、HF のモデルをモデルレジストリへ登録できます。`compute_pool_for_log` にコンピュートプールを指定すると、ダウンロードと登録が Snowflake 側で行われます。手元にモデルを落とす必要はありません。

登録したモデルは `create_service` で SPCS のサービスとして起動でき、推論用イメージのビルドも Snowflake 側で行われます。

今回使ったモデルは次のとおりです。

- **モデル**
  `OVHaiLLM/Qwen-Open-Finance-R-8B`（Dragon LLM による金融・経済向けのモデル）
- **ベースモデル**
  Qwen3-8B
- **ライセンス**
  Apache-2.0
- **対応言語**
  英語・フランス語・ドイツ語（日本語は対象外のため、題材は英語の文にしました）
- **アクセス制限**
  ゲート付き。HF で利用条件に同意し、トークンを使って取得します

なお、この記事は AI_COMPLETE より性能が上だと示すものではありません。目的は、分野特化のモデルを自社の Snowflake の中に持てると示すことです。

## Before / After：Docker の作業が API 呼び出し 2 つになる

これまでの SPCS では、イメージの準備から自分で行っていました。

```powershell
# Before: ローカルでイメージを作って push し、YAML を書いてサービスを作る
docker build -t my_llm_server .
docker push <registry_url>/my_db/my_schema/my_repo/my_llm_server:latest
snow sql -q "CREATE SERVICE my_llm_svc IN COMPUTE POOL my_gpu_pool FROM SPECIFICATION_FILE = 'spec.yaml'"
```

今回の手順では、ノートブックの中で次の 2 つを呼ぶだけです。詳しい引数は後のステップで示します。

```python
# After: 取り込みとデプロイを Snowflake 側に任せる
mv = reg.log_model(model, model_name="QWEN_OPEN_FINANCE_R_8B", version_name="V1")
mv.create_service(service_name="QWEN_FIN_SVC", service_compute_pool="HF_GPU_POOL", gpu_requests="1")
```

違いはビルドする場所です。Docker の環境も推論サーバーのコードも用意しておらず、推論サーバーには Snowflake が vLLM を自動で選んでいました。

## 実際に動かしてみよう

検証環境は Enterprise Edition のアカウント（AWS us-west-2）です。操作はすべて Snowflake CLI から行いました。

当初は `snow notebook deploy` でノートブックを作る予定でしたが、次のエラーになりました。

```
505182 (0A000): SQL compilation error:
Creation of legacy notebooks has been disabled for this account.
```

そこで、ノートブックをステージに置いてノートブックプロジェクトを作り、`EXECUTE NOTEBOOK PROJECT` で実行しました（ステップ4）。実行ランタイムの snowflake-ml-python は 2.5.0 でした。

:::details 準備：データベース・シークレット・GPU プール・入力テーブルを作る

```sql
CREATE DATABASE IF NOT EXISTS HF_FIN_DB;
CREATE SCHEMA IF NOT EXISTS HF_FIN_DB.DEMO;

-- HF のトークンを入れるシークレット（値は自分で設定する）
CREATE SECRET IF NOT EXISTS HF_FIN_DB.DEMO.HF_TOKEN
  TYPE = GENERIC_STRING
  SECRET_STRING = '<HFトークン>';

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

### ステップ1: HF のモデルをレジストリに登録する

ゲート付きモデルなので、`token_or_secret` にシークレットの完全修飾名を渡します。重みは F32 で公開されているため、`model_kwargs` で bf16 を指定しました。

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

登録は約 13 分で終わりました。外部アクセス統合は指定していませんが、HF からの取得は成功しています。

登録されたモデルの関数を確認します。

```sql
SHOW FUNCTIONS IN MODEL HF_FIN_DB.DEMO.QWEN_OPEN_FINANCE_R_8B VERSION V1;
```

実行結果（`name` と `arguments` のみ抜粋）:
```
name: __CALL__
arguments: (MESSAGES ARRAY, TEMPERATURE FLOAT, MAX_COMPLETION_TOKENS NUMBER, STOP ARRAY, N NUMBER, STREAM BOOLEAN, TOP_P FLOAT, FREQUENCY_PENALTY FLOAT, PRESENCE_PENALTY FLOAT, RESPONSE_FORMAT OBJECT, MODEL VARCHAR)
```

`text-generation` で登録すると、OpenAI のチャット形式の入出力になりました。`MESSAGES` にチャット履歴を渡し、生成の設定は別の引数で指定する形です。

### ステップ2: GPU プールにデプロイする

`create_service` でサービスを作ります。イメージのビルドは CPU プールで行い、GPU プールはサービスの起動だけに使いました。`inference_engine_options` の意味は、後の「デプロイの落とし穴」で説明します。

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

`create_service` が返った時点では、推論コンテナはまだ READY ではありません。READY になるまで状態を確認します。

```sql
SHOW SERVICE CONTAINERS IN SERVICE HF_FIN_DB.DEMO.QWEN_FIN_SVC;
```

実行結果（`container_name` と `status` のみ抜粋）:
```
model-inference:READY
prometheus-otel-collector:READY
proxy:READY
```

`create_service` は約 10 分で返り、その約 1 分後に `model-inference` が READY になりました。

### ステップ3: 決算資料の文を解説させ、結果をテーブルに書き戻す

テーブルの英文をチャット形式のメッセージにして渡し、生成の設定は `params` で渡します。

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

3 件の推論は 30 秒で返りました。ノートブックはヘッドレス実行のため、結果は CLI からテーブルを読んで確認します。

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

回答は、`<think>` で始まる思考部分のあとに最終的な解説が続く形でした。ID 2（通期の EPS 見通しの引き下げ）の解説部分は次のとおりです。

```
The company is reducing its projected profit per share (EPS) for the year to between $3.10 and $3.25, down from $3.40 to $3.55. This change reflects weaker sales in Europe and the impact of a stronger U.S. dollar.

**Key points:**
- **Lower EPS range**: The company now expects profits per share to be lower than previously anticipated.
- **Europe demand**: Sales in Europe are weaker, likely due to slower economic activity or reduced consumer spending.
- **Stronger dollar**: A stronger dollar makes the company's products more expensive for international buyers, reducing revenue when converted back to U.S. dollars.
```

数値の読み取りと、引き下げの理由の整理はできています。一方で、ID 1 では 150 basis points の低下を「a 1.5% decline」と書いていました。正しくは 1.5 ポイントの低下です。

モデルの出力をそのまま金融の判断に使うことはできません。モデルカードにも、重要な金融データは公式の情報源で確認するよう書かれています。

### ステップ4: ノートブックを CLI から実行する

ここまでのコードを 1 つのノートブックにまとめ、CLI から実行しました。最後にサービスを削除し、GPU プールを停止する処理も入れています。

```sql
CREATE OR REPLACE NOTEBOOK PROJECT HF_FIN_DB.DEMO.HF_FIN_PROJ
  FROM '@HF_FIN_DB.DEMO.NB_STAGE/proj';

EXECUTE NOTEBOOK PROJECT HF_FIN_DB.DEMO.HF_FIN_PROJ
  MAIN_FILE = 'hf_fin.ipynb'
  COMPUTE_POOL = 'SYSTEM_COMPUTE_POOL_CPU'
  QUERY_WAREHOUSE = 'COMPUTE_WH'
  RUNTIME = 'V3-CPU-PY3.12';
```

成功した回の所要時間は次のとおりです。

- **登録（CPU プール）**
  約 13 分
- **デプロイ（イメージのビルドは CPU、サービスは GPU）**
  約 10 分
- **推論コンテナが READY になるまで**
  約 1 分
- **3 件の推論**
  30 秒

【確定値待ち】クレジットの実測値は、ACCOUNT_USAGE への反映を待って記載します。

## 実際に検証して分かった、デプロイの落とし穴

推論が通るまでに 4 回実行しました。失敗の原因のうち、同じ手順で再現しうるものを 3 つ挙げます。

### GPU_NV_S では、既定のコンテキスト長のまま起動できない

最初は `inference_engine_options` を指定せずにデプロイしたところ、推論コンテナが起動に失敗し、再起動を繰り返しました。コンテナのログには次のエラーが出ていました。

```
ValueError: To serve at least one request with the model's max seq len (40960), (5.62 GiB KV cache is needed, which is larger than the available KV cache memory (3.16 GiB). Based on the available memory, the estimated maximum model length is 22992.
```

GPU_NV_S の GPU は A10G（24GB）1 枚です。bf16 にしたモデル本体（15.27 GiB）は収まりましたが、最大長 40960 トークン分の KV キャッシュが入りませんでした。

`--max-model-len=16384` を渡すと、再起動なしで READY になりました。GPU を増やしても 1 枚あたりのメモリは変わらないため、この 8B モデルを GPU_NV_S で動かすには最大長を下げる必要がありました。

### create_service は、推論コンテナが READY になる前に返る

`create_service` は、イメージのビルドとサービスの作成が終わった時点で返り、推論コンテナのモデル読み込みは待ちません。返った直後に推論を呼ぶと、次のエラーになりました。

```
395004 (55000): Service QWEN_FIN_SVC not reachable: no service hosts found.
```

コンテナが起動に失敗している場合も、表に出るのはこのエラーだけです。原因を調べるには、サービスを削除する前に `SYSTEM$GET_SERVICE_LOGS` でコンテナのログを取っておきます。

### 生成の設定は、入力の列ではなく params で渡す

最初は `max_completion_tokens` などを、メッセージと同じ DataFrame の列として渡していました。エラーは出ませんでしたが、3 件とも `completion_tokens` が 250 で止まり、回答は思考部分の途中で切れていました。

このモデルは、生成の設定を `params` で受け取るシグネチャで登録されていました。列で渡した値は使われず、`max_completion_tokens` の既定値 250 が使われたと考えられます。`mv.run(..., params={...})` で渡すと、指定した上限が効きました。

## まとめ

HF の金融特化モデルを、Snowflake の中の操作だけで登録・デプロイし、推論結果をテーブルに書き戻せました。Docker の環境は不要で、つまずいた点はすべてデプロイの設定と呼び出し方でした。今回の 8B モデルは GPU_NV_S 1 ノードで動きました。

提供モデルに無い分野特化のモデルを、自社のデータのそばで動かしたい場面で試せる手順です。詳しい仕様は、[Hugging Face パイプラインの公式ドキュメント](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)を確認ください。

## 検証コード

この記事のハンズオンで使用したコードを Jupyter Notebook（.ipynb）形式で公開しています。

Snowflake Notebooks にインポートして、そのまま自分の環境で実行できます。

[📓 検証ノートブックを開く（GitHub）](https://github.com/GTK0326/zenn-content/blob/main/notebooks/i481-huggingface-finance-llm-on-spcs.ipynb)

## 参考リンク

- [Hugging Face pipeline](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/built-in-models/hugging-face)
- [snowflake.ml.model.TransformersPipeline](https://docs.snowflake.com/en/developer-guide/snowpark-ml/reference/latest/api/model/snowflake.ml.model.TransformersPipeline)
- [Real-time inference examples](https://docs.snowflake.com/en/developer-guide/snowflake-ml/inference/real-time-inference-examples)
- [EXECUTE NOTEBOOK PROJECT](https://docs.snowflake.com/en/sql-reference/sql/execute-notebook-project)
