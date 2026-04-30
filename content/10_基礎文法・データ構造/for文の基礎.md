---
title: "for文の基礎"
description: "Pythonのfor文でiterableを順に処理する考え方、range、enumerate、zip、break/continueの使い分けを整理する。"
aliases:
  - "for文の基礎"
  - "Python for文"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - python/制御構文
research_question: "Pythonのfor文では、iterable、range、enumerate、zip、break/continueをどう理解して使い分けるとよいか。"
source_policy: "Python公式リファレンス、公式チュートリアル、標準ライブラリ文書、関連PEPを一次資料として優先し、日本語版公式ドキュメントで用語と説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: active
---

# for文の基礎

## このノートの問い

Pythonの`for`文は、C言語風の「カウンタを増やしながら条件を見る構文」ではなく、iterableから値を1つずつ受け取って処理する構文として理解するのが基本である。このノートでは、`for`文、`range()`、`enumerate()`、`zip()`、`break`、`continue`を、初学者が迷いやすい使い分けに絞って整理する。

## 先に要点

- Pythonの`for`文は、listやstrなどのシーケンスだけでなく、iterable objectからiteratorを作り、そのiteratorが返す要素を順に変数へ代入して本体を実行する構文である[1]。
- `range()`は整数列を表すオブジェクトを返す。終端値は含まれず、`range(5)`は`0, 1, 2, 3, 4`を順に返す[2]。
- 要素とインデックスを同時に使いたいときは、`range(len(seq))`より`enumerate(seq)`を優先すると、読みやすく、対象が一般のiterableでも扱いやすい[2][5]。
- 複数のiterableを並行して処理するときは`zip()`を使う。通常の`zip()`は最短のiterableに合わせて止まるため、長さが一致すべきデータでは`strict=True`を検討する[6][7]。
- `break`は最も内側の`for`または`while`ループを終了し、`continue`は現在の反復の残りを飛ばして次の反復へ進む[1][2]。
- ループ対象のコレクションをループ中に構造変更すると読みにくく、バグになりやすい。必要ならコピーを回すか、新しいコレクションを作る方がよい[2]。

## 背景

Pythonの反復処理は、古典的な配列添字ループよりも「要素そのものを取り出す」書き方を中心に設計されている。公式チュートリアルも、Pythonの`for`文は算術的な数列を前提にしたCやPascalの`for`文とは異なり、シーケンスやその他のiterableの要素を順に処理するものだと説明している[2]。

この設計の中心にあるのがiterator protocolである。PEP 234は、`for`ループの挙動を制御するために、オブジェクトがiteratorを返し、そのiteratorが次の値を返し、終端では`StopIteration`で終了を知らせる仕組みを導入した[4]。実際のコードを書くときに毎回`iter()`や`next()`を直接呼ぶ必要は少ないが、`for x in xs:`の背後では「`xs`からiteratorを得て、値を1つずつ取り出す」と考えると理解しやすい。

## 基本概念

### iterableとiterator

iterableは「順に要素を取り出せる対象」である。Pythonリファレンスでは、`for`文の`in`の右側の式が一度評価され、そこからiteratorが作られ、そのiteratorが返す項目がターゲット変数に代入される、と定義されている[1]。

```python
names = ["Ada", "Grace", "Guido"]

for name in names:
    print(name)
```

この例では、`names`というlistからiteratorが作られ、`"Ada"`、`"Grace"`、`"Guido"`が順に`name`へ代入される。`name`はループのたびに上書きされるので、ループ内で`name = "X"`のように代入しても、次の反復ではiteratorから来た次の値で上書きされる[1]。

### range()

`range()`は整数列を扱うための組み込み型である。典型的には、決まった回数だけ処理したいときや、整数の連番そのものが必要なときに使う。

```python
for i in range(5):
    print(i)
```

出力されるのは`0`から`4`までで、終端の`5`は含まれない[2]。`range(start, stop, step)`の形にすると開始値や増分を指定でき、`step`には負の値も使える[2]。

```python
for i in range(10, 0, -2):
    print(i)
```

`range()`が返すオブジェクトはlistではない。必要な整数を反復時に順に返すため、`list(range(1_000_000))`のように明示的にlist化しない限り、巨大なlistを先に作るわけではない[2][3]。

### enumerate()

要素と連番を同時に使う場合は、`enumerate()`が基本である。

```python
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```

`enumerate(iterable, start=0)`は、カウント値と要素のペアを返すiteratorを作る[5]。開始番号を1にしたい場合は`start=1`を指定する。

```python
for line_no, line in enumerate(lines, start=1):
    print(line_no, line)
```

`range(len(seq))`は「整数の添字を作り、その添字で要素を取り出す」書き方である。要素自体が欲しいだけなら直接`for item in seq:`、インデックスも欲しいなら`enumerate(seq)`の方が意図が明確になる[2][5]。

### zip()

`zip()`は複数のiterableを並行に進め、各iterableから同じ位置の要素を集めたtupleを返す。

```python
names = ["Alice", "Bob", "Carol"]
scores = [82, 95, 74]

for name, score in zip(names, scores):
    print(name, score)
```

通常の`zip()`は、どれか1つのiterableが尽きた時点で止まる[6]。これは意図的に短い方へ合わせたい場合には便利だが、長さが一致していなければならないデータでは、余った要素が黙って捨てられる危険がある。Python 3.10以降では`zip(..., strict=True)`を使うと、長さが違う場合に`ValueError`を送出できる[6][7]。

```python
for name, score in zip(names, scores, strict=True):
    print(name, score)
```

### breakとcontinue

`break`は、現在入っている最も内側のループをその場で終了する[1][2]。

```python
target = 7

for n in range(10):
    if n == target:
        print("found", n)
        break
```

`continue`は、現在の反復の残りを実行せず、次の反復へ進む[1][2]。

```python
for n in range(10):
    if n % 2 == 0:
        continue
    print(n)
```

この例では偶数では`print()`まで進まず、奇数だけが出力される。

## 主要論点

### 1. 「回数」より「対象」を先に考える

Pythonでは、まず「何を順に処理したいのか」を考える。listの要素を処理したいなら`for item in items:`、文字列の文字を処理したいなら`for ch in text:`、辞書のキーと値を処理したいなら`for key, value in mapping.items():`のように、対象に近い形で書く。

```python
prices = {"apple": 120, "banana": 90}

for name, price in prices.items():
    print(name, price)
```

添字が本当に必要なときだけ`enumerate()`を足す。整数の列そのものが欲しいとき、または固定回数の繰り返しが欲しいときに`range()`を使う。

### 2. `range(len(...))`は必要な場面に限定する

`range(len(seq))`は間違いではないが、初学者が多用すると「インデックスで取り出す」発想に寄りすぎる。要素だけを使うなら直接回す。

```python
# よい: 要素だけが必要
for name in names:
    print(name)

# よい: 番号も必要
for i, name in enumerate(names):
    print(i, name)
```

一方、隣り合う要素を比較する、同じlistの別位置を書き換える、添字が計算上の意味を持つ、などの場合は`range(len(seq))`が妥当なこともある。

### 3. `zip()`は「長さが違ったらどうするか」まで考える

`zip(a, b)`は短い方で止まる。この仕様は、片方が無限iteratorの場合や、余りを無視したい処理では役に立つ。しかし、名前リストと点数リストのように対応関係が崩れると困るデータでは、`strict=True`を付けると異常を早く検出できる[6][7]。

```python
names = ["Alice", "Bob"]
scores = [82, 95, 74]

for name, score in zip(names, scores, strict=True):
    print(name, score)
```

この例では`names`と`scores`の長さが違うため、反復中に`ValueError`が発生する。

### 4. `break`と`continue`はループの読み筋を変える

`break`と`continue`は便利だが、使いすぎると処理の流れが追いにくくなる。`break`は「見つかったら探索を終える」、`continue`は「このデータは対象外なので早めに次へ進む」のような、明確な意味があるときに使う。

```python
for user in users:
    if not user["active"]:
        continue

    send_notification(user)
```

このような`continue`は、対象外ケースを先に除外し、本処理のインデントを浅く保つ目的で使える。

### 5. ループ中のコレクション変更に注意する

公式チュートリアルは、同じコレクションを反復しながら変更するコードは正しく書くのが難しいため、コピーを反復するか、新しいコレクションを作る方が分かりやすいと説明している[2]。

```python
# コピーを回して、元の辞書を変更する
for name, status in users.copy().items():
    if status == "inactive":
        del users[name]

# 新しい辞書を作る
active_users = {}
for name, status in users.items():
    if status == "active":
        active_users[name] = status
```

初学者向けには、後者の「新しいコレクションを作る」方が意図を追いやすいことが多い。

## 信頼できるソースの読み方

Python文法・標準組み込み関数については、Python公式ドキュメントが最も強い一次資料である。特に、`for`文そのものの意味は言語リファレンス、初学者向けの説明と慣用的な使い方は公式チュートリアル、`range`、`enumerate`、`zip`などの個別仕様は標準ライブラリ・組み込み型・組み込み関数の文書を見るのがよい[1][2][3][5][6]。

PEPは、現在の仕様そのものを調べる資料としては公式リファレンスより一段下げて読むが、「なぜその機能が入ったのか」「どの問題を解くための設計か」を知る資料として有用である。iterator protocolの背景にはPEP 234、`enumerate()`の導入意図にはPEP 279、`zip(strict=True)`の導入意図にはPEP 618が対応する[4][5][7]。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版で、`for`文、`range()`、`break`、`continue`、ループの`else`、`zip()`の説明を確認した[8][9]。日本語版は学習時の用語確認に有用だが、最新仕様や細かな訳語の確認では英語版の公式リファレンスと組み合わせて読むのが安全である。

今回の範囲では、個人ブログや非公式教材よりも公式ドキュメントの方が一次性・更新性・再現性の点で強いため、本文の主要主張は公式資料に寄せた。

## 限界と未解決問題

- このノートはPython 3系、特に現在の公式ドキュメントに基づく。Python 2系の`range()`、`xrange()`、辞書反復APIなどの歴史的差分は扱わない。
- `for ... else`は`break`と関係が深いが、初学者には混乱しやすいため、このノートでは補足に留めた。探索処理を書く段階で別ノートに分けるとよい。
- iterator protocolの実装、generator、`itertools`、async iterableは、`for`文の基礎から一段進んだ内容として別途扱う。
- NumPyやpandasでは、Pythonの`for`文で1要素ずつ回すより、ベクトル化・列操作を使う方が適切な場面が多い。このノートは標準Pythonの基礎に範囲を限定する。

## 次に学ぶべき概念

- iterableとiteratorの違い
- `iter()`と`next()`
- generatorと`yield`
- list comprehension
- dictの反復、`.keys()`、`.values()`、`.items()`
- `for ... else`
- `itertools`
- 例外処理と`StopIteration`
- 可変オブジェクトとループ中の変更
- Pythonのデータ構造の基礎

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- for文の基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/for文の基礎.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "8. Compound statements - The for statement." Python 3.14 documentation. https://docs.python.org/3/reference/compound_stmts.html#the-for-statement

[2] Python Software Foundation. "4. More Control Flow Tools." Python Tutorial, Python 3.14 documentation. https://docs.python.org/3/tutorial/controlflow.html

[3] Python Software Foundation. "Built-in Types - Sequence Types: list, tuple, range." Python 3.14 documentation. https://docs.python.org/3/library/stdtypes.html#typesseq-range

[4] Ka-Ping Yee, Guido van Rossum. "PEP 234 - Iterators." Python Enhancement Proposals. https://peps.python.org/pep-0234/

[5] Raymond Hettinger. "PEP 279 - The enumerate() built-in function." Python Enhancement Proposals. https://peps.python.org/pep-0279/

[6] Python Software Foundation. "Built-in Functions - enumerate, range, zip." Python 3.14 documentation. https://docs.python.org/3/library/functions.html

[7] Brandt Bucher. "PEP 618 - Add Optional Length-Checking To zip." Python Enhancement Proposals. https://peps.python.org/pep-0618/

[8] Python Software Foundation. "4. その他の制御フローツール." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/tutorial/controlflow.html

[9] Python Software Foundation. "組み込み関数 - enumerate, range, zip." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/library/functions.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式英語ドキュメント、関連PEP、Python公式日本語ドキュメントを確認し、`for`文、`range()`、`enumerate()`、`zip()`、`break`、`continue`を整理した。
