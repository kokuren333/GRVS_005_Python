---
title: "datetimeの基礎"
description: "Pythonのdatetimeで日付、時刻、timezone、文字列変換、差分計算、pandas datetimeとの接続を整理する。"
aliases:
  - "datetime"
  - "Python datetime"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - datetime
research_question: "日付、時刻、timezone、文字列変換、差分計算、pandas datetimeとの接続をどう整理すればよいか。"
source_policy: "Python公式ドキュメント、PEP、IANA/RFC、pandas公式ドキュメントを一次資料として優先し、日本語確認にはPython公式日本語ドキュメントを使う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# datetimeの基礎

## このノートの問い

Pythonで日付や時刻を扱うとき、`date`、`time`、`datetime`、`timedelta`、`timezone`、`zoneinfo`、`strftime`/`strptime`、pandasの`Timestamp`や`to_datetime`はどのように役割分担しているのか。特に、timezoneを持たない日時と持つ日時、文字列との変換、差分計算、pandas時系列データへの接続を、実務で混乱しにくい形で整理する。

## 先に要点

- Python標準の`datetime`モジュールは、日付の`date`、時刻の`time`、日付時刻の`datetime`、差分の`timedelta`、timezone情報の`tzinfo`/`timezone`を提供する[1]。
- `datetime`は「timezone情報を持つ aware」と「持たない naive」に分かれる。UTCや世界各地の時刻を扱う処理では、naiveな日時を暗黙のローカル時刻として扱わない設計が重要である[1]。
- 固定オフセットのtimezoneには`datetime.timezone`、IANA timezone databaseに基づく地域timezoneには`zoneinfo.ZoneInfo`を使う。`zoneinfo`はPython 3.9で標準ライブラリに入った[3][4]。
- 文字列化は`strftime()`、文字列からの解析は`strptime()`が基本だが、フォーマット未指定や区切りなしの文字列は曖昧になりやすい。入出力ではISO 8601/RFC 3339に近い明示的な形式を優先する[1][7]。
- 差分は`timedelta`で表す。単純な「24時間」と、カレンダー上の「翌日」「翌月」は同じではない。pandasでは`Timedelta`と`DateOffset`の違いとしても現れる[1][8]。
- pandasでは単一の日時に`Timestamp`、列やインデックスには`DatetimeIndex`/`datetime64`系のdtypeを使う。文字列列の変換には`pd.to_datetime()`を使い、失敗時の扱い、`format`、`utc`、`unit`を明示するのが安全である[8][9][10]。

## 背景

プログラム内の日付時刻は、見た目には「2026-04-30 10:00」のような文字列に見える。しかし実際には、少なくとも次の4つを分けて考える必要がある。

1. カレンダー上の日付: 2026年4月30日
2. 時計上の時刻: 10時00分00秒
3. どの地域・オフセットの時刻か: UTC、日本標準時、America/New_Yorkなど
4. どの形式で保存・通信・表示するか: Pythonオブジェクト、ISO 8601風文字列、Unix epoch秒、pandas列など

`datetime`のつまずきは、多くの場合「日付時刻そのもの」と「表示文字列」と「timezone」を同じものとして扱うことから起きる。Python公式ドキュメントも、`datetime`モジュールは日付時刻の算術を支援しつつ、主眼は出力フォーマットや属性抽出の効率的な操作にあると説明している[1]。

## 基本概念

### `date`、`time`、`datetime`

`date`は年月日だけを持つ。誕生日、請求日、営業日、祝日など、「時刻」が不要な対象に使う[1]。

```python
from datetime import date

d = date(2026, 4, 30)
print(d.year, d.month, d.day)
```

`time`は時分秒マイクロ秒を持つが、特定の日付からは独立している。毎日9時に開始する、といった時刻だけのルールに向く[1]。

```python
from datetime import time

t = time(9, 30)
```

`datetime`は`date`と`time`を合わせた型で、特定の日付の特定時刻を表す[1]。

```python
from datetime import datetime

dt = datetime(2026, 4, 30, 9, 30, 0)
```

### naive datetime と aware datetime

`datetime`や`time`は、timezone情報を持つかどうかでnaive/awareに分かれる。`datetime`では、`tzinfo`が`None`ではなく、かつ`utcoffset()`が`None`を返さない場合にawareとみなされる[1]。

```python
from datetime import datetime, timezone

naive = datetime(2026, 4, 30, 9, 30)
aware_utc = datetime(2026, 4, 30, 9, 30, tzinfo=timezone.utc)
```

実務では、「timezoneなしの`datetime`をUTCのつもりで保存する」より、「UTCなら`timezone.utc`を付ける」ほうが安全である。Python公式ドキュメントも、naiveな`datetime`は多くのメソッドでローカル時刻として扱われるため、UTCの特定時刻を表すにはaware datetimeを使うことを推奨している[1]。

### `timezone` と `zoneinfo`

`datetime.timezone`は、UTCからの固定オフセットを表す。UTCや「常に+09:00」のような単純なオフセットには使える[1]。

```python
from datetime import datetime, timezone, timedelta

jst_fixed = timezone(timedelta(hours=9))
dt = datetime(2026, 4, 30, 9, 30, tzinfo=jst_fixed)
```

一方、地域のtimezoneは夏時間や制度変更を含むため、固定オフセットだけでは不十分なことがある。Python 3.9以降では、IANA timezone databaseを使う`zoneinfo.ZoneInfo`が標準ライブラリで提供される[3][4]。

```python
from datetime import datetime
from zoneinfo import ZoneInfo

tokyo = ZoneInfo("Asia/Tokyo")
ny = ZoneInfo("America/New_York")

dt_tokyo = datetime(2026, 4, 30, 9, 30, tzinfo=tokyo)
dt_ny = dt_tokyo.astimezone(ny)
```

Windowsなど、システム側にIANA timezone databaseがない環境では、`zoneinfo`が利用するデータ源として`tzdata`パッケージへの依存を宣言することが推奨される[3]。

### DST、曖昧な時刻、`fold`

夏時間の終了時などには、同じ壁時計上の時刻が2回現れることがある。PEP 495は、このような曖昧なローカル時刻を区別するために`fold`属性を導入した[5]。通常の入門段階では`fold`を直接操作する機会は少ないが、海外のログ、予約、金融、交通、IoTデータなどでは「存在しない時刻」「2回ある時刻」が問題になる。

### 文字列変換: `isoformat()`、`strftime()`、`strptime()`

人間に見せるための表示と、プログラムで再読込するための保存形式は分ける。`datetime.isoformat()`はISO 8601風の文字列を返し、`fromisoformat()`で読み戻せる形式を扱える[1]。

```python
from datetime import datetime, timezone

dt = datetime(2026, 4, 30, 9, 30, tzinfo=timezone.utc)
s = dt.isoformat()
parsed = datetime.fromisoformat(s)
```

任意の表示形式が必要なときは`strftime()`、文字列を指定フォーマットで読むときは`strptime()`を使う[1]。

```python
from datetime import datetime

dt = datetime(2026, 4, 30, 9, 30)
text = dt.strftime("%Y-%m-%d %H:%M:%S")
parsed = datetime.strptime(text, "%Y-%m-%d %H:%M:%S")
```

注意点は、`strptime()`で指定しなかった要素には既定値が入ること、ロケール依存の月名・曜日名は環境差が出ること、区切りなしの文字列は曖昧になりやすいことである[1]。APIやログでは、RFC 3339のように日付、時刻、UTCオフセットを明示する形式を採用すると、別システムとの接続で解釈を揃えやすい[7]。

### 差分計算: `timedelta`

2つの`date`や`datetime`の差は`timedelta`になる。`timedelta`は日数、秒、マイクロ秒に正規化され、時間・分・週などの指定も内部的にはそこへ変換される[1]。

```python
from datetime import datetime, timedelta

start = datetime(2026, 4, 30, 9, 30)
end = datetime(2026, 5, 2, 12, 0)

delta = end - start
print(delta.days)
print(delta.total_seconds())

next_week = start + timedelta(days=7)
```

`delta.seconds`は「日数部分を除いた秒」なので、総秒数が必要なら`total_seconds()`を使う[1]。また、timezoneをまたぐ計算では、naiveとawareを混ぜない。処理の基準をUTCに寄せ、表示時にローカルtimezoneへ変換する設計が安定しやすい。

### pandas datetime との接続

pandasでは、単一日時を`Timestamp`、複数日時を`DatetimeIndex`やSeriesのdatetime dtypeとして扱う。`Timestamp`はPythonの`datetime.datetime`に相当し、多くの場合に相互運用できるpandas側の日時型である[10]。

```python
import pandas as pd

ts = pd.Timestamp("2026-04-30 09:30:00", tz="Asia/Tokyo")
py_dt = ts.to_pydatetime()
```

CSVなどから読み込んだ文字列列は、`pd.to_datetime()`で変換する[9]。

```python
import pandas as pd

df = pd.DataFrame({
    "created_at": ["2026-04-30 09:30:00", "2026-05-01 10:00:00"],
})

df["created_at"] = pd.to_datetime(
    df["created_at"],
    format="%Y-%m-%d %H:%M:%S",
    errors="raise",
)
```

Unix epoch秒やミリ秒を読む場合は`unit`を明示する。UTCに揃えるなら`utc=True`を指定する[9]。

```python
df = pd.DataFrame({"ts": [1777512600, 1777599000]})
df["created_at"] = pd.to_datetime(df["ts"], unit="s", utc=True)
```

pandasのtimezone処理では、naiveな日時にtimezoneを「付ける」操作は`tz_localize()`、awareな日時を別timezoneへ「変換する」操作は`tz_convert()`である。pandas公式ユーザーガイドは、時系列データのtimezone処理、曖昧な時刻、存在しない時刻、`Timedelta`と`DateOffset`の違いを明示している[8]。

```python
rng = pd.date_range("2026-04-30 09:30", periods=3, freq="h")
tokyo = rng.tz_localize("Asia/Tokyo")
utc = tokyo.tz_convert("UTC")
```

## 主要論点

### 1. 日付時刻オブジェクトと文字列を混同しない

`datetime`オブジェクトは計算・比較・変換のための値であり、文字列は表示・保存・通信のための表現である。計算前に文字列へしてしまうと、大小比較や差分計算が壊れやすい。基本は「入力時にparseし、内部では日時型で持ち、出力時にformatする」である。

### 2. timezoneなしを「たぶんローカル」や「たぶんUTC」にしない

naive datetimeは、コードの読み手に「これはどのtimezoneの時刻か」を伝えない。Pythonの一部メソッドはnaive datetimeをローカル時刻として扱うため、UTCのつもりでnaive datetimeを使うと、実行環境によって結果が変わる可能性がある[1]。

実務上の方針は次のように分けるとよい。

- 日付だけで十分: `date`
- ローカル業務ルールとしての時刻だけ: `time`
- 保存・通信・ログ・イベント時刻: UTCのaware `datetime`
- ユーザー表示: `astimezone()`で対象地域へ変換
- 地域timezoneが必要: `ZoneInfo("Asia/Tokyo")`のようにIANA名を使う

### 3. 固定オフセットと地域timezoneは違う

`+09:00`は固定オフセットであり、`Asia/Tokyo`は地域timezoneである。現在の日本標準時では実務上同じ結果になりやすいが、一般には地域timezoneは歴史的変更や夏時間ルールを含む。IANA timezone databaseは、実世界の地域timezone規則を扱う代表的なデータ源であり、Pythonの`zoneinfo`もそこに基づく[3][6]。

### 4. `timedelta(days=1)`は「24時間」であって、常に「カレンダー上の翌日」と同義ではない

夏時間がある地域では、ある日の翌日同時刻までが23時間や25時間になることがある。pandas公式ユーザーガイドも、`Timedelta(days=1)`は絶対時間としての24時間、`DateOffset(days=1)`はカレンダー上の翌日という違いを例示している[8]。標準の`datetime`で考えるときも、「経過時間」と「カレンダー上の単位」を分ける。

### 5. pandasでは「列全体」の変換と型を意識する

Python標準の`datetime`は単一オブジェクトの操作に向く。一方、pandasでは列全体をdatetime dtypeに変換してから、`.dt`アクセサ、リサンプリング、期間抽出、timezone変換を行う。`object`型の文字列列のまま処理すると、ソート、欠損、集計、可視化で意図しない結果になりやすい。

## 信頼できるソースの読み方

この分野では、一次資料として次を優先する。

- Python標準の挙動: Python公式ドキュメント、Python公式日本語ドキュメント、PEP
- timezone設計: PEP 495、PEP 615、IANA timezone database
- 文字列形式: RFC 3339などの公開仕様
- pandas連携: pandas公式User GuideとAPI reference

個人ブログやQ&Aは具体例の理解には有用だが、`datetime`やpandasはバージョンで挙動や推奨が変わるため、仕様・APIの根拠としては公式資料に戻るのが安全である。特にpandas 3.0系では`to_datetime()`の引数や非推奨項目が過去版と異なるため、使っているpandasのバージョンの公式ドキュメントを確認する。

## 日本語ソースで確認した点

Python公式日本語ドキュメントで、`datetime`モジュールが日付や時刻を操作するためのクラスを提供すること、`date`、`time`、`datetime`、`timedelta`、`tzinfo`、`timezone`の役割、naive/awareの区別、`strftime()`/`strptime()`の位置づけを確認した[2]。

また、Python公式日本語ドキュメントの`zoneinfo`ページで、`zoneinfo`がIANA timezone databaseをサポートする具体的なtimezone実装であり、システムのtimezoneデータまたはPyPIの`tzdata`を利用することを確認した[3]。pandasについては公式の日本語ドキュメントが主要資料としては確認できなかったため、pandas公式英語ドキュメントを優先した。

## 限界と未解決問題

このノートは入門者向けの整理であり、次の論点は深掘りしていない。

- うるう秒の扱い。Pythonの`datetime`は通常の時刻操作でうるう秒を直接表現する設計ではない[1]。
- 各国の法制度変更による将来timezoneの不確実性。pandas公式ドキュメントも、将来のtimezone変換は各政府のルール変更により保証できない場合があると注意している[8]。
- 高頻度データや金融データにおけるナノ秒精度、取引所カレンダー、営業日カレンダー。
- データベース側の`timestamp with time zone`/`timestamp without time zone`の差異。
- 分散システムでのクロック同期、NTP、イベント順序、ログ相関。

## 次に学ぶべき概念

- ISO 8601とRFC 3339
- Unix epochとPOSIX timestamp
- UTC、固定オフセット、IANA timezone name
- naive datetimeとaware datetime
- `zoneinfo.ZoneInfo`
- DST、ambiguous time、nonexistent time、`fold`
- `strftime`/`strptime`のフォーマットコード
- `timedelta`とカレンダー単位の違い
- pandasの`Timestamp`、`DatetimeIndex`、`.dt`アクセサ
- pandasの`tz_localize()`と`tz_convert()`
- pandasの`Timedelta`と`DateOffset`
- データベースのtimestamp型

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- datetimeの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/datetimeの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "`datetime` - Basic date and time types." Python Documentation. https://docs.python.org/3/library/datetime.html

[2] Python Software Foundation. "`datetime` --- 基本的な日付と時間の型." Python 公式日本語ドキュメント. https://docs.python.org/ja/3/library/datetime.html

[3] Python Software Foundation. "`zoneinfo` --- IANA タイムゾーンのサポート." Python 公式日本語ドキュメント. https://docs.python.org/ja/3/library/zoneinfo.html ; English version: https://docs.python.org/3/library/zoneinfo.html

[4] Paul Ganssle. "PEP 615 - Support for the IANA Time Zone Database in the Standard Library." Python Enhancement Proposals. https://peps.python.org/pep-0615/

[5] Alexander Belopolsky and Tim Peters. "PEP 495 - Local Time Disambiguation." Python Enhancement Proposals. https://peps.python.org/pep-0495/

[6] Internet Assigned Numbers Authority. "Time Zone Database." https://www.iana.org/time-zones ; "Theory and pragmatics of the tz code and data." https://data.iana.org/time-zones/tzdb/theory.html

[7] G. Klyne and C. Newman. "RFC 3339: Date and Time on the Internet: Timestamps." IETF. https://www.rfc-editor.org/rfc/rfc3339

[8] pandas development team. "Time series / date functionality." pandas User Guide. https://pandas.pydata.org/docs/user_guide/timeseries.html

[9] pandas development team. "`pandas.to_datetime`." pandas API reference. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html

[10] pandas development team. "`pandas.Timestamp`." pandas API reference. https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timestamp.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、Python公式日本語ドキュメント、PEP 495/615、IANA timezone database、RFC 3339、pandas公式ドキュメントを確認し、日付、時刻、timezone、文字列変換、差分計算、pandas datetimeとの接続を整理した。
