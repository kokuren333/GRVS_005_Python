---
title: "APIを使う"
description: "PythonからHTTP APIを使うときに、認証、エンドポイント、リクエスト、レスポンス、レート制限、エラー処理をどう整理するかをまとめる。"
aliases:
  - "API利用"
  - "HTTP APIを使う"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/API
research_question: "PythonからAPIを使うとき、認証、エンドポイント、リクエスト、レスポンス、レート制限、エラー処理をどの順番で確認すればよいか。"
source_policy: "HTTPの意味論はIETF RFC、API記述はOpenAPI Specification、OAuth認証はRFC 6749/9700、Python実装はRequests公式ドキュメントを一次資料として優先し、日本語確認にはMDN日本語版とデジタル庁のAPI関連資料を用いる。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# APIを使う

## このノートの問い

Pythonから外部APIを使うとき、認証、エンドポイント、リクエスト、レスポンス、レート制限、エラー処理をどう整理すれば、仕様書を読み違えず、壊れにくいコードを書けるか。

## 先に要点

- APIを使う前に、まず「どのベースURLの、どのエンドポイントに、どのHTTPメソッドで、どの認証情報を付けて、どの形式のリクエストを送るか」を仕様書から分解する。OpenAPIでは `paths`、各 operation、`parameters`、`requestBody`、`responses`、`security` がこの整理の中心になる[1]。
- HTTPステータスコードはレスポンスの意味を表す標準的な手がかりで、2xxは成功、3xxはリダイレクト、4xxはクライアント側の問題、5xxはサーバー側の問題という大分類で読む[2]。
- APIキーやBearerトークンは「ログに出さない」「ソースコードに直書きしない」「必要最小限の権限で使う」ことが基本である。OAuth 2.0は、リソース所有者のパスワードを第三者アプリに渡さず、アクセストークンで限定的アクセスを与える枠組みとして定義されている[3]。
- Pythonでは `requests` を使うと、URLパラメータ、ヘッダー、JSONボディ、レスポンスJSON、ステータスコード、タイムアウト、例外処理を比較的素直に扱える。ただし、`r.json()` が成功してもHTTPリクエスト自体が成功したとは限らないため、`status_code` や `raise_for_status()` も確認する[4]。
- レート制限では、`429 Too Many Requests`、`Retry-After`、API独自または標準化途上のレート制限ヘッダーを読む。`Retry-After` がある場合は、すぐ再試行せず、指定された待機時間を尊重する[2][5]。
- エラー処理は「ネットワーク例外」「HTTPエラー」「APIが返す業務エラー」「JSONデコード失敗」を分ける。エラー本文にはRFC 9457の Problem Details のように機械可読な形式が使われることがある[6]。

## 背景

APIは、プログラムから別のサービスやシステムの機能を呼び出すためのインターフェースである。Web APIでは、多くの場合HTTPを使い、URLで対象リソースを示し、GET/POST/PATCH/DELETEなどのメソッドで操作を表し、JSONでデータを送受信する。Python学習者にとっては、`requests.get()` や `requests.post()` を実行するだけなら簡単に見えるが、実務では「認証が通らない」「URLは合っているのに404になる」「JSONとして読めない」「429で止まる」「500のとき再試行してよいのか」といった問題が起きる。

そのため、API利用はコードを書く前に仕様を6つの観点に分けると扱いやすい。すなわち、認証、エンドポイント、リクエスト、レスポンス、レート制限、エラー処理である。

## 基本概念

### 認証と認可

認証は「誰か」を確認する処理、認可は「その人またはアプリが何をしてよいか」を決める処理である。APIキーは単純な識別・認証に使われることが多いが、OAuth 2.0では、クライアント、リソース所有者、認可サーバー、リソースサーバーの役割を分け、アクセストークンによって限定的なアクセスを表現する[3]。Bearerトークンを使うAPIでは、典型的に次のように `Authorization` ヘッダーへ付ける。

```python
import os
import requests

token = os.environ["API_TOKEN"]
headers = {"Authorization": f"Bearer {token}"}

response = requests.get(
    "https://api.example.com/v1/me",
    headers=headers,
    timeout=10,
)
```

アクセストークンは漏れると本人の代わりにAPIを呼ばれる可能性があるため、環境変数やシークレット管理に置き、ログ、例外メッセージ、Git管理下のファイルへ出さない。OAuth 2.0 Security BCPであるRFC 9700は、OAuth実装が既知の弱点やアンチパターンを攻撃され続けていることを背景に、PKCE、リダイレクトURI検証、TLS利用などの現在の推奨を整理している[7]。

### エンドポイント

エンドポイントは「APIの入口になるURL」である。たとえば `https://api.example.com/v1/users/123` なら、`https://api.example.com` がベースURL、`/v1/users/{user_id}` がパス、`123` がパスパラメータと読める。OpenAPI仕様では、APIの利用可能なパスと操作は `paths` と operation object で記述され、パラメータは path、query、header、cookie などの位置を持つ[1]。

```python
params = {"page": 1, "per_page": 50}

response = requests.get(
    "https://api.example.com/v1/users",
    headers=headers,
    params=params,
    timeout=10,
)
```

URL文字列を手で連結し続けると、`?`、`&`、URLエンコード、スラッシュの重複で壊れやすい。`requests` ではクエリパラメータを `params` に辞書で渡せるため、API仕様書の query parameter とコードの対応が見えやすい[4]。

### リクエスト

リクエストでは、少なくともメソッド、URL、ヘッダー、クエリパラメータ、ボディ、タイムアウトを確認する。JSONを送るAPIでは、`json=` を使うとPythonの辞書をJSONとして送信し、`Content-Type: application/json` も扱いやすくなる[4]。

```python
payload = {
    "title": "メモ",
    "body": "APIから作成したメモです",
}

response = requests.post(
    "https://api.example.com/v1/notes",
    headers=headers,
    json=payload,
    timeout=10,
)
```

GETは取得、POSTは作成や処理実行、PATCHは部分更新、DELETEは削除に使われることが多い。ただし、実際の意味はAPI仕様書が決める。OpenAPIの operation object には、操作の説明、パラメータ、リクエストボディ、レスポンス、セキュリティ要件などを記述できるため、まず該当operationを読む[1]。

### レスポンス

レスポンスでは、ステータスコード、ヘッダー、本文、本文の形式を分けて読む。HTTPステータスコードは、リクエスト結果の意味を3桁のコードで示し、100番台から500番台までのクラスを持つ[2]。Pythonでは次のように確認する。

```python
response = requests.get(url, headers=headers, timeout=10)

print(response.status_code)
print(response.headers.get("Content-Type"))

response.raise_for_status()
data = response.json()
```

重要なのは、JSONとして読めることとAPI呼び出しが成功したことは別である。`requests` 公式ドキュメントは、失敗レスポンスでもJSON本文が返る場合があり、成功確認には `raise_for_status()` または期待する `status_code` の確認が必要だと説明している[4]。この点は [[JSONの扱い]] と合わせて読むと理解しやすい。

## 主要論点

### 1. 401と403を混同しない

`401 Unauthorized` は、有効な認証情報が不足しているためリクエストが適用されないことを示し、通常 `WWW-Authenticate` ヘッダーと一緒に返される[8]。一方、`403 Forbidden` は、サーバーがリクエストを理解したが処理を拒否したことを示す[8]。実務上は、401なら「トークンがない、期限切れ、形式が違う」、403なら「認証はされたが権限・スコープ・対象リソースの条件が足りない」と切り分ける。

### 2. レート制限はバグではなく契約条件として扱う

`429 Too Many Requests` は、クライアントが一定時間内にリクエストを送りすぎたことを示すステータスコードである[5]。APIによっては `Retry-After`、`X-RateLimit-Remaining`、`X-RateLimit-Reset`、または標準化作業中のRateLimit系フィールドを返す。レート制限に当たったら、単純な即時再試行はさらに制限を悪化させる。`Retry-After` があればそれを優先し、なければ指数バックオフやキューイングで送信量を落とす。

### 3. タイムアウトを明示する

`requests` は、明示的に `timeout` を指定しない場合、タイムアウトしない。公式ドキュメントは、本番コードではほぼすべてのリクエストで `timeout` を使うべきだと説明している[4]。API利用コードでは、ネットワークが遅い、DNSが失敗する、相手サーバーが応答しない、といった状況を正常系とは別に扱う必要がある。

```python
try:
    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()
except requests.exceptions.Timeout:
    print("APIが時間内に応答しませんでした")
except requests.exceptions.HTTPError as exc:
    print(f"HTTPエラー: {exc.response.status_code}")
except requests.exceptions.RequestException as exc:
    print(f"通信エラー: {exc}")
else:
    data = response.json()
```

Python側の例外設計は [[exception処理]] とつながる。APIでは、握りつぶすよりも、失敗の種類を分けてログや再試行方針に渡すほうが後から調査しやすい。

### 4. エラー本文も仕様として読む

APIのエラーはステータスコードだけでは不足する。RFC 9457は、HTTP APIのエラー詳細を機械可読に伝えるProblem Details形式を定義し、JSONでは `application/problem+json` メディアタイプを使う[6]。たとえば、`type`、`title`、`status`、`detail`、`instance` のようなフィールドが使われる。API独自の `error_code` や `message` がある場合も、ステータスコードだけでなく本文を読んで、ユーザーに出すメッセージ、ログに残す情報、再試行可否を分ける。

### 5. API仕様書を「入力・出力・失敗条件」の表として読む

APIドキュメントは説明文として読むより、次の表に落とすとコード化しやすい。

| 観点 | 確認するもの | Pythonコード上の対応 |
|---|---|---|
| 認証 | APIキー、Bearerトークン、OAuth scope | `headers`, `auth`, 環境変数 |
| エンドポイント | ベースURL、パス、バージョン | URL定数、path parameter |
| リクエスト | method、query、body、header | `get/post`, `params`, `json`, `headers` |
| レスポンス | status、JSON schema、pagination | `status_code`, `json()`, `dict`処理 |
| レート制限 | 429、Retry-After、残り回数 | sleep、backoff、キュー |
| エラー | error code、message、problem details | 例外、ログ、ユーザー表示 |

レスポンスJSONは多くの場合Pythonの辞書やリストとして扱うため、[[dictの基礎]] と [[JSONの扱い]] の理解が前提になる。

## 信頼できるソースの読み方

この分野では、一次資料の優先順位が比較的はっきりしている。HTTPの意味論、ステータスコード、ヘッダーはIETF RFCを最優先に読む。APIの仕様記述はOpenAPI Specificationを参照する。OAuthやBearerトークンは、個別サービスのブログよりRFC 6749、RFC 6750、RFC 9700のようなIETF文書を軸にする。Python実装はRequests公式ドキュメントを使う。

一方、実際のAPIごとの利用制限、認証方式、エラー形式、ページネーション方式は標準だけでは決まらない。GitHub、Stripe、OpenAI、e-Govなど、使うAPIごとの公式ドキュメントが最終的な根拠になる。標準仕様は「一般原則」、個別APIドキュメントは「そのサービスでの契約」と分けて読む。

## 日本語ソースで確認した点

日本語では、MDN Web Docs日本語版でHTTPステータスコード、401、403、429の説明を確認した。MDN日本語版は仕様そのものではないが、仕様へのリンクを含む実務向け解説として、初学者がステータスコードを読む補助資料に使いやすい[8][9]。

また、デジタル庁の共通機能標準仕様ページでは、OAuth 2.0アクセストークン発行API、アクセストークン情報取得API、アクセストークン無効化APIなど、行政システムでAPI仕様がExcel等の形で管理・公開されていることを確認した[10]。これはPython実装の直接の標準ではないが、日本語圏の公的APIでも、認証・トークン・エンドポイント仕様を文書として確認する必要がある例として参考になる。

## 限界と未解決問題

- API設計にはREST、GraphQL、RPC風API、WebSocket、Webhookなど複数の型があり、このノートは主にHTTP + JSONのAPI利用に絞っている。
- レート制限ヘッダーはAPIごとの差が大きい。`Retry-After` は標準的に扱えるが、`X-RateLimit-*` やRateLimit系フィールドの細部は利用するAPIの公式ドキュメントを確認する必要がある。
- OAuthは仕様群が広く、認可コードフロー、PKCE、クライアントクレデンシャル、リフレッシュトークン、OpenID Connectなどをこのノートだけでは扱いきれない。
- エラー時の再試行可否は、HTTPメソッドの冪等性、API側の重複防止キー、課金や作成処理の副作用によって変わる。POSTの自動再試行は特に注意が必要である。
- セキュリティ要件が強い環境では、トークン保管、監査ログ、TLS、証明書検証、権限分離、秘密情報管理を別途設計する必要がある。

## 次に学ぶべき概念

- HTTPメソッドと冪等性
- HTTPステータスコード
- HTTPヘッダー
- JSON Schema
- OpenAPI Specification
- OAuth 2.0とBearerトークン
- PKCE
- ページネーション
- 指数バックオフ
- APIクライアント設計

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]
- [[asyncの基礎]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- APIを使うの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/APIを使う.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] OpenAPI Initiative. "OpenAPI Specification v3.1.0." https://spec.openapis.org/oas/v3.1.0

[2] Fielding, R., Nottingham, M., and Reschke, J. "HTTP Semantics." RFC 9110, DOI: https://doi.org/10.17487/RFC9110, https://www.rfc-editor.org/rfc/rfc9110

[3] Hardt, D. "The OAuth 2.0 Authorization Framework." RFC 6749, DOI: https://doi.org/10.17487/RFC6749, https://www.rfc-editor.org/rfc/rfc6749

[4] Requests Project. "Quickstart - Requests documentation." https://requests.readthedocs.io/en/latest/user/quickstart/

[5] Nottingham, M. and Fielding, R. "Additional HTTP Status Codes." RFC 6585, DOI: https://doi.org/10.17487/RFC6585, https://www.rfc-editor.org/rfc/rfc6585

[6] Nottingham, M., Wilde, E., and Dalal, S. "Problem Details for HTTP APIs." RFC 9457, DOI: https://doi.org/10.17487/RFC9457, https://www.rfc-editor.org/rfc/rfc9457

[7] Lodderstedt, T., Bradley, J., Labunets, A., and Fett, D. "Best Current Practice for OAuth 2.0 Security." RFC 9700, DOI: https://doi.org/10.17487/RFC9700, https://www.rfc-editor.org/rfc/rfc9700

[8] MDN Web Docs. "HTTP レスポンスステータスコード - HTTP." https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Status

[9] MDN Web Docs. "429 Too Many Requests - HTTP." https://developer.mozilla.org/ja/docs/Web/HTTP/Status/429

[10] デジタル庁. 「共通機能の標準仕様」 https://www.digital.go.jp/policies/local_governments/common-feature-specification

## 更新ログ

- 2026-04-30: 初版作成。HTTP API利用時の認証、エンドポイント、リクエスト、レスポンス、レート制限、エラー処理を整理。
