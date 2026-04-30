---
title: "JSONの扱い"
description: "Pythonのjsonモジュール、dict/listとの対応、APIレスポンス、保存形式としてのJSONを整理する。"
aliases:
  - "Python JSON"
  - "jsonモジュール"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
research_question: "jsonモジュール、dict/listとの対応、APIレスポンス、保存形式としてのJSONをどう整理すればよいか。"
source_policy: "JSON仕様はRFC 8259、ECMA-404、IANA登録を一次資料とし、Python実装はPython公式ドキュメント、API利用はRequests公式、スキーマ検証はJSON Schema公式を優先した。日本語確認はPython公式日本語訳とMDN日本語版で補った。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# JSONの扱い

## このノートの問い

PythonでJSONを扱うとき、`json`モジュール、`dict`/`list`との対応、APIレスポンスの読み方、保存形式としてのJSONをどう理解すればよいか。特に、JSONを「Pythonの辞書そのもの」と誤解せず、テキスト形式・データ交換形式・Pythonオブジェクトへの変換という3層に分けて整理する。

## 先に要点

- JSONは、構造化データを交換するための軽量なテキスト形式で、文字列・数値・真偽値・`null`・object・arrayを表せる[1]。
- Pythonの`json.loads()`はJSON文字列をPythonオブジェクトへ変換し、JSON objectは`dict`、JSON arrayは`list`、`true`/`false`/`null`は`True`/`False`/`None`になる[3]。
- `json.dumps()`はPythonオブジェクトをJSON文字列へ、`json.dump()`はファイル風オブジェクトへ書き出す。逆に`json.loads()`は文字列から、`json.load()`はファイル風オブジェクトから読む[3]。
- APIレスポンスでは、HTTP通信の成功とJSONデコードの成功は別物である。Requests公式は、`r.json()`が成功してもHTTPステータスが成功とは限らないため、`raise_for_status()`や`status_code`確認が必要だと説明している[5]。
- JSONを保存形式に使うなら、人間が読める、言語をまたぎやすい、設定や小規模データに向く一方で、コメント・日付型・集合・タプル・バイナリなどは標準JSONの型としては直接表せない点に注意する[1][3]。
- Web APIでは`Content-Type: application/json`がJSON本文の代表的なメディアタイプであり、IANAにも登録されている[6]。
- データ構造の形を検証したい場合は、JSONそのものではなくJSON Schemaのような別仕様で「このキーが必要」「この値は整数」などを記述する[7]。

## 背景

JSONはJavaScriptの記法に由来するが、現在は特定言語に閉じないデータ交換形式として標準化されている[1][2]。Python学習では、JSONを読むとすぐ`dict`や`list`が出てくるため、「JSON = dict」と思いやすい。しかし厳密には、JSONはファイルや通信本文に入っているテキストであり、`dict`や`list`はそれをPythonのメモリ上で扱うためのデータ構造である。

たとえばAPIから次のようなレスポンスが返るとする。

```json
{
  "name": "Aki",
  "skills": ["Python", "JSON"],
  "active": true
}
```

これは通信上はJSONテキストだが、Pythonで`json.loads()`や`response.json()`を通すと、`{"name": "Aki", "skills": ["Python", "JSON"], "active": True}`のような`dict`と`list`の入れ子として扱える[3][5]。

## 基本概念

### JSONの型とPythonの型

Python公式ドキュメントの変換表では、JSON objectは`dict`、arrayは`list`、stringは`str`、整数は`int`、実数は`float`、`true`/`false`は`True`/`False`、`null`は`None`に対応する[3]。この対応を覚えると、APIレスポンスの読み方がかなり楽になる。

```python
import json

text = '{"user": {"name": "Aki"}, "scores": [80, 90], "active": true}'
data = json.loads(text)

print(data["user"]["name"])  # Aki
print(data["scores"][0])     # 80
print(data["active"])        # True
```

ただし、対応は完全な同一性ではない。JSON objectの名前は文字列であり、Pythonの`dict`では文字列以外のキーも使える。また、Pythonの`tuple`はJSONにするとarrayになり、読み戻すと`list`になる[3]。

### `loads`/`dumps`と`load`/`dump`

`json`モジュールでは、末尾に`s`が付く関数は文字列を相手にし、付かない関数はファイル風オブジェクトを相手にすると覚えるとよい[3]。

```python
import json

data = {"name": "Aki", "skills": ["Python", "JSON"]}

# Python -> JSON文字列
text = json.dumps(data, ensure_ascii=False, indent=2)

# JSON文字列 -> Python
loaded = json.loads(text)
```

ファイル保存では次のように使う。

```python
import json

data = {"name": "Aki", "skills": ["Python", "JSON"]}

with open("profile.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("profile.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
```

`ensure_ascii=False`を指定すると、日本語を`\u65e5\u672c\u8a9e`のようなエスケープではなく、読める日本語として出力しやすい[3][4]。共有先がUTF-8を前提にできるなら、実務上はこの指定が読みやすい。

### APIレスポンスとしてのJSON

Requestsでは、JSONレスポンスを扱うために`Response.json()`が用意されている[5]。

```python
import requests

r = requests.get("https://api.example.com/users/1", timeout=10)
r.raise_for_status()
data = r.json()

print(data["name"])
```

ここで重要なのは、`r.json()`は「レスポンス本文をJSONとして解釈する」処理であり、「APIリクエストが成功した」ことを保証しない点である。Requests公式は、失敗レスポンスにもJSONのエラー詳細が含まれることがあるため、HTTP成功判定は`raise_for_status()`または期待する`status_code`で確認するよう説明している[5]。

POSTなどでJSONを送る場合、Requestsでは`json=`引数を使うと辞書をJSONにエンコードし、JSON向けの送信として扱いやすい[5]。

```python
payload = {"name": "Aki", "active": True}
r = requests.post("https://api.example.com/users", json=payload, timeout=10)
r.raise_for_status()
```

### 保存形式としてのJSON

JSONはテキストなので、Gitで差分を見やすく、設定ファイル・小さなデータセット・APIのモック・学習用データ保存に向いている。RFC 8259はJSONを構造化データのシリアライズ用テキスト形式として説明しており、ネットワーク越しに交換するJSONテキストではUTF-8利用が求められる[1]。

一方で、JSONは万能なデータベース形式ではない。コメントは標準JSONには含まれず、日付、時刻、集合、タプル、Decimal、バイナリ、Python独自クラスはそのままでは標準JSONの型に対応しない[1][3]。必要なら、文字列へ変換する、リストへ変換する、別のメタ情報を加える、JSON Schemaで形を定義する、SQLiteやParquetなど別形式を使う、といった判断が必要になる。

## 主要論点

### 1. JSONは「Pythonのデータ」ではなく「テキスト表現」

JSONファイルを開くと`{"name": "Aki"}`のように`dict`に似て見えるが、ファイルの中身はあくまでテキストである。`json.load()`や`json.loads()`で変換して初めて、Pythonの`dict`や`list`として添字アクセスできる[3]。

この違いを意識すると、次のようなエラーを避けやすい。

```python
text = '{"name": "Aki"}'

# textはstrなので、まだdictではない
data = json.loads(text)
print(data["name"])
```

### 2. `dict`/`list`の入れ子として読む

JSON APIのレスポンスは、多くの場合objectとarrayの入れ子である。Pythonでは、objectを`dict`、arrayを`list`として読むため、アクセスは`data["users"][0]["name"]`のように組み合わせる[3]。

```python
data = {
    "users": [
        {"name": "Aki", "age": 20},
        {"name": "Mio", "age": 22},
    ]
}

first_name = data["users"][0]["name"]
```

この読み方は、[[dictの基礎]]と[[listの基礎]]を合わせたものとして理解できる。

### 3. 外部由来JSONは信用しすぎない

Python公式ドキュメントは、信頼できないJSONをパースするとCPUやメモリを大量消費させられる可能性があるため、入力サイズを制限することを推奨している[3][4]。APIレスポンスやユーザーアップロードJSONでは、キーの存在、値の型、リストの長さ、必須項目を確認する必要がある。

簡単な確認なら`in`や`isinstance()`で足りる。

```python
if "users" in data and isinstance(data["users"], list):
    for user in data["users"]:
        if isinstance(user, dict) and "name" in user:
            print(user["name"])
```

規模が大きいAPIや長期運用する設定ファイルでは、JSON Schemaのような仕様で構造を明示して検証する方が保守しやすい[7]。

### 4. 標準JSONとPythonの許容範囲は少し違う

Pythonの`json`モジュールは便利だが、デフォルト設定では`NaN`や`Infinity`など、厳密なJSON仕様ではない値も扱える場合がある[3]。他言語や外部サービスとやり取りするJSONでは、相手が標準JSONだけを受け付ける可能性があるため、必要に応じて`allow_nan=False`などを検討する[3]。

また、MDN日本語版もJSONはJavaScript構文に基づくがJavaScriptそのものではなく、プロパティ名にはダブルクォートが必要で、末尾カンマは使えないと説明している[8]。Pythonの辞書リテラルではシングルクォートや末尾カンマが書けるため、ここも混同しやすい。

### 5. 保存形式として使うなら「後で読む人」を意識する

保存用JSONでは、`indent=2`で整形し、`ensure_ascii=False`で日本語を読める形にし、必要なら`sort_keys=True`でキー順を安定させると差分確認がしやすい[3]。ただし、JSONはフレーム付きプロトコルではないため、同じファイルに`dump()`を何度も呼んで複数オブジェクトを連続保存すると不正なJSONになる、というPython公式の注意がある[3]。

複数レコードを保存したい場合は、全体をリストにする、1行1JSONのJSON Lines形式を別途採用する、あるいはSQLiteなどを使う、といった設計を先に決める。

## 信頼できるソースの読み方

JSONの仕様は、RFC 8259とECMA-404を一次資料として読むのがよい[1][2]。RFC 8259は相互運用性やネットワーク上の文字エンコーディング、セキュリティ上の注意まで含むため、APIや保存形式の判断に向く[1]。ECMA-404はJSON構文そのものを簡潔に定義する資料として使える[2]。

Pythonでの実装上の挙動は、Python公式の`json`モジュールドキュメントを優先する[3]。特に変換表、`dump`/`dumps`/`load`/`loads`の違い、`ensure_ascii`、`allow_nan`、信頼できない入力への注意は、ブログより公式の説明を参照した方が安全である。

API利用は、標準ライブラリだけでなくRequestsを使う場面が多いため、Requests公式ドキュメントの`r.json()`、`raise_for_status()`、`json=`引数を確認する[5]。メディアタイプはIANAの`application/json`登録やRFCを参照すると、HTTPヘッダー上の扱いを確認できる[6]。

## 日本語ソースで確認した点

Python公式日本語ドキュメントで、`json`モジュールがJSONエンコーダー/デコーダーであること、JSON objectとPython辞書の用語が混同されやすいこと、信頼されていないJSONのパースではCPU・メモリ消費への注意が必要なことを確認した[4]。

MDN日本語版では、`JSON.parse()`がJSON文字列を解析してJavaScriptの値やオブジェクトを構築すること、`JSON.stringify()`がJavaScriptの値をJSON文字列へ変換することを確認した[8][9]。Pythonの記事ではないが、JSONが「言語内オブジェクトそのもの」ではなく「文字列との相互変換で扱う形式」だと理解する補助になる。

## 限界と未解決問題

- このノートはPython標準の`json`モジュールを中心にしており、`orjson`、`ujson`、`pydantic`、`dataclasses`連携などの実務的な拡張は詳しく扱っていない。
- JSON Schemaは存在と用途だけを扱い、具体的なスキーマ記法やPythonでの検証ライブラリは別ノートに回す。
- APIレスポンスのエラーハンドリングは最小限に留めた。認証、ページネーション、レート制限、リトライ、タイムアウト設計は別テーマである。
- JSONを長期保存形式にする場合のマイグレーション、バージョン管理、巨大ファイル処理、JSON Linesは別途整理が必要である。

## 次に学ぶべき概念

- `dict`のキーアクセスと`get()`
- `list`のインデックスアクセスと反復
- `json.load()`と`json.loads()`の違い
- `json.dump()`と`json.dumps()`の違い
- 文字コードとUTF-8
- HTTPステータスコード
- `Content-Type: application/json`
- `requests.Response.json()`
- JSON Schema
- JSON Lines
- 例外処理と`try`/`except`
- APIレスポンスのバリデーション

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[CSVの扱い]]
- [[loggingの基礎]]
- [[pathlibの使い方]]
- [[正規表現の基礎]]

今後の作成候補:

- 標準ライブラリ・自動化サブMOC
- JSONの扱いの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「標準ライブラリ・自動化」にこのノートを配置済み。
- 保存先: `20_標準ライブラリ・自動化/JSONの扱い.md`
- 将来、同カテゴリのノートが増えた場合は 標準ライブラリ・自動化サブMOC を作る。

## 参考文献

[1] Bray, Tim, ed. "The JavaScript Object Notation (JSON) Data Interchange Format." RFC 8259, Internet Engineering Task Force, 2017. DOI: https://doi.org/10.17487/RFC8259 Official URL: https://www.rfc-editor.org/rfc/rfc8259

[2] Ecma International. "ECMA-404: The JSON data interchange syntax, 2nd edition." 2017. https://ecma-international.org/publications-and-standards/standards/ecma-404/

[3] Python Software Foundation. "`json` - JSON encoder and decoder." Python 3.14.4 documentation. https://docs.python.org/3/library/json.html

[4] Python Software Foundation. "`json` --- JSON エンコーダーとデコーダー." Python 3.14.4 ドキュメント日本語版. https://docs.python.org/ja/3/library/json.html

[5] Requests Project. "Quickstart - JSON Response Content / More complicated POST requests." Requests documentation. https://requests.readthedocs.io/en/latest/user/quickstart/

[6] IANA. "Media Type Registration: application/json." https://www.iana.org/assignments/media-types/application/json

[7] JSON Schema. "JSON Schema Specification." https://json-schema.org/specification

[8] MDN Web Docs. "JSON.parse() - JavaScript." 日本語版. https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse

[9] MDN Web Docs. "JSON.stringify() - JavaScript." 日本語版. https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify

## 更新ログ

- 2026-04-30: 初版作成。RFC 8259、ECMA-404、Python公式`json`ドキュメント、Requests公式、IANA、JSON Schema、Python公式日本語版、MDN日本語版を確認し、`json`モジュール、`dict`/`list`対応、APIレスポンス、保存形式としてのJSONを整理した。
