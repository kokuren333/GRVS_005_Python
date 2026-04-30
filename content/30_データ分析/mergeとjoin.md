---
title: "mergeとjoin"
aliases:
  - "pandas merge"
  - "pandas join"
  - "キー結合"
tags:
  - "vault/pythonの基礎から応用まで"
  - "種類/リサーチノート"
  - "分野/Python"
created: "2026-04-30"
updated: "2026-04-30"
---

# mergeとjoin

## このノートの問い

Pythonのpandasで複数の表を結合するとき、`merge`と`join`をどう使い分け、`left` / `right` / `inner` / `outer`をどう選び、重複キーで行数が増える問題をどう検査すればよいかを整理する。特に、結合前後の行数チェック、キーの重複確認、`validate`と`indicator`の使いどころを、初学者が実務で事故を避けられる形にまとめる。

## 先に要点

- pandasの`merge()`は、列またはインデックスをキーにして、SQL風の結合を行うための中心的な関数である[1]。
- `DataFrame.join()`は、基本的には相手側のインデックスを使って列を横に結合するメソッドで、列同士の結合を素直に書きたい場合は`merge()`のほうが読みやすい[2]。
- `inner`は両方にあるキーだけ、`left`は左表のキーを基準、`right`は右表のキーを基準、`outer`は両方のキーの和集合を基準にする[1][3]。
- 重複キーが両側にあると、同じキーの組み合わせが総当たりになり、結合後の行数が大きく増える。これはバグではなく、多対多結合の自然な結果である[3]。
- 想定が「1対1」「多対1」「1対多」なら、`validate="1:1"`、`validate="m:1"`、`validate="1:m"`を付けて、結合前にキーの一意性を検査する[1][3]。
- 結合後は、`len()`、キー別件数、`indicator=True`で作られる`_merge`列を確認し、「欠落」「片側だけのキー」「意図しない行数増加」を見る[1][3]。
- 欠損値キーの扱いには注意する。pandasの`merge()`では、両側のキーがnullの行同士がマッチし、一般的なSQLの挙動と異なる場合がある[1]。

## 背景

表データを扱うと、顧客マスタと売上、商品マスタと在庫、CSVで読み込んだ一覧と別の集計表のように、別々の表を共通キーでつなぐ場面が多い。pandasは、こうした表形式データを`DataFrame`として扱うためのライブラリで、初期の論文でも、金融・統計などの実務データ処理を支えるデータ構造として位置づけられていた[5]。

結合は便利だが、失敗すると静かに分析結果を壊す。典型例は、キー列に重複があるのに「1行に1件だけ対応するはず」と思い込んで結合し、行数が増えて集計値が二重計上されるケースである。したがって、`merge()`や`join()`の構文だけでなく、「結合関係の想定」と「結合後の検算」までを一つの作業として覚える必要がある。

## 基本概念

### キー

キーとは、2つの表の行を対応づける列またはインデックスである。たとえば、売上表の`商品ID`と商品マスタの`商品ID`を使って結合する場合、`商品ID`がキーになる。pandasの`merge()`では、同じ列名なら`on="商品ID"`、左右で列名が違うなら`left_on="商品ID"`、`right_on="id"`のように指定する[1]。

```python
result = sales.merge(products, on="商品ID", how="left")
```

複数列をキーにする場合はリストで指定する。

```python
result = sales.merge(
    stock,
    on=["店舗ID", "商品ID"],
    how="left",
)
```

### `merge()`と`join()`の違い

`merge()`は、列同士、インデックス同士、列とインデックスの結合を明示的に指定できる。表データ分析では、列名をキーにすることが多いため、まず`merge()`を基準に覚えるとよい[1]。

`join()`は、呼び出し元の`DataFrame`に、別の`DataFrame`の列を結合するメソッドである。既定ではインデックス同士で結合し、`on`を指定した場合も、呼び出し元の列と相手側のインデックスを結びつける[2]。そのため、`join()`は「インデックスをキーにした横結合」に向いている。

```python
# 列同士の結合は merge が分かりやすい
df = orders.merge(customers, on="customer_id", how="left")

# 相手側を index にして join
df = orders.join(customers.set_index("customer_id"), on="customer_id")
```

### left / right / inner / outer

`how`は、どのキーを結果に残すかを決める。

| `how` | 残るキー | 典型的な用途 |
|---|---|---|
| `inner` | 左右の共通キーだけ | 両方に存在するデータだけを分析する |
| `left` | 左表のキーを残す | 元データの行を保ち、マスタ情報を付け足す |
| `right` | 右表のキーを残す | 右表を基準に左表の情報を付け足す |
| `outer` | 左右どちらかにあるキーをすべて残す | 不一致や欠落を洗い出す |

SQLの結合でも、`INNER JOIN`は条件に合う行、`LEFT OUTER JOIN`は左表の行を少なくとも1回残し、対応がなければ右表側にnullを入れる、`FULL OUTER JOIN`は左右両方の未対応行を残す、と説明される[4]。pandasの`left` / `right` / `outer` / `inner`も、このSQL風の考え方に沿っている[1][3]。

## 主要論点

### 1. まず「期待する結合関係」を決める

結合前に、キーの関係を言葉にする。

| 関係 | 意味 | 例 | `validate` |
|---|---|---|---|
| 1対1 | 左右ともキーが一意 | 社員IDと社員詳細 | `"1:1"` |
| 多対1 | 左は重複可、右は一意 | 売上明細に商品マスタを付ける | `"m:1"` |
| 1対多 | 左は一意、右は重複可 | 顧客マスタに注文履歴を付ける | `"1:m"` |
| 多対多 | 左右とも重複可 | タグ、カテゴリ、イベントログの組み合わせ | `"m:m"` |

pandasの`validate`は、指定した結合関係にキーが合っているかを検査する引数である。`"m:m"`は許可するだけで検査にはならないため、事故防止には`"1:1"`、`"m:1"`、`"1:m"`を積極的に使う[1][3]。

```python
result = sales.merge(
    products,
    on="商品ID",
    how="left",
    validate="m:1",
)
```

この例では、売上明細側には同じ`商品ID`が何度も出てよいが、商品マスタ側では`商品ID`が一意である、という想定をコードに書いている。

### 2. 重複キーは行数を増やす

同じキーが左に2行、右に3行ある場合、そのキーについて結合結果は $2 \times 3 = 6$ 行になる。pandasの公式ユーザーガイドも、重複キーでの結合は結果の次元を大きく増やし、メモリ不足を起こすことがあると警告している[3]。

```python
left = pd.DataFrame({
    "key": ["A", "A"],
    "left_value": [1, 2],
})

right = pd.DataFrame({
    "key": ["A", "A", "A"],
    "right_value": [10, 20, 30],
})

result = left.merge(right, on="key", how="inner")
print(len(result))  # 6
```

これは「重複行が混入した」のではなく、キー`A`で対応しうる組み合わせが6通りあるという意味である。問題は、分析者がその多対多を意図していたかどうかである。

### 3. 結合前に重複を確認する

キーが一意であるべき表では、結合前に`duplicated()`で確認する。`DataFrame.duplicated()`は、指定列を基準に重複行を示す真偽値のSeriesを返す[6]。

```python
key = "商品ID"

dups = products[products.duplicated(subset=[key], keep=False)]
if not dups.empty:
    raise ValueError("商品マスタの商品IDが重複しています")
```

件数で見たい場合は、`value_counts()`を使う。

```python
products["商品ID"].value_counts().loc[lambda s: s > 1]
```

複数列キーでは、`subset=["店舗ID", "商品ID"]`のように指定する。

### 4. 結合後に行数を検算する

結合後は、少なくとも次を確認する。

```python
before = len(sales)

result = sales.merge(
    products,
    on="商品ID",
    how="left",
    validate="m:1",
    indicator=True,
)

after = len(result)
print(before, after)
print(result["_merge"].value_counts())
```

`left`結合で、右側が本当にキー一意なら、行数は原則として左表と同じになる。`validate="m:1"`が通っているなら、右側の重複による行数増加は防げる。`indicator=True`を指定すると、`left_only`、`right_only`、`both`を持つ`_merge`列が追加され、各行がどちら由来か確認できる[1][3]。

`left`結合で`left_only`が出る場合、左表にあるキーが右表のマスタに存在しない。これは、マスタの欠落、キーの表記揺れ、型違い、前後空白、ゼロ埋めの違いなどを疑うサインになる。

### 5. nullキーはSQLと違う場合がある

pandasの`merge()`では、左右のキー列にnull値がある場合、null同士がマッチする。公式APIリファレンスは、この挙動が通常のSQL結合と異なり、予期しない結果につながる可能性があると警告している[1]。

したがって、キー列に欠損があるかを結合前に確認する。

```python
sales["商品ID"].isna().sum()
products["商品ID"].isna().sum()
```

欠損キーを結合対象から外す、別カテゴリとして明示する、エラーにする、などの方針を先に決める。

### 6. 列名衝突と`suffixes`

左右の表にキー以外で同じ列名があると、pandasは既定で`_x`、`_y`の接尾辞を付ける[1]。これは便利だが、`price_x`と`price_y`の意味が曖昧になりやすい。結合前に列名を変えるか、`suffixes=("_sales", "_master")`のように意味のある接尾辞を付ける。

```python
result = sales.merge(
    products,
    on="商品ID",
    how="left",
    suffixes=("_sales", "_product"),
)
```

## 信頼できるソースの読み方

このテーマでは、pandas公式ドキュメントを一次情報として読むのが最も強い。`pandas.merge`のAPIリファレンスは、引数、`how`、`indicator`、`validate`、nullキーの警告を確認する資料である[1]。`DataFrame.join`のAPIリファレンスは、`join()`がインデックス中心の結合であること、`on`を指定した場合も相手側のインデックスを使うことを確認する資料である[2]。

重複キーや行数増加の挙動は、APIリファレンスだけでなく、pandasユーザーガイドの「Merge key uniqueness」と「Merge result indicator」を読むと理解しやすい[3]。SQLとの対応を押さえるには、PostgreSQL公式ドキュメントのJOIN説明が、`INNER`、`LEFT`、`RIGHT`、`FULL`の意味を確認する公的な実装資料として使える[4]。

日本語記事は学習補助として有用だが、pandasはバージョン差があるため、最終確認は使用中バージョンの公式ドキュメントで行う。

## 日本語ソースで確認した点

日本語では、pandas公式ドキュメントの日本語訳を掲げるサイトで、`merge()`がSQL風の結合、`DataFrame.join()`が複数の`DataFrame`の列を結合する操作として説明されていることを確認した[7]。ただし、これはpandas公式サイトそのものではないため、根拠としては英語の公式ドキュメントを優先する。

また、note.nkmk.meの記事では、`merge()` / `join()`、`on` / `left_on` / `right_on`、`how`による内部結合・左結合・右結合・外部結合の使い分けが、初学者向けの日本語例で整理されていることを確認した[8]。このノートでは、構文説明の補助として参照し、仕様の根拠はpandas公式資料に置いた。

## 限界と未解決問題

- このノートは、pandasの等価結合を中心にしている。時系列の近傍結合で使う`merge_asof()`、順序付き結合の`merge_ordered()`、縦方向の連結で使う`concat()`は詳しく扱っていない。
- 多対多結合が常に悪いわけではない。タグ、イベント、明細同士の組み合わせでは正当な場合がある。ただし、正当な多対多なら、結合後の行数がどの程度増えるかを事前に見積もる必要がある。
- pandas 3.0系では`how`に`left_anti`や`right_anti`も含まれるが、このノートでは初学者がまず必要とする`left` / `right` / `inner` / `outer`を中心にした[1]。
- 大規模データでは、結合前に必要列だけに絞る、キー列の型をそろえる、カテゴリ型やデータベース側のJOINを使うなど、性能面の検討が必要になる。

## 次に学ぶべき概念

- pandasの`DataFrame`
- pandasの`Series`
- 欠損値、`NaN`、`pd.NA`
- `groupby()`と集計
- `value_counts()`による件数確認
- `duplicated()`と`drop_duplicates()`
- SQLの`JOIN`
- 主キーと外部キー
- データクレンジング
- `concat()`、`merge_asof()`、`merge_ordered()`
- 結合前後のテスト、データ品質チェック

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[pandasの全体像]]

今後の作成候補:

- データ分析サブMOC
- mergeとjoinの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/mergeとjoin.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "pandas.merge." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.merge.html

[2] pandas development team. "pandas.DataFrame.join." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.join.html

[3] pandas development team. "Merge, join, concatenate and compare." pandas 3.0.2 User Guide. https://pandas.pydata.org/docs/user_guide/merging.html

[4] PostgreSQL Global Development Group. "Table Expressions: Joined Tables." PostgreSQL documentation. https://www.postgresql.org/docs/current/queries-table-expressions.html

[5] Wes McKinney. "Data Structures for Statistical Computing in Python." Proceedings of the 9th Python in Science Conference, 2010. DOI: https://doi.org/10.25080/Majora-92bf1922-00a

[6] pandas development team. "pandas.DataFrame.duplicated." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html

[7] pandas.dokyumento.jp. "マージ、結合、連結、比較." pandas 2.3.0 documentation Japanese translation. https://pandas.dokyumento.jp/docs/user_guide/merging.html

[8] nkmk. "pandas.DataFrameを結合するmerge, join（列・インデックス基準）." note.nkmk.me, modified 2023-07-23. https://note.nkmk.me/python-pandas-merge-join/

## 更新ログ

- 2026-04-30: 初版作成。pandas公式ドキュメント、PostgreSQL公式ドキュメント、pandas論文、日本語補助資料を確認し、キー結合、結合種別、重複キー、結合後の行数チェックを整理した。
