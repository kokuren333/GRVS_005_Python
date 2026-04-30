---
title: "Python分析ミニプロジェクト"
description: "CSVを読み込み、EDA、可視化、集計、簡単なモデル作成までを一つの再現可能なPython分析プロジェクトとして設計する。"
aliases:
  - "Pythonデータ分析ミニプロジェクト"
  - "Python EDA ミニプロジェクト"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/データ分析
research_question: "CSVを読み、EDA、可視化、集計、簡単なモデル作成まで行う分析プロジェクトをどう設計すればよいか。"
source_policy: "pandas、Matplotlib、seaborn、scikit-learn、Python公式ドキュメントを一次資料として優先し、pandas原論文と日本語の公的・公式資料で補助確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Python分析ミニプロジェクト

## このノートの問い

CSVを読み込み、EDA、可視化、集計、簡単なモデル作成までを、学習用の断片コードではなく「あとで再実行できる小さな分析プロジェクト」としてどう設計するかを整理する。対象読者は、[[CSVの扱い]]、[[pandasの全体像]]、[[DataFrameの基本操作]]を学び始めた人を想定する。

## 先に要点

- ミニプロジェクトは、問いの定義、データ読込、データ確認、EDA、可視化、集計、前処理、モデル作成、評価、レポート化の順で設計すると、作業の抜け漏れを減らしやすい。
- CSV読込では、`encoding`、区切り文字、欠損値表現、日付列、データ型を最初に明示する。`pandas.read_csv()`はCSVを`DataFrame`へ読み込む中心APIだが、型推論や欠損値解釈を放置すると後工程で誤差やバグになる[1]。
- EDAは「平均を出す作業」ではなく、行数・列数、型、欠損、重複、外れ値、カテゴリ分布、目的変数との関係を確認し、仮説とデータ品質問題を分けて記録する工程である。
- 集計は`groupby`のsplit-apply-combineとして考えると整理しやすい。グループに分け、関数を適用し、結果を結合する発想がpandasの集計設計の基本になる[2]。
- 可視化は、分布、比較、関係、時系列のどれを見たいかで図を選ぶ。Matplotlibは図の構成要素を明示的に制御でき、seabornは統計的な探索グラフを高水準APIで素早く作れる[4][5]。
- モデル作成では、訓練データとテストデータを分け、前処理を訓練データだけに`fit`する。`train_test_split`はランダム分割や層化分割に使えるが、時系列や同一人物の重複などがある場合は単純ランダム分割を避ける[6]。
- scikit-learnの`Pipeline`は、前処理と推定器を一つの手順としてまとめ、交差検証やパラメータ探索で同じ処理順を再利用するための仕組みである[7]。
- 評価指標は問題設定で変える。分類ならaccuracyだけでなくprecision、recall、F1、ROC AUCなど、回帰ならMAE、MSE、$R^2$などを目的に合わせて選ぶ[8]。

## 背景

Pythonでデータ分析を学ぶと、`read_csv()`、`describe()`、`groupby()`、`plot()`、`fit()`のような個別操作を順番に覚えがちである。しかし実務や同人誌・技術書向けの再現例では、「どのCSVから、どの前提で、何を確認し、どの判断でモデルまで進んだか」が残っていないと、読み手が後から検証できない。

pandasは、統計・金融などでよく現れる表形式データを扱うためのデータ構造と処理機能を提供するライブラリとして提案され、Pythonでの実用的なデータ分析の基盤になった[3]。一方で、CSVはアプリケーションごとに細かな差が出やすい形式であり、日本語環境では文字コードやExcel由来のBOM、区切り文字、日付表記も問題になりやすい[9]。したがって、ミニプロジェクトでも「読み込めたから分析開始」ではなく、読込条件とデータ品質の確認を最初の成果物に含めるべきである。

## 基本概念

### プロジェクトの最小構成

学習用の小さな分析でも、次のようにファイルを分けると再現性が上がる。

```text
analysis-mini-project/
  data/
    raw/
      input.csv
    processed/
      cleaned.csv
  notebooks/
    01_eda.ipynb
  reports/
    figures/
    summary.md
  src/
    load_data.py
    preprocess.py
    train_model.py
  README.md
```

最初はノートブック1本でもよいが、少なくとも「元データ」「加工後データ」「図表」「結論メモ」を分ける。元CSVを直接上書きしないことが重要である。

### 分析の問い

分析の問いは、例として次の形に落とす。

- 売上CSV: どの商品カテゴリが月次売上に効いているか。
- アンケートCSV: 満足度が高い回答者にはどの特徴があるか。
- タイタニック風データ: 生存を予測する簡単な分類モデルを作れるか。
- 住宅価格CSV: 面積や築年数から価格を予測できるか。

問いが曖昧なまま可視化を増やすと、図は増えるが判断は増えない。最初に目的変数、説明変数候補、評価の観点を仮置きする。

### EDA

EDAでは、次の確認を最低限行う。

```python
import pandas as pd

df = pd.read_csv(
    "data/raw/input.csv",
    encoding="utf-8",
    parse_dates=["date"],
)

print(df.shape)
print(df.dtypes)
print(df.head())
print(df.isna().mean().sort_values(ascending=False))
print(df.duplicated().sum())
print(df.describe(include="all"))
```

`read_csv()`には`sep`、`header`、`names`、`dtype`、`na_values`、`parse_dates`、`encoding`など多くの読込条件がある。ミニプロジェクトでは、少なくとも自分が指定した条件とその理由をREADMEかノートブック冒頭に残す[1]。

### 集計

カテゴリ別・月別・ユーザー属性別などの集計は、`groupby()`と`agg()`で表にする。

```python
summary = (
    df.groupby("category", dropna=False)
      .agg(
          n=("sales", "size"),
          sales_sum=("sales", "sum"),
          sales_mean=("sales", "mean"),
      )
      .sort_values("sales_sum", ascending=False)
)
```

pandasのGroupByは、データをグループへ分割し、各グループへ関数を適用し、結果を結合する考え方で説明される[2]。この発想を持つと、単純な平均だけでなく、複数指標、複数キー、欠損カテゴリの扱いを設計しやすい。

### 可視化

図は「見たい比較」に合わせて選ぶ。

| 見たいこと | 図の候補 | Pythonでの例 |
|---|---|---|
| 数値の分布 | ヒストグラム、箱ひげ図 | `sns.histplot`, `sns.boxplot` |
| カテゴリ別比較 | 棒グラフ、箱ひげ図 | `sns.barplot`, `sns.boxplot` |
| 2変数の関係 | 散布図、回帰線付き散布図 | `sns.scatterplot`, `sns.regplot` |
| 時間変化 | 折れ線グラフ | `ax.plot`, `sns.lineplot` |
| 相関の概観 | ヒートマップ | `sns.heatmap` |

MatplotlibはFigure、Axes、Axis、Artistなどの部品で図を構成する考え方を持つため、保存・レイアウト・軸ラベルの細かい調整に向く[4]。seabornはpandasの`DataFrame`と相性がよく、統計的な探索グラフを短いコードで作れる[5]。

### 簡単なモデル作成

分類の最小例は、欠損補完、カテゴリ変数エンコード、標準化、ロジスティック回帰を`Pipeline`でまとめる形にする。

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

target = "y"
X = df.drop(columns=[target])
y = df[target]

numeric_features = X.select_dtypes(include=["number"]).columns
categorical_features = X.select_dtypes(exclude=["number"]).columns

numeric_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

categorical_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore")),
])

preprocess = ColumnTransformer([
    ("num", numeric_pipe, numeric_features),
    ("cat", categorical_pipe, categorical_features),
])

model = Pipeline([
    ("preprocess", preprocess),
    ("classifier", LogisticRegression(max_iter=1000, random_state=0)),
])

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=0, stratify=y
)

model.fit(X_train, y_train)
print(model.score(X_test, y_test))
```

`Pipeline`は変換器と最終推定器を順番に並べる仕組みで、前処理とモデルを同じオブジェクトとして扱える[7]。手作業で全データに欠損補完や標準化を`fit`してから分割すると、テストデータの情報が訓練工程に漏れるため避ける。

## 主要論点

### 1. EDAとモデル作成を混ぜすぎない

EDAでは全体傾向を把握するが、モデル性能を評価する段階ではテストデータを「最後まで見ない」意識が必要である。とくに欠損補完値、標準化の平均・標準偏差、カテゴリ一覧、特徴選択の判断を全データから作ると、評価が楽観的になる。

### 2. 集計結果は「結論」ではなく「問いを絞る材料」

たとえばカテゴリAの平均売上が高いとしても、件数が少ない、外れ値がある、季節性が混ざる、顧客層が違うなどの可能性がある。`groupby()`の結果だけで因果を断定せず、分布図、時系列図、クロス集計で確認する。

### 3. 評価指標は目的に合わせる

不均衡分類でaccuracyだけを見ると、少数クラスをまったく当てられないモデルでも高得点に見えることがある。scikit-learnは分類・回帰・クラスタリングなどに応じた評価指標を整理しているため、目的変数と失敗コストに合わせて指標を選ぶ[8]。

### 4. 図表には「読ませたい比較」を1つ置く

図を保存するときは、タイトル、軸ラベル、単位、凡例、対象期間、サンプル数を入れる。Matplotlibで細部を調整し、seabornで探索図を素早く作るという役割分担にすると、学習段階でも品質を保ちやすい[4][5]。

### 5. ミニプロジェクトの成果物はモデルよりも分析ログ

最初の目的は高精度モデルではなく、分析の流れを説明できることに置く。具体的には、読込条件、除外した列、欠損処理、作った図、採用した評価指標、モデルの限界を残す。日本の公的統計活用サイトでも、データを視覚化し、活用事例や利活用のポイントを踏まえて実際に使う流れが重視されている[10]。

## 信頼できるソースの読み方

このテーマでは、ライブラリのAPI仕様は公式ドキュメントを最優先にする。`read_csv()`、`groupby()`、`Pipeline`、`train_test_split()`、評価指標はバージョンで挙動や推奨が変わる可能性があるため、ブログ記事より公式ドキュメントで引数と注意点を確認する[1][2][6][7][8]。

概念の背景には、pandasの設計意図を説明したMcKinneyの論文を使うと、pandasを単なる表操作ツールではなく、統計計算・データ分析の基盤として理解しやすい[3]。可視化はMatplotlibとseabornの公式資料を並べて読むと、低水準の図制御と高水準の統計可視化の役割分担が見える[4][5]。

日本語環境でCSVを扱う場合は、Python公式日本語ドキュメントの`csv`モジュール説明が有用である。CSVの方言、`newline=""`、`encoding`指定などは、pandas以前の基礎として理解しておくとトラブル対応に強くなる[9]。

## 日本語ソースで確認した点

Python公式日本語ドキュメントで、CSVが古くから使われてきた表形式データであり、アプリケーション間で細かな差が出ること、`csv`モジュールがCSVの読み書き用クラスを提供すること、ファイルを開く際に`newline=""`や`encoding`指定が重要になることを確認した[9]。

総務省統計局のData StaRt関連ページでは、統計データをグラフ等に加工し、視覚的に分かりやすく利用するツールや活用の導線が示されている。これは、Python分析ミニプロジェクトでも「コードを書いて終わり」ではなく、可視化と説明可能な成果物まで作るべきだという設計方針の補助根拠になる[10]。

## 限界と未解決問題

- このノートは学習用ミニプロジェクトの設計であり、因果推論、実験設計、時系列予測、特徴量ストア、MLOpsまでは扱わない。
- `train_test_split`によるランダム分割は、時系列、地理データ、ユーザー単位の重複、グループ単位の依存があるデータでは不適切な場合がある[6]。
- 可視化は誤解を生み得る。軸の切り方、集計粒度、外れ値処理、カテゴリ順序によって印象が変わるため、図ごとに前処理と対象範囲を記録する。
- モデル評価は単一スコアでは不十分である。業務上の失敗コスト、データ収集バイアス、未知データでの劣化、説明可能性も別途検討する必要がある。
- 日本語CSVでは文字コード、全角半角、表記ゆれ、和暦、住所、氏名など、英語チュートリアルに出にくい問題が起こる。これは別ノートで深掘りする価値がある。

## 次に学ぶべき概念

- データリーク
- 訓練データ・検証データ・テストデータ
- 交差検証
- 欠損値処理
- 外れ値処理
- カテゴリ変数エンコーディング
- 評価指標の選び方
- 特徴量エンジニアリング
- 再現可能な分析ディレクトリ構成
- ノートブックからスクリプトへの移行

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- Python分析ミニプロジェクトの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/Python分析ミニプロジェクト.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] pandas development team. "pandas.read_csv." pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html

[2] pandas development team. "Group by: split-apply-combine." pandas User Guide. https://pandas.pydata.org/docs/user_guide/groupby.html

[3] Wes McKinney. "Data Structures for Statistical Computing in Python." Proceedings of the 9th Python in Science Conference, 2010. https://doi.org/10.25080/Majora-92bf1922-00a

[4] Matplotlib development team. "Quick start guide." Matplotlib documentation. https://matplotlib.org/stable/users/explain/quick_start.html

[5] seaborn development team. "User guide and tutorial." seaborn documentation. https://seaborn.pydata.org/tutorial.html

[6] scikit-learn developers. "train_test_split." scikit-learn API Reference. https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html

[7] scikit-learn developers. "Pipeline" and "ColumnTransformer." scikit-learn API Reference. https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html / https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html

[8] scikit-learn developers. "Metrics and scoring: quantifying the quality of predictions." scikit-learn User Guide. https://scikit-learn.org/stable/modules/model_evaluation.html

[9] Python Software Foundation. "csv --- CSV ファイルの読み書き." Python 3 日本語ドキュメント. https://docs.python.org/ja/3/library/csv.html

[10] 総務省統計局. "Data StaRt データ・スタート | 利活用ツール." https://www.stat.go.jp/dstart/tool/

## 更新ログ

- 2026-04-30: 初版作成。CSV読込、EDA、可視化、集計、簡単なモデル作成までの分析ミニプロジェクト設計を整理。
