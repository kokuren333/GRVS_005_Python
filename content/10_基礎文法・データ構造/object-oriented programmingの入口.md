---
title: "object-oriented programmingの入口"
description: "Pythonでオブジェクト、状態、振る舞い、責務を整理し、classを使う理由を理解するための入口。"
aliases:
  - "OOPの入口"
  - "オブジェクト指向プログラミングの入口"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - object-oriented-programming
research_question: "オブジェクト、状態、振る舞い、責務を整理し、classを使う理由は何か。"
source_policy: "Python公式ドキュメントを一次資料として優先し、OOP一般概念はOracle公式教材、抽象データ型・Smalltalk史・設計パターンはDOIまたは出版社公式ページで補強した。日本語確認はPython公式日本語ドキュメントを中心にした。"
created: "2026-04-30"
updated: "2026-04-30"
---

# object-oriented programmingの入口

## このノートの問い

Pythonで `class` を学ぶとき、何を「オブジェクト」と呼び、何を「状態」「振る舞い」「責務」として整理すればよいのか。さらに、辞書や関数だけでも書ける処理を、なぜあえて class にまとめるのかを理解する。

## 先に要点

- Pythonでは、プログラム中のデータはオブジェクトまたはオブジェクト間の関係として表される。各オブジェクトは同一性、型、値を持ち、型はそのオブジェクトが支える操作を決める。[1]
- class は「データと機能を組み合わせる方法」であり、新しい型を作り、その型のインスタンスに状態を持たせ、メソッドで状態を扱えるようにする仕組みである。[2]
- OOPの入口では、オブジェクトを「関連する状態と振る舞いを束ねた単位」と見ると理解しやすい。Oracleの公式Java教材も、ソフトウェアオブジェクトを関連する状態と振る舞いのまとまりとして説明している。[3]
- class を使う理由は、コードを「変数の置き場」ではなく「責務を持つ小さな部品」として扱うためである。状態をどこで変更してよいか、どの操作を外に見せるかを class の設計で表現できる。[2][4]
- ただし、Pythonでは属性の隠蔽は強制ではなく規約が中心である。PEP 8 は、public / non-public / subclass API を意識して属性を設計するよう促している。[4]
- データだけを束ねたい場合は `dataclass` がよい入口になる。`dataclass` は型アノテーション付きフィールドから `__init__()` や `__repr__()` などを生成し、状態中心の class を簡潔に書ける。[5]

## 背景

Python入門では、まず [[変数と代入]]、[[Pythonの型]]、[[listの基礎]]、[[dictの基礎]]、[[functionの作り方]] を学ぶことが多い。ここまででも、たとえば「ユーザー」を辞書で表し、関数で処理することはできる。

```python
user = {"name": "Aki", "points": 120}

def add_points(user, amount):
    user["points"] += amount
```

しかし、処理が増えると「どの辞書キーが必要か」「どの関数がどのデータを変更してよいか」「不正な状態をどう防ぐか」が散らばりやすい。class は、この散らばったデータと操作を、ひとつの型と責務にまとめるための道具である。[2]

## 基本概念

### オブジェクト

Pythonの公式データモデルでは、すべてのオブジェクトは同一性、型、値を持つと説明される。[1] 初学者向けに言い換えると、オブジェクトは「プログラム上で扱える具体的なもの」である。

```python
name = "Aki"       # str オブジェクト
scores = [80, 90]  # list オブジェクト
```

`scores` はリストという型を持つオブジェクトであり、`append()` などの操作が使える。`name` は文字列という型を持つオブジェクトであり、文字列用の操作が使える。つまり「型」は、何ができるかを決める重要な情報である。[1]

### 状態

状態とは、そのオブジェクトが今持っているデータである。Pythonの class インスタンスでは、状態は多くの場合 `self.name` や `self.points` のような属性として持つ。[2]

```python
class User:
    def __init__(self, name, points):
        self.name = name
        self.points = points
```

この `User("Aki", 120)` というインスタンスは、`name` と `points` という状態を持つ。

### 振る舞い

振る舞いとは、そのオブジェクトができる操作である。Pythonでは class の中に定義した関数が、インスタンスに結び付くとメソッドとして使われる。[2]

```python
class User:
    def __init__(self, name, points):
        self.name = name
        self.points = points

    def add_points(self, amount):
        if amount < 0:
            raise ValueError("amount must be non-negative")
        self.points += amount
```

`add_points()` は、単に `points` を増やすだけでなく、「負の値は足さない」というルールも一緒に置ける。これにより、状態変更の入口が明確になる。

### 責務

責務とは「その class が何を引き受け、何を引き受けないか」である。たとえば `User` class の責務は、ユーザー名とポイントを保持し、ポイント変更のルールを守ることだと決められる。一方、画面表示、ファイル保存、ネットワーク通信まで `User` に詰め込むと責務が広がりすぎる。

OOPの設計では、class を「便利な変数の箱」ではなく、「関連する状態と振る舞いを持ち、ある責務を果たす単位」として見る。抽象データ型の古典的議論でも、データ表現そのものより、そのデータに対して許される操作をまとめて扱う考え方が重視されている。[6]

### class

class は、同じ性質を持つオブジェクトを作るための型定義である。Python公式チュートリアルは、class を作ると新しい型のオブジェクトを作れるようになり、各インスタンスが状態を持ち、メソッドでその状態を変更できると説明している。[2]

```python
user1 = User("Aki", 120)
user2 = User("Mio", 80)

user1.add_points(30)
print(user1.points)  # 150
print(user2.points)  # 80
```

`user1` と `user2` は同じ `User` class から作られたが、別々の状態を持つインスタンスである。

## 主要論点

### 1. class は「データ + 関数」を同じ責務で束ねる

辞書と関数で書くと、データの形と操作が別々の場所に散らばりやすい。

```python
user = {"name": "Aki", "points": 120}

def add_points(user, amount):
    user["points"] += amount
```

class にすると、「この状態はこの操作で扱う」というまとまりが見える。

```python
class User:
    def __init__(self, name, points):
        self.name = name
        self.points = points

    def add_points(self, amount):
        self.points += amount
```

これは単なる見た目の整理ではない。状態の変更ルール、入力チェック、外に見せる操作を class の中に置けるため、コードを読む人は「このオブジェクトは何を担当するのか」を追いやすくなる。[2][4]

### 2. オブジェクトは「状態を持つもの」だけではない

OOPを学び始めると「現実世界の物を class にする」と説明されがちだが、実務ではそれだけでは足りない。`User` や `Order` のような名詞だけでなく、`CsvReader`、`PriceCalculator`、`RetryPolicy` のように、処理方針やルールを表す class もある。

大事なのは、現実の物に似ているかどうかではなく、関連する状態と振る舞いをひとまとまりの責務として扱うことである。[3]

### 3. Pythonでは「隠す」より「約束を明確にする」

Pythonの class は、JavaやC++のような強い private 属性を中心に設計するものではない。Python公式チュートリアルも、Pythonにはデータ隠蔽を強制する仕組みはなく、隠蔽は規約に基づくと説明している。[2]

そのため、Pythonでは次のように考えるとよい。

- 外から使ってよい属性・メソッドは、普通の名前にする。
- 内部用の属性・メソッドは、`_cache` や `_normalize()` のように先頭アンダースコアを付ける。
- 外部利用者に約束するものは、あとから変えにくい API として扱う。

PEP 8 も、class のメソッドやインスタンス変数を public / non-public / subclass API のどれにするかを決めるように述べている。[4]

### 4. class を使うべき場面と使わなくてよい場面

class を使うべき場面は、状態と振る舞いが一緒に増えていくときである。

- 同じ形のデータを複数作る。
- データに対する操作が複数ある。
- 不正な状態を防ぎたい。
- 関数に渡す引数が増えすぎている。
- その概念に名前を付けると、コードの意図が読みやすくなる。

逆に、1回だけ使う短い処理や、状態を持たない単純な変換なら、[[functionの作り方]] で扱う普通の関数で十分なことが多い。OOPは常に正解ではなく、責務が見えるときに使うと効果が出る。

### 5. dataclass は「状態を持つ class」の入口になる

Pythonの `dataclasses` は、状態中心の class を簡潔に書くための標準ライブラリである。`@dataclass` は、型アノテーション付きフィールドを見て `__init__()` や `__repr__()` などを自動生成する。[5]

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    points: int = 0

    def add_points(self, amount: int) -> None:
        if amount < 0:
            raise ValueError("amount must be non-negative")
        self.points += amount
```

`dataclass` は「データだけの入れ物」に見えるが、メソッドも書ける。したがって、状態と小さな振る舞いをまとめる入口として使いやすい。

### 6. 継承は入口では急がない

OOPというと継承を思い浮かべやすいが、入口で最初に理解すべきなのは継承よりも、オブジェクト、状態、振る舞い、責務である。Python公式チュートリアルは継承も class 機構の標準機能として説明しているが、初学段階では「共通化したいからすぐ継承」ではなく、「この class は何の責務を持つのか」を先に考える方が混乱しにくい。[2]

デザインパターンの古典的文献も、再利用可能なオブジェクト指向設計では、問題に対する名前付きの設計解を扱う。これは、単に継承を多用する話ではなく、役割や協調関係を設計する話である。[8]

## 信頼できるソースの読み方

Pythonで class を理解する一次資料は、Python公式ドキュメントの「データモデル」と「クラス」である。[1][2] 「オブジェクトとは何か」「class は何を作るのか」「属性・メソッド・インスタンス変数はどう働くのか」は、まずここで確認する。

OOP一般の説明は、言語ごとに用語の強調点が違う。OracleのJava公式教材は、オブジェクトを状態と振る舞いのまとまりとして説明しており、初学者向けの概念整理に使いやすい。[3] ただし、Javaの access modifier や interface の説明を、そのままPythonに移植しない方がよい。Pythonでは公開・非公開の扱いが規約中心だからである。[2][4]

責務や抽象化の背景を深く確認するには、抽象データ型やSmalltalkの歴史的資料が役に立つ。[6][7] ただし、入口ノートでは歴史的定義を暗記するより、実際に「状態と振る舞いをどの責務にまとめるか」を読めるようになることを優先する。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントで「クラスはデータと機能を組み合わせる方法」「インスタンスは状態を保持する属性を持てる」「メソッドで状態を変更できる」と確認した。[2] また、Python公式日本語ドキュメントのデータモデルで、オブジェクトが同一性・型・値を持つこと、型がサポートする操作を決めることを確認した。[1]

日本語の個人ブログや入門記事は具体例の補助にはなるが、今回のノートでは仕様・用語の根拠としては使わなかった。Pythonの挙動と用語は公式ドキュメントで確認できるためである。

## 限界と未解決問題

このノートはOOPの入口として、class を使う理由を「状態、振る舞い、責務の整理」に絞っている。継承、多態性、抽象基底クラス、プロトコル、コンポジション、デザインパターン、依存性注入までは詳しく扱っていない。

また、Pythonでは関数型の書き方、モジュール分割、辞書、`dataclass`、`NamedTuple`、`TypedDict` など、class 以外にも設計の選択肢がある。したがって「class を使えばよい」ではなく、「状態と振る舞いを同じ責務にまとめる必要があるか」を毎回判断する必要がある。

## 次に学ぶべき概念

- インスタンス変数とクラス変数
- `self` の意味
- `__init__()` と初期状態
- メソッドと関数の違い
- public / non-public 属性
- `@dataclass`
- 可変オブジェクトと共有状態
- 継承より先にコンポジション
- 抽象データ型
- ダックタイピングとプロトコル

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- object-oriented programmingの入口の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/object-oriented programmingの入口.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "3. Data model - Objects, values and types." Python 3.14.4 documentation. https://docs.python.org/3/reference/datamodel.html ; 日本語版: "3. データモデル." https://docs.python.org/ja/3/reference/datamodel.html

[2] Python Software Foundation. "9. Classes." Python 3.14.4 documentation. https://docs.python.org/3/tutorial/classes.html ; 日本語版: "9. クラス." https://docs.python.org/ja/3/tutorial/classes.html

[3] Oracle. "Lesson: Object-Oriented Programming Concepts." The Java Tutorials. https://docs.oracle.com/javase/tutorial/java/concepts/

[4] van Rossum, Guido; Warsaw, Barry; Coghlan, Nick. "PEP 8 - Style Guide for Python Code." Python Enhancement Proposals. https://peps.python.org/pep-0008/

[5] Python Software Foundation. "`dataclasses` - Data Classes." Python 3.14.4 documentation. https://docs.python.org/3/library/dataclasses.html ; 日本語版: "dataclasses --- データクラス." https://docs.python.org/ja/3/library/dataclasses.html

[6] Liskov, Barbara H.; Zilles, Stephen N. "Programming with Abstract Data Types." SIGPLAN Symposium on Very High Level Languages, 1974. DOI: https://doi.org/10.1145/800233.807045

[7] Kay, Alan C. "The Early History of Smalltalk." ACM SIGPLAN Notices 28(3), 1993. DOI: https://doi.org/10.1145/155360.155364

[8] Gamma, Erich; Helm, Richard; Johnson, Ralph; Vlissides, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley Professional, 1994/1995. Publisher page: https://www.pearson.com/en-us/subject-catalog/p/Gamma-Design-Patterns-Elements-of-Reusable-Object-Oriented-Software/P200000009480

## 更新ログ

- 2026-04-30: 初稿作成。Python公式ドキュメント、Oracle公式OOP教材、抽象データ型とSmalltalkのDOI付き文献、デザインパターンの出版社公式情報を確認し、classを使う理由を状態・振る舞い・責務の観点から整理した。
