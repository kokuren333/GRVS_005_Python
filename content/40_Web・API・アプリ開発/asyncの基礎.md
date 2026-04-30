---
title: "asyncの基礎"
description: "Pythonのasync/await、イベントループ、I/O待ち、同期処理との違いを整理する。"
aliases:
  - "asyncioの基礎"
  - "Python async await"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/非同期処理
research_question: "async/await、イベントループ、I/O待ち、同期処理との違いをどう整理すればよいか。"
source_policy: "Python公式ドキュメント、PEP 3156、PEP 492を一次資料として優先し、日本語確認にはPython公式日本語ドキュメントを使う。実装上の注意はasyncio公式の開発ガイド、I/O多重化はselectors公式文書、CPU処理とスレッドの注意はCPython公式GIL説明で補う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# asyncの基礎

## このノートの問い

Pythonで `async def`、`await`、`asyncio`、イベントループという語が出てきたとき、何が「非同期」で、何が「並列」ではないのか。特に、I/O待ちが多い処理と、通常の同期処理・CPU計算中心の処理では、どのように使い分ければよいのかを整理する。

## 先に要点

- `asyncio` は `async/await` 構文を使って並行処理を書くためのPython標準ライブラリで、特にI/Oバウンドなネットワーク処理に向いている[1]。
- `async def` で定義した関数は、呼び出しただけでは本体が実行されず、コルーチンオブジェクトを返す。実行するには `await` するか、`asyncio.create_task()` などでTaskとしてスケジュールする必要がある[2]。
- `await` は「ここで結果を待つ」という意味だが、同期処理の `time.sleep()` のようにスレッド全体を止めるのではなく、そのコルーチンを一時停止し、イベントループが他のTaskやI/O処理を進められるようにする[2][6]。
- イベントループはasyncioアプリケーションの中核で、非同期Task、コールバック、ネットワークI/O、サブプロセス処理を動かす[3]。
- asyncioの並行性は基本的に協調的であり、イベントループは同じスレッド内で一度に1つのTaskを実行する。Taskが `await` で待機すると、別のTaskが進められる[2]。
- CPUを長時間占有する処理やブロッキングI/Oをイベントループ上で直接実行すると、他のTaskやI/Oが遅れる。必要なら `run_in_executor()`、`asyncio.to_thread()`、プロセスプールなどに逃がす[4]。
- `async` は「速くなる魔法」ではない。待ち時間の多い処理を重ねて進めやすくする設計であり、CPU計算を同時に速くする目的なら別の並列化手段を検討する[4][8]。

## 背景

通常の同期処理では、コードは上から順番に進む。たとえばHTTPリクエストを送ってレスポンスを待つ、ファイルを読む、データベースから結果を受け取る、といった箇所では、処理が返ってくるまで次の行に進まない。この単純さは大きな利点だが、待ち時間が多い処理を大量に扱うと、プログラムは「CPUで計算している」のではなく「外部I/Oを待っている」時間を多く使う。

非同期処理は、この待ち時間を別の処理に使うための書き方である。Pythonの `asyncio` は、コルーチン、Task、Future、イベントループを組み合わせて、単一スレッド内でも複数のI/O待ち処理を重ねて進められるようにする[1][2]。この設計はPEP 3156で標準ライブラリの非同期I/O基盤として提案され、PEP 492で `async` / `await` 構文が導入された[5][6]。

## 基本概念

### 同期処理

同期処理では、関数呼び出しが終わるまで呼び出し元は待つ。次の例では、1件目の取得が終わってから2件目を取得する。

```python
import requests

def fetch_two():
    a = requests.get("https://example.com/a", timeout=10).text
    b = requests.get("https://example.com/b", timeout=10).text
    return a, b
```

この形は読みやすく、例外処理も追いやすい。一方で、外部サーバーの応答待ちが長い場合、待っている間に同じスレッドで別のリクエストを進めることはできない。`requests` は同期的なHTTPクライアントなので、asyncioのイベントループ上でそのまま多用すると、イベントループを止める原因になる。

### コルーチン

`async def` で定義した関数はコルーチン関数である。呼び出すと通常の戻り値ではなくコルーチンオブジェクトが作られ、そのままでは実行されない[2]。

```python
async def get_number():
    return 42

coro = get_number()  # この時点では本体は完了していない
```

コルーチンを実行する典型的な入口は `asyncio.run()` である。

```python
import asyncio

async def main():
    value = await get_number()
    print(value)

asyncio.run(main())
```

### await

`await` は、await可能なオブジェクトの完了を待ち、その結果を受け取る式である。PEP 492では、`await` はコルーチンの実行を一時停止し、待っているawaitableが完了したら結果を返して再開する構文として定義された[6]。

重要なのは、`await` が「プログラム全体を止める」ではなく「いまのコルーチンをいったん譲る」点である。たとえば `await asyncio.sleep(1)` は現在のTaskを一時停止し、イベントループが他のTaskを実行できるようにする[2]。

### Task

Taskは、コルーチンをイベントループ上で並行実行するためにスケジュールしたものだ。`asyncio.create_task(coro)` はコルーチンをTaskとして登録し、近いうちに実行されるようにする[2]。

```python
import asyncio

async def download(name, seconds):
    await asyncio.sleep(seconds)
    return f"{name} done"

async def main():
    task_a = asyncio.create_task(download("a", 2))
    task_b = asyncio.create_task(download("b", 2))

    result_a = await task_a
    result_b = await task_b
    print(result_a, result_b)

asyncio.run(main())
```

ここでは2つのTaskが「同時にCPUで走る」のではない。片方が `await` で待っている間に、もう片方へ制御が移る。asyncio公式文書は、このスケジューリングを協調的スケジューリングとして説明している[2]。

### イベントループ

イベントループは、asyncioアプリケーションの中心である。Taskやコールバックを実行し、ネットワークI/Oやサブプロセスを処理する[3]。アプリケーションを書く側は、通常は `asyncio.run()` のような高水準APIを使えばよく、低水準の `loop` オブジェクトを直接操作する機会は少ない[3]。

内部的には、イベントループは「実行できるTaskを進める」「I/Oが準備できたかを見る」「タイマーやコールバックを処理する」といった仕事を繰り返す。Pythonの `selectors` モジュールは、複数のファイルオブジェクトについてI/O可能状態を待つ高水準I/O多重化APIを提供しており、イベントループ実装の背景にある考え方を理解する助けになる[7]。

## 主要論点

### asyncはI/O待ちに効く

asyncioは、公式文書でもI/Oバウンドで高水準の構造化ネットワークコードに適していると説明されている[1]。典型例は、複数URLへのHTTPリクエスト、WebSocket接続、チャットサーバー、データベースアクセス、外部API呼び出しなどである。こうした処理では、CPUで計算している時間より、ネットワークや相手サーバーの応答を待つ時間が長くなりやすい。

同期処理では、待ち時間中に同じ処理の流れが止まる。asyncでは、待ち時間に `await` を置くことで、イベントループが別のTaskへ制御を渡せる。これにより、1つひとつのI/Oが速くなるわけではないが、複数のI/O待ちを重ねられる。

### asyncはCPU処理を自動で速くしない

CPUを長時間使う関数をasync関数の中で直接呼ぶと、その関数が終わるまでイベントループは他のTaskを進められない。asyncio公式の開発ガイドは、CPUバウンドなブロッキングコードを直接呼ぶと、すべての並行TaskやI/O処理が遅れると警告している[4]。

CPythonでは、通常のビルドではGILがあり、Pythonオブジェクトを操作するにはGILを保持する必要がある[8]。そのため、CPU計算を速くしたい場合は、asyncioだけではなく、アルゴリズム改善、NumPyのようなC実装に処理を渡す、`ProcessPoolExecutor`、マルチプロセス、専用の並列計算基盤などを検討する。

### ブロッキング処理を混ぜると詰まる

イベントループ上で次のような処理を直接呼ぶと、他のTaskの実行が止まる。

```python
import time

async def bad():
    time.sleep(3)  # イベントループを止める
```

asyncio内で待ち時間を表すなら、次のように `asyncio.sleep()` を使う。

```python
import asyncio

async def good():
    await asyncio.sleep(3)  # 他のTaskに制御を渡せる
```

既存の同期ライブラリをどうしても使う場合は、`asyncio.to_thread()` や `loop.run_in_executor()` で別スレッド・別プロセスへ逃がす選択肢がある[2][4]。ただし、同期ライブラリを大量にスレッドへ逃がす設計は、接続数、キャンセル、タイムアウト、スレッド数の管理が難しくなるため、非同期対応ライブラリを使う設計と比較する必要がある。

### create_taskとawaitの違い

`await coro()` は、そのコルーチンが終わるまで現在のコルーチンの次の行へ進まない。一方、`asyncio.create_task(coro())` はコルーチンをTaskとしてスケジュールし、あとで `await task` して結果を回収できる[2]。

```python
async def sequential():
    await download("a", 2)
    await download("b", 2)

async def concurrent():
    a = asyncio.create_task(download("a", 2))
    b = asyncio.create_task(download("b", 2))
    await a
    await b
```

前者は「aが終わってからb」、後者は「aとbをスケジュールして、待ち時間を重ねる」という違いになる。ただし、Taskを作りっぱなしにして結果や例外を回収しないと、失敗が見落とされる。実務では `asyncio.gather()` や、Python 3.11以降なら `TaskGroup` のような構造化された管理を検討する[2]。

### エラー、キャンセル、タイムアウトも設計に含める

非同期処理では、複数の処理が重なって進むため、エラー処理を「最後にまとめて考える」と破綻しやすい。Taskの例外は必ず回収する。外部I/Oにはタイムアウトを設定する。途中で不要になったTaskはキャンセルできるようにする。asyncio公式文書はTaskのキャンセルやタイムアウトAPIを提供しており、Taskが `CancelledError` を受け取る仕組みも説明している[2]。

特に外部API呼び出しでは、[[APIを使う]]、[[requestsの基礎]]で扱うようなステータスコード、リトライ、レート制限、タイムアウトの考え方がそのまま関係する。asyncにしたからといって、外部サービスの制限やエラー処理が不要になるわけではない。

## 信頼できるソースの読み方

Pythonのasyncを調べるときは、まずPython公式ドキュメントを一次資料として読む。`asyncio` の概要ページで用途を確認し、コルーチンとTaskのページで `async def`、awaitable、Task、Futureの関係を押さえ、イベントループのページで低水準APIの位置づけを確認する[1][2][3]。

言語仕様に近い背景を確認したい場合は、PEP 3156とPEP 492を読む。PEP 3156はasyncioモジュールの設計背景、PEP 492は `async` / `await` 構文、awaitable、非同期コンテキストマネージャ、非同期イテレータの導入意図を確認する資料である[5][6]。

実装上の落とし穴は、公式の「Developing with asyncio」を優先する。特に、ブロッキングコード、スレッドとの関係、未awaitコルーチン、デバッグモードは、入門記事より公式ガイドのほうが信頼できる[4]。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントの `asyncio --- 非同期 I/O` と `Event loop` を確認した。日本語版でも、asyncioは `async/await` 構文を使って並行処理を書くライブラリであり、I/Oバウンドで高水準のネットワークコードに適していること、イベントループが非同期Taskやコールバック、ネットワークI/Oを処理する中核であることが説明されている[9][10]。

ただし、日本語訳は英語原文に対する訳語確認として使い、細かいバージョン差やAPI変更は英語版の最新公式ドキュメントを優先して確認する。たとえばイベントループポリシーの非推奨化や、バージョンごとのTask関連APIの差分は、英語版の該当バージョン文書で確認するのが安全である。

## 限界と未解決問題

このノートはasync/awaitの概念整理を目的にしており、特定の非同期HTTPクライアント、Webフレームワーク、データベースドライバの使い方までは扱わない。実務では、`aiohttp`、`httpx`、FastAPI、SQLAlchemyのasync対応など、利用するライブラリごとのライフサイクル、接続プール、タイムアウト、キャンセル動作を別途確認する必要がある。

また、asyncioの動作はPythonバージョンによって変化してきた。`TaskGroup`、タイムアウトAPI、イベントループポリシー、Windowsのイベントループ実装などは、対象バージョンの公式文書で確認する必要がある。学習段階では `asyncio.run()`、`async def`、`await`、`create_task()`、`gather()`、タイムアウト、キャンセルを先に押さえ、低水準イベントループAPIは後回しでよい。

## 次に学ぶべき概念

- コルーチン関数とコルーチンオブジェクト
- awaitable、Task、Future
- `asyncio.run()`
- `asyncio.create_task()`
- `asyncio.gather()`
- `asyncio.TaskGroup`
- タイムアウトとキャンセル
- 非同期HTTPクライアント
- I/OバウンドとCPUバウンド
- スレッド、プロセス、GIL

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- asyncの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/asyncの基礎.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`asyncio` — Asynchronous I/O." Python 3.14.4 documentation. https://docs.python.org/3/library/asyncio.html

[2] Python Software Foundation. "Coroutines and Tasks." Python 3.14.4 documentation. https://docs.python.org/3/library/asyncio-task.html

[3] Python Software Foundation. "Event Loop." Python 3.14.4 documentation. https://docs.python.org/3/library/asyncio-eventloop.html

[4] Python Software Foundation. "Developing with asyncio." Python documentation. https://docs.python.org/3/library/asyncio-dev.html

[5] Guido van Rossum. "PEP 3156 - Asynchronous IO Support Rebooted: the 'asyncio' Module." Python Enhancement Proposals. https://peps.python.org/pep-3156/

[6] Yury Selivanov. "PEP 492 - Coroutines with async and await syntax." Python Enhancement Proposals. https://peps.python.org/pep-0492/

[7] Python Software Foundation. "`selectors` — High-level I/O multiplexing." Python documentation. https://docs.python.org/3/library/selectors.html

[8] Python Software Foundation. "Thread State and the Global Interpreter Lock." Python 3.14.4 documentation. https://docs.python.org/3/c-api/threads.html

[9] Python Software Foundation. "`asyncio` --- 非同期 I/O." Python 3.14.3 日本語ドキュメント. https://docs.python.org/ja/3/library/asyncio.html

[10] Python Software Foundation. "Event loop." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/library/asyncio-eventloop.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式文書、PEP 3156、PEP 492、公式日本語ドキュメントを確認し、既存ノートへのリンクとMOC更新候補を整理。
