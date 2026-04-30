---
title: "packageの基礎"
description: "Pythonで複数モジュールをまとめるpackage、__init__.py、namespace package、外部ライブラリの構造を整理する。"
aliases:
  - "Python packageの基礎"
  - "__init__.pyの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - package
research_question: "複数モジュールをまとめるpackage、__init__.py、外部ライブラリの構造をどう理解すればよいか。"
source_policy: "Python公式ドキュメント、Python Language Reference、PEP、PyPA公式文書を一次資料として優先し、日本語公式翻訳で用語と入門説明を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# packageの基礎

## このノートの問い

Pythonでコードが増えてきたとき、複数の `.py` ファイルをどうまとめればよいのか。`package` は単なるフォルダなのか、`__init__.py` は何をしているのか、そして `pip install ...` で入れる外部ライブラリの構造は、`import ...` で使う名前とどう対応するのかを整理する。

## 先に要点

- Pythonのモジュールは通常1つの `.py` ファイルであり、packageはドット付きモジュール名でモジュール名前空間を階層化する仕組みである[1]。
- 通常のpackageは、一般に `__init__.py` を持つディレクトリとして実装される。packageがimportされると、その `__init__.py` は暗黙に実行され、そこで定義された名前がpackage名前空間に入る[2]。
- `__init__.py` は空でもよい。初心者段階では「このディレクトリを通常のpackageとして扱う印」と考え、重い初期化処理や副作用を置きすぎないのが扱いやすい[1][2]。
- packageの中では、`from . import module` や `from .module import name` のような明示的相対importで同じpackage内のモジュールを参照できる[1][7]。
- Python 3.3以降には `__init__.py` を置かない namespace package もある。これは1つのpackage名を複数の場所・複数の配布物に分けるための高度な仕組みである[3][4]。
- 外部ライブラリでは、「distribution package」、つまり `pip install` する配布単位と、「import package」、つまりコード中で `import` する名前は同じとは限らない[5][6]。
- 自作プロジェクトを配布可能な形にする場合、PyPAはトップレベル直下にimport packageを置くflat layoutと、`src/` 以下に置くsrc layoutの違いを説明している。src layoutは、開発中のソースを偶然importしてしまう問題を避けやすい[8]。

## 背景

最初は `main.py` だけでもよい。しかし関数、クラス、設定、入出力処理、CLI、テストが増えると、1ファイルに全部入れるより、役割ごとにモジュールへ分けた方が読みやすくなる。さらに、関連するモジュール群を1つの名前空間にまとめるためにpackageを使う。

たとえば、次のような構成を考える。

```text
mytool/
    __init__.py
    reader.py
    writer.py
    cli.py
```

このとき `mytool.reader`、`mytool.writer`、`mytool.cli` は、`mytool` packageの下にあるサブモジュールである。packageを使うと、`reader.py` や `writer.py` のような一般的な名前でも、`mytool.reader` というドット付き名で衝突を避けやすくなる[1]。

## 基本概念

### モジュール

モジュールは、Pythonの定義や文が入ったファイルで、ファイル名はモジュール名に `.py` を付けたものになる[1]。たとえば `reader.py` は `reader` というモジュールとしてimportできる。

```python
import reader

reader.load_text("input.txt")
```

モジュールは自分専用の名前空間を持つため、別のモジュールに同じ関数名や変数名があっても、`module_name.name` として区別できる[1]。

### package

packageは、モジュール名をドット付き名で階層化する仕組みである[1]。`A.B` という名前は、`A` packageの中にある `B` サブモジュールまたはsubpackageを表す。

```text
sound/
    __init__.py
    effects/
        __init__.py
        echo.py
```

この構成なら、`sound.effects.echo` のように参照できる。Python公式チュートリアルも、複数モジュールからなる大きなコードを整理する例としてpackageを説明している[1]。

### `__init__.py`

通常のpackageでは、ディレクトリに `__init__.py` を置く。Python Language Referenceは、通常のpackageは典型的に `__init__.py` を含むディレクトリとして実装され、import時にそのファイルが実行されると説明している[2]。

```text
mytool/
    __init__.py
    reader.py
```

`__init__.py` の使い道は主に次の通り。

- packageであることを明示する
- package直下に公開したい名前をまとめる
- `__version__` など軽いメタ情報を置く
- `from package import *` の対象を `__all__` で制御する

ただし、`__init__.py` はimport時に実行されるため、ネットワーク接続、重いファイル読み込み、長い初期化処理などを置くと、単にpackageをimportしただけで遅くなったり副作用が出たりする。初心者段階では、空ファイルまたは軽い再exportに留めるのが無難である。

```python
# mytool/__init__.py
from .reader import load_text

__all__ = ["load_text"]
```

### package内のimport

同じpackage内のモジュールを参照するときは、絶対importと明示的相対importの2つを区別する。

```python
# 絶対import
from mytool.reader import load_text

# 明示的相対import: 同じpackage内から使う
from .reader import load_text
```

PEP 328は、曖昧さを避けるために絶対importと明示的相対importを分けた経緯を説明している[7]。package内部のファイルを移動しやすくしたい場合は相対importが便利だが、packageの外から実行するスクリプトと混ぜると混乱しやすい。実行入口は `python -m package.module` や `__main__.py` に寄せると、packageとしての文脈を保ちやすい[9]。

### namespace package

namespace packageは、1つのpackage名を複数の場所や複数のdistribution packageに分けて構成できる仕組みである[3][4]。PEP 420により、Python 3.3以降では `__init__.py` を置かない暗黙的namespace packageが導入された[4]。

```text
dist_a/src/acme/widgets/
dist_b/src/acme/reports/
```

このように、`acme` という共通名前空間の下に、別々の配布物が別々のsubpackageを提供できる。PyPAは、大きな関連ライブラリ群を複数配布物に分ける場合には有用だが、常に適切とは限らず、単純な接頭辞つきpackage名の方が扱いやすい場合もあると説明している[3]。

## 主要論点

### 1. packageは「フォルダ」ではなく「importされる名前空間」

packageはファイルシステム上ではディレクトリに見えることが多い。しかし本質は、`import` 機構が見つけるモジュール名前空間である。Python Language Referenceは、すべてのpackageはモジュールだが、すべてのモジュールがpackageではなく、`__path__` 属性を持つモジュールがpackageとみなされると説明している[2]。

したがって、初心者向けには「`__init__.py` を持つフォルダ」と説明してよいが、外部ライブラリやnamespace packageを読む段階では、「importシステムがpackageとして扱うモジュール」と理解し直す必要がある。

### 2. `__init__.py` は公開APIの玄関口にもなる

`mytool.reader.load_text()` を毎回書かせたくない場合、`mytool/__init__.py` で再exportして `mytool.load_text()` として使えるようにできる。

```python
# mytool/__init__.py
from .reader import load_text
```

これは便利だが、公開APIを増やしすぎると、どのモジュールに本体があるのか分かりにくくなる。外部向けに安定して使わせたい名前だけを `__init__.py` に出し、内部実装はサブモジュールに置く、という分け方が読みやすい。

### 3. `import package` と `import package.module` は同じではない

`import mytool` は `mytool/__init__.py` を実行して `mytool` packageを読み込む。一方、`import mytool.reader` は親packageに加えて `reader` サブモジュールを読み込む[2]。

```python
import mytool

# mytool.reader が必ず使えるとは限らない
```

`mytool/__init__.py` の中で `reader` をimportしていなければ、`import mytool` だけで `mytool.reader` が使えるとは限らない。必要なサブモジュールは明示的にimportする方が読み手に親切である。

### 4. 外部ライブラリでは「配布名」と「import名」を分けて見る

PyPAは、`pip install` する名前をdistribution package、コードで `import` する名前をimport packageとして区別している[5]。多くの場合は `pip install numpy` と `import numpy` のように一致するが、これは慣習であって保証ではない[5]。

代表例として、`Pillow` はdistribution package名だが、import名は歴史的理由で `PIL` である[5]。

```bash
python -m pip install Pillow
```

```python
from PIL import Image
```

Python標準ライブラリの `importlib.metadata` も、distribution package名とtop-level import package名は1対1対応とは限らず、1つのdistributionが複数のimport packageを含んだり、namespace packageでは1つのimport packageが複数distributionに対応したりすると説明している[6]。

### 5. 自作packageの典型構造

小さな学習用プロジェクトなら、次のようなflat layoutで十分なことが多い。

```text
my_project/
    pyproject.toml
    mytool/
        __init__.py
        reader.py
        writer.py
    tests/
        test_reader.py
```

配布やテストの再現性を意識するなら、PyPAが説明するsrc layoutも検討する[8]。

```text
my_project/
    pyproject.toml
    src/
        mytool/
            __init__.py
            reader.py
            writer.py
    tests/
        test_reader.py
```

src layoutは、カレントディレクトリのソースを偶然importしてしまう問題を避け、インストールされた形でテストしやすくする[8]。一方で、開発時にもeditable installなどの一手間が必要になる[8]。

## 信頼できるソースの読み方

この分野では、実験論文よりも言語仕様・公式ドキュメント・PEP・PyPA仕様が強い根拠になる。

- `package`、`__init__.py`、importの実行順序は、Python公式チュートリアルとPython Language Referenceを優先する[1][2]。
- namespace packageは、PEP 420とPyPAのnamespace packageガイドを組み合わせて読む[3][4]。
- 外部ライブラリの構造は、PyPAの「distribution package vs import package」と `importlib.metadata` の公式ドキュメントを優先する[5][6]。
- 相対importと絶対importの背景はPEP 328で確認する[7]。
- プロジェクト構成はPyPAのsrc layout/flat layout説明を参照し、使っているビルドバックエンドの公式ドキュメントで補う[8]。

個人ブログやQ&Aは、具体例を理解する補助には使える。ただし、`__init__.py` が必要かどうか、namespace packageを使うべきか、`pip install` 名と `import` 名が一致するかのような主張は、Python公式・PEP・PyPA文書で確認した方がよい。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版チュートリアルを確認した。そこでは、packageはドット付きモジュール名を使ってPythonのモジュール名前空間を構造化する手段であること、`__init__.py` は通常のpackageとして扱わせるために必要で、空ファイルでもよいこと、ただしnamespace packageを使う場合は例外であることが説明されている[1]。

PyPAにも日本語版ページがあり、src layoutとflat layoutの基本説明を日本語で確認できる。ただし、最終的な根拠としては更新状態と原文の整合を見やすい英語版を優先した[8]。

## 限界と未解決問題

このノートは、Python入門者がpackage構造を読むための基礎に絞っている。次の点は深掘りしていない。

- `importlib` のfinder/loader、`sys.meta_path`、`ModuleSpec` の詳細
- wheel、sdist、build backend、editable installの内部構造
- `pyproject.toml` でのpackage discovery設定
- namespace packageの移行戦略と大規模組織での命名設計
- package dataやresource filesを扱う `importlib.resources`
- 公開API設計、後方互換性、semantic versioning

実務では、package構造そのものよりも「どの名前を外部に公開し、どの名前を内部実装に留めるか」が設計上の争点になる。`__init__.py` はその境界を表す場所になりやすい。

## 次に学ぶべき概念

- `sys.path` とモジュール検索パス
- 絶対importと相対import
- `python -m` と `__main__.py`
- `pyproject.toml`
- distribution packageとimport package
- src layoutとflat layout
- editable install
- `__all__` と公開API
- namespace package
- `importlib.metadata`
- `importlib.resources`
- wheelとsdist

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- packageの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/packageの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "6. モジュール - Python チュートリアル." Python 3.14 documentation. https://docs.python.org/ja/3/tutorial/modules.html

[2] Python Software Foundation. "5. The import system." The Python Language Reference, Python 3.10 documentation. https://docs.python.org/3.10/reference/import.html

[3] Python Packaging Authority. "Packaging namespace packages." Python Packaging User Guide. https://packaging.python.org/en/latest/guides/packaging-namespace-packages/

[4] Smith, Eric V. "PEP 420 - Implicit Namespace Packages." Python Enhancement Proposals. https://peps.python.org/pep-0420/

[5] Python Packaging Authority. "Distribution package vs. import package." Python Packaging User Guide. https://packaging.python.org/en/latest/discussions/distribution-package-vs-import-package/

[6] Python Software Foundation. "`importlib.metadata` - Accessing package metadata." Python 3.12 documentation. https://docs.python.org/3.12/library/importlib.metadata.html

[7] Aahz. "PEP 328 - Imports: Multi-Line and Absolute/Relative." Python Enhancement Proposals. https://peps.python.org/pep-0328/

[8] Python Packaging Authority. "src layout vs flat layout." Python Packaging User Guide. https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/

[9] Python Software Foundation. "`__main__` - Top-level code environment." Python 3.14 documentation. https://docs.python.org/3/library/__main__.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、PEP 420、PEP 328、PyPA文書、日本語公式チュートリアルを確認し、package、`__init__.py`、namespace package、外部ライブラリの構造を整理した。
