---
title: "BeautifulSoupの基礎"
description: "HTMLを解析し、タグ、属性、テキストを抽出するためのBeautiful Soup 4の基本を整理する。"
aliases:
  - "Beautiful Soupの基礎"
  - "BeautifulSoup4"
  - "bs4入門"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - Webスクレイピング
research_question: "HTMLを解析し、タグ、属性、テキストを抽出するスクレイピングの基本をBeautiful Soup 4でどう整理すればよいか。"
source_policy: "Beautiful Soup公式ドキュメント、PyPI、Soup Sieve公式ドキュメント、Python公式html.parser、Requests公式、RFC 9309、MDN日本語版、Beautiful Soup日本語訳を確認し、実装仕様は公式資料を優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# BeautifulSoupの基礎

## このノートの問い

HTMLを解析し、タグ、属性、テキストを抽出するスクレイピングの基本を、PythonのBeautiful Soup 4でどう整理すればよいか。特に、`Tag`、属性、テキスト、`find()` / `find_all()`、CSSセレクタ、パーサー選択、HTTP取得時の注意点を、初学者が後で実装に戻れる形でまとめる。

## 先に要点

- Beautiful Soupは、HTML/XML文書をPythonオブジェクトの木に変換し、ナビゲーション、検索、修正のためのAPIを提供するライブラリである[1]。
- 新しく使うなら、インストールするパッケージ名は `beautifulsoup4`、importは `from bs4 import BeautifulSoup` が基本である。`BeautifulSoup` というPyPIパッケージ名は旧Beautiful Soup 3系なので避ける[1][2]。
- 典型的な流れは、HTTPでHTMLを取得する、`BeautifulSoup(html, "html.parser")` などで解析する、`find()` / `find_all()` / `select()` で要素を探す、`.get_text()` や属性アクセスで必要な値を取り出す、という順序になる[1][3][5]。
- Beautiful Soupで扱う中心オブジェクトは、文書全体の `BeautifulSoup`、HTML/XMLタグを表す `Tag`、タグ内の文字列を表す `NavigableString`、コメントを表す `Comment` である[1]。
- HTMLは現実には壊れていることが多い。Beautiful Soupは複数のパーサーを同じようなAPIで扱えるが、`html.parser`、`lxml`、`html5lib` は同じ壊れたHTMLから異なる木を作ることがあるため、実務ではパーサーを明示するのがよい[1][4]。
- CSSセレクタによる検索は、Beautiful Soup 4.7.0以降ではSoup Sieveが実装を担っており、`.select()` や新しい `.css.select()` 系で使える[1][3]。
- スクレイピングでは、HTML解析の前に、対象サイトの利用規約、robots.txt、アクセス頻度、著作権、個人情報、サーバー負荷を確認する。robots.txtはクローラー向けのアクセス制御のための標準化された仕組みだが、アクセス認可ではない[6][7]。

## 背景

Webページの本文、リンク、表、商品名、日付、見出しなどは、多くの場合HTMLのタグと属性の中に入っている。たとえば、リンク先URLは `<a href="...">` の `href` 属性、見出しは `<h1>` や `<h2>`、本文のまとまりは `<p>`、表は `<table>`、`<tr>`、`<td>` に入っている。スクレイピングの初歩は、このHTMLをただの文字列として正規表現で無理に切り出すのではなく、HTMLパーサーで木構造として解釈し、必要なノードを取り出すことである。

Beautiful Soupはこの用途に向いたPythonライブラリで、壊れたHTMLでも比較的扱いやすいAPIを提供する[1]。ただし、Beautiful Soup自体はHTTP通信ライブラリではない。WebからHTMLを取る部分は `requests` などで行い、HTMLを解析する部分をBeautiful Soupが担当する、という役割分担で考えると混乱しにくい[5]。

## 基本概念

### 最小例

```python
from bs4 import BeautifulSoup

html = """
<html>
  <body>
    <h1 id="title">Pythonニュース</h1>
    <a class="article" href="/posts/1">Beautiful Soup入門</a>
  </body>
</html>
"""

soup = BeautifulSoup(html, "html.parser")

title = soup.find("h1").get_text(strip=True)
link = soup.find("a", class_="article")

print(title)              # Pythonニュース
print(link["href"])       # /posts/1
print(link.get_text())    # Beautiful Soup入門
```

ここで `soup` は文書全体を表す `BeautifulSoup` オブジェクト、`link` は `<a>` 要素を表す `Tag` オブジェクトである。`link["href"]` は属性値の取り出し、`link.get_text()` はタグ内テキストの取り出しである[1]。

### `Tag`、属性、テキスト

Beautiful Soupの `Tag` は、元HTMLのタグに対応するオブジェクトである[1]。タグ名は `.name`、属性は辞書のように `tag["href"]` や `tag.get("href")` で取り出せる。

```python
tag = soup.find("a")

print(tag.name)        # a
print(tag["href"])     # /posts/1
print(tag.get("class"))  # ['article']
```

属性が存在しない可能性があるときは、`tag["href"]` より `tag.get("href")` の方が安全である。`tag["href"]` は属性がないと例外になるが、`tag.get("href")` は既定では `None` を返す。

```python
href = tag.get("href")
if href is not None:
    print(href)
```

テキストを取り出す方法には、`.string` と `.get_text()` がある。`.string` はタグの中身が単一の文字列だけの場合には便利だが、子要素が混ざると `None` になることがある。スクレイピングで「見えているテキスト」を取り出したい場合は、通常 `.get_text(strip=True)` や `.get_text(" ", strip=True)` を使う方が扱いやすい[1]。

```python
html = "<p>価格: <strong>1200円</strong></p>"
soup = BeautifulSoup(html, "html.parser")
p = soup.find("p")

print(p.string)                    # None
print(p.get_text(strip=True))       # 価格:1200円
print(p.get_text(" ", strip=True))  # 価格: 1200円
```

### `find()` と `find_all()`

`find()` は条件に合う最初の要素を返し、見つからなければ `None` を返す。`find_all()` は条件に合う要素をリスト風に返す[1]。

```python
first = soup.find("a")
links = soup.find_all("a")

for a in links:
    print(a.get_text(strip=True), a.get("href"))
```

よく使う条件は、タグ名、属性、`class_`、`id`、文字列、関数である。

```python
soup.find("h1")
soup.find("a", id="main-link")
soup.find_all("a", class_="article")
soup.find_all("a", href=True)
```

Pythonでは `class` が予約語なので、HTMLの `class` 属性を指定するときは `class_="..."` と書く[1]。

### CSSセレクタ

HTML/CSSに慣れている場合は、`select()` が便利である。たとえば、`soup.select("article h2 a")` は、`<article>` の下にある `<h2>` の下の `<a>` を探す。`select_one()` は最初の1件だけを返す。

```python
for a in soup.select("a.article"):
    print(a.get_text(strip=True), a.get("href"))

main = soup.select_one("#title")
```

Beautiful Soup 4.7.0以降のCSSセレクタ機能はSoup Sieveが担う。Soup SieveはCSS仕様に近い形でセレクタを扱い、多くのCSSレベル4系セレクタにも対応するが、ブラウザ環境でしか意味を持たない疑似クラスなどはBeautiful Soup環境では期待通りに使えないことがある[1][3]。

### パーサーを明示する

Beautiful Soupのコンストラクタには、HTML文字列またはファイルハンドルと、使うパーサーを渡す。公式ドキュメントでは、`lxml`、`html5lib`、Python標準の `html.parser` が代表的な選択肢として説明されている[1]。

```python
soup = BeautifulSoup(html, "html.parser")
```

初心者の学習では、追加インストールなしで使える `"html.parser"` から始めると扱いやすい。Python公式ドキュメント上でも、`html.parser.HTMLParser` はHTML/XHTMLを扱う基礎的なパーサーで、不正なマークアップもパースできると説明されている[4]。一方で、実務で壊れたHTMLやブラウザに近い解釈が必要な場合は、`lxml` や `html5lib` を検討する。

重要なのは、パーサーによって生成される木が変わる場合があることだ。Beautiful Soup公式ドキュメントは、同じ入力でもHTMLパーサーとXMLパーサーで結果が異なる例を示している[1]。そのため、チームや記事内のコードではパーサーを省略せず明示するのがよい。

### Webから取得して解析する

`requests` と組み合わせる場合は、最低限 `timeout` と `raise_for_status()` を入れる。

```python
import requests
from bs4 import BeautifulSoup

url = "https://example.com/"
headers = {"User-Agent": "learning-scraper/0.1"}

response = requests.get(url, headers=headers, timeout=10)
response.raise_for_status()

soup = BeautifulSoup(response.text, "html.parser")
print(soup.title.get_text(strip=True))
```

Requests公式ドキュメントは、本番コードでは明示的な `timeout` をほぼ常に使うべきだと説明している。指定しない場合、リクエストが無期限に待ち続ける可能性がある[5]。また、`raise_for_status()` はHTTPエラーのステータスコードで例外を発生させるため、失敗ページを正常なHTMLとして解析してしまう事故を減らせる[5]。

## 主要論点

### 1. 正規表現だけでHTMLを解析しない

HTMLは入れ子構造、属性、エスケープ、コメント、壊れたマークアップを含む。`<a href="...">` のような単純な文字列だけを抜くなら正規表現で足りる場面もあるが、一般的なHTML解析ではパーサーを使う方が安全で保守しやすい。Beautiful SoupはHTML/XML文書を木構造として扱い、タグ検索やテキスト抽出のAPIを提供するため、HTML向けの抽出処理に適している[1]。

既存ノートでは [[正規表現の基礎]] が関連する。ただし、HTML全体を正規表現で処理するのではなく、Beautiful Soupで構造を取り出し、取り出したテキストの中の細かいパターン抽出に正規表現を使う、という分担がよい。

### 2. `find()` の戻り値 `None` を前提にする

HTMLはページ更新やA/Bテストで変わる。昨日あったタグが今日ないことは珍しくない。`soup.find("h1").get_text()` のように一気に呼ぶと、`find()` が `None` を返したときに `AttributeError` になる。実務では、存在確認を挟む。

```python
h1 = soup.find("h1")
title = h1.get_text(strip=True) if h1 else None
```

複数件を処理するときも、属性がない可能性を考える。

```python
for a in soup.find_all("a"):
    href = a.get("href")
    text = a.get_text(" ", strip=True)
    if href:
        print(text, href)
```

この考え方は、既存ノートの [[if文と条件分岐]]、[[exception処理]]、[[dictの基礎]] とつながる。

### 3. CSSセレクタは便利だが、HTML構造に依存しすぎない

`select("main article h2 a")` のようなセレクタは読みやすい。一方で、DOM構造が少し変わるとすぐ壊れる。長く動かすスクレイパーでは、`id`、意味のある `class`、`data-*` 属性、見出し階層など、比較的安定した手がかりを使う。

```python
items = soup.select("article")
for item in items:
    title_el = item.select_one("h2 a")
    if title_el:
        print(title_el.get_text(strip=True), title_el.get("href"))
```

Soup SieveはCSS仕様に近い実装を目指しているため、古いBeautiful Soupのゆるいセレクタ挙動に依存したコードは、Beautiful Soup 4.7.0以降で違いに気づくことがある[3]。セレクタで詰まったら、Beautiful Soup公式ドキュメントだけでなくSoup Sieve公式ドキュメントも確認する。

### 4. HTTP取得とHTML解析を分けて考える

Beautiful Soupは、すでに手元にあるHTMLを解析するライブラリである。URLにアクセスする、リダイレクトを追う、タイムアウトする、HTTPエラーを扱う、文字コードを推定する、Cookieやログインを扱う、といった部分は別の層である。Requestsを使うなら、少なくとも `timeout`、`raise_for_status()`、User-Agent、アクセス間隔を考える[5]。

また、APIが提供されているサイトなら、HTMLスクレイピングよりAPI利用の方が安定しやすい。HTTP取得は [[requestsの基礎]]、APIレスポンスがJSONの場合は [[JSONの扱い]] が関連する。

### 5. スクレイピングの倫理と制約

robots.txtは、クローラーがアクセスしてよいURIをサービス提供者が示すためのRobots Exclusion Protocolに基づくファイルである[6]。RFC 9309は、この規則はアクセス認可の仕組みではないとも明記している[6]。つまり、robots.txtで禁止されていないから何をしてもよい、という意味ではない。

MDN日本語版も、robots.txtは通常サイトルートに置かれ、クローラーからのアクセスを許可または禁止するためのファイルだと説明している[7]。スクレイピング前には、robots.txt、利用規約、著作権表示、APIの有無、個人情報、アクセス頻度、キャッシュの利用を確認する。

## 信頼できるソースの読み方

この分野では、まずライブラリの公式ドキュメントを読む。Beautiful Soupの使い方、オブジェクト、検索API、パーサー差分、インストール名はBeautiful Soup公式ドキュメントを一次資料として扱う[1]。PyPIは現在公開されているパッケージ名やリリース履歴の確認に使える[2]。

CSSセレクタの細部は、Beautiful Soup本体だけでなく、実装を担うSoup Sieve公式ドキュメントを確認する[3]。Python標準パーサーやHTMLユーティリティの仕様はPython公式ドキュメントを見る[4]。HTTP取得についてはRequests公式ドキュメントを見る[5]。

スクレイピングの可否やクローラー制御は、ブログ記事ではなくRFC 9309やMDNなどの公的・標準系資料を優先する[6][7]。ただし、法律判断や利用規約解釈は技術ドキュメントだけでは完結しないため、商用・大量取得・個人情報を含むケースでは別途法務・規約確認が必要である。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントの `html.parser` を確認し、`HTMLParser` がHTML/XHTMLを扱う基礎的なパーサーで、不正なマークアップもパースできることを確認した[8]。また、MDN日本語版でrobots.txtの基本説明を確認した[7]。

Beautiful Soupについては、有志による日本語訳「Beautiful Soup 4.12.0 Documentation 日本語版」を確認した。内容は学習補助として有用で、`beautifulsoup4` がPyPIで公開されていること、`BeautifulSoup` パッケージは旧Beautiful Soup 3であることなど、公式英語ドキュメントと同じ趣旨を日本語で確認できる[9]。ただし、版は4.12.0の翻訳であり、2026年4月時点で確認した公式英語版は4.14.3であるため、仕様・最新挙動の根拠は公式英語ドキュメントとPyPIを優先する[1][2]。

## 限界と未解決問題

- このノートはBeautiful Soup 4の基礎に絞っており、JavaScriptで動的生成されるページの取得は扱わない。動的ページではPlaywrightやSelenium、または公式APIの利用を検討する。
- ログインが必要なサイト、CAPTCHAがあるサイト、レート制限があるサイト、個人情報を含むサイトは、技術的に取得できても利用規約や法的制約を別途確認する必要がある。
- パーサー選択の詳細なベンチマークは扱わない。`html.parser`、`lxml`、`html5lib` は速度、寛容さ、ブラウザ互換性、追加依存が異なるため、対象HTMLに合わせて検証する。
- 文字化け対策は最小限に留めた。現実のスクレイピングではHTTPヘッダー、HTML内の `<meta charset>`, Requestsの `response.encoding` / `response.apparent_encoding` などを確認する必要がある。
- このノートは抽出したデータの保存形式までは深く扱わない。CSVやJSONに保存する場合は [[CSVの扱い]] や [[JSONの扱い]] と組み合わせる。

## 次に学ぶべき概念

- HTMLの基本構造: 要素、開始タグ、終了タグ、属性、入れ子
- CSSセレクタ: タグ、class、id、属性セレクタ、子孫セレクタ
- `requests.get()`、`timeout`、`raise_for_status()`
- HTTPステータスコードとリダイレクト
- robots.txtとRobots Exclusion Protocol
- User-Agentとアクセス頻度制御
- 文字コードとエンコーディング
- `Tag`、`NavigableString`、`BeautifulSoup` オブジェクト
- `find()` / `find_all()` / `select()` / `select_one()`
- 相対URLと絶対URLの変換
- CSV/JSONへの保存
- 例外処理とリトライ
- 動的ページとブラウザ自動化

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]
- [[asyncの基礎]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- BeautifulSoupの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/BeautifulSoupの基礎.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] Leonard Richardson. "Beautiful Soup Documentation." Beautiful Soup 4.14.3 documentation. https://www.crummy.com/software/BeautifulSoup/bs4/doc/

[2] Python Package Index. "beautifulsoup4." PyPI. https://pypi.org/pypi/beautifulsoup4

[3] Isaac Muse. "Soup Sieve Documentation." Soup Sieve. https://facelessuser.github.io/soupsieve/ ; "Beautiful Soup Differences." https://facelessuser.github.io/soupsieve/differences/

[4] Python Software Foundation. "`html.parser` - Simple HTML and XHTML parser." Python 3 documentation. https://docs.python.org/3/library/html.parser.html

[5] Requests Project. "Quickstart." Requests documentation. https://requests.readthedocs.io/en/master/user/quickstart/

[6] Koster, M., Illyes, G., Zeller, H., and L. Sassman. "Robots Exclusion Protocol." RFC 9309, Internet Engineering Task Force, 2022. DOI: https://doi.org/10.17487/RFC9309 Official URL: https://www.rfc-editor.org/rfc/rfc9309

[7] MDN Web Docs. "Robots.txt - MDN Web Docs 用語集." https://developer.mozilla.org/ja/docs/Glossary/Robots.txt

[8] Python Software Foundation. "`html.parser` --- HTML と XHTML のシンプルなパーサー." Python 3 日本語ドキュメント. https://docs.python.org/ja/3/library/html.parser.html

[9] 近藤嘉雪. "Beautiful Soup 4.12.0 Documentation 日本語版." https://kondou.com/BS4/

## 更新ログ

- 2026-04-30: 初版作成。Beautiful Soup公式ドキュメント、PyPI、Soup Sieve、Python公式html.parser、Requests、RFC 9309、MDN日本語版、Beautiful Soup日本語訳を確認し、HTML解析、タグ・属性・テキスト抽出、CSSセレクタ、スクレイピング時の注意点を整理した。
