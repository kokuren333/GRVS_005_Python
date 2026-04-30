---
title: "databaseの基礎"
description: "SQLite、SQL、テーブル、CRUD、SQLAlchemyの入口を、Python学習者向けに整理する。"
aliases:
  - "database"
  - "SQLの基礎"
  - "SQLiteの基礎"
  - "SQLAlchemyの入口"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/database
research_question: "SQLite、SQL、テーブル、CRUD、SQLAlchemyを、Pythonでデータを保存・検索する入口としてどう整理すればよいか。"
source_policy: "SQL標準、Coddの関係モデル論文、SQLite公式、Python公式sqlite3、PEP 249、SQLAlchemy公式を優先し、日本語確認にはPython公式日本語版を用いる。"
created: "2026-04-30"
updated: "2026-04-30"
---

# databaseの基礎

## このノートの問い

Pythonで小さなアプリやデータ処理を作るとき、いつCSVやJSONではなくdatabaseを使うべきか。SQLite、SQL、テーブル、CRUD、SQLAlchemyを、最初にどの順番で理解すればよいかを整理する。

ここでの対象は、データベース理論を深く学ぶ前の入口である。まず「表としてデータを設計し、SQLで必要な行を追加・取得・更新・削除し、Pythonから安全に実行する」状態を目指す。

## 先に要点

- databaseは、データを後から検索・更新・整合性確認しやすい形で保存する仕組みである。関係データベースでは、データを関係、実用上はテーブルに近い形で扱う考え方が基礎になる[1]。
- SQLはデータ構造の定義と、その構造に保存されたデータ操作を扱う言語として標準化されている[2]。ただし、SQLite、PostgreSQL、MySQLなどの実装ごとに方言や機能差がある。
- SQLiteはサーバープロセスを別に立てず、アプリのプロセスがデータベースファイルを直接読み書きする軽量なデータベースである[3]。Python学習では、ローカル保存・小規模アプリ・試作に向く。
- テーブルは列の名前・型・制約を持つ。SQLiteの`CREATE TABLE`では、列、宣言型、デフォルト値、`PRIMARY KEY`、`UNIQUE`、`NOT NULL`、`CHECK`、`FOREIGN KEY`などを定義できる[4]。
- CRUDは、Create、Read、Update、Deleteの略で、SQLでは主に`INSERT`、`SELECT`、`UPDATE`、`DELETE`に対応する。
- Python標準ライブラリの`sqlite3`は、SQLiteにアクセスするDB-API 2.0準拠のインターフェースである[6][7]。まずは`sqlite3`でSQLそのものを見てから、必要に応じてSQLAlchemyへ進むと理解しやすい。
- SQLAlchemyはPythonのSQL toolkit兼ORMで、SQLをPythonオブジェクトや式として扱う入口を提供する[8]。ただし、SQLAlchemyを使ってもSQL・テーブル設計・トランザクションの理解は消えない。

## 背景

CSVやJSONは「ファイルとして保存して読み返す」には便利だが、複数条件で検索する、同じIDを重複させない、注文と顧客のような関連を保つ、途中で失敗した更新を取り消す、という用途では扱いが難しくなる。databaseはこの問題を、データ構造、問い合わせ言語、制約、トランザクションで解く。

関係データベースの歴史的な基礎は、Coddが1970年に示した関係モデルにある。そこでは、利用者やアプリケーションが内部の保存方法に依存しすぎないよう、データを関係として扱う考え方が示された[1]。実務上は、この考え方をテーブル、行、列、キー、結合として学び始めるとよい。

Python学習で最初に扱うdatabaseとしてSQLiteがよく使われるのは、インストールやサーバー起動がほぼ不要で、1つのファイルにデータを保存できるためである[3][6]。一方で、同時書き込みが多いWebサービスや大規模運用では、PostgreSQLなどのサーバー型DBMSを検討することになる。

## 基本概念

### databaseとDBMS

databaseは保存されたデータのまとまり、DBMSはそれを管理するソフトウェアである。SQLite、PostgreSQL、MySQLなどはDBMSであり、それぞれSQLを受け付けてデータを保存・検索する。ただし、SQL標準があっても、実装ごとの型、制約、日付処理、JSON機能、トランザクション挙動は違う[2][4]。

### テーブル、行、列

テーブルは、同じ種類のデータを行と列で表す構造である。たとえば学習メモを保存するなら、`notes`テーブルに`id`、`title`、`body`、`created_at`のような列を置く。

```sql
CREATE TABLE notes (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    body TEXT,
    created_at TEXT NOT NULL
);
```

SQLiteでは、通常のSQLデータベースと比べて型の扱いが柔軟で、列の宣言型は主に型アフィニティを決めるために使われる[4]。そのため、SQLiteで動いたからといって、他のDBMSでも同じ型設計でよいとは限らない。

### 主キーと外部キー

主キーは、各行を一意に識別するための列または列の組み合わせである。`id INTEGER PRIMARY KEY`のように置くと、Python側では「どの1件を更新・削除するか」を明確にできる。

外部キーは、別テーブルの行を参照する制約である。たとえば`comments.note_id`が`notes.id`を参照する設計にすると、「存在しないnoteにコメントがぶら下がる」ことを防ぎやすい。ただしSQLiteでは、外部キー制約の有効化に`PRAGMA foreign_keys = ON`が必要で、デフォルト挙動に依存しないほうがよい[9]。

### CRUD

CRUDは、アプリが永続データに対して行う基本操作をまとめた言葉である。

| 操作 | 意味 | SQLの代表例 |
|---|---|---|
| Create | 新規作成 | `INSERT INTO ... VALUES ...` |
| Read | 読み取り | `SELECT ... FROM ... WHERE ...` |
| Update | 更新 | `UPDATE ... SET ... WHERE ...` |
| Delete | 削除 | `DELETE FROM ... WHERE ...` |

更新と削除では、`WHERE`を書き忘れると全行が対象になる。初学段階では、`UPDATE`と`DELETE`を実行する前に、同じ`WHERE`条件で`SELECT`して対象行を確認する習慣を付けるとよい。

### トランザクション

トランザクションは、複数の操作を「まとまり」として扱う仕組みである。SQLiteでは、データベースにアクセスするSQL文は明示・暗黙のトランザクション内で実行され、`BEGIN`、`COMMIT`、`ROLLBACK`で制御できる[5]。Pythonから扱うときも、「保存するならcommit、失敗したらrollback」という考え方が基本になる[6][7]。

## 主要論点

### 1. SQLiteは最初のdatabase学習に向くが、万能ではない

SQLiteはサーバー不要で、データベースファイルを直接読み書きする[3]。この特徴は、ローカルツール、個人用アプリ、テスト、学習、プロトタイプでは大きな利点になる。

一方で、ユーザー数が多いWebサービス、複数プロセスからの高頻度書き込み、厳密な権限管理、運用監視、バックアップ、レプリケーションが必要な場面では、サーバー型DBMSのほうが適する場合が多い。SQLiteを「小さいから低機能」と見るのではなく、「組み込み・ローカル・単一ファイルに強いDBMS」と見るのがよい。

### 2. SQLを飛ばしてORMだけ学ぶと、エラーの意味が読みにくくなる

SQLAlchemyのORMは、Pythonクラスとテーブルを対応させ、Pythonオブジェクトを追加・取得・更新・削除できるようにする[8]。便利だが、裏ではSQLが発行されている。`SELECT`、`JOIN`、`WHERE`、`INSERT`、`UPDATE`、`DELETE`、主キー、外部キー、トランザクションを知らないまま使うと、意図しない大量取得、N+1問題、制約違反、commit漏れの原因を追いにくい。

したがって入口としては、次の順番が扱いやすい。

1. SQLite CLIまたはPythonの`sqlite3`でSQLを直接書く。
2. `CREATE TABLE`とCRUDを小さく練習する。
3. `commit`、`rollback`、制約違反を体験する。
4. SQLAlchemy CoreまたはORMで同じ処理を書き直す。
5. 発行されるSQLとPythonコードの対応を見る。

### 3. Pythonではプレースホルダを使い、文字列連結でSQLを作らない

PythonのDB-API 2.0では、`execute(operation, parameters)`のようにSQL文とパラメータを分けて渡す設計が定義されている[7]。`sqlite3`でも、値は`?`などのプレースホルダで渡す[6]。

```python
import sqlite3

with sqlite3.connect("notes.db") as con:
    con.execute(
        "INSERT INTO notes (title, body, created_at) VALUES (?, ?, ?)",
        ("databaseの基礎", "SQLiteを試す", "2026-04-30"),
    )
```

ユーザー入力を文字列連結でSQLに埋め込むと、SQLインジェクションや引用符の壊れたSQLの原因になる。値はプレースホルダへ渡し、テーブル名や列名のような識別子を動的に変える必要がある場合は、許可リストで選ぶ設計にする。

### 4. `sqlite3`の最小CRUD

```python
import sqlite3

with sqlite3.connect("notes.db") as con:
    con.execute("""
        CREATE TABLE IF NOT EXISTS notes (
            id INTEGER PRIMARY KEY,
            title TEXT NOT NULL,
            body TEXT,
            created_at TEXT NOT NULL
        )
    """)

    # Create
    con.execute(
        "INSERT INTO notes (title, body, created_at) VALUES (?, ?, ?)",
        ("SQLメモ", "SELECTとWHEREを練習する", "2026-04-30"),
    )

    # Read
    rows = con.execute(
        "SELECT id, title, body FROM notes WHERE title LIKE ?",
        ("%SQL%",),
    ).fetchall()

    # Update
    con.execute(
        "UPDATE notes SET body = ? WHERE id = ?",
        ("SELECT, WHERE, ORDER BYを練習する", rows[0][0]),
    )

    # Delete
    con.execute("DELETE FROM notes WHERE id = ?", (rows[0][0],))
```

`with sqlite3.connect(...) as con:`を使うと、ブロックを正常終了したときにcommitされ、例外が起きたときはrollbackされる挙動を利用できる[6]。ただし、接続のライフサイクル、autocommit、Pythonバージョン差は公式ドキュメントで確認する。

### 5. SQLAlchemyの入口

SQLAlchemyには、SQL式とテーブル定義を扱うCoreと、Pythonクラスをテーブルに対応させるORMがある。SQLAlchemy 2.0系の公式チュートリアルは、CoreとORMを統合的に学ぶ構成で、`Engine`、`Connection`、`Session`、`select()`、メタデータ、ORMのデータ操作を順に扱う[8]。

ORMの雰囲気は次のようになる。

```python
from sqlalchemy import create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column

class Base(DeclarativeBase):
    pass

class Note(Base):
    __tablename__ = "notes"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]
    body: Mapped[str | None]

engine = create_engine("sqlite:///notes.db")
Base.metadata.create_all(engine)

with Session(engine) as session:
    session.add(Note(title="SQLAlchemyメモ", body="ORMの入口"))
    session.commit()

    stmt = select(Note).where(Note.title.like("%SQLAlchemy%"))
    notes = session.scalars(stmt).all()
```

SQLAlchemyを使う利点は、SQL文を文字列だけで組み立てる量を減らし、Pythonの型・クラス・式としてデータ操作を表現しやすくなる点である[8]。ただしSQLiteをバックエンドにする場合は、外部キー制約や日付時刻型、トランザクション挙動など、SQLite方言固有の注意点も公式のSQLite dialectドキュメントで確認する[9]。

## 信頼できるソースの読み方

この分野では、信頼ソースを役割ごとに分けると読みやすい。

- 理論の根：関係モデルはCoddの原論文を参照する。現代の実装詳細をそこから直接導くのではなく、「なぜテーブル、キー、関係を考えるのか」の背景として読む[1]。
- SQL仕様：SQL標準はISO/IEC 9075シリーズを確認する。実装の書き方を調べる資料というより、「SQLは標準化されたデータベース言語である」ことと範囲を確認する資料である[2]。
- SQLiteの実装：SQLite公式ドキュメントを優先する。`CREATE TABLE`、型、トランザクション、外部キー、PRAGMAなどは、ブログより公式を読む[3][4][5]。
- Python接続：Python公式`sqlite3`とPEP 249を読む。`Connection`、`Cursor`、`execute`、`commit`、`rollback`、プレースホルダ、例外階層はここが一次情報になる[6][7]。
- SQLAlchemy：SQLAlchemy公式の現行2.0系ドキュメントを読む。古い記事では1.xスタイルの`Query`中心で説明されていることがあるため、2.0系の`select()`中心の書き方と区別する[8]。

## 日本語ソースで確認した点

日本語では、Python公式日本語版の`sqlite3`ドキュメントを確認した。そこでも、SQLiteが軽量なディスク上のデータベースを提供し、別サーバープロセスなしにSQLでアクセスできること、`sqlite3`がDB-API 2.0準拠のSQLインターフェースであること、チュートリアル・リファレンス・ハウツー・トランザクション制御の説明があることを確認した[10]。

SQLite本体とSQLAlchemyについては、公式の日本語一次資料が中心的には見つからなかったため、英語公式ドキュメントを主根拠にした。日本語の個人ブログや翻訳記事は学習補助には使えるが、バージョン差が出やすいので、実装時はSQLite公式とSQLAlchemy公式に戻って確認する。

## 限界と未解決問題

このノートは入口なので、正規化、インデックス設計、クエリ最適化、JOINの詳細、トランザクション分離レベル、マイグレーション、SQLAlchemyのリレーション設定、Alembic、PostgreSQL運用までは深く扱っていない。

また、SQLiteは学習と小規模用途に便利だが、全ての本番用途に向くわけではない。特に複数ユーザーが同時に大量更新するWebアプリでは、SQLiteで始めても、要件に応じてPostgreSQLなどへ移行する判断が必要になる。

## 次に学ぶべき概念

- `SELECT`、`WHERE`、`ORDER BY`、`LIMIT`
- `INSERT`、`UPDATE`、`DELETE`
- `PRIMARY KEY`と`FOREIGN KEY`
- `NULL`と`NOT NULL`
- `UNIQUE`制約と`CHECK`制約
- `JOIN`
- インデックス
- トランザクション、`COMMIT`、`ROLLBACK`
- SQLインジェクションとプレースホルダ
- SQLAlchemy CoreとORM
- `Session`のライフサイクル
- Alembicによるマイグレーション

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- databaseの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/databaseの基礎.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] E. F. Codd. "A Relational Model of Data for Large Shared Data Banks." Communications of the ACM, 13(6), 377-387, 1970. DOI: https://doi.org/10.1145/362384.362685

[2] ISO. "ISO/IEC 9075-1:2023 Information technology - Database languages SQL - Part 1: Framework (SQL/Framework)." https://www.iso.org/standard/76583.html ; "ISO/IEC 9075-2:2023 Information technology - Database languages SQL - Part 2: Foundation (SQL/Foundation)." https://www.iso.org/standard/76584.html

[3] SQLite. "SQLite Is Serverless." https://www.sqlite.org/serverless.html ; "Zero-Configuration." https://sqlite.org/zeroconf.html

[4] SQLite. "CREATE TABLE." https://www.sqlite.org/lang_createtable.html ; "Datatypes In SQLite." https://www.sqlite.org/datatype3.html

[5] SQLite. "Transaction." https://www.sqlite.org/lang_transaction.html

[6] Python Software Foundation. "`sqlite3` - DB-API 2.0 interface for SQLite databases." Python documentation. https://docs.python.org/3/library/sqlite3.html

[7] Marc-Andre Lemburg. "PEP 249 - Python Database API Specification v2.0." Python Enhancement Proposals. https://peps.python.org/pep-0249/

[8] SQLAlchemy. "SQLAlchemy Unified Tutorial." SQLAlchemy 2.0 Documentation. https://docs.sqlalchemy.org/20/tutorial/index.html

[9] SQLAlchemy. "SQLite." SQLAlchemy 2.0 Documentation. https://docs.sqlalchemy.org/20/dialects/sqlite.html

[10] Python Software Foundation. "`sqlite3` --- SQLite データベース用の DB-API 2.0 インターフェース." Python 3.13 日本語ドキュメント. https://docs.python.org/ja/3.13/library/sqlite3.html

## 更新ログ

- 2026-04-30: 初版作成。SQLite、SQL、テーブル、CRUD、`sqlite3`、SQLAlchemyの入口、信頼ソース、日本語ソース確認、関連ノート、MOC更新候補を整理。
