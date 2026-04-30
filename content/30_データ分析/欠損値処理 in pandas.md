---
title: "欠損値処理 in pandas"
description: "pandasで欠損値を検出・集計・削除・補完し、欠損フラグと型変換の注意点まで整理する。"
aliases:
  - "pandas 欠損値処理"
  - "isna fillna dropna"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/pandas
research_question: "pandasでisna、fillna、dropna、欠損フラグ、型変換をどう使い分け、どこに注意すればよいか。"
source_policy: "pandas公式ドキュメントを一次情報とし、機械学習用の欠損フラグはscikit-learn公式、欠損データ一般の統計的注意は査読論文、日本語確認はPyQなどの教育資料で補う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 欠損値処理 in pandas

## このノートの問い

pandasでデータを読み込んだあと、`isna()`で欠損を見つけ、`fillna()`で埋め、`dropna()`で除外し、必要なら欠損フラグを残すにはどう考えればよいか。特に、`NaN`、`None`、`pd.NA`、`NaT`の違い、整数列や文字列列の型変換、機械学習前処理での注意を整理する。

## 先に要点

- pandasでは、欠損値は列の型に応じて`numpy.nan`、`None`、`pd.NA`、`NaT`などで表される。欠損判定は値そのものとの比較ではなく、`isna()` / `notna()`を使うのが基本である[1][2]。
- `isna()`は元データと同じ形の真偽値マスクを返す。欠損数の集計は`df.isna().sum()`、欠損率は`df.isna().mean()`で確認しやすい[2]。
- `dropna()`は欠損を含む行・列を削除する。`how`、`thresh`、`subset`を指定しないまま使うと、必要な行まで消すことがある[3]。
- `fillna()`はスカラー、列ごとの辞書、Series、DataFrameで欠損を埋められる。補完値は「未知を何に置き換えるか」という分析上の仮定なので、平均値や0を機械的に入れない[4][9]。
- 欠損していた事実自体が意味を持つ場合は、補完前に`df["列名_missing"] = df["列名"].isna()`のような欠損フラグを残す。scikit-learnでも`MissingIndicator`や`SimpleImputer(add_indicator=True)`がこの発想をサポートしている[7]。
- 整数列に欠損が混ざると従来のNumPy整数型では表せず、`float64`化することがある。ID、コード、件数の列では、必要に応じてpandasのnullable dtypeである`Int64`や`convert_dtypes()`を検討する[1][5][6]。

## 背景

現実の表データでは、未入力、測定不能、システム連携の失敗、対象外、集計単位の不一致などにより欠損が発生する。pandasは欠損値を柔軟に扱うため、数値、文字列、日時、nullable dtypeごとに異なる欠損表現を持つ[1]。そのため、`x == np.nan`のような比較で判定するより、pandasが用意する欠損判定APIを使う方が安全である[2]。

欠損値処理は単なる「空欄を消す作業」ではない。Rubinの欠損データ研究では、欠損がどのような過程で生じたかを無視できる条件が議論されており、欠損の発生メカニズムは推定や解釈に影響する[8]。実務のpandas処理でも、削除・補完・フラグ化のどれを選ぶかは、データ生成過程の仮定とセットで決める必要がある。

## 基本概念

### pandasで欠損とみなされる値

pandasの欠損表現は一つではない。代表例は次の通りである[1]。

| 表現 | 主な場面 | 注意 |
|---|---|---|
| `np.nan` | NumPy由来の浮動小数、従来型の欠損 | 浮動小数なので整数列を`float64`化しやすい |
| `None` | Pythonオブジェクト列 | `object` dtypeになりやすい |
| `pd.NA` | nullable integer/string/booleanなど | 真偽値として直接評価すると曖昧になる場合がある |
| `NaT` | 日時・時間差 | datetime系の欠損 |

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "user_id": [101, 102, None],
    "age": [20, np.nan, 31],
    "joined_at": [pd.Timestamp("2026-01-01"), pd.NaT, pd.Timestamp("2026-02-01")],
    "memo": ["ok", None, ""],
})

df.isna()
```

空文字列`""`は、通常は欠損ではなく「長さ0の文字列」として扱われる。`isna()`は`None`や`NaN`などを欠損として検出するが、空文字列は`False`になる[2]。CSV読み込み時に空文字列も欠損扱いしたい場合は、`read_csv()`の`na_values`や`keep_default_na`の設計を確認する必要がある。

### 欠損を数える

欠損処理の前に、どの列にどれだけ欠損があるかを確認する。

```python
missing_summary = pd.DataFrame({
    "missing_count": df.isna().sum(),
    "missing_rate": df.isna().mean(),
    "dtype": df.dtypes,
})

missing_summary.sort_values("missing_rate", ascending=False)
```

`isna().sum()`は、`True`を1、`False`を0として列ごとの欠損数を集計する。`isna().mean()`は欠損率を返すので、削除・補完・調査対象の優先順位を決める入口になる。

## 主要論点

### 1. `isna()`で検出し、マスクとして使う

`DataFrame.isna()`や`Series.isna()`は、入力と同じ形の真偽値を返す[2]。このマスクは集計にも抽出にも使える。

```python
# ageが欠損している行だけを見る
df[df["age"].isna()]

# ageが欠損していない行だけを見る
df[df["age"].notna()]
```

`isnull()`は`isna()`の別名として使えるが、`dropna()`や`fillna()`と語感をそろえるなら`isna()` / `notna()`を優先すると読みやすい。

### 2. `dropna()`は削除条件を明示する

`dropna()`は欠損を含む行または列を削除する。デフォルトでは`axis=0`、`how="any"`相当なので、1つでも欠損がある行が落ちる[3]。

```python
# 1つでも欠損がある行を落とす
df.dropna()

# すべて欠損の行だけ落とす
df.dropna(how="all")

# ageとjoined_atがそろっている行だけ残す
df.dropna(subset=["age", "joined_at"])

# 少なくとも3列が非欠損の行だけ残す
df.dropna(thresh=3)
```

削除は単純で強力だが、欠損が特定のユーザー層、期間、カテゴリに偏っている場合、分析対象の分布を変える。まず欠損の偏りを見てから削除する。

### 3. `fillna()`は列の意味ごとに値を決める

`fillna()`は欠損を別の値で置き換える。全列同じ値で埋めるより、列の意味に応じて辞書で指定する方が安全なことが多い[4]。

```python
filled = df.fillna({
    "age": df["age"].median(),
    "memo": "未記入",
})
```

時系列では直前値で埋める`ffill()`、直後値で埋める`bfill()`が使える。ただし、直前値補完は「次の観測まで状態が変わらない」という仮定を置く。価格、在庫、センサー値などでは妥当な場合がある一方、イベント発生やカテゴリ変更では不適切な場合がある。

```python
df["age_filled"] = df["age"].fillna(df["age"].median())
```

平均値や中央値の補完は便利だが、分散や相関を弱めることがある。日本語のPyQ資料でも、平均値代替はそれらしく見えても正しい値とは限らず、変動率などを小さく見せる可能性があると注意している[9]。

### 4. 欠損フラグを補完前に残す

欠損していた事実自体が意味を持つ場合がある。たとえば「電話番号が未入力」「アンケートに未回答」「測定機器が反応しなかった」という情報は、単に値がない以上の意味を持つことがある。

```python
df["age_missing"] = df["age"].isna()
df["age"] = df["age"].fillna(df["age"].median())
```

機械学習パイプラインでは、scikit-learnの`MissingIndicator`が欠損位置を真偽値特徴量に変換し、`SimpleImputer(add_indicator=True)`は補完結果に欠損インジケータを追加できる[7]。pandasだけで前処理する場合も、同じ考え方で「補完済みの値」と「もともと欠損だったか」を分けて残すと、後から検証しやすい。

### 5. 型変換の注意

#### 整数列

従来のNumPy整数型は欠損を表せないため、整数列に`NaN`が混ざると`float64`になりやすい[5]。

```python
s = pd.Series([1, 2, None])
print(s.dtype)  # float64になりやすい

s_nullable = pd.Series([1, 2, None], dtype="Int64")
print(s_nullable.dtype)  # Int64
```

IDやコードの列が`101.0`のように表示されると、あとで文字列結合やCSV出力で問題になる。欠損を許す整数として扱いたいなら、`Int64`のような大文字Iのnullable integer dtypeを使う[5]。

#### 文字列列

文字列列は、古い書き方では`object` dtypeになりやすい。欠損を`pd.NA`で扱いたい場合は、`string` dtypeや`convert_dtypes()`を検討する[6]。

```python
df2 = df.convert_dtypes()
df2.dtypes
```

`convert_dtypes()`は、列を`pd.NA`をサポートするdtypeへ変換しようとする[6]。ただし、既存コードや外部ライブラリがNumPy dtype前提の場合は挙動差が出ることがあるため、変換後に`dtypes`と代表値を確認する。

#### 数値変換

文字列から数値へ変換するときは、`pd.to_numeric()`が使える。`errors="coerce"`を指定すると、変換できない値は`NaN`になる[10]。

```python
raw = pd.Series(["10", "20", "不明", None])
num = pd.to_numeric(raw, errors="coerce")
```

これは便利だが、「不明」「未回答」「対象外」など意味の違う値がすべて同じ欠損に潰れる。必要なら変換前に元の値や理由フラグを残す。

## 信頼できるソースの読み方

pandasのAPI仕様はバージョンで変わるため、最優先は利用中バージョンに対応するpandas公式ドキュメントである。特に`fillna()`、`dropna()`、`convert_dtypes()`、`to_numeric()`は引数や非推奨項目が変わることがあるので、ブログ記事ではなく公式APIリファレンスを確認する[3][4][6][10]。

欠損フラグを機械学習特徴量として扱う話は、pandasよりscikit-learnの`MissingIndicator`、`SimpleImputer(add_indicator=True)`の公式説明が一次情報として使いやすい[7]。欠損補完の統計的な妥当性は、pandasの操作方法だけでは判断できないため、Rubinの欠損データ論や欠損データレビューを背景知識として参照する[8]。

日本語記事は、用語確認や初学者向けの説明には有用だが、pandasの最新API仕様の根拠としては公式英語ドキュメントを優先する。日本語資料を使う場合も、掲載日、対象バージョン、公式ドキュメントへの参照有無を確認する。

## 日本語ソースで確認した点

PyQの日本語資料で、欠損値は欠測値とも呼ばれ、判定には`isna` / `isnull`、削除には`dropna`、補完には`fillna`が使えることを確認した[9]。同資料では、欠損値を平均値で代替すると見かけ上もっともらしくなる一方、正しい値とは限らず、変動率などの分析結果を小さく見せる可能性がある点も説明されている[9]。

日本語での手順理解には有用だが、`pd.NA`、nullable dtype、`convert_dtypes()`、`fillna()`の最新シグネチャなどはpandas公式英語ドキュメントを一次情報として確認した。

## 限界と未解決問題

このノートはpandasでの実務的な前処理を扱うもので、統計的に最適な欠損補完法を網羅するものではない。多重代入、最尤法、欠損メカニズムの検定、MNARへの対応は別途学ぶ必要がある。

また、欠損を`0`、平均、中央値、最頻値、直前値で埋めることは、すべて分析上の仮定を置く操作である。補完後のデータだけを保存すると、あとで欠損だった事実を復元できない。重要な分析では、元データ、欠損フラグ、補完済みデータを分けて管理する。

pandas 3系では欠損値や文字列dtypeまわりの挙動が過去バージョンと異なる場合がある。記事や既存コードを読むときは、対象のpandasバージョンを確認する。

## 次に学ぶべき概念

- pandasの`DataFrame`と`Series`
- `read_csv()`の`na_values`、`keep_default_na`、`dtype`
- nullable dtype: `Int64`、`Float64`、`boolean`、`string`
- `convert_dtypes()`と`astype()`の違い
- `pd.NA`、`np.nan`、`None`、`NaT`の違い
- 欠損メカニズム: MCAR、MAR、MNAR
- 平均値補完、中央値補完、最頻値補完
- scikit-learnの`SimpleImputer`と`MissingIndicator`
- 前処理パイプラインとデータリーク
- 補完前後の分布確認

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]

今後の作成候補:

- データ分析サブMOC
- 欠損値処理 in pandasの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/欠損値処理 in pandas.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "Working with missing data." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/missing_data.html

[2] pandas development team. "pandas.DataFrame.isna." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isna.html

[3] pandas development team. "pandas.DataFrame.dropna." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html

[4] pandas development team. "pandas.DataFrame.fillna." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.fillna.html

[5] pandas development team. "Nullable integer data type." pandas documentation. https://pandas.pydata.org/docs/user_guide/integer_na.html

[6] pandas development team. "pandas.DataFrame.convert_dtypes." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.convert_dtypes.html

[7] scikit-learn developers. "7.4. Imputation of missing values." scikit-learn User Guide. https://scikit-learn.org/stable/modules/impute.html

[8] Rubin, D. B. (1976). "Inference and missing data." Biometrika, 63(3), 581-592. DOI: https://doi.org/10.1093/biomet/63.3.581

[9] BeProud Inc. "欠損値の処理." Pythonオンライン学習サービス PyQ ドキュメント. https://docs.pyq.jp/python/pydata/nan.html

[10] pandas development team. "pandas.to_numeric." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html

## 更新ログ

- 2026-04-30: 初版作成。`isna()`、`fillna()`、`dropna()`、欠損フラグ、型変換の注意、既存ノートへのリンク、MOC更新候補を整理。
