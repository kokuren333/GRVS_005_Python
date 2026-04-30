---
title: "seabornで探索的可視化"
description: "seabornでヒストグラム、箱ひげ図、散布図、heatmap、カテゴリプロットを使い、EDAで何を見るかを整理する。"
aliases:
  - "seaborn EDA"
  - "seabornで可視化"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/データ分析
  - 分野/seaborn
research_question: "ヒストグラム、箱ひげ、散布図、heatmap、カテゴリプロットでEDAを行う方法をどう整理すればよいか。"
source_policy: "seaborn公式ドキュメントとJOSS論文を一次情報として優先し、pandas公式API、Matplotlib公式カラーマップ解説、日本語翻訳ドキュメントを補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# seabornで探索的可視化

## このノートの問い

Pythonで表形式データを読み込んだあと、seabornを使って探索的データ分析、つまりEDAを始めるには、どのグラフをどの順番で見ればよいか。ここでは、ヒストグラム、箱ひげ図、散布図、heatmap、カテゴリプロットに絞り、分布、外れ値、変数間関係、カテゴリ差、相関・行列構造を点検するための実用的な見取り図を作る。

## 先に要点

- seabornはmatplotlibの上に作られた統計グラフィックス用ライブラリで、pandasの表形式データと相性がよく、データ列を`x`、`y`、`hue`、`row`、`col`などの役割へ対応させて描画できる[1][2][3]。
- EDAの最初は、1変数の分布を`histplot()`で見る。ビン幅やビン数は結論を大きく変えるため、`bins`や`binwidth`を変えて確認する[4]。
- カテゴリごとの数値分布を比較するときは`boxplot()`を使う。四分位、中央値、ひげ、外れ値候補を一枚で見られるが、個々の点数や分布形状は隠れやすい[5]。
- 2つの数値変数の関係は`scatterplot()`で見る。`hue`、`style`、`size`で第3・第4の変数を重ねられるが、意味づけを増やしすぎると読みにくくなる[6]。
- 相関行列、集計済みクロス表、欠損パターンなどの2次元行列は`heatmap()`で見る。色は数値を置き換えるものなので、カラーマップ、中心値、注釈、欠損マスクを意識する[7][10]。
- カテゴリ軸を含む比較をまとめて扱うなら`catplot()`を使う。`kind="strip"`、`"box"`、`"violin"`、`"bar"`、`"count"`などを切り替え、`row`や`col`でファセット分割できる[8]。
- seabornでは、基本的にlong-formのDataFrame、つまり「1列が1変数、1行が1観測」の形にしておくと、変数を明示的にプロットの役割へ割り当てやすい[3]。

## 背景

探索的データ分析は、仮説検定や機械学習モデルに進む前に、データの形、欠損、異常値、偏り、カテゴリ差、変数間関係を観察する工程である。seabornの論文は、同ライブラリがmatplotlibへの高水準インターフェイスを提供し、pandasデータ構造と密接に統合され、少ないコードで探索的可視化とプロトタイピングをしやすくすることを説明している[1]。

このノートでは、すでに[[CSVの扱い]]や[[pandasの全体像]]でデータを読み、[[DataFrameの基本操作]]で列や行を確認できる段階を想定する。seabornはデータを魔法のように理解する道具ではなく、DataFrameの列を「どの視覚的役割に割り当てるか」を宣言する道具として使うと理解しやすい。

## 基本概念

### seabornの関数体系

seabornの描画関数は、分布、リレーション、カテゴリ、行列などの目的ごとに分かれる。公式チュートリアルは、ヒストグラムやKDEなど同じ目的の関数を切り替えながらデータを探索できること、また`histplot()`のようなaxes-level関数と、`displot()`、`relplot()`、`catplot()`のようなfigure-level関数があることを説明している[2]。

実務の覚え方は次でよい。

| 見たいこと | 代表関数 | 典型的な問い |
|---|---|---|
| 1変数の分布 | `sns.histplot()` | 値はどこに集中しているか、歪みや複数山はあるか |
| カテゴリごとの分布 | `sns.boxplot()` | グループ間で中央値やばらつきは違うか |
| 2数値変数の関係 | `sns.scatterplot()` | 右肩上がり、非線形、クラスタ、外れ点はあるか |
| 行列の強弱 | `sns.heatmap()` | 相関、集計値、欠損がどこに偏るか |
| カテゴリ比較全般 | `sns.catplot()` | 点、箱、棒、件数をファセット付きで比較するか |

### long-formとwide-form

seabornは複数のデータ構造を受け取れるが、多くの関数はベクトル指向で、`x`、`y`、`hue`などへ列を明示的に割り当てる。公式ドキュメントは、long-formデータを「各変数が列、各観測が行」の表として説明している[3]。

EDAでは、最初に次の確認をしておく。

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df.head()
df.info()
df.describe()
```

`df.info()`で型と欠損、`df.describe()`で範囲と分位点を見てから可視化すると、文字列列を数値として描こうとする、欠損を無視して読んでしまう、外れ値に軸が引っ張られる、といった失敗を減らせる。

## 主要論点

### 1. ヒストグラムで分布を見る

`histplot()`は、値をビンに分け、それぞれのビンに入る観測数や密度を描く。公式APIは、単変量または二変量のヒストグラムを描き、`stat`でcount、frequency、probability、percent、densityなどを選べること、`bins`、`binwidth`、`binrange`でビンを制御できることを示している[4]。

```python
sns.histplot(data=df, x="price", bins=30)
plt.show()
```

見る点は、中心、広がり、歪み、裾の長さ、0や上限に張り付く値、複数の山である。分布が強く右に歪む場合は、`log_scale=True`や前処理での対数変換を検討する。

```python
sns.histplot(data=df, x="price", binwidth=1000)
sns.histplot(data=df, x="price", log_scale=True)
```

重要なのは、ヒストグラムはビン幅に敏感だという点である。seaborn公式ドキュメントも、ビンが大きすぎると重要な特徴が消え、小さすぎるとランダムなばらつきに支配されるため、異なるビン幅を試すべきだと注意している[4]。

カテゴリ別に分布を重ねる場合は`hue`を使う。

```python
sns.histplot(
    data=df,
    x="price",
    hue="category",
    element="step",
    stat="density",
    common_norm=False,
)
```

カテゴリごとのサンプル数が大きく違うとき、単純なcountでは「多いカテゴリが高く見える」だけになる。形を比べたいなら`stat="density"`や`common_norm=False`を使い、件数を比べたいのか分布形状を比べたいのかを分ける。

### 2. 箱ひげ図でカテゴリごとの分布を比較する

`boxplot()`は、カテゴリごとに数値分布を要約する。公式APIは、箱が四分位を示し、ひげが四分位範囲に基づく範囲を示し、それより極端な点が外れ値候補として描かれると説明している[5]。

```python
sns.boxplot(data=df, x="category", y="price")
plt.xticks(rotation=45)
plt.show()
```

見る点は、中央値、四分位範囲、ひげの長さ、外れ値候補、カテゴリ間のばらつきである。`hue`で第2カテゴリを重ねると、同じカテゴリ内の差も見られる。

```python
sns.boxplot(data=df, x="category", y="price", hue="region")
```

箱ひげ図の弱点は、観測数が少ないカテゴリでもそれらしい箱が出ること、分布が二山でも箱だけでは見えにくいことである。点を重ねたいときは`stripplot()`や`swarmplot()`を併用し、全観測を見せる。

```python
ax = sns.boxplot(data=df, x="category", y="price", color="0.9")
sns.stripplot(data=df, x="category", y="price", size=3, alpha=0.5, ax=ax)
```

### 3. 散布図で2変数の関係を見る

`scatterplot()`は、2つの数値変数の関係を見る基本形である。公式APIは、`x`と`y`の関係を、`hue`、`size`、`style`によってデータのサブセット別に表示できると説明している[6]。

```python
sns.scatterplot(data=df, x="ad_spend", y="sales")
```

見る点は、直線的な関係、非線形、クラスタ、外れ点、分散が大きくなる領域である。カテゴリ差を見たい場合は`hue`、同じ変数を色とマーカーで冗長に表したい場合は`hue`と`style`を同時に使う。

```python
sns.scatterplot(
    data=df,
    x="ad_spend",
    y="sales",
    hue="channel",
    style="channel",
)
```

ただし、`hue`、`style`、`size`をすべて使うと読みにくくなりやすい。公式APIも、3種類の視覚的意味づけを同時に使えるが、解釈が難しくなり効果的でないことがあると注意している[6]。探索段階では、1枚の図に詰め込むより、`col`や`row`で分けるほうが読みやすいことが多い。

### 4. heatmapで相関行列や集計表を見る

`heatmap()`は、2次元の矩形データを色付き行列として描く。公式APIは、pandas DataFrameを渡すと行・列ラベルが軸ラベルに使われ、`annot`でセル値を表示し、`center`や`cmap`で色づけを調整できると説明している[7]。

相関行列を見る例は次である。pandasの`DataFrame.corr()`は、列間のペアワイズ相関を計算し、Pearson、Kendall、Spearmanなどを選べる[9]。

```python
corr = df[["age", "income", "score", "purchase_amount"]].corr(method="pearson")
sns.heatmap(corr, annot=True, cmap="vlag", center=0, vmin=-1, vmax=1)
```

相関heatmapでは、次を分けて読む。

- 絶対値が大きい組み合わせはどこか。
- 正の相関と負の相関が混在しているか。
- 同じ意味を測っている列が重複していないか。
- 欠損や外れ値が相関を歪めていないか。

集計表をheatmapにする場合は、カテゴリ2軸で値を集約してから渡す。

```python
table = df.pivot_table(
    values="sales",
    index="region",
    columns="category",
    aggfunc="mean",
)
sns.heatmap(table, annot=True, fmt=".0f", cmap="crest")
```

heatmapの色選びは重要である。Matplotlib公式ドキュメントは、多くの用途では知覚的に均一なカラーマップが有効であり、値が中心から正負に逸脱するデータでは発散型カラーマップが向くと説明している[10]。相関係数のように0を中心に正負がある場合は`center=0`と発散型、売上や件数のように小から大へ連続する場合は順次型を選ぶ。

### 5. catplotでカテゴリ比較をファセット化する

`catplot()`は、カテゴリ軸を含むプロットのfigure-levelインターフェイスである。公式APIは、`kind`で`strip`、`swarm`、`box`、`violin`、`boxen`、`point`、`bar`、`count`を選び、`row`や`col`でファセットを作れると説明している[8]。

```python
sns.catplot(
    data=df,
    x="category",
    y="price",
    hue="region",
    kind="box",
    height=4,
    aspect=1.4,
)
```

カテゴリプロットでは、何を比較したいかで`kind`を選ぶ。

| `kind` | 使いどころ | 注意 |
|---|---|---|
| `"strip"` | 全観測をざっと見る | 点が重なるので`jitter`や透明度を使う |
| `"swarm"` | 点を重ねず全観測を見る | データが多いと重くなりやすい |
| `"box"` | 分布要約を比較する | 分布形状や件数は隠れる |
| `"violin"` | 分布形状を比較する | サンプル数が少ないと滑らかさに注意 |
| `"bar"` | 平均などの推定値を見る | 分布全体を隠すのでEDAでは単独使用を避ける |
| `"count"` | カテゴリ件数を見る | 数値変数の分布比較ではない |

複数条件で比較するなら`col`や`row`を使う。

```python
sns.catplot(
    data=df,
    x="category",
    y="price",
    col="region",
    kind="box",
    col_wrap=3,
    sharey=True,
)
```

`catplot()`は`FacetGrid`を返すため、軸ラベルやタイトルは戻り値に対して設定する。

```python
g = sns.catplot(data=df, x="category", y="price", kind="box", col="region")
g.set_axis_labels("カテゴリ", "価格")
g.set_titles("{col_name}")
```

### 6. EDAの作業順

実務では、次の順で見ると抜け漏れが少ない。

1. `df.info()`で型、欠損、行数を確認する。
2. `df.describe()`で数値列の範囲、平均、四分位を確認する。
3. `histplot()`で主要な数値列の分布を見る。
4. `boxplot()`または`catplot(kind="box")`でカテゴリ差を見る。
5. `scatterplot()`で主要な2変数関係を見る。
6. `corr()`と`heatmap()`で数値列同士の相関を確認する。
7. 気になった差を`hue`、`row`、`col`で分割して再確認する。

EDAでは、きれいな図を一回で作るより、問いを小さく分けて描き直すほうが重要である。たとえば「売上が高いカテゴリは何か」だけでなく、「売上の分布が広いカテゴリは何か」「外れ値候補は特定地域に偏るか」「カテゴリ差はサンプル数の差で説明できないか」を別々に見る。

## 信頼できるソースの読み方

seabornはライブラリなので、APIの引数、戻り値、バージョン差は公式ドキュメントを優先する。`histplot()`、`boxplot()`、`scatterplot()`、`heatmap()`、`catplot()`は、それぞれ引数の意味と注意点が公式APIにまとまっている[4][5][6][7][8]。

論文は、seabornの設計意図や引用情報を確認するのに向く。WaskomのJOSS論文は、seabornがmatplotlib上の高水準インターフェイスであり、pandasデータ構造と統合され、EDAとプロトタイピングを支援するという位置づけを確認する根拠になる[1]。

pandasの処理を前提にする部分はpandas公式APIを確認する。特に相関heatmapでは、`DataFrame.corr()`がどの相関係数を計算し、欠損をどう扱うかを確認する必要がある[9]。

色については、seabornだけでなくMatplotlibのカラーマップ解説を読む。heatmapは色の解釈が分析結果に直結するため、順次型、発散型、知覚的均一性の考え方を確認する[10]。

## 日本語ソースで確認した点

日本語では、seaborn 0.13.2の日本語翻訳ドキュメントで、seabornがmatplotlibに基づくPythonデータ可視化ライブラリであり、統計グラフを描く高水準インターフェイスを提供するという説明、および`catplot()`でカテゴリデータの可視化を扱う流れを確認した[10]。ただし、最終的なAPI仕様判断は英語版公式ドキュメントを優先した。

また、日本語版Matplotlib翻訳で、カラーマップ選択において知覚的に均一なカラーマップ、順次型、発散型といった分類が説明されていることを確認した[10]。heatmapの色選択を日本語で復習する補助資料として有用だが、参照元としては英語版Matplotlib公式ドキュメントも併読する。

## 限界と未解決問題

このノートはEDAの入口に絞っている。回帰線を重ねる`regplot()`、全変数ペアを見る`pairplot()`、周辺分布付きの`jointplot()`、時系列可視化、欠損可視化専用ツール、統計的検定、因果推論、機械学習の特徴量診断までは扱わない。

また、可視化は仮説生成の道具であり、図だけで因果関係は言えない。散布図に関係が見えても、共通原因、サンプル選択、測定方法、外れ値、カテゴリ構成の違いで説明される可能性がある。EDAで見つけたパターンは、データ定義、集計単位、再現性、統計モデルで後から検証する必要がある。

seabornやpandasはバージョンで引数や既定値が変わる。この記事では2026-04-30時点で確認したseaborn 0.13.2およびpandas公式ドキュメントを基準にした。実務では、`sns.__version__`、`pd.__version__`を確認し、手元のバージョンに対応する公式ドキュメントを見る。

## 次に学ぶべき概念

- matplotlibのFigureとAxes
- pandasの欠損値処理
- pandasのgroupbyとpivot_table
- pandasのカテゴリ型
- 相関係数と疑似相関
- 外れ値検出の基礎
- カラーマップと色覚多様性
- pairplotとjointplot
- 回帰可視化
- 可視化から統計的検証へ進む手順

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]

今後の作成候補:

- データ分析サブMOC
- seabornで探索的可視化の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/seabornで探索的可視化.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] Waskom, M. L. (2021). "seaborn: statistical data visualization." Journal of Open Source Software, 6(60), 3021. https://doi.org/10.21105/joss.03021

[2] Michael Waskom and seaborn development team. "Overview of seaborn plotting functions." seaborn 0.13.2 documentation. https://seaborn.pydata.org/tutorial/function_overview.html

[3] Michael Waskom and seaborn development team. "Data structures accepted by seaborn." seaborn 0.13.2 documentation. https://seaborn.pydata.org/tutorial/data_structure.html

[4] Michael Waskom and seaborn development team. "seaborn.histplot." seaborn 0.13.2 documentation. https://seaborn.pydata.org/generated/seaborn.histplot.html

[5] Michael Waskom and seaborn development team. "seaborn.boxplot." seaborn 0.13.2 documentation. https://seaborn.pydata.org/generated/seaborn.boxplot.html

[6] Michael Waskom and seaborn development team. "seaborn.scatterplot." seaborn 0.13.2 documentation. https://seaborn.pydata.org/generated/seaborn.scatterplot.html

[7] Michael Waskom and seaborn development team. "seaborn.heatmap." seaborn 0.13.2 documentation. https://seaborn.pydata.org/generated/seaborn.heatmap.html

[8] Michael Waskom and seaborn development team. "seaborn.catplot." seaborn 0.13.2 documentation. https://seaborn.pydata.org/generated/seaborn.catplot.html

[9] pandas development team. "pandas.DataFrame.corr." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html

[10] Matplotlib development team. "Choosing Colormaps in Matplotlib." Matplotlib documentation. https://matplotlib.org/stable/users/explain/colors/colormaps.html / Michael Waskom and seaborn development team / dokyumento.jp. "seaborn: 統計データの可視化." seaborn 0.13.2 日本語ドキュメント. https://seaborn.dokyumento.jp/ / Matplotlib development team / jp.matplotlib.net. "Matplotlib でカラーマップを選択する." Matplotlib 日本語ドキュメント. https://jp.matplotlib.net/stable/tutorials/colors/colormaps.html

## 更新ログ

- 2026-04-30: 初版作成。seaborn公式ドキュメント、JOSS論文、pandas相関API、Matplotlibカラーマップ解説、日本語翻訳ドキュメントを確認し、ヒストグラム、箱ひげ図、散布図、heatmap、カテゴリプロットによるEDA手順を整理した。
