---
title: "filteringの実践"
description: "pandasで条件に合う行を抽出するためのboolean indexing、query、isin、欠損条件の使い分けを整理する。"
aliases:
  - "filteringの実践"
  - "pandas filtering"
  - "pandasの条件抽出"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - pandas
research_question: "条件で行を抽出するboolean indexing、query、isin、欠損条件をどう整理すればよいか。"
source_policy: "pandas公式User Guide/API Referenceを一次資料として優先し、Python公式日本語ドキュメントで演算子優先順位を確認し、日本語の実例解説は補助資料として扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# filteringの実践

## このノートの問い

pandasのDataFrameから「条件に合う行だけ」を抽出するとき、boolean indexing、`query()`、`isin()`、`isna()` / `notna()`をどう使い分ければよいか。特に、複数条件の括弧、`and` / `or`ではなく`&` / `|`を使う理由、`query()`の読みやすさと注意点、欠損値を含む条件の書き方を整理する。

## 先に要点

- pandasで行を抽出する基本は「各行に対応する真偽値のSeriesを作り、`True`の行だけを残す」こと。公式User Guideはこれをboolean vectorsによるfilteringとして説明している[1]。
- 複数条件をboolean indexingで書くときは、`and` / `or` / `not`ではなく、`&` / `|` / `~`を使い、各比較式を括弧で囲む。pandas公式は、Pythonの演算子優先順位により括弧なしでは意図と違う評価順になると説明している[1][6]。
- 候補値リストに含まれる行を抽出するなら、`col == "A"`を多数つなげるより`df["col"].isin([...])`が読みやすい。`Series.isin()`は、各要素が渡した値列に厳密一致するかを示すboolean Seriesを返す[3]。
- 欠損値は`== np.nan`ではなく`isna()` / `notna()`で判定する。pandas公式は、欠損値の表現がdtypeにより`numpy.nan`、`NaT`、`pd.NA`などに分かれ、`np.nan == np.nan`が`False`になることも警告している[4][5]。
- `query()`は列名を使った条件式を文字列で書けるため、単純な比較や複数条件を読みやすくできる。ただし、pandas公式はユーザー入力を`query()`に渡すと任意コード実行につながる可能性があると警告している[2]。
- 実務では、短い条件はboolean indexing、列名が多く自然言語に近く読ませたい条件は`query()`、候補リストとの照合は`isin()`、欠損判定は`isna()` / `notna()`、という分担にすると混乱しにくい。

## 背景

Python単体の`if`文は、1つの値や式が真か偽かで処理を分岐する。一方、pandasのfilteringでは「DataFrameの各行について真偽値を並べたSeries」を作り、そのSeriesをマスクとして使う。つまり、`df["age"] >= 20`は1つの真偽値ではなく、行数ぶんの`True` / `False`を返す。

この違いを理解しないと、`df["age"] >= 20 and df["score"] >= 80`のように書いてエラーになったり、括弧を省略して意図しない演算子優先順位で評価されたりする。pandas公式は、boolean indexingで`|`、`&`、`~`を使うこと、さらに比較式を括弧でグループ化することを明示している[1]。Python公式日本語ドキュメントでも、`&`や`|`は比較演算子より高い優先順位に置かれており、pandasの条件式で括弧が必要になる背景を確認できる[6]。

## 基本概念

### boolean indexing

boolean indexingは、DataFrameと同じ行数のboolean Seriesを使って行を選ぶ方法である[1]。

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", "Carol", "Dave"],
    "age": [24, 17, 31, 45],
    "city": ["Tokyo", "Osaka", "Tokyo", "Fukuoka"],
    "score": [88, 72, None, 91],
})

adults = df[df["age"] >= 20]
```

`df["age"] >= 20`の結果は、次のようなSeriesになる。

```python
0     True
1    False
2     True
3     True
Name: age, dtype: bool
```

このSeriesを`df[...]`に渡すと、`True`の行だけが残る。

### 複数条件

複数条件では、条件ごとに括弧を付け、ANDは`&`、ORは`|`、NOTは`~`を使う[1]。

```python
tokyo_adults = df[(df["city"] == "Tokyo") & (df["age"] >= 20)]
young_or_high = df[(df["age"] < 20) | (df["score"] >= 90)]
not_tokyo = df[~(df["city"] == "Tokyo")]
```

`and` / `or`はPythonの単一の真偽値を組み合わせる演算子であり、pandasのSeries全体を要素ごとに結合する用途ではない。Series同士の条件結合では`&` / `|`を使う。

### query

`query()`は、DataFrameの列を参照するboolean expressionを文字列で渡して行を抽出するメソッドである[2]。

```python
df.query("city == 'Tokyo' and age >= 20")
```

`query()`では、外部変数は`@`を付けて参照できる[2]。

```python
target_city = "Tokyo"
min_age = 20

df.query("city == @target_city and age >= @min_age")
```

列名に空白や記号がある場合はバッククォートで囲む[2]。

```python
df.query("`total score` >= 80")
```

ただし、`query()`は文字列を評価する仕組みであり、pandas公式はユーザー入力をそのまま渡すとコードインジェクションの危険があると警告している[2]。検索フォームや外部設定ファイルから来た文字列をそのまま`query()`に入れる設計は避ける。

### isin

`isin()`は、Seriesの各要素が指定した候補値列に含まれるかを返す[3]。

```python
target_cities = ["Tokyo", "Osaka"]
df[df["city"].isin(target_cities)]
```

否定は`~`を付ける。

```python
df[~df["city"].isin(target_cities)]
```

`isin()`は完全一致の判定であり、「文字列を含む」「前方一致する」といった部分一致には`str.contains()`や`str.startswith()`などを使う。日本語の実例解説でも、`isin()`は複数候補の完全一致抽出として整理されている[8]。

### 欠損条件

欠損値を抽出するときは`isna()`を使い、欠損していない行を抽出するときは`notna()`を使う[4]。

```python
missing_score = df[df["score"].isna()]
has_score = df[df["score"].notna()]
```

`None`、`numpy.nan`、`NaT`、`pd.NA`など、pandasの欠損表現はdtypeにより異なる[5]。そのため、欠損値判定を`== None`や`== np.nan`に寄せるより、pandasの欠損判定APIに寄せるほうが安全である[4][5]。

## 主要論点

### 1. まずmaskを変数に分ける

条件が少しでも複雑になったら、maskを変数に分けると検証しやすい。

```python
is_tokyo = df["city"] == "Tokyo"
is_adult = df["age"] >= 20
has_score = df["score"].notna()

result = df[is_tokyo & is_adult & has_score]
```

この書き方は、`is_tokyo.sum()`のように各条件で何行残るかを確認できる。抽出結果が空になったときも、どの条件が強すぎるかを切り分けやすい。

### 2. boolean indexingとqueryの使い分け

boolean indexingはPythonコードとして補完やリファクタリングが効きやすく、動的な条件を安全に組み立てやすい。一方、`query()`は列名が短く、条件がSQLの`WHERE`句に近い場合に読みやすい[2][7]。

```python
# boolean indexing: Python変数・関数と組み合わせやすい
df[(df["age"] >= min_age) & (df["city"].isin(target_cities))]

# query: 条件が短ければ読みやすい
df.query("age >= @min_age and city in @target_cities")
```

実務上は、次の基準で選ぶとよい。

| 目的 | 推奨 |
|---|---|
| 1から2個の単純な条件 | boolean indexing |
| 候補リストに含まれるか | `isin()` |
| 欠損している/していない | `isna()` / `notna()` |
| SQL風に読ませたい短い条件 | `query()` |
| 外部入力から条件を作る | 原則boolean indexingで安全に組み立てる |

### 3. 欠損値を含む列で文字列条件を書く

文字列列に欠損が混ざると、`str.contains()`の結果にも欠損が絡む。抽出用のmaskとして明確なbooleanにしたい場合は、`na=False`を指定するか、先に`notna()`で絞る。

```python
df[df["name"].str.contains("a", case=False, na=False)]

df[df["name"].notna() & df["name"].str.contains("a", case=False)]
```

この考え方は、欠損値の存在確認や個数カウントを`isna()` / `notna()`で行う日本語の実例解説とも整合する[9]。

### 4. 代入するときは抽出と更新を分ける

filteringした結果に値を代入するときは、抽出結果のコピーに代入するのではなく、`loc`で行条件と列を同時に指定する。

```python
mask = (df["age"] >= 20) & (df["score"].notna())
df.loc[mask, "passed"] = df.loc[mask, "score"] >= 80
```

このノートの主題は行抽出だが、実践では「抽出して眺める」だけでなく「条件に合う行を更新する」場面が多い。抽出結果を別DataFrameとして使うのか、元のDataFrameを更新するのかを分けて書くと、意図しない副作用を避けやすい。

## 信頼できるソースの読み方

pandasの挙動はバージョン差があり得るため、一次資料としてpandas公式User GuideとAPI Referenceを優先する。特に、boolean indexing、`query()`、`Series.isin()`、`Series.isna()`、欠損値の扱いは公式ドキュメントが直接の根拠になる[1][2][3][4][5]。

Pythonの演算子優先順位はpandas固有ではなくPython言語仕様に属するため、Python公式ドキュメントを確認する。日本語で確認する場合は、docs.python.orgの日本語版が最も強いソースになる[6]。

日本語のpandas解説記事は、公式仕様を実例に落とす補助資料として有用である。ただし、バージョンが古い場合や記事独自の簡略化があるため、最終的な仕様確認はpandas公式に戻す[7][8][9]。

## 日本語ソースで確認した点

- Python公式日本語ドキュメントで、`&`、`|`、比較演算子、`and`、`or`の優先順位を確認した。これにより、pandasの複数条件で比較式ごとの括弧が必要になる背景を日本語でも説明できる[6]。
- note.nkmk.meの`query()`解説で、`query()`が比較演算子、`in`、外部変数`@`、バッククォート付き列名などを実例で扱っていることを確認した[7]。
- note.nkmk.meの複数条件解説で、boolean indexingでは`&`、`|`、`~`を使い、比較式を括弧で囲むという実践上の注意が日本語で整理されていることを確認した[8]。
- note.nkmk.meの欠損値判定解説で、`isnull()` / `isna()`、`notnull()` / `notna()`を使った欠損判定とカウントの実例を確認した[9]。

## 限界と未解決問題

- このノートはpandasの行抽出に絞っており、`where()`、`mask()`、`filter()`、`loc`による列選択、MultiIndexでの高度な抽出は深く扱っていない。
- `query()`の性能はDataFrameの大きさ、式の複雑さ、`numexpr`利用可否に依存する。公式は`numexpr`エンジンによる高速化に触れているが、通常の学習段階では可読性と安全性を優先してよい[2]。
- pandas 3.0系の公式ドキュメントを主に参照した。古い環境で動かす場合は、手元のpandasバージョンのドキュメントで`query()`やnullable dtypeまわりを確認する必要がある。
- 欠損値の扱いは、CSV読み込み時の`na_values`、nullable dtype、文字列dtype、カテゴリ型などと絡む。実データでは「何を欠損とみなすか」をデータ入力段階で定義する必要がある。

## 次に学ぶべき概念

- `loc`と`iloc`
- `DataFrame.query()`と`DataFrame.eval()`
- `where()`と`mask()`
- `Series.str.contains()`と正規表現
- `dropna()`と`fillna()`
- nullable dtypeと`pd.NA`
- `groupby()`前のデータ抽出
- CSV読み込み時の`na_values`
- SQLの`WHERE`句
- pandasのSettingWithCopyWarning

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- filteringの実践の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/filteringの実践.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] pandas development team. "Indexing and selecting data - Boolean indexing." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/indexing.html#boolean-indexing

[2] pandas development team. "pandas.DataFrame.query." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html

[3] pandas development team. "pandas.Series.isin." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.isin.html

[4] pandas development team. "pandas.Series.isna." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.isna.html

[5] pandas development team. "Working with missing data." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/missing_data.html

[6] Python Software Foundation. "6.17. 演算子の優先順位." Python 3.12.13 ドキュメント. https://docs.python.org/ja/3.12/reference/expressions.html#operator-precedence

[7] nkmk. "pandas.DataFrameの行を条件で抽出するquery." note.nkmk.me. Modified 2024-01-25. https://note.nkmk.me/python-pandas-query/

[8] nkmk. "pandasで複数条件のAND, OR, NOTから行を抽出（選択）." note.nkmk.me. Modified 2023-07-07. https://note.nkmk.me/python-pandas-multiple-conditions/

[9] nkmk. "pandasで欠損値NaNが含まれているか判定、個数をカウント." note.nkmk.me. Modified 2023-07-26. https://note.nkmk.me/python-pandas-nan-judge-count/

## 更新ログ

- 2026-04-30: 初版作成。pandas公式ドキュメント、Python公式日本語ドキュメント、日本語のpandas実例解説を確認し、boolean indexing、`query()`、`isin()`、欠損条件を整理した。
