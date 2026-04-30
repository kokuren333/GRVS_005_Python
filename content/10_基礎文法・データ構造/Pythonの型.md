---
title: "Pythonの型"
description: "Pythonの基本型と、型を意識してコードを読む・書く理由を整理する。"
aliases:
  - "Pythonの基本型"
  - "Python 型"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 型
research_question: "int、float、str、bool、None、list、dictなどの基本型と、型を意識する理由は何か。"
source_policy: "Python公式ドキュメント、PEP、Python typing仕様を一次資料として優先し、日本語公式ドキュメントで用語と入門説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Pythonの型

## このノートの問い

Pythonでよく使う `int`、`float`、`str`、`bool`、`None`、`list`、`dict` は何を表し、なぜ「型」を意識するとコードが読みやすく、間違いを見つけやすくなるのかを整理する。

## 先に要点

- Pythonでは、プログラム内のデータはオブジェクトとして扱われ、各オブジェクトは「同一性」「型」「値」を持つ。型は、その値に対して可能な操作を決める。[1]
- `int` は整数、`float` は浮動小数点数、`str` は文字列、`bool` は真偽値、`None` は「値がない」ことを表す特別なオブジェクト、`list` は順序付きの可変な並び、`dict` はキーから値を引くマッピングである。[2][3]
- Pythonは動的型付け言語なので、変数名そのものに固定の型が付くというより、実行時の値が型を持つ。だからこそ、いま扱っている値が何型かを意識しないと、足し算、連結、添字アクセス、メソッド呼び出しの意味を取り違えやすい。[1][8]
- `float` は多くの環境で2進浮動小数点として近似されるため、`0.1 + 0.1 + 0.1 == 0.3` のような比較は期待どおりにならないことがある。金額など正確な10進計算が必要な場合は `decimal` などを検討する。[6]
- 型ヒントはPython本体が実行時に強制するものではないが、型チェッカー、IDE、リンターに意図を伝え、引数・戻り値・データ構造の取り違えを早く見つける助けになる。[7][8]

## 背景

Pythonの入門では、まず値を変数に入れて計算したり、文字列を表示したり、リストや辞書にデータをまとめたりする。ここで重要なのは、同じ見た目の値でも型が違えば意味が変わることだ。たとえば `1 + 2` は数値の加算だが、`"1" + "2"` は文字列の連結であり、`"1" + 2` はそのままでは扱えない。

Python公式のデータモデルは、すべてのデータがオブジェクトまたはオブジェクト間の関係として表され、各オブジェクトには型があると説明している。[1] 型は単なる分類名ではなく、「この値にはどんな演算やメソッドが使えるか」「変更できるか」「条件式でどう評価されるか」を決める実用的な情報である。[1][2]

## 基本概念

### `int`: 整数

`int` は整数を表す型で、`0`、`42`、`-3` のような値を扱う。Pythonの整数は任意精度であり、言語仕様上は固定幅整数のような上限を意識しなくてよい。[2] カウント、インデックス、個数、IDなど、離散的な値に向く。

```python
count = 10
next_count = count + 1
```

### `float`: 小数を含む近似的な数

`float` は浮動小数点数を表す。測定値、割合、平均値などに便利だが、多くの10進小数は2進浮動小数点では正確に表せない。[6]

```python
price = 0.1
total = price + price + price
```

`float` は「小数を持てる型」ではあるが、「10進小数を常に正確に保存する型」ではない。比較には `math.isclose()` を使う、表示時に丸める、金額では `decimal.Decimal` を使う、といった判断が必要になる。[6]

### `str`: 文字列

`str` はテキストを表す型で、シングルクォートまたはダブルクォートで文字列リテラルを書ける。公式日本語チュートリアルでも、Pythonのテキストは `str` 型で表現されると説明されている。[4]

```python
name = "Python"
message = "Hello, " + name
```

`str` はシーケンス型なので、インデックスやスライスで一部を取り出せる。ただし文字列は不変なので、既存の文字列の一文字だけを直接書き換えることはできない。[2][4]

### `bool`: 真偽値

`bool` は `True` と `False` の2つの値を持つ真偽値の型である。[2][3] 条件分岐やループ継続条件で使う。

```python
is_active = True
if is_active:
    print("active")
```

Pythonでは、`0`、空文字列 `""`、空リスト `[]`、空辞書 `{}`、`None` などは条件式で偽として扱われる。一方、非ゼロの数値や空でないシーケンスは多くの場合真として扱われる。[2][4]

### `None`: 値がないことを表す特別な値

`None` は、引数が渡されなかった、関数が意味のある戻り値を返さない、検索結果がなかった、など「ここには通常の値がない」ことを表すためによく使われる。公式ドキュメントでは、`None` は `NoneType` の唯一のインスタンスであり、代入で上書きできない組み込み定数として扱われる。[3]

```python
result = None
if result is None:
    print("まだ結果がありません")
```

`None` の判定では、通常 `== None` より `is None` を使う。これは値の等しさではなく、唯一の `None` オブジェクトそのものかどうかを確かめたいからである。[1][3]

### `list`: 順序付きで変更できる並び

`list` は複数の値を順番に並べる型で、角括弧で作る。公式日本語チュートリアルでは、リストは複数の値をまとめるための汎用的な複合データ型として紹介され、通常は同じ型の要素を持つと説明されている。[4]

```python
scores = [80, 92, 75]
scores.append(88)
scores[0] = 85
```

リストは可変なので、`append()` や添字代入で中身を変えられる。[4][5] この性質は便利だが、同じリストを複数の変数が参照していると、一方の変更がもう一方からも見えるため注意が必要である。[4]

### `dict`: キーから値を取り出す対応表

`dict` はキーと値のペアを持つマッピング型である。リストが整数の位置で要素を取り出すのに対し、辞書はキーで値を取り出す。[2][5]

```python
user = {
    "name": "Ada",
    "age": 36,
}
print(user["name"])
```

辞書のキーには、文字列や数値など変更不能な型を使える。リストのような可変オブジェクトはキーにできない。[5] これは、キーが途中で変わると対応表としての整合性が崩れるためである。

## 主要論点

### 1. 型は「使える操作」を決める

型を意識する第一の理由は、値に対して使える操作が型ごとに違うからである。`len("abc")` や `len([1, 2, 3])` は自然だが、`len(123)` は意味を持たない。`"1" + "2"` は文字列連結、`1 + 2` は数値加算であり、同じ `+` でも型によって意味が変わる。[1][2]

### 2. 可変か不変かでバグの出方が変わる

`str` や `int` は不変、`list` や `dict` は可変である。[2][4][5] 可変オブジェクトはその場で中身を変えられるため便利だが、関数に渡したリストや辞書を関数内で変更すると、呼び出し元にも影響する。データを共有するのか、コピーして扱うのかを判断するには型の性質を知る必要がある。

### 3. 真偽値判定は便利だが省略しすぎると曖昧になる

Pythonでは空のリストや空文字列は偽として扱える。[2][4] そのため `if items:` は「リストが空でないなら」という自然な書き方になる。一方で、`None` と空リストを区別したい場面では `if items is None:` と `if not items:` を使い分ける必要がある。`None` は「未設定」、空リストは「設定済みだが中身がない」といった意味の違いを持たせられるからである。[3]

### 4. `float` は近似である

`float` の丸め誤差はPython固有の失敗ではなく、2進浮動小数点表現に由来する。[6] 入門段階では「小数計算には誤差が出ることがある」「等号で厳密比較しないことがある」「金額では別の型を検討する」という3点だけでも覚えておく価値がある。

### 5. 型ヒントは実行時の強制ではなく、意図の記録である

Pythonの型アノテーションは、通常の実行時に関数引数や変数の型を自動で強制しない。[7] しかし、`def add(a: int, b: int) -> int:` のように書くと、読む人や静的解析ツールに「整数を受け取り整数を返すつもりだ」と伝えられる。PEP 484も、Pythonは動的型付け言語のままであり、型ヒントを必須にする意図はないと明示している。[8]

## 信頼できるソースの読み方

このテーマでは、Python本体の仕様・標準ライブラリ・公式チュートリアルが最も強い一次資料になる。型の定義や標準型の挙動は、Python公式ドキュメントの「データモデル」「組み込み型」「組み込み定数」を優先して確認するのがよい。[1][2][3]

型ヒントについては、`typing` モジュールの公式ドキュメントと、仕様の出発点になったPEP 484、現在のPython typing仕様を合わせて読むとよい。[7][8][9] ただし、型ヒント周辺はPythonバージョンごとに記法や推奨が変わるため、実際に書くときは使用しているPythonバージョンの公式ドキュメントを確認する。

入門者向けの説明や日本語の用語確認には、Python公式日本語ドキュメントのチュートリアルが有用である。[4][5] 一方、個人ブログや解説記事は具体例を理解する補助にはなるが、仕様の根拠としては公式資料で裏取りするのが安全である。

## 日本語ソースで確認した点

Python公式日本語チュートリアルで、`str` はテキストを扱う型であること、`list` は角括弧で書く複合データ型であり可変であること、条件式では空のシーケンスが偽になることを確認した。[4]

また、公式日本語チュートリアルのデータ構造章で、`list` の `append()` や `pop()`、リスト内包表記、`dict` がキーでインデックス化されるマッピングであること、辞書キーには変更不能な型が使われることを確認した。[5]

日本語ソースは公式翻訳を中心に使った。現時点では、この入門テーマで日本語の非公式記事を根拠として追加する必要性は低いと判断した。

## 限界と未解決問題

このノートは基本型の整理に絞っているため、`tuple`、`set`、`range`、`bytes`、`decimal.Decimal`、`fractions.Fraction`、ユーザー定義クラス、抽象基底クラス、ジェネリクスなどは詳しく扱っていない。

また、Pythonの型には「実行時の型」と「静的型チェッカーが推論する型」の2つの見方がある。たとえば実行時にはただの `list` でも、型ヒント上は `list[int]` や `list[str]` として区別できる。[7][9] この違いは重要だが、初学段階ではまず実行時の基本型と操作の対応を理解するのが先である。

## 次に学ぶべき概念

- 可変オブジェクトと不変オブジェクト
- 参照、同一性、等価性
- `is` と `==` の違い
- シーケンス型とマッピング型
- `tuple`、`set`、`range`
- `decimal.Decimal` と `fractions.Fraction`
- 型ヒント、`list[int]`、`dict[str, int]`
- `Any` と `object` の違い
- `None` と Optional な値
- クラスとインスタンス

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]
- [[for文の基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- Pythonの型の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/Pythonの型.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "3. Data model - Objects, values and types." Python Documentation. https://docs.python.org/3/reference/datamodel.html

[2] Python Software Foundation. "Built-in Types." Python Documentation. https://docs.python.org/3/library/stdtypes.html

[3] Python Software Foundation. "Built-in Constants." Python Documentation. https://docs.python.org/3/library/constants.html

[4] Python Software Foundation. "3. 形式ばらない Python の紹介." Python 公式日本語ドキュメント. https://docs.python.org/ja/3/tutorial/introduction.html

[5] Python Software Foundation. "5. データ構造." Python 公式日本語ドキュメント. https://docs.python.org/ja/3/tutorial/datastructures.html

[6] Python Software Foundation. "Floating-Point Arithmetic: Issues and Limitations." Python Documentation. https://docs.python.org/3/tutorial/floatingpoint.html

[7] Python Software Foundation. "`typing` - Support for type hints." Python Documentation. https://docs.python.org/3/library/typing.html

[8] Guido van Rossum, Jukka Lehtosalo, and Lukasz Langa. "PEP 484 - Type Hints." Python Enhancement Proposals. https://peps.python.org/pep-0484/

[9] Python Typing Community. "Type system concepts." Static Typing with Python. https://typing.python.org/en/latest/spec/concepts.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式英語ドキュメント、PEP、Python typing仕様、Python公式日本語ドキュメントを確認し、基本型と型を意識する理由を整理した。
