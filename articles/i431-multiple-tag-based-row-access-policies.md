---
title: "1本にまとめていた行アクセスポリシーを出所ごとに分ける——Snowflakeの複数タグ行アクセスポリシー"
emoji: "🧩"
type: "tech"
topics: ["snowflake", "governance", "security", "rowaccesspolicy", "tag"]
published: false
---

## この記事で分かること

行アクセスポリシーを管理していて、法令と社内方針のルールが1本のポリシーに混ざっている人向けの記事です。これまでは1テーブルに1本しか付けられないため、必要なルールの組み合わせごとにポリシーを作っていました。今回の機能で、ルールの数だけ部品を作り、テーブルごとに必要な部品を組み合わせて付けられるようになりました。

公式リリースノート: [Snowflake Documentation](https://docs.snowflake.com/en/release-notes/2026/other/2026-11-23-multiple-tag-based-row-access-policies)

:::message
内容は記事作成時点のものです。
仕様は変更され得るため、最終的には最新の公式ドキュメントで確認ください。
:::


![](/images/i431-multiple-tag-based-row-access-policies/cover.png)

## ルールの組み合わせの数だけ、ポリシーを作っていた

行の見せ方を決めるルールは、1か所から来るわけではありません。個人情報やインサイダー情報を誰に見せてよいかは、法令で決まります。どの部署にどの行を見せるかは、会社の方針で決まります。

それでも、テーブルに直接付けられる行アクセスポリシーは1本だけです。2本目を付けようとすると `003549 (23505): Object TRADES already has a ROW_ACCESS_POLICY. Only one ROW_ACCESS_POLICY is allowed at a time.` になります。そのため、テーブルに必要なルールをすべて1本に書き込むしかありませんでした。

### 使う組み合わせごとに、ポリシーを作り分ける

1本に書き込むということは、テーブルが必要とするルールの組み合わせごとに、別のポリシーが要るということです。個人情報・インサイダー・部署の3つのルールなら、考えられる組み合わせは次の7通りです。

```
RAP_PII_ONLY            個人情報
RAP_INSIDER_ONLY        インサイダー
RAP_DEPT_ONLY           部署
RAP_PII_INSIDER         個人情報 + インサイダー
RAP_PII_DEPT            個人情報 + 部署
RAP_INSIDER_DEPT        インサイダー + 部署
RAP_PII_INSIDER_DEPT    個人情報 + インサイダー + 部署
```

実際に使うのは、このうちのいくつかです。それでも、どのテーブルにどの組み合わせが要るかを考え、使う組み合わせごとにポリシーを作り分ける必要がありました。

同じ組み合わせでも、列名が違えば引数が変わるため、別のポリシーになります。

![](/images/i431-multiple-tag-based-row-access-policies/before-after.png)

この記事の3テーブルで実際に必要になるのは、そのうちの3通りです。

```sql
-- 取引テーブル用（個人情報 + インサイダー + 部署）
CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT
  AS (DEPARTMENT STRING, IS_PII BOOLEAN, IS_INSIDER BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))     -- 法令: 個人情報
  AND (NOT IS_INSIDER OR CURRENT_ROLE() = 'R_COMPLIANCE')             -- 法令: インサイダー
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'                                -- 社内: 部署
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPARTMENT = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPARTMENT = 'HR'));

-- 顧客テーブル用（個人情報だけ）
CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY
  AS (IS_PII BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'));    -- 法令: 個人情報（コピー2つ目）

-- 社員テーブル用（個人情報 + 部署。部署列の名前が DEPT_CODE）
CREATE OR REPLACE ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT
  AS (DEPT_CODE STRING, IS_PII BOOLEAN) RETURNS BOOLEAN ->
      (NOT IS_PII OR CURRENT_ROLE() IN ('R_HR', 'R_COMPLIANCE'))     -- 法令: 個人情報（コピー3つ目）
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'                                -- 社内: 部署（コピー2つ目）
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPT_CODE = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPT_CODE = 'HR'));
```

同じ個人情報の条件が3本に、部署の条件が2本にコピーされています。新しい組み合わせが要るテーブルが出てくるたびに、ポリシーもコピーも増えていきます。

### 1本直し忘れると、そのテーブルだけ漏れる

法令が変わり、個人情報を見てよいのがコンプライアンスだけになったとします。直すべきなのは、使っている組み合わせのうち、個人情報を含むポリシーすべてです。この記事では3本です。

そのうち1本でも直し忘れると、そのポリシーを付けたテーブルだけ、古いルールのまま個人情報が見え続けます。エラーにもならず、他のテーブルを見ても気づけません。実際に再現した結果は、後半のハンズオンのステップ2で示します。

## ルールの出所ごとにタグを分ける

複数のタグ経由の行アクセスポリシーを、同じテーブルに適用できるようになりました（Preview）。[ドキュメント](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)でも、すべてのルールを1つのポリシーにまとめる代わりに、独立したタグがそれぞれ行フィルタを持つ使い方が紹介されています。

仕組みは、1つのタグに1つのポリシーを設定し、テーブルには必要なタグだけを付ける形です。何も指定しなければ、複数のポリシーは AND で結合されます。つまり、すべてのポリシーが TRUE を返した行だけが見えます。

この記事では、ルールを次の3つの部品に分けます。

- **RAP_LAW_PII**
  法令由来です。個人情報の行は、人事とコンプライアンスにだけ見せます。
- **RAP_LAW_INSIDER**
  法令由来です。インサイダー情報の行は、コンプライアンスにだけ見せます。
- **RAP_COMPANY_DEPT**
  社内方針由来です。各部署には自部署の行だけを見せます。

部品は、テーブルの列に合わせて選んで付けます。個人情報の列しか無い顧客テーブルには、`RAP_LAW_PII` だけを付ければ済みます。

### 列名が違うテーブルにはシグネチャエイリアスを使う

タグ経由のポリシーは、既定ではポリシーの引数名と同じ名前の列に対応付けられます。部署列が `DEPT_CODE` のように別名になっているテーブルでは、そのままでは対応付けられません。

`ALTER TAG` の `ON` 句で引数の組を複数並べると、列名の違うテーブルでも同じポリシーを使えます。組は前から順に試され、テーブルに合った組が使われます。

```sql
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  ON (DEPARTMENT STRING), (DEPT_CODE STRING);
```

### 例外的に広げたいときは PERMISSIVE を使う

AND の結合だけでは、「監査担当には全部署を見せる」のような例外を足せません。条件を足すほど、見える行は減る一方だからです。

ポリシーをタグに設定するときに `PERMISSIVE` を付けると、そのポリシーは OR で結合されます。PERMISSIVE 同士を OR でまとめた結果に、残りの RESTRICTIVE（既定）のポリシーが AND でかかります。部署のルールと監査の例外を PERMISSIVE にすれば、監査担当は全部署を見られる一方で、法令の制限は外れません。

## 組み合わせの数だけ作っていたポリシーが、ルールの数で済む

作るポリシーの数は、使う組み合わせの数から、ルールの数（この記事では3本）になります。差が一番はっきり出るのは、ルールが変わったときです。個人情報を見てよいのをコンプライアンスだけにする変更で比べます。

Before では、使っている組み合わせのうち、個人情報を含むポリシーをすべて書き換えます。この記事の3本の場合は次のとおりで、変更と関係ない部署やインサイダーの条件まで書き直すことになります。

```sql
ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT SET BODY ->
      (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (NOT IS_INSIDER OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPARTMENT = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPARTMENT = 'HR'));

ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY SET BODY ->
      (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE');

ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT SET BODY ->
      (NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE')
  AND (CURRENT_ROLE() = 'R_COMPLIANCE'
       OR (CURRENT_ROLE() = 'R_SALES' AND DEPT_CODE = 'SALES')
       OR (CURRENT_ROLE() = 'R_HR'    AND DEPT_CODE = 'HR'));
```

After では、個人情報の部品1本だけを書き換えます。どのテーブルにどの部品が付いているかは、タグで決まっています。

```sql
ALTER ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_PII SET BODY ->
  NOT IS_PII OR CURRENT_ROLE() = 'R_COMPLIANCE';
```

```sql
-- どのテーブルにどの部品を付けるか（After）
ALTER TABLE RAP_DEMO.DEMO.TRADES SET TAG               -- 個人情報 + インサイダー + 部署
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_LAW_INSIDER = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS SET TAG            -- 個人情報だけ
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on';
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES SET TAG            -- 個人情報 + 部署
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
```

新しい組み合わせのテーブルが増えても、作る部品は増えません。必要な部品のタグを付けるだけで、法令の変更で直すのも部品1本です。

## 実際に動かしてみよう

Enterprise Edition 以上のアカウントで、ACCOUNTADMIN ロールを使って実行します。従来の方式で事故を再現してから、部品の方式に移します。テーブルは次の3つで、列の構成をわざと変えています。

- **TRADES**
  取引です。部署・個人情報フラグ・インサイダーフラグを持ちます。
- **CUSTOMERS**
  顧客です。個人情報フラグだけを持ちます。
- **EMPLOYEES**
  社員です。部署列の名前が `DEPT_CODE` になっています。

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

ロールごとに見える行の ID は、次のクエリで確かめます。`USE ROLE` を切り替えながら実行します。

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

### ステップ1: 従来の方式で、組み合わせごとのポリシーを1本ずつ付ける

課題の章の3通り（`RAP_PII_INSIDER_DEPT` / `RAP_PII_ONLY` / `RAP_PII_DEPT`）を作り、それぞれのテーブルに直接付けます。

```sql
ALTER TABLE RAP_DEMO.DEMO.TRADES    ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_INSIDER_DEPT    ON (DEPARTMENT, IS_PII, IS_INSIDER);
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_ONLY ON (IS_PII);
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES ADD ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_PII_DEPT ON (DEPT_CODE, IS_PII);
```

実行結果（`R_SALES` / `R_HR` / `R_COMPLIANCE`）:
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

+----------------------------------------+
| ROLE         | TBL       | VISIBLE_IDS |
|--------------+-----------+-------------|
| R_COMPLIANCE | TRADES    | 1,2,3,4,5   |
| R_COMPLIANCE | CUSTOMERS | 1,2,3       |
| R_COMPLIANCE | EMPLOYEES | 1,2,3,4     |
+----------------------------------------+
```

この時点では、3本とも意図どおりに効いています。インサイダーの条件だけを別のポリシーに切り出して足そうとしても、2本目は付けられません。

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

### ステップ2: 法令の変更を、1本だけ直し忘れる

個人情報をコンプライアンスだけに見せる変更を入れます。直したのは取引用と社員用の2本で、顧客用の `RAP_PII_ONLY` は直し忘れた想定です。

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

`TRADES` と `EMPLOYEES` からは個人情報の行が消えました。ところが `CUSTOMERS` では、個人情報の ID 2 が人事ロールに見えたままです。

### ステップ3: 部品をタグに設定し、テーブルごとに組み合わせる

ここから部品の方式に移ります。従来の3本を外し、個人情報と部署の部品を作ります。インサイダーの部品は、ステップ1で作った `RAP_LAW_INSIDER` をそのまま使います。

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

```sql
ALTER TAG RAP_DEMO.DEMO.TAG_LAW_PII      SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_PII;
ALTER TAG RAP_DEMO.DEMO.TAG_LAW_INSIDER  SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_LAW_INSIDER;
ALTER TAG RAP_DEMO.DEMO.TAG_COMPANY_DEPT SET ROW ACCESS POLICY RAP_DEMO.DEMO.RAP_COMPANY_DEPT
  ON (DEPARTMENT STRING), (DEPT_CODE STRING);

-- 取引: 3部品 / 顧客: 個人情報だけ / 社員: 個人情報と部署
ALTER TABLE RAP_DEMO.DEMO.TRADES SET TAG
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_LAW_INSIDER = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
ALTER TABLE RAP_DEMO.DEMO.CUSTOMERS SET TAG
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on';
ALTER TABLE RAP_DEMO.DEMO.EMPLOYEES SET TAG
  RAP_DEMO.DEMO.TAG_LAW_PII = 'on',
  RAP_DEMO.DEMO.TAG_COMPANY_DEPT = 'on';
```

実行結果（`R_SALES` / `R_HR` / `R_COMPLIANCE`）:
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

+----------------------------------------+
| ROLE         | TBL       | VISIBLE_IDS |
|--------------+-----------+-------------|
| R_COMPLIANCE | TRADES    | 1,2,3,4,5   |
| R_COMPLIANCE | CUSTOMERS | 1,2,3       |
| R_COMPLIANCE | EMPLOYEES | 1,2,3,4     |
+----------------------------------------+
```

3つのロールとも、ステップ1の結果と完全に一致しました。ポリシーを部品に分けても、見える行は変わりません。`EMPLOYEES` の `DEPT_CODE` も、エイリアスで部署の部品に対応付けられています。

### ステップ4: 法令の変更を、部品1本だけで入れる

ステップ2と同じ変更を入れます。今度は `RAP_LAW_PII` の1本だけを書き換えます。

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

ステップ2で漏れていた `CUSTOMERS` の ID 2 も含めて、3つのテーブルから個人情報の行が同時に消えました。直す場所が1か所なので、直し忘れが起きません。

### ステップ5: 監査担当の例外を PERMISSIVE で足す

監査担当の `R_AUDITOR` には、部署の制限を外して全部署を見せます。ただし、法令の制限は残します。部署の部品と監査の例外を PERMISSIVE にします。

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

`R_AUDITOR` には SALES と HR の両方の行が見えています。それでも、個人情報とインサイダー情報の行は見えません。法令の部品が RESTRICTIVE のまま AND でかかっているためです。

`R_SALES` の結果は変わりませんでした。

## 部品に分けるときに気をつけること

部品に分けると、1本のポリシーでは起きなかった食い違いが出ます。実機で確認したのは次の3点です。

- **直接付けたポリシーが1本でもあると、タグ経由の部品はすべて無効になる**
  `TRADES` に `TRUE` を返すだけのポリシーを直接付けると、`R_SALES` に 1〜5 の全行が見えました。`POLICY_REFERENCES` にも、直接付けたポリシーしか出てきません。古い1本のポリシーを外し忘れたまま部品に移ると、部品は効きません。
- **引数名が列と合わないテーブルでは、部品はエラーにならずに無視される**
  個人情報の列を `PII_FLAG` という名前にしたテーブルに `TAG_LAW_PII` を付けても、`R_SALES` に個人情報の行が見えました。タグを付けるときもエラーは出ず、`POLICY_STATUS` に `TAG_BASED_ROW_ACCESS_POLICY_COLUMNS_DO_NOT_MATCH` と出るだけです。
- **設定済みの部品を PERMISSIVE に切り替えるには `FORCE` が必要になる**
  ステップ5で `FORCE` を付けずに実行すると、`003549 (23505): Object TAG_COMPANY_DEPT already has a ROW_ACCESS_POLICY. Only one ROW_ACCESS_POLICY is allowed at a time.` になりました。

引数名が合わなかったときの `POLICY_REFERENCES` は、次のように見えます。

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

2点目は、クエリの結果だけを見ていると気づけません。部品を付けたテーブルでは、`POLICY_STATUS` が `ACTIVE` になっているかを確かめておくと安心です。

## 検証コード

この記事のハンズオンで使用した SQL を Jupyter Notebook（.ipynb）形式で公開しています。

Snowflake Notebooks にインポートして、そのまま自分の環境で実行できます。

[📓 検証ノートブックを開く（GitHub）](https://github.com/GTK0326/zenn-content/blob/main/notebooks/i431-multiple-tag-based-row-access-policies.ipynb)

## まとめ

これまでは1テーブルに1本しか付けられないため、ルールの組み合わせごとにポリシーを作り、同じ条件をコピーしていました。ルールの数だけ部品を作ってタグで組み合わせれば、結果は変わらないまま、変更は部品1本で済みます。仕様の詳細は[タグベースの行アクセスポリシーのドキュメント](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)で確認できます。

## 参考リンク

- [Nov 23, 2026: Support for multiple tag-based row access policies (Preview)](https://docs.snowflake.com/en/release-notes/2026/other/2026-11-23-multiple-tag-based-row-access-policies)
- [Tag-based row access policies](https://docs.snowflake.com/en/user-guide/tag-based-row-access-policies)
