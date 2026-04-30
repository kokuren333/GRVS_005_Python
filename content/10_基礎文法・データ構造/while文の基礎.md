---
title: "while文の基礎"
description: "Pythonのwhile文について、条件が真である限り繰り返す仕組み、無限ループ、終了条件、break・continue・elseの扱いを整理する。"
aliases:
  - "while文"
  - "Python while"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 制御構文
research_question: "条件が続く限り処理するwhile文、無限ループ、終了条件をどう整理すればよいか。"
source_policy: "Python公式ドキュメントの言語リファレンス、チュートリアル、標準ライブラリ文書を一次資料として優先し、日本語公式翻訳で用語と説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# while文の基礎

## このノートの問い

Pythonの `while` 文は「条件が真である限り、同じ処理を繰り返す」ための制御構文である。では、条件式はいつ評価され、どのように終わり、無限ループはどう扱えばよいのか。特に、終了条件、`break`、`continue`、`else`、真理値判定をまとめて理解する。

## 先に要点

- `while 条件式:` は、条件式が真である間、インデントされたブロックを繰り返し実行する構文である[1]。
- 条件式はループに入る前と各反復の前に評価される。最初から偽なら本体は一度も実行されない[1]。
- `while` の終了方法は大きく分けて、条件式が偽になる、`break` で抜ける、`return` や例外などで外へ出る、の3つである[1][2]。
- `while True:` は意図的な無限ループを作る代表的な書き方だが、通常は本体の中に `break`、`return`、例外、外部割り込みなどの出口を設計する[2]。
- Pythonでは、`False`、`None`、数値のゼロ、空文字列、空リスト、空辞書などは条件式で偽として扱われる[3][7]。
- `continue` は現在の反復の残りを飛ばして、次の条件判定へ戻る。`break` はループを終了し、`while` の `else` 節は `break` なしで条件が偽になったときに実行される[1][2]。

## 背景

プログラムでは「ユーザーが有効な入力をするまで聞き続ける」「在庫が残っている間だけ処理する」「ファイルから読める行がある間だけ読む」のように、繰り返す回数が事前に固定できない場面がある。このとき、`for` 文のように決まった iterable を順番に処理するよりも、「条件が成り立つか」を基準にする `while` 文が自然である。

Pythonのチュートリアルでも、フィボナッチ数列を一定値未満の間だけ出力する例として `while a < 10:` が紹介されている[8]。この例では、`a` と `b` を毎回更新することで、いつか `a < 10` が偽になり、ループが終わる。

```python
a, b = 0, 1

while a < 10:
    print(a)
    a, b = b, a + b
```

## 基本概念

### while文の形

Pythonの言語リファレンスでは、`while` 文は次の形で定義されている[1]。

```python
while 条件式:
    処理
else:
    breakせずに終わったときの処理
```

`else` 節は省略できる。入門段階ではまず、次の最小形を押さえればよい。

```python
count = 0

while count < 3:
    print(count)
    count += 1
```

このコードでは、`count < 3` が真である限り `print(count)` と `count += 1` が実行される。`count` が `3` になると条件式が偽になり、ループが終わる。

### 終了条件

`while` 文を書くときは、「何をしたら条件が偽になるか」を先に決める。上の例では `count += 1` がなければ `count` はずっと `0` のままで、`count < 3` が真のままになる。

```python
count = 0

while count < 3:
    print(count)
    # count を更新しないので終わらない
```

終了条件は、単に条件式を書くだけでなく、ループ本体の中で状態を更新して、その条件に近づける設計まで含む。ここでいう状態とは、カウンタ、残り件数、ユーザー入力、読み込み結果、検索対象リストなどである。

### 真理値判定

`while items:` のように、比較演算子を明示せずにオブジェクトを条件式に置くこともできる。Pythonでは、どのオブジェクトも `if` や `while` の条件として真理値判定できる[3][7]。

代表的に偽として扱われる値は、`False`、`None`、`0`、`0.0`、`""`、`[]`、`{}`、`set()`、`range(0)` などである[3][7]。

```python
tasks = ["write", "review", "publish"]

while tasks:
    task = tasks.pop(0)
    print(task)
```

この例では、`tasks` が空リストになると偽として扱われ、ループが終了する。リストの性質は [[listの基礎]] と合わせて読むと理解しやすい。

## 主要論点

### 1. whileは「回数」より「条件」で考える

`while` 文は「3回繰り返す」よりも、「条件が成り立つ間だけ繰り返す」と考える構文である。もちろんカウンタを使えば回数指定もできるが、その場合でも本質は `count < 3` という条件式である。

```python
count = 0

while count < 3:
    print("hello")
    count += 1
```

回数が決まっているだけなら、多くの場合は `for` 文と `range()` の方が読みやすい。`while` が特に有効なのは、終了が「入力内容」「探索結果」「外部状態」「途中の判定」によって決まる場合である。

### 2. 無限ループは悪ではないが、出口が必要

`while True:` は条件式が常に真なので、そのままでは無限ループになる。Pythonチュートリアルにも `while True: pass` の例があり、これはキーボード割り込みを待つビジーウェイトとして示されている[2][6]。ただし、通常のアプリケーションコードではCPUを無駄に使うため、何もしない無限ループは避ける。

意図的な無限ループでは、内部に出口を置く。

```python
while True:
    text = input("qで終了: ")

    if text == "q":
        break

    print(text)
```

この形は、「入力を受け取るまでは続けるが、特定の入力で終わる」という構造を表せる。`while True` を見たら、必ず「どこで抜けるのか」を探す。

### 3. breakとcontinueは流れを変える

`break` は、内側の `for` または `while` ループから抜ける文である[2][6]。

```python
count = 0

while count < 10:
    if count == 5:
        break
    print(count)
    count += 1
```

この例は `count == 5` になった時点で終わる。一方、`continue` はループ全体を終わらせるのではなく、現在の反復の残りを飛ばして次の条件判定へ戻る[1][2]。

```python
count = 0

while count < 5:
    count += 1

    if count == 3:
        continue

    print(count)
```

このコードは `3` だけ出力を飛ばす。`continue` の前にカウンタ更新を書き忘れると、同じ条件のまま戻って無限ループになりやすい。

### 4. whileのelseは「breakしなかったとき」

`while` 文には `else` 節を付けられる。言語リファレンスでは、条件式が偽になってループが終わったときに `else` 節が実行され、`break` で終わった場合は実行されないと説明されている[1]。チュートリアルでも、ループの `else` は `break` なしで終了したときに実行されると説明されている[2][6]。

```python
count = 0

while count < 3:
    print(count)
    count += 1
else:
    print("条件が偽になって終了")
```

探索処理では、「見つかったら `break`」「最後まで見つからなかったら `else`」という書き方ができる。ただし、入門段階では読みにくいこともあるので、チームや読者に合わせて通常のフラグ変数で書く選択も現実的である。

### 5. 終了条件は先に壊れやすい

`while` 文のバグは、条件式そのものよりも、条件式に関わる状態の更新忘れで起きやすい。典型例は、カウンタの更新忘れ、`continue` の前に更新処理を書いていない、入力値を更新していない、リストを消費していない、といったものだ。

```python
count = 0

while count < 5:
    if count == 2:
        continue  # count が更新されず、ここで止まり続ける

    count += 1
```

この例では、`count` が `2` になると `continue` で先頭へ戻り、以後ずっと `count == 2` のままになる。`while` 文では、「ループ内のどの経路を通っても終了条件に近づくか」を確認する。

## 信頼できるソースの読み方

Pythonの `while` 文は言語仕様の一部なので、もっとも強い根拠はPython公式ドキュメントの「The Python Language Reference」である。構文、条件式の評価、`break`・`continue`・`else` の正確な挙動は、チュートリアルよりも言語リファレンスを優先して確認する[1]。

一方、学習者向けの説明や代表例はPython公式チュートリアルが読みやすい。特に、制御フロー、`break`、`continue`、ループの `else`、`while True` の例はチュートリアルで確認しやすい[2][8]。

条件式の「真」「偽」の扱いは、`while` 文だけの話ではなく、Python全体の真理値判定に関わる。したがって、`None`、空リスト、空文字列などが偽になる根拠は、標準ライブラリの組み込み型ドキュメントと式のリファレンスで確認するのがよい[3][4]。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語翻訳で、`while` 文が「式の値が真である間、実行を繰り返す」構文として説明されていること、`break` と `continue` の対象が内側の `for` または `while` ループであること、ループの `else` 節が `break` なしで終了したときに実行されることを確認した[5][6]。

また、日本語版の組み込み型ドキュメントで、`if` や `while` の条件として任意のオブジェクトが真理値判定され、`None`、`False`、数値のゼロ、空のシーケンスやコレクションが偽として扱われることを確認した[7]。日本語翻訳は用語確認と学習者向け説明に有用だが、仕様の最終確認は英語版の公式リファレンスと照合するのが安全である。

## 限界と未解決問題

このノートは `while` 文の基礎に限定しているため、イベントループ、非同期処理、スレッド、GUIアプリケーション、サーバー常駐プロセスにおける無限ループ設計は扱っていない。実務では、`while True` の中に `sleep()`、I/O待ち、キャンセル条件、タイムアウト、ログ、例外処理を入れる必要がある場合がある。

また、`while` 文でリストを先頭から `pop(0)` する例は理解しやすいが、大量データでは効率が悪くなることがある。キューとして使うなら `collections.deque` など別のデータ構造を検討する。

## 次に学ぶべき概念

- `if` 文と条件式
- 比較演算子: `==`, `!=`, `<`, `<=`, `>`, `>=`
- 真理値判定と `bool`
- `break` と `continue`
- `for` 文と `range()`
- `while` と `for` の使い分け
- `input()` と入力検証
- 例外処理: `try` / `except`
- `return` による関数からの脱出
- `collections.deque`

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- while文の基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/while文の基礎.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "8.2. The while statement." The Python Language Reference, Python 3.14.4 documentation. https://docs.python.org/3/reference/compound_stmts.html#the-while-statement

[2] Python Software Foundation. "4. More Control Flow Tools." The Python Tutorial, Python 3.14.4 documentation. https://docs.python.org/3/tutorial/controlflow.html

[3] Python Software Foundation. "Truth Value Testing." Built-in Types, Python 3.14.4 documentation. https://docs.python.org/3/library/stdtypes.html#truth-value-testing

[4] Python Software Foundation. "6.11. Boolean operations." The Python Language Reference, Python 3.14.4 documentation. https://docs.python.org/3/reference/expressions.html#boolean-operations

[5] Python Software Foundation. "8.2. while 文." Python 3.14.4 ドキュメント日本語版, 複合文. https://docs.python.org/ja/3/reference/compound_stmts.html#the-while-statement

[6] Python Software Foundation. "4. その他の制御フローツール." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/tutorial/controlflow.html

[7] Python Software Foundation. "真理値判定." Python 3.14.4 ドキュメント日本語版, 組み込み型. https://docs.python.org/ja/3/library/stdtypes.html#truth-value-testing

[8] Python Software Foundation. "3.2. First Steps Towards Programming." The Python Tutorial, Python 3.14.4 documentation. https://docs.python.org/3/tutorial/introduction.html#first-steps-towards-programming

## 更新ログ

- 2026-04-30: 初版作成。Python公式リファレンス、公式チュートリアル、組み込み型ドキュメント、日本語公式翻訳を確認し、while文、無限ループ、終了条件、break・continue・else、真理値判定を整理した。
