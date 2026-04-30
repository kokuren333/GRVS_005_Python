---
title: "Seriesの基本操作"
description: "pandasのSeriesを1列データとして捉え、index、value_counts、map、applyの基本的な使い分けを整理する。"
aliases:
  - "pandas Series"
  - "Series 基本操作"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - pandas
created: "2026-04-30"
updated: "2026-04-30"
---

# Seriesの基本操作

## このノートの問い

pandasの`Series`は、表形式データの「1列」を取り出したときによく現れる基本単位である。このノートでは、`Series`を「値の並び」と「それぞれの値に付いた`index`」の組として捉え、`value_counts()`、`map()`、`apply()`をどの場面で使うかを整理する。

## 先に要点

- `Series`は1次元のラベル付き配列で、値そのものに加えて行ラベルである`index`を持つ[1][2]。
- `index`は単なる行番号ではなく、値と対応するラベルである。明示しない場合は`0, 1, 2, ...`の`RangeIndex`が使われる[1][2]。
- `value_counts()`は、`Series`内の値ごとの出現回数を返す。既定では多い順に並び、欠損値は数えない[3]。
- `map()`は、辞書・別の`Series`・関数を使って、各値を別の値に対応づける操作に向く[4]。
- `apply()`は、各値または`Series`全体に関数を適用するための汎用的な入口で、単純な値変換なら`map()`の方が意図を読み取りやすいことが多い[5]。
- Python組み込みの`map()`はイテレータを返す関数であり、pandasの`Series.map()`とは似た名前でも返り値・欠損値・index保持の扱いが異なる[4][6][7]。

## 背景

pandasを使うと、`DataFrame`の1列を取り出した結果は多くの場合`Series`になる。たとえば、アンケートの「年代」列、売上データの「商品カテゴリ」列、ログの「ステータスコード」列は、どれも1列データとして`Series`で扱える。

初心者が混乱しやすいのは、`Series`がPythonの`list`に似て見える一方で、実際には`index`を持つ点である。`list`は基本的に位置で値を扱うが、`Series`は位置だけでなくラベルでも値を扱う。さらに、`value_counts()`の結果もまた`Series`であり、そこでは「元の値」が`index`になり、「出現回数」が値になる。この構造を理解すると、集計結果を辞書のように読む理由もわかりやすくなる。

## 基本概念

### Seriesは「値」と「index」の組

`Series`は、pandas公式ドキュメントで1次元のラベル付き配列として説明されている[1][2]。最小例は次のように書ける。

```python
import pandas as pd

s = pd.Series(["apple", "banana", "apple"])
```

この場合、表示はおおむね次のようになる。

```text
0     apple
1    banana
2     apple
dtype: object
```

左側の`0, 1, 2`が`index`、右側の`apple`などが値である。`index`を自分で指定すると、行番号ではなく意味のあるラベルとして使える。

```python
s = pd.Series(
    ["apple", "banana", "apple"],
    index=["row_a", "row_b", "row_c"],
)
```

`Series`の`index`は重複していてもよいが、操作によっては重複indexを扱えない場合がある[1]。そのため、分析用のIDや時刻を`index`にする場合は、「このラベルは一意なのか」を意識しておく。

### value_counts

`value_counts()`は、値ごとの出現回数を数える。

```python
s = pd.Series(["apple", "banana", "apple", None])

s.value_counts()
```

結果は次のような`Series`になる。

```text
apple     2
banana    1
Name: count, dtype: int64
```

既定では、出現回数の多い順に並び、欠損値は除外される[3]。欠損値も含めたい場合は`dropna=False`を指定する。

```python
s.value_counts(dropna=False)
```

割合を見たいときは`normalize=True`を使う[3]。

```python
s.value_counts(normalize=True, dropna=False)
```

### map

`Series.map()`は、各値を別の値へ置き換える操作に向いている。典型例は、コード値を表示名に変換する処理である。

```python
codes = pd.Series(["A", "B", "A", "C"])
labels = {"A": "りんご", "B": "バナナ"}

codes.map(labels)
```

この場合、辞書にない`"C"`は欠損値になる[4]。

```text
0    りんご
1    バナナ
2    りんご
3     NaN
dtype: object
```

欠損値を関数に渡したくない場合は、`na_action="ignore"`を使える[4]。

```python
names = pd.Series(["alice", None, "bob"])
names.map(str.upper, na_action="ignore")
```

`map()`の結果は、呼び出し元と同じ`index`を持つ`Series`として返る[4]。この点が、Python組み込みの`map()`と大きく違う。Python組み込みの`map()`は、関数をイテラブルの各要素に適用するイテレータを返す[6][7]。

### apply

`Series.apply()`は、関数を`Series`の値へ適用するためのより汎用的なメソッドである[5]。

```python
scores = pd.Series([80, 65, 92])

def grade(x):
    if x >= 80:
        return "A"
    return "B"

scores.apply(grade)
```

`apply()`は、NumPyのufuncやPython関数を受け取れる[5]。ただし、単純な「値を対応表で置き換える」処理なら`map()`、複数条件や少し複雑な関数を使うなら`apply()`と考えると整理しやすい。

`apply()`に渡す関数が渡されたオブジェクトを変更するような処理は、予期しない挙動やエラーにつながるため、pandas公式ドキュメントではサポート対象外として注意されている[5]。値を変換したいときは、新しい`Series`を返す発想で書く。

## 主要論点

### 1列データとして見る

`Series`は「1列分のデータ」として読むと実務では理解しやすい。たとえば、次のような`Series`があるとする。

```python
status = pd.Series(["ok", "error", "ok", "pending", "error"])
```

この`Series`に対して、頻度を見るなら`value_counts()`、表示名へ変換するなら`map()`、条件に応じて新しい分類を作るなら`apply()`が候補になる。

```python
status.value_counts()

status.map({
    "ok": "成功",
    "error": "失敗",
    "pending": "保留",
})

status.apply(lambda x: "要確認" if x != "ok" else "確認不要")
```

### indexを失わないことの意味

`Series.map()`と`Series.apply()`はいずれも、多くの通常用途で元の`index`を保った結果を返す。これは、変換後の値を元の行に戻して考えられるという意味で重要である[4][5]。

```python
status = pd.Series(["ok", "error"], index=["log_001", "log_002"])
status.map({"ok": "成功", "error": "失敗"})
```

結果は次のように、`log_001`と`log_002`という対応を保つ。

```text
log_001    成功
log_002    失敗
dtype: object
```

一方、`value_counts()`は「元の各行」ではなく「値ごとの集計」に変わる。そのため、結果の`index`は元の行ラベルではなく、数え上げられた値になる[3]。

### mapとapplyの使い分け

`map()`は「1つの値を1つの値へ対応づける」意図が明確なときに向く。辞書での置換、コード値からラベルへの変換、簡単な文字列整形などである[4]。

`apply()`は、関数の中で条件分岐を使う、追加引数を渡す、戻り値の形が単純な置換より複雑になる、といった場面で使いやすい[5]。ただし、pandasにはベクトル化された文字列メソッド、算術演算、条件選択などもあるため、大量データではまず専用メソッドで書けないかを検討する。

## 信頼できるソースの読み方

このトピックでは、pandas公式ドキュメントを一次情報として優先する。`Series`、`value_counts()`、`map()`、`apply()`はライブラリAPIなので、ブログ記事よりも現行バージョンのAPIリファレンスとユーザーガイドを見るのが確実である。

注意点は、pandasのAPIがバージョンで変わることである。たとえば、`Series.apply()`の引数構成や`Series.map()`の実行エンジン関連の説明は近年のバージョンで更新されている[4][5]。古い日本語記事は概念理解には役立つが、引数や既定値の最終確認には公式APIリファレンスを使う。

## 日本語ソースで確認した点

Python組み込みの`map()`については、Python公式日本語ドキュメントで、関数をイテラブルの各要素に適用し、結果を返すイテレータを返すことを確認した[7]。これは`Series.map()`の「同じindexを持つSeriesを返す」性質とは異なるため、名前が似ていても別物として理解する必要がある[4][7]。

pandasの日本語情報としては、`value_counts()`が値ごとの出現回数を数える関数として紹介されている日本語解説も確認した[8]。ただし、記事が古いため、本文では現行仕様の根拠としてpandas公式ドキュメントを優先した。

## 限界と未解決問題

- このノートは`Series`単体の基本操作に絞っているため、`DataFrame`全体への`apply()`、列方向・行方向の処理、`groupby()`との組み合わせは扱っていない。
- 欠損値の詳細な扱い、`pd.NA`、`NaN`、`None`の違いは別ノートで整理した方がよい。
- 大規模データでの速度面では、`apply()`よりベクトル化された演算や専用メソッドが望ましい場面が多いが、ここでは入門者向けの読み方に留めた。
- pandas 3.0系の公式ドキュメントを確認しているため、pandas 1.x/2.xを使う教材や環境では一部の引数表示が異なる可能性がある。

## 次に学ぶべき概念

- DataFrameの基本操作
- `loc`と`iloc`
- 欠損値、`NaN`、`pd.NA`
- boolean indexing
- `groupby()`と集計
- ベクトル化演算
- 文字列アクセサ`str`
- `astype()`とカテゴリ型
- `replace()`と`map()`の違い

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]
- [[pandasの全体像]]

今後の作成候補:

- データ分析サブMOC
- Seriesの基本操作の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/Seriesの基本操作.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] pandas development team. "Intro to data structures - Series." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/dsintro.html

[2] pandas development team. "pandas.Series." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.html

[3] pandas development team. "pandas.Series.value_counts." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html

[4] pandas development team. "pandas.Series.map." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.map.html

[5] pandas development team. "pandas.Series.apply." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html

[6] Python Software Foundation. "Built-in Functions - map." Python 3.14.4 documentation. https://docs.python.org/3/library/functions.html#map

[7] Python Software Foundation. "組み込み関数 - map." Python 3.14.4 ドキュメント. https://docs.python.org/ja/3/library/functions.html#map

[8] DeepAge. "Pandasでデータの値の頻度を計算するvalue_counts関数の使い方." 2018-09-12. https://deepage.net/features/pandas-value-counts.html

## 更新ログ

- 2026-04-30: 初版作成。pandas公式ドキュメント、Python公式英語・日本語ドキュメント、日本語補助解説を確認し、既存ノートへの内部リンクとMOC更新候補を整理した。
