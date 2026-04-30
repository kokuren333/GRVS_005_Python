---
title: "type hintの基礎"
description: "Pythonの型注釈、list[str]、dict、Optional、mypy/pyrightの入口を、初学者が実コードで使える範囲に整理する。"
aliases:
  - "型ヒントの基礎"
  - "Python type hint"
  - "Python 型注釈"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "Pythonの型注釈、list[str]、dict、Optional、mypy/pyrightの入口をどう整理すれば、初学者が安全に使い始められるか。"
source_policy: "Python公式ドキュメント、PEP、Python typing仕様、mypy/pyright公式資料を一次資料として優先し、日本語ではPython公式日本語ドキュメントで用語と説明を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# type hintの基礎

## このノートの問い

Pythonの型注釈、`list[str]`、`dict`、`Optional`、mypy/pyrightの入口をどう整理すれば、初学者が「実行時の型」と「静的解析のための型ヒント」を混同せずに使い始められるか。

## 先に要点

- Pythonの型ヒントは、関数引数・戻り値・変数に「この値はどんな型として扱うつもりか」を書く記法であり、通常のPython実行時に値の型を自動強制する仕組みではない。[1][2]
- 典型形は `def f(x: int) -> str:`、変数なら `name: str = "Aki"` のように書く。型チェックツールやIDEはこの情報を使って、実行前に不自然な使い方を見つける。[1][5]
- Python 3.9以降では、リストや辞書の中身を `list[str]`、`dict[str, int]` のように組み込み型で直接書ける。これはPEP 585で標準コレクションがジェネリック表記に対応したためである。[3]
- `Optional[T]` は「省略可能な引数」ではなく、「`T` または `None` を許す型」という意味で、現在は `T | None` と書ける。[4][9]
- `mypy`も`pyright`も静的型チェッカーで、コードを実行せずに型の矛盾を検出する。最初は小さいファイルや一部ディレクトリから導入するのが現実的である。[6][8]

## 背景

Pythonは動的型付け言語なので、変数名そのものに固定の型が貼り付くというより、実行時の値が型を持つ。だから `x = 1` の後に `x = "one"` と書くこと自体はPythonの文法上は可能である。一方、プログラムが大きくなると「この関数には整数を渡すつもりだった」「この辞書は文字列キーだけを持つつもりだった」という意図がコードから読み取りにくくなる。

型ヒントは、この意図を人間とツールの両方に伝えるために導入された。PEP 484は、Pythonを動的型付け言語のままにしつつ、静的解析のための標準的な語彙と構文を与えることを目的にしている。[2] つまり、型ヒントは「PythonをJavaのようにする」ものではなく、動的なPythonコードに補助線を引く仕組みとして理解するとよい。

## 基本概念

### 型注釈の最小形

関数の引数には `引数名: 型`、戻り値には `-> 型` を書く。

```python
def double(x: int) -> int:
    return x * 2
```

この例は「`x`は`int`として扱い、戻り値も`int`である」という設計メモである。Pythonランタイムは通常、この注釈だけを理由に `double("a")` を呼び出すことを事前には止めない。型チェッカーやIDEが、実行前に「`str`を渡しているのではないか」と警告する。[1][6]

変数にも型注釈を書ける。

```python
user_name: str = "Aki"
retry_count: int = 3
```

### `list[str]`

`list[str]` は「要素が文字列であるリスト」を表す。

```python
def greet_all(names: list[str]) -> None:
    for name in names:
        print("Hello, " + name)
```

`list`は箱の種類、`str`は中身の型である。Python 3.9以降では `list[str]` のように組み込みの `list` をそのまま型注釈に使うのが現在の標準的な書き方である。[3][6] 古いコードでは `typing.List[str]` が見つかることがあるが、Python 3.9以降向けの新規コードでは通常 `list[str]` を読む・書くところから始めてよい。[3]

ただし、`list[str]` は通常「実行時に中身を全部検査する」という意味ではない。たとえば `isinstance(value, list[str])` は、パラメータ化されたジェネリックに対する実行時判定としては使えない。[3] 実行時に外部入力を検証したい場合は、別途バリデーションを書く。

### `dict[str, int]` と `dict`

`dict[str, int]` は「キーが文字列、値が整数の辞書」を表す。

```python
scores: dict[str, int] = {
    "math": 90,
    "english": 82,
}
```

`dict`は2つの型引数を取る。1つ目がキー、2つ目が値である。たとえば `dict[str, list[int]]` なら「文字列キーから整数リストへ対応する辞書」と読める。[1][3]

関数が辞書を変更しないなら、実装型の `dict` より、読み取り用の抽象型である `Mapping` を使う選択肢もある。Python公式ドキュメントも、引数注釈では具象型の `dict` より抽象コレクション型を好む場面があると説明している。[1]

```python
from collections.abc import Mapping

def show_scores(scores: Mapping[str, int]) -> None:
    for subject, score in scores.items():
        print(subject, score)
```

### `Optional` と `None`

`Optional[int]` は「`int`でもよいし、`None`でもよい」という意味である。Python 3.10以降では同じ意味を `int | None` と書ける。[4][9]

```python
def find_user_name(user_id: int) -> str | None:
    if user_id == 1:
        return "Aki"
    return None
```

ここで大事なのは、`Optional` が「引数を省略できる」という意味ではないこと。デフォルト値がある引数を日常語では「オプション引数」と呼ぶことがあるが、型注釈の `Optional[T]` は「`None` が値として許される」という意味だけを持つ。[9]

```python
def repeat(text: str, count: int = 1) -> str:
    return text * count
```

この `count` は省略できるが、`None` を許す設計ではないので `Optional[int]` ではない。

### `Any` は逃げ道

型が分からない値には `Any` を使える。`Any` は、型チェッカーに「ここは動的に扱う」と伝える逃げ道である。[1][7] 便利だが、使いすぎると型チェックの効果が薄くなる。

```python
from typing import Any

def load_config() -> dict[str, Any]:
    return {"debug": True, "retries": 3}
```

外部JSONや設定ファイルを扱う入口では `Any` が必要になることもある。ただし、内部処理に入る前に `str`、`int`、`list[str]` などへ絞り込むと、その後のコードを安全にしやすい。

## 主要論点

### 1. 型ヒントは実行時チェックではなく、静的解析の材料である

Python公式ドキュメントは、ランタイムが関数や変数の型アノテーションを強制しないと明記している。[1] したがって、型ヒントを書いたからといって、外部入力やユーザー入力の検証が不要になるわけではない。型ヒントは、主にコードを書く人、レビューする人、IDE、mypy、pyrightなどの静的解析ツールに向けた情報である。

### 2. `list[str]` と `dict[str, int]` は「中身の設計」を書く

`list`や`dict`だけでは「リストである」「辞書である」ことしか分からない。`list[str]`、`dict[str, int]` のように書くと、コンテナの中身まで意図を表せる。PEP 585は、`typing.List`や`typing.Dict`のような重複した型階層を減らし、標準コレクションに直接型引数を書けるようにした。[3]

### 3. `Optional` は名前で誤解しやすい

`Optional[T]` は `T | None` と同じであり、「省略可能な引数」ではない。[4][9] 初学者は、まず `str | None` のような `| None` 表記で覚えると意味をつかみやすい。古いコードやライブラリ互換では `Optional[str]` も読む必要がある。

### 4. mypyとpyrightは導入単位を小さくする

mypyは `python -m pip install mypy` で導入し、`mypy program.py` のように実行できる。mypyはコードを実行せずに静的に型チェックする。[6] pyrightは `pyrightconfig.json` や `pyproject.toml` の `[tool.pyright]` で設定でき、`typeCheckingMode` に `off`、`basic`、`standard`、`strict` がある。[8]

最初から全コードを厳格にするより、次の順で始めると破綻しにくい。

```text
1. 外から呼ばれる関数の引数・戻り値に注釈を付ける
2. 新しく書くファイルだけmypy/pyrightに通す
3. エラーの多い既存コードは設定で範囲を区切る
4. 慣れてからstrict寄りの設定を検討する
```

### 5. 型ヒントは「設計メモ」と「テスト」の間を埋める

型ヒントはテストの代わりではない。値の境界条件、外部APIの仕様、実行時の副作用はテストやバリデーションで確認する必要がある。一方、型ヒントは「この関数は何を受け取り、何を返すか」をコード上に残すため、関数分割やリファクタリング時の足場になる。[2][5]

## 信頼できるソースの読み方

Pythonの型ヒントでは、一次資料の優先順位を次のように置くとよい。

- 現行の使い方: Python公式 `typing` ドキュメントとPython typing仕様を読む。[1][5]
- 歴史的経緯と構文の理由: PEP 484、PEP 585、PEP 604を読む。[2][3][4]
- 実際の導入とエラーの読み方: mypy公式ドキュメント、pyright公式設定ドキュメントを読む。[6][8]
- 日本語での用語確認: Python公式日本語ドキュメントを併読する。[9]

個人ブログやQiita/Zenn記事は、具体例の理解には役立つが、構文・バージョン差・非推奨情報は公式資料で確認したほうがよい。特に型ヒントはPython 3.9、3.10、3.12以降で書き方が変わる部分があるため、使っているPythonバージョンと資料の対象バージョンを必ず照合する。

## 日本語ソースで確認した点

Python公式日本語ドキュメントで、`typing` が「型ヒントのサポート」であること、Pythonランタイムは型アノテーションを強制しないこと、`Optional[X]` が `X | None` または `Union[X, None]` と同等であり、デフォルト値を持つオプション引数とは別概念であることを確認した。[9]

日本語の非公式解説も多数あるが、このノートでは構文と仕様の基礎を扱うため、主根拠には公式日本語ドキュメントを使った。mypy/pyrightの詳細な日本語解説は、公式英語資料と照合しながら補助的に読むのが安全である。

## 限界と未解決問題

- このノートは入門用なので、`TypeVar`、`Protocol`、`TypedDict`、`Literal`、`overload`、`Callable`、ジェネリッククラスは深く扱っていない。
- mypyとpyrightは同じPython型仕様を参照しつつも、推論や診断の細部が一致しないことがある。CIで使うツールを決め、プロジェクト内で同じ設定を共有する必要がある。
- 型ヒントは外部入力の実行時検証を代替しない。JSON、CSV、フォーム入力、APIレスポンスなどは、型注釈とは別に値の存在・範囲・形式を検証する必要がある。
- Pythonの型システムは現在も発展しているため、新しい構文を使うときは対象Pythonバージョン、型チェッカーの対応状況、ライブラリの型情報を確認する必要がある。[1][5]

## 次に学ぶべき概念

- `Any` と `object` の違い
- `Union` と `|` 記法
- `None` と `Optional`
- `Mapping`、`Sequence`、`Iterable`
- `TypedDict`
- `TypeAlias`
- `TypeVar` とジェネリック関数
- `Protocol` と構造的部分型
- `mypy.ini` / `pyproject.toml` の設定
- `pyrightconfig.json` と `typeCheckingMode`

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonプロジェクト構成]]
- [[pipと依存関係管理]]
- [[pyproject.tomlの基礎]]
- [[pytestの基礎]]
- [[virtual environment]]

今後の作成候補:

- 開発運用・テストサブMOC
- type hintの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/type hintの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`typing` -- Support for type hints." Python 3.14.4 documentation. https://docs.python.org/3/library/typing.html

[2] van Rossum, Guido; Lehtosalo, Jukka; Langa, Lukasz. "PEP 484 -- Type Hints." Python Enhancement Proposals. https://peps.python.org/pep-0484/

[3] Langa, Lukasz. "PEP 585 -- Type Hinting Generics In Standard Collections." Python Enhancement Proposals. https://peps.python.org/pep-0585/

[4] Prados, Philippe; Moss, Maggie. "PEP 604 -- Allow writing union types as X | Y." Python Enhancement Proposals. https://peps.python.org/pep-0604/

[5] Python Typing Team. "Specification for the Python type system." Static Typing with Python. https://typing.python.org/en/latest/spec/index.html

[6] mypy project. "Getting started." mypy documentation. https://mypy.readthedocs.io/en/stable/getting_started.html

[7] mypy project. "Kinds of types." mypy documentation. https://mypy.readthedocs.io/en/stable/kinds_of_types.html

[8] Microsoft. "Pyright Configuration." pyright documentation. https://github.com/microsoft/pyright/blob/main/docs/configuration.md

[9] Python Software Foundation. "`typing` --- 型ヒントのサポート." Python公式日本語ドキュメント. https://docs.python.org/ja/3/library/typing.html

## 更新ログ

- 2026-04-30: 初稿作成。Python公式ドキュメント、PEP 484/585/604、Python typing仕様、mypy/pyright公式資料、Python公式日本語ドキュメントを確認し、型注釈、`list[str]`、`dict`、`Optional`、mypy/pyright導入の入口を整理した。
