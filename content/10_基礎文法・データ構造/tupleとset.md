---
title: "tupleとset"
description: "Pythonのtupleとsetについて、変更不能性、重複なし集合、集合演算、使い分けを整理する。"
aliases:
  - "タプルとセット"
  - "tupleとset"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python/データ構造
research_question: "変更不能なtuple、重複なし集合set、集合演算、使い分けをどう整理すればよいか。"
source_policy: "Python公式ドキュメント、PEP、Python Wikiの計算量資料、日本語版公式ドキュメントを優先し、入門記事や個人ブログは補助資料に留める。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# tupleとset

## このノートの問い

Pythonの基本データ構造である`tuple`と`set`について、次の4点を整理する。

- `tuple`は何が「変更不能」なのか。
- `set`はなぜ「重複なし集合」と呼べるのか。
- 和集合・積集合・差集合・対称差などの集合演算をどう読むか。
- `list`、`tuple`、`set`を実装上どう使い分けるか。

## 先に要点

- `tuple`はイミュータブルなシーケンスで、要素の並びそのものを後から差し替えられない。異種データのまとまり、複数戻り値、座標、設定値、辞書キーや集合要素にしたい値の表現に向く[1]。
- ただし、`tuple`の中にミュータブルなオブジェクトを入れることはできる。つまり「タプルのスロット」は固定でも、「中身として参照しているリスト」までは自動的に固定されない[2]。
- `set`は、重複しないハッシュ可能オブジェクトの順序なしコレクションである。所属判定、重複除去、和集合・積集合・差集合・対称差の計算に向く[3]。
- `set`の要素はハッシュ可能でなければならない。`tuple`や`frozenset`も、中の要素がハッシュ可能な場合だけ、辞書キーや集合要素として使える[4]。
- 「順番が意味を持つなら`list`または`tuple`」「変更しながら増減するなら`list`または`set`」「重複を許さず所属判定を多用するなら`set`」「固定された複合値として扱うなら`tuple`」と考えるとよい。

## 背景

Pythonのコレクションは、単に値を入れる箱ではなく、「順序があるか」「重複を許すか」「変更できるか」「ハッシュ可能か」という性質で使い分ける。`tuple`と`set`はどちらも短く書けるため混同されやすいが、設計上の目的はかなり異なる。

`tuple`はシーケンスであり、位置によって要素を読む。`set`は数学的な集合に近い構造であり、要素が含まれるか、複数集合の関係はどうかを扱う[1][3]。この違いを押さえると、コード上の意図も読みやすくなる。

## 基本概念

### tuple

`tuple`はイミュータブルなシーケンスである。作り方は、空タプル`()`、1要素タプル`(x,)`または`x,`、複数要素`(a, b, c)`または`a, b, c`、`tuple(iterable)`などがある[1]。

```python
point = (10, 20)
name_and_age = ("Alice", 30)
single = ("only one",)
empty = ()
```

注意点は、1要素タプルを作るのは丸括弧ではなく「末尾のカンマ」だということ。

```python
not_tuple = ("only one")
is_tuple = ("only one",)
```

`tuple`は要素の代入を許さない。

```python
point = (10, 20)
# point[0] = 99  # TypeError
```

一方で、可変オブジェクトを含む`tuple`は作れる。

```python
t = ([1, 2], [3, 4])
t[0].append(99)
print(t)  # ([1, 2, 99], [3, 4])
```

この例では、`t[0]`を別のオブジェクトへ差し替えることはできないが、`t[0]`が参照するリスト自体は変更できる。Python公式チュートリアルも、タプルは不変だがミュータブルオブジェクトを含められると説明している[2]。

### set

`set`は、重複する要素を持たない、順序なしのコレクションである。公式ドキュメントは、`set`を「distinct hashable objects」の順序なしコレクションと説明し、典型用途として所属判定、重複除去、集合演算を挙げている[3]。

```python
items = ["apple", "orange", "apple", "banana"]
unique_items = set(items)
print(unique_items)  # 順序は期待しない
```

空集合は`set()`で作る。`{}`は空の辞書であり、空の`set`ではない[3]。

```python
empty_set = set()
empty_dict = {}
```

`set`の要素には、`list`や`dict`のようなミュータブルなコンテナを直接入れられない。集合や辞書の内部ではハッシュ値を使うため、要素はハッシュ可能である必要がある[4]。

```python
ok = {(1, 2), (3, 4)}
# ng = {[1, 2], [3, 4]}  # TypeError: unhashable type: 'list'
```

## 主要論点

### 1. 「変更不能」は安全性と意味づけのために使う

`tuple`は、値のまとまりを「この形で固定したい」ときに向いている。たとえば座標`(x, y)`、年月日 `(year, month, day)`、辞書キーにしたい複合値、関数から返す複数値などである。Python公式ドキュメントも、`tuple`を異種データの集まりや、イミュータブルな同種シーケンスが必要な場合に使うものとして説明している[1]。

```python
def min_max(values):
    return min(values), max(values)

low, high = min_max([3, 1, 8])
```

ただし、フィールド名がないと意味が読みづらい`tuple`は避けたい。`("Alice", 30, "Tokyo")`のような値が広く流通するなら、`namedtuple`、`dataclass`、通常のクラス、辞書などを検討する。

### 2. `set`は「順序」ではなく「所属」と「関係」を表す

`set`は、要素が入っているかどうかを問う構造である。公式ドキュメント上も、`set`はインデックスやスライスなどのシーケンス的な振る舞いをサポートしない[3]。

```python
allowed = {"read", "write", "delete"}

if "write" in allowed:
    print("書き込み可能")
```

「ユーザーが入力した順番を残したい」「先頭から順に処理したい」なら`set`ではなく`list`が自然である。重複除去のために`set`へ変換すると、順序を前提にしたコードでは意味が変わる可能性がある。

### 3. 集合演算は記号で読むと分かりやすい

`set`は数学的な集合演算をサポートする[3]。よく使う演算は次の通り。

| Python | メソッド | 意味 | 例 |
|---|---|---|---|
| `a | b` | `a.union(b)` | 和集合。どちらかに含まれる | 権限Aまたは権限B |
| `a & b` | `a.intersection(b)` | 積集合。両方に含まれる | 共通タグ |
| `a - b` | `a.difference(b)` | 差集合。aにありbにない | 除外後の候補 |
| `a ^ b` | `a.symmetric_difference(b)` | 対称差。片方だけに含まれる | 変更点の差分 |
| `a <= b` | `a.issubset(b)` | 部分集合 | 必須権限を満たすか |
| `a >= b` | `a.issuperset(b)` | 上位集合 | 必要要素をすべて含むか |

```python
required = {"read", "write"}
user_permissions = {"read", "write", "delete"}

print(required <= user_permissions)  # True
print(user_permissions - required)   # {'delete'}
```

演算子版の`|`、`&`、`-`、`^`は相手も集合であることを要求する。一方、`union()`や`intersection()`などのメソッド版は任意のイテラブルを受け取れるため、文字列やリストと合わせるならメソッド版の方が読みやすい場合がある[3]。

```python
letters = set("abc")
print(letters.intersection("bcd"))  # {'b', 'c'}
```

### 4. パフォーマンス上の直感

Python Wikiの計算量表では、CPythonにおける`list`の所属判定`x in s`は平均的に$O(n)$、`set`の所属判定は平均的に$O(1)$、最悪で$O(n)$と整理されている[6]。したがって、大きなデータに対して「含まれるか」を何度も調べるなら、`list`より`set`が向く。

```python
blocked_ids = {101, 203, 404}

if user_id in blocked_ids:
    reject()
```

一方、`set`は順序を表す構造ではない。表示や反復の順序に意味を持たせたいなら、`list`や`tuple`を使うか、順序保持のための別設計を選ぶ。

### 5. 使い分け早見

| 目的 | 使う型 | 理由 |
|---|---|---|
| 順序つきで増減する並び | `list` | 追加・削除・並べ替えが自然 |
| 固定された複数値 | `tuple` | 不変で、複合値として扱いやすい |
| 重複なしの所属判定 | `set` | 重複を排除し、所属判定が得意 |
| 変更不能な集合 | `frozenset` | 集合を辞書キーや集合要素にできる |
| キーから値を引く | `dict` | 集合ではなく対応関係を表す |

## 信頼できるソースの読み方

このテーマでは、Pythonの言語仕様・標準ライブラリの振る舞いが中心なので、一次情報としてPython公式ドキュメントを最優先する。`tuple`と`set`の定義、生成方法、サポートする演算、制約は公式ドキュメントで確認するのが最も安全である[1][3]。

設計意図を読む場合はPEPが有用である。PEP 218は、組み込み集合型の導入背景として、集合が数学的構造として基本的であり、重複なしの値集合、所属判定、和集合・積集合・差集合などを直接扱う目的があったことを示している[5]。

計算量については、公式リファレンス本文には網羅表がないため、Python WikiのTimeComplexityを補助資料として扱う。これはCPythonの実装を前提にした実務的な目安であり、他実装や極端なハッシュ衝突では変わりうる[6]。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメント日本語版の「組み込み型」と「チュートリアル データ構造」を確認した。日本語版でも、タプルはイミュータブルなシーケンス、`set`は重複しないハッシュ可能オブジェクトの順序なしコレクション、集合演算の用途は所属判定・重複除去・和集合・積集合・差集合・対称差である、と英語版と整合している[7][8]。

ただし、日本語版は翻訳であり、バージョンによって一部の見出しや翻訳進捗が英語版とずれる場合がある。厳密な仕様確認では英語版公式ドキュメントを主、学習時の理解補助として日本語版を併用するのがよい。

## 限界と未解決問題

- このノートはPython 3.14系の公式ドキュメントを中心にしている。古いPython 2系や特定実装の差異までは扱っていない。
- `set`の順序は言語仕様上の順序付きシーケンスではない。実行結果でたまたま同じ順に見えても、それをコードの意味にしてはいけない[3]。
- 計算量は平均的な直感として有用だが、ハッシュ衝突、要素の`__hash__()`や`__eq__()`の実装、データサイズ、メモリ使用量によって実測は変わる[4][6]。
- `tuple`を使うべきか、`dataclass`や`NamedTuple`を使うべきかは、データの意味、可読性、型ヒント、変更可能性によって変わる。

## 次に学ぶべき概念

- `list`とミュータブルなシーケンス
- `dict`とハッシュテーブル
- ハッシュ可能性と`__hash__()` / `__eq__()`
- `frozenset`
- `collections.namedtuple`
- `typing.NamedTuple`
- `dataclasses.dataclass`
- 集合論の基本: 和集合、積集合、差集合、部分集合
- Pythonの計算量とBig-O記法
- オブジェクトの同一性`is`と等価性`==`

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- tupleとsetの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/tupleとset.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "Built-in Types - Tuples." Python 3.14.4 documentation. https://docs.python.org/3/library/stdtypes.html#tuples

[2] Python Software Foundation. "5. Data Structures - Tuples and Sequences." Python 3.14.4 documentation. https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences

[3] Python Software Foundation. "Built-in Types - Set Types - set, frozenset." Python 3.14.4 documentation. https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset

[4] Python Software Foundation. "Glossary - hashable." Python 3.14.4 documentation. https://docs.python.org/3/glossary.html#term-hashable

[5] Greg Wilson and Raymond Hettinger. "PEP 218 - Adding a Built-In Set Object Type." Python Enhancement Proposals. https://peps.python.org/pep-0218/

[6] Python Wiki. "TimeComplexity." https://wiki.python.org/moin/TimeComplexity

[7] Python Software Foundation. "組み込み型 - タプル型、set（集合）型." Python 3.14.3 ドキュメント日本語版. https://docs.python.org/ja/3.14/library/stdtypes.html

[8] Python Software Foundation. "5. データ構造 - タプルとシーケンス、集合型." Python 3.14.2 ドキュメント日本語版. https://docs.python.org/ja/3.14/tutorial/datastructures.html

## 更新ログ

- 2026-04-30: Python公式ドキュメント、PEP、Python Wiki、日本語版公式ドキュメントを確認し、初版を作成。
