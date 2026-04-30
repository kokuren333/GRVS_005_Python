---
title: "errorの読み方"
description: "Traceback、例外名、行番号、再現手順からPythonのエラー原因を特定する方法を整理する。"
aliases:
  - "エラーの読み方"
  - "Python errorの読み方"
  - "Tracebackの読み方"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - デバッグ
research_question: "Traceback、例外名、行番号、再現手順から、Pythonのエラー原因をどう特定すればよいか。"
source_policy: "Python公式ドキュメント、PEP、標準ライブラリ資料を一次資料として優先し、再現手順についてはStack OverflowのMREガイドを実務的な補助資料として扱う。日本語確認はPython公式日本語ドキュメントを中心に行う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# errorの読み方

## このノートの問い

Pythonでエラーが出たとき、Traceback、例外名、行番号、再現手順をどの順番で読み、原因候補をどう絞り込めばよいかを整理する。

## 先に要点

- Pythonのエラー表示は、構文エラーと実行時の例外に大きく分けて読む。公式チュートリアルも、エラーには少なくとも構文エラーと例外という区別があると説明している[1]。
- Tracebackでは、最後の行に「例外名: 詳細メッセージ」が出る。公式チュートリアルは、最後の行が何が起きたかを示し、例外型名と詳細が表示されると説明している[1]。
- Tracebackの上部から下部へは呼び出しの流れ、下部に近い `File "...", line ...` は実際に例外が発生した場所である。複数フレームがあるときは、まず一番下の自分のコードを読む[1][2]。
- Python 3.11以降では、行番号だけでなく式のどの範囲が問題かを示す情報が強化された。PEP 657は、1行に複数の演算や添字アクセスがある場合に、より細かい位置情報を表示するための変更である[3]。
- 原因特定では、例外名、メッセージ、行番号だけで即断せず、同じ入力・同じ環境・同じ手順で再現する最小例を作る。Stack OverflowのMREガイドは、最小、完全、再現可能な例を用意することを勧めている[7]。
- `try/except` で握りつぶす前に、まずTracebackを保存して読む。ログに残す場合は、`logging.exception()` や `exc_info` により例外情報をログへ含められる[6]。

## 背景

初学者がエラーで詰まる主な理由は、「赤い文字全体」を一つの塊として見てしまうことにある。実際には、Tracebackは分解して読める。

1. どの種類の失敗か: 例外名。
2. 何が不正だったか: メッセージ。
3. どこで起きたか: ファイル名、行番号、関数名。
4. どう呼ばれてそこに来たか: 呼び出し履歴。
5. どうすれば再現するか: 入力、実行コマンド、環境、直前の操作。

この5点を分けると、「何となく直す」ではなく、仮説を立てて確認するデバッグになる。

## 基本概念

### Traceback

Tracebackは、例外が処理されずに外へ出たとき、そこまでの呼び出し履歴を表示する情報である。Python公式チュートリアルは、例外メッセージの前半には例外が起きた文脈がスタックトレースバックとして示されると説明している[1]。

典型的には次の形で読む。

```text
Traceback (most recent call last):
  File "main.py", line 10, in <module>
    run()
  File "main.py", line 6, in run
    return total / count
ZeroDivisionError: division by zero
```

この例では、最後の `ZeroDivisionError: division by zero` が失敗の種類と詳細である。直前の `File "main.py", line 6, in run` が例外発生地点で、`total / count` の `count` が0だった可能性を疑う。

### 例外名

例外名は、原因候補を絞るための分類名である。`NameError` なら名前が未定義、`TypeError` なら型に合わない操作、`KeyError` なら辞書にキーがない、`IndexError` ならシーケンスの添字が範囲外、`FileNotFoundError` なら指定ファイルが見つからない、といった方向で仮説を立てる。組み込み例外は公式ドキュメントに一覧と意味がある[4]。

ただし、例外名だけで原因を決めつけない。`TypeError` は「型が違う」だけでなく、`None` を想定外に受け取った、関数の引数個数が違う、戻り値の扱いを間違えた、という形でも出る。例外名は結論ではなく、調査の入口である。

### 行番号と矢印

構文エラーでは、パーサが検出した行と位置が表示される。公式チュートリアルは、矢印がエラー検出位置を示すが、そこが常に修正すべき場所とは限らないと説明している[1]。たとえば、コロン忘れや括弧閉じ忘れでは、実際の原因が表示行の少し前にあることがある。

Python 3.11以降のTracebackでは、PEP 657により式内の細かい範囲が示される場合がある[3]。1行に長い式を書いていると、行番号だけでは原因が分かりにくいので、矢印やチルダが指す部分を見たうえで、式を複数行や一時変数に分解すると調べやすい。

### 例外チェーン

Tracebackに `During handling of the above exception, another exception occurred` や `The above exception was the direct cause of the following exception` が出ることがある。これは、ある例外を処理している途中に別の例外が起きた、または `raise ... from ...` で原因を明示しているという意味である[1][5]。

この場合は、最後の例外だけでなく、その上にある元の例外も読む。たとえば `RuntimeError: failed` の前に `FileNotFoundError` があれば、本質的にはファイルパスが問題かもしれない。

## 主要論点

### 1. まず最後の行を読む

Tracebackを見たら、まず最後の行を読む。そこには例外名と詳細メッセージがある[1]。

```text
TypeError: can only concatenate str (not "int") to str
```

この場合は、文字列と整数をそのまま `+` で連結しようとしている。関連する既存ノートとして、値の型を確認するには [[Pythonの型]]、名前と値の関係を確認するには [[変数と代入]] が役立つ。

### 2. 次に一番下の自分のコードを読む

ライブラリ内部のファイルが大量に出ていても、最初に見るべき場所は「Tracebackの下のほうにある、自分が書いたファイル」である。そこが外部ライブラリを不正な引数で呼んだ場所である可能性が高い。

確認することは次の4つである。

- その行で読んでいる変数の中身。
- その行で呼んでいる関数の引数。
- その行の直前で値がどこから来たか。
- その行が期待している型と、実際の型。

`KeyError` や `IndexError` では [[dictの基礎]]、[[listの基礎]] に戻って、キー・添字・空データの扱いを確認するとよい。

### 3. 再現手順を固定する

エラー調査では「たまに落ちる」状態のまま直そうとしない。実行コマンド、Pythonバージョン、入力ファイル、環境変数、インストール済みパッケージ、操作順を固定し、同じ手順で毎回同じエラーが出る状態を作る。

Stack OverflowのMREガイドは、デバッグ質問では相手が問題を再現できるコードを提示すること、例は最小・完全・再現可能であることを求めている[7]。これは質問用だけでなく、自分で原因を切り分けるときにも有効である。

最小化の実務手順は次の通り。

1. 失敗する入力を1つ保存する。
2. 失敗するコマンドを1つに固定する。
3. 関係ない処理を消しても同じエラーが出るか確認する。
4. 消したら直る箇所が見つかったら、最後に消した処理を戻す。
5. 変数の値と型を、例外発生行の直前で確認する。

### 4. 例外を隠さず記録する

`except Exception: pass` は、原因を隠すのでデバッグを難しくする。公式チュートリアルも、予期しない例外は伝播させる例を示し、具体的な例外型を扱うのがよい実務だと説明している[1]。

ログへ残す場合は、`logging.exception()` を例外ハンドラ内で使うと、ERRORレベルのメッセージに例外情報を含められる[6]。

```python
import logging

try:
    result = load_data(path)
except FileNotFoundError:
    logging.exception("入力ファイルを開けませんでした")
    raise
```

ここで `raise` し直すのは、ログに残しつつ、呼び出し元やテストに失敗を知らせるためである。

## 信頼できるソースの読み方

Pythonのエラー表示と例外の意味は、Python公式チュートリアル、組み込み例外、`traceback`、`logging` の公式ドキュメントを優先して読む[1][2][4][6]。例外チェーンやTracebackの詳細な設計は、PEP 3134とPEP 657を参照するとよい[3][5]。

再現手順については、Python固有の仕様ではなくデバッグ実務の話なので、Stack OverflowのMREガイドを補助資料として使う[7]。これは公式言語仕様ではないが、質問・回答コミュニティで広く使われる実務基準であり、「他人が再現できる形にする」という観点がデバッグにもそのまま使える。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントの「エラーと例外」と `traceback` モジュール説明を確認した。日本語版でも、構文エラーと例外の区別、最後の行に例外名と詳細が出ること、Tracebackが例外の文脈を示すことが確認できる[8]。また、`traceback` モジュールがスタックトレースの抽出・整形・表示の標準インターフェースを提供することを日本語版で確認した[9]。

日本語の個人ブログは具体例の補助にはなるが、このノートでは仕様の根拠としては使わず、公式日本語ドキュメントを主な日本語ソースにした。

## 限界と未解決問題

- このノートはTracebackの読み方に絞るため、`pdb`、IDEデバッガ、pytestの失敗表示、型チェッカーのエラー、Webフレームワーク固有のエラー画面は詳しく扱わない。
- 外部ライブラリのエラーでは、ライブラリ独自の例外名や設定ファイルの読み方が必要になる。最終的には該当ライブラリの公式ドキュメントを確認する。
- 並行処理、非同期処理、サブプロセス、Jupyter NotebookではTracebackの見え方が変わることがある。
- 例外を処理すべきか、上位へ伝播させるべきかは設計判断であり、原因特定とは別に整理する必要がある。

## 次に学ぶべき概念

- 例外処理
- `try`、`except`、`else`、`finally`
- 例外チェーンと `raise ... from ...`
- `logging` とログレベル
- `traceback` モジュール
- `pdb` によるステップ実行
- pytestの失敗表示
- 最小再現例
- 型ヒントと静的解析
- 入力検証

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- errorの読み方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/errorの読み方.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "8. Errors and Exceptions." Python 3.14 documentation. https://docs.python.org/3.14/tutorial/errors.html

[2] Python Software Foundation. "`traceback` - Print or retrieve a stack traceback." Python 3.14 documentation. https://docs.python.org/3.14/library/traceback.html

[3] Pablo Galindo Salgado, Batuhan Taskaya, Ammar Askar. "PEP 657 - Include Fine Grained Error Locations in Tracebacks." Python Enhancement Proposals. https://peps.python.org/pep-0657/

[4] Python Software Foundation. "Built-in Exceptions." Python 3.14 documentation. https://docs.python.org/3.14/library/exceptions.html

[5] Ka-Ping Yee. "PEP 3134 - Exception Chaining and Embedded Tracebacks." Python Enhancement Proposals. https://peps.python.org/pep-3134/

[6] Python Software Foundation. "`logging` - Logging facility for Python." Python 3.14 documentation. https://docs.python.org/3.14/library/logging.html

[7] Stack Overflow Help Center. "How to create a Minimal, Reproducible Example." https://stackoverflow.com/help/minimal-reproducible-example

[8] Python Software Foundation. "8. エラーと例外." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/tutorial/errors.html

[9] Python Software Foundation. "`traceback` --- スタックトレースの表示または取得." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/library/traceback.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、PEP 3134、PEP 657、Stack Overflow MREガイド、Python公式日本語ドキュメントを確認し、Traceback、例外名、行番号、再現手順から原因を絞る手順を整理した。
