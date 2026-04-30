---
title: "moduleとimport"
description: "Pythonの標準ライブラリ、自作モジュール、importの探索・実行・名前束縛、名前空間の関係を整理する。"
aliases:
  - "モジュールとimport"
  - "Python module import"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "標準ライブラリ、自作モジュール、importの仕組み、名前空間をどう整理すればよいか。"
source_policy: "Python公式ドキュメント、言語リファレンス、標準ライブラリリファレンス、PEPを一次資料として優先し、日本語公式翻訳で用語と初学者向け説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# moduleとimport

## このノートの問い

Pythonで `import math` や `from pathlib import Path` と書くとき、何が読み込まれ、どこに名前が増え、標準ライブラリと自作モジュールはどう区別されるのか。特に、モジュール、パッケージ、`sys.path`、名前空間、`import` 文の名前束縛を、初学者が後から関数・パッケージ管理・テストへ進める形で整理する。

## 先に要点

- モジュールは Python のコードをまとめる単位で、ひとつの `.py` ファイル、自作ファイル、標準ライブラリ、C拡張、組み込みモジュールなどが同じ「モジュールオブジェクト」として扱われる[1][2]。
- `import` 文は「名前付きモジュールを探す」処理と、「見つかった結果を現在のスコープの名前に束縛する」処理を組み合わせた文である[1]。
- すでに読み込まれたモジュールは `sys.modules` にキャッシュされ、同じモジュールを何度も `import` しても通常は再実行ではなくキャッシュ済みモジュールの利用になる[1]。
- 標準ライブラリは Python に同梱されるライブラリ群で、`math`、`os`、`pathlib`、`json`、`datetime` などを `import` して使う。何が標準かは公式の標準ライブラリ文書で確認する[3]。
- 自作モジュールは、自分のプロジェクト内に置いた `.py` ファイルやパッケージである。Python は `sys.path` などの検索パスから、指定名に合うモジュールやパッケージを探す[4]。
- `import module` は現在の名前空間に `module` という名前を増やし、`from module import name` は `name` を直接増やす。後者は便利だが、どこ由来の名前か見えにくくなる場合がある[2]。
- パッケージは階層化されたモジュールで、通常のパッケージは `__init__.py` を持つ。Python には `__init__.py` なしで複数の場所から構成される名前空間パッケージもある[1][8]。

## 背景

Pythonの入門では、最初はひとつのファイルにコードを書く。しかし少し大きくなると、関数、定数、クラス、設定、入出力処理を別ファイルへ分けたくなる。ここで出てくるのがモジュールである。

たとえば `tax.py` に消費税計算の関数を置き、`main.py` から `import tax` すれば、`main.py` 側では `tax.add_tax(1000)` のように使える。これは「別ファイルの中身を文字列として貼り付ける」処理ではなく、Pythonの import 機構がモジュールを探索し、モジュールオブジェクトを作り、そのモジュールの名前空間を用意する処理である[1]。

標準ライブラリも同じ入り口から使う。`import math`、`import json`、`from pathlib import Path` は、Pythonに同梱されている既存モジュールを読み込む操作である[3]。つまり、標準ライブラリと自作モジュールは「どこにあるか」「誰が提供しているか」は違うが、使う側からはどちらも `import` で名前空間へ取り込む対象になる。

## 基本概念

### モジュール

モジュールは、名前を持つコードとデータのまとまりである。Python公式チュートリアルは、モジュールを Python の定義や文を入れたファイルとして導入し、ファイル名から `.py` を除いた部分がモジュール名になると説明している[2]。たとえば `helpers.py` は `helpers` というモジュールとして `import helpers` できる。

ただし、公式リファレンスの観点では、モジュールは必ずしも通常のファイルだけではない。組み込みモジュール、凍結モジュール、拡張モジュール、zip内のモジュール、カスタム importer が提供するモジュールなども import 機構の対象になる[1][5]。初学段階では「まず `.py` ファイル」と考え、後で「import 機構はもっと一般的」と広げると混乱しにくい。

### パッケージ

パッケージは、モジュールを階層的に整理する仕組みである。公式リファレンスは、すべてのパッケージはモジュールだが、すべてのモジュールがパッケージではない、と説明している。具体的には `__path__` 属性を持つモジュールがパッケージとして扱われる[1]。

典型的な通常パッケージは次のような形を取る。

```text
myapp/
  __init__.py
  models.py
  utils.py
```

この場合、`import myapp.utils` や `from myapp import utils` のように読み込める。`__init__.py` は、そのディレクトリを通常パッケージとして扱うための入口であり、パッケージが import されたときに実行される[1]。

### 標準ライブラリ

標準ライブラリは、Python処理系と一緒に配布されるライブラリ群である。公式ドキュメントの「Python 標準ライブラリ」には、組み込み型、ファイル操作、日時、数学、データ形式、並行処理、開発ツールなど広い範囲のモジュールが整理されている[3]。

標準ライブラリを使う例:

```python
import math
from pathlib import Path
import json

radius = 3
area = math.pi * radius ** 2

path = Path("data.json")
data = json.loads(path.read_text(encoding="utf-8"))
```

標準ライブラリを使う利点は、追加インストールなしで使え、公式文書が仕様確認の基準になることである。ただし、標準ライブラリと同じ名前の自作ファイルを置くと、検索順によって自作ファイルが先に見つかり、意図しない衝突を起こすことがある。たとえば学習用ファイルに `json.py` や `math.py` と名付けるのは避けるほうがよい[4]。

### 自作モジュール

自作モジュールは、自分のプロジェクトに置いた `.py` ファイルやパッケージである。

```text
project/
  main.py
  price.py
```

```python
# price.py
TAX_RATE = 0.10

def add_tax(price):
    return int(price * (1 + TAX_RATE))
```

```python
# main.py
import price

print(price.add_tax(1000))
```

ここで `main.py` から見た `price` は、`price.py` を実行して作られたモジュールオブジェクトへの名前である。`price.TAX_RATE` や `price.add_tax` のように、モジュールの名前空間にある名前へ属性アクセスする。

### 名前空間

名前空間は、名前からオブジェクトへの対応表である。既存ノート [[変数と代入]] で整理したように、Pythonの名前はオブジェクトに束縛される。モジュールにも専用の名前空間があり、モジュール内で定義した関数、クラス、定数、importした名前は、そのモジュールの `__dict__` に保持される[1]。

```python
import math

answer = math.sqrt(16)
```

この例では、現在のモジュールの名前空間に `math` と `answer` が増える。`sqrt` は現在の名前空間に直接増えていないので、`sqrt(16)` ではなく `math.sqrt(16)` と書く。

## 主要論点

### 1. importは「探索」と「名前束縛」に分けて考える

公式リファレンスは、`import` 文は「指定されたモジュールを検索する」処理と、「検索結果をローカルスコープ内の名前に束縛する」処理を組み合わせると説明している[1]。この2段階で考えると、エラーの原因を分けやすい。

```python
import math
```

この文では、まず `math` というモジュールが見つかるかを調べる。見つかると、現在の名前空間に `math` という名前が束縛される。

```python
from math import sqrt
```

この文では、`math` モジュールを見つけたうえで、その中の `sqrt` という名前を現在の名前空間に直接束縛する。以後は `sqrt(16)` と書けるが、`sqrt` だけを見ると `math` 由来であることはコード上やや見えにくくなる。

### 2. importされたモジュールは一度だけ実行されるとは限らないが、通常はキャッシュされる

Pythonは import 探索の最初に `sys.modules` を確認する。ここにはすでに import 済みのモジュールがキャッシュされており、該当名があれば通常はそのモジュールが使われる[1]。

```python
# settings.py
print("settings loaded")
DEBUG = True
```

```python
import settings
import settings
```

通常、この例の `settings loaded` は1回だけ表示される。2回目の `import settings` は、既存の `sys.modules["settings"]` を使うためである。ただし、`importlib.reload()`、`sys.modules` の手動変更、別名・別経路で同じファイルを読み込む設計などを使うと話は複雑になる[5]。

### 3. import時にはモジュールのトップレベルコードが実行される

モジュールを import すると、そのモジュールのトップレベルにある文が実行され、関数定義やクラス定義や代入によってモジュールの名前空間が作られる[1]。

```python
# report.py
print("start report")

def build_report():
    return "done"
```

```python
import report
```

`import report` だけで `print("start report")` は実行される。このため、モジュールのトップレベルには「定義」を置き、実行したい処理は関数に入れて `if __name__ == "__main__":` から呼ぶ形がよく使われる。`__main__` は、トップレベルコード環境を表す特別な名前である[6]。

```python
def main():
    print("run as script")

if __name__ == "__main__":
    main()
```

### 4. `sys.path`は自作モジュール探索の入口になる

ファイルやディレクトリに基づく import では、Pythonは検索パスを使ってモジュールを探す。`sys.path` の初期化では、入力スクリプトがあるディレクトリ、現在のディレクトリ、`PYTHONPATH`、標準ライブラリの場所、仮想環境の情報などが関係する[4]。

このため、同じ名前のモジュールが複数の場所にある場合、どれが import されるかは検索順に依存する。初学者が遭遇しやすい問題は、標準ライブラリと同名のファイルを作ることである。

```text
project/
  json.py
  main.py
```

```python
# main.py
import json
```

このとき、標準ライブラリの `json` ではなく、同じディレクトリの `json.py` が見つかる可能性がある。自作ファイル名には、標準ライブラリ名や有名サードパーティライブラリ名を避けるのが実務上安全である[3][4]。

### 5. `import module` と `from module import name` は名前空間への入り方が違う

`import module` はモジュール名を現在の名前空間に入れる。

```python
import datetime

today = datetime.date.today()
```

`from module import name` は、モジュール内の特定の名前を現在の名前空間に直接入れる。

```python
from datetime import date

today = date.today()
```

どちらも正しいが、学習段階や大きいコードでは `import module` のほうが由来が見えやすい。`from module import name` は、よく使う型や関数を短く書きたいときに便利である。`from module import *` は、どの名前が増えるか見えにくく、既存の名前を上書きする危険もあるため、通常のアプリケーションコードでは避けるのが無難である[2]。

### 6. パッケージ内では絶対importと相対importを区別する

PEP 328は、絶対 import と明示的な相対 import の整理を行った。現在のPythonでは、`import string` のような形は基本的に絶対 import として解釈され、同じパッケージ内の兄弟モジュールを相対的に読む場合は `from . import sibling` や `from .sibling import name` のようにドットで明示する[7]。

```text
myapp/
  __init__.py
  main.py
  utils.py
```

```python
# myapp/main.py
from . import utils
```

相対 import はパッケージの一部として実行されることを前提にするため、ファイルを直接 `python myapp/main.py` のように実行すると失敗する場合がある。パッケージとして実行する設計では、`python -m myapp.main` のような実行方法も合わせて学ぶ必要がある[6][7]。

### 7. 名前空間パッケージは「__init__.pyがないパッケージ」の代表例だが、最初は通常パッケージから学ぶ

PEP 420により、Pythonは `__init__.py` を持たない暗黙的な名前空間パッケージをサポートしている。名前空間パッケージは、複数の場所に分かれた同名パッケージ部分をひとつのパッケージとして扱える[8]。

これは配布パッケージや大規模プロジェクトでは重要だが、初学段階で自作パッケージを学ぶ場合は、まず `__init__.py` を持つ通常パッケージで理解するとよい。通常パッケージのほうが、どこがパッケージの入口かを目で確認しやすい。

## 信頼できるソースの読み方

Pythonの import は言語仕様と実装上の挙動が近い領域なので、一次資料は Python 公式ドキュメントを優先する。

- 「import文が何をするか」「`sys.modules`、finder、loader、package、namespace package の仕様」は、Language Reference の import system を読む[1]。
- 「初学者向けの説明、モジュールファイル、自作モジュール、標準モジュールの使い方」は、Python Tutorial の Modules を読む[2]。
- 「標準ライブラリに何が含まれるか」は、Python Standard Library の目次と各モジュール文書で確認する[3]。
- 「検索パスでどこを探すか」は、`sys.path` 初期化の公式文書で確認する[4]。
- 「プログラムから import したい、キャッシュを無効化したい、reload したい」は、`importlib` の文書を読む[5]。
- PEP 302、328、420、451は歴史的背景や設計意図を知るのに有用だが、現行仕様の最終確認は公式リファレンスと `importlib` 文書を優先する[1][5][7][8][9]。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版で「モジュール」「標準モジュール」「パッケージ」「インポートシステム」の用語と初学者向け説明を確認した[10]。特に、モジュールをファイルとして導入する説明、`import fibo` と `from fibo import fib` の違い、パッケージがドット区切りの名前空間を作る説明は、日本語で学ぶ読者にとって確認しやすい。

ただし、細かい仕様、バージョン差、PEP由来の設計意図は英語版の公式リファレンスやPEPを優先して確認した。日本語版は公式翻訳として信頼できるが、最新表現や厳密な仕様確認では英語版も併読するのが安全である。

## 限界と未解決問題

- このノートは初学者向けの整理なので、カスタム importer、meta path hook、path hook、zip import、import lock、循環 import の詳細までは扱っていない。
- サードパーティパッケージの import とインストール管理、`pip`、仮想環境、`pyproject.toml`、パッケージ配布は別ノートで扱う必要がある。
- `src/` レイアウト、テスト実行時の import、Jupyter Notebook の import、相対 import の失敗パターンは実務上重要だが、ここでは入口だけに留めた。
- Python 3.14.4 の公式ドキュメントを確認している。古いPythonでは一部挙動や推奨事項が異なる場合がある。

## 次に学ぶべき概念

- `sys.path` と作業ディレクトリ
- `__name__` と `__main__`
- `__init__.py`
- パッケージとサブパッケージ
- 絶対 import と相対 import
- 循環 import
- 仮想環境と `pip`
- `pyproject.toml`
- `src/` レイアウト
- `importlib`
- モジュールの再読み込みと `reload()`
- 名前空間パッケージ

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[dictの基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- moduleとimportの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/moduleとimport.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "5. The import system." The Python Language Reference, Python 3.14.4 documentation. https://docs.python.org/3/reference/import.html

[2] Python Software Foundation. "6. Modules." The Python Tutorial, Python 3.14.4 documentation. https://docs.python.org/3/tutorial/modules.html

[3] Python Software Foundation. "The Python Standard Library." Python 3.14.4 documentation. https://docs.python.org/3/library/index.html

[4] Python Software Foundation. "The initialization of the sys.path module search path." Python 3.14.4 documentation. https://docs.python.org/3/library/sys_path_init.html

[5] Python Software Foundation. "`importlib` -- The implementation of `import`." Python 3.14.4 documentation. https://docs.python.org/3/library/importlib.html

[6] Python Software Foundation. "`__main__` -- Top-level code environment." Python 3.14.4 documentation. https://docs.python.org/3/library/__main__.html

[7] Aahz. "PEP 328 -- Imports: Multi-Line and Absolute/Relative." Python Enhancement Proposals. https://peps.python.org/pep-0328/

[8] Eric V. Smith. "PEP 420 -- Implicit Namespace Packages." Python Enhancement Proposals. https://peps.python.org/pep-0420/

[9] Barry Warsaw. "PEP 451 -- A ModuleSpec Type for the Import System." Python Enhancement Proposals. https://peps.python.org/pep-0451/

[10] Python Software Foundation. "6. モジュール." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/tutorial/modules.html ; "5. インポートシステム." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/reference/import.html

## 更新ログ

- 2026-04-30: 初稿作成。Python公式ドキュメント、言語リファレンス、標準ライブラリ文書、PEP 328、PEP 420、PEP 451、日本語公式翻訳を確認し、標準ライブラリ、自作モジュール、import機構、名前空間を整理した。
