---
title: "dataclassの使い方"
description: "Pythonのdataclassでデータを持つクラスを簡潔に定義し、設定値・レコード・変換用オブジェクトとして使う方法を整理する。"
aliases:
  - "Python dataclass"
  - "データクラス"
  - "dataclasses"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
research_question: "データを持つクラスを簡潔に定義し、設定やレコード管理に使うにはdataclassをどう使えばよいか。"
source_policy: "Python標準ライブラリの機能なので、Python公式ドキュメント、PEP 557、PEP 526、各バージョンのWhat's Newを一次資料として優先し、日本語確認はPython公式日本語ドキュメントで補った。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# dataclassの使い方

## このノートの問い

Pythonで「名前・年齢・設定値・集計結果」のような、いくつかの値をまとめて持つクラスを作るとき、`dataclass`をどう使えばよいか。特に、通常のクラスや`dict`と比べて何が楽になり、設定やレコード管理でどこに注意すべきかを整理する。

## 先に要点

- `@dataclass`は、型アノテーション付きのクラス変数をフィールドとして読み取り、`__init__()`、`__repr__()`、`__eq__()`などの特殊メソッドを自動生成する標準ライブラリ機能である[1][2]。
- `dataclass`は「型アノテーションを書くと、その型を実行時に検証してくれる仕組み」ではない。原則としてアノテーションはフィールド検出と静的解析のために使われ、実行時の値検証は別途書く必要がある[1][2][3]。
- リストや辞書のような可変オブジェクトをデフォルト値にしたいときは、`field(default_factory=list)`や`field(default_factory=dict)`を使う。共有される可変デフォルト値を避けるためである[1][2]。
- 入力後に派生値を作る、正規化する、簡単な検証をする場合は`__post_init__()`を使う。ただし、複雑なバリデーションや外部入力の厳密な検証は、専用の検証処理や別ライブラリを検討する[1][2]。
- `frozen=True`は代入を禁止して読み取り専用に近い振る舞いを作るが、Pythonオブジェクトを完全に不変にするものではない[1][2]。
- Python 3.10以降では`kw_only`、`slots`、`match_args`などが追加され、Python 3.11では`weakref_slot`、Python 3.14では`field(doc=...)`や`make_dataclass(..., decorator=...)`なども扱える[1][6][7][8]。

## 背景

Pythonでは、複数の値をまとめるだけなら`dict`や`tuple`でも足りる。しかし、`dict`はキーの打ち間違いに弱く、どんな項目を持つデータなのかがコード上で見えにくくなりやすい。`tuple`は軽いが、位置だけで意味を読むことになり、項目が増えると読みにくい。

通常のクラスを使えば、属性名でデータを扱える。しかし、データを持つだけのクラスでも`__init__()`、`__repr__()`、比較処理などを毎回書くと定型コードが増える。PEP 557は、このような「値を保持するためのクラス」を、通常のクラス構文と型アノテーションを使って簡潔に書けるようにする目的で`dataclasses`を導入した[2]。

## 基本概念

### 最小のdataclass

```python
from dataclasses import dataclass


@dataclass
class User:
    name: str
    age: int
```

この定義だけで、概念的には次のような初期化ができるクラスになる[1][2]。

```python
user = User(name="Aki", age=20)
print(user)  # User(name='Aki', age=20)
```

`@dataclass`は新しい別種のオブジェクトを作るというより、通常のクラスに対して生成メソッドを追加するデコレータである。PEP 557でも、dataclassは「特別なクラス」ではなく、デコレータが同じクラスを返す仕組みとして説明されている[2]。

### デフォルト値

```python
@dataclass
class User:
    name: str
    age: int = 0
    active: bool = True
```

デフォルト値がないフィールドは、デフォルト値があるフィールドより前に置く必要がある。デフォルトありのフィールドの後にデフォルトなしのフィールドを書くと`TypeError`になる[1][2]。

### 可変デフォルト値にはdefault_factoryを使う

```python
from dataclasses import dataclass, field


@dataclass
class Report:
    title: str
    tags: list[str] = field(default_factory=list)
    metadata: dict[str, str] = field(default_factory=dict)
```

`tags: list[str] = []`のように書くと、複数インスタンスで同じリストを共有する危険がある。`default_factory`は、必要なときにゼロ引数の関数を呼び、新しいデフォルト値を作るための仕組みである[1][2]。

### field()でフィールドごとの挙動を変える

```python
from dataclasses import dataclass, field


@dataclass
class Account:
    user_id: str
    password_hash: str = field(repr=False)
    login_count: int = field(default=0, compare=False)
```

`field()`では、`repr`、`compare`、`init`、`kw_only`、`metadata`などを指定できる。たとえば`repr=False`にすると、生成される`__repr__()`からそのフィールドを外せる[1]。ただし、秘密情報を`repr=False`にしただけで安全になるわけではない。ログ、保存先、例外表示、シリアライズ処理などを別途設計する必要がある。

### __post_init__()で初期化後処理を書く

```python
from dataclasses import dataclass, field


@dataclass
class OrderLine:
    unit_price: int
    quantity: int
    total: int = field(init=False)

    def __post_init__(self) -> None:
        if self.quantity < 0:
            raise ValueError("quantity must be non-negative")
        self.total = self.unit_price * self.quantity
```

`__post_init__()`は、生成された`__init__()`の後に呼ばれる。複数フィールドから派生値を作る、簡単な値チェックを行う、入力値を正規化する、といった用途に向く[1][2]。

### ClassVarとInitVar

`ClassVar`はインスタンスごとのフィールドではなく、クラス変数として扱いたい値に使う。`dataclass`は`typing.ClassVar`を疑似フィールドとして扱い、`fields()`の対象から外す[1][5]。

```python
from dataclasses import dataclass
from typing import ClassVar


@dataclass
class User:
    table_name: ClassVar[str] = "users"
    name: str
```

`InitVar`は、`__init__()`では受け取るが、インスタンスの通常フィールドとしては保持しない値を表す。初期化時だけ必要な外部情報や一時的な設定を`__post_init__()`に渡したいときに使える[1][2]。

## 主要論点

### 1. dictではなくdataclassにすると、項目名がコードに残る

`dict`は外部JSONや柔軟なデータには便利だが、アプリケーション内部で同じ形のデータを何度も扱うなら、dataclassにすると構造が明示される。

```python
@dataclass
class AppConfig:
    debug: bool
    retry_count: int
    log_dir: str
```

この形にすると、どの設定項目があるか、どの型を想定しているか、どの値が必須かがクラス定義に集まる。これは[[dictの基礎]]で扱うキー・値の柔軟さとは別の強みであり、固定的なレコード構造に向いている。

### 2. dataclassは実行時バリデータではない

`age: int`と書いても、標準の`dataclass`だけでは実行時に`age`へ文字列が入ることを自動で拒否しない。PEP 557は、アノテーションをフィールド検出と静的型チェッカーの支援に使う設計であり、型検証や値変換が必要な用途ではdataclassだけでは足りないと説明している[2][3]。

簡単なチェックなら`__post_init__()`でよい。

```python
@dataclass
class User:
    name: str
    age: int

    def __post_init__(self) -> None:
        if self.age < 0:
            raise ValueError("age must be non-negative")
```

外部API、フォーム入力、設定ファイルなど、信頼できない入力を扱う場合は、JSON Schema、Pydantic、手書きの検証関数など、別の検証層も検討する。

### 3. frozen=Trueは「変更しない設計」を伝える道具

```python
@dataclass(frozen=True)
class Point:
    x: float
    y: float
```

`frozen=True`を指定すると、フィールドへの代入時に例外が発生するようになる[1][2]。設定値、座標、識別子のように、作成後に変えないほうが読みやすいデータには向いている。

ただし、完全な不変性を保証するものではない。内部にリストや辞書のような可変オブジェクトを持てば、その中身は別問題として変更可能である。`frozen=True`は「このオブジェクトを値として扱う」という設計意図を示す道具として読むのがよい[1][2]。

### 4. asdict()は再帰的に変換する

```python
from dataclasses import asdict

data = asdict(user)
```

`asdict()`はdataclassインスタンスを辞書に変換する。ネストしたdataclass、辞書、リスト、タプルも再帰的に処理し、その他のオブジェクトは`copy.deepcopy()`でコピーされる[1]。軽い参照の一覧を作りたいだけなら、公式ドキュメントが示すように`fields()`と`getattr()`で浅いコピーを作る方法もある[1]。

JSON保存やAPI送信に近い用途では便利だが、`datetime`や独自クラスなど、JSONに直接できない値が含まれる場合は、[[JSONの扱い]]で扱うような変換方針を別途決める必要がある。

### 5. kw_onlyとslotsは、引数の読みやすさとメモリ設計に効く

Python 3.10以降では、`kw_only=True`で生成される`__init__()`の引数をキーワード専用にできる[1][6]。

```python
@dataclass(kw_only=True)
class JobConfig:
    timeout: int
    retries: int = 3
```

設定値のように項目名を明示したいデータでは、`JobConfig(timeout=10, retries=2)`のように呼べるため、位置引数の取り違えを減らせる。

同じくPython 3.10以降の`slots=True`は、`__slots__`を生成し、通常とは異なる属性管理を使う。大量の小さなレコードを作る場合には検討対象になるが、継承や`__init_subclass__()`との相互作用など注意点があるため、まずは通常のdataclassで始め、必要になってから使うのが現実的である[1][6][7]。

## 信頼できるソースの読み方

このテーマでは、Python標準ライブラリの挙動そのものが中心なので、最も強い一次資料はPython公式ドキュメントの`dataclasses`ページである。現行バージョンで使える引数、`field()`、`asdict()`、`InitVar`、`ClassVar`、`frozen`、`slots`などの細部は公式ドキュメントを優先して確認する[1]。

設計意図を知るにはPEP 557が重要である。PEP 557は、dataclassがなぜ導入されたか、何を自動生成するか、どこまでを対象外としたかを説明している[2]。特に「型検証や値変換が必要な場面ではdataclassだけでは足りない」という判断は、公式ドキュメントの機能説明だけでなくPEPの設計意図から読むと理解しやすい[2]。

型アノテーションそのものの背景はPEP 526、`ClassVar`などの型関連仕様はPython公式`typing`ドキュメントで確認する[3][5]。バージョン差分は、Python 3.10、3.11、3.14のWhat's Newを補助資料として読むとよい[6][7][8]。dataclass風の外部ライブラリや型チェッカーとの関係は、PEP 681が「dataclass-like」な仕組みを静的型チェッカーへ伝える仕様として参考になる[9]。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントの`dataclasses --- データクラス`を確認した。`@dataclass`が`__init__()`や`__repr__()`などを自動追加すること、フィールドは型アノテーション付きのクラス変数として検出されること、`field(default_factory=...)`、`InitVar`、`KW_ONLY`、`__post_init__()`などの用語と説明を日本語訳で確認できる[4]。

今回のノートでは、非公式ブログではなく公式日本語訳を主な日本語ソースとして使った。Pythonの標準機能はバージョンごとの差分が実務上重要なので、個別記事よりも公式ドキュメントとPEPを優先するのが安全である。

## 限界と未解決問題

- このノートは標準ライブラリの`dataclasses`を中心にしており、`attrs`、Pydantic、SQLAlchemy、Django modelなどの外部ライブラリとの詳細比較は扱っていない。
- 実行時バリデーション、設定ファイルの読み込み、JSON Schema連携、APIレスポンスの厳密な検証は別テーマである。
- `slots=True`、継承、`frozen=True`とハッシュ、`replace()`、`metadata`の設計は、ライブラリ設計では重要になるが、入門段階では使う場面を絞ったほうがよい。
- Pythonのバージョンによって使える引数が異なる。実務コードでは、プロジェクトの対応Pythonバージョンを確認してから`kw_only`、`slots`、`weakref_slot`、`field(doc=...)`などを使う。

## 次に学ぶべき概念

- 型アノテーションと`typing`
- `ClassVar`とインスタンス変数
- `__post_init__()`による初期化後処理
- `field(default_factory=...)`
- 可変オブジェクトとデフォルト値
- `frozen=True`とハッシュ可能性
- `asdict()`とシリアライズ
- JSON保存と`json`モジュール
- 設定ファイルの読み込み
- PydanticやJSON Schemaによる入力検証
- `attrs`とdataclassの違い
- `slots=True`とメモリ使用量

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[datasetとdataloader]]
- [[dictの基礎]]
- [[for文の基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- dataclassの使い方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/dataclassの使い方.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`dataclasses` - Data Classes." Python 3.14.4 documentation. https://docs.python.org/3/library/dataclasses.html

[2] Eric V. Smith. "PEP 557 - Data Classes." Python Enhancement Proposals. https://peps.python.org/pep-0557/

[3] Ryan Gonzalez, Philip House, Ivan Levkivskyi, Lisa Roach. "PEP 526 - Syntax for Variable Annotations." Python Enhancement Proposals. https://peps.python.org/pep-0526/

[4] Python Software Foundation. "`dataclasses` --- データクラス." Python 3.14.4 ドキュメント日本語訳. https://docs.python.org/ja/3/library/dataclasses.html

[5] Python Software Foundation. "`typing` - Support for type hints." Python 3.14.4 documentation. https://docs.python.org/3/library/typing.html

[6] Python Software Foundation. "What’s New In Python 3.10 - dataclasses." Python 3.14.4 documentation. https://docs.python.org/3/whatsnew/3.10.html#dataclasses

[7] Python Software Foundation. "What’s New In Python 3.11 - dataclasses." Python 3.14.4 documentation. https://docs.python.org/3/whatsnew/3.11.html#dataclasses

[8] Python Software Foundation. "What’s New In Python 3.14 - dataclasses." Python 3.14.4 documentation. https://docs.python.org/3/whatsnew/3.14.html#dataclasses

[9] Erik De Bonte, Eric Traut. "PEP 681 - Data Class Transforms." Python Enhancement Proposals. https://peps.python.org/pep-0681/

## 更新ログ

- 2026-04-30: 初稿作成。Python公式ドキュメント、PEP 557、PEP 526、PEP 681、Python公式日本語ドキュメント、Python 3.10/3.11/3.14のWhat's Newを確認し、dataclassの基本、設定・レコード管理での使い方、注意点、既存ノートリンク、MOC更新候補を整理した。
