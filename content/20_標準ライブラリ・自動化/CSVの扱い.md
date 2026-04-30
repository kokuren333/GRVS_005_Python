---
title: "CSVの扱い"
description: "PythonのcsvモジュールとpandasでCSVを読み書きするときの、文字コード、区切り文字、ヘッダー、実務上の注意点を整理する。"
aliases:
  - "Python CSV"
  - "csvモジュール"
  - "pandas read_csv"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "csvモジュールとpandasでCSVを読み書きし、文字コード、区切り、ヘッダーを扱うにはどう整理すればよいか。"
source_policy: "RFC 4180、IANA、Python公式ドキュメント、PEP 305、pandas公式ドキュメントを一次情報として優先し、日本語確認にはPython公式日本語ドキュメントを用いる。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# CSVの扱い

## このノートの問い

PythonでCSVファイルを扱うとき、標準ライブラリの`csv`モジュールと`pandas`をどう使い分け、文字コード、区切り文字、ヘッダー行をどう指定すればよいかを整理する。対象は、表形式データをファイルとして読み書きし、あとで集計・変換・確認できるようにしたい初学者から中級者である。

## 先に要点

- CSVは広く使われる表形式データ交換形式だが、厳密に一つの実装だけで決まる形式ではなく、区切り文字、引用符、改行、ヘッダー有無などに差が出やすい[1][3]。
- 小さなCSVを1行ずつ処理するなら標準ライブラリの`csv.reader`、`csv.writer`、`DictReader`、`DictWriter`が向く。`csv`モジュールは行をリストまたは辞書として扱い、自動的な型変換は基本的に行わない[3]。
- CSVファイルを`csv`モジュールで開くときは、`open(..., newline='', encoding='utf-8')`のように、改行処理と文字コードを明示するのが安全である[3][6]。
- 列名を持つCSVは、`csv.DictReader`でヘッダーを辞書キーとして読むか、`csv.DictWriter(...).writeheader()`でヘッダーを書き出すと扱いやすい[3]。
- 表全体をデータ分析・集計・結合するなら`pandas.read_csv()`で`DataFrame`に読み、`DataFrame.to_csv()`で書き出す。`sep`、`header`、`names`、`encoding`、`index`を意識する[7][8]。
- 日本語CSVでは、保存元に合わせて`encoding='utf-8'`、BOM付きUTF-8なら`'utf-8-sig'`、Windows/Excel由来なら`'cp932'`を検討する。ただし、まずは相手システムが要求する文字コードを確認する。

## 背景

CSVは、スプレッドシート、データベース、Webサービス、業務システムの間で表形式データを交換するためによく使われる。RFC 4180はCSVの一般的な形式と`text/csv`メディアタイプを文書化しているが、情報提供RFCであり、全世界のCSV実装を一つに強制する標準ではない[1]。IANAのメディアタイプ登録でも`text/csv`はRFC 4180およびRFC 7111を参照している[2]。

Python公式ドキュメントも、CSVはRFC 4180以前から長く使われ、アプリケーションごとに微妙な差があるため、複数ソースのCSV処理では差異への対応が必要になると説明している[3]。したがって、CSVを「カンマで`split(',')`すればよいファイル」と考えるのは危険である。フィールド内にカンマ、改行、引用符が入ると、単純な文字列分割では壊れる。PEP 305も、単純なカンマ分割や正規表現だけでは実用上のCSVの角に耐えにくいため、専用APIが必要だと説明している[5]。

## 基本概念

### CSVの行・列・フィールド

CSVでは、1行が1レコード、区切り文字で分かれた各部分がフィールドとして扱われる。RFC 4180の一般形式では、各レコードは改行で区切られ、フィールドはカンマで区切られ、最初の行にヘッダーを置ける[1]。

```text
name,age,city
Aki,20,Tokyo
Mina,22,Osaka
```

ただし、実務ではタブ区切り、セミコロン区切り、パイプ区切り、Excel由来の独自挙動などもある。そのため、Pythonの`csv`モジュールでは`delimiter`、`quotechar`、`quoting`、`escapechar`などを指定できる[3]。

### 文字コード

CSVはテキストファイルなので、バイト列を文字列に変換するための文字コードが必要である。Pythonの`open()`は`encoding`引数で文字コードを指定でき、`csv`モジュールの公式例でも`encoding='utf-8'`の明示が示されている[3][6]。

```python
import csv

with open("people.csv", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

日本語CSVでよく問題になるのは、UTF-8、BOM付きUTF-8、Shift_JIS/CP932の混在である。Pythonのエンコーディング名としては、UTF-8は`"utf-8"`、BOM付きUTF-8を自然に扱いたい場合は`"utf-8-sig"`、Windows日本語環境由来のCSVでは`"cp932"`を試すことがある。ただし、推測で固定せず、配布元や取り込み先の仕様を確認するのが基本である。

### 改行と`newline=""`

`csv`モジュールでファイルオブジェクトを渡す場合、公式ドキュメントは`newline=''`で開くべきだとしている[3]。これは、CSVモジュール自身がCSV用の改行処理を行うためである。`newline=''`を指定しないと、引用符内の改行の解釈や、Windows系の改行で余分な`\r`が入る問題が起きうる[3]。

### ヘッダー

ヘッダーは列名を表す先頭行である。RFC 4180ではヘッダー行は任意で、通常のレコード行と同じ形式を持ち、各レコードと同じフィールド数を持つべきものとして説明されている[1]。Pythonでは、ヘッダーを単なる1行目のリストとして扱うことも、`DictReader`で列名として扱うこともできる[3]。

## 主要論点

### `csv.reader`で読む

ヘッダーなし、または行をリストとして処理したい場合は`csv.reader`を使う。返ってくる各行は文字列のリストであり、通常は自動的に`int`や`float`へ変換されない[3]。数値として使う場合は自分で変換する。

```python
import csv

with open("scores.csv", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)  # 1行目をヘッダーとして取り出す
    for row in reader:
        name = row[0]
        score = int(row[1])
        print(name, score)
```

区切り文字がカンマでない場合は`delimiter`を指定する。

```python
with open("scores.tsv", newline="", encoding="utf-8") as f:
    reader = csv.reader(f, delimiter="\t")
    for row in reader:
        print(row)
```

### `csv.writer`で書く

`csv.writer`は、リストやタプルのような行データをCSVとして書き出す。書き込みでも`newline=''`と`encoding`を明示する[3]。

```python
import csv

rows = [
    ["name", "age", "city"],
    ["Aki", 20, "Tokyo"],
    ["Mina", 22, "Osaka"],
]

with open("people.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

`csv.writer`は文字列以外の値を`str()`で文字列化して書き、`None`は空文字列として書く[3]。これは便利だが、読み戻したときに元の`None`と空文字列を区別できない点に注意する。

### `DictReader`と`DictWriter`でヘッダーを扱う

ヘッダー付きCSVでは、`DictReader`を使うと各行を辞書として読める。1行目が列名として使われるため、列番号ではなく列名で値を取り出せる[3]。

```python
import csv

with open("people.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], int(row["age"]))
```

辞書のリストを書き出す場合は`DictWriter`を使う。`fieldnames`は出力する列の順番を決め、`writeheader()`でヘッダー行を書く[3]。

```python
import csv

rows = [
    {"name": "Aki", "age": 20, "city": "Tokyo"},
    {"name": "Mina", "age": 22, "city": "Osaka"},
]

with open("people.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age", "city"])
    writer.writeheader()
    writer.writerows(rows)
```

`DictReader`と`DictWriter`は、[[dictの基礎]]をCSVの行データへ応用する道具として見ると理解しやすい。複数行をまとめて持つときは、辞書のリスト、つまり[[listの基礎]]と辞書の組み合わせになる。

### pandasで読む

CSV全体を表として扱い、列ごとの集計、フィルタ、結合、欠損値処理をしたい場合は`pandas.read_csv()`が向く。`read_csv()`はCSVを`DataFrame`として読み、`sep`または`delimiter`、`header`、`names`、`encoding`などを指定できる[7]。

```python
import pandas as pd

df = pd.read_csv("people.csv", encoding="utf-8")
print(df.head())
```

タブ区切りなら`sep="\t"`、ヘッダーがないCSVなら`header=None`と`names=[...]`を指定する。

```python
df = pd.read_csv(
    "scores.tsv",
    sep="\t",
    header=None,
    names=["name", "score"],
    encoding="utf-8",
)
```

`read_csv()`の`header`は既定で`"infer"`であり、列名行を推定的に扱う。明確な仕様があるファイルでは、`header=0`、`header=None`、`names=[...]`のように意図を明示すると後の読み間違いを減らせる[7]。

### pandasで書く

`DataFrame.to_csv()`は`DataFrame`をCSVへ書き出す。区切り文字は`sep`、文字コードは`encoding`、列名の出力は`header`、行インデックスの出力は`index`で指定する[8]。

```python
df.to_csv("people_out.csv", index=False, encoding="utf-8")
```

実務では`index=False`を忘れると、pandasの行番号インデックスが余分な列としてCSVに出ることが多い。行番号をデータとして渡したい場合以外は、まず`index=False`を検討する。

列名を書き換えて出力したいときは、`header`に文字列リストを渡せる[8]。

```python
df.to_csv(
    "people_out.csv",
    index=False,
    header=["名前", "年齢", "都市"],
    encoding="utf-8",
)
```

### `csv`モジュールとpandasの使い分け

`csv`モジュールは標準ライブラリだけで使え、1行ずつ処理できるため、巨大ファイルを逐次処理する、外部依存を増やしたくない、CSVの形式を細かく制御したい場合に向く。一方、pandasは`DataFrame`として列単位の処理ができるため、集計、欠損値処理、フィルタ、結合、統計的な確認に向く。

目安として、次のように選ぶ。

| 目的 | 向く道具 | 理由 |
|---|---|---|
| 1行ずつ変換する | `csv.reader` / `csv.writer` | メモリを抑えやすく、標準ライブラリだけで使える |
| ヘッダー名で行を処理する | `DictReader` / `DictWriter` | 行を辞書として扱える |
| 表全体を集計・加工する | `pandas.read_csv` / `to_csv` | 列単位の処理、欠損値、型推定、集計がしやすい |
| 相手システムのCSV方言に合わせる | `csv`またはpandasの`sep`・引用符関連引数 | 区切り文字、引用符、エスケープを明示できる |

## 信頼できるソースの読み方

この分野では、まずファイル形式とメディアタイプについてRFC 4180とIANA登録を確認する。RFC 4180はCSVの一般形式を文書化しているが、情報提供文書であるため、「すべてのCSVがこの通り」と断定する根拠にはしない[1][2]。

Pythonの実装上の使い方は、Python公式ドキュメントとPEP 305を優先する。特に`newline=''`、`DictReader`、`DictWriter`、`delimiter`、`quotechar`などの挙動はPython公式が一次情報である[3][5]。

pandasについては、Web記事ではなくpandas公式APIリファレンスを確認する。`read_csv()`と`to_csv()`は引数が多く、バージョンによって細部が変わるため、使っているpandasのバージョンに対応する公式ドキュメントを読むのがよい[7][8]。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントで`csv`モジュールの説明、`newline=''`、`encoding`指定、`DictReader` / `DictWriter`の説明を確認した[4]。内容は英語版公式ドキュメントと対応しており、用語確認や初学者向け説明には有用である。

pandasについては、公式の日本語翻訳よりも英語公式APIリファレンスのほうが一次情報として強い。日本語記事は多数あるが、バージョン差や個別環境の経験則が混ざりやすいため、このノートでは主要根拠にはしなかった。

## 限界と未解決問題

CSVは単純に見えるが、実際には相手システムの仕様に依存する部分が多い。区切り文字、引用符、改行、文字コード、ヘッダー有無、欠損値表現、日付形式、数値の小数点、Excelで開いたときの解釈などは、CSVだけでは完全には決まらない。

文字コードは特に事故が起きやすい。UTF-8で保存しても、取り込み先がCP932を期待していれば文字化けする。逆にCP932では、Unicodeの一部文字を表現できないことがある。したがって、「Pythonでは読めた」だけでなく、「相手が読める形式か」を確認する必要がある。

pandasは型推定を行うため、ID列の先頭ゼロが落ちる、日付のような文字列が解釈される、空欄が欠損値になる、といった変化が起きうる。必要なら`dtype={"id": "string"}`や`keep_default_na=False`など、型と欠損値の扱いを明示する。

## 次に学ぶべき概念

- ファイル入出力と`open()`
- 文字コード、UTF-8、BOM、CP932
- 改行コード、LF、CRLF
- `list`と`dict`による行データ表現
- pandasの`DataFrame`
- 欠損値、`NaN`、空文字列
- データ型推定と`dtype`
- TSV、JSON、Excelファイルとの使い分け
- データクレンジング
- CSVインジェクションなど、表計算ソフトで開くCSVの安全性

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[JSONの扱い]]
- [[loggingの基礎]]
- [[pathlibの使い方]]
- [[正規表現の基礎]]

今後の作成候補:

- 標準ライブラリ・自動化サブMOC
- CSVの扱いの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「標準ライブラリ・自動化」にこのノートを配置済み。
- 保存先: `20_標準ライブラリ・自動化/CSVの扱い.md`
- 将来、同カテゴリのノートが増えた場合は 標準ライブラリ・自動化サブMOC を作る。

## 参考文献

[1] Y. Shafranovich. "RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files." RFC Editor, 2005. https://www.rfc-editor.org/rfc/rfc4180 / DOI: https://doi.org/10.17487/RFC4180

[2] IANA. "Media Types." `text/csv` registration references RFC 4180 and RFC 7111. https://www.iana.org/assignments/media-types/media-types.xhtml

[3] Python Software Foundation. "csv -- CSV File Reading and Writing." Python 3.14 documentation. https://docs.python.org/3/library/csv.html

[4] Python Software Foundation. "csv --- CSV ファイルの読み書き." Python 3.14 日本語ドキュメント. https://docs.python.org/ja/3/library/csv.html

[5] Kevin Altis, Dave Cole, Andrew McNamara, Skip Montanaro, Cliff Wells. "PEP 305 -- CSV File API." Python Enhancement Proposals. https://peps.python.org/pep-0305/

[6] Python Software Foundation. "Built-in Functions: open()." Python 3.14 documentation. https://docs.python.org/3/library/functions.html#open

[7] pandas development team. "pandas.read_csv." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html

[8] pandas development team. "pandas.DataFrame.to_csv." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html

## 更新ログ

- 2026-04-30: 初版作成。CSV形式、`csv`モジュール、pandas、文字コード、区切り文字、ヘッダー、既存ノートリンク、MOC更新候補を整理。
