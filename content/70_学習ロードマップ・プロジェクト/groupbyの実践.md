---
title: "groupbyの実践"
description: "pandasのgroupbyでカテゴリ別集計、複数集計、transform、集計後の整形を実務目線で整理する。"
aliases:
  - "pandas groupby"
  - "groupby集計"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - pandas
research_question: "groupbyでカテゴリ別集計、複数集計、transform、集計後の整形をどう使い分ければよいか。"
source_policy: "pandas公式ドキュメントを一次資料として優先し、Python公式ドキュメントで標準ライブラリのgroupbyとの差を確認し、日本語ではPyQとpandas日本語翻訳系ドキュメントで用語と初学者向け説明を補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# groupbyの実践

## このノートの問い

pandasの`groupby`を使うと、売上データを商品カテゴリ別に合計する、部署別に平均値を出す、ユーザー別に件数を数える、といった「カテゴリごとの集計」が書ける。このノートでは、`groupby`を単なる暗記対象ではなく、分割、適用、結合という処理モデルとして理解し、カテゴリ別集計、複数集計、`transform`、集計後の整形を実務で迷わない形に整理する。

## 先に要点

- pandasの`groupby`は、データをグループに分け、各グループへ関数を適用し、結果を結合する「split-apply-combine」型の操作である[1][2]。
- カテゴリ別に1つの統計量を出すだけなら、`df.groupby("カテゴリ")["値"].sum()`や`mean()`のような専用メソッドで十分なことが多い[1][3]。
- 複数列や複数統計量を一度に出すなら`agg()`を使う。出力列名を後工程で扱いやすくするなら、`agg(売上合計=("売上", "sum"), 件数=("売上", "size"))`のような名前付き集計が読みやすい[4][5]。
- `agg()`はグループごとに行数を縮約する。一方、`transform()`は元データと同じインデックスを持つ結果を返すので、カテゴリ平均との差、カテゴリ内比率、グループ内順位のように元の行へ結果を戻したいときに使う[6]。
- 集計後の整形では、`as_index=False`、`reset_index()`、`unstack()`、列名のフラット化を使い分ける。特にレポートやCSV出力では、MultiIndexのままにせず、列名を明示的に整えると後工程が安定する[2][7][8]。
- Python標準ライブラリの`itertools.groupby()`は、連続して現れる同じキーをまとめるイテレータ操作であり、pandasの表データ集計用`groupby`とは前提が違う。混同しないことが重要である[9]。

## 背景

表データを扱うとき、「全体の平均」よりも「カテゴリごとの平均」のほうが知りたい場面は多い。たとえば、商品カテゴリ別の売上合計、月別の注文数、店舗別の平均客単価、ユーザー別の最終利用日などである。これらはSQLなら`GROUP BY`、Excelならピボットテーブルに近い発想で扱われる。

pandasの`groupby()`は、この種の処理をDataFrame上で行うための中核的な機能である。公式APIでは、`DataFrame.groupby()`は列名、関数、辞書、`Series`、`pd.Grouper`などを使ってグループを決め、グループ化情報を持つ`DataFrameGroupBy`を返すと説明されている[2]。つまり、`groupby()`を呼んだだけでは集計表ができるのではなく、その後に`sum()`、`mean()`、`agg()`、`transform()`などをつなげて初めて目的の結果になる。

## 基本概念

### split-apply-combine

pandasのgroupbyは、次の3段階で考えると理解しやすい[1]。

1. split: `カテゴリ`列や`年月`列などで行をグループに分ける。
2. apply: 各グループに`sum`、`mean`、`count`、独自関数などを適用する。
3. combine: グループごとの結果を1つの`Series`または`DataFrame`にまとめる。

例として、売上データをカテゴリ別に合計する。

```python
import pandas as pd

df = pd.DataFrame({
    "カテゴリ": ["本", "本", "文具", "文具", "食品"],
    "商品": ["小説", "参考書", "ノート", "ペン", "菓子"],
    "売上": [1200, 2500, 300, 150, 500],
    "数量": [1, 1, 3, 2, 5],
})

category_sales = df.groupby("カテゴリ")["売上"].sum()
```

この結果は、`カテゴリ`をインデックス、`売上`の合計を値に持つ`Series`になる。`groupby("カテゴリ")`で分け、`["売上"].sum()`で各グループに合計を適用し、結果が結合されたと考える。

### `size()`と`count()`の違い

件数を数えるときは、`size()`と`count()`の違いに注意する。`size()`はグループ内の行数を数えるのに対し、`count()`は対象列の欠損でない値を数える。pandasのSQL比較ドキュメントでも、SQLの`COUNT(*)`に近い処理として`groupby(...).size()`が使われている[10]。

```python
orders = pd.DataFrame({
    "カテゴリ": ["本", "本", "文具"],
    "売上": [1200, None, 300],
})

orders.groupby("カテゴリ").size()          # 行数
orders.groupby("カテゴリ")["売上"].count() # 売上が欠損でない行数
```

## 主要論点

### カテゴリ別集計の基本形

最初に覚える形は、次の4つでよい。

```python
df.groupby("カテゴリ")["売上"].sum()
df.groupby("カテゴリ")["売上"].mean()
df.groupby("カテゴリ")["売上"].max()
df.groupby("カテゴリ").size()
```

複数キーで集計したいときは、列名をリストで渡す。

```python
df.groupby(["カテゴリ", "商品"])["売上"].sum()
```

この結果は、`カテゴリ`と`商品`を階層インデックスに持つ。集計結果を普通の列として扱いたいなら、最初から`as_index=False`を指定するか、後で`reset_index()`する[2][7]。

```python
df.groupby("カテゴリ", as_index=False)["売上"].sum()

df.groupby(["カテゴリ", "商品"])["売上"].sum().reset_index()
```

### 複数集計は`agg()`でまとめる

`agg()`は、1つ以上の集計操作をまとめて指定するためのメソッドである。pandas公式APIでは、`DataFrameGroupBy.agg()`は関数、文字列、関数リスト、列名から関数への辞書、または名前付き集計を受け取れると説明されている[4]。

列ごとに違う集計をしたい場合は、次のように書ける。

```python
summary = df.groupby("カテゴリ").agg({
    "売上": ["sum", "mean", "max"],
    "数量": "sum",
})
```

ただし、この書き方は列がMultiIndexになりやすい。分析の途中なら便利だが、CSVに出す、別の処理に渡す、グラフ化する、といった後工程では扱いにくいことがある。

その場合は、名前付き集計を使う。

```python
summary = (
    df.groupby("カテゴリ")
      .agg(
          売上合計=("売上", "sum"),
          売上平均=("売上", "mean"),
          最大売上=("売上", "max"),
          数量合計=("数量", "sum"),
          明細数=("売上", "size"),
      )
      .reset_index()
)
```

名前付き集計では、キーワードが出力列名になり、値のタプルが「どの列に、どの集計関数を適用するか」を表す。公式ドキュメントでは`pandas.NamedAgg`も用意されているが、通常は`新列名=("元列", "関数名")`の形で十分読みやすい[4][5]。

### `agg()`と`transform()`の使い分け

`agg()`はグループを1行または少数行に縮約する。たとえば、カテゴリ別の売上合計は、元データが1000行あってもカテゴリ数ぶんの行になる。

```python
df.groupby("カテゴリ")["売上"].sum()
```

一方、`transform()`は元の行数を保った結果を返す。公式APIでは、`SeriesGroupBy.transform()`は各グループに関数を適用し、元オブジェクトと同じインデックスを持つ`Series`を返すと説明されている[6]。そのため、集計値を元の各行へ貼り戻したいときに向く。

カテゴリ内の売上比率を作る例。

```python
df["カテゴリ売上合計"] = df.groupby("カテゴリ")["売上"].transform("sum")
df["カテゴリ内売上比率"] = df["売上"] / df["カテゴリ売上合計"]
```

カテゴリ平均との差を作る例。

```python
df["カテゴリ平均"] = df.groupby("カテゴリ")["売上"].transform("mean")
df["平均との差"] = df["売上"] - df["カテゴリ平均"]
```

`transform()`は、グループ内の標準化にも使える。

```python
df["カテゴリ内z"] = (
    df.groupby("カテゴリ")["売上"]
      .transform(lambda s: (s - s.mean()) / s.std())
)
```

ただし、標準偏差が0のグループでは割り算の結果が欠損や無限大になりうる。実務では、グループサイズや分散が十分あるかを確認してから使う。

### 集計後の整形

groupbyの結果は、分析中には便利でも、後工程では形を整えたほうがよいことが多い。

よく使う整形は次のとおり。

```python
# グループキーを列として残す
df.groupby("カテゴリ", as_index=False)["売上"].sum()

# 集計後にインデックスを列へ戻す
df.groupby("カテゴリ")["売上"].sum().reset_index()

# 複数キー集計を横持ちにする
table = (
    df.groupby(["カテゴリ", "商品"])["売上"]
      .sum()
      .unstack(fill_value=0)
)
```

`reset_index()`はインデックスを通常列に戻し、デフォルトの整数インデックスを使うためのメソッドである[7]。`unstack()`は階層インデックスの一部を列方向に移して、横持ちの表にする[8]。

`agg(["sum", "mean"])`のように複数集計をしたあと、列がMultiIndexになった場合は、明示的にフラット化すると扱いやすい。

```python
summary = df.groupby("カテゴリ").agg({
    "売上": ["sum", "mean"],
    "数量": ["sum", "mean"],
})

summary.columns = [
    f"{col}_{func}" for col, func in summary.columns
]
summary = summary.reset_index()
```

ただし、最初から名前付き集計で必要な列名を決められるなら、そのほうが事故が少ない。

### `dropna`、`sort`、カテゴリ型の注意

`DataFrame.groupby()`には、結果の形やグループの扱いに関わる引数がある。`dropna=True`ではグループキーの欠損が除外され、`dropna=False`では欠損もグループキーとして扱われる[2]。集計漏れを避けたいデータ確認では、欠損カテゴリを意図的に出すために`dropna=False`を検討する。

```python
df.groupby("カテゴリ", dropna=False)["売上"].sum()
```

`sort=False`を指定すると、グループキーのソートを避け、元データに現れた順序に近い形で結果を出せる。公式APIでは、`sort=False`は性能面でも有利な場合があり、グループ内の行順自体は保持されると説明されている[2]。

```python
df.groupby("カテゴリ", sort=False)["売上"].sum()
```

カテゴリ型を使う場合、pandas 3.0以降の`observed`既定値は`True`で、観測されたカテゴリだけを表示する[2]。未出現カテゴリも含む集計表を期待している場合は、pandasのバージョンと`observed`指定を確認する。

### `apply()`にすぐ逃げない

`groupby().apply()`は柔軟だが、何でも書けるぶん、結果の形や性能が読みにくくなりやすい。単純な集計なら`sum()`、`mean()`、`size()`、複数集計なら`agg()`、元行へ戻すなら`transform()`を先に検討する。pandasのGroupBy APIにも、`agg`、`transform`、`filter`など目的別のメソッドが用意されている[3]。

## 信頼できるソースの読み方

このテーマでは、pandas公式ドキュメントを一次資料として読むのが最も強い。`DataFrame.groupby()`のAPIリファレンスは、`as_index`、`sort`、`observed`、`dropna`のような挙動に関わる引数を確認する場所である[2]。実践的な処理モデルは、公式ユーザーガイドの「Group by: split-apply-combine」で確認する[1]。

`agg()`や`transform()`の細かい戻り値、受け付ける引数、名前付き集計の書き方は、それぞれのAPIリファレンスを参照する[4][6]。集計後の表整形は、`reset_index()`や`unstack()`の公式APIを参照すると、インデックスと列の動きが確認しやすい[7][8]。

日本語の解説は、初学者が用語の対応をつかむ補助として有用である。ただし、pandasはバージョンによって引数の既定値や挙動が変わるため、日本語記事だけで仕様を確定せず、公式ドキュメントの該当バージョンで確認する。

## 日本語ソースで確認した点

PyQのpandas基礎ドキュメントでは、`groupby()`はデータをグループ化して処理するメソッドであり、`DataFrameGroupBy`オブジェクトと集約、変換、抽出に関するメソッドを組み合わせて使うと説明されている[11]。これは、`groupby()`単体ではなく、`sum()`、`mean()`、`agg()`、`transform()`などと組み合わせて考える本ノートの整理と一致する。

pandas日本語翻訳系ドキュメントのSQL比較ページでは、SQLの`GROUP BY`に対応するpandasの処理として`groupby()`が示され、件数集計では`size()`が使われている[10]。日本語でSQL経験者へ説明するときは、「SQLのGROUP BYに近いが、pandasでは集計後のインデックスや列の形も意識する」と補足すると理解しやすい。

## 限界と未解決問題

このノートは、日常的な表データ集計の実践に絞っている。大規模データでの性能最適化、`engine="numba"`を使った高速化、時系列の`pd.Grouper(freq=...)`、カテゴリ型のメモリ最適化、DaskやPolarsとの比較は扱っていない。

また、pandasの仕様はバージョンで変わる。たとえば`DataFrame.groupby()`の`observed`既定値はpandas 3.0.0で変更されている[2]。教材や古い記事を読むときは、実行環境のpandasバージョンを確認する必要がある。

## 次に学ぶべき概念

- pandasの`Series`と`DataFrame`
- 欠損値、`NaN`、`pd.NA`
- `reset_index()`とMultiIndex
- `pivot_table()`とクロス集計
- `merge()`と集計結果の結合
- `pd.Grouper`による日時集計
- カテゴリ型`Categorical`
- SQLの`GROUP BY`
- 可視化前の集計テーブル設計
- `apply()`、`agg()`、`transform()`、`filter()`の違い

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- groupbyの実践の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/groupbyの実践.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] pandas. "Group by: split-apply-combine." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/groupby.html

[2] pandas. "pandas.DataFrame.groupby." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html

[3] pandas. "GroupBy." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/groupby.html

[4] pandas. "pandas.core.groupby.DataFrameGroupBy.agg." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.core.groupby.DataFrameGroupBy.agg.html

[5] pandas. "pandas.NamedAgg." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.NamedAgg.html

[6] pandas. "pandas.core.groupby.SeriesGroupBy.transform." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.core.groupby.SeriesGroupBy.transform.html

[7] pandas. "pandas.DataFrame.reset_index." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html

[8] pandas. "pandas.DataFrame.unstack." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.unstack.html

[9] Python Software Foundation. "itertools -- Functions creating iterators for efficient looping." Python 3.11.15 documentation. https://docs.python.org/3.11/library/itertools.html#itertools.groupby

[10] pandas dokyumento.jp. "SQLとの比較 -- GROUP BY." pandas 2.3.0 ドキュメント日本語訳. https://pandas.dokyumento.jp/docs/getting_started/comparison/comparison_with_sql.html#group-by

[11] PyQ. "pandasの基礎知識 -- データのグループ化（DataFrame.groupby()）." Pythonオンライン学習サービス PyQ ドキュメント. https://docs.pyq.jp/python/pydata/pandas/basics

## 更新ログ

- 2026-04-30: 初版作成。pandas公式ドキュメント、日本語補助ソース、既存vault内ノートを確認し、カテゴリ別集計、複数集計、transform、集計後の整形を整理した。
