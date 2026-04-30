---
title: "Pythonプロジェクト構成"
description: "src、tests、README、pyproject.toml、data、scriptsを使って、小さなPythonプロジェクトを整理するための基本方針。"
aliases:
  - "Pythonプロジェクト構成"
  - "Python project layout"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - project-layout
research_question: "src、tests、README、pyproject.toml、data、scriptsを使い、小さなPythonプロジェクトをどのように整理すればよいか。"
source_policy: "PyPA公式ガイド、pytest公式ドキュメント、Python公式ドキュメント、PEP、研究計算の再現性に関する査読論文・公式ハンドブックを優先し、日本語ではPython公式ドキュメント日本語版とPyPA日本語版を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Pythonプロジェクト構成

## このノートの問い

小さなPythonプロジェクトを始めるとき、最初は `main.py` だけでも動く。しかし、処理が増えて `src`、`tests`、`README`、`pyproject.toml`、`data`、`scripts` が出てくると、どこに何を置くべきか迷いやすい。このノートでは、配布用の大規模パッケージではなく、学習用・業務用・分析用の小さなプロジェクトを、後から読み返し、テストし、再利用しやすい形に整理する方法を扱う。

## 先に要点

- 小さなプロジェクトでも、プロジェクト直下に `README.md`、`pyproject.toml`、`src/`、`tests/` を置くと、説明、設定、実装、テストの役割が分かれる。
- PyPAは、importされるパッケージをプロジェクト直下ではなく `src/` の下に置く `src layout` を説明している。これは、作業ディレクトリにある未インストールのコードを偶然importしてしまう問題を減らすためである[1]。
- pytest公式ドキュメントも、アプリケーションコードの外に `tests/` を置く構成を示し、特に通常のimportモードでは `src` layoutを強く推奨している[2]。
- `pyproject.toml` は、ビルド設定、プロジェクトメタデータ、ツール設定を置く現代的な入口である。PyPAは `[build-system]`、`[project]`、`[tool]` の役割を分けて説明している[3][4]。
- `README.md` は、プロジェクトの目的、セットアップ、実行方法、テスト方法、入力データの前提を書く場所である。PyPAはREADMEをプロジェクト説明として使う方法を案内しており、研究計算の実践論文もプロジェクト直下の概要ファイルを推奨している[7][10]。
- `data/` は、コードではなく入力・中間・出力データを置く場所として扱う。ただし、個人情報・大容量ファイル・再生成可能な成果物をGit管理するかは慎重に分ける。
- `scripts/` は、1回限りまたは補助的な実行スクリプトを置く場所にし、何度も使う中核処理は `src/` 内のモジュールへ移す。

## 背景

Python学習の初期段階では、次のような構成で十分なことが多い。

```text
my_project/
  main.py
```

しかし、少し進むと、設定ファイル、読み込むCSV、結果ファイル、テスト、補助スクリプトが増える。すべてを直下に置くと、どれが実装で、どれが入力で、どれが実験用の一時ファイルなのかが分かりにくくなる。

そこで、最小限の整理として次の構成を考える。

```text
my_project/
  README.md
  pyproject.toml
  src/
    my_project/
      __init__.py
      core.py
  tests/
    test_core.py
  data/
    raw/
    processed/
  scripts/
    run_sample.py
```

この形は、Pythonパッケージング、pytest、研究計算のプロジェクト整理でよく出てくる考え方を、小さなプロジェクト向けに絞ったものである[1][2][7]。

## 基本概念

### プロジェクトルート

プロジェクトルートは、`README.md` や `pyproject.toml` が置かれる一番上のディレクトリである。コマンドを実行するときも、基本的にはここを作業ディレクトリにする。

```text
my_project/          <- プロジェクトルート
  README.md
  pyproject.toml
```

研究計算の実践論文では、プロジェクトごとに専用ディレクトリを作り、データ、コード、文書を一貫した構造で置くことが、後から理解しやすくするうえで重要だと整理されている[7]。

### `src/`

`src/` は、importされる本体コードを置く場所である。

```text
src/
  my_project/
    __init__.py
    core.py
    io.py
```

Python公式ドキュメントでは、パッケージはドット付きモジュール名でモジュール名前空間を構造化する手段だと説明されている[6]。したがって、`src/my_project/core.py` は、適切にインストールした後に次のように使う対象になる。

```python
from my_project.core import normalize_name
```

`src` layoutでは、プロジェクト直下に `my_project/` を置かず、`src/my_project/` に置く。PyPAは、この構成が、カレントディレクトリにある開発中コードを偶然importしてしまう問題を減らすと説明している[1]。

### `tests/`

`tests/` は、pytestなどのテストコードを置く場所である。

```text
tests/
  test_core.py
  test_io.py
```

pytest公式ドキュメントは、`test_*.py` や `*_test.py` からテストを発見する規則を説明している[2]。また、アプリケーションコードの外側に `tests/` を置く構成では、インストール済みパッケージまたはeditable installされたローカルコピーに対してテストを実行しやすい[2]。

### `pyproject.toml`

`pyproject.toml` は、プロジェクトの設定入口である。PyPAのガイドでは、主に次の3種類のテーブルが説明されている[3][4]。

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-project"
version = "0.1.0"
description = "Small example project"
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--import-mode=importlib"]
```

`[build-system]` はビルドに必要な依存関係とバックエンド、`[project]` は名前・バージョン・依存関係などのメタデータ、`[tool.*]` はpytestやformatterなど各ツール固有の設定を置く場所である[3][4]。PEP 621は、プロジェクトメタデータを `pyproject.toml` の `[project]` に保存する標準を定めた[5]。

### `README.md`

`README.md` は、未来の自分や共同作業者が最初に読む説明書である。最低限、次を書くとよい。

```markdown
# my_project

## 目的
このプロジェクトが何をするか。

## セットアップ
python -m venv .venv
pip install -e ".[test]"

## 実行
python scripts/run_sample.py

## テスト
pytest

## データ
data/raw/ に入力CSVを置く。個人情報を含むファイルはGitに含めない。
```

PyPAは、READMEをプロジェクト説明としてPyPIなどに表示するためのファイルとして扱い、通常はプロジェクトルートに置くものとして説明している[10]。研究計算の実践論文でも、プロジェクト直下のREADMEに目的、連絡先、実行例を含めることが推奨されている[7]。

### `data/`

`data/` は、入力データや処理済みデータを置く場所である。

```text
data/
  raw/
    input.csv
  processed/
    cleaned.csv
```

The Turing Wayは、データを探しやすくするために明確なフォルダ構造を使い、ファイルが不適切な場所や巨大な単一フォルダに散らばらないようにすることを勧めている[8]。研究計算の実践論文も、生データとメタデータを `data` ディレクトリに、分析で生成したファイルを結果用ディレクトリに分ける方針を示している[7]。

小さなPythonプロジェクトでは、最初は `data/raw/` と `data/processed/` だけでもよい。大切なのは、元データを上書きしないこと、処理済みデータがどのコードから作られたかをREADMEやスクリプト名から追えるようにすることである。

### `scripts/`

`scripts/` は、補助的な実行ファイルを置く場所である。

```text
scripts/
  run_sample.py
  convert_csv.py
```

ここに置くのは、たとえば「サンプルデータで処理を1回動かす」「手元のCSVを変換する」「モデルを学習する」など、プロジェクト本体の関数を呼び出す薄い入口にする。中核ロジックを `scripts/` に直接書き続けると、テストしにくく、importして再利用しにくい。繰り返し使う処理は `src/my_project/` に移し、`scripts/` から呼び出す。

パスを扱うときは、Python公式ドキュメントが説明する `pathlib.Path` を使うと、`Path("data") / "raw" / "input.csv"` のように読みやすく書ける[9]。

## 主要論点

### 最小構成は何か

学習用または小規模な業務用なら、最初の目標は「立派なテンプレートを全部入れること」ではなく、「説明、設定、実装、テスト、データ、補助実行を混ぜないこと」である。

```text
my_project/
  README.md
  pyproject.toml
  src/
    my_project/
      __init__.py
      core.py
  tests/
    test_core.py
  data/
    raw/
    processed/
  scripts/
    run_sample.py
```

この構成なら、次の対応関係が明確になる。

| 場所 | 役割 | 例 |
|---|---|---|
| `README.md` | 人間向けの説明 | 目的、セットアップ、実行方法 |
| `pyproject.toml` | ツールとプロジェクト設定 | 依存関係、pytest設定 |
| `src/my_project/` | importされる本体コード | 関数、クラス、CLI本体 |
| `tests/` | テストコード | `test_core.py` |
| `data/` | 入力・中間データ | CSV、JSON、処理済みデータ |
| `scripts/` | 実行用・補助用スクリプト | サンプル実行、変換処理 |

### `src/` は必須か

必須ではない。Pythonはプロジェクト直下にパッケージを置くflat layoutでも動く。しかし、PyPAはflat layoutとsrc layoutの違いを説明し、src layoutではコードを実行するためにインストールが必要になる一方、開発中の作業ディレクトリを偶然importする問題を避けやすいと説明している[1]。

小さな学習プロジェクトでも、次の条件に当てはまるなら `src/` を使う価値がある。

- `tests/` を置いてpytestで確認したい。
- 将来 `pip install -e .` で開発したい。
- `import my_project` として再利用したい。
- 同名ファイルや作業ディレクトリ由来のimport事故を減らしたい。

反対に、1回限りのスクリプトで、配布もテストも不要なら `src/` なしで始めてもよい。ただし、処理が育ってきたら `src/` と `tests/` へ移す。

### `scripts/` と `src/` の境界

判断基準は「テストしたい処理か」「他からimportしたい処理か」である。

悪い例:

```text
scripts/
  convert_csv.py  <- ここに読み込み、変換、保存、例外処理が全部入っている
```

改善例:

```text
src/
  my_project/
    convert.py
scripts/
  convert_csv.py  <- 引数を読み、src内の関数を呼ぶだけ
tests/
  test_convert.py
```

`scripts/convert_csv.py` は薄く保つ。

```python
from pathlib import Path
from my_project.convert import convert_csv


def main() -> None:
    convert_csv(
        input_path=Path("data/raw/input.csv"),
        output_path=Path("data/processed/output.csv"),
    )


if __name__ == "__main__":
    main()
```

この形なら、実処理は `tests/test_convert.py` から直接テストできる。pytest公式ドキュメントが示すように、テストは `tests/` に分け、インストール済みまたはeditable installされたパッケージに対して実行すると、実際の利用に近い確認ができる[2]。

### `data/` はGitに入れるべきか

小さなサンプルデータはGitに含めると、テストや使用例が再現しやすい。一方で、個人情報、大容量データ、契約上共有できないデータ、毎回再生成できる中間成果物はGitに含めないほうがよい。

実用上は、次のように分ける。

```text
data/
  raw/          <- 元データ。上書きしない。Git管理は慎重に判断。
  processed/    <- 生成物。再生成できるならGit管理しないことが多い。
  sample/       <- 小さな公開可能サンプル。テストやREADME用。
```

The Turing Wayは、データ損失を防ぐ保存先やバックアップに加え、明確なフォルダ構造を使うことを勧めている[8]。データを置くこと自体よりも、「何が元データで、何が生成物で、何を共有してよいか」をREADMEや `.gitignore` で明確にすることが重要である。

### `pyproject.toml` に何を書くか

最初は、次の程度でよい。

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-project"
version = "0.1.0"
description = "Small Python project"
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
test = ["pytest"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--import-mode=importlib"]
```

PyPAの日本語版仕様でも、`pyproject.toml` はTOMLで書かれ、`[build-system]`、`[project]`、`[tool]` が中心であると説明されている[4]。PEP 621では、`[project]` にプロジェクト名、バージョン、説明、README、依存関係などを置く形式が標準化された[5]。

## 信頼できるソースの読み方

このテーマでは、以下の順で信頼度を置いた。

1. PyPA公式ドキュメント: Pythonパッケージングと `pyproject.toml` の実務上の標準に近い一次資料として扱った[1][3][4][10]。
2. PEP: `pyproject.toml` や `[project]` の仕様背景を確認する標準化文書として使った[5]。
3. pytest公式ドキュメント: `tests/` の配置、test discovery、src layoutとの関係を確認する一次資料として使った[2]。
4. Python公式ドキュメント: パッケージ、import、`pathlib` の基本概念を確認する一次資料として使った[6][9]。
5. 査読論文・公式ハンドブック: `data/` やREADME、プロジェクト整理の考え方は、Python固有仕様ではなく再現性・共同作業の問題でもあるため、PLOS Computational Biologyの論文とThe Turing Wayを補助資料として使った[7][8]。

個人ブログやテンプレート集にも有用なものは多いが、このノートでは初心者向けの基本方針を安定させるため、公式資料と査読・コミュニティ運営の明確な資料を優先した。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメント日本語版で、パッケージがドット付きモジュール名で名前空間を構造化する仕組みであること、`pathlib` がファイルシステムパスを表すクラスを提供することを確認した[6][9]。

また、PyPA公式ドキュメントの日本語版で、`pyproject.toml` がTOMLで書かれ、`[build-system]`、`[project]`、`[tool]` を中心に扱うこと、`readme`、`dependencies`、`requires-python` などの項目の説明を確認した[4]。

一方で、`src/`、`tests/`、`data/`、`scripts/` をまとめた日本語の公式標準は見つけにくい。そのため、プロジェクト全体の配置判断は、PyPA英語版、pytest英語版、研究計算の英語資料で補った。

## 限界と未解決問題

- このノートは小さなプロジェクト向けであり、大規模パッケージ、C拡張、monorepo、複数サービス構成、社内標準テンプレートまでは扱わない。
- `hatchling`、`setuptools`、`flit`、`uv-build` など、どのビルドバックエンドを選ぶべきかは別問題である。ここでは `pyproject.toml` の置き場所と役割を中心にした。
- `data/` の扱いは、研究分野、個人情報、契約、ファイルサイズ、再現性要件によって変わる。常にGit管理すればよいわけではない。
- `scripts/` は便利だが、放置すると中核ロジックの置き場になりやすい。テストしたい処理は早めに `src/` へ移す必要がある。
- `src` layoutは有用だが、editable installやテスト設定を理解せずに導入すると、初心者にはimportエラーが増えたように見えることがある。

## 次に学ぶべき概念

- Pythonのimport検索パス
- packageとmoduleの違い
- editable install
- pytestのtest discovery
- `pyproject.toml` の `[project]` と `[tool]`
- `.gitignore`
- `pathlib.Path`
- CLIエントリポイント
- データ管理と再現性
- READMEの書き方

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[pipと依存関係管理]]
- [[pyproject.tomlの基礎]]
- [[pytestの基礎]]
- [[type hintの基礎]]
- [[virtual environment]]

今後の作成候補:

- 開発運用・テストサブMOC
- Pythonプロジェクト構成の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/Pythonプロジェクト構成.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] Python Packaging Authority. "src layout vs flat layout." Python Packaging User Guide. https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/

[2] pytest documentation. "Good Integration Practices." https://docs.pytest.org/en/latest/goodpractices.html

[3] Python Packaging Authority. "Writing your pyproject.toml." Python Packaging User Guide. https://packaging.python.org/en/latest/guides/writing-pyproject-toml/

[4] Python Packaging Authority. "`pyproject.toml` の仕様." Python Packaging User Guide 日本語版. https://packaging.python.org/ja/latest/specifications/pyproject-toml/

[5] Brett Cannon, Dustin Ingram, Paul Ganssle, Pradyun Gedam, Sébastien Eustace, Thomas Kluyver, Tzu-ping Chung. "PEP 621 - Storing project metadata in pyproject.toml." https://peps.python.org/pep-0621/

[6] Python Software Foundation. "6. モジュール." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/tutorial/modules.html

[7] Wilson, G., Bryan, J., Cranston, K., Kitzes, J., Nederbragt, L., & Teal, T. K. (2017). "Good enough practices in scientific computing." PLOS Computational Biology, 13(6), e1005510. https://doi.org/10.1371/journal.pcbi.1005510

[8] The Turing Way Community. "Data Storage and Organisation." The Turing Way. https://book.the-turing-way.org/reproducible-research/rdm/rdm-storage

[9] Python Software Foundation. "`pathlib` --- オブジェクト指向のファイルシステムパス." Python 3 ドキュメント日本語版. https://docs.python.org/ja/3/library/pathlib.html

[10] Python Packaging Authority. "Making a PyPI-friendly README." Python Packaging User Guide. https://packaging.python.org/en/latest/guides/making-a-pypi-friendly-readme/

## 更新ログ

- 2026-04-30: 初版作成。src、tests、README、pyproject.toml、data、scriptsを使った小規模Pythonプロジェクト構成を整理し、既存ノートへのリンクとMOC更新候補を追加。
