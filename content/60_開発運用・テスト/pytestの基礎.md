---
title: "pytestの基礎"
description: "pytestで関数テスト、assert、fixture、parametrize、テストしやすい関数設計を学ぶための基礎ノート。"
aliases:
  - "pytest入門"
  - "Pythonテストの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "pytestで関数テスト、assert、fixture、parametrizeをどう使い、テストしやすい関数をどう設計すればよいか。"
source_policy: "pytest公式ドキュメント、Python公式ドキュメント、日本語版Python公式、pytest-jaを優先し、一般ブログは使用しない。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# pytestの基礎

## このノートの問い

pytestで関数テストを書くとき、何を1つのテストとして切り出し、`assert`、fixture、`@pytest.mark.parametrize`をどう使い分けるのか。さらに、テストしやすい関数を作るには、関数の入力、戻り値、副作用、例外をどのように設計すればよいのかを整理する。

## 先に要点

- pytestは、小さく読みやすいテストから複雑な機能テストまで扱えるPython用テストフレームワークで、標準の`assert`文を使って期待値を検証できる[1][2]。
- pytestの標準的な検出規則では、引数なし実行時に現在ディレクトリなどから探索し、`test_*.py`または`*_test.py`内の`test`で始まる関数やメソッドをテストとして集める[3]。
- 1つのテストは、準備するArrange、対象を実行するAct、結果を確認するAssert、後片付けするCleanupに分けて考えると読みやすい[4]。
- Pythonの`assert`文は通常時には条件が偽なら`AssertionError`を送出するが、`python -O`など最適化実行ではコード生成されないため、アプリ本体の入力検証や業務上の例外処理の代わりにしない[5][6]。
- pytest fixtureは、テストが必要な前提データ、環境、リソースを関数引数として受け取る仕組みで、`@pytest.fixture`で定義し、テスト関数の引数名と一致させて使う[7][8]。
- `@pytest.mark.parametrize`は、同じテストロジックを複数の入力と期待値に対して実行する仕組みで、境界値、正常系、異常系を表にして確認するのに向いている[9]。
- テストしやすい関数は、同じ入力なら同じ戻り値を返し、ファイル、時刻、乱数、ネットワーク、環境変数などの外部依存を関数外から渡せるようにし、表示や保存よりも「値を返す」設計に寄せると扱いやすい[4][7][10]。

## 背景

Python学習の初期段階では、コードが動くかどうかを手作業で`print()`して確認しがちである。しかし処理が増えると、確認漏れ、以前動いていた処理の破壊、例外ケースの見落としが起きやすくなる。pytestは、確認したいふるまいをテスト関数として残し、コマンドでまとめて再実行できるようにする道具である[1][3]。

ここで重要なのは、「pytestを覚える」ことより、「関数のふるまいを入力と出力で説明できる形にする」ことである。関数が値を返さず、内部でファイルを読みに行き、現在時刻を直接参照し、画面出力だけを行う場合、テストは一気に難しくなる。反対に、計算部分を小さな関数に分け、外部依存を引数やfixtureから渡せるようにすると、pytestの機能は素直に使える。

## 基本概念

### 関数テスト

最小のpytestテストは、`test_`で始まる関数の中で対象関数を呼び、結果を`assert`で確認する形で書ける[1][3]。

```python
def add_tax(price, rate):
    return int(price * (1 + rate))


def test_add_tax():
    assert add_tax(1000, 0.1) == 1100
```

この例では、`add_tax(1000, 0.1)`という入力に対して、戻り値が`1100`であるという期待を1つのテストにしている。テスト対象が関数なら、「入力」「戻り値」「例外」「外部に出る副作用」を観察点にすると整理しやすい。

### assert

pytestでは、`self.assertEqual()`のような専用メソッドではなく、標準の`assert`文をそのまま使える。pytestは失敗した`assert`式の中間値を表示するため、どの値が期待と違ったのかを読み取りやすい[2]。

```python
def normalize_name(name):
    return name.strip().lower()


def test_normalize_name():
    assert normalize_name("  Alice ") == "alice"
```

例外を期待する場合は、`pytest.raises()`を使う[2]。

```python
import pytest


def parse_positive_int(text):
    value = int(text)
    if value <= 0:
        raise ValueError("positive integer required")
    return value


def test_parse_positive_int_rejects_zero():
    with pytest.raises(ValueError, match="positive"):
        parse_positive_int("0")
```

ただし、Python本体の`assert`はデバッグ用アサーションであり、最適化実行時には無効化される可能性がある[5][6]。そのため、アプリケーションの入力検証では`if ...: raise ValueError(...)`のように明示的に例外を送出し、テスト側で`assert`を使って検証する、という分担がよい。

### fixture

fixtureは、テストの準備を再利用する仕組みである。pytestはテスト関数の引数名を見て同名のfixtureを探し、その戻り値をテスト関数へ渡す[7][8]。

```python
import pytest


@pytest.fixture
def user():
    return {"name": "Aki", "age": 20}


def test_user_has_name(user):
    assert user["name"] == "Aki"
```

fixtureは、テストデータ、`tmp_path`のような一時ディレクトリ、環境変数の差し替え、データベース接続など、「Arrange」と「Cleanup」に関わる処理をテスト本文から分離するのに向いている[4][7][10]。後片付けが必要な場合は、fixture内で`yield`を使うと、`yield`前が準備、`yield`後が後片付けになる[7]。

### parametrize

`@pytest.mark.parametrize`は、同じテストを複数ケースに展開する。入力と期待値を表にできるため、境界値や代表例をまとめやすい[9]。

```python
import pytest


def is_even(n):
    return n % 2 == 0


@pytest.mark.parametrize(
    "n, expected",
    [
        (0, True),
        (1, False),
        (2, True),
        (-1, False),
    ],
)
def test_is_even(n, expected):
    assert is_even(n) is expected
```

ケースが増えたときに`test_is_even_0()`、`test_is_even_1()`のような関数を量産するより、同じ観点のテストはparametrizeにまとめたほうが読みやすい。ただし、ケースごとに確認したい観点が違うなら、無理に1つのparametrizeへ押し込まず、別のテスト関数に分ける。

## 主要論点

### 1. テスト名は「何を保証するか」を書く

pytestのテスト関数は`test_`で始める必要があるが、その後ろは自由に書ける[3]。`test_func1`よりも、`test_add_tax_rounds_down_to_int`のように「何を保証するテストか」を名前に含めると、失敗したときに原因を追いやすい。

### 2. 1つのテストでは1つのふるまいを確認する

pytest公式の「Anatomy of a test」は、テストをArrange、Act、Assert、Cleanupに分けて説明している[4]。この考え方に沿うと、1つのテスト内で複数の無関係な処理を確認するより、「1つの状況で、1つの対象操作を行い、期待される結果を見る」形が読みやすい。

### 3. 関数は値を返すとテストしやすい

`print()`だけを行う関数は、標準出力の捕捉を使えばテストできるが、計算結果を戻り値として返す関数のほうが単純に`assert actual == expected`で検証できる。pytestには出力捕捉用fixtureもあるが、まずは計算と表示を分ける設計を優先する[2][7]。

```python
# テストしにくい
def show_total(items):
    print(sum(items))


# テストしやすい
def total(items):
    return sum(items)
```

### 4. 外部依存を直接埋め込まない

ファイルパス、現在時刻、乱数、ネットワーク、環境変数を関数内で直接参照すると、テストが遅く、不安定で、環境依存になりやすい。pytestのfixtureはテストごとに安定した前提を用意するための仕組みなので、関数側も外部依存を引数で受け取れる形にしておくと相性がよい[7][10]。

```python
from pathlib import Path


def count_lines(path: Path):
    return len(path.read_text(encoding="utf-8").splitlines())


def test_count_lines(tmp_path):
    p = tmp_path / "sample.txt"
    p.write_text("a\nb\n", encoding="utf-8")
    assert count_lines(p) == 2
```

`tmp_path` fixtureはテストごとに一時ディレクトリを提供し、`pathlib.Path`として扱える[10]。これにより、実ファイルを安全に作って読み書きするテストを書ける。

### 5. fixtureとparametrizeを混ぜすぎない

fixtureは「前提を作る」、parametrizeは「ケースを増やす」と考えると分けやすい。データだけを変えたいならparametrize、準備や後片付けが必要なリソースを共有したいならfixtureを使う。pytest公式はfixtureもparametrize可能だと説明しているが、初学者の段階では、まずテスト関数の`@pytest.mark.parametrize`を使うほうが見通しがよい[7][9]。

## 信頼できるソースの読み方

このテーマでは、一次情報としてpytest公式ドキュメントとPython公式ドキュメントを最優先する。pytestの振る舞い、テスト検出規則、fixture、parametrize、assert表示はpytest公式が最も信頼できる[1][2][3][7][9]。Pythonの`assert`文そのものの意味はPython言語リファレンスで確認するのが適切である[5][6]。

日本語で学ぶ場合は、Python公式日本語訳とpytest-jaが有用である。ただし、pytest-jaは翻訳版であり、最新仕様の確認では英語のpytest公式stable版も併読する。ブログ記事や個人メモは、具体例を増やす用途には使えるが、この記事では仕様確認の根拠としては採用しない。

## 日本語ソースで確認した点

- Python公式日本語ドキュメントで、`assert`文がデバッグ用アサーションであり、通常時は条件が偽なら`AssertionError`を送出し、最適化実行時にはコード生成されないことを確認した[6]。
- pytest-jaで、fixtureはテスト関数の引数としてリクエストされ、pytestが同名のfixtureを実行して戻り値を渡すことを確認した[8]。
- pytestのテスト検出規則、assert表示、parametrize、一時ディレクトリfixtureなど、バージョン差がありうる具体仕様は英語公式stable版で確認した[2][3][9][10]。

## 限界と未解決問題

- このノートはpytestの基礎に絞っているため、mock、monkeypatch、pytest-cov、CI連携、非同期テスト、property-based testingは扱わない。
- 「テストしやすい設計」は設計原則に関わるため、ここでは関数単位の入力、戻り値、副作用、外部依存に限定した。
- pytestのバージョン差で細部の出力や一部機能は変わる。実務ではプロジェクトの`pyproject.toml`、`pytest.ini`、pytestバージョンを確認する必要がある。
- 日本語のpytest情報は翻訳版や入門記事が中心で、最新の厳密な仕様確認には英語公式stable版の確認が必要である。

## 次に学ぶべき概念

- `conftest.py`
- `tmp_path`
- `monkeypatch`
- `capsys`
- `pytest.raises`
- `pytest.approx`
- mockと依存の差し替え
- テストカバレッジ
- CIでの自動テスト
- property-based testing

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonプロジェクト構成]]
- [[pipと依存関係管理]]
- [[pyproject.tomlの基礎]]
- [[type hintの基礎]]
- [[virtual environment]]

今後の作成候補:

- 開発運用・テストサブMOC
- pytestの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「開発運用・テスト」にこのノートを配置済み。
- 保存先: `60_開発運用・テスト/pytestの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 開発運用・テストサブMOC を作る。

## 参考文献

[1] pytest documentation. "pytest: helps you write better programs." https://docs.pytest.org/en/stable/

[2] pytest documentation. "How to write and report assertions in tests." https://docs.pytest.org/en/stable/how-to/assert.html

[3] pytest documentation. "Good Integration Practices." https://docs.pytest.org/en/latest/goodpractices.html

[4] pytest documentation. "Anatomy of a test." https://docs.pytest.org/en/stable/explanation/anatomy.html

[5] Python Software Foundation. "7. Simple statements - The assert statement." https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement

[6] Python Software Foundation. "7. 単純文 - assert 文." https://docs.python.org/ja/3/reference/simple_stmts.html#the-assert-statement

[7] pytest documentation. "How to use fixtures." https://docs.pytest.org/en/stable/how-to/fixtures.html

[8] pytest-ja documentation. "フィクスチャの使い方." https://pytest-ja.readthedocs.io/stable/how-to/fixtures.html

[9] pytest documentation. "How to parametrize fixtures and test functions." https://docs.pytest.org/en/stable/how-to/parametrize.html

[10] pytest documentation. "How to use temporary directories and files in tests." https://docs.pytest.org/en/stable/tmpdir.html

## 更新ログ

- 2026-04-30: 初版作成。pytestの関数テスト、assert、fixture、parametrize、テストしやすい関数設計を整理した。
