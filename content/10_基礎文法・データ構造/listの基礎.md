---
title: "listの基礎"
description: "Pythonのlistを、順序付きコレクション、append、index、slice、内包表記の観点から整理する。"
aliases:
  - "Python listの基礎"
  - "リストの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "順序付きコレクションとしてのlist、append、index、slice、内包表記をどう理解すればよいか。"
source_policy: "Python公式ドキュメント、言語リファレンス、PEP、公式日本語訳を優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# listの基礎

## このノートの問い

Pythonの`list`は、複数の値を順番つきで保持し、添字、スライス、メソッド、内包表記で扱える基本的なコレクションである。このノートでは、`list`を「順序付きコレクション」として理解したうえで、`append()`、`index()`、スライス、リスト内包表記を初学者向けに整理する。

## 先に要点

- `list`はPythonの基本的なシーケンス型のひとつで、要素の順序を保持し、0から始まるインデックスで要素にアクセスできる。[1]
- `append(x)`はリスト末尾に要素を1つ追加する破壊的操作で、`a[len(a):] = [x]`と同等に説明されている。[2]
- `index(x[, start[, end]])`は、値`x`が最初に現れる位置を0始まりのインデックスで返し、見つからない場合は`ValueError`を送出する。[2]
- スライス`a[i:j]`は、開始位置を含み、終了位置を含まない半開区間として考えると理解しやすい。[1]
- リスト内包表記は、式、`for`句、必要なら`if`句を使って新しいリストを作る構文で、ループで`append()`する定型処理を短く書ける。[3][4]
- `append()`は既存リストを変更する操作、内包表記は新しいリストを作る式、という役割の違いを分けて考えると混乱しにくい。[2][3]

## 背景

Pythonでは、データを1つずつ別の変数に入れるより、関連する値をコレクションにまとめたほうが処理を書きやすい。たとえば、点数、名前、ファイル名、行データなどは「並び」として扱う場面が多い。このとき`list`は、順番を保持し、後から要素を追加・削除・置換できる可変なコンテナとしてよく使われる。

公式ドキュメントでは、`list`、`tuple`、`range`は基本的なシーケンス型として扱われる。[1] そのため、`list`を理解するには、まず「順序がある」「位置で取り出せる」「範囲で切り出せる」というシーケンスの見方を押さえる必要がある。

## 基本概念

### listは順序付きコレクション

`list`は角括弧で作れる。

```python
numbers = [10, 20, 30]
names = ["Alice", "Bob", "Carol"]
mixed = [1, "apple", True]
empty = []
```

`list`は要素の順番を保持する。したがって、`numbers[0]`は最初の要素、`numbers[1]`は2番目の要素を指す。Pythonのシーケンス操作では、インデックスは0から始まり、負のインデックスは末尾からの位置として解釈される。[1]

```python
numbers = [10, 20, 30]

numbers[0]   # 10
numbers[1]   # 20
numbers[-1]  # 30
```

### append

`append(x)`は、リストの末尾に`x`を1要素として追加する。[2]

```python
tasks = ["write", "review"]
tasks.append("publish")

tasks  # ["write", "review", "publish"]
```

重要なのは、`append()`が「新しいリストを返す」のではなく、元のリストをその場で変更する点である。Python公式チュートリアルは、`insert`、`remove`、`sort`などのリスト変更メソッドが`None`を返すことを、可変データ構造に共通する設計原則として説明している。[3]

```python
items = [1, 2]
result = items.append(3)

items   # [1, 2, 3]
result  # None
```

この性質を知らないと、次のような誤解が起きやすい。

```python
items = [1, 2]
items = items.append(3)  # itemsはNoneになる
```

### index

`index()`は、リスト内で指定した値が最初に現れる位置を返す。[2]

```python
fruits = ["apple", "banana", "kiwi", "banana"]

fruits.index("banana")     # 1
fruits.index("banana", 2)  # 3
```

`start`と`end`を渡すと探索範囲を制限できる。ただし、返る値は探索範囲の先頭からの相対位置ではなく、リスト全体に対するインデックスである。[2]

```python
fruits = ["apple", "banana", "kiwi", "banana"]

fruits.index("banana", 2, 4)  # 3
```

存在しない値を探すと`ValueError`になる。

```python
fruits.index("orange")  # ValueError
```

安全に探したい場合は、先に`in`で存在確認するか、例外処理を使う。

```python
if "orange" in fruits:
    position = fruits.index("orange")
else:
    position = None
```

### slice

スライスは、リストから一部の範囲を取り出す記法である。

```python
letters = ["a", "b", "c", "d", "e"]

letters[1:4]  # ["b", "c", "d"]
letters[:3]   # ["a", "b", "c"]
letters[2:]   # ["c", "d", "e"]
letters[::2]  # ["a", "c", "e"]
```

`a[i:j]`は、インデックス`i`以上、`j`未満の要素からなるスライスである。[1] つまり、`j`番目の要素は含まれない。この「開始を含み、終了を含まない」規則を覚えると、`len(a[i:j])`が基本的に`j - i`になるため、範囲の長さを計算しやすい。

負のインデックスも使える。

```python
letters = ["a", "b", "c", "d", "e"]

letters[-3:]   # ["c", "d", "e"]
letters[:-1]   # ["a", "b", "c", "d"]
letters[::-1]  # ["e", "d", "c", "b", "a"]
```

スライスは読み取りだけでなく、可変シーケンスである`list`では代入にも使える。公式チュートリアルが`append(x)`を`a[len(a):] = [x]`と同等に説明していることからも、スライス代入がリスト操作の基礎になっていることが分かる。[2]

```python
numbers = [1, 2, 5]
numbers[2:2] = [3, 4]

numbers  # [1, 2, 3, 4, 5]
```

### リスト内包表記

リスト内包表記は、既存のiterableから新しいリストを作るための簡潔な構文である。公式チュートリアルは、各要素に処理を適用した結果のリストや、条件を満たす要素だけの部分列を作る用途を挙げている。[3]

```python
squares = [x ** 2 for x in range(5)]

squares  # [0, 1, 4, 9, 16]
```

これは、次のように`append()`で積み上げるコードと同じ結果になる。

```python
squares = []
for x in range(5):
    squares.append(x ** 2)
```

条件を付けることもできる。

```python
even_squares = [x ** 2 for x in range(10) if x % 2 == 0]

even_squares  # [0, 4, 16, 36, 64]
```

言語リファレンスでは、内包表記は1つの式、少なくとも1つの`for`句、0個以上の`for`句または`if`句からなると説明される。[4] PEP 202は、リスト内包表記をPython 2.0で導入する構文拡張として提案し、`map()`や`filter()`、ネストしたループで書いていた処理を簡潔に表現する狙いを示している。[5]

## 主要論点

### appendと内包表記を混ぜない

`append()`は「既存のリストを変更するメソッド」で、内包表記は「新しいリストを作る式」である。[2][4] そのため、`append()`の戻り値を内包表記で集める書き方は、多くの場合に意図とずれる。

避けたい例:

```python
rows = [[1], [2], [3]]
result = [row.append(0) for row in rows]

result  # [None, None, None]
rows    # [[1, 0], [2, 0], [3, 0]]
```

新しいリストを作りたいなら、式として新しい値を組み立てる。

```python
rows = [[1], [2], [3]]
result = [row + [0] for row in rows]

result  # [[1, 0], [2, 0], [3, 0]]
rows    # [[1], [2], [3]]
```

既存リストを変更したいなら、通常の`for`文で副作用を明示する。

```python
rows = [[1], [2], [3]]

for row in rows:
    row.append(0)
```

### indexは検索であり、キー検索ではない

`index()`はリストを値で探し、最初に見つかった位置を返す。[2] これは辞書のキー検索とは違い、「順番に並んだ要素の中から探す」操作である。重複がある場合は最初の位置だけが返る。

```python
values = ["a", "b", "a"]

values.index("a")  # 0
```

同じ値が複数あることを前提にすべての位置が必要なら、`enumerate()`と内包表記を組み合わせる。

```python
positions = [i for i, value in enumerate(values) if value == "a"]

positions  # [0, 2]
```

### スライスは境界を安全に扱いやすい

通常のインデックスアクセスでは範囲外の位置を指定すると`IndexError`になるが、スライスでは開始・終了の境界がリスト長に丸められる規則がある。[1]

```python
letters = ["a", "b", "c"]

letters[10:]  # []
letters[:10]  # ["a", "b", "c"]
```

この性質により、「先頭3件」「末尾以外」「2件ずつ」などの処理を明確に書ける。

### listは便利だが、常に最適とは限らない

公式チュートリアルは、リスト末尾への`append()`や`pop()`は速い一方、先頭への挿入や先頭からの取り出しは他の要素をずらす必要があるため遅くなると説明し、キュー用途には`collections.deque`を推奨している。[3] つまり、`list`は万能の入れ物ではなく、操作パターンに応じて別のデータ構造を選ぶ必要がある。

## 信頼できるソースの読み方

このテーマでは、Python公式ドキュメントを一次情報として読むのが最も信頼できる。特に、学習用途では公式チュートリアル、仕様確認では言語リファレンス、個別メソッドの定義確認では標準型リファレンスが強い。

- 公式チュートリアル: `append()`、`index()`、内包表記などを例で理解するのに向く。[3]
- 標準型リファレンス: シーケンス操作、スライス、負のインデックスなどの細かい規則を確認するのに向く。[1]
- 言語リファレンス: リスト表示や内包表記の構文・評価規則を確認するのに向く。[4]
- PEP 202: リスト内包表記がなぜ導入されたか、どの構文が意図されたかを確認する歴史的な一次資料として使える。[5]
- 公式日本語訳: 初学者が用語を日本語で確認するには便利だが、厳密な仕様確認では英語版と照合するのがよい。[6][7]

## 日本語ソースで確認した点

Python公式ドキュメントの日本語版で、`list.append(x)`がリスト末尾への要素追加であること、`list.index(x[, start[, end]])`が最初に現れる位置を返し、見つからない場合に`ValueError`を送出することを確認した。[6] また、日本語版チュートリアルでも、リスト内包表記が「リストを生成する簡潔な手段」として説明され、`for`句と`if`句で構成できることを確認した。[6]

日本語版言語リファレンスでは、リスト表示が角括弧で囲まれた式列または内包表記で新しいリストオブジェクトを作ること、内包表記が式、`for`句、必要に応じた`if`句からなることを確認した。[7] ただし、Pythonの仕様やバージョン差分を厳密に確認する場合は、英語版の最新版も併読する。

## 限界と未解決問題

このノートは`list`の基本操作に絞っており、計算量、メモリ使用量、CPython内部実装、浅いコピーと深いコピー、ミュータブルな要素を含むリストの落とし穴は詳しく扱っていない。また、`list`と`tuple`、`dict`、`set`、`deque`、NumPy配列、pandasのSeries/DataFrameの使い分けも別ノートで整理する必要がある。

## 次に学ぶべき概念

- `tuple`と`list`の違い
- `dict`の基礎
- `set`の基礎
- `for`文と`enumerate()`
- `range()`の使い方
- ミュータブルとイミュータブル
- 浅いコピーと深いコピー
- `collections.deque`
- ジェネレータ式
- 計算量の基礎

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- listの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/listの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "Built-in Types - Sequence Types: list, tuple, range." Python 3 documentation. https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range

[2] Python Software Foundation. "Built-in Types - Mutable Sequence Types / list methods." Python 3 documentation. https://docs.python.org/3/library/stdtypes.html#mutable-sequence-types

[3] Python Software Foundation. "5. Data Structures." The Python Tutorial. https://docs.python.org/3/tutorial/datastructures.html

[4] Python Software Foundation. "6. Expressions - List displays." Python Language Reference. https://docs.python.org/3/reference/expressions.html#list-displays

[5] Warsaw, Barry. "PEP 202 - List Comprehensions." Python Enhancement Proposals. https://peps.python.org/pep-0202/

[6] Python Software Foundation. "5. データ構造." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/tutorial/datastructures.html

[7] Python Software Foundation. "6. 式 - リスト表示." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/reference/expressions.html#list-displays

## 更新ログ

- 2026-04-30: 初版作成。Python公式英語ドキュメント、PEP 202、公式日本語訳を確認し、list、append、index、slice、内包表記を整理した。
