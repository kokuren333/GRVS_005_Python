---
title: "NumPyの基礎"
description: "NumPyのndarray、shape、dtype、broadcasting、ベクトル化を、初学者が後から確認できる形で整理する。"
aliases:
  - "NumPy 基礎"
  - "ndarrayの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - NumPy
research_question: "ndarray、shape、dtype、broadcasting、ベクトル化をどう整理すれば、NumPyの配列計算を安全に読み書きできるか。"
source_policy: "NumPy公式ドキュメント、NumPy論文、Python Array API標準を一次情報として優先し、日本語ではNumPy日本語公式ページと実例ベースの技術解説で用語と理解補助を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# NumPyの基礎

## このノートの問い

NumPyの中心概念である `ndarray`、`shape`、`dtype`、broadcasting、ベクトル化をどう理解すれば、Pythonのリスト処理から配列計算へ自然に移行できるかを整理する。

## 先に要点

- NumPyはPythonにおける科学技術計算の基礎的な配列ライブラリであり、`ndarray`という多次元・同質型の配列を中心に設計されている。[1][2]
- `ndarray`を見るときは、まず `shape`、`dtype`、必要に応じて `ndim`、`size`、`strides` を確認する。特に `shape` は各軸の要素数、`dtype` は各要素をメモリ上でどう解釈するかを決める。[2][3][4]
- `shape` は「何行何列」だけでなく、任意次元の軸ごとの長さを表す。たとえば `(3, 2, 4)` は3次元配列で、各軸の長さが3、2、4である。[3]
- `dtype` は整数、浮動小数点数、真偽値、複素数などの種類だけでなく、ビット幅やバイト順も含むデータ解釈のルールである。[4][5]
- broadcastingは、形が違う配列同士の演算で、末尾側の次元から見て「同じ長さ」または「どちらかが1」のときに形をそろえて計算する仕組みである。[6]
- ベクトル化とは、Pythonの `for` で1要素ずつ処理を書く代わりに、配列全体への演算として書く考え方である。NumPy公式ドキュメントはbroadcastingを、PythonではなくC側でループすることで配列演算をベクトル化する手段として説明している。[6]

## 背景

Python標準の `list` は、順序を持つ汎用コンテナとして便利だが、数値を大量に同じ規則で処理する用途では、要素ごとにPythonオブジェクトをたどる負荷が大きくなりやすい。NumPyの `ndarray` は、多次元配列、同質のデータ型、配列演算、線形代数、乱数、フーリエ変換などをまとめて扱うための基盤であり、NumPy論文でも科学計算エコシステムの土台として位置づけられている。[1][2]

学習上の核心は、NumPyを「速いリスト」ではなく、「形と型を持つ配列」として見ることにある。`shape` が演算の対応関係を決め、`dtype` が精度・メモリ量・型変換の挙動を決め、broadcastingが異なる形の配列をどう組み合わせるかを決める。

## 基本概念

### ndarray

`ndarray` はNumPyのN次元配列オブジェクトである。NumPyリファレンスは `ndarray` を、多次元で、同質で、固定サイズ要素を持つ配列として説明している。[7] ここでいう「同質」とは、通常は1つの配列内の要素が同じ `dtype` で解釈されるという意味である。

```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])

a.ndim   # 2
a.shape  # (2, 3)
a.size   # 6
a.dtype  # dtype('int64') など、環境により異なる
```

`ndarray` は、値の並びだけではなく、データへのポインタ、`dtype`、`shape`、`strides` などのメタデータで解釈される。NumPy論文は、これらの配列概念がインデックス処理、演算子、配列対応関数を通じて高水準APIとして使われ、内部では高速化の仕組みをNumPyが引き受けると説明している。[1]

### shape

`shape` は、各次元に何個の要素があるかを表すタプルである。NumPyの初心者向け公式ドキュメントでは、`ndarray.shape` は各次元に保存されている要素数を示す整数のタプルであり、2行3列なら `(2, 3)` になると説明されている。[3]

```python
x = np.array([
    [10, 20, 30],
    [40, 50, 60],
])

x.shape  # (2, 3)
```

`shape` は演算の可否を判断するための第一情報である。`(2, 3)` と `(3,)` は行方向に同じ1次元配列を足す形としてbroadcastできるが、`(2, 3)` と `(2,)` は末尾次元の `3` と `2` が合わないため、そのままでは足せない。[6]

### dtype

`dtype` は、配列の各要素をメモリ上のバイト列からどう読むかを決める。NumPy公式リファレンスは、`dtype` がデータの種類、サイズ、バイト順、構造化データのフィールド、サブ配列の形と型などを記述すると説明している。[4]

```python
scores = np.array([80, 92, 75], dtype=np.int16)
rates = np.array([0.1, 0.2, 0.3], dtype=np.float64)

scores.dtype  # dtype('int16')
rates.dtype   # dtype('float64')
```

`dtype` は精度とメモリ使用量に直結する。たとえば画像のRGB値では `uint8` がよく使われ、科学計算では `float64` が標準的に使われることが多い。Python Array API標準でも、`bool`、`int8`、`int16`、`int32`、`int64`、`uint8`、`float32`、`float64` などのdtypeを仕様上の型として定義している。[5]

### broadcasting

broadcastingは、異なる `shape` の配列を要素ごと演算に使えるように、概念上そろえる仕組みである。NumPy公式ドキュメントは、末尾、つまり右側の次元から比較し、2つの次元が等しいか、どちらかが1なら互換とする、と説明している。[6]

```python
a = np.array([[10, 20, 30],
              [40, 50, 60]])
b = np.array([1, 2, 3])

a + b
# array([[11, 22, 33],
#        [41, 52, 63]])
```

この例では、`a.shape` は `(2, 3)`、`b.shape` は `(3,)` である。末尾次元がどちらも `3` なので、`b` は各行に対応するように扱われる。日本語の実例解説でも、2次元配列と1次元配列の加算を通じて、次元数をそろえ、長さ1の次元を引き伸ばすという見方が説明されている。[8]

### ベクトル化

ベクトル化は、要素ごとの処理を配列全体への演算として書く発想である。

```python
x = np.array([1, 2, 3, 4])

# Pythonのループで書く発想
ys = []
for value in x:
    ys.append(value * 2 + 1)

# NumPyらしい発想
y = x * 2 + 1
```

後者では `x * 2` と `+ 1` が配列全体に適用される。NumPy公式ドキュメントは、broadcastingが不要なコピーを避けつつ、ループをPythonではなくC側で行うことで、配列演算をベクトル化する手段になると説明している。[6] ただし、巨大な中間配列を作るbroadcastingはメモリ効率を悪くする場合があり、NumPy公式ドキュメントも、状況によっては外側のループをPythonで書いたほうがよい場合を示している。[6]

## 主要論点

### 1. NumPy配列は「値の集まり」ではなく「形と型つきのメモリ」

`ndarray` は見た目にはリストのように表示されるが、実際には `shape`、`dtype`、`strides` などの情報でメモリを多次元配列として解釈している。[1][4] したがって、NumPyのバグ調査では「値が合っているか」だけでなく、次の情報を見るとよい。

```python
arr.shape
arr.dtype
arr.ndim
arr.size
```

特に、`shape` が想定と違うとbroadcastingの向きが変わり、`dtype` が想定と違うと整数除算、オーバーフロー、丸め、メモリ使用量などが問題になりうる。

### 2. shapeは右側から読むとbroadcastingを理解しやすい

broadcastingの規則は右端の次元から比較する。[6] たとえば画像配列を `(height, width, channel)`、RGB係数を `(3,)` と見ると、右端の `channel=3` が一致するため、各画素の3チャンネルに同じ係数を適用できる。

```python
image = np.ones((256, 256, 3), dtype=np.float32)
scale = np.array([0.9, 1.0, 1.1], dtype=np.float32)

adjusted = image * scale  # shapeは (256, 256, 3)
```

一方、`(256, 256, 3)` に `(256,)` をそのまま掛けると、右端の `3` と `256` が合わない。行方向・列方向に掛けたい場合は、`reshape` や `np.newaxis` で `(256, 1, 1)` や `(1, 256, 1)` のように意図を明示する。

### 3. dtypeは「整数か小数か」だけではない

`dtype` は型の種類だけでなく、要素サイズやバイト順も含む。[4] `int64` と `int8` はどちらも整数だが、扱える範囲とメモリ量が異なる。`float32` と `float64` はどちらも浮動小数点数だが、精度とメモリ量が異なる。Array API標準は `float32` をIEEE 754単精度、`float64` をIEEE 754倍精度として説明している。[5]

初学段階では、明示的に型を決める必要がある場面だけ `dtype=` を指定し、そうでない場面では結果の `arr.dtype` を確認する習慣をつけるとよい。たとえば画像、ID、カテゴリ、センサー値、機械学習の特徴量では、同じ数値でも望ましいdtypeが異なる。

### 4. ベクトル化は読みやすさと速度を両立しやすいが、万能ではない

配列全体に対する演算は、Pythonのループより短く書けることが多い。NumPy日本語公式ページも、ベクトル化計算、インデックス処理、ブロードキャストが現在の配列計算におけるデファクトスタンダードだと説明している。[9]

ただし、短く書けることと常に最適であることは同じではない。broadcastingで一時的に巨大な中間配列を作ると、メモリ使用量が増えて遅くなることがある。[6] 実務では「ループを消す」よりも、「`shape` と `dtype` を明示し、どの中間配列ができるかを想像できる」ことのほうが重要である。

## 信頼できるソースの読み方

NumPyの基礎では、最優先すべき一次情報はNumPy公式ドキュメントである。`ndarray`、`dtype`、broadcasting、`np.array` の引数など、APIの定義や挙動は公式リファレンスを確認するのが最も安全である。[4][6][7][10]

設計思想やエコシステム上の位置づけは、Nature掲載の "Array programming with NumPy" が強い根拠になる。これはNumPyプロジェクト関係者による査読付き論文であり、`dtype`、`shape`、`strides`、ベクトル化、broadcastingといった概念を、配列プログラミングの枠組みとして説明している。[1]

標準化・相互運用性の観点では、Python Array API標準が参考になる。NumPyそのもののチュートリアルではないが、複数の配列ライブラリに共通する `dtype` やbroadcastingの考え方を確認する補助線になる。[5]

日本語の解説は、用語の確認や例の理解には有用だが、仕様の最終確認には英語のNumPy公式ドキュメントを合わせて読むのがよい。特にNumPyはバージョン差があるため、古い日本語記事のコード例は現在のNumPyで警告やエラーになる可能性がある。

## 日本語ソースで確認した点

日本語では、NumPy公式日本語ページで、NumPyがPythonによる科学技術計算の基礎パッケージであり、ベクトル化計算・インデックス処理・ブロードキャストが配列計算の重要概念として紹介されていることを確認した。[9]

また、note.nkmk.meのブロードキャスト解説で、2次元配列と1次元配列の足し算、`shape` の読み方、次元数をそろえて長さ1の次元を引き伸ばすという説明を確認した。[8] これは公式仕様の代替ではなく、初学者が具体例で理解するための補助資料として扱う。

日本語の信頼できる大学講義資料や公式翻訳で、今回の全項目を最新NumPyに沿ってまとまって確認できる資料は限定的だった。そのため、本ノートでは仕様・重要主張はNumPy公式英語ドキュメントと査読論文を主根拠にし、日本語資料は用語確認と学習補助に限定した。

## 限界と未解決問題

このノートはNumPyの入口として、`ndarray`、`shape`、`dtype`、broadcasting、ベクトル化に絞っている。ビューとコピー、`strides`、メモリレイアウト、`ufunc`、型昇格、欠損値、乱数生成、線形代数、pandasやPyTorchとの相互運用は詳しく扱っていない。

また、NumPy 2.x系では型昇格やコピー挙動などで過去バージョンとの差が問題になることがある。実際に教材やコードを書く場合は、使用するNumPyのバージョンに対応した公式ドキュメントを確認する必要がある。

## 次に学ぶべき概念

- `axis` と集約関数: `sum`、`mean`、`max`
- ビューとコピー: スライス、`copy()`、意図しない元配列の変更
- `reshape`、`ravel`、`flatten`
- `np.newaxis` と `None` による次元追加
- `ufunc`: `np.add`、`np.sin`、`np.exp`
- 型昇格とキャスト: `astype()`、安全な変換
- `strides` とメモリレイアウト
- boolean indexing と fancy indexing
- 乱数生成: `np.random.default_rng()`
- pandas、SciPy、scikit-learnとの関係

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[Seriesの基本操作]]
- [[matplotlibの基礎]]
- [[mergeとjoin]]
- [[pandasの全体像]]

今後の作成候補:

- データ分析サブMOC
- NumPyの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/NumPyの基礎.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] Harris, C. R., Millman, K. J., van der Walt, S. J., et al. "Array programming with NumPy." Nature 585, 357-362 (2020). https://doi.org/10.1038/s41586-020-2649-2

[2] NumPy Developers. "NumPy user guide." NumPy documentation. https://numpy.org/doc/stable/user/

[3] NumPy Developers. "NumPy: the absolute basics for beginners." NumPy documentation. https://numpy.org/doc/stable/user/absolute_beginners.html

[4] NumPy Developers. "Data type objects (dtype)." NumPy documentation. https://numpy.org/doc/stable/reference/arrays.dtypes.html

[5] Consortium for Python Data API Standards. "Data Types." Python array API standard. https://data-apis.org/array-api/latest/API_specification/data_types.html

[6] NumPy Developers. "Broadcasting." NumPy documentation. https://numpy.org/doc/stable/user/basics.broadcasting.html

[7] NumPy Developers. "numpy.ndarray." NumPy documentation. https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html

[8] nkmk. "NumPyのブロードキャスト（形状の自動変換）." note.nkmk.me. https://note.nkmk.me/python-numpy-broadcasting/

[9] NumPy Developers. "NumPy." NumPy日本語公式ページ. https://numpy.org/ja/

[10] NumPy Developers. "numpy.array." NumPy documentation. https://numpy.org/doc/stable/reference/generated/numpy.array.html

## 更新ログ

- 2026-04-30: 初稿作成。NumPy公式ドキュメント、Nature論文、Python Array API標準、NumPy日本語公式ページ、日本語のブロードキャスト解説を確認し、`ndarray`、`shape`、`dtype`、broadcasting、ベクトル化を整理した。
