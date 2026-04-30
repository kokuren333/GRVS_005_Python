---
title: "FastAPIの基礎"
description: "FastAPIでローカルAPIを作るときのルーティング、request/response、Pydantic、OpenAPIドキュメント生成の基礎を整理する。"
aliases:
  - "FastAPI入門"
  - "FastAPI基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/Web_API
research_question: "FastAPIでローカルAPIを作るとき、ルーティング、request/response、Pydantic、ドキュメント生成をどの順番で理解すればよいか。"
source_policy: "FastAPI固有の挙動はFastAPI公式ドキュメントを最優先し、データ検証はPydantic公式、API記述仕様はOpenAPI Specification、HTTP用語の日本語確認はMDN日本語版を補助資料として扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# FastAPIの基礎

## このノートの問い

FastAPIで小さなローカルAPIを作るとき、`@app.get()` や `@app.post()` のルーティング、リクエストとレスポンス、Pydanticモデルによる検証、`/docs` や `/openapi.json` によるドキュメント生成を、どうつなげて理解すればよいか。

## 先に要点

- FastAPIアプリは、`app = FastAPI()` でアプリ本体を作り、`@app.get("/")` のようなデコレータで「HTTPメソッド + パス」とPython関数を対応させる。FastAPI公式はこの組み合わせを path operation として説明している[1]。
- ローカル開発では `fastapi dev` または `uvicorn main:app --reload` のようにASGIサーバーでアプリを起動し、標準的には `http://127.0.0.1:8000`、対話的ドキュメントは `/docs`、代替ドキュメントは `/redoc` で確認する[1]。
- パスに書いた `{item_id}` と関数引数 `item_id` が対応し、`item_id: int` のように型を付けると、FastAPIは文字列として届いたURL部分を `int` に変換し、変換できなければ検証エラーを返す[2]。
- JSONのリクエストボディを受け取るには、Pydanticの `BaseModel` を継承したクラスを作り、それを関数引数の型として使う。FastAPIはボディをJSONとして読み、型変換、検証、エラー応答、OpenAPIスキーマ生成まで行う[3]。
- レスポンスは、戻り値の型アノテーションまたは `response_model=` で形を宣言できる。FastAPIは返却データを検証、シリアライズし、宣言したモデルに合わせて出力を制限・フィルタリングする[4]。
- FastAPIの自動ドキュメントは、Python型ヒントとPydanticモデルから生成されるJSON SchemaをOpenAPIスキーマへ組み込み、それをSwagger UIやReDocが表示する仕組みである[1][3][6]。

## 背景

PythonでAPIを「使う」側では、`requests` でURLへリクエストを送り、JSONレスポンスを読む。一方、FastAPIはAPIを「作る」側のフレームワークであり、URL、HTTPメソッド、入力データ、出力データの形をPythonコードで宣言する。API利用側の基礎は [[APIを使う]] と [[requestsの基礎]]、JSONの読み書きは [[JSONの扱い]]、型ヒントの前提は [[Pythonの型]] と合わせて読むと理解しやすい。

FastAPIの特徴は、Pythonの型アノテーションを単なる説明ではなく、リクエスト解析、バリデーション、レスポンス整形、OpenAPIドキュメント生成の材料として使う点にある[1][3]。そのため、FastAPIを学ぶときは「ルートを書く」「関数を書く」だけでなく、「どの入力をどこから受け取り、どの型に変換し、どの形で返すか」をセットで見る必要がある。

## 基本概念

### ルーティングとpath operation

FastAPIでは、次のようなコードでルートを作る。

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

`"/"` はパス、`get` はHTTPメソッド、`root` はそのパスとメソッドに対応するPython関数である。FastAPI公式は、パスとHTTPメソッドの組み合わせを path operation と呼ぶ[1]。HTTP APIでは、通常 `GET` は読み取り、`POST` は作成、`PUT` は更新、`DELETE` は削除に対応させることが多いが、最終的な意味はAPI設計で決まる[1][9]。

パスパラメータは次のように書く。

```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

`/items/3` にアクセスすると、URL中の `"3"` が関数引数 `item_id` に渡される。`item_id: int` と宣言しているため、FastAPIは値を整数へ変換し、`/items/foo` のように整数へ変換できない値なら、どの場所のどの値が不正かを示すエラーを返す[2]。

### request: パス、クエリ、ボディ

FastAPIの関数引数は、どこから値を取るかが型と宣言位置で決まる。FastAPI公式は、パス内に同名で宣言された引数はパスパラメータ、`int` や `str` など単純型の引数はクエリパラメータ、Pydanticモデル型の引数はリクエストボディとして解釈されると説明している[3]。

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    description: str | None = None

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item, q: str | None = None):
    result = {"item_id": item_id, **item.model_dump()}
    if q:
        result["q"] = q
    return result
```

この例では、`item_id` は `/items/123` のようなURLパスから、`q` は `/items/123?q=test` のようなクエリ文字列から、`item` はJSONボディから来る。APIを設計するときは、識別子はパス、検索や絞り込み条件はクエリ、作成・更新したい構造化データはボディに置くと読みやすい。

### Pydanticモデル

Pydanticモデルは、Pythonの型ヒントを使って入力データの構造を宣言する仕組みである。Pydantic公式は、`BaseModel` を継承したクラスでフィールドを定義し、初期化時に解析と検証を行い、`model_dump()` で辞書にシリアライズできると説明している[5]。

```python
from pydantic import BaseModel, Field

class UserCreate(BaseModel):
    name: str = Field(min_length=1)
    age: int | None = Field(default=None, ge=0)
```

Pydanticは入力を宣言型に合わせるため、場合によっては文字列 `"123"` を整数 `123` に変換する。これは便利だが、常に厳密な型一致を保証するという意味ではない。必要ならPydanticのstrict modeや追加のフィールド制約を使う[5]。

### response: 戻り値とresponse_model

FastAPIでは、関数の戻り値をそのままJSONレスポンスにできる。ただし、外部へ返すデータの形を明確にしたい場合は、戻り値の型アノテーションまたは `response_model=` を使う。

```python
class ItemOut(BaseModel):
    id: int
    name: str
    price: float

@app.get("/items/{item_id}", response_model=ItemOut)
async def get_item(item_id: int):
    return {
        "id": item_id,
        "name": "Notebook",
        "price": 1200.0,
        "internal_note": "not exposed",
    }
```

`response_model` を指定すると、FastAPIはレスポンスのドキュメント化、検証、シリアライズ、フィルタリングにそのモデルを使う[4]。これは、データベース内部のフィールドや管理用メモなど、クライアントに出すべきでない値を誤って返すリスクを下げるうえで重要である[4]。

### ローカルAPIとドキュメント生成

FastAPI公式の最初のステップでは、アプリを起動するとローカルURL `http://127.0.0.1:8000` でAPIを確認でき、`/docs` でSwagger UI、`/redoc` でReDocによる自動生成ドキュメントを確認できると説明している[1]。

```bash
fastapi dev main.py
```

また、`/openapi.json` ではAPI全体のOpenAPIスキーマをJSONとして取得できる[1]。OpenAPI Specificationは、HTTP APIの能力を、人間と機械がソースコードなしで理解できるようにする標準的なインターフェース記述である[7]。FastAPIは、ルート、パラメータ、リクエストボディ、レスポンスモデル、Pydantic由来のJSON Schemaをまとめて、このOpenAPIスキーマを生成する[1][3][6]。

## 主要論点

### 1. FastAPIは「関数をHTTPに公開する」だけではない

FastAPIの最小例は短いが、実際には次の対応関係を同時に宣言している。

| FastAPIコード | API上の意味 |
|---|---|
| `@app.get("/items/{item_id}")` | `GET /items/{item_id}` という操作 |
| `item_id: int` | パスパラメータを整数として受け取る |
| `q: str | None = None` | 任意のクエリパラメータ |
| `item: Item` | JSONボディを `Item` として検証 |
| `response_model=ItemOut` | レスポンスの公開形 |

この対応を意識すると、コード、API仕様、ドキュメントが同じ情報源から生成されることが分かる。

### 2. Pydanticは「入力の形」と「出力の形」を分けて使う

初心者は `Item` というモデルを1つだけ作りがちだが、実務では入力用と出力用を分けることが多い。たとえば作成時には `id` を受け取らず、レスポンスでは `id` を返す。パスワードのように入力では受け取るがレスポンスでは返さないフィールドもある。FastAPIの `response_model` は、返すデータの公開形を制限・フィルタリングするためにも使われる[4]。

### 3. 自動ドキュメントは「おまけ」ではなく設計確認ツール

`/docs` は単なる見栄えのよい説明ページではない。FastAPIが生成したOpenAPIスキーマをもとに、どのパスにどのメソッドがあり、どのパラメータやJSONボディを受け取り、どのレスポンスを返すかを表示する[1][7]。したがって、`/docs` で期待と違う表示になっている場合、コード側の型、デフォルト値、`response_model`、ステータスコード設計のどこかが曖昧である可能性が高い。

### 4. GETのボディは避ける

FastAPIは技術的にはGETリクエストのボディをサポートするが、公式ドキュメントは、GETでボディを送ることは仕様上未定義であり推奨されず、Swagger UIにも表示されず、途中のプロキシが対応しない可能性があると説明している[3]。検索条件が軽いならクエリパラメータ、複雑な検索条件をJSONで送るならPOSTの検索エンドポイントなど、クライアントや中継機器が扱いやすい設計にする。

### 5. ローカルAPIでもHTTP APIとして扱う

`127.0.0.1` で動いていても、FastAPIアプリはHTTP APIである。HTTPメソッド、ステータスコード、JSON、Content-Type、OpenAPIといった前提は外部公開APIと同じである。ローカル開発では `/docs` で手動確認し、必要に応じて `requests` やテストクライアントで呼び出すと、APIを使う側と作る側の理解がつながる。

## 信頼できるソースの読み方

FastAPI固有の書き方、たとえば `@app.get()`、path operation、`response_model`、`/docs`、`/openapi.json` はFastAPI公式ドキュメントを一次資料として読むのがよい[1][2][3][4]。FastAPIは更新が速いフレームワークなので、ブログ記事より公式ドキュメントの現在の記法を優先する。

Pydanticについては、FastAPIの説明だけでなくPydantic公式を確認する。特に、`BaseModel`、`model_dump()`、データ変換、strict mode、JSON Schema生成はPydantic側の責務である[5][6]。

OpenAPIについてはOpenAPI Specificationが一次資料である。FastAPIの「自動ドキュメント」は、最終的にはOpenAPIスキーマをUIで表示しているため、`paths`、Operation Object、request body、responses、schemaといった用語はOpenAPI仕様で確認する[7]。HTTPメソッドの一般的な意味を日本語で確認したい場合は、MDN日本語版が実務向けの補助資料として使いやすい[9]。

ルーティングの低レベルな背景を深掘りする場合は、FastAPIの土台であるStarletteのRoutingドキュメントも補助資料になる。Starlette側では、ルーティングテーブル、エンドポイント関数、パスパラメータの考え方がよりフレームワーク内部に近い形で説明されている[8]。

## 日本語ソースで確認した点

FastAPI公式サイトには日本語ページがあり、「最初のステップ」「パスパラメータ」「リクエストボディ」「レスポンスモデル」などを日本語で確認できる。ただし各ページには、AIと人間による翻訳であり、原文の意図を取り違えている可能性があるという注意が表示されている。そのため、本ノートでは日本語ページで用語と説明の流れを確認し、仕様判断は英語の公式ドキュメントやOpenAPI/Pydantic公式と照合する扱いにした[1][2][3][4]。

HTTPメソッドの一般説明はMDN Web Docs日本語版でも確認した。MDNはHTTP仕様そのものではないが、初学者向けに `GET`、`POST` などの意味を確認する補助資料として有用である[9]。

## 限界と未解決問題

- このノートはFastAPIの基礎に絞っており、依存関係注入、認証、ミドルウェア、CORS、非同期処理、データベース接続、テスト、デプロイは詳しく扱っていない。
- Pydantic v1とv2ではメソッド名や挙動に違いがある。本ノートはPydantic v2系の `model_dump()` などを前提にしている[5]。
- OpenAPIの細かい仕様、たとえばコンポーネント再利用、認証スキーム、複数レスポンス、エラー形式、クライアント生成は別ノートに分ける方がよい。
- FastAPIの開発コマンドは環境によって `fastapi dev main.py`、`uvicorn main:app --reload`、プロジェクト設定付きの起動などがあり得る。公式が示す概念は同じだが、手元の環境ではインストール済みパッケージとコマンドを確認する必要がある[1]。

## 次に学ぶべき概念

- HTTPメソッドとステータスコード
- JSON Schema
- OpenAPI Specification
- PydanticのFieldとバリデーション
- Pydantic v1/v2の違い
- FastAPIの依存関係注入
- FastAPIの例外処理とHTTPException
- FastAPIのテストクライアント
- CORSとミドルウェア
- ASGIとUvicorn
- 認証とOAuth2
- データベース接続とSQLModel/SQLAlchemy

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[SeleniumとPlaywright]]
- [[asyncの基礎]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- FastAPIの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/FastAPIの基礎.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] FastAPI. "First Steps / 最初のステップ." Official documentation. https://fastapi.tiangolo.com/tutorial/first-steps/ / https://fastapi.tiangolo.com/ja/tutorial/first-steps/

[2] FastAPI. "Path Parameters / パスパラメータ." Official documentation. https://fastapi.tiangolo.com/tutorial/path-params/ / https://fastapi.tiangolo.com/ja/tutorial/path-params/

[3] FastAPI. "Request Body / リクエストボディ." Official documentation. https://fastapi.tiangolo.com/tutorial/body/ / https://fastapi.tiangolo.com/ja/tutorial/body/

[4] FastAPI. "Response Model - Return Type / レスポンスモデル - 戻り値の型." Official documentation. https://fastapi.tiangolo.com/tutorial/response-model/ / https://fastapi.tiangolo.com/ja/tutorial/response-model/

[5] Pydantic. "Models." Official documentation. https://docs.pydantic.dev/latest/concepts/models/

[6] Pydantic. "JSON Schema." Official documentation. https://docs.pydantic.dev/latest/concepts/json_schema/

[7] OpenAPI Initiative. "OpenAPI Specification v3.1.0." Official specification. https://spec.openapis.org/oas/v3.1.0.html

[8] Starlette. "Routing." Official documentation. https://www.starlette.io/routing/

[9] MDN Web Docs. "HTTP リクエストメソッド." https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Methods

## 更新ログ

- 2026-04-30: 初版作成。FastAPI公式、Pydantic公式、OpenAPI仕様、Starlette公式、MDN日本語版を確認し、ルーティング、request/response、Pydantic、ローカルAPI、ドキュメント生成を整理した。
