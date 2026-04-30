---
title: "DataFrameの基本操作"
description: "pandas DataFrameのhead、info、describe、列選択、行選択、代入、copyの注意点を、公式ドキュメント中心に整理する。"
aliases:
  - "DataFrame基本操作"
  - "pandas DataFrameの基本操作"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/pandas
research_question: "pandas DataFrameでhead、info、describe、列選択、行選択、代入、copyをどう使い分け、copy/viewやCopy-on-Writeの注意をどう理解すればよいか。"
source_policy: "pandas公式APIリファレンス、User Guide、Copy-on-Write設計文書、pandas原論文・ソフトウェアDOIを一次情報として優先し、日本語資料は公式翻訳または信頼できる教育資料として補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# DataFrameの基本操作

## このノートの問い

pandasの`DataFrame`を使い始めたとき、最初に覚えるべき確認操作と選択操作は何か。具体的には、`head()`、`info()`、`describe()`、列選択、行選択、値の代入、`copy()`の注意点を、実務で迷いにくい形に整理する。

## 先に要点

- `DataFrame`は、行・列ラベルを持つ2次元の表形式データ構造で、pandasの中心的なデータ構造である[1]。
- 最初に見るべき情報は、`head()`で先頭行、`info()`で列名・欠損でない値の数・型・メモリ使用量、`describe()`で要約統計を確認する流れである[2][3][4]。
- 列選択は、1列なら`df["列名"]`、複数列なら`df[["列A", "列B"]]`を基本にする。行・列を同時に選ぶときは、ラベルなら`loc`、位置番号なら`iloc`を使う[5][6]。
- `loc`のラベルスライスは通常のPythonスライスと異なり、開始ラベルと終了ラベルの両方を含む[5]。`iloc`はPythonの通常の位置スライスと同じく、終了位置を含まない[6]。
- 代入は、`df.loc[条件, "列"] = 値`のように「元のDataFrameに対して一度で指定する」のが基本である。`df[df["A"] > 0]["B"] = 値`のような連鎖的な選択と代入は避ける[7]。
- `copy()`は「独立して編集したいデータ」を明示するために使う。pandas 3.0以降はCopy-on-Writeが標準になり、浅いコピーの挙動も以前と変わっているため、古い記事のcopy/view説明をそのまま信じない[8][9]。

## 背景

pandasは、ラベル付き・異種型の表データを扱うために設計されたPythonライブラリである。公式ドキュメントは、`DataFrame`を「2次元で、サイズ変更可能で、潜在的に異種型の表形式データ」と説明し、行と列の両方にラベルを持つデータ構造として位置づけている[1]。Wes McKinneyの2010年の論文でも、統計・金融・社会科学などでよく現れる表形式データを扱うためのデータ構造としてpandasが説明されている[10]。

初学者がつまずきやすい点は、`DataFrame`を「Excelの表」のように見ながらも、実際にはインデックス、列ラベル、欠損値、型、copy/view、Copy-on-Writeといったプログラム上の規則に従って動くことである。したがって、最初は「見る」「選ぶ」「更新する」「コピーする」を別々の操作として覚えると混乱しにくい。

## 基本概念

### head

`df.head()`は先頭5行を返す。`df.head(10)`なら先頭10行、`df.head(0)`なら空の同型オブジェクト、`df.head(-3)`なら末尾3行を除いた行を返す[2]。

```python
df.head()
df.head(10)
```

使いどころは、読み込んだデータが想定どおりの列名・値・型らしき形になっているかを最初に目視する場面である。すべてを表示するための関数ではなく、入口の確認用と考える。

### info

`df.info()`は、DataFrameの簡潔な要約を表示する。公式APIでは、インデックスの型、列、欠損でない値、メモリ使用量などを含む情報を出すメソッドとして説明されている[3]。

```python
df.info()
```

特に見る点は次の4つである。

- 行数と列数
- 列名
- `Non-Null Count`
- `Dtype`

たとえば、数値として扱いたい列が`object`になっていれば、読み込み時に文字列が混ざった、カンマ入り数値になっている、欠損表現が統一されていない、といった原因を疑う。

### describe

`df.describe()`は要約統計を生成する。公式APIでは、中心傾向、散らばり、分布形状を要約する統計を出し、`NaN`を除外して計算すると説明されている[4]。デフォルトでは数値列を中心に、`count`、`mean`、`std`、`min`、四分位点、`max`などを確認できる。

```python
df.describe()
df.describe(include="all")
```

`include="all"`を使うと、文字列・カテゴリ的な列も含めた要約を見やすい。数値列だけを見て「全体を理解した」と思わないことが重要である。

### 列選択

列は名前で選ぶ。

```python
df["price"]                  # 1列。Seriesが返る
df[["price", "quantity"]]    # 複数列。DataFrameが返る
```

1列選択と複数列選択では返る型が違う。`df["price"]`は`Series`、`df[["price"]]`は1列の`DataFrame`である。この違いは、後続のメソッド、代入、表示、機械学習ライブラリへの入力で効いてくる。

### 行選択

ラベルで選ぶなら`loc`、整数位置で選ぶなら`iloc`を使う。公式APIでは、`loc`はラベルまたは真偽値配列による行・列選択、`iloc`は整数位置による選択として説明されている[5][6]。

```python
df.loc[0, "price"]        # インデックスラベル0、列price
df.loc[:, "price"]        # 全行、price列
df.loc[df["price"] > 0]   # 条件を満たす行

df.iloc[0]                # 先頭行
df.iloc[0:5, 0:2]         # 先頭5行、先頭2列
```

注意点は、`loc`のスライスである。`df.loc["a":"c"]`のようなラベルスライスでは、終了ラベル`"c"`も含まれる[5]。一方、`df.iloc[0:3]`はPythonの通常のスライスと同じく、位置3を含まない[6]。

### 代入

新しい列は、列名を指定して代入できる。

```python
df["total"] = df["price"] * df["quantity"]
```

条件付きで値を更新する場合は、`loc`で行と列を同時に指定する。

```python
df.loc[df["price"] < 0, "price"] = 0
```

避けたいのは、次のような連鎖代入である。

```python
df[df["price"] < 0]["price"] = 0  # 避ける
```

pandasのCopy-on-Write設計文書は、任意のインデックス操作や新しいDataFrame/Seriesを返すメソッドの結果は、ユーザーAPI上はコピーのように振る舞う、と整理している[9]。したがって、元の`df`を変更したいなら、元の`df`に対して`loc`などで直接代入する、と覚えるのがよい。

### copy

`df.copy()`は、データとインデックスのコピーを作る。公式APIでは、`deep=True`がデフォルトで、コピー側の変更は元のオブジェクトに反映されないと説明されている[8]。

```python
subset = df.loc[df["price"] > 0, ["price", "quantity"]].copy()
subset["total"] = subset["price"] * subset["quantity"]
```

`copy()`を使う典型例は、「抽出したデータを、元のDataFrameとは別物として加工したい」ときである。pandas 3.0以降はCopy-on-Writeが標準になり、`deep=False`の浅いコピーでも、元とコピーの片方を変更したときにデータ整合性を保つため遅延コピーが使われる[8]。そのため、古いpandasを前提にした「この操作はviewだから元も変わる」「この操作はcopyだから変わらない」という説明は、バージョンを確認して読む必要がある。

## 主要論点

### 確立している点

`head()`、`info()`、`describe()`は、読み込んだDataFrameを最初に点検するための標準的な入口である[2][3][4]。特に`info()`で列名・欠損・型を確認し、`describe()`で数値範囲や外れ値らしき値を確認すると、後続の分析ミスを減らせる。

選択では、`loc`と`iloc`の役割分担が明確である。ラベルで選ぶなら`loc`、位置で選ぶなら`iloc`であり、`loc`のラベルスライスは終端を含む点が重要である[5][6]。

### 有効な実務ルール

元データを更新したいときは、`df.loc[行条件, 列名] = 値`の形を基本形にする。列を作るときは`df["new_col"] = ...`、抽出結果を独立して加工したいときは`.copy()`を付ける。この3つを使い分けるだけで、多くの初学者向けのDataFrame操作は安定する。

```python
# 列を作る
df["amount"] = df["price"] * df["quantity"]

# 条件付きで更新する
df.loc[df["amount"].isna(), "amount"] = 0

# 抽出結果を別物として加工する
positive = df.loc[df["amount"] > 0, ["amount"]].copy()
```

### 議論中・版差に注意する点

copy/viewの説明はpandasの版差に強く依存する。PDEP-7は、ユーザーAPIとしてはインデックス操作の結果をコピーのように扱い、内部実装ではCopy-on-Writeで効率を保つ、という方向を示している[9]。pandas 3.0.2の`DataFrame.copy` APIも、3.0以前の浅いコピー挙動が異なっていたことを明記している[8]。したがって、Web記事や古いStack Overflow回答を読むときは、対象pandasバージョンを確認する。

## 信頼できるソースの読み方

この分野では、pandas公式APIリファレンスを最優先に読む。`DataFrame.head`、`DataFrame.info`、`DataFrame.describe`、`DataFrame.loc`、`DataFrame.iloc`、`DataFrame.copy`のように、メソッドごとに仕様が書かれているため、細かい引数や戻り値の確認に向いている[2][3][4][5][6][8]。

一方、copy/viewやCopy-on-Writeのように設計思想と移行の背景が関わる話題は、通常のAPIページだけでは足りない。PDEP-7やCopy-on-Write User Guideのような設計・ユーザーガイド系資料を併読する必要がある[9]。

論文やDOI付きソフトウェア記録は、pandasの位置づけや引用情報を確認するのに向く。日常的な使い方の細部は、論文より公式ドキュメントを優先する。

## 日本語ソースで確認した点

日本語では、pandasの日本語翻訳ドキュメントで、pandasがラベル付き・表形式データを扱う高水準のデータ構造を提供するライブラリである点を確認した[11]。ただし、版が英語公式の最新版と一致しない場合があるため、本文の仕様判断は英語公式APIリファレンスを優先した。

また、PyQのpandas基礎資料で、`loc`と`iloc`がDataFrameやSeriesの参照・更新の基本機能として説明されていることを確認した[12]。これは学習者向けの日本語補助資料として有用だが、細かい仕様や版差の根拠には公式ドキュメントを使う。

## 限界と未解決問題

このノートは、DataFrameを初めて扱う人が日常操作で迷いやすい範囲に絞っている。`groupby`、`merge`、欠損値処理、型変換、時系列、カテゴリ型、MultiIndex、入出力、性能最適化までは扱わない。

また、copy/viewやCopy-on-Writeの内部実装はpandasの版で変わる。ここでは2026年4月30日に確認したpandas 3.0.2公式ドキュメントを基準にした。実際のプロジェクトでは、`pd.__version__`で利用中のpandasバージョンを確認してから、対応する公式ドキュメントを読む。

## 次に学ぶべき概念

- SeriesとDataFrameの違い
- Indexと列ラベル
- 欠損値：`NaN`、`pd.NA`、`isna()`
- データ型：`dtype`、`astype()`、`convert_dtypes()`
- ブールインデックス
- `assign()`による列追加
- `query()`による条件抽出
- `sort_values()`と`sort_index()`
- `groupby()`による集計
- `merge()`と`join()`
- `read_csv()`と`to_csv()`
- Copy-on-Write

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]
- [[pandasの全体像]]

今後の作成候補:

- データ分析サブMOC
- DataFrameの基本操作の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/DataFrameの基本操作.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "pandas.DataFrame." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html

[2] pandas development team. "pandas.DataFrame.head." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.head.html

[3] pandas development team. "pandas.DataFrame.info." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.info.html

[4] pandas development team. "pandas.DataFrame.describe." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html

[5] pandas development team. "pandas.DataFrame.loc." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html

[6] pandas development team. "pandas.DataFrame.iloc." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.iloc.html

[7] pandas development team. "Indexing and selecting data." pandas User Guide. https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html

[8] pandas development team. "pandas.DataFrame.copy." pandas 3.0.2 documentation. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.copy.html

[9] Van den Bossche, Joris. "PDEP-7: Consistent copy/view semantics in pandas with Copy-on-Write." pandas development documents. https://pandas.pydata.org/pdeps/0007-copy-on-write.html

[10] McKinney, Wes. (2010). "Data Structures for Statistical Computing in Python." Proceedings of the 9th Python in Science Conference. https://doi.org/10.25080/Majora-92bf1922-00a

[11] pandas日本語翻訳. "パッケージ概要." pandas 2.3.0 ドキュメント. https://pandas.dokyumento.jp/docs/getting_started/overview.html

[12] PyQ. "pandasの基礎知識." PyQドキュメント. https://docs.pyq.jp/python/pydata/pandas/basics

## 更新ログ

- 2026-04-30: 初版作成。pandas公式APIリファレンス、PDEP-7、pandas論文、日本語翻訳・日本語学習資料を確認し、DataFrameの確認、選択、代入、copyの基本操作を整理した。
