---
title: "pathlibの使い方"
description: "PythonのPathでファイルパス、存在確認、glob、read_text/write_textを扱う基本を整理する。"
aliases:
  - "pathlib"
  - "Pathの使い方"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - pathlib
research_question: "Pathでファイルパス、存在確認、glob、read_text/write_textをどう扱えばよいか。"
source_policy: "Python標準ライブラリの公式ドキュメント、PEP、公式日本語ドキュメントを一次資料として優先し、補助的にglob/open/os.PathLikeの公式仕様を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pathlibの使い方

## このノートの問い

Pythonでファイルやディレクトリを扱うとき、`pathlib.Path` を使うと何が便利で、`exists()`、`glob()`、`read_text()`、`write_text()` はどのように使えばよいのかを整理する。特に、文字列のパスを連結して扱う段階から一歩進み、パスを「操作できるオブジェクト」として扱う感覚をつかむ。

## 先に要点

- `pathlib` は、OSごとのファイルシステムパスの意味を持つクラスを提供する標準ライブラリで、通常は `from pathlib import Path` から始めればよい。[1]
- `Path("data") / "input.txt"` のように `/` 演算子でパスを組み立てられるため、区切り文字を手で書くより読みやすい。[1]
- `Path` はファイルシステムにアクセスする「具象パス」で、`exists()`、`is_file()`、`is_dir()`、`glob()`、`read_text()`、`write_text()` などのI/O操作を持つ。[1]
- `exists()` は存在しない・無効・アクセス不能なパスに対して `False` を返す。存在しないのか、権限がないのかを厳密に区別したい場合は `stat()` などで例外を見た方がよい。[1]
- `glob()` は条件に合うパスを列挙する。結果の順序は保証されないので、表示や処理順を固定したいなら `sorted()` を使う。[1]
- `read_text()` と `write_text()` はテキストファイルを開いて閉じる処理まで行う簡便メソッドで、`encoding="utf-8"` を明示すると文字化けや環境差を避けやすい。[1][4]
- `write_text()` は同名ファイルがあると上書きする。追記、排他制御、大きなファイルの逐次処理が必要な場合は `Path.open()` または組み込み `open()` を使う。[1][4]

## 背景

古い書き方では、ファイルパスは単なる文字列として扱われることが多い。

```python
path = "data/input.txt"
```

この書き方でも動くが、WindowsとUnix系OSでは区切り文字の見た目が違い、親ディレクトリ、拡張子、ファイル名、存在確認、読み書きなどを扱うたびに `os.path` や `open()` などを組み合わせる必要がある。`pathlib` はこの問題に対して、パスを文字列ではなく `Path` オブジェクトとして扱う標準ライブラリである。[1][2]

PEP 428 は、`pathlib` の目的を「ファイルシステムパスと一般的な操作を扱うための単純なクラス階層」として提案した。[2] その後、PEP 519 によって `os.PathLike` と `__fspath__()` が導入され、`Path` のようなパスオブジェクトを多くの標準ライブラリAPIが受け取れるようになった。[3]

## 基本概念

### Pathを作る

```python
from pathlib import Path

base = Path("data")
file_path = base / "input.txt"
```

`Path` は、実行しているOSに合った具象パスを作る。Unix系なら `PosixPath`、Windowsなら `WindowsPath` になるが、通常のコードでは `Path` として扱えばよい。[1]

`/` 演算子は子パスを作るための記法で、`Path("data") / "input.txt"` は `data` の下にある `input.txt` を表す。[1] 文字列連結で `"data/" + name` と書くより、区切り文字を意識せずに済む。

### パスの部品を見る

```python
p = Path("data/raw/input.csv")

print(p.name)    # input.csv
print(p.stem)    # input
print(p.suffix)  # .csv
print(p.parent)  # data/raw
```

`name` は最後のファイル名、`stem` は拡張子を除いた名前、`suffix` は拡張子、`parent` は親ディレクトリを返す。[1] ファイル名を分解するために文字列の `split("/")` を使う必要はない。

### 存在確認と種類の確認

```python
p = Path("data/input.txt")

if p.exists():
    print("存在します")

if p.is_file():
    print("通常ファイルです")

if p.is_dir():
    print("ディレクトリです")
```

`exists()` は、パスが既存のファイルまたはディレクトリを指すなら `True` を返す。[1] ただし、Python 3.14の公式ドキュメントでは、無効・アクセス不能・存在しないパスでは `False` を返し、これらを区別したいときは `stat()` を使うよう説明されている。[1]

実用上は、単に「なければ作る」「あれば読む」程度なら `exists()` で十分なことが多い。一方、権限エラーやリンク切れを診断したいツールでは、`exists()` だけに頼ると原因を隠してしまうことがある。

### globでファイルを探す

```python
root = Path("data")

for path in root.glob("*.csv"):
    print(path)
```

`glob()` は、指定した相対パターンに合うパスを列挙する。[1] たとえば `*.csv` は直下のCSV、`**/*.csv` は下位ディレクトリを含むCSVを探す。

```python
for path in sorted(root.glob("**/*.csv")):
    print(path)
```

公式ドキュメントは、`glob()` の結果順序は保証されないため、特定の順序が必要ならソートするよう注意している。[1] また、`**` は再帰的にディレクトリツリーを探索するため、大きなディレクトリでは時間がかかる。[1]

`pathlib.Path.glob()` は標準ライブラリの `glob` モジュールと似ているが、返り値が文字列ではなく `Path` オブジェクトであり、`**` の扱いや隠しファイルの扱いなどに差がある。[1][5]

### read_textで読む

```python
p = Path("data/input.txt")
text = p.read_text(encoding="utf-8")
```

`read_text()` は、対象ファイルを開き、内容を文字列としてデコードして返し、ファイルを閉じる。[1] 文字コードは環境差の影響を受けることがあるため、ノート、設定ファイル、CSV、JSONなどを扱うなら `encoding="utf-8"` を明示するのが安全である。[4]

大きなファイルを一行ずつ処理したい場合は、全体を一度に読み込む `read_text()` より `open()` を使う。

```python
with p.open(encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())
```

### write_textで書く

```python
out = Path("output/result.txt")
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text("結果を書きます\n", encoding="utf-8")
```

`write_text()` は、対象ファイルをテキストモードで開き、文字列を書き込み、閉じる。[1] 同名ファイルがすでに存在する場合は上書きされる。[1] そのため、既存ファイルを壊したくない場合は、事前に `exists()` で確認するか、`open(mode="x")` のような排他的作成を使う。

```python
out = Path("output/result.txt")

if out.exists():
    raise FileExistsError(out)

out.write_text("新規ファイルだけ作ります\n", encoding="utf-8")
```

追記したい場合は `write_text()` ではなく `open("a")` を使う。

```python
log = Path("logs/app.log")
log.parent.mkdir(parents=True, exist_ok=True)

with log.open("a", encoding="utf-8") as f:
    f.write("処理を開始しました\n")
```

## 主要論点

### 確立している点

`Path` は、日常的なファイル操作では最初に選ぶ候補にしてよい。公式ドキュメントも、どのクラスが適切か迷う場合は `Path` が多くの場合必要なものだと説明している。[1] パスの構築、部品の取得、存在確認、ディレクトリ列挙、ファイル読み書きが同じオブジェクトのメソッドとしてまとまるため、初心者にも処理の流れを追いやすい。

また、`Path` は `os.PathLike` に対応しているため、パス風オブジェクトを受け取る標準ライブラリAPIとの相性がよい。[1][3] 必要な場合は `str(path)` や `os.fspath(path)` で文字列表現に変換できる。[1][3]

### 有効な使い分け

短いテキストファイルなら `read_text()` / `write_text()` が読みやすい。設定ファイル、メモ、テスト用fixture、小さなJSONやMarkdownなどはこの書き方で十分なことが多い。[1]

一方、次の場面では `Path.open()` を使う方がよい。

- ファイルを一行ずつ処理したい。
- 追記したい。
- 排他的に新規作成したい。
- 大きなファイルを一括でメモリに載せたくない。
- 改行、エラー処理、バッファリングを細かく制御したい。

`Path.open()` の引数は組み込み `open()` と同じ意味を持つため、ファイルI/Oの細かい制御は `open()` の仕様を確認する。[1][4]

### 議論中・注意が必要な点

`pathlib` は `os.path` の完全な置き換えではない。公式ドキュメントは、`pathlib` には `bytes` パスやディレクトリ記述子相対パスなど、`os` / `os.path` 側にある一部機能がないこと、また正規化の挙動が用途によって不適切になる場合があることを説明している。[1]

特にコマンド実行や低レベルOS操作では、末尾の区切り文字や `./program` のような表現が意味を持つことがある。`Path("my_folder/")` が `Path("my_folder")` として扱われるような正規化は、多くのPythonコードでは便利だが、外部コマンドに渡すパスでは意味の差を隠す場合がある。[1]

## 信頼できるソースの読み方

Pythonの標準機能については、まず公式ドキュメントとPEPを読むのが最も強い。`pathlib` の使い方はPython標準ライブラリ公式ドキュメント、設計意図はPEP 428、パス風オブジェクトの互換性はPEP 519と `os.PathLike` の公式説明を確認する。[1][2][3]

実装例を紹介するブログ記事は補助として役に立つが、バージョン差が出やすい。たとえば `Path.exists()` や `Path.glob()` はPython 3.12、3.13、3.14で引数や例外処理に変更があるため、実際に使うPythonバージョンの公式ドキュメントを確認するのがよい。[1]

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版 `pathlib --- オブジェクト指向のファイルシステムパス` を確認した。[6] 内容は英語版の公式ドキュメントに対応しており、`Path` の基本的な使い方、`glob()`、`exists()`、`read_text()`、`write_text()` の説明を日本語で確認できる。[6]

日本語の個人ブログや入門記事も多数あるが、このノートでは仕様の根拠としては採用しない。理由は、`pathlib` が標準ライブラリであり、公式日本語訳が存在するためである。学習補助として読む場合も、最終的な仕様確認は公式ドキュメントに戻す。

## 限界と未解決問題

このノートは、`Path` の基本操作に絞っている。シンボリックリンク、権限、WindowsのドライブとUNCパス、ファイルロック、原子的な書き込み、巨大ファイル処理、例外設計までは詳しく扱っていない。

また、`read_text()` / `write_text()` は便利だが、すべてのファイルI/Oに向くわけではない。データ量が大きい、追記が必要、既存ファイルを絶対に上書きしたくない、エラー時に中途半端なファイルを残したくない、といった要件がある場合は、`open()`、一時ファイル、`replace()`、例外処理を組み合わせる必要がある。[1][4]

## 次に学ぶべき概念

- `Path.open()` と組み込み `open()` のモード
- 文字コードと `encoding="utf-8"`
- 例外処理: `FileNotFoundError`、`PermissionError`、`FileExistsError`
- `Path.mkdir(parents=True, exist_ok=True)`
- `Path.iterdir()` と `Path.walk()`
- `Path.resolve()` と相対パス・絶対パス
- `PurePath`、`PurePosixPath`、`PureWindowsPath`
- `os.PathLike` と `os.fspath()`
- `glob` パターンの書き方
- 安全な上書きと一時ファイル

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[CSVの扱い]]
- [[JSONの扱い]]
- [[loggingの基礎]]
- [[正規表現の基礎]]

今後の作成候補:

- 標準ライブラリ・自動化サブMOC
- pathlibの使い方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「標準ライブラリ・自動化」にこのノートを配置済み。
- 保存先: `20_標準ライブラリ・自動化/pathlibの使い方.md`
- 将来、同カテゴリのノートが増えた場合は 標準ライブラリ・自動化サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`pathlib` -- Object-oriented filesystem paths." Python 3.14.4 documentation. https://docs.python.org/3/library/pathlib.html

[2] Antoine Pitrou. "PEP 428 - The pathlib module -- object-oriented filesystem paths." Python Enhancement Proposals. https://peps.python.org/pep-0428/

[3] Brett Cannon. "PEP 519 - Adding a file system path protocol." Python Enhancement Proposals. https://peps.python.org/pep-0519/ ; Python Software Foundation. "`os.PathLike`." Python documentation. https://docs.python.org/3/library/os.html#os.PathLike

[4] Python Software Foundation. "`open()`." Built-in Functions, Python 3.14.4 documentation. https://docs.python.org/3/library/functions.html#open

[5] Python Software Foundation. "`glob` -- Unix style pathname pattern expansion." Python 3.14.4 documentation. https://docs.python.org/3/library/glob.html

[6] Python Software Foundation. "`pathlib` --- オブジェクト指向のファイルシステムパス." Python 3.14.4 日本語ドキュメント. https://docs.python.org/ja/3/library/pathlib.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式 `pathlib` ドキュメント、PEP 428、PEP 519、`open()`、`glob`、公式日本語ドキュメントを確認し、`Path`、存在確認、`glob()`、`read_text()` / `write_text()` の基本を整理した。
