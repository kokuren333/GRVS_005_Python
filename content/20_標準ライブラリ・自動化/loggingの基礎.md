---
title: "loggingの基礎"
description: "Pythonでprintではなくloggingを使い、レベル、ファイル出力、実行ログを管理する基本を整理する。"
aliases:
  - "Python loggingの基礎"
  - "ロギングの基礎"
  - "実行ログの管理"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - logging
research_question: "Pythonでprintではなくloggingを使い、レベル、ファイル出力、実行ログを管理するには何を理解すればよいか。"
source_policy: "Python公式ドキュメント、PEP、NIST/OWASPのログ管理資料を優先し、日本語ではPython公式日本語訳とIPA資料で用語と実務上の注意を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# loggingの基礎

## このノートの問い

Pythonで処理の途中経過やエラーを確認したいとき、なぜ `print()` だけでは足りず、`logging` を使うべき場面があるのか。特に、ログレベル、ファイル出力、実行ログの残し方を、あとで調査できる形に整理する。

## 先に要点

- `print()` は利用者に見せる通常出力に向く。一方、プログラムの通常動作、障害調査、長時間処理の実行記録を残す用途では `logging` が向く。[1][9]
- `logging` では `DEBUG`、`INFO`、`WARNING`、`ERROR`、`CRITICAL` という重大度でログを分け、設定したしきい値以上のイベントだけを出力できる。[1][2]
- 基本形は、各モジュールで `logger = logging.getLogger(__name__)` を作り、アプリケーションの入口で `basicConfig()` や `dictConfig()` により出力先、レベル、フォーマットを設定する形である。[1][3]
- ファイルに残すなら、まず `basicConfig(filename="app.log", encoding="utf-8", level=logging.INFO)` が最小構成になる。実行ごとに上書きするか追記するかは `filemode` で決める。[1][9]
- 長く動く処理では、時刻、レベル、ロガー名、メッセージを含めると、あとから「いつ、どの処理で、何が起きたか」を追いやすい。[1][2]
- ログにはパスワード、アクセストークン、秘密鍵、過剰な個人情報をそのまま出さない。OWASPは機密値を除外、マスク、ハッシュ化、暗号化する対象として扱うよう示している。[7]
- セキュリティや運用の観点では、ログは生成するだけでなく、保存、保護、分析、廃棄まで含めて管理する対象である。[8][10]

## 背景

小さなスクリプトでは、途中確認に `print()` を入れるだけでも十分なことがある。しかし、処理が増えると「デバッグ用の出力と利用者向けの出力が混ざる」「エラー時だけ詳しく見たい」「ファイルに残したい」「本番では詳細ログを止めたい」といった要求が出る。`logging` は、こうした要求をコード全体で統一的に扱うための標準ライブラリである。[1][6]

PEP 282は、Python標準ライブラリにログ機構を入れる理由として、複数のライブラリが同じ仕組みに参加でき、アプリケーション全体のログを一貫して扱えることを挙げている。[6] つまり `logging` は単なる「高機能なprint」ではなく、アプリケーション、ライブラリ、外部モジュールのイベントを同じ形式で集めるための基盤である。

## 基本概念

### ログレベル

ログレベルは、イベントの重要度を表す。Python標準のレベルは、低い順に `DEBUG`、`INFO`、`WARNING`、`ERROR`、`CRITICAL` である。[1][2]

| レベル | 典型的な用途 |
|---|---|
| `DEBUG` | 変数の中身、分岐、詳細な診断情報 |
| `INFO` | 処理開始、処理完了、件数、通常の進捗 |
| `WARNING` | 動作は続くが、想定外または将来問題になりそうな状態 |
| `ERROR` | ある機能や処理単位が失敗した状態 |
| `CRITICAL` | プログラム継続が難しい重大障害 |

デフォルトのしきい値は `WARNING` なので、設定しないまま `logging.info()` を呼んでも表示されないことがある。[1] 初学者が「ログが出ない」と感じる場合は、まず `level=logging.INFO` や `level=logging.DEBUG` が設定されているかを確認する。

### logger、handler、formatter

`logging` は主に次の部品で動く。[1][2]

- `Logger`: アプリケーションコードが `logger.info(...)` のように呼ぶ入口。
- `Handler`: ログをコンソール、ファイル、メール、キューなどの出力先へ送る部品。
- `Formatter`: ログの見た目を決める部品。
- `Filter`: 出力するログをさらに絞り込む部品。

実務では、各ファイルの先頭付近に次の形を置くことが多い。

```python
import logging

logger = logging.getLogger(__name__)
```

`__name__` を使うと、ロガー名がパッケージやモジュールの階層に沿うため、どのファイル付近でログが出たかを追いやすい。[1][9]

### 最小構成

コンソールへログを出す最小例は次の通り。

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info("処理を開始します")
logger.warning("設定値が見つからないためデフォルトを使います")
```

ファイルへ出すなら、`filename` と `encoding` を指定する。

```python
import logging

logging.basicConfig(
    filename="app.log",
    encoding="utf-8",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

logger = logging.getLogger(__name__)
logger.info("処理を開始しました")
```

Python公式HOWTOは、ファイル出力例で `encoding="utf-8"` を指定できること、ログレベルがしきい値として働くこと、複数回実行すると既定ではファイルへ追記されることを示している。[1][9]

## 主要論点

### printとloggingの使い分け

`print()` は「コマンドラインツールの通常出力」には適している。たとえば、ユーザーが標準出力から結果を受け取りたいCLIでは `print(result)` が自然である。[1][9]

一方、プログラムの内部状態、実行経過、障害調査、例外を握りつぶした理由、バッチ処理の件数などは `logging` の対象である。ログなら、通常時は `INFO` だけ、本番障害時は `DEBUG` まで増やす、エラー以上だけ別ファイルへ送る、といった制御ができる。[1][3]

### basicConfigは入口で一度設定する

`basicConfig()` はルートロガーの基本設定を行う簡易APIである。公式HOWTOは、ロガーの `debug()` や `info()` などを呼ぶ前に `basicConfig()` を呼ぶべきだと説明している。[1]

```python
def main() -> None:
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s %(message)s",
    )
    run_job()
```

ライブラリや個別モジュールの中で勝手に `basicConfig()` を呼ぶと、アプリケーション全体の設定を奪ってしまうことがある。設定は「プログラムの入口」で行い、各モジュールは `getLogger(__name__)` でログを出すだけにするのが扱いやすい。[1][5]

### 実行ログに入れる情報

実行ログには、少なくとも次の情報を入れると後から追跡しやすい。

```python
format="%(asctime)s %(levelname)s %(name)s %(message)s"
```

- `asctime`: いつ起きたか。
- `levelname`: どの重要度か。
- `name`: どのロガー、つまりどのモジュール付近か。
- `message`: 何が起きたか。

さらにWebアプリやジョブ基盤では、リクエストID、ジョブID、ユーザーIDのような相関IDがあると、複数行のログを同じ処理単位として追える。ただし、本人を直接識別できる情報や秘密情報を入れる場合は、必要性、保存期間、アクセス権限を検討する必要がある。[7][8]

### 変数は引数として渡す

ログメッセージでは、次のようにフォーマット文字列と値を分ける。

```python
logger.info("processed rows: %s", row_count)
```

公式HOWTOは、変数データをログに入れる方法として、メッセージ文字列にフォーマット指定を置き、引数として値を渡す形を説明している。[1][9] これは、ログがそのレベルで出力されないときに不要な文字列整形を避けやすい点でも都合がよい。特に値の計算自体が重い場合は、`logger.isEnabledFor(logging.DEBUG)` で確認してから計算する方法が公式HOWTOで示されている。[1]

### 例外はlogger.exceptionで残す

例外を捕まえてログに残すときは、例外ハンドラ内で `logger.exception(...)` を使うと、メッセージに加えて例外情報も出力される。[1][2]

```python
try:
    run_job()
except Exception:
    logger.exception("job failed")
    raise
```

ここで `raise` しているのは、ログを残したあとに失敗を呼び出し元へ伝えるためである。`except Exception: logger.exception(...); pass` のようにすると、失敗が外から見えなくなる場合がある。失敗を無視する設計にするなら、なぜ無視してよいのかを `INFO` や `WARNING` で明示する。

### ファイルの肥大化にはローテーションを考える

`basicConfig(filename=...)` は単一ファイルに出すには簡単だが、長期間動くプログラムではファイルが増え続ける。標準ライブラリには `RotatingFileHandler` や `TimedRotatingFileHandler` があり、サイズや時刻に応じてログファイルを切り替えられる。[4]

```python
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

handler = RotatingFileHandler(
    "app.log",
    maxBytes=1_000_000,
    backupCount=5,
    encoding="utf-8",
)
handler.setFormatter(logging.Formatter(
    "%(asctime)s %(levelname)s %(name)s %(message)s"
))
logger.addHandler(handler)

logger.info("application started")
```

実務では、ログの保存期間、容量、圧縮、削除、監査要件も考える。NIST SP 800-92は、ログ管理を生成、送信、保存、分析、廃棄まで含むプロセスとして扱う。[8]

### 設定が大きくなったらdictConfigを使う

出力先が複数ある、コンソールとファイルでレベルを変える、フォーマットを複数用意する、といった段階では `logging.config.dictConfig()` が読みやすい。[3][5]

```python
import logging
import logging.config

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "standard": {
            "format": "%(asctime)s %(levelname)s %(name)s %(message)s"
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "level": "INFO",
            "formatter": "standard",
        },
        "file": {
            "class": "logging.FileHandler",
            "level": "DEBUG",
            "formatter": "standard",
            "filename": "app.log",
            "encoding": "utf-8",
        },
    },
    "root": {
        "level": "DEBUG",
        "handlers": ["console", "file"],
    },
}

logging.config.dictConfig(LOGGING)
logger = logging.getLogger(__name__)
logger.info("configured logging")
```

`dictConfig()` のスキーマでは、`version`、`formatters`、`handlers`、`loggers`、`root` などを辞書で指定する。[3] 設定が外部ファイル化されると、本番と開発でログレベルや出力先を変えやすくなる。

### ログに出してはいけないもの

ログは便利だが、残るからこそ危険でもある。OWASP Logging Cheat Sheetは、アクセストークン、セッションID、パスワード、データベース接続文字列、暗号鍵、過剰な個人情報などをログに直接記録しない対象として挙げている。[7]

悪い例:

```python
logger.info("login token=%s password=%s", token, password)
```

改善例:

```python
logger.info("login failed: user_id=%s reason=%s", user_id, reason)
```

ログは障害調査のための証跡であり、秘密情報の保管場所ではない。必要な識別子だけを残し、機密値はマスク、ハッシュ化、または記録しない設計にする。[7][8]

## 信頼できるソースの読み方

このテーマでは、Pythonの挙動はPython公式ドキュメントを一次資料として読む。`Logging HOWTO` は入門、`logging` APIリファレンスはクラスやメソッドの正確な仕様、`logging.config` は設定辞書の仕様、`logging.handlers` はファイルローテーションなどの出力先仕様を確認する資料である。[1][2][3][4]

設計思想はPEP 282が有用である。なぜ標準ライブラリにログ機構が必要だったか、ロガー、ハンドラ、レベル、フォーマッタという構成がなぜ採られたかを確認できる。[6]

ログ管理の安全性はPython固有ではないため、OWASP Logging Cheat SheetやNIST SP 800-92のような一般的なログ管理資料をあわせて読む。特に、何をログに含めるか、何を除外するか、保存・保護・廃棄をどう考えるかは、ライブラリの使い方だけでは決まらない。[7][8]

## 日本語ソースで確認した点

Python公式日本語ドキュメントのLogging HOWTOで、`print()` と `logging` の使い分け、標準ログレベル、ファイル出力、`basicConfig()` の `filename`、`encoding`、`filemode`、`format` の説明を確認した。[9]

IPAの「ログ記録による証跡確保とログ自体の漏えい対策」では、ログ記録を運用上の主要イベントの時系列記録として扱い、業務ログとセキュリティログを分けて説明している。資料自体は古いアーカイブだが、ログが障害復旧、侵害兆候の検出、証拠収集・解析に使われるという基本的な考え方の確認に使える。[10]

## 限界と未解決問題

このノートはPython標準ライブラリの `logging` 入門に絞っている。構造化ログ、JSONログ、クラウドログ基盤、OpenTelemetry、分散トレーシング、監査ログ、ログ改ざん対策、保存期間設計は扱いきれていない。

また、セキュリティログや個人情報を含むログは、組織の規程、法令、契約、運用体制に依存する。Pythonのコード例だけを真似るのではなく、実際のプロジェクトではログの閲覧権限、保管場所、マスキング、削除手順まで決める必要がある。[7][8]

## 次に学ぶべき概念

- `logging.handlers.RotatingFileHandler`
- `logging.config.dictConfig`
- JSON形式の構造化ログ
- `logger.exception()` と例外処理
- `__name__` とモジュール階層
- ログローテーションと保存期間
- セキュリティログと監査ログ
- 個人情報と秘密情報のマスキング
- OpenTelemetry
- バッチ処理の実行ログ設計

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[CSVの扱い]]
- [[JSONの扱い]]
- [[pathlibの使い方]]
- [[正規表現の基礎]]

今後の作成候補:

- 標準ライブラリ・自動化サブMOC
- loggingの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「標準ライブラリ・自動化」にこのノートを配置済み。
- 保存先: `20_標準ライブラリ・自動化/loggingの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 標準ライブラリ・自動化サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "Logging HOWTO." Python 3.14.4 documentation. https://docs.python.org/3/howto/logging.html

[2] Python Software Foundation. "`logging` - Logging facility for Python." Python 3.14.4 documentation. https://docs.python.org/3/library/logging.html

[3] Python Software Foundation. "`logging.config` - Logging configuration." Python 3.14.4 documentation. https://docs.python.org/3/library/logging.config.html

[4] Python Software Foundation. "`logging.handlers` - Logging handlers." Python 3.14.4 documentation. https://docs.python.org/3/library/logging.handlers.html

[5] Python Software Foundation. "Logging Cookbook." Python 3.14.4 documentation. https://docs.python.org/3/howto/logging-cookbook.html

[6] Vinay Sajip and Trent Mick. "PEP 282 - A Logging System." Python Enhancement Proposals. https://peps.python.org/pep-0282/

[7] OWASP Foundation. "Logging Cheat Sheet." OWASP Cheat Sheet Series. https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html

[8] Karen Kent and Murugiah Souppaya. "Guide to Computer Security Log Management." NIST Special Publication 800-92. https://doi.org/10.6028/NIST.SP.800-92

[9] Python Software Foundation. "Logging HOWTO." Python 3.14.4 ドキュメント 日本語版. https://docs.python.org/ja/3/howto/logging.html

[10] 独立行政法人 情報処理推進機構. "第4章 1.ログ記録による証跡確保とログ自体の漏えい対策." IPAアーカイブ. https://www.ipa.go.jp/archive/security/vuln/programming/cc/chapter4/cc4-1.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、PEP 282、OWASP Logging Cheat Sheet、NIST SP 800-92、Python公式日本語訳、IPA資料を確認し、`logging` のレベル、ファイル出力、実行ログ管理の基礎を整理した。
