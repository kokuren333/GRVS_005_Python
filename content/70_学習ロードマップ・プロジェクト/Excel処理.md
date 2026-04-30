---
title: "Excel処理"
description: "PythonでExcelファイルを扱うときのopenpyxl、pandas、シート、セル、書式、複数ファイル処理の使い分けを整理する。"
aliases:
  - "Excel処理"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
research_question: "PythonでExcelファイルを処理するとき、openpyxl、pandas、シート、セル、書式、複数ファイル処理をどう整理して使い分けるべきか。"
source_policy: "openpyxl、pandas、XlsxWriter、Python標準ライブラリ、Microsoft Excel仕様、Office Open XML標準を優先し、日本語ではPython公式日本語ドキュメントと信頼できる技術解説を補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Excel処理

## このノートの問い

PythonでExcelファイルを処理するとき、`openpyxl`、`pandas`、シート、セル、書式、複数ファイル処理をどう整理して使い分けるべきかをまとめる。ここでのExcel処理は、`.xlsx`/`.xlsm`を読み書きする業務自動化、表データの集計、帳票の整形、複数ブックの一括処理を想定する。

## 先に要点

- 表データを読み込んで抽出・結合・集計するなら、まず`pandas.read_excel()`でDataFrame化する。pandasはExcelファイルをDataFrameへ読み込み、単一シート、複数シート、全シートを指定できる[1]。
- セル単位の値、数式、罫線、色、列幅、シート名、既存ブックのレイアウトを触るなら`openpyxl`を使う。openpyxlはワークブック、ワークシート、セルを直接扱い、セル参照や`iter_rows()`で範囲を走査できる[2]。
- pandasの`to_excel()`はDataFrameをExcelへ出力する入口だが、複数シート出力には`ExcelWriter`を使う。既存ファイル名に書き出すとデフォルトでは上書きになる点に注意する[3]。
- 書式を細かく制御したい場合、pandasだけで完結させず、`openpyxl`または`XlsxWriter`のワークブック/ワークシート機能を使う。XlsxWriter公式も、pandas出力後に下層のworkbook/worksheetへアクセスしてグラフ、条件付き書式、列書式などを適用する流れを示している[4]。
- openpyxlのセルスタイルは共有オブジェクトとして扱われ、割り当て後に直接変更できない。意図しない副作用を避けるため、変更したい場合は新しい`Font`などを再代入する[5]。
- 複数ファイル処理では`pathlib.Path.glob()`/`rglob()`で対象ファイルを列挙し、順序が必要なら`sorted()`する。Python公式日本語ドキュメントは、glob結果の順序は任意で、必要ならソートすべきだと説明している[6]。
- Excelにはワークシートの行列数、セル文字数、セルスタイル数などの上限がある。Microsoftは1シートあたり1,048,576行、16,384列、セル書式/スタイル65,490などの制限を示している[7]。

## 背景

PythonのExcel処理で混乱しやすいのは、「Excelファイル」が単なる表データではなく、シート、セル、数式、書式、結合セル、フィルタ、グラフ、マクロ、外部リンクなどを含む複合的な文書だからである。DataFrameで扱うべき問題と、Excel文書の構造を直接操作すべき問題を分けないと、処理が複雑になる。

大まかな判断基準は次の通り。

| やりたいこと | 第一候補 | 理由 |
|---|---|---|
| 表を読み、列選択、欠損処理、結合、集計をする | pandas | DataFrame操作が強い |
| セルA1、B2などを直接読み書きする | openpyxl | ワークブック/ワークシート/セルを直接扱える |
| 既存テンプレートの書式を保ちつつ値を入れる | openpyxl | 既存`.xlsx`を開いてセル値・スタイルを操作しやすい |
| DataFrameを複数シートに出力する | pandas + ExcelWriter | DataFrame単位でシート出力しやすい |
| 出力Excelにグラフ、条件付き書式、列書式を付ける | pandas + XlsxWriter/openpyxl | pandas出力後にエンジン固有機能を使う |
| フォルダ内の複数Excelを一括処理する | pathlib + pandas/openpyxl | ファイル列挙と処理本体を分けられる |

## 基本概念

### ブック、シート、セル

Excelファイルは通常、ワークブック、ワークシート、セルの階層で考える。openpyxlでは`Workbook()`でブックを作成し、少なくとも1つのワークシートが作られる。`wb.active`でアクティブシートを取得し、`create_sheet()`でシートを追加し、`wb["シート名"]`で名前からシートを取得できる[2]。

セルは`ws["A4"]`のようなA1表記、または`ws.cell(row=4, column=2, value=10)`のような行列番号でアクセスできる[2]。範囲を処理するときは、むやみに巨大範囲のセルを作らず、`iter_rows()`や`values_only=True`を使って必要な範囲だけを読むのが基本である。openpyxlは未作成セルをアクセス時に作るため、空セルを大量に走査すると不要なセルオブジェクトをメモリ上に作ることがある[2]。

### pandasのExcel入出力

pandasでは`pd.read_excel()`がExcelファイルをDataFrameへ読み込む入口である。`sheet_name`にはシート名、0始まりの位置、リスト、`None`を指定でき、`None`では各シートのDataFrameを持つ辞書が返る[1]。読み込み時には`usecols`、`header`、`index_col`、`dtype`、`converters`、`skiprows`、`nrows`などで、Excel上の見た目を分析用の表へ変換する。

出力は`DataFrame.to_excel()`を使う。単一DataFrameを`.xlsx`へ保存するだけならファイル名を渡せばよいが、複数シートへ書く場合は`ExcelWriter`を作り、各DataFrameに異なる`sheet_name`を指定する[3]。pandas公式User Guideは、`.xlsx`出力では利用可能なら`xlsxwriter`、なければ`openpyxl`が使われ、`ExcelWriter`で複数DataFrameを別シートへ書けることを示している[8]。

### 書式とスタイル

openpyxlの書式は、`Font`、`PatternFill`、`Border`、`Alignment`、`number_format`などをセルに設定する。openpyxl公式は、セルスタイルは共有され、割り当て後に直接変更できないと説明している。これは、1つのスタイル変更が多数セルへ波及する副作用を防ぐためである[5]。

したがって、既存セルのフォントだけを変えたい場合は、既存オブジェクトを破壊的に変更するのではなく、新しい`Font`を作って再代入する。複数セルに同じ書式を使うなら、必要に応じて`copy`やNamedStyleを使い、セルごとに大量のユニークスタイルを作りすぎない。Excel自体にもセル書式/スタイル数の上限があるため、帳票生成ではスタイルを使い回す設計が重要である[7]。

### 複数ファイル処理

複数ファイル処理は、ファイル列挙とExcel処理を分離する。

```python
from pathlib import Path
import pandas as pd

input_dir = Path("data")
files = sorted(input_dir.glob("*.xlsx"))

frames = []
for path in files:
    df = pd.read_excel(path, sheet_name="売上")
    df["source_file"] = path.name
    frames.append(df)

all_df = pd.concat(frames, ignore_index=True)
all_df.to_excel("merged.xlsx", index=False)
```

`Path.glob()`の結果順は任意なので、処理順や出力の再現性が必要なら`sorted()`を挟む[6]。サブフォルダまで読むなら`rglob("*.xlsx")`を使えるが、`**`を含むglobは大きなディレクトリツリーでは時間がかかる点にも注意する[6]。

## 主要論点

### 確立している点

Excel処理は、表データ処理とExcel文書操作を分けて設計するのが安定する。pandasはExcelファイルをDataFrameとして読み書きし、列選択、型変換、欠損処理、結合、集計に向く[1]。openpyxlはワークブック、ワークシート、セル、スタイルを直接扱えるため、既存テンプレートへの値差し込みやセル書式の調整に向く[2][5]。

複数シート出力はpandasの`ExcelWriter`が基本である。pandas公式は、複数シートに書くにはExcelWriterを作成し、各DataFrameに一意の`sheet_name`を指定して保存する必要があると説明している[3]。出力後の細かな整形では、XlsxWriterまたはopenpyxlのオブジェクトへアクセスする方が明快である[4]。

### 有力な使い分け

日常業務では、次の3パターンを使い分けるとよい。

1. 読み込み・集計型: `pandas.read_excel()`で読み、`concat`、`merge`、`groupby`で処理し、`to_excel()`で出す。
2. 帳票差し込み型: `openpyxl.load_workbook()`でテンプレートを開き、指定セルに値を書き、必要な書式を維持して保存する。
3. レポート生成型: pandasでDataFrameを作り、`ExcelWriter`で出力し、XlsxWriter/openpyxlで列幅、数値書式、条件付き書式、グラフを付ける。

この分け方にすると、pandasでセル書式を無理に制御する、openpyxlで表集計を手作業で実装する、といった遠回りを避けやすい。

### 実務上の注意

既存ファイルを上書きする処理は必ずバックアップまたは別名保存にする。openpyxlの`Workbook.save()`は既存ファイルを警告なしに上書きする[2]。pandasの`ExcelWriter`も既存ファイル名を指定するとデフォルトのwrite modeで上書きになる[3]。

Excel上の「見た目」とデータとしての値は一致しないことがある。日付、数値の桁、先頭ゼロ、通貨、パーセント、空白、結合セル、数式セルは、読み込み時に型や欠損としてどう扱うかを明示する。数式については、openpyxlの`load_workbook()`には`data_only`などのフラグがあり、数式そのものを読むか、Excelが最後に保存した計算結果を読むかが変わる[2]。

`.xlsm`を扱う場合はマクロに注意する。openpyxlはVBA要素の保持を指定できるが、保持されたVBAを編集するわけではない[2]。また、Microsoftのファイル形式一覧では`.xlsx`はOpen XML Workbook、`.xlsm`はOpen XML Workbook Macro Enabledとして区別される[9]。

### 避けるべき断定

「Excel処理は全部pandasでよい」「書式があるなら全部openpyxlでよい」とは言い切れない。pandasは表データ処理に強いが、Excel文書の細部を完全に制御する道具ではない。openpyxlはセル操作に強いが、大量データの集計や結合をDataFrameなしで書くとコードが読みにくくなる。

また、`.xlsx`はOffice Open XML系のファイルであり、openpyxlも仕様に沿う実装を重視しているが、Excelファイル内の全要素を読み書きできるわけではない。openpyxl公式は、既存ファイルを開いて同名保存すると図形など一部要素が失われる可能性を警告している[2]。

## 信頼できるソースの読み方

この分野では、ライブラリ公式ドキュメントを最優先にする。`pandas.read_excel()`、`DataFrame.to_excel()`、`ExcelWriter`はpandas公式API ReferenceとUser Guideを確認する。セル、シート、スタイル、既存ブックの読み書きはopenpyxl公式ドキュメントを確認する。pandas出力に複雑な書式やグラフを足す場合は、XlsxWriter公式のpandas連携資料が実装上の根拠になる[1][2][3][4][8]。

Excelの上限やファイル形式は、Microsoft Support/Microsoft Learnを確認する。`.xlsx`/`.xlsm`の背景にはOffice Open XML標準があり、仕様レベルの確認が必要ならECMA-376も参照候補になる[7][9][10]。

日本語の技術ブログは、手順の理解や用語確認には役立つが、ライブラリの仕様、引数、対応ファイル形式、上書き挙動、バージョン差は公式ドキュメントで照合する。特にpandas 3系、openpyxl 3系、Python 3.14系では、古い記事のコードがそのまま最適とは限らない。

## 日本語ソースで確認した点

日本語では、Python公式日本語ドキュメントの`pathlib`と`csv`を確認した。`pathlib.Path.glob()`/`rglob()`は、ファイル列挙結果が任意順であるため、必要なら`sorted()`すること、`**`を含む再帰的globがディレクトリツリー全体を訪問することを確認した[6]。`csv`モジュールの日本語ドキュメントでは、CSVがスプレッドシートやデータベース間の一般的なインポート/エクスポート形式だが、アプリケーション間で微妙な差が出ること、Excel生成CSVを扱うためのdialectがあることを確認した[11]。

日本語のopenpyxl解説記事も確認したが、本文の主要根拠には置かなかった。理由は、セル書式や数値書式の具体例は有用でも、ライブラリ仕様とバージョン差はopenpyxl公式ドキュメントの方が一次性が高いからである。

## 限界と未解決問題

このノートはExcel処理の全体整理であり、各ライブラリの全APIを網羅しない。ピボットテーブル、Power Query、Excelマクロ、外部リンク、グラフの完全再現、保護されたブック、巨大ファイルのストリーミング処理は別ノートで扱うべきである。

また、Excelファイルは作成元アプリケーションによって互換性の癖が出る。Excel本体、LibreOffice、Google Sheets、業務システム、RPAツールが生成したファイルでは、同じ`.xlsx`でも細部が異なることがある。重要な業務処理では、サンプルファイルだけでなく本番に近い複数ファイルで読み書きテストを行う。

## 次に学ぶべき概念

- DataFrame
- `read_excel()`と`to_excel()`
- `ExcelWriter`
- `openpyxl.Workbook`と`Worksheet`
- セル番地と行列番号
- `iter_rows()`と`values_only`
- セルスタイル、NamedStyle、数値書式
- 結合セルと欠損値
- `pathlib.Path.glob()`と`rglob()`
- `pd.concat()`と複数ファイル結合
- CSVとExcelの違い
- `.xlsx`、`.xlsm`、`.xls`の違い
- Office Open XML
- 帳票テンプレート設計

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]
- [[Python分析ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- Excel処理の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/Excel処理.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] pandas development team. "pandas.read_excel." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html

[2] openpyxl. "Tutorial." openpyxl 3.1.3 documentation. https://openpyxl.readthedocs.io/en/stable/tutorial.html

[3] pandas development team. "pandas.DataFrame.to_excel." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_excel.html

[4] John McNamara. "Working with Pandas and XlsxWriter." XlsxWriter documentation. https://xlsxwriter.readthedocs.io/working_with_pandas.html

[5] openpyxl. "Working with styles." openpyxl 3.1.3 documentation. https://openpyxl.readthedocs.io/en/stable/styles.html

[6] Python Software Foundation. "pathlib --- オブジェクト指向のファイルシステムパス." Python 3.14.4 documentation. https://docs.python.org/ja/3/library/pathlib.html

[7] Microsoft Support. "Excel specifications and limits." https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3

[8] pandas development team. "IO tools - Excel files." pandas 3.0.2 documentation. https://pandas.pydata.org/docs/user_guide/io.html#excel-files

[9] Microsoft Learn. "XlFileFormat enumeration (Excel)." https://learn.microsoft.com/office/vba/api/Excel.XlFileFormat

[10] Ecma International. "ECMA-376 Office Open XML File Formats." https://ecma-international.org/publications-and-standards/standards/ecma-376/

[11] Python Software Foundation. "csv --- CSV ファイルの読み書き." Python 3.14.4 documentation. https://docs.python.org/ja/3/library/csv.html

## 更新ログ

- 2026-04-30: 初版作成。openpyxl、pandas、シート、セル、書式、複数ファイル処理の使い分けを整理。
