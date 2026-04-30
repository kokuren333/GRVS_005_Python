---
title: "pandasの全体像"
description: "DataFrameとSeriesで表データを読み込み、確認し、加工し、集計するための考え方を整理する。"
aliases:
  - "pandas入門"
  - "DataFrameとSeries"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/データ分析
research_question: "DataFrameとSeriesで表データを扱う考え方、読み込み、確認、加工、集計をどう整理すればよいか。"
source_policy: "pandas公式ドキュメントとSciPy Proceedings掲載論文を主軸にし、日本語版ドキュメントと日本語の実例記事で読み替え・実務上の確認点を補う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pandasの全体像

## このノートの問い

pandasは、CSVやExcelなどの表形式データをPythonで読み込み、列を選び、行を絞り、欠損値を確認し、列を追加し、カテゴリごとに集計するための代表的なライブラリである。このノートでは、最初に覚えるべき対象を`Series`と`DataFrame`に絞り、読み込み、確認、加工、集計までの作業の流れを整理する。

## 先に要点

- pandasの中心は、1次元のラベル付き配列である`Series`と、行・列を持つ2次元の表である`DataFrame`である。公式ドキュメントは、`Series`を任意のデータ型を保持できる1次元ラベル付き配列、`DataFrame`を表やSQLテーブルのように考えられる2次元ラベル付き構造として説明している[1]。
- `DataFrame`は「列ごとに型を持つ表」として見ると理解しやすい。1列を取り出すと多くの場合`Series`になり、複数列を選ぶと`DataFrame`のままになる[1]。
- pandasでは、行番号だけでなく、行ラベルである`index`と列ラベルである`columns`が重要である。ラベルは表示、選択、整列、結合の基準になる[2]。
- CSVなどの読み込みは`pd.read_csv()`のようなトップレベルのreader関数を使い、書き出しは`df.to_csv()`のようなオブジェクトメソッドを使う、という対応で覚えるとよい[3]。
- データ確認では、`head()`、`tail()`、`shape`、`columns`、`dtypes`、`info()`、`describe()`を使い、「行数・列数」「列名」「型」「欠損」「代表的な統計量」を先に見る[2]。
- 加工では、まず列選択、条件抽出、型変換、欠損値処理、列追加を小さく組み合わせる。`loc`はラベル基準、`iloc`は整数位置基準の選択として区別すると混乱しにくい[4]。
- 集計では、`groupby()`を「分割、適用、結合」と考える。カテゴリ列で分け、各グループに平均や合計などを適用し、結果を表として戻す流れである[5]。
- 欠損値は`NaN`、`NaT`、`pd.NA`など型に応じて表現が変わるため、確認には`isna()`、`notna()`を使うのが基本である[6]。

## 背景

pandasは、金融、統計、社会科学などでよく現れる構造化データをPythonで扱いやすくする目的で発展してきた。Wes McKinneyによるSciPy 2010の論文では、pandasは統計モデル構築のための基本ブロックを提供し、R言語との比較を含めて設計上の課題を論じるライブラリとして紹介されている[7]。

Python標準の`list`や`dict`だけでも小さなデータは扱える。しかし、表データでは「列ごとに型が違う」「行名・列名で選びたい」「欠損値がある」「カテゴリごとに集計したい」「CSVやExcelから読み書きしたい」という要求がすぐに出る。pandasは、そのような表形式データの読み込み、確認、加工、集計を一つの作業体系としてまとめている[1][3][5]。

## 基本概念

### Series

`Series`は、1本の列のようなデータである。値の並びに`index`というラベルが付いているため、単なるPythonの`list`よりも「どのラベルの値か」を保ったまま計算できる[1]。

```python
import pandas as pd

s = pd.Series([100, 80, 90], index=["Alice", "Bob", "Chika"], name="score")
print(s["Alice"])  # 100
```

`Series`はNumPy配列に似た計算ができる一方、ラベルで自動的に整列する点が大きな違いである。異なる`index`を持つ`Series`同士を計算すると、ラベルを基準に揃えられ、片方にないラベルは欠損として扱われる[1]。

### DataFrame

`DataFrame`は、行と列を持つ表である。列ごとに型が違ってよく、スプレッドシート、SQLテーブル、または`Series`の辞書のように考えられる[1]。

```python
df = pd.DataFrame({
    "name": ["Alice", "Bob", "Chika"],
    "class": ["A", "B", "A"],
    "score": [100, 80, 90],
})
```

`df["score"]`のように1列を取り出すと`Series`、`df[["name", "score"]]`のように複数列を取り出すと`DataFrame`になる。この違いは、後続のメソッドの戻り値や表示形式に影響する。

### indexとcolumns

`index`は行ラベル、`columns`は列ラベルである。pandas公式ガイドは、ラベルがデータの識別、整列、部分集合の取得に使われると説明している[4]。初心者は「見た目の左端にある番号もデータの一部なのか」を混同しやすいが、通常の`0, 1, 2...`は列ではなく`index`である。

```python
print(df.index)
print(df.columns)
```

### dtype

`dtype`は列や`Series`のデータ型である。整数、浮動小数点数、文字列、日時、カテゴリなどがあり、読み込み時の推定が意図と違うことがある。読み込み後は`df.dtypes`で確認し、必要なら`astype()`や`pd.to_datetime()`で変換する。

## 主要論点

### 1. 読み込みは「ファイルをDataFrameにする」工程

CSVの基本は`pd.read_csv()`である。pandasのI/O APIは、`read_csv()`のようなreader関数がpandasオブジェクトを返し、`to_csv()`のようなwriterメソッドで書き出す体系になっている[3]。

```python
df = pd.read_csv("data.csv")
```

実務では、次の引数を早めに覚えるとよい。

- `encoding`: 文字コード。日本語CSVでは`"utf-8"`、`"utf-8-sig"`、`"cp932"`を確認する。
- `header`: どの行を列名として読むか。列名がないときは`header=None`。
- `names`: 列名を自分で付ける。
- `usecols`: 必要な列だけ読む。
- `dtype`: 列の型を指定する。
- `parse_dates`: 日付列を日時として読む。
- `index_col`: どの列を`index`にするか。

日本語の実例記事でも、`read_csv()`でCSV/TSVを`DataFrame`として読み込み、`header`、`names`、`index_col`、`usecols`などを調整する流れが確認できる[8]。ただし、実装の最終確認は現在使っているpandasバージョンの公式APIリファレンスで行う。

### 2. 確認は「壊れた前提を早く見つける」工程

読み込んだ直後は、いきなり加工しない。まず次を確認する。

```python
df.head()
df.tail()
df.shape
df.columns
df.dtypes
df.info()
df.describe()
df.isna().sum()
```

`head()`と`tail()`は先頭・末尾の小さなサンプルを見るためのメソッドで、`shape`は行数と列数、`columns`は列名を確認する属性である[2]。`dtypes`と`info()`では、数値のつもりの列が文字列になっていないか、日時のつもりの列が文字列のままではないかを確認する。

`describe()`は数値列の件数、平均、標準偏差、四分位数などの要約を見る入口になる。カテゴリ列では`value_counts()`も重要である。

### 3. 選択は「列、行、条件」を分けて考える

列を選ぶ基本は列名である。

```python
score = df["score"]              # Series
small = df[["name", "score"]]    # DataFrame
```

行と列を明示して選ぶときは、`loc`と`iloc`を使い分ける。`loc`はラベル基準、`iloc`は整数位置基準であり、公式ドキュメントもこの区別を明示している[4]。

```python
df.loc[df["class"] == "A", ["name", "score"]]
df.iloc[0:2, 0:2]
```

条件抽出では、条件式が真偽値の`Series`を返し、それを使って行を絞る。

```python
passed = df[df["score"] >= 90]
```

複数条件では、`and`や`or`ではなく、`&`や`|`を使い、各条件を丸括弧で囲む。

```python
df[(df["class"] == "A") & (df["score"] >= 90)]
```

### 4. 加工は「列を作る、型を直す、欠損を扱う」

列追加は、既存列から新しい列を計算する形で始めると理解しやすい。

```python
df["passed"] = df["score"] >= 90
df["score_rate"] = df["score"] / 100
```

型変換では、数値、日時、カテゴリを明示する。

```python
df["score"] = df["score"].astype("int64")
df["date"] = pd.to_datetime(df["date"])
```

欠損値は、型に応じて`NaN`、`NaT`、`pd.NA`などで表される。検出には`isna()`や`notna()`を使う[6]。

```python
df.isna().sum()
df = df.dropna(subset=["score"])
df["class"] = df["class"].fillna("未設定")
```

欠損処理は「とりあえず消す」ではなく、列の意味に応じて決める。売上金額の欠損、カテゴリ名の欠損、日付の欠損は、それぞれ意味が違う。

### 5. 集計は「split-apply-combine」で考える

`groupby()`は、データを基準で分割し、各グループに関数を適用し、結果を結合する処理である[5]。

```python
df.groupby("class")["score"].mean()
```

複数の統計量を見るなら`agg()`を使う。

```python
summary = df.groupby("class").agg(
    count=("score", "size"),
    mean_score=("score", "mean"),
    max_score=("score", "max"),
)
```

結果の`index`にグループ列を入れたくない場合は、`as_index=False`を使う。

```python
df.groupby("class", as_index=False)["score"].mean()
```

日本語の実例記事でも、`DataFrame`や`Series`の`groupby()`でグループごとの平均、最小値、最大値、合計などを算出できることが確認できる[9]。ただし、`groupby().apply()`に任意のPython関数を多用すると遅くなりやすく、公式ドキュメントも組み込みのGroupBy操作を使う方が効率的だと注意している[5]。

### 6. pandasで考える作業順

最初の練習では、次の順番で固定するとよい。

1. `pd.read_csv()`で読む。
2. `head()`、`shape`、`columns`、`dtypes`、`isna().sum()`で確認する。
3. 必要な列だけに絞る。
4. 型を直す。
5. 欠損値を扱う。
6. 条件で行を絞る。
7. 新しい列を作る。
8. `groupby()`で集計する。
9. 必要なら`to_csv()`で保存する。

この順番は、データ分析だけでなく、業務CSVの整形やログ集計にも使える。

## 信頼できるソースの読み方

pandasの仕様確認では、まず公式ドキュメントを読む。特に、`User Guide`は考え方、`API reference`は引数と戻り値、`Release notes`はバージョン差分を見る場所である[1][3][5]。

このノートの主な根拠は、pandas公式ドキュメントとSciPy Proceedings掲載論文である。論文はpandasの設計意図と歴史的位置づけを確認するために使い、日々のAPIの細部は公式ドキュメントを優先する[7]。

日本語情報は、理解の補助として使う。pandas.dokyumento.jpの日本語版ドキュメントはpandasドキュメントの日本語ミラーとして有用だが、バージョン差や翻訳差があり得るため、最終的な仕様は英語版公式ドキュメントで確認する[10]。個人の技術記事は実例が豊富で読みやすい一方、対象バージョンが古い場合があるため、記事内のpandasバージョンと公式リンクを確認する[8][9]。

## 日本語ソースで確認した点

pandas.dokyumento.jpでは、pandasがPython向けの高性能で使いやすいデータ構造とデータ分析ツールを提供するBSDライセンスのライブラリであること、ユーザーガイドが主要概念を背景説明つきで扱い、APIリファレンスがメソッドやパラメータの詳細を扱うことを確認した[10]。

日本語版のデータ構造入門では、`Series`、`DataFrame`、インデックス、アライメントの説明が英語版と対応していることを確認した[10]。また、日本語の実例記事では、CSV読み込み時に`header`、`names`、`index_col`、`usecols`、`encoding`などを調整する実務上の入口と、`groupby()`で平均・最小値・最大値・合計などを求める典型例を確認した[8][9]。

## 限界と未解決問題

このノートはpandasの最初の全体像に絞っているため、結合、ピボット、時系列、可視化、大規模データ、パフォーマンス最適化、Copy-on-Write、PyArrow連携、カテゴリ型の詳細までは扱っていない。

また、pandasはバージョンによって既定値や推奨される書き方が変わることがある。この記事では2026-04-30時点で確認できるpandas公式ドキュメントを参照したが、実務では`pd.__version__`で手元のバージョンを確認し、そのバージョンの公式ドキュメントを見る必要がある。

## 次に学ぶべき概念

- NumPy配列とブロードキャスト
- pandasの`Index`
- `loc`と`iloc`
- boolean indexing
- 欠損値処理
- `astype()`と`to_datetime()`
- `groupby()`と`agg()`
- `merge()`、`join()`、`concat()`
- pivot table
- 時系列データ
- SQLの`SELECT`、`WHERE`、`GROUP BY`、`JOIN`
- matplotlibまたはseabornによる可視化
- Jupyter Notebookと再利用可能な`.py`ファイルの使い分け

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]

今後の作成候補:

- データ分析サブMOC
- pandasの全体像の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/pandasの全体像.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "Intro to data structures." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/dsintro.html

[2] pandas development team. "Essential basic functionality." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/basics.html

[3] pandas development team. "IO tools (text, CSV, HDF5, ...)." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/io.html

[4] pandas development team. "Indexing and selecting data." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/indexing.html

[5] pandas development team. "Group by: split-apply-combine." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/groupby.html

[6] pandas development team. "Working with missing data." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/missing_data.html

[7] McKinney, W. (2010). "Data Structures for Statistical Computing in Python." Proceedings of the 9th Python in Science Conference. https://doi.org/10.25080/Majora-92bf1922-00a

[8] nkmk. "pandasでCSV/TSVファイル読み込み（read_csv, read_table）." note.nkmk.me, modified 2023-07-20. https://note.nkmk.me/python-pandas-read-csv-tsv/

[9] nkmk. "pandasのgroupby()でグルーピングし統計量を算出." note.nkmk.me, modified 2023-12-04. https://note.nkmk.me/python-pandas-groupby-statistics/

[10] pandas development team / dokyumento.jp. "pandas ドキュメント." pandas 2.3.0 日本語ドキュメント. https://pandas.dokyumento.jp/docs/index.html

## 更新ログ

- 2026-04-30: 初版作成。DataFrameとSeries、読み込み、確認、加工、集計、信頼ソース、日本語ソース確認、関連ノート、MOC更新候補を整理。
