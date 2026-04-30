---
title: "file I/Oの基礎"
description: "Pythonでopen、read、write、encoding、with文を使ってテキストファイルを扱う方法を整理する。"
aliases:
  - "Python file I/Oの基礎"
  - "ファイルI/Oの基礎"
  - "テキストファイル入出力"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "Pythonでopen、read、write、encoding、with文を使ってテキストファイルを安全に読み書きするにはどうすればよいか。"
source_policy: "Python公式ドキュメント、Python公式チュートリアル、ioモジュール公式資料、Unicode HOWTO、PEP、公式日本語ドキュメントを一次資料として優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# file I/Oの基礎

## このノートの問い

Pythonでテキストファイルを扱うとき、`open()`、`read()`、`write()`、`encoding`、`with`文をどう組み合わせればよいのかを整理する。ここでは画像、音声、PDFなどのバイナリファイルではなく、Markdown、TXT、CSV、JSONのような「文字列として読めるファイル」を主な対象にする。

## 先に要点

- Pythonの`open(file, mode='r', encoding=None, ...)`は、ファイルを開いてファイルオブジェクトを返す組み込み関数であり、既定のモード`'r'`はテキスト読み込みを意味する。[1]
- テキストモードでは読み書きされるデータは`str`であり、ファイル上のバイト列との変換にはエンコーディングが使われる。[2]
- `encoding`を省略した場合、Python 3.14時点の通常動作ではロケール依存のエンコーディングが使われるため、UTF-8のテキストを扱うなら`encoding="utf-8"`を明示するのが実務上安全である。[1][2][5]
- ファイルは`with open(...) as f:`で開くのが基本である。`with`文を使うと、途中で例外が起きてもブロック終了時にファイルが閉じられる。[3]
- `f.read()`はファイル内容をまとめて読み、`for line in f:`は1行ずつ処理でき、`f.write(string)`は文字列を書き込んで書き込んだ文字数を返す。[3]
- `'w'`は既存ファイルを切り詰めて上書きし、`'a'`は追記し、`'x'`は新規作成専用で既存ファイルがあると失敗する。[1]
- Python 3.15ではPEP 686によりUTF-8モードが既定になる予定だが、既存コードや環境差を考えると、入門段階では「テキストファイルには`encoding="utf-8"`を明示する」と覚えるのがよい。[6]

## 背景

プログラムは、画面に表示するだけでなく、入力データをファイルから読み、処理結果をファイルへ保存することが多い。たとえば、設定ファイルを読む、ログを残す、Markdownを生成する、CSVを変換する、JSONを保存するといった作業は、すべてファイルI/Oの基礎の上にある。

Pythonでは、ファイル操作の入口として`open()`を使う。`open()`はファイル名、モード、エンコーディングなどを受け取り、`read()`や`write()`を持つファイルオブジェクトを返す。[1] ただし、ファイルはOS資源でもあるため、開いたまま放置しないことが重要である。そのため、通常は`with`文でファイルを開き、処理が終わったら自動で閉じる書き方を使う。[3]

## 基本概念

### `open()`はファイルを開いてファイルオブジェクトを返す

最小の読み込み例は次の形である。

```python
with open("memo.txt", "r", encoding="utf-8") as f:
    text = f.read()
```

`open()`の第1引数はファイルパス、第2引数はモード、`encoding`は文字コードの指定である。`mode`を省略すると`'r'`になり、テキスト読み込みモードで開く。[1] ただし、初学段階では省略せず、読み込みなら`"r"`、書き込みなら`"w"`、追記なら`"a"`を明示したほうが意図を読み取りやすい。

### モード: `r`、`w`、`a`、`x`

よく使うモードは次の4つである。

```python
open("memo.txt", "r", encoding="utf-8")  # 読み込み
open("memo.txt", "w", encoding="utf-8")  # 書き込み。既存内容は消える
open("memo.txt", "a", encoding="utf-8")  # 追記
open("memo.txt", "x", encoding="utf-8")  # 新規作成。既存なら失敗
```

`'w'`はファイルが存在する場合に内容を切り詰めるため、上書き事故に注意する。既存ファイルを壊したくない場合は、`'x'`で新規作成専用にする、別名ファイルに書く、バックアップを取る、といった設計にする。[1]

### `with`文で自動的に閉じる

公式チュートリアルは、ファイルオブジェクトを扱うときに`with`キーワードを使うのがよい習慣だと説明している。利点は、ブロック内で例外が発生しても、処理終了時にファイルが適切に閉じられることである。[3]

```python
with open("memo.txt", "r", encoding="utf-8") as f:
    text = f.read()

print(f.closed)  # True
```

`with`を使わない場合は`f.close()`を明示的に呼ぶ必要がある。特に書き込みでは、`with`も`close()`も使わずに`f.write()`だけを呼ぶと、プログラムが正常終了しても内容が完全にディスクへ書き込まれないことがある。[3]

### `read()`で読む

ファイル全体を1つの文字列として読みたいときは`read()`を使う。

```python
with open("memo.txt", "r", encoding="utf-8") as f:
    text = f.read()
```

`f.read(size)`は、テキストモードでは文字列、バイナリモードでは`bytes`を返す。`size`を省略するか負の値にすると、ファイル全体を読み込む。[3] 小さな設定ファイルや短いメモならこれで十分だが、巨大なログファイルを丸ごと読むとメモリを圧迫する。

### 1行ずつ読む

大きいファイルや行単位の処理では、ファイルオブジェクトをそのままループする。

```python
with open("log.txt", "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\n")
        print(line)
```

公式チュートリアルは、ファイルオブジェクトをループする方法を、メモリ効率がよく、高速で、簡潔なコードになる方法として説明している。[3] すべての行をリストにしたい場合は`readlines()`や`list(f)`も使えるが、必要がなければ1行ずつ処理したほうが安全である。

### `write()`で書く

テキストファイルへ書き込むには、書き込みモードで開いて`write()`へ文字列を渡す。

```python
with open("result.txt", "w", encoding="utf-8") as f:
    f.write("結果\n")
    f.write("成功\n")
```

`f.write(string)`は文字列をファイルに書き込み、書き込まれた文字数を返す。[3] 数値やリストなどをそのまま書くのではなく、必要に応じて`str()`、`join()`、`json.dump()`、`csv`モジュールなどで、保存したい形式に変換してから書く。

```python
scores = [80, 92, 75]

with open("scores.txt", "w", encoding="utf-8") as f:
    for score in scores:
        f.write(f"{score}\n")
```

### `encoding`は文字とバイトの対応ルール

Pythonの`str`は文字列であり、ファイルの中身は最終的にはバイト列である。Unicode HOWTOは、Unicode文字列をバイト列へ変換する規則を文字エンコーディングと説明している。[4] つまり、テキストファイルを読むときは「バイト列を`str`へデコード」し、書くときは「`str`をバイト列へエンコード」している。

UTF-8は広く使われるエンコーディングで、任意のUnicodeコードポイントを扱える。[4] Pythonの`io`ドキュメントも、UTF-8でエンコードされたMarkdown、JSON、TOMLなどを開くときにエンコーディング指定を忘れると、Windowsなどで不具合になることがあるため、`encoding="utf-8"`の明示を強く推奨している。[2]

```python
with open("note.md", "r", encoding="utf-8") as f:
    text = f.read()
```

### テキストモードとバイナリモード

テキストモードでは、Pythonは`str`を扱い、必要に応じてエンコーディング変換と改行変換を行う。[2] 一方、`"rb"`や`"wb"`のように`b`を付けたバイナリモードでは、内容は`bytes`として扱われ、エンコーディング変換や改行変換は行われない。[1][2]

```python
with open("image.png", "rb") as f:
    data = f.read()
```

JPEG、PNG、EXE、PDFのような非テキストファイルをテキストモードで開くと、デコードエラーやデータ破損の原因になる。公式チュートリアルも、バイナリデータを読み書きする場合はバイナリモードを使うよう注意している。[3]

## 主要論点

### 1. `encoding`を省略しない

`open("file.txt")`は短く書けるが、どのエンコーディングで読むつもりなのかがコードから分からない。Python 3.14時点の公式ドキュメントでは、テキストモードで`encoding`を指定しない場合、現在のロケールエンコーディングが使われると説明されている。[1][2] これは環境によって結果が変わるということである。

PEP 597も、UTF-8ファイルを`encoding`指定なしで読むことはWindowsなどで問題を起こしやすいとし、初心者にはUTF-8ファイルを扱うとき`encoding="utf-8"`を使うよう教えればよいと述べている。[5]

### 2. `read()`で全部読むか、1行ずつ読むかを選ぶ

`read()`は単純で分かりやすいが、ファイル全体をメモリに載せる。設定ファイル、短いテキスト、テンプレート程度なら問題になりにくい。一方、ログや大きなCSVのようにサイズが大きい可能性があるものは、`for line in f:`で1行ずつ処理するほうがよい。[3]

### 3. `write()`は「保存形式」を決めてから使う

`write()`は文字列を書き込むだけで、Pythonのリストや辞書を後で復元しやすい形式に自動変換してくれるわけではない。[3] 人間が読むメモなら改行区切り、表ならCSV、構造化データならJSONというように、保存形式を先に決める。辞書やリストをそのまま長期保存するつもりなら、手作業の文字列連結より`json`や`csv`などの標準ライブラリを検討する。

### 4. `w`は上書き、`a`は追記

`"w"`はファイルを開いた時点で既存内容を消す。ログや履歴を末尾に追加したい場合は`"a"`を使う。新規作成だけを許可したい場合は`"x"`を使う。[1] 初学者の事故として多いのは、読み込みのつもりで`"w"`を指定して中身を消してしまうことである。

### 5. Python 3.15以降も明示指定の習慣は残る

PEP 686は、Python 3.15からUTF-8モードを既定にすることを提案し、Finalになっている。[6] ただし、既存コード、古いPython、ロケール依存ファイル、外部システム連携を考えると、何の文字コードを期待しているかをコードに書く価値は残る。UTF-8のプロジェクトファイルなら`encoding="utf-8"`、ロケール依存のファイルを明示的に扱うならPython 3.10以降で`encoding="locale"`を検討する。[5][6]

## 信頼できるソースの読み方

PythonのファイルI/Oでは、まずPython公式ドキュメントを読む。`open()`の引数、モード、`encoding`の既定値は組み込み関数リファレンスが一次資料である。[1] テキストI/O、バイナリI/O、`TextIOWrapper`、既定エンコーディングの注意は`io`モジュールの公式ドキュメントで確認する。[2]

入門者向けの使い方は公式チュートリアルの「Reading and Writing Files」が最も読みやすい。[3] UnicodeやUTF-8の背景はUnicode HOWTOが役立つ。[4] エンコーディング省略に関する設計判断や将来変更は、PEP 597とPEP 686を確認する。[5][6]

個人ブログやQ&Aサイトは具体例の理解には便利だが、`open()`の仕様、モードの意味、将来のバージョン変更の根拠としては公式ドキュメントとPEPを優先する。

## 日本語ソースで確認した点

Python公式日本語チュートリアルで、テキストモードでは行末変換が行われること、バイナリデータではバイナリモードを使うべきこと、`with open(..., encoding="utf-8")`でファイルが自動クローズされること、`f.read(size)`と`f.write(string)`の基本動作を確認した。[7]

また、Python公式日本語版の組み込み関数リファレンスで、`mode`の既定値が`'r'`であること、`'w'`が既存ファイルを上書きすること、テキストモードで`encoding`を省略した場合のエンコーディングがプラットフォーム依存であること、テキストモードでは内容が`str`として返ることを確認した。[8]

日本語の非公式解説は今回は主要根拠にしなかった。このテーマは公式日本語ドキュメントで十分に確認でき、仕様上の正確さが重要だからである。

## 限界と未解決問題

このノートはテキストファイルの基本入出力に絞っているため、次の話題は詳しく扱っていない。

- `pathlib.Path.read_text()`、`write_text()`との使い分け
- `csv`、`json`、`tomllib`などの形式別I/O
- 例外処理、ファイルが存在しない場合の扱い
- 一時ファイル、原子的な書き込み、バックアップ
- 改行コードを`newline`で制御する方法
- 大容量ファイルのチャンク処理
- バイナリI/O、バッファリング、`seek()`、`tell()`

実務では、単に`open()`を書けるだけでなく、「ファイルが存在しない」「文字コードが違う」「途中で書き込みに失敗する」「同名ファイルを上書きしてしまう」といった失敗を設計に入れる必要がある。

## 次に学ぶべき概念

- 例外処理と`FileNotFoundError`
- `pathlib.Path`
- `csv`モジュール
- `json`モジュール
- `newline`引数と改行コード
- UTF-8、Shift_JIS、CP932
- バイナリモードと`bytes`
- コンテキストマネージャ
- `try` / `finally`
- 一時ファイルと原子的書き込み
- ログファイルと追記モード
- 大容量ファイルのストリーミング処理

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- file I_Oの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/file I_Oの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "Built-in Functions - open()." Python 3 documentation. https://docs.python.org/3/library/functions.html#open

[2] Python Software Foundation. "`io` - Core tools for working with streams." Python 3 documentation. https://docs.python.org/3/library/io.html

[3] Python Software Foundation. "7.2. Reading and Writing Files." The Python Tutorial. https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files

[4] Python Software Foundation. "Unicode HOWTO." Python 3 documentation. https://docs.python.org/3/howto/unicode.html

[5] Inada Naoki. "PEP 597 - Add optional EncodingWarning." Python Enhancement Proposals. https://peps.python.org/pep-0597/

[6] Inada Naoki. "PEP 686 - Make UTF-8 mode default." Python Enhancement Proposals. https://peps.python.org/pep-0686/

[7] Python Software Foundation. "7. 入力と出力 - ファイルを読み書きする." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/tutorial/inputoutput.html#reading-and-writing-files

[8] Python Software Foundation. "組み込み関数 - open()." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/library/functions.html#open

## 更新ログ

- 2026-04-30: 初版作成。Python公式英語ドキュメント、`io`公式資料、Unicode HOWTO、PEP 597、PEP 686、公式日本語ドキュメントを確認し、テキストファイルI/Oの基本を整理した。
