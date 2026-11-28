---
title: "1本にまとめていた行アクセスポリシーを出所ごとに分ける——Snowflakeの複数タグ行アクセスポリシー"
emoji: "🧩"
type: "tech"
topics: ["snowflake", "governance", "security", "rowaccesspolicy", "tag"]
published: false
---

## この記事で分かること

行アクセスポリシーを管理していて、法令と社内方針のルールが1本のポリシーに混ざっている人向けの記事です。これまでは1テーブルに1本しか付けられないため、必要なルールの組み合わせごとにポリシーを作っていました。今回の機能で、ルール1つにつき1本のポリシー（この記事では「部品」と呼びます）をタグに設定し、テーブルごとに必要なタグを付けて組み合わせられるようになりました。

公式リリースノート: [Snowflake Documentation](https://docs.snowflake.com/en/release-notes/2026/other/2026-11-23-multiple-tag-based-row-access-policies)

:::message
内容は記事作成時点のものです。
仕様は変更され得るため、最終的には最新の公式ドキュメントで確認ください。
:::

![](/images/i431-multiple-tag-based-row-access-policies/cover.png)

## ルールの組み合わせごとに、ポリシーを作り分けていた

行の見せ方を決めるルールは、1か所から来るわけではありません。個人情報やインサイダー情報を誰に見せてよいかは、法令で決まります。どの部署にどの行を見せるかは、会社の方針で決まります。

それでも、テーブルに直接付けられる行アクセスポリシーは1本だけです。2本目を付けようとすると、次のエラーになります。

```
003549 (23505): Object TRADES already has a ROW_ACCESS_POLICY. Only one ROW_ACCESS_POLICY is allowed at a time.
```

そのため、テーブルに必要なルールをすべて1本に書き込むしかありませんでした。

個人情報・インサイダー・部署の3つのルールなら、考えられる組み合わせは次の7通りです。

```
RAP_PII_ONLY            個人情報
RAP_INSIDER_ONLY        インサイダー
RAP_DEPT_ONLY           部署
RAP_PII_INSIDER         個人情報 + インサイダー
RAP_PII_DEPT            個人情報 + 部署
RAP_INSIDER_DEPT        インサイダー + 部署
RAP_PII_INSIDER_DEPT    個人情報 + インサイダー + 部署
```

実際に使うのは、このうちのいくつかです。それでも、どのテーブルにどの組み合わせが要るかを考え、使う組み合わせごとにポリシーを作り分ける必要がありました。この記事の例では、取引・顧客・社員の3テーブルに3本を作ります。

![](/images/i431-multiple-tag-based-row-access-policies/before-after.png)

困るのは、ルールが変わったときです。個人情報のルールが変われば、個人情報を含むポリシーを全部直す必要があります。1本でも直し忘れると、そのテーブルだけ古いルールのまま個人情報が見え続け、エラーにもなりません。

## ルールごとに部品を作り、タグで組み合わせる

タグに設定した行アクセスポリシー（タグ経由の行アクセスポリシー）を、1つのテーブルに複数適用できるようになりました（Preview）。[ドキュメント](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)でも、すべてのルールを1つのポリシーにまとめる代わりに、独立したタグがそれぞれ行フィルタを持つ使い方が紹介されています。

やり方は、ルールごとにポリシーを1本作ってタグに設定し、テーブルには必要なタグだけを付けるというものです。複数のタグが付いたテーブルでは、すべてのポリシーを満たした行だけが見えます（AND）。この記事では、次の3つの部品を作ります。

- **RAP_LAW_PII**
  法令由来です。個人情報の行は、人事とコンプライアンスにだけ見せます。
- **RAP_LAW_INSIDER**
  法令由来です。インサイダー情報の行は、コンプライアンスにだけ見せます。
- **RAP_COMPANY_DEPT**
  社内方針由来です。各部署には自部署の行だけを見せます。

部品に分けて運用すると、実務では次の2つの場面にぶつかります。どちらも、この機能に用意された設定で対応できます。

### 同じルールを、部署列の名前が違うテーブルにも使いたいとき

取引テーブルでは部署の列が `DEPARTMENT`、社員テーブルでは `DEPT_CODE` という名前になっている、というのはよくあることです。タグ経由のポリシーは、既定ではポリシーの引数と同じ名前の列に効きます。そのままだと、社員テーブルには部署のルールが効きません。

この場合は、タグにポリシーを設定するときに、`ON` で列名の候補を並べます（シグネチャエイリアス）。部署の部品を2本作り分ける必要はありません。ハンズオンではステップ3で使います。

```sql
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  ON (DEPARTMENT STRING), (DEPT_CODE STRING);
```

### 監査担当だけ、部署の制限を外したいとき

監査担当には全部署の行を見せたい、ただし個人情報などの法令の制限は外したくない、という場面です。部品は既定ではすべて AND で効くので、「監査担当なら OK」という部品を足しても、部署のルールで絞られたままになります。

この場合は、部署の部品と「監査担当なら OK」の部品に `PERMISSIVE` を付けます。PERMISSIVE の部品同士は「どれか1つを満たせばよい」（OR）になり、法令の部品は引き続き「必ず満たす」（AND）でかかります。下は監査の部品の設定例で、部署の部品の切り替えも含めた手順はステップ5で示します。

```sql
-- 部署のルール OR 監査担当 のどちらかを満たせば、部署の制限は通過する
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_AUDIT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_AUDIT PERMISSIVE;
```

## ルールの変更で直す場所が、1か所になる

個人情報を見てよいのをコンプライアンスだけに変える場合で比べます。変わるのは、個人情報の条件の1行だけです。

Before では、個人情報を含むポリシーをすべて直します。この記事の例では3本です。

```diff
 RAP_PII_INSIDER_DEPT（取引用）
-  (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))
+  (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
 RAP_PII_ONLY（顧客用）
-  (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))
+  (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
 RAP_PII_DEPT（社員用）
-  (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))
+  (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
```

After では、個人情報の部品1本だけを直します。

```diff
 RAP_LAW_PII
-  NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE')
+  NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE'
```

Before では、ポリシー本体を差し替える `SET BODY` で、変更と関係ないインサイダーや部署の条件も含めて丸ごと書き直します。After では、どのテーブルにどの部品が付いているかをタグが覚えているので、部品を直せば付いている全テーブルに効きます。

## 実際に動かしてみよう

Enterprise Edition 以上のアカウントで、ACCOUNTADMIN ロールを使って実行します。ステップ1〜2で従来の方式の直し忘れを再現し、ステップ3〜4で部品の方式に移して同じ変更を入れます。ステップ5では、監査担当だけ部署の制限を外します。

### 登場するテーブルとロール

テーブルは3つで、列の構成をわざと変えています。社員は部署の列名が `DEPT_CODE` で、顧客には部署の列がありません。どの行が見えるべきかを判断できるよう、中身も載せます。

```
TRADES（取引）       ID  DEPARTMENT  個人情報  インサイダー
                     1   SALES       -         -
                     2   SALES       あり      -
                     3   SALES       -         あり
                     4   HR          あり      -
                     5   HR          -         -

CUSTOMERS（顧客）    ID  個人情報
                     1   -
                     2   あり
                     3   -

EMPLOYEES（社員）    ID  DEPT_CODE   個人情報
                     1   SALES       -
                     2   SALES       あり
                     3   HR          あり
                     4   HR          -
```

「個人情報」「インサイダー」が「あり」の行は、それぞれ `IS_PII`・`IS_INSIDER` 列が TRUE の行です。

ロールは4つで、見せてよい範囲は次のとおりです。

- **R_SALES**
  SALES 部署の行だけを見せます。個人情報とインサイダー情報は見せません。
- **R_HR**
  HR 部署の行だけを見せます。個人情報は見せますが、インサイダー情報は見せません。
- **R_COMPLIANCE**
  すべての行を見せます。
- **R_AUDITOR**
  ステップ5で使う監査担当です。全部署の行を見せますが、個人情報とインサイダー情報は見せません。

たとえば R_SALES なら、取引で見えるべきなのは ID 1 だけです（ID 2 は個人情報、ID 3 はインサイダー、ID 4・5 は HR）。

:::details セットアップ（DB・テーブル・ロールの作成）
```sql
USE ROLE ACCOUNTADMIN;
USE WAREHOUSE COMPUTE_WH;
CREATE OR REPLACE DATABASE RAP_DEMO;
CREATE OR REPLACE SCHEMA RAP_DEMO.DEMO;

CREATE OR REPLACE TABLE RAP_DEMO.DEMO.TRADES (
    ID INT, DEPARTMENT STRING, IS_PII BOOLEAN, IS_INSIDER BOOLEAN
);
INSERT INTO RAP_DEMO.DEMO.TRADES VALUES
    (1, 'SALES', FALSE, FALSE),
    (2, 'SALES', TRUE,  FALSE),
    (3, 'SALES', FALSE, TRUE),
    (4, 'HR',    TRUE,  FALSE),
    (5, 'HR',    FALSE, FALSE);

CREATE OR REPLACE TABLE RAP_DEMO.DEMO.CUSTOMERS (ID INT, IS_PII BOOLEAN);
INSERT INTO RAP_DEMO.DEMO.CUSTOMERS VALUES
    (1, FALSE),
    (2, TRUE),
    (3, FALSE);

CREATE OR REPLACE TABLE RAP_DEMO.DEMO.EMPLOYEES (ID INT, DEPT_CODE STRING, IS_PII BOOLEAN);
INSERT INTO RAP_DEMO.DEMO.EMPLOYEES VALUES
    (1, 'SALES', FALSE),
    (2, 'SALES', TRUE),
    (3, 'HR',    TRUE),
    (4, 'HR',    FALSE);

CREATE ROLE IF NOT EXISTS R_SALES;
CREATE ROLE IF NOT EXISTS R_HR;
CREATE ROLE IF NOT EXISTS R_COMPLIANCE;
CREATE ROLE IF NOT EXISTS R_AUDITOR;
GRANT ROLE R_SALES      TO USER myuser;
GRANT ROLE R_HR         TO USER myuser;
GRANT ROLE R_COMPLIANCE TO USER myuser;
GRANT ROLE R_AUDITOR    TO USER myuser;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE R_SALES;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE R_HR;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE R_COMPLIANCE;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE R_AUDITOR;
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE R_SALES;
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE R_HR;
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE R_COMPLIANCE;
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE R_AUDITOR;
GRANT USAGE ON SCHEMA RAP_DEMO.DEMO TO ROLE R_SALES;
GRANT USAGE ON SCHEMA RAP_DEMO.DEMO TO ROLE R_HR;
GRANT USAGE ON SCHEMA RAP_DEMO.DEMO TO ROLE R_COMPLIANCE;
GRANT USAGE ON SCHEMA RAP_DEMO.DEMO TO ROLE R_AUDITOR;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.DEMO TO ROLE R_SALES;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.DEMO TO ROLE R_HR;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.DEMO TO ROLE R_COMPLIANCE;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.DEMO TO ROLE R_AUDITOR;
```
:::

各ステップでは、ロールごとに見える行の ID を次のクエリで確かめます。`USE ROLE` を切り替えながら実行し、結果の `VISIBLE_IDS` に並ぶ ID を期待する結果と見比べます。

```sql
USE SECONDARY ROLES NONE;
USE ROLE R_SALES;  -- R_HR / R_COMPLIANCE / R_AUDITOR に切り替えて実行
SELECT CURRENT_ROLE() AS ROLE, 'TRADES' AS TBL,
       LISTAGG(ID, ',') WITHIN GROUP (ORDER BY ID) AS VISIBLE_IDS FROM RAP_DEMO.DEMO.TRADES
UNION ALL
SELECT CURRENT_ROLE(), 'CUSTOMERS',
       LISTAGG(ID, ',') WITHIN GROUP (ORDER BY ID) FROM RAP_DEMO.DEMO.CUSTOMERS
UNION ALL
SELECT CURRENT_ROLE(), 'EMPLOYEES',
       LISTAGG(ID, ',') WITHIN GROUP (ORDER BY ID) FROM RAP_DEMO.DEMO.EMPLOYEES;
```

### ステップ1: 従来の方式で、組み合わせごとのポリシーを付ける

**期待する結果**: R_SALES には取引 1・顧客 1,3・社員 1、R_HR には取引 4,5・顧客 1,2,3・社員 3,4 が見える。R_COMPLIANCE には全行が見える。

使う組み合わせごとのポリシーを3本作り、それぞれのテーブルに直接付けます。

:::details 3本のポリシーの定義
```sql
USE ROLE ACCOUNTADMIN;
CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT
  AS (DEPARTMENT STRING, IS_PII BOOLEAN, IS_INSIDER BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))
  AND (NOT IS_INSIDER OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPARTMENT = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPARTMENT = 'HR'));

CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY
  AS (IS_PII BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'));

CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT
  AS (DEPT_CODE STRING, IS_PII BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPT_CODE = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPT_CODE = 'HR'));
```
:::

```sql
ALTER TABLE RAP_DEMO.DEMO.TRADES    ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT ON (DEPARTMENT, IS_PII, IS_INSIDER);
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY         ON (IS_PII);
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT         ON (DEPT_CODE, IS_PII);
```

実行結果（`R_SALES` / `R_HR`）:
```
+-----------------------------------+
| ROLE    | TBL       | VISIBLE_IDS |
|---------+-----------+-------------|
| R_SALES | TRADES    | 1           |
| R_SALES | CUSTOMERS | 1,3         |
| R_SALES | EMPLOYEES | 1           |
+-----------------------------------+

+--------------------------------+
| ROLE | TBL       | VISIBLE_IDS |
|------+-----------+-------------|
| R_HR | TRADES    | 4,5         |
| R_HR | CUSTOMERS | 1,2,3       |
| R_HR | EMPLOYEES | 3,4         |
+--------------------------------+
```

**判定**: 期待どおりです。3本とも意図どおりに効いており、R_COMPLIANCE は全行（取引 1〜5・顧客 1〜3・社員 1〜4）が見えました。

この状態で、インサイダーの条件だけを別のポリシーとして足そうとすると、2本目は付けられません。ここで作る `RAP_LAW_INSIDER` は、ステップ3で部品として使います。

```sql
CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_INSIDER
  AS (IS_INSIDER BOOLEAN) RETURNS BOOLEAN ->
  NOT IS_INSIDER OR CURRENT_ROLE() = 'R_COMPLIANCE';

ALTER TABLE RAP_DEMO.DEMO.TRADES ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_INSIDER ON (IS_INSIDER);
```

実行結果:
```
003549 (23505): Object TRADES already has a ROW_ACCESS_POLICY. Only one ROW_ACCESS_POLICY is allowed at a time.
```

直接付けられるのは1本だけなので、ルールを足すには既存のポリシー本体に書き加えるしかありません。

### ステップ2: 個人情報のルール変更を、1本だけ直し忘れる

**期待する結果**: 直した取引と社員では、R_HR から個人情報の行（取引 4・社員 3）が消える。直し忘れた顧客では、R_HR に個人情報の ID 2 が見えたまま残る。

個人情報をコンプライアンスだけに見せる変更を、取引用と社員用の2本にだけ入れます。顧客用の `RAP_PII_ONLY` は直し忘れた想定です。

```sql
ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT SET BODY ->
      (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (NOT IS_INSIDER OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPARTMENT = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPARTMENT = 'HR'));

ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT SET BODY ->
      (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPT_CODE = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPT_CODE = 'HR'));
```

実行結果（`R_HR`）:
```
+--------------------------------+
| ROLE | TBL       | VISIBLE_IDS |
|------+-----------+-------------|
| R_HR | TRADES    | 5           |
| R_HR | CUSTOMERS | 1,2,3       |
| R_HR | EMPLOYEES | 4           |
+--------------------------------+
```

**判定**: 期待どおり、直し忘れが再現しました。顧客の ID 2 が、新しいルールでは見せてはいけないのに見えています。

### ステップ3: 部品をタグに設定し、テーブルごとに組み合わせる

**期待する結果**: R_COMPLIANCE を含め、ステップ1とまったく同じ行が見える。社員テーブルでは、列名が `DEPT_CODE` でも部署の部品が効く。

従来の3本を外し、部品とタグを作ります。インサイダーの部品 `RAP_LAW_INSIDER` は、ステップ1で作ったものをそのまま使います。

:::details 従来ポリシーの取り外しと、部品・タグの作成
```sql
ALTER TABLE RAP_DEMO.DEMO.TRADES    DROP ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT;
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS DROP ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY;
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES DROP ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT;

CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_PII
  AS (IS_PII BOOLEAN) RETURNS BOOLEAN ->
  NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE');

CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  AS (DEPARTMENT STRING) RETURNS BOOLEAN ->
  CURRENT_ROLE() = 'R_COMPLIANCE'
  OR (CURRENT_ROLE() = 'R_SALES' AND DEPARTMENT = 'SALES')
  OR (CURRENT_ROLE() = 'R_HR'    AND DEPARTMENT = 'HR');

CREATE OR REPLACE TAG RAP_DEMO.DEMO.TAG_LAW_PII;
CREATE OR REPLACE TAG RAP_DEMO.DEMO.TAG_LAW_INSIDER;
CREATE OR REPLACE TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT;
```
:::

タグに部品を設定し、テーブルに必要なタグを付けます。部署の部品には、前述のシグネチャエイリアスで `DEPARTMENT` と `DEPT_CODE` の両方を指定します。

```sql
-- 1つのタグに1つの部品
ALTER TAG RAP_DEMO.DEMO.TAG_LAW_PII      SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_PII;
ALTER TAG RAP_DEMO.DEMO.TAG_LAW_INSIDER  SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_INSIDER;
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  ON (DEPARTMENT STRING), (DEPT_CODE STRING);

-- テーブルには必要な部品のタグだけを付ける
ALTER TABLE RAP_DEMO.DEMO.TRADES SET TAG      -- 個人情報 + インサイダー + 部署
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_LAW_INSIDER = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS SET TAG   -- 個人情報だけ
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on';
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES SET TAG   -- 個人情報 + 部署
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
```

実行結果（`R_SALES` / `R_HR`）:
```
+-----------------------------------+
| ROLE    | TBL       | VISIBLE_IDS |
|---------+-----------+-------------|
| R_SALES | TRADES    | 1           |
| R_SALES | CUSTOMERS | 1,3         |
| R_SALES | EMPLOYEES | 1           |
+-----------------------------------+

+--------------------------------+
| ROLE | TBL       | VISIBLE_IDS |
|------+-----------+-------------|
| R_HR | TRADES    | 4,5         |
| R_HR | CUSTOMERS | 1,2,3       |
| R_HR | EMPLOYEES | 3,4         |
+--------------------------------+
```

**判定**: 期待どおりです。ステップ1と同じ ID が並び、R_COMPLIANCE も全行が見えました。社員テーブルでも R_SALES には SALES の行だけが見えており、`DEPT_CODE` に部署の部品が効いています。

### ステップ4: 個人情報のルール変更を、部品1本で入れる

**期待する結果**: 3つのテーブルすべてで、R_HR から個人情報の行（取引 4・顧客 2・社員 3）が消える。

ステップ2と同じ変更を、今度は `RAP_LAW_PII` の1本にだけ入れます。

```sql
ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_PII SET BODY ->
  NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE';
```

実行結果（`R_HR`）:
```
+--------------------------------+
| ROLE | TBL       | VISIBLE_IDS |
|------+-----------+-------------|
| R_HR | TRADES    | 5           |
| R_HR | CUSTOMERS | 1,3         |
| R_HR | EMPLOYEES | 4           |
+--------------------------------+
```

**判定**: 期待どおりです。ステップ2で残っていた顧客の ID 2 も消えました。直す場所が1か所なので、直し忘れが起きません。

### ステップ5: 監査担当だけ、部署の制限を外す

**期待する結果**: R_AUDITOR には SALES と HR の両方の行が見える。ただし個人情報とインサイダー情報の行は見えないので、取引 1,5・顧客 1,3・社員 1,4 になる。R_SALES の結果は変わらない。

部署の部品を PERMISSIVE に切り替え、「監査担当なら OK」の部品を PERMISSIVE で足します。部署の部品は既にタグに設定済みなので、切り替えには `FORCE` を付けます（付けなかった場合のエラーは次の章で示します）。

監査の部品の引数には、取引と社員の両方にある `ID` 列を指定しています。条件の中では使いません。監査のタグは、部署の部品が付いている取引と社員にだけ付けます。

```sql
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  ON (DEPARTMENT STRING), (DEPT_CODE STRING) PERMISSIVE FORCE;

CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_AUDIT
  AS (ID INT) RETURNS BOOLEAN ->
  CURRENT_ROLE() = 'R_AUDITOR';

CREATE OR REPLACE TAG RAP_DEMO.DEMO.TAG_COMPANY_AUDIT;
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_AUDIT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_AUDIT PERMISSIVE;

ALTER TABLE RAP_DEMO.DEMO.TRADES    SET TAG RAP_DEMO.DEMO.TAG_COMPANY_AUDIT = 'on';
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES SET TAG RAP_DEMO.DEMO.TAG_COMPANY_AUDIT = 'on';
```

実行結果（`R_AUDITOR` / `R_SALES`）:
```
+-------------------------------------+
| ROLE      | TBL       | VISIBLE_IDS |
|-----------+-----------+-------------|
| R_AUDITOR | TRADES    | 1,5         |
| R_AUDITOR | CUSTOMERS | 1,3         |
| R_AUDITOR | EMPLOYEES | 1,4         |
+-------------------------------------+

+-----------------------------------+
| ROLE    | TBL       | VISIBLE_IDS |
|---------+-----------+-------------|
| R_SALES | TRADES    | 1           |
| R_SALES | CUSTOMERS | 1,3         |
| R_SALES | EMPLOYEES | 1           |
+-----------------------------------+
```

**判定**: 期待どおりです。R_AUDITOR は SALES（取引 1・社員 1）と HR（取引 5・社員 4）の両方が見え、個人情報とインサイダーの行は見えていません。R_SALES はステップ3と同じ結果のままです。

## 部品に分けるときに気をつけること

実機で確認した、知らないと事故につながる点は次の3つです。

- **直接付けたポリシーが1本でもあると、タグ経由の部品はすべて無効になる**
  取引テーブルに TRUE を返すだけのポリシーを直接付けると、R_SALES に取引 1〜5 の全行が見えました。従来のポリシーを外し忘れたまま部品に移ると、部品は効きません。
- **ポリシーの引数と同じ名前の列が無いテーブルでは、部品はエラーなしで無視される**
  個人情報の列名を `PII_FLAG` にしたテーブルに `TAG_LAW_PII` を付けても、R_SALES に個人情報の行が見えました。エラーは出ず、`POLICY_REFERENCES` の `POLICY_STATUS` に `TAG_BASED_ROW_ACCESS_POLICY_COLUMNS_DO_NOT_MATCH` と出るだけです。
- **設定済みの部品を PERMISSIVE に切り替えるには `FORCE` が要る**
  ステップ5で `FORCE` を付けずに実行すると、`003549 (23505): Object TAG_COMPANY_DEPT already has a ROW_ACCESS_POLICY. Only one ROW_ACCESS_POLICY is allowed at a time.` になりました。

2点目は、見える行だけを見ていても気づけません。部品を付けたテーブルでは、`POLICY_STATUS` が `ACTIVE` になっているかを確かめておくと安心です。次の例の `CONTRACTS` は、2点目で使った `PII_FLAG` 列のテーブルです。

```sql
SELECT POLICY_NAME, TAG_NAME, POLICY_STATUS
FROM TABLE(RAP_DEMO.INFORMATION_SCHEMA.POLICY_REFERENCES(
  REF_ENTITY_NAME => 'RAP_DEMO.DEMO.CONTRACTS', REF_ENTITY_DOMAIN => 'TABLE'));
```

実行結果:
```
+-----------------------------------------------------------------------------+
| POLICY_NAME | TAG_NAME    | POLICY_STATUS                                   |
|-------------+-------------+-------------------------------------------------|
| RAP_LAW_PII | TAG_LAW_PII | TAG_BASED_ROW_ACCESS_POLICY_COLUMNS_DO_NOT_MATC |
|             |             | H                                               |
+-----------------------------------------------------------------------------+
```

1点目と2点目はエラーにならないため、設定が効いていなくても気づけません。部品を付けたり付け替えたりしたら、ロールごとに見えるべき行を先に書き出し、実際に見える行と一致するかを試験してから本番に反映するのが安全です。ハンズオンの「期待する結果」と「判定」が、そのまま試験の形になっています。

## 検証コード

この記事のハンズオンで使用した SQL を Jupyter Notebook（.ipynb）形式で公開しています。

Snowflake Notebooks にインポートして、そのまま自分の環境で実行できます。

[📓 検証ノートブックを開く（GitHub）](https://github.com/GTK0326/zenn-content/blob/main/notebooks/i431-multiple-tag-based-row-access-policies.ipynb)

## まとめ

これまでは1テーブルに1本しか付けられないため、ルールの組み合わせごとにポリシーを作り、同じ条件をコピーしていました。ルールの数だけ部品を作ってタグで組み合わせれば、見える範囲は変わらないまま、ルールの変更は部品1本で済みます。仕様の詳細は[タグベースの行アクセスポリシーのドキュメント](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)で確認できます。

## 参考リンク

- [Nov 23, 2026: Support for multiple tag-based row access policies (Preview)](https://docs.snowflake.com/en/release-notes/2026/other/2026-11-23-multiple-tag-based-row-access-policies)
- [Tag-based row access policies](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)
