---
title: "pivot tableの使い方"
description: "pandasのpivot、pivot_table、crosstab、meltを使い分け、集計表・クロス集計・行列変換・可視化前の整形を整理する。"
aliases:
  - "ピボットテーブル"
  - "pandas pivot_table"
  - "クロス集計"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/データ分析
research_question: "Pythonで集計表、クロス集計、行列変換、可視化前の整形を行うとき、pivot、pivot_table、crosstab、meltをどう使い分ければよいか。"
source_policy: "pandas公式ドキュメントとユーザーガイドを一次情報として優先し、データ整形の考え方はJournal of Statistical Softwareの論文で補い、日本語でのピボットテーブル概念確認にはMicrosoft公式サポートを用いる。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pivot tableの使い方

## このノートの問い

Python、特にpandasで、縦長データから集計表を作る、カテゴリ同士のクロス集計を作る、行と列を入れ替える、可視化しやすい形に戻す、という作業をどう整理すればよいかを扱う。Excelのピボットテーブルに慣れている人が、pandasの`pivot_table()`、`pivot()`、`crosstab()`、`melt()`を混同しないための実務的な見取り図を作る。

## 先に要点

- `pivot_table()`は「行カテゴリ × 列カテゴリ」に対して、値を`sum`、`mean`、`count`などで集約して表にする関数である。pandas公式は、これをスプレッドシート風のピボットテーブルを`DataFrame`として作る機能として説明している[1]。
- `pivot()`は集約をしない行列変換である。同じ`index`と`columns`の組み合わせに複数行がある場合は、集約できないため`pivot_table()`を使う[2]。
- `crosstab()`は、基本的には2つ以上の因子の度数表を作る道具である。`values`と`aggfunc`を渡すと、度数ではなく値の集約にも使える[3]。
- `melt()`は、横持ちの列を縦長の`variable`と`value`へ戻す「unpivot」である。グラフライブラリや統計処理では、縦長データの方が扱いやすいことが多い[4][9]。
- 集計の考え方は`groupby()`の「分割・適用・結合」と同じで、`pivot_table()`はその結果を行列状に表示するための高水準APIだと考えると理解しやすい[6]。
- 可視化前の整形では、最終的に「1行が何を表すか」「列が変数かカテゴリか」「欠損を0にしてよいか」を明示する必要がある。ここを曖昧にすると、見た目は正しい表でも意味の違うグラフになる。

## 背景

ピボットテーブルは、もともとExcelなどの表計算ソフトで広く使われている集計・分析の操作である。Microsoftの日本語公式サポートでは、ピボットテーブルは大量のデータを迅速に集計し、カテゴリやサブカテゴリ別に小計・合計を計算し、集計結果を調査・表示するための対話的な方法として説明されている[10]。

pandasでは、同じ発想をコードで再現できる。たとえば売上明細のような縦長データから、「行: 商品カテゴリ」「列: 月」「値: 売上合計」の表を作るときに`pivot_table()`を使う。さらに、可視化ライブラリへ渡す前には、作った集計表を`melt()`で縦長に戻すこともある。これは、表として読みやすい形と、処理・可視化しやすい形が必ずしも同じではないためである[5][9]。

データ整形の研究文脈では、Wickhamの`reshape`論文が「meltしてからcastする」という考え方を示し、データを識別変数と測定変数に分けてから別の形へ組み替える枠組みを整理した[8]。また、tidy dataの論文では、変数を列、観測を行、観測単位を表に分ける構造が、操作・モデル化・可視化を簡単にすると述べられている[9]。pandasの`pivot_table()`や`melt()`は、この「表の形を目的に応じて変える」作業のPython実装として理解できる。

## 基本概念

### 縦長データと横持ちデータ

縦長データは、1行が1つの観測や明細を表す形である。

```python
import pandas as pd

df = pd.DataFrame({
    "month": ["2026-01", "2026-01", "2026-02", "2026-02"],
    "category": ["book", "goods", "book", "goods"],
    "sales": [12000, 8000, 15000, 7000],
})
```

このデータでは、1行が「ある月・あるカテゴリの売上」を表している。これを横持ちの集計表にすると、行が`month`、列が`category`、セルが`sales`になる。

```python
table = df.pivot_table(
    index="month",
    columns="category",
    values="sales",
    aggfunc="sum",
    fill_value=0,
)
```

### `index`、`columns`、`values`

`pivot_table()`では、まず次の3つを決める。

| 引数 | 意味 | 例 |
|---|---|---|
| `index` | 行方向に置くカテゴリ | 月、地域、顧客区分 |
| `columns` | 列方向に置くカテゴリ | 商品カテゴリ、施策、性別 |
| `values` | セルに入れる数値 | 売上、件数、金額、スコア |

そのうえで、同じ行・列の組み合わせに複数の明細がある場合、`aggfunc`で集約方法を指定する。pandas公式では、`aggfunc`には関数、関数リスト、辞書を指定でき、複数集約では階層的な列が作られると説明されている[1]。

### 集約関数

よく使う`aggfunc`は次の通り。

| 目的 | 指定例 | 注意 |
|---|---|---|
| 合計 | `"sum"` | 売上、数量、金額に向く |
| 平均 | `"mean"` | スコア、単価、率に向く |
| 件数 | `"count"` | 欠損を除いた件数 |
| 最大・最小 | `"max"`, `"min"` | 期間内最高値など |
| 複数集約 | `["sum", "mean"]` | 結果列がMultiIndexになりやすい |

`groupby()`のユーザーガイドでは、グループ化は「データを分割し、各グループに関数を適用し、結果を結合する」処理として説明されている[6]。`pivot_table()`の`aggfunc`もこの発想で読むとよい。

## 主要論点

### 1. `pivot_table()`は集約表を作る

売上明細のように、同じ月・同じカテゴリに複数行がありえるデータでは`pivot_table()`を使う。

```python
sales = pd.DataFrame({
    "month": ["2026-01", "2026-01", "2026-01", "2026-02"],
    "category": ["book", "book", "goods", "book"],
    "amount": [5000, 7000, 8000, 15000],
})

summary = sales.pivot_table(
    index="month",
    columns="category",
    values="amount",
    aggfunc="sum",
    fill_value=0,
    margins=True,
    margins_name="total",
)
```

`margins=True`を使うと、小計・総計に相当する行や列を追加できる。pandas公式は、`margins=True`で`All`の行・列が追加され、行・列カテゴリをまたいだ部分集約が入ると説明している[1]。Excelの小計・総計に近いが、コードで明示する点が違う。

### 2. `pivot()`は重複なしの行列変換に使う

`pivot()`は「同じ行キーと列キーの組み合わせが一意である」場合に使う。たとえば、1つの月・1つの指標が必ず1行だけなら、集約せずに列へ広げられる。

```python
metrics = pd.DataFrame({
    "month": ["2026-01", "2026-01", "2026-02", "2026-02"],
    "metric": ["sales", "cost", "sales", "cost"],
    "value": [12000, 4000, 15000, 5000],
})

wide = metrics.pivot(
    index="month",
    columns="metric",
    values="value",
)
```

pandas公式は、`pivot()`は指定した`index`と`columns`のユニークな値を使って軸を作るが、データ集約はサポートしないと説明している[2]。したがって、重複がある可能性のある実務データでは、最初から`pivot_table(..., aggfunc=...)`にしておく方が意図が明確になることが多い。

### 3. `crosstab()`はカテゴリ同士の度数表に向く

アンケート、ログ分類、属性の組み合わせなど、「カテゴリAとカテゴリBの組み合わせが何件あるか」を見たい場合は`crosstab()`が読みやすい。

```python
survey = pd.DataFrame({
    "device": ["mobile", "mobile", "pc", "pc", "mobile"],
    "plan": ["free", "paid", "free", "paid", "paid"],
})

counts = pd.crosstab(
    index=survey["device"],
    columns=survey["plan"],
    margins=True,
)
```

`crosstab()`は既定では因子の頻度表を計算する。`normalize="index"`を指定すると行方向の比率、`normalize="columns"`を指定すると列方向の比率にできる[3]。クロス集計をグラフ化する前に、件数で見るのか、行比率で見るのか、列比率で見るのかを決めることが重要である。

### 4. `melt()`は可視化前の縦長化に使う

ピボット表は人間には読みやすいが、可視化や統計処理では縦長データの方が扱いやすいことがある。pandas公式は、`melt()`を、1つ以上の識別変数を残し、その他の列を`variable`と`value`へ「unpivot」する関数として説明している[4]。

```python
wide = pd.DataFrame({
    "month": ["2026-01", "2026-02"],
    "book": [12000, 15000],
    "goods": [8000, 7000],
})

long = wide.melt(
    id_vars="month",
    value_vars=["book", "goods"],
    var_name="category",
    value_name="sales",
)
```

この`long`は、折れ線グラフや棒グラフで「月」「カテゴリ」「売上」をそれぞれ軸・色・値に割り当てやすい。tidy dataの考え方では、変数を列、観測を行にそろえることで、後続の操作や可視化ツールが一貫して使いやすくなる[9]。

### 5. MultiIndexは便利だが、納品表では平らにすることが多い

複数の`index`、複数の`columns`、複数の`aggfunc`を指定すると、結果にMultiIndexができる。

```python
table = sales.pivot_table(
    index=["month"],
    columns=["category"],
    values="amount",
    aggfunc=["sum", "mean"],
)
```

pandasのMultiIndexは、2次元の`DataFrame`上でより高次元のラベルを扱うための仕組みであり、複雑な分析には便利である[7]。一方で、CSV出力、Excel出力、グラフ化、他ツール連携では列名が階層のままだと扱いにくい。必要なら、列名を文字列に結合して平らにする。

```python
table.columns = [
    "_".join(str(part) for part in col if part != "")
    for col in table.columns.to_flat_index()
]
table = table.reset_index()
```

## 信頼できるソースの読み方

このテーマでは、pandasの関数仕様はpandas公式APIリファレンスを一次情報として読む。特に`pivot_table()`、`pivot()`、`crosstab()`、`melt()`は引数の既定値やバージョン差が実務に影響するため、ブログ記事より公式ドキュメントを優先する[1][2][3][4]。

概念の理解には、pandasのユーザーガイドと、データ整形に関する査読論文を組み合わせる。pandasユーザーガイドは、`pivot()`、`pivot_table()`、`stack()`、`unstack()`、`melt()`、`crosstab()`を同じ「reshaping and pivot tables」の文脈に置いている[5]。Wickhamの`reshape`論文は、melt/castの枠組みでデータを形から整理する考え方を与える[8]。tidy data論文は、可視化前に縦長データへ戻す理由を説明する理論的な支えになる[9]。

Excelのピボットテーブルとの対応を確認するときは、Microsoft公式サポートが日本語で読める一次情報として使える。ただし、Excelの対話的な操作説明を、そのままpandasの仕様として読まない。Excelのフィールドリスト、更新、キャッシュ、ピボットグラフなどはpandasの`DataFrame`操作とは実装が違うため、概念確認に限定して使う[10]。

## 日本語ソースで確認した点

日本語ソースとしては、Microsoft公式サポートのピボットテーブル解説を確認した。そこでは、ピボットテーブルは大量データを迅速に集計し、カテゴリ・サブカテゴリ別に小計や合計を計算し、分析・調査・表示に使うものとして説明されている[10]。この説明は、pandasの`pivot_table()`を「集計表を作る道具」として紹介する方針と整合する。

一方で、pandas自体の詳細仕様については、日本語の個人記事や翻訳記事よりも、英語のpandas公式ドキュメントを優先した。日本語での学習補助としては有用な記事が多いが、`observed`の既定値変更、`dropna`、`margins`、`normalize`などの細部は公式APIリファレンスで確認するのが安全である[1][3]。

## 限界と未解決問題

- このノートはpandas中心であり、Excel、Rのtidyr、SQLの`GROUP BY`や`PIVOT`構文を網羅していない。
- `pivot_table()`の性能問題、大規模データでのメモリ使用量、カテゴリ型による最適化は深掘りしていない。
- 欠損値を`fill_value=0`で埋めるべきかは、データの意味に依存する。「売上がなかった」の0と「データがない」の欠損は区別する必要がある。
- 割合のクロス集計では、分母を全体、行、列のどれにするかで解釈が変わる。`normalize`の指定はグラフの説明文と必ず対応させる。
- 集計後の可視化では、棒グラフ、積み上げ棒、ヒートマップ、折れ線などの選択によって読み取りが変わる。このノートでは可視化設計までは扱わない。

## 次に学ぶべき概念

- pandasの`DataFrame`
- pandasの`groupby()`と集約
- pandasの`MultiIndex`
- 欠損値、`NaN`、`fill_value`
- tidy data
- long formatとwide format
- `stack()`と`unstack()`
- `reset_index()`と列名の平坦化
- 可視化用データ整形
- ヒートマップ、積み上げ棒グラフ、ファセット

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]

今後の作成候補:

- データ分析サブMOC
- pivot tableの使い方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/pivot tableの使い方.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "pandas.pivot_table." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html

[2] pandas development team. "pandas.pivot." pandas 3.0.1 documentation. https://pandas.pydata.org/docs/reference/api/pandas.pivot.html

[3] pandas development team. "pandas.crosstab." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.crosstab.html

[4] pandas development team. "pandas.melt." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.melt.html

[5] pandas development team. "Reshaping and pivot tables." pandas user guide. https://pandas.pydata.org/docs/user_guide/reshaping.html

[6] pandas development team. "Group by: split-apply-combine." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html

[7] pandas development team. "MultiIndex / advanced indexing." pandas user guide. https://pandas.pydata.org/docs/user_guide/advanced.html

[8] Hadley Wickham. "Reshaping Data with the reshape Package." Journal of Statistical Software, 21(12), 2007. DOI: https://doi.org/10.18637/jss.v021.i12 Official URL: https://www.jstatsoft.org/v21/i12/

[9] Hadley Wickham. "Tidy Data." Journal of Statistical Software, 59(10), 2014. DOI: https://doi.org/10.18637/jss.v059.i10 Official URL: https://www.jstatsoft.org/v59/i10/

[10] Microsoft サポート. "ピボットテーブルおよびピボットグラフの概要." https://support.microsoft.com/ja-jp/office/%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E6%A6%82%E8%A6%81-527c8fa3-02c0-445a-a2db-7794676bce96

## 更新ログ

- 2026-04-30: 初版作成。pandasの`pivot_table()`、`pivot()`、`crosstab()`、`melt()`を中心に、集計表、クロス集計、行列変換、可視化前の整形を整理した。
