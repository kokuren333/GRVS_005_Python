---
title: "Pythonアプリ化ミニプロジェクト"
description: "分析処理や機械学習モデルを、CLIまたはFastAPIで再利用できる小さなPythonアプリにするための手順を整理する。"
aliases:
  - "Pythonアプリ化ミニプロジェクト"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - CLI
  - FastAPI
  - packaging
research_question: "分析やモデルをCLIまたはFastAPIで使える小さなアプリにするには、どの順番で処理・入出力・依存関係・テスト・実行口を整理すればよいか。"
source_policy: "Python公式、PyPA仕様、FastAPI/Pydantic/Uvicorn公式、scikit-learn公式、NIST SSDF、12-Factor Appを優先し、日本語ではPython公式日本語版、PyPA日本語版、FastAPI日本語版で用語と説明範囲を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Pythonアプリ化ミニプロジェクト

## このノートの問い

分析ノートブック、単発スクリプト、学習済みモデルを「あとから同じ入力で動かせる小さなアプリ」にするには何を整理すればよいか。ここでは、最初の到達点を次の2種類に分ける。

- CLI: `python -m app predict input.csv --output result.csv` のようにターミナルから使う。
- FastAPI: `POST /predict` にJSONを送り、JSONで結果を返すローカルまたは小規模APIにする。

## 先に要点

- 最初に作るべきものは画面ではなく、入力を受け取り、純粋なPython関数で処理し、結果を返す「中核関数」である。CLIもAPIも、この中核関数を呼ぶ薄い入口にすると、テストと再利用がしやすい。
- CLI入口は標準ライブラリの `argparse` で十分に始められる。`argparse` は引数仕様、ヘルプ表示、不正引数エラーをまとめて扱う公式の標準機能である[1]。
- 配布可能なコマンドにしたい場合は、`pyproject.toml` の `[project.scripts]` に `command-name = "package.module:main"` を宣言する。PyPA仕様では `[project.scripts]` がコンソールスクリプト用の入口点に対応する[2][3]。
- FastAPI化では、`FastAPI()` インスタンス、path operation、Pydanticモデル、戻り値の型を揃える。FastAPIは型ヒントとPydanticを使って入力検証、JSON処理、OpenAPIドキュメント生成を連動させる[4][5]。
- ローカル開発では `uvicorn main:app --reload` や `fastapi dev` で動作確認する。Uvicornの本番・開発オプションはサーバー実行方式と分けて考える[6]。
- scikit-learnモデルを保存して使う場合、pickle/joblib系は読み込み時に任意コード実行リスクがあるため、信頼できないファイルをロードしてはいけない。モデル保存形式は、セキュリティ、再現性、依存バージョン固定を含めて選ぶ[7]。
- 設定値や秘密情報はコードに直書きしない。環境ごとに変わる設定を環境変数へ出す考え方は12-Factor Appの基本原則と整合する[8]。
- 小さなアプリでも、依存関係、テスト、ログ、入力検証、エラー時のふるまいを最低限決める。NIST SSDFも、脆弱性を減らし、影響を抑え、原因へ対応するための安全な開発実践を推奨している[9]。

## 背景

Python学習では、最初はノートブックや1ファイルのスクリプトで十分なことが多い。しかし、分析やモデルを他人に渡す、毎日同じ処理を走らせる、別のプログラムから呼ぶ、Dockerやサーバー上で動かす、といった段階になると「どこから入力を受け、どの関数が処理し、どの形式で出力するか」を固定する必要が出てくる。

ここで重要なのは、いきなり大規模なWebアプリを作らないことである。まずは、`src/` 配下に処理本体を置き、CLIかAPIのどちらか一方の入口を付け、テストで代表例を固定する。これだけでも、手元の分析を「再実行できる道具」に近づけられる。

## 基本概念

### 中核関数

中核関数は、アプリの本体である。たとえばCSVを読み、特徴量を整え、予測結果を返す処理なら、CLI引数やHTTPリクエストに直接依存させず、次のような関数へ寄せる。

```python
from pathlib import Path
import pandas as pd


def predict_csv(input_path: Path) -> pd.DataFrame:
    df = pd.read_csv(input_path)
    result = df.assign(score=0.0)
    return result
```

この関数をCLIから呼べばコマンドになり、FastAPIから呼べばAPIになる。入口と処理本体を分けると、[[functionの作り方]]、[[moduleとimport]]、[[pytestの基礎]] の知識をそのまま使える。

### CLI入口

CLIでは、引数を読む層と処理する層を分ける。`argparse.ArgumentParser` は位置引数、オプション、フラグを定義し、`parse_args()` で `Namespace` に変換する[1]。

```python
# src/myapp/cli.py
from pathlib import Path
import argparse

from .core import predict_csv


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("input", type=Path)
    parser.add_argument("-o", "--output", type=Path, required=True)
    args = parser.parse_args(argv)

    result = predict_csv(args.input)
    result.to_csv(args.output, index=False)
    return 0
```

学習順としては [[CLIツールを作る]]、[[pathlibの使い方]]、[[CSVの扱い]]、[[loggingの基礎]] が近い。

### `pyproject.toml` とコマンド登録

プロジェクトとして育てるなら、`pyproject.toml` に依存関係と実行入口を書く。PyPAの仕様では、`[build-system]`、`[project]`、`[tool]` が `pyproject.toml` の主要な表であり、`[project.scripts]` はインストール時にコンソールコマンドを作る入口点として扱われる[2][3]。

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pandas", "scikit-learn"]

[project.scripts]
myapp-predict = "myapp.cli:main"
```

この段階では [[pyproject.tomlの基礎]]、[[pipと依存関係管理]]、[[virtual environment]] を合わせて確認するとよい。

### FastAPI入口

FastAPIでは、HTTPの入口を薄くし、中核関数を呼ぶ。FastAPIの最小構成は `app = FastAPI()` とデコレータ付きのpath operationであり、ローカルでは `fastapi dev` やUvicornで実行できる[4][6]。

```python
# src/myapp/api.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class PredictRequest(BaseModel):
    values: list[float]


class PredictResponse(BaseModel):
    score: float


@app.post("/predict", response_model=PredictResponse)
def predict(request: PredictRequest) -> PredictResponse:
    score = sum(request.values) / len(request.values)
    return PredictResponse(score=score)
```

Pydanticモデルは `BaseModel` を継承し、注釈付き属性でスキーマを定義する。Pydanticは入力を解析・検証し、結果のモデルが定義された型や制約に合うようにする[5]。関連ノートは [[FastAPIの基礎]]、[[APIを使う]]、[[JSONの扱い]]、[[Pythonの型]]。

### モデル保存とロード

学習済みモデルをアプリで使う場合は、保存形式とロード時の信頼境界を決める。scikit-learn公式は、ONNX、skops.io、pickle、joblib、cloudpickleなどの選択肢を比較し、pickle/joblib/cloudpickle系はpickleプロトコル由来の任意コード実行リスクを持つため、信頼済みの成果物だけをロードするよう注意している[7]。

実務的には、次を記録する。

- モデルファイルの生成元
- 学習時のPython、scikit-learn、依存ライブラリのバージョン
- 学習データまたはデータスナップショット
- 代表入力に対する期待出力
- ロードしてよいファイルの場所と権限

## 主要論点

### CLIとFastAPIのどちらから始めるか

自分やチームがバッチ処理として使うだけならCLIが先でよい。ファイル入力、標準出力、終了コード、ログが整理されていれば、自動実行やスケジューラに乗せやすい。`argparse` と `[project.scripts]` だけで小さく始められる[1][3]。

別アプリから呼ぶ、JSONで入力したい、ブラウザや別言語クライアントから利用したい場合はFastAPIが向いている。FastAPIはOpenAPIドキュメントを生成し、`/docs` で対話的に確認できるため、入力・出力の契約を共有しやすい[4]。

### 最小ディレクトリ構成

最初のミニプロジェクトなら、次の程度で足りる。

```text
myapp/
  pyproject.toml
  src/
    myapp/
      __init__.py
      core.py
      cli.py
      api.py
  tests/
    test_core.py
```

`core.py` に処理本体、`cli.py` にコマンド入口、`api.py` にHTTP入口を置く。CLIとAPIが同じ `core.py` を呼べるかを確認できれば、アプリ化の設計は大きく崩れにくい。

### 入力検証とエラー処理

CLIでは、不正な引数は `argparse` に任せ、ファイルが存在しない、列が足りない、モデルがロードできない、といった処理上のエラーは読みやすいメッセージで `stderr` に出し、非ゼロ終了コードを返す。APIでは、リクエストの形はPydanticモデルで検証し、業務上のエラーはHTTPステータスとJSONレスポンスで返す。

入力検証は便利機能ではなく、境界の明確化である。CLIならコマンドライン引数とファイル、APIならHTTPリクエスト、モデルアプリなら保存済みモデルファイルが信頼境界になる。

### 設定と秘密情報

ファイルパス、モデルパス、APIキー、実行モードなど環境ごとに変わる値をコードに直書きすると、再利用と公開が難しくなる。12-Factor Appは、デプロイごとに変わる設定をコードから分離し、環境変数に置くことを原則としている[8]。小さな学習プロジェクトでも、少なくとも秘密情報はコードやGit管理対象に入れない。

### テストの置き方

まず `core.py` の中核関数をテストする。CLIやAPIのテストはその次でよい。代表入力に対して同じ出力が返ること、欠損列や空データで期待したエラーになること、モデルファイルが存在しない場合に失敗することを確認する。

このノートの範囲では詳細に扱わないが、依存関係の脆弱性、成果物の完全性、ビルド手順の再現性も、公開や共有に進む段階では避けて通れない。NIST SSDFは安全なソフトウェア開発を、脆弱性の低減、影響緩和、根本原因への対応という観点から整理している[9]。

## 信頼できるソースの読み方

このテーマでは、論文よりも公式仕様・公式ドキュメント・セキュリティ公的文書を優先する。

- Python標準機能: Python公式ドキュメントを一次資料にする。`argparse` の挙動はバージョン差があるため、対象Pythonバージョンのページを見る[1]。
- パッケージ化: PyPA仕様とPython Packaging User Guideを優先する。特に `[project.scripts]` はブログ記事ではなく仕様で確認する[2][3]。
- FastAPI: FastAPI公式、Pydantic公式、Uvicorn公式を分けて読む。FastAPIはWebフレームワーク、Pydanticはデータモデル、UvicornはASGIサーバーであり、責務が違う[4][5][6]。
- モデル保存: scikit-learn公式のモデル永続化ページを優先する。保存形式の使いやすさだけでなく、ロード時の任意コード実行リスクを読む[7]。
- 運用・セキュリティ: 12-Factor Appは設計原則、NIST SSDFは公的な安全開発フレームワークとして読む。小規模プロジェクトでは全部を導入するのではなく、設定分離、依存関係、検証、ログから取り込む[8][9]。

## 日本語ソースで確認した点

Python公式日本語版で、`argparse` がコマンドライン引数、オプション、サブコマンド向けのパーサーであり、引数仕様、ヘルプ、不正引数エラーを扱う説明を確認した[1]。

PyPAの日本語版では、`pyproject.toml` に `[build-system]`、`[project]`、`[tool]` を置く説明、`[project.scripts]` の完全な例、依存関係や `requires-python` の書き方を確認した[2]。

FastAPI日本語版では、最小アプリ、`fastapi dev`、`http://127.0.0.1:8000/docs` の対話的APIドキュメント、OpenAPIへのつながりを確認した[4]。ただし日本語翻訳ページにはAI翻訳を含む旨の注記があるため、最終的な仕様確認は英語版・公式APIリファレンスと照合する。

## 限界と未解決問題

- このノートは「小さなアプリ化」の手順を扱う。認証、権限管理、監視、CI/CD、本番インフラ、負荷試験は扱いきれていない。
- FastAPIの本番運用では、Uvicorn単体、Gunicorn連携、リバースプロキシ、コンテナ、クラウド環境などの選択が必要になる[6]。
- モデル保存はライブラリと用途に依存する。scikit-learn以外の深層学習フレームワーク、ONNX化、特徴量前処理の再現性は別ノートで扱う必要がある。
- セキュリティ対策は「小さいから不要」ではないが、学習段階でNIST SSDFを全項目適用するのは重すぎる。まずは秘密情報を分離し、信頼できないモデルファイルをロードしない、依存関係を記録する、代表入力でテストするところから始める。

## 次に学ぶべき概念

- CLIの終了コードと標準入出力
- `argparse` のサブコマンド
- `pyproject.toml` の `[project.scripts]`
- Pydanticモデルとバリデーション
- FastAPIのリクエストボディとレスポンスモデル
- UvicornとASGI
- モデル永続化とpickleのリスク
- 環境変数による設定管理
- ログ設計
- テスト用fixture
- Dockerによる実行環境固定
- OpenAPIスキーマ

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Python分析ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- Pythonアプリ化ミニプロジェクトの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/Pythonアプリ化ミニプロジェクト.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`argparse` — Parser for command-line options, arguments and subcommands." Python 3.12 Documentation. https://docs.python.org/3.12/library/argparse.html / 日本語版: https://docs.python.org/ja/3.12/library/argparse.html

[2] Python Packaging Authority. "Writing your `pyproject.toml`." Python Packaging User Guide. https://packaging.python.org/en/latest/guides/writing-pyproject-toml/ / 日本語版: https://packaging.python.org/ja/latest/guides/writing-pyproject-toml/

[3] Python Packaging Authority. "Entry points specification." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/entry-points/

[4] FastAPI. "First Steps." FastAPI Documentation. https://fastapi.tiangolo.com/tutorial/first-steps/ / 日本語版: https://fastapi.tiangolo.com/ja/tutorial/first-steps/

[5] Pydantic. "Models." Pydantic Documentation. https://docs.pydantic.dev/latest/concepts/models/

[6] Uvicorn. "Deployment." Uvicorn Documentation. https://www.uvicorn.org/deployment/

[7] scikit-learn developers. "Model persistence." scikit-learn Documentation. https://scikit-learn.org/stable/model_persistence.html

[8] Adam Wiggins. "III. Config." The Twelve-Factor App. https://www.12factor.net/config

[9] NIST. "Secure Software Development Framework (SSDF) Version 1.1: Recommendations for Mitigating the Risk of Software Vulnerabilities." NIST SP 800-218. https://doi.org/10.6028/NIST.SP.800-218

## 更新ログ

- 2026-04-30: 初版作成。CLI/FastAPIで小さなPythonアプリにする手順、ソース評価、既存ノートリンク、MOC更新候補を整理。
