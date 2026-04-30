---
title: "functionの作り方"
description: "Pythonの関数を、引数、戻り値、デフォルト引数、関数分割、再利用しやすい処理設計の観点から整理する。"
aliases:
  - "Python 関数の作り方"
  - "defの使い方"
  - "関数設計の基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "Pythonで関数を作るとき、引数、戻り値、デフォルト引数、関数分割、再利用しやすい処理設計をどう整理すればよいか。"
source_policy: "Python公式ドキュメント、Python公式日本語訳、PEP 8、PEP 257、PEP 484、python.jpの入門資料を優先し、個人ブログは使わない。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# functionの作り方

## このノートの問い

Pythonで`def`を使って関数を作るとき、引数、戻り値、デフォルト引数をどう考えればよいか。さらに、長い処理をどこで関数に分けると再利用しやすくなるのかを整理する。

## 先に要点

- 関数は`def 関数名(引数):`で定義し、インデントされた本体に処理を書く。`def`の後には関数名と仮引数リストが必要で、本体は次の行からインデントして書く[1]。
- 引数は「外から渡す値」、戻り値は「関数が外へ返す値」と考える。`return 式`は1つの値を返し、`return`がない関数や式なしの`return`は`None`を返す[1][7]。
- 再利用しやすい関数は、画面表示や入力よりも「計算して値を返す」形に寄せると使い回しやテストがしやすい。Pythonチュートリアルでも、出力する関数とリストを返す関数を分けて例示している[1]。
- デフォルト引数は、省略できる引数を作る仕組みだが、デフォルト値は関数定義時に1回だけ評価される。`[]`や`{}`のような変更可能オブジェクトをデフォルト値にすると呼び出し間で共有されるため、通常は`None`を使って関数内で新しく作る[1][2][7]。
- 関数分割の基本は、「名前を付けたいまとまり」「同じ処理を複数回使う部分」「入力、変換、出力の境目」を切り出すこと。長いプログラムでは、関数をモジュールに置いて複数のプログラムからimportできる[3][8]。
- 公開する関数には、何をして何を返すかをdocstringで説明する。PEP 257は、関数docstringに振る舞い、引数、戻り値、副作用、例外、呼び出し条件を書くことを勧めている[5]。

## 背景

プログラムが短いうちは、上から順番に処理を書くだけでも動く。しかし、処理が増えると「同じ計算を何度も書く」「途中の変数が増えすぎる」「どこで何をしているかわからない」という問題が出る。関数は、この問題を減らすために、処理に名前を付けて再利用できる単位にする仕組みである。

Python公式チュートリアルでは、関数を定義すると、その名前が関数オブジェクトを指すようになると説明している[1]。つまり関数は、ただの構文上のまとまりではなく、名前で呼び出せるオブジェクトでもある。この性質が、別名への代入、モジュールからのimport、テスト対象としての利用につながる。

## 基本概念

### 最小の関数

```python
def greet(name):
    return f"こんにちは、{name}さん"
```

`name`は仮引数で、呼び出し時に渡される値を受け取る。`greet("Aki")`のように呼ぶと、`name`には`"Aki"`が入り、`return`の式が戻り値になる。

### 引数

引数は、関数の外から中へ渡す情報である。たとえば税込価格を計算する関数なら、価格と税率を外から渡せるようにする。

```python
def total_price(price, tax_rate):
    return int(price * (1 + tax_rate))
```

この関数は、価格や税率を関数の中に固定していないため、別の商品や別の税率にも使える。再利用しやすい関数では、「変わる値」を引数にし、「変わらない計算手順」を関数本体に置く。

### 戻り値

戻り値は、関数の外へ返す結果である。`print()`で表示するだけの関数は、その場では便利だが、結果を別の計算に使いにくい。計算関数はまず値を返し、表示は呼び出し側で行うと分割しやすい。

```python
def discount_price(price, rate):
    return int(price * (1 - rate))

price = discount_price(1200, 0.2)
print(price)
```

Pythonでは、`return`文に式を書けばその値が返る。式なしの`return`、または関数末尾まで到達した場合は`None`が返る[1][7]。

### デフォルト引数

デフォルト引数は、よく使う値を省略可能にする仕組みである。

```python
def add_tax(price, tax_rate=0.1):
    return int(price * (1 + tax_rate))
```

`add_tax(1000)`なら税率`0.1`が使われ、`add_tax(1000, 0.08)`なら渡した値が使われる。Python公式チュートリアルは、デフォルト値により、定義上の引数より少ない個数で呼べる関数を作れると説明している[1][7]。

ただし、変更可能な値をデフォルト値にしない。

```python
# 避ける
def append_item(item, items=[]):
    items.append(item)
    return items

# 通常はこちら
def append_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

デフォルト値は関数定義時に1回だけ評価されるため、リストや辞書を置くと呼び出し間で同じオブジェクトを共有する[1][2]。この挙動は意図的にキャッシュなどへ使う場合もあるが、入門段階ではバグの原因になりやすい。

## 主要論点

### 1. 関数は「1つの目的」を持たせる

関数名を見て何をするか説明できない場合、その関数は複数の目的を抱えている可能性が高い。たとえば、入力を読む、計算する、表示する、ファイルに保存する、という処理を1つにまとめると再利用しにくい。

```python
def calculate_average(scores):
    return sum(scores) / len(scores)

def format_average(average):
    return f"平均点: {average:.1f}"
```

このように「計算」と「表示用の整形」を分けると、平均点だけを別の処理に使える。関数分割は、コードの行数を減らすためだけではなく、処理の責任を分けるために行う。

### 2. 引数は少なく、意味がわかる名前にする

引数が多すぎる関数は、呼び出し側が何を渡しているのかわかりにくい。Pythonには位置引数、キーワード引数、キーワード専用引数などがあり、呼び出し方を制限して可読性を上げられる[1]。

```python
def create_user(name, age, *, is_admin=False):
    return {
        "name": name,
        "age": age,
        "is_admin": is_admin,
    }
```

`*`より後ろの`is_admin`はキーワードで指定する必要がある。`create_user("Aki", 20, is_admin=True)`のように書かせることで、真偽値の意味が読みやすくなる。

### 3. 戻り値は次の処理で使いやすい形にする

戻り値は、呼び出し側が次に何をしたいかから決める。複数の値を返したい場合はタプル、名前を付けたい場合は辞書やdataclassなどを検討する。入門段階では、まず「関数が何を返すのか」を一貫させることが重要である。

```python
def split_name(full_name):
    family_name, given_name = full_name.split(" ", maxsplit=1)
    return family_name, given_name
```

成功時は文字列、失敗時は`False`、別の場合は`None`のように戻り値の型が混ざると、呼び出し側の条件分岐が複雑になる。`None`を返すなら「見つからない場合は`None`」のように意味を固定する。

### 4. 型ヒントは設計メモとして使える

型ヒントは、Python実行時に常に強制されるものではないが、関数が受け取る値と返す値の意図を読み手やツールに伝えられる[6][10]。PEP 484も、Pythonを動的型付け言語のままにしつつ、静的解析のための標準語彙を与えるものとして型ヒントを位置づけている[6]。

```python
def total_price(price: int, tax_rate: float = 0.1) -> int:
    return int(price * (1 + tax_rate))
```

入門段階では、すべての小さな関数に型ヒントを強制するよりも、外から呼ばれる関数、引数の意味を間違えやすい関数、戻り値が複雑な関数から付けるとよい。

### 5. モジュールに分けると再利用しやすくなる

Python公式チュートリアルは、プログラムが長くなると保守しやすくするために複数ファイルへ分けたくなり、便利な関数をコピーせず複数プログラムで使うためにモジュールがあると説明している[3][8]。

たとえば、価格計算を`price_utils.py`に置くと、別のファイルからimportできる。

```python
# price_utils.py
def add_tax(price, tax_rate=0.1):
    return int(price * (1 + tax_rate))
```

```python
# main.py
from price_utils import add_tax

print(add_tax(1000))
```

同じ処理をコピーして貼り付けるより、1か所の関数を直すほうが保守しやすい。

## 信頼できるソースの読み方

Pythonの関数については、まずPython公式ドキュメントを読むのが最も強い。構文、引数、戻り値、デフォルト引数、特殊引数、docstring、モジュールは公式チュートリアルにまとまっている[1][3]。可変デフォルト引数の落とし穴は、公式FAQにも独立した項目があるため、入門記事より公式FAQを優先する[2]。

コーディング規約やドキュメントの書き方は、PEP 8とPEP 257を参照する。PEP 8は`lambda`を名前に代入するより`def`文を使うほうがトレースバックなどで有用だと説明している[4]。PEP 257はdocstringの慣習を示す資料であり、構文仕様ではないが、公開関数の説明を書く基準として有用である[5]。

型ヒントは、PEP 484と`typing`公式ドキュメントを読む。型ヒントは設計を伝える助けになるが、Python本体がすべてを実行時に強制するわけではないため、「実行時チェック」と混同しない[6][10]。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメント日本語訳で、関数定義、`return`、デフォルト引数、デフォルト値が1回だけ評価される注意点、モジュールによる再利用を確認した[7][8]。英語版と同じ公式ドキュメントの翻訳なので、用語確認と初学者向け説明に使いやすい。

また、python.jpの「ゼロからのPython入門講座」では、`def 関数名(引数名1, 引数名2, ...):`という形式、関数本体のインデント、引数を使って計算し結果を返す流れが日本語で説明されている[9]。これはPython公式仕様そのものではないが、日本語の入門補助資料として信頼しやすい。

## 限界と未解決問題

このノートは、入門者が`def`で関数を作るための設計メモであり、デコレータ、クロージャ、ジェネレータ、非同期関数、再帰、例外設計、単体テスト、パッケージ設計までは詳しく扱わない。関数分割の粒度も、プロジェクト規模、チーム規約、テスト方針によって変わる。

また、型ヒントの最適な書き方はPythonバージョンで変化する。実際のコードでは、利用しているPythonの公式ドキュメントと型チェッカーの仕様を確認する必要がある。

## 次に学ぶべき概念

- スコープとローカル変数
- `None`と戻り値の設計
- 位置引数、キーワード引数、キーワード専用引数
- `*args`と`**kwargs`
- 可変オブジェクトと不変オブジェクト
- 型ヒントと`typing`
- docstringの書き方
- モジュールとimport
- 単体テスト
- 例外処理

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- functionの作り方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/functionの作り方.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "4. More Control Flow Tools - Defining Functions / More on Defining Functions." Python 3.14.4 documentation. https://docs.python.org/3/tutorial/controlflow.html

[2] Python Software Foundation. "Programming FAQ - Why are default values shared between objects?" Python documentation. https://docs.python.org/3/faq/programming.html#why-are-default-values-shared-between-objects

[3] Python Software Foundation. "6. Modules." Python 3.14.4 documentation. https://docs.python.org/3/tutorial/modules.html

[4] van Rossum, Guido; Warsaw, Barry; Coghlan, Nick. "PEP 8 - Style Guide for Python Code." Python Enhancement Proposals. https://peps.python.org/pep-0008/

[5] Goodger, David; van Rossum, Guido. "PEP 257 - Docstring Conventions." Python Enhancement Proposals. https://peps.python.org/pep-0257/

[6] van Rossum, Guido; Lehtosalo, Jukka; Langa, Lukasz. "PEP 484 - Type Hints." Python Enhancement Proposals. https://peps.python.org/pep-0484/

[7] Python Software Foundation. "4. その他の制御フローツール - 関数を定義する / 関数定義についてもう少し." Python 3.14.4 ドキュメント日本語訳. https://docs.python.org/ja/3/tutorial/controlflow.html

[8] Python Software Foundation. "6. モジュール." Python 3.14.4 ドキュメント日本語訳. https://docs.python.org/ja/3/tutorial/modules.html

[9] python.jp. "関数の定義: ゼロからのPython入門講座." https://www.python.jp/train/function/index.html

[10] Python Software Foundation. "typing - Support for type hints." Python 3.14.4 documentation. https://docs.python.org/3/library/typing.html

## 更新ログ

- 2026-04-30: 初稿作成。Python公式ドキュメント、公式日本語訳、PEP 8、PEP 257、PEP 484、python.jpを確認し、引数、戻り値、デフォルト引数、関数分割、再利用しやすい処理設計を整理した。
