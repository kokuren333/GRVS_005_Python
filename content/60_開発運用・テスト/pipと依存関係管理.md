---
title: "pipと依存関係管理"
description: "pip install、requirements.txt、バージョン固定、依存衝突を、Python初学者が実務で迷わない粒度で整理する。"
aliases:
  - "pip installとrequirements.txt"
  - "Pythonの依存関係管理"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - pip
  - dependency-management
research_question: "pip install、requirements.txt、バージョン固定、依存衝突をどう整理すればよいか。"
source_policy: "pip公式ドキュメント、Python Packaging User Guide、PyPA仕様、PEP由来の仕様を一次資料として優先し、日本語ではPython Packaging User Guide日本語訳とpython.jpの仮想環境ガイドで用語と入門説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pipと依存関係管理

## このノートの問い

`pip install requests`、`pip install -r requirements.txt`、`requests==2.32.3` のようなバージョン固定、そして「依存関係が解決できない」というエラーは、何をしていて、どこで分けて考えればよいのか。Pythonの外部ライブラリ利用で混乱しやすい、インストール、依存指定、環境の再現、衝突対応を整理する。

## 先に要点

- `pip` はPythonパッケージの推奨インストーラで、PyPIなどの索引、VCS、ローカルディレクトリ、アーカイブ、requirements fileからインストールできる[1][2]。
- コマンドは `pip install ...` より `python -m pip install ...` またはWindowsの `py -m pip install ...` を基本にすると、どのPython環境のpipを使っているかを誤りにくい[1][9]。
- 仮想環境は、プロジェクトごとにライブラリを隔離するための置き場所である。PyPAは、グローバル環境ではなく仮想環境を使うことで、別プロジェクトのバージョン要求が互いに壊し合う問題を避けやすいと説明している[1]。
- `requirements.txt` は、`pip install -r requirements.txt` でインストールする項目のリストであり、名前だけ、バージョン指定、別requirementsファイル参照、constraints参照、URL、ローカルパスなどを書ける[3]。
- `pip freeze > requirements.txt` は「今インストールされているもの」をrequirements形式で出力する。これは環境スナップショットには使えるが、pip公式は、solverが作ったlockfileそのものではないと明記している[5]。
- バージョン指定はPyPAのVersion specifiers仕様に従い、`==`、`>=`、`<`、`!=`、`~=` などを組み合わせる。カンマ区切りはAND条件で、すべての条件を満たす候補だけが対象になる[7]。
- 依存指定はPEP 508由来のDependency specifiers仕様に従い、パッケージ名、extras、バージョン制約、URL、環境マーカーを1行の指定として表せる[8]。
- 依存衝突は「複数の要求を同時に満たすバージョン集合がない」状態である。pipは依存解決時に複数候補を試すbacktrackingを行い、解けない場合は上位要求を見直す、制約を緩める、依存側の制約を確認する、または解がないと判断する[4]。

## 背景

Python学習の最初は標準ライブラリだけでも進められるが、実務やデータ処理では `requests`、`pandas`、`beautifulsoup4`、`pytest` のような外部ライブラリを使う場面がすぐ出てくる。ここで重要なのは、「ライブラリを入れるコマンド」と「プロジェクトが必要とする依存関係の記録」と「同じ環境を再現する仕組み」は同じではない、という点である。

`pip install pandas` は、その時点の環境に `pandas` と必要な依存パッケージを入れる操作である[2]。一方、`requirements.txt` は後から同じようにインストールするための入力ファイルである[3]。さらに、厳密な再現性を狙うlockfileや、依存更新ツール、`pyproject.toml` によるプロジェクト定義は、requirements運用の先にある別の段階である。

## 基本概念

### pip

`pip` はPythonパッケージのインストーラである。PyPAのInstalling Packagesは、pipを推奨インストーラとして扱い、`python -m pip install "SomeProject"`、`python -m pip install "SomeProject==1.4"`、`python -m pip install "SomeProject>=1,<2"` のような例を示している[1]。

実務では、単に `pip` と打つより、次を基本形にする。

```bash
python -m pip install requests
python -m pip install -r requirements.txt
python -m pip freeze
```

WindowsでPython Launcherを使う場合は次の形でもよい。

```powershell
py -m pip install requests
py -m pip install -r requirements.txt
```

これは「現在使うPython」と「pipがパッケージを入れるPython環境」をそろえやすくするためである。PyPAのチュートリアルも、pip確認やインストール例で `python -m pip` / `py -m pip` を使っている[1][9]。

### 仮想環境

仮想環境は、プロジェクトごとにパッケージを隔離するディレクトリである。PyPAは、あるアプリがLibFoo v1を必要とし、別のアプリがLibFoo v2を必要とするような場合、グローバルに入れると意図せず片方を壊すことがあるため、仮想環境が役に立つと説明している[1]。

典型的な流れは次の通り。

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install requests
```

Windowsでは次のようになる。

```powershell
py -m venv .venv
.\.venv\Scripts\activate
py -m pip install requests
```

python.jpの日本語ガイドも、仮想環境内でpipを使うと、インストールしたモジュールは仮想環境内にのみ書き込まれ、元のPythonや他の仮想環境からは利用できないと説明している[10]。

### requirements.txt

`requirements.txt` は慣習的なファイル名であり、pipのrequirements file formatに従うファイルである。pip公式は、requirements fileを `pip install` でインストールする項目のリストとして説明している[3]。

例:

```text
requests>=2.31,<3
pandas==2.2.3
pytest
```

インストール:

```bash
python -m pip install -r requirements.txt
```

requirements fileの各行には、単純なパッケージ名、バージョン指定、URL、ローカルパス、editable install、別requirementsファイル参照、constraintsファイル参照などを書ける[3]。

```text
-r requirements-dev.txt
-c constraints.txt
requests[security]>=2.8.1
urllib3==2.2.*
```

### バージョン指定

バージョン指定は「どの範囲のバージョンを許すか」を書くための条件である。PyPAのVersion specifiers仕様では、`~=`, `==`, `!=`, `<=`, `>=`, `<`, `>`, `===` などの演算子が定義され、カンマ区切りの複数条件はAND条件として扱われる[7]。

代表例:

```text
requests==2.32.3      # その版だけ
requests>=2.31,<3     # 2.31以上、3未満
requests~=2.32.0      # 互換リリース指定。概ね >=2.32.0, ==2.32.*
requests!=2.32.0      # 特定版を除外
```

初学者が最初に持つとよい感覚は、次の通りである。

- 学習用・個人メモ: まずは `requests` のように緩く入れてよい。
- 再実行したい教材・分析ノート: `requests>=2.31,<3` のように上限と下限を考える。
- 本番・共有・CI: 直接依存だけでなく推移的依存も含めた固定、またはlockfile系ツールを検討する。

### 直接依存と推移的依存

自分で書いた `requirements.txt` に `requests` と書いた場合、`requests` が直接依存である。`requests` が内部で必要とする `urllib3` などは推移的依存である。pipは `pip install` の途中で、要求されたパッケージ、その依存先、そのさらに依存先を調べ、どのバージョンを入れるかを決める[4]。

この区別は、`pip freeze` の読み方で重要になる。`pip freeze` はインストール済みパッケージをrequirements形式で出力するため、直接依存だけでなく、その時点で環境に入っている推移的依存も並ぶ[5]。

## 主要論点

### 1. `pip install` は「依存関係を解く操作」でもある

`pip install` は、指定された項目を単にダウンロードして置くだけではない。pip公式は、`pip install` の段階を、要求の特定、依存解決、wheelのビルド、インストールに分けて説明している[2]。したがって、`pip install pandas` の裏側では、`pandas` そのものに加え、必要な依存パッケージとそのバージョン候補が評価される。

また、pipは原則として、指定制約を満たす最新バージョンを選ぶ。ただし、pre-releaseの扱いなどには例外がある[2]。つまり、同じ `requirements.txt` でも、制約が緩ければ、実行時期によって選ばれるパッケージ版が変わる可能性がある。

### 2. `requirements.txt` は便利だが、完全な再現性を保証するとは限らない

`requirements.txt` に次のように書くと、依存を共有しやすくなる。

```text
requests
pandas
beautifulsoup4
```

しかし、これは「その時点で互換と判断される最新版」を許す指定である。翌月に新しいバージョンが出ていれば、別の版が入る可能性がある。再現性を高めるには、次のように版を固定する。

```text
requests==2.32.3
pandas==2.2.3
beautifulsoup4==4.12.3
```

ただし、すべてを `==` で固定すると、セキュリティ更新やPython本体の更新に追従しにくくなる。固定は「再現性」と「更新しやすさ」のトレードオフである。学習用、分析用、本番用で固定の強さを変えるのが現実的である。

### 3. `pip freeze` はlockfileではない

よくある手順は次である。

```bash
python -m pip freeze > requirements.txt
```

これは、今の環境を再現する材料としては便利である。pip公式も `pip freeze` を、インストール済みパッケージをrequirements形式で出力するコマンドとして説明している[5]。

しかし、pip公式は同じページで、`pip freeze` はインストール済みのものを報告するだけで、lockfileやsolver結果を計算するものではないと明記している[5]。つまり、`freeze` は「今こうなっている」の記録であり、「なぜこの組み合わせが選ばれたのか」「どの直接依存から来たのか」までは設計してくれない。

学習段階では次の使い分けがわかりやすい。

```text
requirements.in      # 自分が直接使うものを書く: requests, pandas など
requirements.txt     # 実際に固定されたインストール一覧
```

この2段構えはpip単体だけで完結する標準ではないが、依存管理ツールやチーム運用でよく使われる考え方である。

### 4. 依存衝突は「pipが壊れた」ではなく「同時に満たせない要求」が見つかった状態

たとえば、次のような要求が同時にあるとする。

```text
package-a requires urllib3<2
package-b requires urllib3>=2
```

同じ環境に `urllib3<2` と `urllib3>=2` を同時に満たす1つのバージョンは存在しない。これが依存衝突である。

pipは依存解決時に候補バージョンを試し、必要ならbacktrackingする。pip公式は、backtrackingにより、複数バージョンを試して互換な組み合わせを探すが、候補が多い場合は時間がかかることがあると説明している[4]。

衝突時に見る順番は次の通り。

1. エラーメッセージで、どのパッケージがどの範囲を要求しているかを見る。
2. 自分が直接書いたrequirementsの制約が強すぎないか確認する。
3. `==` 固定を一度 `>=,<` に緩められるか検討する。
4. 古いパッケージが新しい依存に対応していないなら、そのパッケージ自体を更新する。
5. どうしても解がない場合は、同じ環境に入れる設計を諦め、環境分離や代替パッケージを検討する。

### 5. constraintsファイルは「要求」ではなく「上限や候補を縛る補助」として考える

requirements fileでは、`-c constraints.txt` によってconstraintsファイルを参照できる[3]。requirementsが「これを入れてほしい」という要求リストだとすれば、constraintsは「入れるならこの範囲に収めてほしい」という制約リストとして使う。

例:

```text
# requirements.txt
-c constraints.txt
requests
pandas
```

```text
# constraints.txt
urllib3<2.3
numpy<3
```

初心者の段階では必須ではないが、複数プロジェクトで共通の上限を置く、CIで急なメジャーアップデートを避ける、といった用途で役に立つ。

### 6. 依存指定の構文は「名前 + extras + バージョン + 条件」と見る

PEP 508由来のDependency specifiers仕様では、依存指定は、配布物名、extras、バージョン制限、URL、環境マーカーを組み合わせられる[8]。

例:

```text
requests[security]>=2.8.1 ; python_version < "3.12"
```

これは「`requests` の `security` extraを含め、バージョンは2.8.1以上。ただしPythonバージョン条件が合う場合に限る」という読み方になる。実務で全構文を暗記する必要はないが、エラーに `python_version`、`extra`、`;`、`[]` が出てきたときに、これが依存指定の構文だとわかるだけで調査しやすくなる。

### 7. strictな再現性が必要なら、requirementsだけでなくlockfile系の発想に進む

PyPAは、再現可能な環境の仕様として `pylock.toml` を定義しており、lock fileはPython環境で再現可能なインストールを可能にする依存関係指定のための形式だと説明している[6]。また、pip v26.1の `pip install -r` はrequirements.txt形式だけでなく、実験的に `pylock.toml` 形式にも触れている[2]。

ただし、初学者が最初からlockfile仕様まで理解する必要はない。まずは次の順番で十分である。

1. 仮想環境を作る。
2. `python -m pip install ...` で入れる。
3. 共有したい依存を `requirements.txt` に書く。
4. 再現性が必要ならバージョン固定を強める。
5. チーム開発や本番運用では、lockfile対応ツールや `pyproject.toml` を学ぶ。

## 信頼できるソースの読み方

この分野では、ブログ記事よりもpip公式ドキュメント、Python Packaging User Guide、PyPA仕様、PEP由来の仕様を優先する。理由は、pipの挙動、requirements file format、dependency specifiers、version specifiersは、実装と仕様に近い一次資料で確認できるからである[2][3][7][8]。

一方で、入門者向けの説明では日本語資料も有用である。特に、仮想環境を作り、pipでインストールし、その仮想環境だけにパッケージが入るという感覚は、日本語のPython Packaging User Guide翻訳やpython.jpの環境構築ガイドで確認できる[9][10]。ただし、仕様の細部、最新オプション、依存解決の挙動は英語のpip公式とPyPA仕様で確認するのが安全である。

避けたい読み方は、古いブログの `sudo pip install`、グローバル環境への直接インストール、`pip freeze` を万能なlockfileとして扱う説明を、そのまま現在の標準として採用することである。OS管理下のPythonやグローバルsite-packagesに直接入れると、OS側のパッケージ管理と衝突することがあるため、PyPAも注意を促している[1]。

## 日本語ソースで確認した点

日本語では、Python Packaging User Guide日本語訳の「pip と venv を使って仮想環境にパッケージをインストールする」と、python.jpの「仮想環境」ガイドを確認した[9][10]。日本語資料では、仮想環境を作成し、活性化した状態で `pip install` すると、その仮想環境内にパッケージが入る、という入門上重要な点が確認できる[9][10]。

また、python.jpは、複数人や別PCで同じ環境を使う場合、仮想環境ディレクトリそのものをコピーするのではなく、インストールされているパッケージ一覧を作成して共有する考え方を説明している[10]。これは、requirements fileで依存を記録する実務上の動機と一致する。

ただし、依存解決のbacktracking、requirements fileの完全な構文、version specifiers、dependency specifiersの仕様は、日本語資料だけでは細部が不足する。本文では、最新性と仕様性を優先して英語のpip公式・PyPA仕様を主根拠にした。

## 限界と未解決問題

- このノートはpip単体とrequirements.txt中心の入門整理であり、Poetry、PDM、uv、Pipenv、pip-toolsなどの比較は詳しく扱っていない。
- `pyproject.toml`、build backend、editable install、wheel/sdist、dependency groups、lockfile運用は、依存管理の次段階として別ノートで扱う方がよい。
- どの範囲でバージョンを固定すべきかは、学習、研究、社内ツール、本番Webサービス、配布ライブラリで異なる。単一の正解はない。
- セキュリティ更新を優先するか、完全再現性を優先するかは運用判断である。`==` 固定を強めるほど再現性は上がるが、更新作業は意識的に行う必要がある。
- 依存衝突は、エラーメッセージだけで解ける場合もあれば、古いライブラリの放棄、Python本体のバージョン変更、OS依存のwheel不足などが絡む場合もある。

## 次に学ぶべき概念

- 仮想環境と `venv`
- `pyproject.toml`
- wheelとsdist
- 直接依存と推移的依存
- lockfile
- constraints file
- semantic versioning
- PEP 440のバージョン指定
- PEP 508の依存指定
- extras
- environment markers
- editable install
- CIでの依存インストール
- 依存更新とセキュリティ監査

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonプロジェクト構成]]
- [[pyproject.tomlの基礎]]
- [[pytestの基礎]]
- [[type hintの基礎]]
- [[virtual environment]]

今後の作成候補:

- 開発運用・テストサブMOC
- pipと依存関係管理の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/pipと依存関係管理.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] Python Packaging Authority. "Installing Packages." Python Packaging User Guide. https://packaging.python.org/en/latest/tutorials/installing-packages/

[2] pip developers. "pip install." pip documentation v26.1. https://pip.pypa.io/en/stable/cli/pip_install/

[3] pip developers. "Requirements File Format." pip documentation v26.1. https://pip.pypa.io/en/stable/reference/requirements-file-format/

[4] pip developers. "Dependency Resolution." pip documentation. https://pip.pypa.io/en/latest/topics/dependency-resolution/

[5] pip developers. "pip freeze." pip documentation v26.1. https://pip.pypa.io/en/stable/cli/pip_freeze/

[6] Python Packaging Authority. "`pylock.toml` Specification." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/pylock-toml/

[7] Python Packaging Authority. "Version specifiers." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/version-specifiers/

[8] Python Packaging Authority. "Dependency specifiers." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/dependency-specifiers/

[9] Python Packaging Authority. "pip と venv を使って仮想環境にパッケージをインストールする." Python Packaging User Guide 日本語訳. https://packaging.python.org/ja/latest/guides/installing-using-pip-and-virtual-environments/

[10] Python Japan. "仮想環境: Python環境構築ガイド." python.jp. https://www.python.jp/install/windows/venv.html

## 更新ログ

- 2026-04-30: 初稿作成。pip公式、Python Packaging User Guide、PyPA仕様、日本語のPyPA翻訳とpython.jpを確認し、pip install、requirements.txt、バージョン固定、依存衝突を整理した。
