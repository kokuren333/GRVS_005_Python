---
title: "if文と条件分岐"
description: "Pythonのif文、比較演算、論理演算、truthy/falsy、分岐設計を整理するノート。"
aliases:
  - "if文と条件分岐"
  - "Pythonの条件分岐"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 制御構文
research_question: "比較演算、論理演算、truthy/falsy、分岐の設計をどう整理すればよいか。"
source_policy: "Python公式ドキュメント、言語リファレンス、PEPを一次資料として優先し、日本語版公式ドキュメントで訳語と初学者向け説明を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# if文と条件分岐

## このノートの問い

Pythonで条件分岐を書くとき、`if` / `elif` / `else`、比較演算、論理演算、truthy/falsyをどう理解すればよいか。さらに、読みやすく誤解されにくい分岐にするには、どのように条件を設計すればよいか。

## 先に要点

- `if`文は、条件式を上から順に評価し、最初に真になった節だけを実行する。どれも真でなく、`else`があれば`else`節を実行する[1][2]。
- `elif`は「else if」の略で、複数条件を横に並べ、過剰なネストを避けるために使う[1]。
- 比較演算には`<`, `<=`, `>`, `>=`, `==`, `!=`, `is`, `is not`があり、`x < y <= z`のような連鎖比較もできる[3]。
- `and`と`or`は短絡評価を行い、必ず`True`/`False`を返すのではなく、評価されたオペランドそのものを返す[3]。
- Pythonでは、ほぼすべてのオブジェクトを真理値判定に使える。`None`、`False`、数値のゼロ、空のシーケンスやコレクションなどは偽と判定される[3]。
- `None`との比較は`==`ではなく`is` / `is not`を使う。`if x`と`if x is not None`は意味が違うため、値の有無と空・ゼロの判定を混同しない[4]。
- 分岐設計では、「条件の意味が読めること」「例外的な条件を先に処理すること」「同じ対象への多分岐では`elif`や`match`を検討すること」が重要になる[1][5]。

## 背景

条件分岐は、プログラムの実行経路を変える基本構文である。Pythonの`if`文は、C系言語のような波括弧ではなく、コロンとインデントでブロックを表す。これは見た目の整形ではなく構文そのものなので、分岐の読みやすさはインデント設計とほぼ直結する。

Pythonでは条件式の結果が明示的な`True` / `False`でなくてもよい。リスト、文字列、辞書、数値、`None`などをそのまま条件に置けるため、簡潔に書ける一方で、「空なら偽」「ゼロなら偽」「`None`なら偽」という複数の意味が一つの`if x:`に混ざりやすい[3][4]。

## 基本概念

### if / elif / else

基本形は次のとおり。

```python
if score >= 80:
    grade = "A"
elif score >= 60:
    grade = "B"
else:
    grade = "C"
```

この例では、`score >= 80`が真なら最初のブロックだけを実行し、後続の`elif`や`else`は評価されない。`if`文は条件式を一つずつ評価し、真になった節の処理を一つ選ぶ構文である[2]。

`elif`は条件が互いに排他的、または「上から順に優先順位を持って判定したい」場合に向いている。独立した条件をすべて確認したい場合は、`elif`ではなく複数の`if`を使う。

```python
# どれか一つだけ分類する
if temperature >= 35:
    label = "猛暑"
elif temperature >= 30:
    label = "真夏日"
else:
    label = "通常"

# 複数の警告を同時に付けたい
warnings = []
if temperature >= 35:
    warnings.append("高温")
if humidity >= 80:
    warnings.append("高湿度")
```

### 比較演算

代表的な比較演算は次のとおり。

| 演算子 | 意味 | 例 |
|---|---|---|
| `<` | より小さい | `age < 20` |
| `<=` | 以下 | `score <= 100` |
| `>` | より大きい | `price > 0` |
| `>=` | 以上 | `level >= 5` |
| `==` | 値として等しい | `name == "Alice"` |
| `!=` | 値として等しくない | `status != "done"` |
| `is` | 同じオブジェクトである | `value is None` |
| `is not` | 同じオブジェクトでない | `value is not None` |

Pythonでは比較を連鎖できる。`0 <= x <= 100`は「`x`が0以上100以下」という範囲チェックとして読める。公式ドキュメントでは、連鎖比較はおおむね`x < y and y <= z`のような意味を持つが、中間の式は一度だけ評価されると説明されている[3]。

```python
if 0 <= score <= 100:
    print("有効な点数")
```

`==`と`is`は別物である。`==`は値の等価性を調べ、`is`はオブジェクトの同一性を調べる。`None`、`True`、`False`のようなシングルトンと比較するときは、PEP 8が`is` / `is not`を推奨している[4]。

```python
if user_id is None:
    print("ログインしていない")
```

### 論理演算

Pythonの論理演算子は`and`、`or`、`not`である。

```python
if is_member and total >= 3000:
    discount = 0.1

if role == "admin" or role == "owner":
    can_edit = True

if not errors:
    print("エラーなし")
```

`and`と`or`は短絡評価を行う。`x and y`では`x`が偽なら`y`を評価しない。`x or y`では`x`が真なら`y`を評価しない[3]。そのため、後半に重い処理や存在前提のアクセスを書く場合は、前半で安全性を確保できる。

```python
if user is not None and user.is_active:
    print("有効なユーザー")
```

ただし、`and`と`or`は常に真偽値を返すわけではない。`x or default`は、`x`が真なら`x`そのもの、偽なら`default`を返す[3]。

```python
name = input_name or "名無し"
```

この書き方は便利だが、空文字を意図的な入力として扱いたい場合には誤る。`None`だけをデフォルト扱いにしたいなら、明示的に分ける。

```python
name = "名無し" if input_name is None else input_name
```

### truthy / falsy

Pythonでは、任意のオブジェクトを`if`や`while`の条件、論理演算のオペランドとして真理値判定できる[3]。主なfalsyな値は次のとおり。

| 分類 | falsyな例 |
|---|---|
| 偽を表す定数 | `False`, `None` |
| 数値のゼロ | `0`, `0.0`, `0j` |
| 空のシーケンス | `""`, `[]`, `()`, `range(0)` |
| 空のコレクション | `{}`, `set()` |

それ以外の多くの値はtruthyである。独自クラスでは、`__bool__()`が`False`を返す場合、または`__len__()`が0を返す場合にfalsyと判定される[3]。

```python
if items:
    print("要素がある")
else:
    print("空")
```

この書き方はPythonらしいが、条件の意味が「空でない」なのか「値が設定済み」なのかを考える必要がある。PEP 8は、`None`かどうかを調べたいときに`if x`と書くと、空のコンテナやゼロも偽になってしまう点に注意を促している[4]。

```python
# 値がNoneでないことを確認したい
if result is not None:
    handle(result)

# 空でないことを確認したい
if result:
    handle(result)
```

## 主要論点

### 1. 条件は「何を判定しているか」が読める形にする

`if data:`は短く書けるが、`data`が空でないことを確認しているのか、`None`でないことを確認しているのか、呼び出し側の契約を知らないと曖昧になる。分岐の条件は、値の種類に応じて明示性を変える。

```python
# 入力が未指定かどうか
if keyword is None:
    keyword = default_keyword

# 入力が空文字かどうか
if keyword == "":
    raise ValueError("keyword must not be empty")
```

### 2. 範囲チェックは連鎖比較で自然に書ける

`0 <= score <= 100`は、数学の区間表記に近く、`score >= 0 and score <= 100`より読みやすいことが多い。Pythonの比較演算は連鎖でき、途中の式を一度だけ評価する仕様になっている[3]。

```python
if not 0 <= score <= 100:
    raise ValueError("score must be between 0 and 100")
```

### 3. ガード節で異常系を先に出す

分岐が深くなると、正常系が読みにくくなる。関数の冒頭で「処理できない条件」を返す、または例外にすることで、以降の処理を平らにできる。

```python
def calculate_discount(total: int, is_member: bool) -> int:
    if total < 0:
        raise ValueError("total must be non-negative")

    if not is_member:
        return 0

    if total >= 10000:
        return 1000
    if total >= 3000:
        return 300
    return 0
```

これは言語仕様そのものというより設計上の慣習だが、`elif`で過剰なインデントを避けられるという公式チュートリアルの説明とも整合する[1]。

### 4. `and` / `or`の返り値を条件式以外で使うときは慎重にする

`value or default`は便利だが、`0`や空文字もdefaultに置き換えてしまう。truthy/falsyを使った短縮は、「falsyな値をすべて未指定扱いにしてよい」場合に限る。

```python
# 0を有効な値として扱うなら、この書き方は危険
limit = user_limit or 100

# Noneだけを未指定扱いにする
limit = 100 if user_limit is None else user_limit
```

### 5. 同じ値の多分岐ではmatchも候補になる

Python 3.10以降では`match`文が使える。公式チュートリアルは、同じ値を複数の定数、型、属性などと比べる場合に`match`が有用なことがあると説明している[1][5]。ただし、初学段階ではまず`if` / `elif` / `else`で条件式を読めるようにするのが先でよい。

```python
match status_code:
    case 200:
        message = "OK"
    case 404:
        message = "Not Found"
    case _:
        message = "Other"
```

## 信頼できるソースの読み方

このテーマでは、Pythonの言語仕様と標準的な書き方が中心になるため、一次資料としてPython公式ドキュメントを最優先した。構文そのものは「Python Language Reference」、初学者向けの説明は「Python Tutorial」、truthy/falsy・比較・ブール演算は「Built-in Types」を読むのがよい[1][2][3]。

書き方の推奨は仕様ではなくスタイルの問題を含むため、PEP 8を参照した。特に、`None`との比較を`is` / `is not`で行うこと、`if x`と`if x is not None`の違いに注意することは、実務上のバグ予防に直結する[4]。

日本語の確認にはPython公式ドキュメント日本語版を使った。日本語訳は訳語確認に有用だが、最新バージョン差分や細部で迷う場合は英語版の現行ドキュメントも併読するのが安全である[6][7]。

## 日本語ソースで確認した点

- Python公式日本語チュートリアルで、`elif`が「else if」の短縮であり、過剰なインデントを避けるのに役立つという説明を確認した[6]。
- Python公式日本語ライブラリリファレンスで、`None`、`False`、数値のゼロ、空のシーケンスやコレクションが偽と判定されることを確認した[7]。
- Python公式日本語言語リファレンスで、`if`文が式を順に評価し、最初に真になった節だけを実行する構文であることを確認した[8]。

## 限界と未解決問題

- このノートはPythonの基本構文に焦点を当てている。NumPy配列、pandasのSeries、SQLAlchemyの条件式のように、真理値判定が独自に制限・拡張されるライブラリについては扱っていない。
- 「読みやすい分岐設計」は仕様だけでは決まらない。チームの規約、型ヒント、テスト方針、例外設計によって最適解が変わる。
- `match`文、例外処理、早期return、ポリモーフィズムによる分岐削減は、別ノートで扱うべき発展テーマである。

## 次に学ぶべき概念

- ループと`break` / `continue`
- 関数と早期return
- 例外処理と`try` / `except`
- `match`文とパターンマッチング
- 型ヒントと`Optional`
- `None`とnullオブジェクトパターン
- テストしやすい条件分岐
- ガード節
- ブール代数の基本

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- if文と条件分岐の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/if文と条件分岐.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "4. More Control Flow Tools - Python 3 documentation." https://docs.python.org/3/tutorial/controlflow.html

[2] Python Software Foundation. "8. Compound statements - The Python Language Reference." https://docs.python.org/3/reference/compound_stmts.html#if

[3] Python Software Foundation. "Built-in Types - Truth Value Testing, Boolean Operations, Comparisons." https://docs.python.org/3/library/stdtypes.html#truth-value-testing

[4] Python Software Foundation. "PEP 8 - Style Guide for Python Code." https://peps.python.org/pep-0008/

[5] Python Software Foundation. "PEP 634 - Structural Pattern Matching: Specification." https://peps.python.org/pep-0634/

[6] Python Software Foundation. "4. その他の制御フローツール - Python 3.12.13 ドキュメント." https://docs.python.org/ja/3.12/tutorial/controlflow.html

[7] Python Software Foundation. "組み込み型 - 真理値判定 - Python 3.12.13 ドキュメント." https://docs.python.org/ja/3.12/library/stdtypes.html#truth-value-testing

[8] Python Software Foundation. "8. 複合文 - if文 - Python 3 ドキュメント." https://docs.python.org/ja/3/reference/compound_stmts.html#if

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、PEP 8、日本語版公式ドキュメントを確認し、比較演算、論理演算、truthy/falsy、分岐設計を整理した。
