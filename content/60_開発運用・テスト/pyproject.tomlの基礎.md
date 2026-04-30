---
title: "pyproject.tomlの基礎"
description: "現代Pythonプロジェクトでメタデータ、依存関係、ビルド設定、ツール設定をどこに置くかを整理する。"
aliases:
  - "pyproject.toml"
  - "Python pyproject.toml"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - packaging
research_question: "現代Pythonプロジェクトでのメタデータ、依存関係、ツール設定の置き場をどう整理すればよいか。"
source_policy: "PyPA公式仕様・ガイド、PEP、pip公式ドキュメント、TOML公式仕様を一次情報として優先し、日本語ではPyPA日本語版で用語と説明を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pyproject.tomlの基礎

## このノートの問い

現代のPythonプロジェクトでは、以前のように `setup.py`、`setup.cfg`、`requirements.txt`、各ツールの設定ファイルがばらばらに置かれるだけではなく、`pyproject.toml` に多くの情報を集約できる。では、`pyproject.toml` には何を置き、何を置かないのか。特に、プロジェクトメタデータ、実行時依存関係、ビルド時依存関係、lintやformatterなどのツール設定をどう区別すればよいのかを整理する。

## 先に要点

- `pyproject.toml` は、Pythonパッケージング関係の設定に加えて、lintersやtype checkersなどのツール設定にも使われるTOML形式の設定ファイルである[1][2]。
- 仕様上の中心は、ビルドに必要なものを書く `[build-system]`、配布物の名前・バージョン・依存関係などを書く `[project]`、各ツール固有の設定を書く `[tool]` の3領域である[1]。
- `[build-system]` の `requires` は「プロジェクトをビルドするために必要な依存関係」であり、アプリやライブラリを使うための通常の依存関係とは別物である[1][3]。
- `[project]` はPEP 621で標準化されたプロジェクトメタデータの置き場で、`name`、`version`、`dependencies`、`optional-dependencies`、`requires-python`、`scripts` などを扱う[5]。
- `[project.dependencies]` というテーブルではなく、`dependencies = [...]` という配列にPEP 508形式の依存指定を書く。バージョン指定や環境マーカーもこの形式に従う[5][6]。
- `[tool.black]`、`[tool.ruff]`、`[tool.pytest.ini_options]` などは、標準化されたプロジェクトメタデータではなく、各ツールが自分で定義する設定領域である[1][2]。
- `pip` は `pyproject.toml` を読んで、分離されたビルド環境を作り、ビルド依存関係を入れ、メタデータやwheelを生成する流れを取る[8]。
- すべてを `pyproject.toml` に入れるべきとは限らない。ロックファイル、アプリ運用設定、秘密情報、長大なツール設定は、目的に応じて別ファイルに分ける方が安全な場合がある。

## 背景

Pythonのパッケージングは、長く `setup.py` と `setuptools` に強く依存していた。PEP 517は、ビルドを実行する「フロントエンド」と、実際にビルド方法を知る「ビルドバックエンド」を分離し、`pyproject.toml` の `[build-system]` でバックエンドを指定する道筋を作った[4]。PEP 518は、そのビルドシステムを動かすための最小依存関係を宣言する場所として `[build-system]` を定義した[3]。

その後、PEP 621により、配布パッケージの名前、バージョン、依存関係、作者、README、エントリポイントなどの「プロジェクトメタデータ」を `[project]` に標準的に書けるようになった[5]。このため、現代のPythonプロジェクトでは、`pyproject.toml` は単なるビルド設定ではなく、「このプロジェクトをどうビルドし、どう配布し、どのツールでどう扱うか」を読む入口になっている。

## 基本概念

### TOML

`pyproject.toml` はTOMLで書く。TOMLは、人間が読みやすく、曖昧さなくハッシュテーブルに対応づけられる設定ファイル形式を目指して設計された形式である[9]。TOMLでは、`key = "value"` のようなキー・値と、`[project]` のようなテーブルで設定を表す。

```toml
[project]
name = "example-package"
version = "0.1.0"
dependencies = [
  "requests>=2.32",
]
```

TOMLはJSON風の構造化データではあるが、コメント、複数行文字列、配列、テーブルなどを自然に書ける。Python標準ライブラリではPython 3.11以降、`tomllib` でTOMLを読むことができるが、ここでは利用者としての書き方に集中する。

### `[build-system]`

`[build-system]` は、プロジェクトそのものをビルドするために必要な依存関係とビルドバックエンドを指定する場所である[1][3]。

```toml
[build-system]
requires = ["setuptools>=77", "wheel"]
build-backend = "setuptools.build_meta"
```

ここに書く `requires` は、たとえば `setuptools`、`hatchling`、`flit_core` など、パッケージを作る側の道具である。利用者がそのライブラリを実行するために必要な `requests` や `numpy` などは通常ここではなく `[project]` の `dependencies` に書く。

### `[project]`

`[project]` は、パッケージとして外部に見えるメタデータを書く場所である。PEP 621では、`[project]` に書かれた静的メタデータは正準な情報とされ、ツールが勝手に削除・追加・変更できないものとして扱われる[5]。

```toml
[project]
name = "example-package"
version = "0.1.0"
description = "Small example package"
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
  "requests>=2.32",
]

[project.optional-dependencies]
test = [
  "pytest>=8",
]

[project.scripts]
example-cli = "example_package.cli:main"
```

`name` は静的に定義する必要があり、`version` は静的に書くか、`dynamic = ["version"]` のように動的生成を明示する[1][5]。依存関係はPEP 508形式の文字列で書き、バージョン番号の意味はPEP 440のバージョン仕様と関係する[6][7]。

### `[tool]`

`[tool]` は、標準化されたプロジェクトメタデータではなく、各ツール固有の設定を置く名前空間である[1][2]。

```toml
[tool.black]
line-length = 88

[tool.ruff]
line-length = 88

[tool.pytest.ini_options]
testpaths = ["tests"]
```

重要なのは、`[tool]` の中身はPyPAが一括して意味を決めているわけではないことだ。`[tool.black]` の意味はBlackのドキュメント、`[tool.ruff]` の意味はRuffのドキュメント、`[tool.pytest.ini_options]` の意味はpytestのドキュメントで確認する必要がある。

## 主要論点

### 1. ビルド時依存関係と実行時依存関係を混ぜない

`[build-system].requires` は、ビルドバックエンドを実行するための依存関係である[1][3]。一方、`[project].dependencies` は、インストールされたパッケージを利用するために必要な依存関係である[5]。

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-report-tool"
version = "0.1.0"
dependencies = [
  "pandas>=2.2",
  "requests>=2.32",
]
```

この例では、`hatchling` はビルド用の道具であり、`pandas` と `requests` はパッケージ利用時の依存である。ここを混同すると、ビルド環境だけに必要な道具を利用者環境に入れてしまったり、逆に実行時に必要なライブラリがインストールされなかったりする。

### 2. `[project]` は「配布物としての自己紹介」

`[project]` は、ソースコードの配置そのものではなく、配布パッケージとして公開・インストールされるときの自己紹介である。`name`、`version`、`description`、`readme`、`requires-python`、`license`、`authors`、`dependencies`、`optional-dependencies`、`scripts` などがここに入る[1][5]。

たとえば、`pip install my-report-tool` で入る配布パッケージ名と、コード上で `import my_report_tool` するimport package名は一致することが多いが、必ず一致するとは限らない。この区別は既存ノートの [[packageの基礎]] と合わせて読むとよい。

### 3. 依存関係の文字列はPEP 508形式として読む

`dependencies` や `optional-dependencies` の各要素は、単なる自由記述ではなくPEP 508の依存指定である[5][6]。

```toml
[project]
dependencies = [
  "requests>=2.32",
  "importlib-metadata; python_version < '3.10'",
  "rich[markdown]>=13",
]
```

ここでは、バージョン範囲、Pythonバージョンなどの環境マーカー、extra指定を同じ文字列形式で表す。バージョン番号の比較や正規化はPEP 440の考え方に従う[7]。

### 4. 開発用依存関係の置き場はツールごとに揺れる

PEP 621の `[project.optional-dependencies]` は、`pip install "pkg[test]"` のようなextraとして公開される依存関係を表す[5]。テスト用やドキュメント用の依存をここに置くことはできる。

```toml
[project.optional-dependencies]
test = ["pytest>=8", "pytest-cov>=5"]
docs = ["mkdocs>=1.6"]
```

ただし、アプリ開発の「ロックされた開発環境」を表したい場合は、`requirements-dev.txt`、`uv.lock`、`poetry.lock`、`pdm.lock` など、使っているツールの設計に従う必要がある。`pyproject.toml` は標準化されたメタデータの置き場だが、すべての環境再現情報を標準化して保持する万能ファイルではない。

### 5. ツール設定は `[tool]` に集約できるが、意味は各ツールのもの

formatter、linter、type checker、test runnerの設定を `pyproject.toml` に集約すると、プロジェクトの入口が分かりやすくなる。PyPAのガイドも、`[tool.hatch]`、`[tool.black]`、`[tool.mypy]` のようなサブテーブルを例示している[2]。

一方で、`[tool]` は標準メタデータではない。あるツールが `pyproject.toml` を読むかどうか、どのテーブル名を読むか、既存の専用設定ファイルとどちらを優先するかはツールごとに異なる。したがって、`[tool]` を編集するときは必ずそのツールの公式ドキュメントを確認する。

### 6. `pip` から見ると、pyproject.tomlはビルド手順の入口

`pip` はPEP 517/518系の仕組みに基づき、分離されたビルド環境を作り、ビルド依存関係を入れ、必要ならメタデータを生成し、wheelを作る[8]。つまり、`pyproject.toml` は単に「人間が読む設定ファイル」ではなく、`pip install .` や `pip wheel .` の挙動に影響する実行上の契約でもある。

このため、`[build-system]` を省略したり、古い `setup.py` 時代の知識だけで設定したりすると、ツールによって挙動を読み違えやすい。新規プロジェクトでは、使うビルドバックエンドを明示しておく方が読み手にもツールにも親切である。

## 信頼できるソースの読み方

この分野では、ブログ記事よりもPyPA公式仕様、PEP、pip公式ドキュメント、各ツールの公式ドキュメントを優先する。理由は、`pyproject.toml` が単なる慣習ではなく、ビルドフロントエンド・ビルドバックエンド・配布メタデータの相互運用性に関わる仕様だからである。

- `pyproject.toml` 全体の仕様は、PyPAの仕様ページを読む[1]。
- 初学者向けの整理は、PyPAの "Writing your pyproject.toml" を読む[2]。
- `[build-system]` の由来と意味はPEP 518、ビルドフロントエンドとバックエンドの分離はPEP 517で確認する[3][4]。
- `[project]` の正準メタデータはPEP 621とPyPA仕様で確認する[1][5]。
- 依存関係文字列はPEP 508、バージョン指定はPEP 440で確認する[6][7]。
- `pip install .` やビルド分離の実際の流れはpip公式ドキュメントで確認する[8]。
- TOMLの構文そのものはTOML v1.0.0公式仕様で確認する[9]。

個人ブログやQiita/Zennの記事は、具体例や移行体験を知るには役立つ。ただし、`license`、`dynamic`、editable install、ロックファイル、各ビルドバックエンドの対応状況は時期によって変わるため、最終判断は公式仕様と公式ドキュメントで確認する方がよい。

## 日本語ソースで確認した点

日本語では、PyPA日本語版の「pyproject.toml の仕様」と「pyproject.toml を書く」を確認した[10]。日本語版でも、`pyproject.toml` には `[build-system]`、`[project]`、`[tool]` の3種類のTOMLテーブルを置けること、`[build-system]` はビルドバックエンドとビルド依存関係、`[project]` は基本メタデータ、`[tool]` はツール固有設定を扱うことが説明されている[10]。

ただし、仕様の細部や更新履歴は英語版のPyPA仕様・PEPを優先して確認した。特に、ライセンス表現や追加メタデータ項目のような最近の変更は、翻訳の反映時期と原文の更新時期を見比べる必要がある。

## 限界と未解決問題

- このノートは基礎整理であり、Poetry、PDM、Hatch、uv、setuptools、Flitの詳細な差分までは扱っていない。
- `pyproject.toml` とロックファイルの関係はツールごとに異なる。再現可能なアプリ環境を作る話は、パッケージ配布のメタデータとは分けて学ぶ必要がある。
- `license` と `license-files` はPEP 639以降の変更が関わるため、古いサンプルでは `{file = "LICENSE"}` 形式が出てくることがある。新しく書く場合は、現在のPyPA仕様を確認する必要がある[1]。
- editable install、src layout、namespace package、package discoveryは、`pyproject.toml` だけで完結せず、ビルドバックエンドとプロジェクト構造の理解が必要になる。
- 各ツールの `[tool.*]` 設定は標準化されていないため、別ツールへ移行するときは読み替えが必要になる。

## 次に学ぶべき概念

- PEP 517のビルドフロントエンドとビルドバックエンド
- PEP 518のビルド時依存関係
- PEP 621のプロジェクトメタデータ
- PEP 508の依存関係指定
- PEP 440のバージョン指定
- wheelとsdist
- editable install
- src layoutとflat layout
- distribution packageとimport package
- requirements.txtとlock fileの違い
- setuptools、Hatch、Flit、Poetry、PDM、uvの役割差
- Ruff、Black、mypy、pytestの `pyproject.toml` 設定

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonプロジェクト構成]]
- [[pipと依存関係管理]]
- [[pytestの基礎]]
- [[type hintの基礎]]
- [[virtual environment]]

今後の作成候補:

- 開発運用・テストサブMOC
- pyproject.tomlの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/pyproject.tomlの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] Python Packaging Authority. "`pyproject.toml` specification." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/declaring-build-dependencies.html

[2] Python Packaging Authority. "Writing your `pyproject.toml`." Python Packaging User Guide. https://packaging.python.org/en/latest/guides/writing-pyproject-toml/

[3] Brett Cannon, Nathaniel J. Smith, Donald Stufft. "PEP 518 - Specifying Minimum Build System Requirements for Python Projects." Python Enhancement Proposals. https://peps.python.org/pep-0518/

[4] Nathaniel J. Smith, Thomas Kluyver. "PEP 517 - A build-system independent format for source trees." Python Enhancement Proposals. https://peps.python.org/pep-0517/

[5] Brett Cannon, Dustin Ingram, Paul Ganssle, Pradyun Gedam, Sebastien Eustace, Thomas Kluyver, Tzu-ping Chung. "PEP 621 - Storing project metadata in pyproject.toml." Python Enhancement Proposals. https://peps.python.org/pep-0621/

[6] Robert Collins. "PEP 508 - Dependency specification for Python Software Packages." Python Enhancement Proposals. https://peps.python.org/pep-0508/

[7] Alyssa Coghlan, Donald Stufft. "PEP 440 - Version Identification and Dependency Specification." Python Enhancement Proposals. https://peps.python.org/pep-0440/

[8] Python Packaging Authority. "`pyproject.toml`." pip documentation. https://pip.pypa.io/en/stable/reference/build-system/pyproject-toml.html

[9] Tom Preston-Werner, Pradyun Gedam, et al. "TOML v1.0.0." https://toml.io/en/v1.0.0

[10] Python Packaging Authority. "`pyproject.toml` の仕様"; "`pyproject.toml` を書く." Python Packaging User Guide 日本語版. https://packaging.python.org/ja/latest/specifications/pyproject-toml/ ; https://packaging.python.org/ja/latest/guides/writing-pyproject-toml/

## 更新ログ

- 2026-04-30: 初稿作成。PyPA公式仕様・ガイド、PEP 517/518/621/508/440、pip公式ドキュメント、TOML公式仕様、PyPA日本語版を確認し、現代Pythonプロジェクトでのメタデータ、依存関係、ツール設定の置き場を整理した。
