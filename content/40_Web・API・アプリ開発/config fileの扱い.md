---
title: "config fileの扱い"
description: "Pythonでenv、TOML、YAML、JSONを使って設定値をコードから分離する考え方と実装上の注意を整理する。"
aliases:
  - "設定ファイルの扱い"
  - "Python config file"
  - "env TOML YAML JSON"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - configuration
created: "2026-04-30"
updated: "2026-04-30"
---

# config fileの扱い

## このノートの問い

Pythonでアプリやスクリプトを書くとき、APIキー、DB接続先、ログレベル、入力ファイルの場所、しきい値のような「実行環境や用途によって変わる値」を、コード本体からどう分離すればよいか。特に `.env` / 環境変数、TOML、YAML、JSON をどう使い分け、Pythonコードからどう読み込めばよいかを整理する。

## 先に要点

- 設定値は「コードを変えずに変えたい値」であり、コード内の定数として埋め込むより、環境変数や設定ファイルから読み込む形に分離するのが基本である。Twelve-Factor App は、デプロイごとに変わる設定を環境変数に置くことを強く推奨している [1]。
- 秘密情報、たとえば API キー、DB パスワード、トークンは、リポジトリにコミットする設定ファイルよりも環境変数やシークレット管理サービスに寄せる。`.env` は主にローカル開発の補助であり、秘密を含むなら `.gitignore` に入れる [1][8]。
- TOML は設定ファイル用に設計された仕様で、Python 3.11 以降は標準ライブラリ `tomllib` で読み込める。ただし `tomllib` は読み込み専用で、書き込みは別ライブラリが必要である [2][6]。
- YAML は人間が読み書きしやすく、複雑な階層設定に向くが、Python では PyYAML の `yaml.load()` を信頼できない入力に使うのは危険なので、通常は `yaml.safe_load()` を使う [3][9]。
- JSON は標準化されたデータ交換形式で、Python標準の `json` で扱える。設定にも使えるが、標準JSONにはコメントがないため、人間が手で編集する設定ファイルとしては TOML や YAML より不便な場面がある [4][7]。
- 設定を読み込んだら、アプリ全体に生の `dict` や `os.environ` を散らすより、入口で型変換・必須チェック・デフォルト値適用をして、設定オブジェクトにまとめると保守しやすい。

## 背景

小さなスクリプトでは、次のように値を直接コードに書いても動く。

```python
API_BASE_URL = "https://api.example.com"
TIMEOUT_SECONDS = 10
INPUT_PATH = "data/input.csv"
```

しかし、開発環境と本番環境で接続先が違う、ローカルでは小さなテストファイルを読む、本番ではログレベルを変える、といった場面では、コード変更なしで値だけを差し替えたくなる。さらに、APIキーやパスワードをコードに書くと、Gitに残ったり、他人に共有されたりするリスクが高い。

そのため、設定値をコードから分離する。設定の分離には大きく分けて、OSや実行環境から渡される「環境変数」と、プロジェクト内外のファイルから読む「設定ファイル」がある。Twelve-Factor App の文脈では、デプロイごとに変わる設定は環境変数に置くのが原則とされる [1]。一方で、アプリの既定値、複数のパラメータ、ローカル実験条件のような構造化された値は、TOML、YAML、JSON などのファイルにまとめると読みやすい。

## 基本概念

### 環境変数と `.env`

環境変数は、プロセスの外側から渡される文字列のキー・値である。Pythonでは `os.environ` や `os.getenv()` で読める。Python公式ドキュメントでは、`os.environ` はプロセス環境を表すマッピングであり、キーと値は文字列として扱われる [5]。

```python
import os

api_key = os.environ["API_KEY"]          # 必須なら KeyError で落とす
debug = os.getenv("DEBUG", "false")      # 任意ならデフォルト値を置く
```

`.env` ファイルは、環境変数を毎回シェルで設定する手間を減らすために、ローカル開発でよく使われる。`python-dotenv` は `.env` のキー・値を読み、`os.environ` に設定できる [8]。

```text
# .env
API_KEY=local-dev-key
LOG_LEVEL=DEBUG
TIMEOUT_SECONDS=10
```

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.environ["API_KEY"]
log_level = os.getenv("LOG_LEVEL", "INFO")
timeout = int(os.getenv("TIMEOUT_SECONDS", "10"))
```

`.env` は便利だが、秘密情報を含むならリポジトリに入れない。代わりに `.env.example` のようなファイルで必要なキー名だけを共有する。

```text
# .env.example
API_KEY=
LOG_LEVEL=INFO
TIMEOUT_SECONDS=10
```

### TOML

TOML は設定ファイル向けに設計された、UTF-8 のテキスト形式である。仕様上、キーと値、テーブル、配列、文字列、整数、浮動小数点数、真偽値、日時などを表せる [2]。Pythonでは `pyproject.toml` でも広く使われる。

```toml
# config.toml
[app]
name = "sample-app"
debug = true
timeout_seconds = 10

[paths]
input = "data/input.csv"
output = "data/output.csv"
```

Python 3.11 以降では `tomllib` で読み込む。

```python
import tomllib

with open("config.toml", "rb") as f:
    config = tomllib.load(f)

name = config["app"]["name"]
timeout = config["app"]["timeout_seconds"]
input_path = config["paths"]["input"]
```

`tomllib.load()` はバイナリファイルオブジェクトを受け取り、TOMLの文字列・整数・真偽値・日時・配列・テーブルなどをPythonの `str`、`int`、`bool`、`datetime`、`list`、`dict` などへ変換する [6]。ただし標準ライブラリの `tomllib` はTOMLの「読み込み」専用で、書き込みや既存ファイルのスタイル保持編集には対応しない [6]。

### YAML

YAML は、インデントで階層を表し、人間が読み書きしやすいことを重視したデータシリアライズ言語である [3]。複雑な設定、リスト、ネストした辞書を比較的読みやすく書ける。

```yaml
# config.yaml
app:
  name: sample-app
  debug: true
  timeout_seconds: 10

paths:
  input: data/input.csv
  output: data/output.csv
```

Python標準ライブラリにはYAMLパーサーがないため、よく使われる選択肢は PyYAML である。設定ファイルとして読むだけなら `safe_load()` を使う。

```python
import yaml

with open("config.yaml", "r", encoding="utf-8") as f:
    config = yaml.safe_load(f)

debug = config["app"]["debug"]
```

PyYAML公式ドキュメントは、信頼できない入力に対して `yaml.load()` を使うのは安全ではなく、任意のPythonオブジェクト構築につながり得るため、`safe_load()` を確認するよう警告している [9]。YAML は便利だが、真偽値・日付・数値の自動解釈やインデントミスで意図しない型になることがあるため、読み込み後の型チェックが重要である。

### JSON

JSON は軽量な、テキストベースの、言語非依存なデータ交換形式として標準化されている [4]。Pythonでは標準ライブラリ `json` で読み書きできる [7]。

```json
{
  "app": {
    "name": "sample-app",
    "debug": true,
    "timeout_seconds": 10
  },
  "paths": {
    "input": "data/input.csv",
    "output": "data/output.csv"
  }
}
```

```python
import json

with open("config.json", "r", encoding="utf-8") as f:
    config = json.load(f)

timeout = config["app"]["timeout_seconds"]
```

JSON は他言語やWeb APIとの互換性が強い。一方で、標準のJSONにはコメントがなく、末尾カンマも許されないため、人間が手で頻繁に編集する設定ファイルとしては窮屈なことがある [4][7]。既存ノートでは [[JSONの扱い]] も参照するとよい。

## 主要論点

### 1. 何をどこに置くか

実務では「全部を1形式に寄せる」より、値の性質で置き場所を分ける方が扱いやすい。

| 種類 | 向く値 | Pythonでの読み方 | 注意点 |
|---|---|---|---|
| 環境変数 | APIキー、DB URL、トークン、本番/検証/開発で変わる値 | `os.environ`, `os.getenv()` | 文字列なので型変換が必要。秘密情報のログ出力に注意 |
| `.env` | ローカル開発用の環境変数 | `python-dotenv` | 秘密を含むならコミットしない |
| TOML | アプリ設定、ツール設定、型のある小中規模設定 | `tomllib` | 標準では読み込み専用 |
| YAML | ネストが深い設定、CI/CD、宣言的な構成 | `yaml.safe_load()` | 安全なローダーと型チェックが重要 |
| JSON | API互換、機械生成設定、他言語共有 | `json.load()` | コメント不可で手編集にやや不向き |

たとえば、アプリの構造的な既定値は `config.toml` に置き、秘密情報だけ環境変数で上書きする設計が分かりやすい。

```toml
# config.toml
[app]
log_level = "INFO"
timeout_seconds = 10

[api]
base_url = "https://api.example.com"
```

```python
import os
import tomllib

with open("config.toml", "rb") as f:
    config = tomllib.load(f)

api_key = os.environ["API_KEY"]
base_url = os.getenv("API_BASE_URL", config["api"]["base_url"])
timeout = int(os.getenv("TIMEOUT_SECONDS", config["app"]["timeout_seconds"]))
```

### 2. 設定の入口を1か所にまとめる

設定読み込みのコードを各モジュールに散らすと、どの値が必須なのか、どこで型変換されるのか、どの優先順位で上書きされるのかが分かりにくくなる。小さなアプリでも `load_settings()` のような関数を作り、そこで読み込み、型変換、検証を行うとよい。

```python
from dataclasses import dataclass
import os
import tomllib


@dataclass(frozen=True)
class Settings:
    api_key: str
    base_url: str
    timeout_seconds: int
    debug: bool


def parse_bool(value: str) -> bool:
    normalized = value.strip().lower()
    if normalized in {"1", "true", "yes", "on"}:
        return True
    if normalized in {"0", "false", "no", "off"}:
        return False
    raise ValueError(f"invalid boolean value: {value!r}")


def load_settings(path: str = "config.toml") -> Settings:
    with open(path, "rb") as f:
        file_config = tomllib.load(f)

    app = file_config.get("app", {})
    api = file_config.get("api", {})

    return Settings(
        api_key=os.environ["API_KEY"],
        base_url=os.getenv("API_BASE_URL", api.get("base_url", "")),
        timeout_seconds=int(os.getenv("TIMEOUT_SECONDS", app.get("timeout_seconds", 10))),
        debug=parse_bool(os.getenv("DEBUG", str(app.get("debug", False)))),
    )
```

この形にすると、他のコードは `settings.api_key` のように型変換済みの値を読むだけでよい。`dict` のキー文字列を各所に散らさないので、[[dictの基礎]] を学んだ後の設計例としても理解しやすい。

### 3. 優先順位を明示する

設定値の上書きルールは、あとからバグの温床になりやすい。よくある優先順位は次の通りである。

1. コマンドライン引数
2. 環境変数
3. ローカル設定ファイル
4. デフォルト設定

この順序は絶対ではないが、「どちらが勝つか」を明文化することが重要である。Twelve-Factor App の観点では、デプロイごとに変わる値を環境変数で注入できることが重要なので、環境変数を設定ファイルより高い優先度にする設計が多い [1]。

### 4. 例外とエラー表示

設定読み込みでありがちな失敗は、ファイルがない、JSON/TOML/YAMLの構文が壊れている、必須キーがない、型変換に失敗する、というものだ。これらはアプリ起動時に早く検出し、どの設定値が問題か分かるエラーにする。

```python
def require_env(name: str) -> str:
    try:
        return os.environ[name]
    except KeyError as exc:
        raise RuntimeError(f"required environment variable is missing: {name}") from exc
```

例外の基本は [[exception処理]]、ファイル読み込みの基本は [[file I_Oの基礎]]、パス指定は [[pathlibの使い方]] と合わせて確認するとよい。

### 5. 秘密情報を設定ファイルに混ぜない

`.env` や `config.local.toml` を「Gitに入れない前提」で使うことはある。しかし、ファイルは誤ってコミットされやすく、コピーもされやすい。Twelve-Factor App は、コードベースをいつでも公開できるかを設定分離のテストとして挙げている [1]。この観点では、秘密情報は環境変数、クラウドのシークレット管理、CI/CDのシークレット機能などから注入するのが望ましい。

## 信頼できるソースの読み方

このテーマでは、信頼度の高いソースは次の順で読むとよい。

- 形式仕様: JSON は RFC 8259、TOML は TOML v1.0.0、YAML は YAML 1.2.2 仕様を一次資料として確認する [2][3][4]。
- Python標準ライブラリ: `os.environ`、`tomllib`、`json`、`configparser` は Python公式ドキュメントを優先する [5][6][7][10]。
- サードパーティライブラリ: PyYAML、python-dotenv は公式ドキュメントや PyPI プロジェクトページを確認する [8][9]。
- 設計原則: 設定値をコードから分離する思想は Twelve-Factor App の Config 節を確認する [1]。

ブログ記事は、具体例や補助説明としては便利だが、仕様や安全性の根拠としては公式仕様・公式ドキュメントを優先する。

## 日本語ソースで確認した点

日本語では、Twelve-Factor App の日本語訳で「設定を環境変数に格納する」という原則と、設定をコードから厳密に分離する考え方を確認した [10]。また、Python 公式日本語ドキュメントで `configparser`、`tomllib`、`json`、`os.environ` の説明を確認した [10]。特に `configparser` の日本語ドキュメントでは、INI風の設定ファイルは値を常に文字列として保存し、必要に応じて `getint()`、`getfloat()`、`getboolean()` などで変換する点が説明されている [10]。

日本語の解説記事にも YAML の `safe_load()` を推奨するものは多いが、このノートでは安全性の根拠として PyYAML 公式ドキュメントを優先した [9]。

## 限界と未解決問題

- このノートは Python の標準ライブラリと代表的な設定形式の扱いを中心にした。Pydantic Settings、Dynaconf、Hydra、OmegaConf のような設定管理ライブラリの比較は扱っていない。
- `.env` の形式は、TOMLやJSONのような厳密な標準仕様ではなく、実装ごとの差があり得る。`python-dotenv` を使うなら、その実装がサポートする構文を確認する必要がある [8]。
- YAML は仕様が大きく、実装ごとの解釈差や暗黙の型変換が問題になり得る。チームで使う場合は、使ってよい構文を絞るのが安全である [3][9]。
- 秘密情報の実運用では、OS環境変数だけでなく、クラウドの Secret Manager、Vault、CI/CD の protected variables などを検討する必要がある。

## 次に学ぶべき概念

- 環境変数
- `.gitignore` と秘密情報管理
- `dataclasses`
- `argparse`
- `pathlib.Path`
- 例外処理とエラーメッセージ設計
- Pydantic Settings
- JSON Schema
- Secret Manager / Vault
- CI/CD の環境変数

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- config fileの扱いの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/config fileの扱い.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] Adam Wiggins. "The Twelve-Factor App: III. Config." 2017. https://www.12factor.net/config

[2] Tom Preston-Werner, Pradyun Gedam, et al. "TOML v1.0.0." 2021. https://toml.io/en/v1.0.0

[3] YAML Language Development Team. "YAML Ain't Markup Language (YAML) version 1.2.2." 2021. https://spec.yaml.io/main/spec/1.2.2/

[4] T. Bray, Ed. "RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format." IETF, 2017. DOI: https://doi.org/10.17487/RFC8259

[5] Python Software Foundation. "`os` --- Miscellaneous operating system interfaces: `os.environ`." Python 3.14 documentation. https://docs.python.org/3.14/library/os.html#os.environ

[6] Python Software Foundation. "`tomllib` --- Parse TOML files." Python 3.14 documentation. https://docs.python.org/3/library/tomllib.html

[7] Python Software Foundation. "`json` --- JSON encoder and decoder." Python 3.14 documentation. https://docs.python.org/3/library/json.html

[8] Saurabh Kumar et al. "python-dotenv." PyPI project documentation. https://pypi.org/project/python-dotenv/

[9] PyYAML Project. "PyYAML Documentation." https://pyyaml.org/wiki/PyYAMLDocumentation

[10] 日本語確認資料: Adam Wiggins. "The Twelve-Factor App: III. 設定." 日本語訳. https://12factor.net/ja/config ; Python Software Foundation. "Python 3.12 日本語ドキュメント." https://docs.python.org/ja/3.12/

## 更新ログ

- 2026-04-30: 初版作成。env、TOML、YAML、JSONの使い分け、Pythonからの読み込み例、既存ノートへのリンク、MOC更新候補を整理。
