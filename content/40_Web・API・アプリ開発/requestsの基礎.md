---
title: "requestsの基礎"
description: "PythonのrequestsでHTTP GET/POST、params、headers、status_code、JSONレスポンスを扱う基本を整理する。"
aliases:
  - "Python requests"
  - "requests入門"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "HTTP GET/POST、params、headers、status_code、jsonレスポンスをrequestsでどう扱えばよいか。"
source_policy: "Requests公式ドキュメント、HTTP SemanticsのRFC 9110、Python公式jsonドキュメントを一次資料として優先し、日本語確認はMDN日本語版、Python公式日本語ドキュメント、requests-docs-jaで補助した。"
created: "2026-04-30"
updated: "2026-04-30"
---

# requestsの基礎

## このノートの問い

PythonでWeb APIやWebページへHTTPリクエストを送るとき、`requests`を使って`GET`/`POST`、URLクエリの`params`、HTTPヘッダーの`headers`、レスポンスの`status_code`、JSONレスポンスをどう扱えばよいか。ここでは「最初に安全に書ける最小パターン」を中心に整理する。

## 先に要点

- `requests.get(url)`はHTTP `GET`を送り、`requests.post(url, ...)`はHTTP `POST`を送る。Requests公式は、戻り値を`Response`オブジェクトとして扱い、本文・ヘッダー・ステータスコードなどをそこから読む設計になっている[1]。
- `GET`は指定リソースの表現を取得するメソッドで、標準仕様上は安全かつべき等とされる。一方、`POST`はリクエスト内容に基づくリソース固有の処理を依頼するメソッドで、一般に副作用を持ちうる[3]。
- URLの`?key=value`部分は、手で文字列連結せず、`requests.get(url, params={"q": "python"})`のように`params`へ辞書を渡すとエンコードを任せられる[1]。
- リクエストヘッダーは`headers={"User-Agent": "...", "Accept": "application/json"}`のように辞書で渡せる。ただし認証や`Content-Length`など一部ヘッダーは、Requests側のより具体的な設定に上書きされることがある[1]。
- HTTPの成功・失敗はまず`status_code`または`raise_for_status()`で確認する。Requests公式は、`r.json()`が成功してもHTTPリクエスト成功を意味しないと明記している[1]。
- JSONレスポンスは`r.json()`でPythonオブジェクトへ変換できるが、本文が空、または不正なJSONなら`requests.exceptions.JSONDecodeError`が起きる[1]。
- 外部通信では`timeout`を明示する。Requests公式は、タイムアウトを指定しない場合、明示的な時間制限なしに待ち続ける可能性があると説明している[2]。

## 背景

Pythonの標準ライブラリにもHTTP通信の道具はあるが、`requests`は「人間にとって読みやすいHTTP」を目指したサードパーティライブラリとして広く使われている。基本形は短い。

```python
import requests

r = requests.get("https://api.example.com/items", timeout=10)
print(r.status_code)
print(r.text)
```

ここで`r`はレスポンスそのものではなく、Requestsの`Response`オブジェクトである。`r.status_code`でHTTPステータスコード、`r.headers`でレスポンスヘッダー、`r.text`でテキスト本文、`r.json()`でJSONとして解釈したPythonオブジェクトを取り出す[1]。

`requests`を使うときの理解は、Python文法だけでは足りない。`GET`と`POST`の意味、クエリ文字列、ヘッダー、ステータスコード、JSONというHTTP側の概念を、Pythonの`dict`、例外処理、JSON変換と接続して読む必要がある。

## 基本概念

### GET

`GET`は、対象リソースの現在の表現を取得するためのHTTPメソッドである[3]。APIで「一覧を取得する」「IDを指定して1件読む」「検索条件に合う結果を読む」場合は、多くの場合`GET`が使われる。

```python
import requests

url = "https://api.example.com/items"
r = requests.get(url, timeout=10)

r.raise_for_status()
print(r.text)
```

`GET`で検索条件を送るときは、URLに直接`?q=python&limit=10`と書くより、`params`を使う。

```python
params = {"q": "python requests", "limit": 10}
r = requests.get("https://api.example.com/search", params=params, timeout=10)

print(r.url)  # エンコード後のURLを確認できる
```

Requests公式は、`params`に文字列の辞書を渡すとURLのクエリ文字列として組み立てられ、`None`の値はクエリへ追加されないと説明している[1]。

### POST

`POST`は、リクエスト内容に対して対象リソース固有の処理を実行させるHTTPメソッドである[3]。MDN日本語版も、`POST`はサーバーにデータを送信し、リクエスト本文の型は`Content-Type`ヘッダーで示されると説明している[8]。

フォーム風のデータを送るなら`data=`を使う。

```python
payload = {"name": "Aki", "message": "hello"}
r = requests.post("https://api.example.com/contact", data=payload, timeout=10)
r.raise_for_status()
```

JSONを送るなら、`json=`を使うのが基本である。Requests公式は、辞書を`json=`へ渡すと自動的にJSONエンコードされ、JSON向けの送信として扱えると説明している[1]。

```python
payload = {"name": "Aki", "active": True}
r = requests.post("https://api.example.com/users", json=payload, timeout=10)
r.raise_for_status()
```

`data=json.dumps(payload)`のように自分で文字列化する方法もあるが、その場合は`Content-Type: application/json`が自動では付かない。単純なJSON送信では`json=`を優先すると、意図が読みやすい[1]。

### params

`params`は、URLのクエリ文字列を作るための引数である。HTTPでは、リクエスト対象に`?`で始まるクエリ成分を付けられ、識別情報や検索条件を`key=value`形式で渡す用途によく使われる[7]。

```python
r = requests.get(
    "https://api.example.com/books",
    params={"author": "夏目漱石", "limit": 5},
    timeout=10,
)
```

日本語や空白を含む値をURLへ直接連結すると、エンコード漏れや`&`、`?`の扱いで壊れやすい。`params`を使うと、RequestsにURLエンコードを任せられる[1]。

同じキーに複数の値を渡したい場合は、Requests公式の例のようにリストを値にできる[1]。

```python
params = {"tag": ["python", "web"]}
r = requests.get("https://api.example.com/articles", params=params, timeout=10)
```

### headers

HTTPヘッダーは、リクエストやレスポンスに付くメタデータである。たとえば`Accept`は受け取りたい表現形式、`User-Agent`はクライアント情報、`Authorization`は認証情報の送信に使われることが多い。

```python
headers = {
    "Accept": "application/json",
    "User-Agent": "my-study-script/0.1",
}

r = requests.get("https://api.example.com/items", headers=headers, timeout=10)
```

Requestsでは、リクエストに追加したいヘッダーを`headers`引数へ辞書で渡せる[1]。ただし、`Authorization`、`Proxy-Authorization`、`Content-Length`などは、`auth=`、プロキシ設定、本文サイズの自動計算など、より具体的な設定に上書きされる場合がある[1]。

レスポンスヘッダーは`r.headers`で読める。Requests公式は、レスポンスヘッダーの辞書がHTTPヘッダー用の特別な辞書であり、ヘッダー名は大文字小文字を区別せずアクセスできると説明している[1]。

```python
content_type = r.headers.get("Content-Type")
```

### status_code

`status_code`は、HTTPレスポンスの結果を表す3桁の数値である。RFC 9110は、ステータスコードを1xx情報、2xx成功、3xxリダイレクト、4xxクライアントエラー、5xxサーバーエラーの5分類として定義している[3]。MDN日本語版でも同じ分類が整理されている[9]。

```python
r = requests.get("https://api.example.com/items", timeout=10)

if r.status_code == 200:
    print("成功")
elif r.status_code == 404:
    print("見つからない")
else:
    print("その他:", r.status_code)
```

実務では、4xxや5xxをまとめて例外にしたいことが多い。その場合は`raise_for_status()`を使う。

```python
r = requests.get("https://api.example.com/items", timeout=10)
r.raise_for_status()
data = r.json()
```

Requests公式は、4xxまたは5xxのレスポンスに対して`raise_for_status()`を呼ぶと`HTTPError`を送出し、2xxなど成功レスポンスでは`None`を返す例を示している[1]。

### JSONレスポンス

APIがJSONを返す場合、`r.json()`でレスポンス本文をJSONとしてデコードし、Pythonの`dict`や`list`として扱える[1]。JSON objectはPythonの`dict`、JSON arrayはPythonの`list`に対応するため、読み方は[[JSONの扱い]]、[[dictの基礎]]、[[listの基礎]]とつながる[5][6]。

```python
r = requests.get("https://api.example.com/users/1", timeout=10)
r.raise_for_status()

data = r.json()
print(data["name"])
```

注意点は2つある。第一に、`r.json()`はJSONのデコードであり、HTTP成功判定ではない。エラーレスポンスの本文がJSONなら、`r.json()`は普通に成功することがある[1]。第二に、204 No Contentのように本文が空の場合や、本文が不正なJSONの場合、`requests.exceptions.JSONDecodeError`が起きる[1]。

```python
try:
    r = requests.get("https://api.example.com/users/1", timeout=10)
    r.raise_for_status()
    data = r.json()
except requests.exceptions.HTTPError as exc:
    print("HTTPエラー:", exc)
except requests.exceptions.JSONDecodeError as exc:
    print("JSONとして読めない:", exc)
```

例外処理の方針は[[exception処理]]と合わせて学ぶとよい。

## 主要論点

### 1. GETとPOSTは「書き方」ではなく意味で選ぶ

`GET`は取得、`POST`は送信という雑な理解でも入門段階では動くが、HTTP仕様ではもう少し意味がはっきりしている。RFC 9110は`GET`を対象リソースの現在の表現を転送するメソッド、`POST`をリクエスト内容に基づくリソース固有処理を行うメソッドとして定義している[3]。

そのため、検索や一覧取得は`GET + params`、新規作成・フォーム送信・JSON本文の送信は`POST + data/json`という整理が基本になる。ただし、実際のAPIでは設計者がエンドポイントごとに仕様を決めるため、最終的にはAPI公式ドキュメントに従う。

### 2. `params`はURL文字列連結の代替ではなく安全装置

URLクエリは単なる文字列に見えるが、空白、日本語、`&`、`=`、`?`を含む値を安全に扱うにはエンコードが必要である。`params`を使えば、辞書からクエリ文字列を組み立てる責務をRequestsに渡せる[1]。これはコードの読みやすさだけでなく、条件追加・削除時の事故を減らすためにも重要である。

### 3. `headers`はAPIとの契約を明示する場所

`Accept: application/json`は「JSONを受け取りたい」、`Content-Type: application/json`は「送っている本文はJSONである」という意味を持つ。`json=`を使うとJSON送信の処理をRequestsに任せやすいが、API仕様で特定ヘッダーが求められる場合は、公式ドキュメントの指定を確認する。

認証情報を`headers={"Authorization": "Bearer ..."}`で渡すAPIも多い。ただし、認証は漏洩リスクが高いため、ソースコードへトークンを直書きせず、環境変数や秘密情報管理の仕組みを使うべきである。

### 4. `status_code`確認とJSONデコードは別の工程

`200 OK`でも期待したデータ構造とは限らず、`404`や`500`でもエラー詳細がJSONで返ることがある。Requests公式は、`r.json()`の成功はレスポンス成功を意味しないため、`raise_for_status()`または期待する`status_code`を確認するよう説明している[1]。

初学者向けの基本形は次の順序である。

```python
r = requests.get(url, params=params, headers=headers, timeout=10)
r.raise_for_status()
data = r.json()
```

この順序なら、HTTPエラーとJSONデコードエラーを分けて考えやすい。

### 5. `timeout`を付けるのは基礎に含めてよい

`requests`の入門記事では省略されがちだが、外部通信では`timeout`を付ける習慣を最初から持つ方がよい。Requests公式は、明示的に指定しない限りリクエストはタイムアウトせず、プログラムが長時間停止する原因になりうると説明している[2]。

短い学習コードでも、次のように書いておくと実務に近い。

```python
r = requests.get("https://api.example.com/items", timeout=10)
```

## 信頼できるソースの読み方

このテーマの一次資料は3層に分けて読む。`requests`固有のAPI、つまり`get()`、`post()`、`params`、`headers`、`status_code`、`json()`、`raise_for_status()`、`timeout`はRequests公式ドキュメントを優先する[1][2]。

HTTPメソッド、ステータスコード、ヘッダーの意味はライブラリではなくHTTP仕様の問題なので、RFC 9110を標準として確認する[3]。MDNは仕様そのものではないが、HTTP概念を実務者向けに整理しており、日本語版もあるため、入門時の補助資料として有用である[7][8][9]。

JSONのPython側の変換は、Python公式`json`ドキュメントで確認する。`r.json()`はRequestsのメソッドだが、得られたデータはPythonの`dict`や`list`として扱うため、JSON objectとPython `dict`の対応を理解しておく必要がある[5][6]。

## 日本語ソースで確認した点

MDN日本語版で、`GET`は特定リソースの表現をリクエストするメソッドであり、データ取得だけに使うべきこと、`POST`はサーバーにデータを送信し、本文の型は`Content-Type`ヘッダーで示されることを確認した[7][8]。また、HTTPステータスコードが1xxから5xxまでの5分類で説明されていることも確認した[9]。

Python公式日本語ドキュメントでは、JSONが軽量なデータ交換形式であり、Pythonの`json`モジュールがJSONエンコード・デコードを提供すること、信頼できないJSON入力ではCPUやメモリ消費に注意すべきことを確認した[6]。

requests-docs-jaはRequests公式英語版の古い日本語翻訳として、用語確認の補助に使った。ただし、バージョンが古いため、仕様判断の根拠は最新のRequests公式英語ドキュメントを優先する[10][1]。

## 限界と未解決問題

- このノートは`requests`の基礎に絞っており、`Session`、Cookie、リダイレクト制御、ストリーミング、ファイルアップロード、プロキシ、証明書検証、リトライ設計は詳しく扱っていない。
- 認証は`Authorization`ヘッダーの考え方だけ触れた。Basic認証、Bearerトークン、OAuth、APIキー管理は別ノートに分けるべきである。
- APIレスポンスの型検証、ページネーション、レート制限、バックオフ、再試行、監査ログは、実務では重要だが入門範囲を超える。
- Webスクレイピングでは、利用規約、robots.txt、アクセス頻度、著作権、個人情報保護を別途確認する必要がある。このノートはHTTP通信のプログラミング基礎であり、スクレイピング実務の倫理・法務判断までは扱わない。

## 次に学ぶべき概念

- `Session`による接続再利用とCookie管理
- `timeout`のconnect/read分離
- `raise_for_status()`と例外処理
- API認証と`Authorization`ヘッダー
- `Content-Type`と`Accept`
- JSON SchemaやPydanticによるレスポンス検証
- ページネーション
- レート制限とリトライ
- HTTPリダイレクト
- ファイルアップロードと`multipart/form-data`
- Web APIのエラー設計

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- requestsの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/requestsの基礎.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] Requests Project. "Quickstart." Requests 2.33.1 documentation. https://requests.readthedocs.io/en/latest/user/quickstart/

[2] Requests Project. "Advanced Usage - Timeouts." Requests 2.33.1 documentation. https://requests.readthedocs.io/en/stable/user/advanced/#timeouts

[3] Fielding, R., Nottingham, M., and Reschke, J. "HTTP Semantics." RFC 9110, Internet Engineering Task Force, 2022. DOI: https://doi.org/10.17487/RFC9110 Official URL: https://www.rfc-editor.org/rfc/rfc9110

[4] IANA. "Hypertext Transfer Protocol (HTTP) Status Code Registry." https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml

[5] Python Software Foundation. "`json` - JSON encoder and decoder." Python 3.14.4 documentation. https://docs.python.org/3/library/json.html

[6] Python Software Foundation. "`json` --- JSON エンコーダーとデコーダー." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/library/json.html

[7] MDN Web Docs. "GET リクエストメソッド - HTTP." https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Methods/GET

[8] MDN Web Docs. "POST リクエストメソッド - HTTP." https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Methods/POST

[9] MDN Web Docs. "HTTP レスポンスステータスコード." https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Status

[10] requests-docs-ja contributors. "クイックスタート." requests-docs-ja 1.0.4 documentation. https://requests-docs-ja.readthedocs.io/en/latest/user/quickstart/

## 更新ログ

- 2026-04-30: 初版作成。Requests公式、RFC 9110、IANA、Python公式JSONドキュメント、MDN日本語版、requests-docs-jaを確認し、GET/POST、params、headers、status_code、JSONレスポンスの基礎を整理した。
