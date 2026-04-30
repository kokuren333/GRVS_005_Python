---
title: "SeleniumとPlaywright"
description: "Pythonからブラウザを自動操作するときのSeleniumとPlaywrightの違い、動的ページ、待機、スクリーンショット、フォーム操作の基本を整理する。"
aliases:
  - "SeleniumとPlaywright"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
research_question: "ブラウザ自動操作、動的ページ、待機、スクリーンショット、フォーム操作をPythonで扱うとき、SeleniumとPlaywrightをどう理解し使い分けるべきか。"
source_policy: "Selenium公式ドキュメント、Playwright公式Pythonドキュメント、W3C WebDriver仕様、MDN、公式日本語訳または信頼できる日本語訳を優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# SeleniumとPlaywright

## このノートの問い

ブラウザ自動操作をPythonから行うとき、SeleniumとPlaywrightは何が違い、動的ページ、待機、スクリーンショット、フォーム操作では何に注意すべきかを整理する。特に、単に「クリックして入力する」だけでなく、JavaScriptで後から変化するページ、非同期通信、表示待ち、要素の安定性、保存したスクリーンショットの再現性まで含めて、実務で壊れにくい自動化の考え方をまとめる。

## 先に要点

- Seleniumは、W3C WebDriverという標準化されたブラウザ遠隔操作プロトコルを軸にした自動化ツールであり、主要ブラウザ・多言語・既存テスト資産との互換性が強い[1][2]。
- Playwrightは、ロケーター、アクション前の自動待機、ブラウザコンテキスト、スクリーンショット、ネットワークまわりの機能を統合的に扱いやすくした比較的新しい自動化ツールで、動的ページのテストやスクレイピング補助に向く[5][6][7]。
- 動的ページで最も重要なのは「何秒待つか」ではなく、「何の状態になったら次へ進むか」を明示することである。Seleniumでは明示的待機、Playwrightではロケーターと自動待機・期待条件を中心に組み立てる[3][6]。
- フォーム操作では、Seleniumは要素を探して `send_keys()`、`click()`、`clear()` などを使う。Playwrightは `get_by_label()` や `get_by_role()` でユーザー視点のロケーターを作り、`fill()`、`check()`、`select_option()` などを使う[4][7]。
- スクリーンショットはデバッグ用にも証跡用にも便利だが、アニメーション、Cookieバナー、日時、広告、レスポンシブ幅などで揺れやすい。Playwrightはページ全体・要素単位のスクリーンショットを公式に扱いやすく、SeleniumもWebDriverのスクリーンショット機能を持つ[8][9]。
- Python学習の流れでは、ブラウザ自動操作は `pathlib`、例外処理、パッケージ管理、ファイル保存、JSON/CSV、HTTPの理解とつながる。既存ノートでは [[Python学習の全体像]]、[[packageの基礎]]、[[moduleとimport]]、[[file I_Oの基礎]]、[[errorの読み方]] と接続しやすい。

## 背景

ブラウザ自動操作は、WebアプリのE2Eテスト、業務画面の操作補助、画面キャプチャ、フォーム入力の検証、動的ページの確認などで使われる。HTMLを単純にHTTPで取得するだけなら `requests` やHTTPクライアントで足りるが、ログイン後にJavaScriptでDOMが変わる画面、クリック後に非同期で表示が変わる画面、ブラウザ上でしか生成されないUI状態を扱う場合は、実ブラウザまたはブラウザ相当の実行環境を操作する必要がある。

Seleniumは長く使われてきたブラウザ自動化の代表で、WebDriver標準に基づく「外部プロセスからブラウザを遠隔操作する」モデルを中心にしている[1][2]。一方、PlaywrightはMicrosoftが開発する自動化ライブラリで、Python、JavaScript/TypeScript、Java、.NETなどから、Chromium、Firefox、WebKitを操作できる。Playwrightの設計では、ロケーターが常に最新のDOM状態を解決し、クリックや入力の前に可視性・有効性・安定性などを自動確認するため、動的ページで書く待機コードが少なくなりやすい[5][6]。

## 基本概念

### WebDriver

WebDriverは、ユーザーエージェント、つまりブラウザを外部プログラムから調査・制御するためのW3C仕様である。仕様は、プラットフォームにも言語にも依存しないワイヤープロトコルとして、DOM要素の探索・操作やブラウザ動作の制御を定義している[1]。Selenium WebDriverは、この標準と各ブラウザのドライバーを通して、Chrome、Firefox、Edgeなどを操作する。

### WebDriver BiDi

従来のWebDriver ClassicはHTTPのリクエスト・レスポンス型の操作が中心だった。WebDriver BiDiは、WebSocketを使う双方向・イベント駆動のブラウザ自動化プロトコルとして標準化が進んでおり、ログ、ネットワーク、スクリプト実行、ブラウザイベントの購読などをより自然に扱う方向にある[10]。SeleniumもBiDiやCDP関連機能を扱うが、CDPはChrome DevTools由来で安定した横断標準ではないため、Selenium公式は標準ベースのBiDiを長期的な代替として位置づけている[10]。

### Locator

ロケーターは「どの要素を操作するか」を表す。Seleniumでは `By.ID`、`By.NAME`、`By.CSS_SELECTOR`、`By.XPATH` などで要素を見つける。Playwrightでは `page.get_by_role()`、`page.get_by_label()`、`page.get_by_text()`、`page.get_by_test_id()` など、ユーザーから見た意味やテスト用属性に近いロケーターが推奨される[5]。DOM構造に深く依存するCSSやXPathは、HTMLの少しの変更で壊れやすい。

### 待機

ブラウザ自動操作で失敗しやすい原因は、コードが実行された時点でページ側の準備がまだ終わっていないことである。Selenium公式は、暗黙的待機と明示的待機を説明しつつ、両者を混ぜると予測しにくい待ち時間になると警告している[3]。Playwrightは、クリックや入力の前に対象が一意で、見えていて、安定し、イベントを受け取れ、有効であるかなどを自動で確認する[6]。

## 主要論点

### Seleniumを選びやすい場面

Seleniumは、既存のE2Eテスト資産がある、複数言語・複数ブラウザ・Selenium Gridを含む既存インフラに乗せたい、WebDriver標準に基づく互換性を重視したい場面で選びやすい[2]。企業や長期運用のテスト環境では、Seleniumの利用実績と周辺エコシステムが大きな利点になる。

Pythonでの基本形は次のようになる。

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://example.com/login")

wait = WebDriverWait(driver, 10)
email = wait.until(EC.visibility_of_element_located((By.NAME, "email")))
email.clear()
email.send_keys("user@example.com")

driver.find_element(By.NAME, "password").send_keys("secret")
driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

wait.until(EC.url_contains("/dashboard"))
driver.save_screenshot("dashboard.png")
driver.quit()
```

この例では、固定秒数の `sleep()` ではなく、「email入力欄が表示された」「URLがdashboardを含む」という状態を待っている。動的ページでは、このように状態を待つほうが壊れにくい[3]。

### Playwrightを選びやすい場面

Playwrightは、動的ページのE2Eテスト、モダンなフロントエンドの操作、ページ全体や要素単位のスクリーンショット、ユーザー視点のロケーター、並列テスト、ブラウザコンテキストによる分離を重視する場面で使いやすい。公式Pythonドキュメントでは、ロケーターが自動待機と再試行性の中心だと説明されており、`get_by_role()` や `get_by_label()` のようなロケーターが推奨されている[5]。

Pythonの同期APIで書くと次のようになる。

```python
from playwright.sync_api import sync_playwright, expect

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://example.com/login")

    page.get_by_label("Email").fill("user@example.com")
    page.get_by_label("Password").fill("secret")
    page.get_by_role("button", name="Sign in").click()

    expect(page).to_have_url(lambda url: "/dashboard" in url)
    page.screenshot(path="dashboard.png", full_page=True)
    browser.close()
```

Playwrightでは、`click()` や `fill()` の前に対象要素の操作可能性が自動確認されるため、Seleniumより待機コードが短くなることが多い[6][7]。ただし、ネットワーク応答、特定のトースト表示、バックエンド処理完了など、アプリ固有の完了条件は明示的に待つ必要がある。

### 動的ページでの待機設計

動的ページでは、待機条件を次の順で考えると整理しやすい。

1. ナビゲーション完了を待つ。
2. 操作対象の要素がDOMに存在することを待つ。
3. 操作対象が表示され、クリックや入力を受け付ける状態を待つ。
4. 操作後の結果、たとえばURL、見出し、一覧件数、成功メッセージ、API応答を待つ。
5. スクリーンショットやデータ取得の前に、画面の揺れが収まる条件を待つ。

Seleniumでは `WebDriverWait` と expected conditions を中心にする。Playwrightではロケーター操作の自動待機に任せられる部分は任せ、`expect(locator).to_be_visible()`、`expect(page).to_have_url()`、`page.wait_for_response()` など、結果条件を補う。どちらでも「3秒待つ」のような固定待機は最後の手段にする。

### フォーム操作の基本

フォーム操作では、テキスト入力、チェックボックス、ラジオボタン、セレクトボックス、ファイルアップロード、送信ボタンが中心になる。Selenium公式は、要素操作の基本コマンドとして click、send keys、clear、submit、selectを挙げている[4]。Playwright公式は、`fill()`、`check()`、`select_option()`、`set_input_files()` などのフォーム操作APIを示している[7]。

実務では、次の方針が重要になる。

- ラベルやアクセシブル名で探せるなら、CSSの深い階層指定より優先する。
- 入力後すぐ送信するのではなく、バリデーションメッセージやボタン有効化を確認する。
- パスワード、APIキー、個人情報をコードに直書きしない。
- ファイルアップロードは、テスト用の小さな固定ファイルを用意する。
- 送信後は、URL、成功メッセージ、DB状態、一覧表示など、結果を検証する。

### スクリーンショットの基本

Playwrightは `page.screenshot(path="screenshot.png")`、`full_page=True`、要素ロケーターの `screenshot()` などを公式に提供している[8]。SeleniumもWebDriverの `takeScreenshot` / `save_screenshot` 系の機能で画面キャプチャを保存でき、WebDriver仕様上もスクリーンショット取得が定義されている[9]。

証跡としてスクリーンショットを残すなら、次の点を決めておく。

- ビューポートサイズを固定する。
- ログイン状態、言語、タイムゾーン、Cookie同意状態を固定する。
- 日時、広告、アニメーション、ランダム表示を可能な範囲で抑える。
- ファイル名に対象ページ、条件、日時を含める。
- エラー時スクリーンショットと通常証跡スクリーンショットを分ける。

スクリーンショットは「テストに合格した証明」ではなく、「その時点の画面状態を確認する材料」である。自動テストとしては、見出し、URL、フォーム値、要素数、レスポンスなどの検証も併用する。

## 信頼できるソースの読み方

この分野では、一次資料として公式ドキュメントと標準仕様を優先する。SeleniumについてはSelenium公式ドキュメント、W3C WebDriver仕様、MDNのWebDriver解説が強い根拠になる[1][2][3][4]。PlaywrightについてはPlaywright公式Pythonドキュメントを優先し、ロケーター、自動待機、入力、スクリーンショットの該当ページを見る[5][6][7][8]。

個人ブログやチュートリアルは、インストール手順や小さなサンプルを理解する補助には役立つが、バージョン差、古いAPI、暗黙的待機と明示的待機の混在、`time.sleep()` 多用などが残っている場合がある。記事を読むときは、対象バージョン、公式ドキュメントとの整合性、最終更新日、コードが現在のAPIに合っているかを確認する。

## 日本語ソースで確認した点

Seleniumは公式サイトに日本語ドキュメントがあり、特に待機ページで、ブラウザ自動操作ではページ状態とSeleniumコードの競合が不安定なテストの主要因になること、暗黙的待機と明示的待機を混ぜると待ち時間が予測しにくくなることを確認した[3]。

Playwrightについては、公式本体は英語ドキュメントを一次資料とした。日本語では Playwright ドキュメントの翻訳サイトで自動待機、ロケーター、スクリーンショット項目を確認できたが、主張の根拠としては英語の公式ドキュメントを優先し、日本語訳は用語確認の補助に留める[5][6][8]。

## 限界と未解決問題

SeleniumとPlaywrightのどちらが常に優れている、という結論にはできない。既存環境、対象ブラウザ、CI、チームのスキル、必要なデバッグ機能、テスト対象の設計で選択が変わる。特にWebDriver BiDiは発展中であり、ブラウザ実装やライブラリ側の対応状況は変わるため、実装時点の公式ドキュメントを確認する必要がある[10]。

また、ブラウザ自動操作はWebサイトの利用規約、robots.txt、アクセス頻度、個人情報の扱い、ログイン認証、二要素認証に関わることがある。スクレイピング補助として使う場合でも、技術的に可能かどうかと、実行してよいかどうかは別問題として扱うべきである。

## 次に学ぶべき概念

- HTMLフォームとアクセシブル名
- CSSセレクターとXPath
- DOMとShadow DOM
- JavaScriptの非同期処理
- HTTPリクエストとレスポンス
- Cookie、セッション、ログイン状態
- 例外処理とリトライ
- pytestによるE2Eテスト
- CIでのヘッドレスブラウザ実行
- テストデータ管理
- スクリーンショット差分テスト
- WebDriver BiDi
- Chrome DevTools Protocol

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[asyncの基礎]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- SeleniumとPlaywrightの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/SeleniumとPlaywright.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] W3C. "WebDriver." W3C Recommendation / Living Technical Report. https://www.w3.org/TR/webdriver/

[2] Selenium Project. "WebDriver." Selenium Documentation. https://www.selenium.dev/documentation/webdriver/

[3] Selenium Project. "Waiting Strategies." Selenium Documentation. https://www.selenium.dev/documentation/webdriver/waits/ / 日本語版: https://www.selenium.dev/ja/documentation/webdriver/waits/

[4] Selenium Project. "Interacting with web elements." Selenium Documentation. https://www.selenium.dev/documentation/webdriver/elements/interactions/

[5] Microsoft Playwright. "Locators | Playwright Python." https://playwright.dev/python/docs/locators

[6] Microsoft Playwright. "Auto-waiting | Playwright Python." https://playwright.dev/python/docs/actionability

[7] Microsoft Playwright. "Actions | Playwright Python." https://playwright.dev/python/docs/input

[8] Microsoft Playwright. "Screenshots | Playwright Python." https://playwright.dev/python/docs/screenshots

[9] Selenium Project. "WebDriver API: takeScreenshot." Selenium JavaScript API Reference. https://www.selenium.dev/selenium/docs/api/javascript/WebDriver.html

[10] W3C. "WebDriver BiDi." W3C Working Draft. https://www.w3.org/TR/webdriver-bidi/ / Selenium Project. "Chrome DevTools Protocol." https://www.selenium.dev/documentation/webdriver/bidi/cdp/

## 更新ログ

- 2026-04-30: 初版作成。Selenium、Playwright、WebDriver、WebDriver BiDi、待機、フォーム操作、スクリーンショット、既存ノートリンク、MOC更新候補を整理。
