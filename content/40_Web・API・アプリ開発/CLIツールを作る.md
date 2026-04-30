---
title: "CLIツールを作る"
description: "argparse、Typer、標準入力、ファイル引数、終了コードを使って小さなPythonコマンドを作るための実践ノート。"
aliases:
  - "Python CLI"
  - "コマンドラインツール"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - CLI
research_question: "argparse、Typer、標準入力、ファイル引数、終了コードを使って小さなコマンドを作るには何を押さえればよいか。"
source_policy: "Python公式ドキュメント、Typer公式ドキュメント、Click系の公式説明、日本語版Python公式ドキュメントを一次資料として優先する。"
created: "2026-04-30"
updated: "2026-04-30"
---

# CLIツールを作る

## このノートの問い

Pythonで小さなCLIツールを作るとき、`argparse`、Typer、標準入力、ファイル引数、終了コードをどう組み合わせればよいかを整理する。ここでいうCLIツールは、ターミナルから `python tool.py input.txt --upper` のように起動し、入力を読み、処理し、標準出力またはファイルに結果を出し、成功・失敗を終了コードで呼び出し元に返す小さなプログラムを指す。

## 先に要点

- 標準ライブラリだけで作るなら、最初の選択肢は `argparse` でよい。`argparse` は位置引数、オプション、フラグ、ヘルプ表示、引数エラー表示をまとめて扱う標準ライブラリである[1]。
- CLIの入口は「引数解析」と「実処理」を分ける。`main(argv=None) -> int` のように終了コードを返す関数を作ると、テストしやすく、最後に `raise SystemExit(main())` または `sys.exit(main())` でプロセスに反映できる[3]。
- 標準入力は `sys.stdin`、標準出力は `sys.stdout`、エラーや診断メッセージは `sys.stderr` に分ける。Python公式ドキュメントは、これらをインタプリタが使う標準ストリームのファイルオブジェクトとして説明している[4]。
- ファイル引数は文字列のまま処理するより `pathlib.Path` に変換すると、`read_text()`、`open()`、`exists()` などの操作を同じオブジェクトから呼べる[5]。
- UNIX系の慣習では、終了コード `0` は成功、非ゼロは異常終了を意味する。Pythonの `sys.exit()` も、整数 `0` を成功、非ゼロを異常終了としてシェル等に渡すと説明している[3]。
- `argparse` は引数の構文エラー時に標準エラーへメッセージを出し、通常は終了ステータス `2` で終了する[1]。自分の処理エラーは、たとえば「入力ファイルが読めない」は `1`、「該当データなし」は仕様に応じて `0` または `1` のように決めておく。
- Typerは型ヒントからCLIを作るライブラリで、短いコードで自動ヘルプや型変換を得やすい[7]。一方で外部依存が増えるため、配布範囲が小さいスクリプトなら `argparse`、チームや複数コマンドを育てるなら Typer という判断が現実的である。

## 背景

CLIツールは、GUIではなくコマンドラインから使う小さな道具である。Pythonでデータ整形、ファイル変換、ログ抽出、JSON/CSV変換、API呼び出しなどを自動化するとき、スクリプトを「毎回コードを書き換えて実行するもの」から「引数で動作を変えられるコマンド」にすると再利用しやすくなる。

CLI化で重要なのは、単に `sys.argv` を読むことではない。利用者が `--help` で使い方を確認できること、不正な引数に明確なエラーが出ること、ファイルと標準入力の両方を扱えること、パイプラインで使えるように標準出力と標準エラーを分けること、呼び出し元のシェルやCIが結果を判定できるように終了コードを返すことが重要である[1][3][4]。

## 基本概念

### 位置引数、オプション、フラグ

CLIの引数は大きく3種類に分けると理解しやすい。

- 位置引数: `tool.py input.txt` の `input.txt` のように、順番で意味が決まる値。
- オプション: `--encoding utf-8` のように、名前付きで値を渡すもの。
- フラグ: `--upper` や `--verbose` のように、指定されたかどうかで真偽を表すもの。

`argparse.ArgumentParser.add_argument()` は、位置引数、値を取るオプション、オン・オフのフラグを定義でき、`parse_args()` が解析結果を `Namespace` として返す[1]。

```python
import argparse


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="テキストを行単位で変換します")
    parser.add_argument("input", help="入力ファイル。'-'なら標準入力")
    parser.add_argument("-o", "--output", help="出力ファイル。省略時は標準出力")
    parser.add_argument("--upper", action="store_true", help="大文字に変換する")
    return parser
```

### 標準入力、標準出力、標準エラー

CLIツールは、入力と出力の流れを分けると他のコマンドとつなげやすい。Pythonでは、`sys.stdin` が標準入力、`sys.stdout` が標準出力、`sys.stderr` が標準エラー出力である[4]。

```python
import sys

for line in sys.stdin:
    sys.stdout.write(line.upper())
```

診断メッセージやエラーは `stderr` に出す。通常の処理結果まで `stderr` に混ぜると、シェルのパイプやリダイレクトで扱いにくくなる。

```python
print("入力ファイルが見つかりません", file=sys.stderr)
```

### ファイル引数と `-`

CLIでは、ファイル名を受け取る一方で、`-` を「標準入力」または「標準出力」の意味にする慣習がよく使われる。Python公式ドキュメントそのものがこの慣習を一律に規定しているわけではないが、`sys.stdin` がファイルオブジェクトとして扱えるため、通常ファイルと標準入力を同じ「読み取り可能なテキストストリーム」として設計できる[4]。

```python
from pathlib import Path
import sys
from typing import TextIO


def open_input(path: str) -> TextIO:
    if path == "-":
        return sys.stdin
    return Path(path).open(encoding="utf-8")
```

`Path.open()` や `Path.read_text()` は、パスをオブジェクトとして扱える `pathlib` の機能である[5]。既存ノートでは [[pathlibの使い方]] と [[file I_Oの基礎]] も参照するとよい。

### 終了コード

CLIツールは、画面表示だけでなく終了コードでも結果を伝える。Pythonの `sys.exit()` は、整数ならその値を終了ステータスとして使い、`0` は成功、非ゼロは異常終了とみなされると説明している[3]。また、多くのUnixプログラムでは、コマンドライン構文エラーに `2`、その他のエラーに `1` を使う慣習があるとも説明されている[3]。

```python
import sys


def main() -> int:
    if problem:
        print("error: 入力が不正です", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`argparse` 自身の引数エラーは通常 `2` で終了するため、アプリケーション側の実行時エラーは `1` にする、と決めると区別しやすい[1][3]。

## 主要論点

### 1. 最小構成は `main()` を分ける

CLIツールを直接トップレベルに書くと、テストや再利用が難しくなる。実用上は、パーサー構築、変換処理、入出力、終了コードを分ける。

```python
from pathlib import Path
import argparse
import sys


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="テキストを行単位で変換します")
    parser.add_argument("input", help="入力ファイル。'-'なら標準入力")
    parser.add_argument("-o", "--output", help="出力ファイル。省略時は標準出力")
    parser.add_argument("--upper", action="store_true", help="大文字に変換する")
    return parser


def convert(text: str, *, upper: bool) -> str:
    return text.upper() if upper else text


def read_text(path: str) -> str:
    if path == "-":
        return sys.stdin.read()
    return Path(path).read_text(encoding="utf-8")


def write_text(path: str | None, text: str) -> None:
    if path is None:
        sys.stdout.write(text)
        return
    Path(path).write_text(text, encoding="utf-8")


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)

    try:
        text = read_text(args.input)
        result = convert(text, upper=args.upper)
        write_text(args.output, result)
    except OSError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 1

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

この形にすると、`main(["sample.txt", "--upper"])` のように引数リストを渡してテストできる。`argparse.parse_args()` は、引数リストを省略すると `sys.argv` 由来のコマンドラインを読むため、テスト時だけ明示的に `argv` を渡す設計にできる[1]。

### 2. 大きな入力は一括読み込みしない

上の例は小さなファイル向けである。ログや大きなCSVのように入力が大きい場合は、`read_text()` で全体をメモリに載せず、ストリームを行単位で処理する。Pythonのファイルオブジェクトは反復処理でき、標準入力もファイルオブジェクトとして扱えるため、同じ形に寄せやすい[4][6]。

```python
from pathlib import Path
import sys
from typing import TextIO


def input_stream(path: str) -> TextIO:
    if path == "-":
        return sys.stdin
    return Path(path).open(encoding="utf-8")


def run(input_path: str, upper: bool) -> None:
    stream = input_stream(input_path)
    try:
        for line in stream:
            sys.stdout.write(line.upper() if upper else line)
    finally:
        if stream is not sys.stdin:
            stream.close()
```

ファイルを自分で開いた場合は閉じる必要がある。`with` 文を使える設計なら、[[file I_Oの基礎]] と同じようにコンテキストマネージャを使うのが基本である。

### 3. Typerを使うと型ヒントからCLIを作れる

Typerは、Pythonの型ヒントを使ってCLI引数やオプションを宣言するライブラリである[7]。単一コマンドなら、次のように短く書ける。

```python
from pathlib import Path
from typing import Annotated

import typer


def main(
    input: Annotated[Path, typer.Argument(help="入力ファイル")],
    upper: Annotated[bool, typer.Option("--upper", help="大文字に変換する")] = False,
) -> None:
    text = input.read_text(encoding="utf-8")
    typer.echo(text.upper() if upper else text)


if __name__ == "__main__":
    typer.run(main)
```

Typerは `pathlib.Path` 型のCLIパラメータを宣言でき、`exists=True`、`file_okay`、`dir_okay`、`readable` などの検証も指定できる[8]。また、`typer.FileText` のようなファイル風オブジェクト型も用意されており、読み書きモードやエンコーディングを設定できる[9]。

```python
from pathlib import Path
from typing import Annotated

import typer

app = typer.Typer()


@app.command()
def main(
    input: Annotated[
        Path,
        typer.Argument(exists=True, file_okay=True, dir_okay=False, readable=True),
    ],
) -> None:
    typer.echo(input.read_text(encoding="utf-8"))


if __name__ == "__main__":
    app()
```

終了したい場合、Typerでは `raise typer.Exit(code=1)` のように終了コードを指定できる。公式ドキュメントは、`typer.Exit()` の既定コードは `0` で、非ゼロのコードを渡すとエラーとして呼び出し元に伝えられると説明している[10]。

### 4. `argparse` と Typer の選び分け

`argparse` の利点は、標準ライブラリだけで動くこと、依存関係が増えないこと、Python環境があればすぐ配布できることである[1]。一方で、複数サブコマンド、リッチなヘルプ、型ヒントベースの宣言、補完などを育てたい場合は、Typerのほうが記述量を抑えやすい[7]。

目安は次の通り。

- 1ファイルの小さな社内スクリプト、依存を増やしたくない配布物: `argparse`
- 型ヒント中心で書きたい、複数コマンドに育てたい、ヘルプの見た目や補完も重視したい: Typer
- 既存プロジェクトが Click を使っている: Click または Typerの内部基盤との関係を確認して選ぶ

## 信頼できるソースの読み方

Python標準機能は、まずPython公式ドキュメントを読む。`argparse`、`sys`、`pathlib`、`io`、チュートリアルの入出力説明は、仕様・挙動・バージョン差分を確認する一次資料である[1][3][4][5][6]。

Typerは外部ライブラリなので、Typer公式ドキュメントを優先する。特に、型ヒントによるCLI生成、`Path` パラメータ、`FileText`、`typer.Exit` は公式のチュートリアルとリファレンスで確認するのがよい[7][8][9][10]。

ブログやQ&Aは、実例の理解には役立つが、終了コード、引数エラー時の挙動、標準ストリーム、ファイルエンコーディングのような基礎仕様の根拠にはしない。バージョンによって挙動や推奨が変わるため、使うPythonとTyperのバージョンに対応する公式ドキュメントを確認する。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメント日本語版の `argparse` と `sys` を確認した。`argparse` 日本語版では、`argparse` がユーザーフレンドリーなコマンドラインインターフェース作成を助け、ヘルプと使用方法メッセージを自動生成し、不正な引数に対してエラーを発生させることが説明されている[2]。また、`ArgumentParser.error()` は使用法メッセージを標準エラーに表示し、終了ステータス `2` で終了する点も確認できる[2]。

`sys` 日本語版では、`sys.stdin`、`sys.stdout`、`sys.stderr` が標準入力・標準出力・標準エラー出力のファイルオブジェクトであり、`stdin` は対話的入力、`stdout` は `print()` 等、`stderr` はエラーメッセージに使われることを確認した[4]。日本語の非公式記事は今回は主要根拠にせず、公式日本語訳で用語と挙動を照合した。

## 限界と未解決問題

このノートは小さなCLIツールの基礎に絞っている。パッケージ化して `mytool` のような実行コマンドをインストールする方法、`pyproject.toml` の `console_scripts` / entry points、サブコマンド設計、設定ファイル、ログ設計、単体テスト、Windows PowerShell とUnix shellの細かな差は扱っていない。

また、終了コードの体系はツールごとに設計が必要である。Python公式ドキュメントは `0` と非ゼロの基本や、Unixプログラムでの `2` / `1` の慣習に触れているが、すべてのアプリケーションに共通する詳細な番号体系を定めているわけではない[3]。自分のツールでは、READMEや `--help` に「どの失敗で何を返すか」を短く書いておくと、シェルスクリプトやCIから使いやすくなる。

## 次に学ぶべき概念

- `argparse` のサブコマンド
- `argparse` の `type`、`choices`、`nargs`
- `pathlib.Path` とファイル検証
- 標準入力・標準出力・標準エラー
- 終了コード設計
- `pyproject.toml` と entry points
- Typer の `Typer()` と複数コマンド
- Click と Typer の関係
- CLIツールのテスト
- `subprocess` からCLIを呼ぶ方法
- シェルのパイプとリダイレクト
- ログ出力と `--verbose`

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]
- [[asyncの基礎]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- CLIツールを作るの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/CLIツールを作る.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`argparse` -- Parser for command-line options, arguments and subcommands." Python 3.14 documentation. https://docs.python.org/3/library/argparse.html

[2] Python Software Foundation. "`argparse` --- コマンドラインオプションや引数、サブコマンド向けのパーサー." Python 3 日本語ドキュメント. https://docs.python.org/ja/3/library/argparse.html

[3] Python Software Foundation. "`sys` -- System-specific parameters and functions." Python 3.14 documentation. https://docs.python.org/3/library/sys.html#sys.exit

[4] Python Software Foundation. "`sys` --- システム固有のパラメーターと関数." Python 3 日本語ドキュメント. https://docs.python.org/ja/3/library/sys.html

[5] Python Software Foundation. "`pathlib` -- Object-oriented filesystem paths." Python 3.14 documentation. https://docs.python.org/3/library/pathlib.html

[6] Python Software Foundation. "7.2. Reading and Writing Files." The Python Tutorial. https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files

[7] Sebastián Ramírez and Typer contributors. "Typer." Typer documentation. https://typer.tiangolo.com/

[8] Sebastián Ramírez and Typer contributors. "Path." Typer documentation. https://typer.tiangolo.com/tutorial/parameter-types/path/

[9] Sebastián Ramírez and Typer contributors. "File." Typer documentation. https://typer.tiangolo.com/tutorial/parameter-types/file/

[10] Sebastián Ramírez and Typer contributors. "Terminating." Typer documentation. https://typer.tiangolo.com/tutorial/terminating/

## 更新ログ

- 2026-04-30: 初版作成。Python公式 `argparse` / `sys` / `pathlib` / チュートリアル、Typer公式 `Path` / `File` / `Terminating`、Python公式日本語ドキュメントを確認し、CLIツールの基本構成、標準入力、ファイル引数、終了コードを整理した。
