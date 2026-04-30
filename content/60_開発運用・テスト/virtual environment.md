---
title: "virtual environment"
description: "Pythonのvenv、仮想環境、依存関係分離、プロジェクトごとのPython環境を整理する。"
aliases:
  - "venv"
  - "仮想環境"
  - "Python virtual environment"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - packaging
research_question: "venv、仮想環境、依存関係分離、プロジェクトごとのPython環境をどう理解し、どう使い分ければよいか。"
source_policy: "Python公式ドキュメント、PEP、PyPA公式仕様、pip公式ドキュメントを一次資料として優先し、日本語ではPython公式翻訳、PyPA翻訳、python.jpの環境構築ガイドで用語と実務説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# virtual environment

## このノートの問い

Pythonでプロジェクトごとに依存パッケージを分けるとき、`venv` や「仮想環境」は何を分離していて、何を分離していないのか。`pip install`、`requirements.txt`、`pip freeze`、`.venv` ディレクトリをどう扱えば、別プロジェクトや別PCでも再現しやすいPython環境を作れるのかを整理する。

## 先に要点

- `venv` はPython標準ライブラリに含まれる仮想環境作成モジュールで、Python 3.3でPEP 405により導入された[1][2]。
- 仮想環境は、プロジェクトで使うPython実行ファイル、スクリプト、`site-packages` を1つのディレクトリツリーにまとめ、既定では他の仮想環境やベースPythonのパッケージから分離する[1][3]。
- 典型的にはプロジェクト直下に `.venv` を作り、`.venv` 自体はGitに入れず、`requirements.txt` や `pyproject.toml` などの依存関係定義を共有する[1][4]。
- `activate` はシェルの `PATH` を一時的に変えて、`python` や `pip` が仮想環境内のものを指すようにする補助操作である。仮想環境かどうかの判定は、プログラム上では `sys.prefix != sys.base_prefix` を見る方が確実である[1][3]。
- `pip freeze` は現在インストール済みのパッケージをrequirements形式で出力するが、依存解決の結果を設計するロックファイルではない[6]。
- バージョン指定は `requests==2.31.0` のような固定だけでなく、`requests>=2,<3` や `~=2.31` のような範囲指定もあり、PyPAのバージョン指定仕様とPEP 440に基づく[8][9]。
- 初学者は「仮想環境ディレクトリを共有する」のではなく、「作り直せる仮想環境」と「共有する依存関係ファイル」を分けて考えると混乱しにくい[1][4][10]。

## 背景

Pythonでは、標準ライブラリだけでなく、PyPIなどから入手する外部パッケージを使うことが多い。たとえばWebスクレイピングでは `requests` や `beautifulsoup4`、データ分析では `pandas` や `numpy` をインストールする。しかし、あるプロジェクトでは `pandas` の新しい版が必要で、別の古いプロジェクトでは古い版でないと動かない、という状況が起こる。

この衝突を避けるために、Pythonでは「プロジェクトごとの環境」を作る。`venv` は、そのための標準的な仕組みである。PEP 405は、仮想環境を「軽量な環境」として標準ライブラリ側に組み込み、ベースPythonの標準ライブラリを共有しつつ、パッケージのインストール先を仮想環境側に分ける設計を示した[2]。

重要なのは、仮想環境はOS全体を仮想化するものではない点である。Dockerや仮想マシンのようにOS、サービス、システムライブラリ全体を丸ごと分離するのではなく、主にPython実行環境とPythonパッケージの探索・インストール先を分ける仕組みである[1][3]。

## 基本概念

### venv

`venv` はPython標準ライブラリのモジュールで、次のように実行して仮想環境を作る[1]。

```powershell
py -m venv .venv
```

macOSやLinuxでは次の形もよく使われる。

```bash
python3 -m venv .venv
```

ここで `.venv` は仮想環境ディレクトリ名である。Python公式ドキュメントでも、仮想環境は慣例的に `.venv` や `venv` という名前でプロジェクトディレクトリ内に置かれると説明されている[1]。

### 仮想環境ディレクトリ

仮想環境ディレクトリの中には、おおむね次のものが入る[1][2]。

```text
.venv/
  pyvenv.cfg
  Scripts/        # Windows
  Lib/site-packages/
```

POSIX系では `Scripts` ではなく `bin`、`Lib/site-packages` ではなく `lib/pythonX.Y/site-packages` のような配置になる。`pyvenv.cfg` は、その環境がどのベースPythonから作られたかなどを示す設定ファイルである[2][3]。

### ベースPython

仮想環境は、既存のPythonインストールの上に作られる。この元になるPythonを、Python公式ドキュメントは「base Python」と呼ぶ[1]。仮想環境はベースPythonの標準ライブラリを利用しながら、インストールされる外部パッケージの置き場を仮想環境側に分ける[2][3]。

### site-packages

`site-packages` は、`pip install` した配布パッケージのPythonモジュールが置かれる代表的な場所である。仮想環境を使うと、この `site-packages` が仮想環境ごとに分かれるため、プロジェクトAで入れたパッケージがプロジェクトBに混ざりにくくなる[1][3]。

### activate

仮想環境の有効化は、Windows PowerShellなら次のように行う[1]。

```powershell
.\.venv\Scripts\Activate.ps1
```

macOSやLinuxのbash/zshでは次の形になる。

```bash
source .venv/bin/activate
```

有効化すると、シェルの `PATH` の先頭に仮想環境内の実行ファイルディレクトリが追加され、`python` や `pip` が仮想環境内のものを指しやすくなる[1]。ただし、有効化は必須ではない。明示的に `.venv\Scripts\python` や `.venv/bin/python` を実行しても仮想環境のPythonを使える[1][2]。

## 主要論点

### 1. 仮想環境は何を分離するのか

仮想環境が主に分離するのは、Pythonインタプリタ周辺の実行ファイル、インストールされたスクリプト、そして `site-packages` に置かれる外部パッケージである[1][3]。これにより、プロジェクトごとに異なるパッケージやバージョンを入れやすくなる。

一方で、OS、Cコンパイラ、システムライブラリ、データベース、環境変数、外部コマンドまですべてを分離するわけではない。たとえば、PythonパッケージがOS側のライブラリに依存する場合、`venv` だけでは再現性が足りないことがある。この場合は、Docker、OSパッケージ管理、CI設定、`pyproject.toml`、ロックファイルなども合わせて管理する必要がある。

### 2. なぜプロジェクトごとに仮想環境を作るのか

PyPAのガイドは、サードパーティパッケージを使うときは仮想環境の利用を推奨している[4]。理由は単純で、あるプロジェクトのためにインストールしたパッケージが、別プロジェクトの動作を壊すことを避けやすいからである。

たとえば次の2つのプロジェクトがあるとする。

```text
project-a: requests 2.x が必要
project-b: requests 3.x 対応を試したい
```

同じグローバル環境に両方を直接インストールすると、後から入れた版が前の版を上書きし、片方が壊れる可能性がある。仮想環境を分ければ、`project-a/.venv` と `project-b/.venv` に別々の `requests` を置ける[1][4]。

### 3. `.venv` はGitに入れるのか

通常、`.venv` ディレクトリはGitに入れない。Python公式ドキュメントは、仮想環境ディレクトリをソース管理に入れないもの、削除して作り直せるもの、移動・コピーするものではなく再作成するものとして扱うと説明している[1]。

共有すべきなのは、環境そのものではなく、環境を再作成するための情報である。代表例は次の通り。

```text
requirements.txt
pyproject.toml
READMEのセットアップ手順
```

python.jpの日本語ガイドも、別PCやチームで同じ環境を使う場合は `.venv` ディレクトリをコピーするのではなく、パッケージ一覧を作って共有する考え方を説明している[10]。

### 4. `pip install` はどこに入るのか

仮想環境が有効な状態で `python -m pip install requests` を実行すると、pipは仮想環境内にパッケージをインストールする[1][4]。このとき重要なのは、`pip` だけを単独で呼ぶより、次のように「どのPythonに紐づくpipか」を明示する書き方である。

```powershell
python -m pip install requests
```

または、仮想環境を有効化していない場合は次のように直接指定できる。

```powershell
.\.venv\Scripts\python -m pip install requests
```

この書き方は、複数のPythonや複数の仮想環境があるときに、意図しない場所へインストールする事故を減らす。

### 5. `requirements.txt` と `pip freeze`

`requirements.txt` は、pipに渡す依存関係一覧としてよく使われる。PyPAのガイドでは、次のようにインストール済みパッケージを出力し、別環境で再インストールする流れが説明されている[4][5]。

```bash
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

ただし、`pip freeze` は「現在入っているもの」をrequirements形式で出力するコマンドであり、依存関係を設計してくれる道具ではない。pip公式ドキュメントも、`pip freeze` はインストール済みパッケージを出力するもので、ロックファイルやソルバー結果を計算するものではないと説明している[6]。

初学者向けには、まずは次の区別が実用的である。

```text
.venv              作り直せる実体。Gitに入れない。
requirements.txt   再インストール用の一覧。Gitに入れることが多い。
README             セットアップ手順を書く。
```

### 6. 依存関係のバージョン指定

依存関係には、バージョンを完全に固定する書き方と、範囲で指定する書き方がある。PyPAのバージョン指定仕様とPEP 440では、`==`、`!=`、`>=`、`<=`、`<`、`>`、`~=` などの指定方法が定義されている[8][9]。

```text
requests==2.31.0
requests>=2.0,<3.0
requests~=2.31
```

学習用スクリプトや再現性重視の小規模プロジェクトでは、`pip freeze` による固定一覧がわかりやすい。一方、ライブラリ開発では、利用者の環境に合わせられるように、過度に狭い固定を避けて範囲指定にすることも多い。どちらが正しいかは、アプリケーション、ライブラリ、教材、研究再現用コードなどの目的によって変わる。

### 7. pipの依存解決

`pip install` は、指定されたパッケージ本体だけでなく、そのパッケージが必要とする依存パッケージも調べてインストールする。pip公式ドキュメントでは、この処理をdependency resolutionと呼び、必要に応じて候補バージョンを試し直すbacktrackingが行われると説明している[7]。

つまり、`pip install pandas` と書いたときに入るのは `pandas` だけではない。`numpy`、`python-dateutil`、`pytz` など、指定パッケージが必要とする依存も入ることがある。仮想環境を使うと、こうした依存一式がプロジェクト単位で閉じ込められるため、あとから確認・削除・再作成しやすい。

### 8. 仮想環境の判定

Pythonプログラムから現在の実行環境が仮想環境かどうかを調べるには、`sys.prefix` と `sys.base_prefix` を比較する。Python公式ドキュメントとPyPAの仮想環境仕様は、仮想環境で実行中なら `sys.prefix` が仮想環境を指し、`sys.base_prefix` がベースPythonを指すため、両者が異なると説明している[1][3]。

```python
import sys

in_venv = sys.prefix != sys.base_prefix
print(in_venv)
```

`VIRTUAL_ENV` 環境変数やプロンプト表示は便利な目印だが、シェルの有効化状態に依存する。プログラム上の判定では `sys.prefix` 系を見る方が意図が明確である[1][3]。

## 信頼できるソースの読み方

このテーマでは、信頼度の高い一次資料は次の順で読むとよい。

1. Python公式ドキュメントの `venv` ページ: 実際のコマンド、ディレクトリ構造、activateの意味、仮想環境の性質を確認する[1]。
2. PEP 405: なぜ標準ライブラリに仮想環境が入ったのか、`pyvenv.cfg`、`sys.prefix`、`sys.base_prefix` の設計意図を確認する[2]。
3. PyPAのPython Virtual Environments仕様: ツールが仮想環境をどう検出・宣言するかを確認する[3]。
4. PyPAのpipとvenvガイド: 初学者向けの作成、activate、pip install、requirements利用の実務手順を確認する[4]。
5. pip公式ドキュメント: `pip freeze`、requirements、依存解決の限界や動作を確認する[5][6][7]。

ブログ記事や個人メモは実務の補助にはなるが、コマンドや仕様が古くなりやすい。特に `pyvenv` スクリプト、古い `virtualenv` 前提、Python 2系の説明、古いpip resolverの説明は、現在の標準的なPython 3環境とずれる可能性がある。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版で `venv` の基本説明、`sys.prefix != sys.base_prefix` による判定、activateコマンド表を確認した[11]。また、PyPAの日本語翻訳で、`venv` がプロジェクトごとのパッケージインストールを分けるための標準ライブラリツールとして説明されていることを確認した[12]。

実務的な日本語説明としては、python.jpの環境構築ガイドで、仮想環境内にインストールしたモジュールは元のPythonや他の仮想環境から利用できないこと、`.venv` をコピーして共有するのではなく `pip freeze > requirements.txt` と `pip install -r requirements.txt` で再現する考え方を確認した[10]。

日本語ソースは初学者の用語理解に有用だが、仕様の根拠としては英語のPython公式、PEP、PyPA、pip公式を優先して扱った。

## 限界と未解決問題

- `venv` はPythonパッケージの分離には有効だが、OSライブラリや外部サービスまで完全に再現する仕組みではない。
- `requirements.txt` は簡単で広く使われるが、依存関係の意図、開発用依存、本番用依存、ロックの扱いを表現するには限界がある。
- `pip freeze` は現在の環境を写し取るには便利だが、不要になった依存や一時的に入れたパッケージも混ざりやすい。
- Pythonバージョン自体の管理は `venv` だけでは完結しない。複数Pythonバージョンを使う場合は、OSのPython管理、pyenv、WindowsのPython Launcher、CI設定なども関係する。
- 大規模プロジェクトでは、`pip-tools`、Poetry、uv、PDM、Conda、Dockerなどの選択肢があり、`venv + pip` だけが唯一の正解ではない。

## 次に学ぶべき概念

- pip
- PyPI
- requirements.txt
- pyproject.toml
- PEP 440
- PEP 508
- dependency resolution
- lock file
- wheel
- editable install
- Python Launcher for Windows
- Dockerとvenvの違い

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonプロジェクト構成]]
- [[pipと依存関係管理]]
- [[pyproject.tomlの基礎]]
- [[pytestの基礎]]
- [[type hintの基礎]]

今後の作成候補:

- 開発運用・テストサブMOC
- virtual environmentの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/virtual environment.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`venv` --- Creation of virtual environments." Python 3 documentation. https://docs.python.org/3/library/venv.html

[2] Carl Meyer. "PEP 405 - Python Virtual Environments." Python Enhancement Proposals. https://peps.python.org/pep-0405/

[3] Python Packaging Authority. "Python Virtual Environments." Python Packaging User Guide. https://packaging.python.org/specifications/virtual-environments/

[4] Python Packaging Authority. "Install packages in a virtual environment using pip and venv." Python Packaging User Guide. https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/

[5] pip developers. "User Guide." pip documentation. https://pip.pypa.io/en/stable/user_guide/

[6] pip developers. "`pip freeze`." pip documentation. https://pip.pypa.io/en/stable/cli/pip_freeze/

[7] pip developers. "Dependency Resolution." pip documentation. https://pip.pypa.io/en/stable/topics/dependency-resolution/

[8] Python Packaging Authority. "Version specifiers." Python Packaging User Guide. https://packaging.python.org/specifications/version-specifiers/

[9] Alyssa Coghlan and Donald Stufft. "PEP 440 - Version Identification and Dependency Specification." Python Enhancement Proposals. https://peps.python.org/pep-0440/

[10] python.jp. "仮想環境: Python環境構築ガイド." https://www.python.jp/install/windows/venv.html

[11] Python Software Foundation. "`venv` --- 仮想環境の作成." Python 3 日本語ドキュメント. https://docs.python.org/ja/3/library/venv.html

[12] Python Packaging Authority. "pip と venv を使って仮想環境にパッケージをインストールする." Python Packaging User Guide 日本語版. https://packaging.python.org/ja/latest/guides/installing-using-pip-and-virtual-environments/

## 更新ログ

- 2026-04-30: 初版作成。Python公式、PEP 405、PyPA、pip公式、日本語公式翻訳、python.jpを確認し、venvと依存関係分離の基本を整理した。
