---
title: "Python自動化ミニプロジェクト"
description: "ファイル整理、Web取得、CSV集計、通知などの実用的なPython自動化を、小さく安全に作るための手順を整理する。"
aliases:
  - "Python自動化ミニプロジェクト"
  - "Python自動化"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 自動化
research_question: "ファイル整理、Web取得、CSV集計、通知など、実用的なPython自動化を作るには、どの順序で設計・実装・運用すればよいか。"
source_policy: "Python公式ドキュメント、主要ライブラリ公式ドキュメント、pandas公式ドキュメント、Web取得に関する公式ガイド、日本語のPython公式訳と公的API資料を優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Python自動化ミニプロジェクト

## このノートの問い

ファイル整理、Web取得、CSV集計、通知など、日常作業をPythonで自動化する小さなプロジェクトをどう設計し、どこまで安全策を入れれば実用になるのかを整理する。対象は、Pythonの基礎文法を学び終え、既存のノートでファイル操作、CSV、Web取得、pandas、CLIの入口を学び始めた読者である。

ここでいう「ミニプロジェクト」は、1つの目的、1つの入力、1つの出力を持つ小さな自動化である。たとえば「ダウンロードフォルダのPDFを年月フォルダへ移動する」「公開APIからデータを取得してCSVに保存する」「毎朝CSVを集計して結果を通知する」といった規模を想定する。

## 先に要点

- 自動化は、最初から大きなアプリにせず、「入力を読む」「処理する」「出力する」「記録する」「失敗時に止まる」の5段階に分けると作りやすい。
- ファイル整理では、パスを文字列連結で扱うより `pathlib.Path` を使い、存在確認、拡張子、親ディレクトリ、glob検索を明示するのが安全である。`pathlib` はOSごとのパス意味論に沿ったオブジェクトを提供する標準ライブラリである[1]。
- ファイルの移動・コピー・削除は `shutil` の高水準操作で扱えるが、削除や上書きは取り返しがつきにくいので、まず dry-run を作るべきである[2]。
- CSV集計は小規模なら標準ライブラリの `csv`、表全体の型変換・集計・結合を行うなら `pandas.read_csv()` と `DataFrame` 操作が実用的である[3][4]。
- Web取得は、まず公式APIがあるかを確認し、APIがあるならHTMLスクレイピングよりAPIを優先する。HTTP取得にはRequests、HTML解析にはBeautiful Soupがよく使われるが、利用規約、robots.txt、アクセス頻度への配慮が必要である[5][6][10]。
- 自動化は「成功したか」より「失敗した時に何が起きたかわかるか」が重要である。`logging` を使って開始、対象件数、スキップ理由、例外、終了結果を記録する[7]。
- 毎回手でコードを書き換えて実行する段階を卒業するには、`argparse` で入力フォルダ、出力ファイル、dry-run、verbose などを引数化する[8]。
- 通知は便利だが、メールやチャットの認証情報をコードに直書きしない。SMTPを使う場合でも、接続・認証・送信の境界と秘密情報の管理を分ける[9]。

## 背景

Python自動化の学習では、「便利なライブラリを知ること」と「壊れにくい作業手順を作ること」が混同されやすい。たとえばファイル整理スクリプトは数十行で書けるが、対象フォルダを間違えたまま実行すれば重要ファイルを移動してしまう。Web取得も、サンプルコードだけなら簡単だが、相手サイトの規約や負荷を無視すれば実務では使えない。

したがって、ミニプロジェクトの目的は「一発で長いコードを書くこと」ではなく、次のような安全な型を身につけることにある。

1. 手作業の手順を箇条書きにする。
2. 入力、出力、変更される対象を明確にする。
3. まず読み取り専用で動かす。
4. dry-run で変更予定を確認する。
5. 実行ログを残す。
6. 小さなテストデータで試す。
7. 失敗時の戻し方を用意する。

この型を一度作ると、ファイル整理、Web取得、CSV集計、通知は同じ構造で増やせる。

## 基本概念

### 入力・処理・出力

自動化スクリプトは、まず次の3つに分けて考える。

- 入力: フォルダ、CSV、URL、APIレスポンス、設定ファイル。
- 処理: フィルタ、変換、集計、ファイル名生成、通知文作成。
- 出力: 移動後ファイル、生成CSV、ログ、メール、チャット通知。

この分離をしないと、「Webから取得しながら集計しながら通知する」コードになり、途中の検証が難しくなる。たとえばWeb取得プロジェクトでも、まずレスポンスをJSONまたはHTMLとして保存し、次に保存済みデータを解析し、最後に集計結果を出すと、失敗箇所を切り分けやすい。

### dry-run

dry-run は「実際には変更せず、何を変更する予定かだけ表示する」モードである。ファイル移動、削除、メール送信、API更新のように副作用がある処理では、最初に dry-run を作る価値が高い。`argparse` で `--dry-run` フラグを受け取り、実行部分を分岐させると、CLIとして再利用しやすい[8]。

```python
def move_file(src, dst, dry_run=False):
    if dry_run:
        print(f"DRY-RUN move: {src} -> {dst}")
        return
    dst.parent.mkdir(parents=True, exist_ok=True)
    src.rename(dst)
```

### ログ

`print()` は学習段階では便利だが、後から「いつ、何件処理し、どこで失敗したか」を追うには `logging` の方が向いている。PythonのLogging HOWTOは、ログレベル、出力先、フォーマットを分けて扱う方法を示している[7]。

最低限、次をログに残す。

- 実行開始時刻
- 入力パスまたは取得URL
- 対象件数
- スキップした理由
- エラー内容
- 実行結果

### 設定と秘密情報

通知やWeb APIでは、APIキー、メールパスワード、Webhook URLなどの秘密情報を扱うことがある。これらはコードに直書きせず、環境変数、ローカル設定ファイル、OSの資格情報管理などに分ける。Gitで管理するプロジェクトなら、秘密情報を `.gitignore` 対象にする。

## 主要論点

### 1. ファイル整理プロジェクト

目的例: `Downloads` 内のPDF、画像、CSVを種類別フォルダへ移動する。

最小設計は次の通り。

- 入力: 整理対象フォルダ。
- 処理: 拡張子ごとに分類先を決める。
- 出力: 分類先フォルダへ移動。
- 安全策: dry-run、同名ファイルの衝突回避、対象外ファイルのスキップログ。

`pathlib.Path` は `glob()`、`suffix`、`exists()`、`is_file()`、`mkdir()` などを同じオブジェクトから呼べるため、ファイル整理の入口に向く[1]。コピーや移動をより明示的に扱うなら `shutil.copy2()`、`shutil.move()` などの高水準操作も使える[2]。

```python
from pathlib import Path
import shutil

RULES = {
    ".pdf": "pdf",
    ".csv": "csv",
    ".png": "images",
    ".jpg": "images",
}

def plan_moves(src_dir: Path):
    for path in src_dir.iterdir():
        if not path.is_file():
            continue
        folder = RULES.get(path.suffix.lower())
        if folder is None:
            continue
        yield path, src_dir / folder / path.name

def run(src_dir: Path, dry_run: bool = True):
    for src, dst in plan_moves(src_dir):
        if dry_run:
            print(f"DRY-RUN: {src} -> {dst}")
            continue
        dst.parent.mkdir(exist_ok=True)
        shutil.move(str(src), str(dst))
```

注意点は、最初から削除しないことである。移動先を間違えた時に戻せるよう、まずはコピー、または別フォルダへの移動に留める。

### 2. Web取得プロジェクト

目的例: 公開APIからデータを取得してCSVに保存する。HTMLを解析する場合は、公式APIがない時の補助手段として考える。

RequestsはHTTPリクエストを扱う代表的なPythonライブラリで、GET、パラメータ、レスポンス本文、JSONレスポンスなどを簡潔に扱える[5]。HTML解析ではBeautiful Soupが、HTMLやXMLからタグ検索・テキスト抽出を行うためのAPIを提供する[6]。

ただし、実用上は技術より先に次を確認する。

- 公式APIがあるか。
- 利用規約で自動取得が許されているか。
- robots.txt でクローラー向けの制御が示されているか。
- ログインが必要なページ、個人情報、著作物を扱っていないか。
- 短時間に大量アクセスしない設計になっているか。

Googleのrobots.txt解説は、robots.txt がクローラーに対してアクセス可否を伝える仕組みであることを説明している[10]。また、日本の公的データでは e-Stat のように公式APIが用意されている例があり、統計データ取得はHTMLを解析するよりAPI利用を優先しやすい[11]。

```python
import requests

def fetch_json(url: str, params: dict | None = None) -> dict:
    response = requests.get(url, params=params, timeout=10)
    response.raise_for_status()
    return response.json()
```

HTML解析を行う場合でも、取得と解析を分ける。

```python
from bs4 import BeautifulSoup

def extract_titles(html: str) -> list[str]:
    soup = BeautifulSoup(html, "html.parser")
    return [h.get_text(strip=True) for h in soup.select("h2")]
```

### 3. CSV集計プロジェクト

目的例: 売上CSVを読み、日付別・カテゴリ別に集計して `summary.csv` を作る。

標準ライブラリの `csv` は、行単位で読み書きする小さな処理に向く。Python公式ドキュメントは、`csv.reader`、`csv.writer`、`DictReader`、`DictWriter` を提供し、CSVの方言差にも対応するためのオプションを持つと説明している[3]。

一方、集計・型変換・欠損処理・結合まで行うならpandasが向く。`pandas.read_csv()` はCSVをDataFrameに読み込む入口で、区切り文字、ヘッダー、列名、型、エンコーディングなどを指定できる[4]。

```python
import pandas as pd

def summarize_sales(input_csv: str, output_csv: str):
    df = pd.read_csv(input_csv, encoding="utf-8")
    summary = (
        df.groupby(["date", "category"], as_index=False)["amount"]
        .sum()
        .sort_values(["date", "category"])
    )
    summary.to_csv(output_csv, index=False, encoding="utf-8")
```

実務で壊れやすい点は、文字コード、日付形式、列名変更、空欄、数値のカンマ、同じ名前の列である。最初に「期待する列名」を定義し、足りない列があれば処理を止めると安全である。

```python
REQUIRED_COLUMNS = {"date", "category", "amount"}

missing = REQUIRED_COLUMNS - set(df.columns)
if missing:
    raise ValueError(f"必要な列がありません: {sorted(missing)}")
```

### 4. 通知プロジェクト

目的例: 集計結果に異常値があった時だけメールで知らせる。

Python標準ライブラリの `smtplib` はSMTPクライアントを提供し、SMTPまたはSMTP_SSL接続を使ってメール送信処理を組み立てられる[9]。ただし、メール送信は認証情報、送信制限、迷惑メール判定、添付ファイル、文字化けなどの実務上の問題が多い。最初は「通知文をファイルに書く」「標準出力に出す」段階を作り、その後にメールやチャットへつなぐとよい。

通知の判断は、処理本体から分ける。

```python
def build_message(summary) -> str:
    total = summary["amount"].sum()
    return f"本日の合計: {total:,} 円"
```

送信処理は、設定と秘密情報を外から渡す。

```python
import os
import smtplib
from email.message import EmailMessage

def send_mail(to_addr: str, subject: str, body: str):
    msg = EmailMessage()
    msg["Subject"] = subject
    msg["From"] = os.environ["MAIL_FROM"]
    msg["To"] = to_addr
    msg.set_content(body)

    with smtplib.SMTP_SSL(os.environ["SMTP_HOST"], 465) as smtp:
        smtp.login(os.environ["SMTP_USER"], os.environ["SMTP_PASSWORD"])
        smtp.send_message(msg)
```

### 5. CLI化して再利用する

ミニプロジェクトを毎回エディタから実行するだけだと、入力先を変えるたびにコードを書き換えることになる。`argparse` は、コマンドライン引数、オプション、ヘルプ表示、解析エラーを扱う標準ライブラリである[8]。

```python
import argparse
from pathlib import Path

def build_parser():
    parser = argparse.ArgumentParser()
    parser.add_argument("input_dir", type=Path)
    parser.add_argument("--dry-run", action="store_true")
    parser.add_argument("--verbose", action="store_true")
    return parser

def main(argv=None) -> int:
    args = build_parser().parse_args(argv)
    run(args.input_dir, dry_run=args.dry_run)
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

この形にすると、後からタスクスケジューラ、cron、CI、別のPythonコードから呼び出しやすくなる。

## 信頼できるソースの読み方

このテーマでは、論文よりも公式ドキュメントと一次資料の比重が高い。Python自動化は、実装APIの正確さ、バージョン差、運用上の注意が重要だからである。

- Python標準ライブラリ: `pathlib`、`shutil`、`csv`、`logging`、`argparse`、`smtplib` はPython公式ドキュメントを一次資料として読む[1][2][3][7][8][9]。
- 外部ライブラリ: Requests、Beautiful Soup、pandas は各プロジェクトの公式ドキュメントを優先する[4][5][6]。
- Web取得の作法: 個別サイトの利用規約、公式API、robots.txt、Google Search Central のようなクローリング関連の公式解説を確認する[10]。
- 日本の公開データ: e-Stat のように公式APIが提供されている場合は、HTMLスクレイピングよりAPI仕様を優先する[11]。

ブログ記事やQ&Aは、具体的な詰まりどころを知るには役立つが、仕様の根拠にはしない。とくにWeb取得や通知は、サービス側の規約・認証方式・レート制限が変わるため、最終確認は公式資料に戻す。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版で `pathlib` など標準ライブラリの概念を確認できる[12]。ただし、翻訳は読みやすい一方で、最新リリースとの差分や微妙な表現は英語版の原文も合わせて確認した方がよい。

Web取得については、Google Search Central の日本語ページで robots.txt の基本的な役割を確認できる[10]。また、日本の公的統計データでは e-Stat がAPI機能を公式に提供しており、公開データ取得の練習題材としては、任意サイトのHTMLを取るより扱いやすい[11]。

今回のノートでは、日本語ソースは「理解の補助」と「日本国内の公開データ取得先の確認」に使い、API仕様やPython APIの根拠は主に公式英語ドキュメントで補強した。

## 限界と未解決問題

- このノートは、Windowsタスクスケジューラ、cron、GitHub Actions などの定期実行設定までは詳述しない。
- Web取得の法的判断はサイト、データ、利用目的、契約条件によって変わるため、「robots.txt を見れば必ず合法」とは言えない。robots.txt は重要な確認材料だが、利用規約や公式APIの有無も合わせて見る必要がある[10]。
- 通知はメールだけでなくSlack、Discord、Teams、LINE、Webhookなど多数の経路がある。どれを使うかは運用環境と秘密情報管理のしやすさで決める。
- pandasは強力だが、ファイルサイズが大きい場合はメモリ、型推論、分割読み込み、データベース利用を検討する必要がある。
- ファイル整理で削除や上書きを扱う場合は、バックアップ、ゴミ箱への移動、復旧手順、監査ログを別途設計するべきである。

## 次に学ぶべき概念

- `pathlib.Path` によるパス操作
- `shutil` によるコピー・移動
- `argparse` によるCLI化
- `logging` による実行ログ
- `csv.DictReader` と `csv.DictWriter`
- `pandas.read_csv()` と `groupby`
- Requests の `timeout` と `raise_for_status()`
- Beautiful Soup のCSSセレクタ
- APIキーと環境変数
- dry-run と冪等性
- タスクスケジューラ / cron
- 例外処理とリトライ

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- Python自動化ミニプロジェクトの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/Python自動化ミニプロジェクト.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`pathlib` — Object-oriented filesystem paths." Python 3.14.4 documentation. https://docs.python.org/3/library/pathlib.html

[2] Python Software Foundation. "`shutil` — High-level file operations." Python 3.14.4 documentation. https://docs.python.org/3/library/shutil.html

[3] Python Software Foundation. "`csv` — CSV File Reading and Writing." Python 3.14.4 documentation. https://docs.python.org/3/library/csv.html

[4] pandas development team. "pandas.read_csv." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html

[5] Requests contributors. "Quickstart." Requests 2.33.1 documentation. https://requests.readthedocs.io/en/latest/user/quickstart/

[6] Leonard Richardson. "Beautiful Soup Documentation." Beautiful Soup documentation. https://beautiful-soup.readthedocs.io/en/latest/

[7] Python Software Foundation. "Logging HOWTO." Python 3.14.4 documentation. https://docs.python.org/3/howto/logging.html

[8] Python Software Foundation. "`argparse` — Parser for command-line options, arguments and subcommands." Python 3.14.4 documentation. https://docs.python.org/3/library/argparse.html

[9] Python Software Foundation. "`smtplib` — SMTP protocol client." Python 3.14.4 documentation. https://docs.python.org/3/library/smtplib.html

[10] Google. "robots.txt の概要とガイド." Google Search Central. https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=ja

[11] 独立行政法人統計センター. "政府統計の総合窓口(e-Stat) API機能." https://www.e-stat.go.jp/api/

[12] Python Software Foundation. "`pathlib` --- オブジェクト指向のファイルシステムパス." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/library/pathlib.html

## 更新ログ

- 2026-04-30: 初版作成。ファイル整理、Web取得、CSV集計、通知をミニプロジェクトとして整理し、既存ノートへの内部リンクとMOC更新候補を追加。
