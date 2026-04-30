---
title: "scikit-learnで分類する"
description: "train_test_split、LogisticRegression、RandomForestClassifier、metricsを使って、分類モデルを実装・評価する基本手順を整理する。"
aliases:
  - "scikit-learn分類"
  - "sklearnで分類する"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/機械学習
research_question: "train_test_split、LogisticRegression、RandomForest、metricsを使った分類実装は、どの順序と注意点で整理すればよいか。"
source_policy: "scikit-learn公式ドキュメントを一次資料として優先し、Random Forestの原論文DOIと、日本語の教育・技術解説を補助資料として確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# scikit-learnで分類する

## このノートの問い

`scikit-learn`で分類モデルを作るとき、`train_test_split`、`LogisticRegression`、`RandomForestClassifier`、`sklearn.metrics`をどう組み合わせればよいか。特に、学習用データと評価用データの分割、線形モデルと木のアンサンブルの使い分け、`accuracy`・`precision`・`recall`・`f1`・混同行列の読み方、データ漏洩を避ける実装順序を整理する。

## 先に要点

- 分類実装の最小手順は、特徴量`X`と目的変数`y`を用意し、`train_test_split`で学習用・テスト用に分け、分類器を`fit`し、`predict`結果を`metrics`で評価する流れである[1][6]。
- `train_test_split`は、同じ長さの配列・NumPy配列・pandas DataFrameなどを、ランダムな訓練用・テスト用サブセットに分けるユーティリティである[1]。分類ではクラス比が崩れないように、まず`stratify=y`を検討する。
- `LogisticRegression`は名前に「Regression」とあるが、scikit-learnでは分類器として実装され、デフォルトで正則化付きロジスティック回帰を学習する[2][3]。
- `RandomForestClassifier`は複数の決定木を、通常はブートストラップ標本と特徴量のランダム性を使って学習し、木の予測を集約する分類器である[4][5]。
- 評価では`model.score()`だけに頼らず、`classification_report`、`confusion_matrix`、必要に応じて`precision_score`、`recall_score`、`f1_score`を使う。scikit-learnの評価APIは、推定器の`score`、`scoring`引数、個別のmetric関数という3系統に分かれる[6][7]。
- 前処理を使う場合、テストデータで`fit`してはいけない。scikit-learn公式ドキュメントは、テストデータをモデル選択や前処理の学習に使うことをデータ漏洩として警告している[8]。

## 背景

分類は「入力データを、あらかじめ定義されたカテゴリのどれかに割り当てる」問題である。scikit-learn公式トップページでも、分類はスパム検知や画像認識などの例とともに、予測分析の主要タスクとして位置づけられている[9]。

Pythonで分類を始めるときに混乱しやすいのは、モデルそのものよりも作業順序である。`pandas`で読み込んだ表から特徴量とラベルを分ける、学習用と評価用に分割する、モデルを作る、学習する、予測する、評価する、という一連の流れを崩すと、評価値が高く見えても実運用では当たらないモデルになりやすい。特に、データ全体で標準化・欠損補完・特徴選択を済ませてから分割すると、評価用データの情報が学習側に漏れる危険がある[8]。

このノートでは、前処理を最小限にして、まず分類の骨格をつかむ。DataFrameの加工やCSV読み込みは、既存ノートの[[CSVの扱い]]、[[DataFrameの基本操作]]、[[pandasの全体像]]と接続して考える。

## 基本概念

### Xとy

`X`は特徴量、`y`は正解ラベルである。表データでは、`X`は複数列のDataFrame、`y`は1列のSeriesになることが多い。

```python
X = df[["age", "income", "visits"]]
y = df["is_churned"]
```

scikit-learnの多くの推定器は、`fit(X_train, y_train)`で学習し、`predict(X_test)`で予測する同じ形のAPIを持つ。この共通APIのおかげで、`LogisticRegression`と`RandomForestClassifier`を差し替えて比較しやすい。

### train_test_split

`train_test_split`は、特徴量とラベルを同じ順序で分割し、`X_train, X_test, y_train, y_test`を返す[1]。分類では、`random_state`で再現性を確保し、`stratify=y`でクラス比を保つのが基本形である。

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y,
)
```

`test_size=0.2`は全体の20%をテスト用に回す指定である。PyQの日本語解説でも、訓練データはモデルを学習させるため、テストデータは学習済みモデルの性能評価のために分けるものとして説明されている[10]。

### LogisticRegression

`LogisticRegression`は、確率をロジスティック関数で表し、その確率をしきい値でクラスに変換する線形分類器である。scikit-learnのUser Guideでは、ロジスティック回帰は分類用の線形モデルであり、二値分類・One-vs-Rest・多項ロジスティック回帰に対応し、L1・L2・Elastic-Net正則化を扱えると説明されている[3]。

```python
from sklearn.linear_model import LogisticRegression

logreg = LogisticRegression(max_iter=1000, random_state=42)
logreg.fit(X_train, y_train)
y_pred_logreg = logreg.predict(X_test)
```

まず使うなら、`max_iter=1000`を入れて収束警告を減らし、数値特徴量のスケール差が大きい場合は標準化を検討する。ただし、標準化を入れるときは`Pipeline`で訓練データだけから変換を学習するのが安全である[8]。

### RandomForestClassifier

`RandomForestClassifier`は、複数の決定木分類器を組み合わせるアンサンブル手法である。scikit-learn公式APIは、ランダムフォレストを、データのサブサンプル上に複数の決定木を当てはめ、平均化によって予測精度の改善と過学習の制御を狙うメタ推定器として説明している[4]。Breimanの原論文では、ランダムフォレストは多数の木分類器の組み合わせで、それぞれの木がランダムベクトルに依存し、分類では投票でクラスを決める枠組みとして提示された[5]。

```python
from sklearn.ensemble import RandomForestClassifier

forest = RandomForestClassifier(
    n_estimators=200,
    random_state=42,
    class_weight="balanced",
    n_jobs=-1,
)
forest.fit(X_train, y_train)
y_pred_forest = forest.predict(X_test)
```

`RandomForestClassifier`は特徴量のスケールに比較的鈍感なので、ロジスティック回帰より前処理が少なく済むことが多い。一方で、木を深く育てすぎるとメモリや過学習の問題が出る。公式APIも、デフォルトの木のサイズ制御パラメータでは、データによって非常に大きな木になり得るため、`max_depth`や`min_samples_leaf`などで複雑さを制御することを示している[4]。

### metrics

分類評価では、正解率だけでは足りないことが多い。特に陽性クラスが少ないデータでは、すべてを陰性と予測しても正解率が高く見えることがある。

```python
from sklearn.metrics import (
    accuracy_score,
    classification_report,
    confusion_matrix,
)

print("accuracy:", accuracy_score(y_test, y_pred_forest))
print(confusion_matrix(y_test, y_pred_forest))
print(classification_report(y_test, y_pred_forest))
```

`classification_report`は、各クラスの`precision`、`recall`、`f1-score`、`support`をまとめて表示する関数である[7]。混同行列`C`は、真のクラス`i`が予測クラス`j`に分類された件数を`C[i, j]`に置く行列であり、二値分類では真陰性・偽陰性・真陽性・偽陽性を確認できる[11]。

## 主要論点

### 1. まずベースラインを作る

最初から複雑なチューニングをしない。まず、`train_test_split`、`LogisticRegression`、`RandomForestClassifier`、`classification_report`だけで、再現可能なベースラインを作る。

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix

features = ["age", "income", "visits"]
target = "is_churned"

X = df[features]
y = df[target]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y,
)

models = {
    "logistic_regression": LogisticRegression(max_iter=1000, random_state=42),
    "random_forest": RandomForestClassifier(
        n_estimators=200,
        random_state=42,
        class_weight="balanced",
        n_jobs=-1,
    ),
}

for name, model in models.items():
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)

    print(f"\n=== {name} ===")
    print(confusion_matrix(y_test, y_pred))
    print(classification_report(y_test, y_pred))
```

この形なら、モデル差し替えと評価の対応が見えやすい。`model.score(X_test, y_test)`は便利だが、多くの分類器では基本的に正解率になるため、偏ったデータでは`classification_report`と混同行列も見る[6][7][11]。

### 2. LogisticRegressionは解釈しやすいが、前処理の影響を受けやすい

ロジスティック回帰は線形モデルなので、特徴量と予測の関係を比較的説明しやすい。`coef_`を見ると、各特徴量が分類にどの方向で効いているかの手がかりになる。ただし、特徴量のスケール、外れ値、相関、カテゴリ変数のエンコードに影響されやすい。scikit-learnの`LogisticRegression`はデフォルトでL2正則化を使うため、統計学で「正則化なしのロジスティック回帰」を想定している場合とは挙動が違う[2][3]。

### 3. RandomForestは強い初期候補だが、万能ではない

ランダムフォレストは非線形な関係や特徴量間の相互作用を拾いやすい。欠損・カテゴリ変数・高カーディナリティ特徴量の扱いはデータやscikit-learnのバージョンに依存するため、実装時には使っているバージョンの公式APIを確認する必要がある[4]。また、特徴量重要度は便利だが、相関した特徴量やカテゴリの取り扱いによって読み間違えやすい。重要度を根拠に強い主張をする場合は、Permutation Importanceなど別の確認も検討する。

### 4. metricsは「何を間違えたくないか」から選ぶ

正解率は直感的だが、クラス不均衡に弱い。陽性と予測したものの正しさを重視するなら`precision`、本当の陽性を取り逃がさないことを重視するなら`recall`、両者のバランスを見るなら`f1-score`を見る。scikit-learnの`precision_score`は`tp / (tp + fp)`、`recall_score`は`tp / (tp + fn)`、`f1_score`はprecisionとrecallの調和平均に対応する[6]。＠ITの日本語解説でも、F1スコアは適合率と再現率の調和平均として説明されている[12]。

### 5. データ漏洩を避ける

最も重要な実装ルールは、テストデータを学習に使わないことである。公式のCommon pitfallsは、テストデータはモデル選択に使ってはならず、正規化などの前処理で平均を計算する場合も、全データ平均ではなく訓練データ側から学習すべきだと説明している[8]。

悪い例:

```python
# 悪い例: 分割前に全データで標準化をfitしている
X_scaled = scaler.fit_transform(X)
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y)
```

よい例:

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000, random_state=42),
)

model.fit(X_train, y_train)
y_pred = model.predict(X_test)
```

## 信頼できるソースの読み方

このテーマでは、一次資料はscikit-learn公式ドキュメントである。APIリファレンスは、引数、デフォルト値、返り値、バージョン差分を確認するために使う。User Guideは、モデルの考え方、評価APIの設計、典型的な落とし穴を確認するために使う。

論文は、実装の細部ではなく、アルゴリズムの由来や概念を確認するために使う。ランダムフォレストについてはBreimanの原論文が一次資料になる[5]。一方で、scikit-learnの現在の実装はライブラリ固有のパラメータやバージョン差分を持つため、実装時は必ず公式APIを優先する[4]。

日本語ソースは、用語の対応、初学者向けの説明、教材としての読み替えに使う。実装の最終確認は、英語の公式ドキュメントで行う。

## 日本語ソースで確認した点

日本語では、PyQのドキュメントで、訓練データとテストデータを分ける目的、`train_test_split`の基本形、`test_size`の意味を確認した[10]。また、＠ITのAI・機械学習用語解説で、F1スコアが適合率と再現率の調和平均として説明されていることを確認した[12]。

ただし、日本語ソースはscikit-learnの最新API差分を網羅する一次資料ではない。`LogisticRegression`の`penalty`、`solver`、`multi_class`まわり、`RandomForestClassifier`の欠損値対応やデフォルト値などは、利用時点のscikit-learn公式APIで確認する必要がある[2][4]。

## 限界と未解決問題

このノートは、分類の最小実装を整理したものであり、特徴量エンジニアリング、カテゴリ変数エンコード、欠損値補完、ハイパーパラメータ探索、交差検証、確率校正、しきい値調整までは詳しく扱っていない。

また、`train_test_split`による単純なホールドアウト評価は、データ量が少ない場合や時系列データでは不安定になる。時系列ではランダム分割が未来情報の漏洩になることがあるため、`TimeSeriesSplit`など別の分割方法を検討する必要がある。クラス不均衡が強い場合は、`stratify`、`class_weight`、リサンプリング、PR曲線、業務上の損失関数を含めて評価設計を見直す。

## 次に学ぶべき概念

- `Pipeline`
- `StandardScaler`
- `ColumnTransformer`
- `OneHotEncoder`
- `SimpleImputer`
- `cross_val_score`
- `GridSearchCV`
- `StratifiedKFold`
- `ROC-AUC`
- `Precision-Recall curve`
- `Permutation Importance`
- 確率校正
- しきい値調整

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで回帰する]]

今後の作成候補:

- 機械学習・AIサブMOC
- scikit-learnで分類するの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/scikit-learnで分類する.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] scikit-learn developers. "train_test_split." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html

[2] scikit-learn developers. "LogisticRegression." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html

[3] scikit-learn developers. "1.1. Linear Models: Logistic regression." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression

[4] scikit-learn developers. "RandomForestClassifier." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html

[5] Breiman, L. (2001). "Random Forests." Machine Learning, 45, 5-32. DOI: https://doi.org/10.1023/A:1010933404324

[6] scikit-learn developers. "Metrics and scoring: quantifying the quality of predictions." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/model_evaluation.html

[7] scikit-learn developers. "classification_report." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html

[8] scikit-learn developers. "Common pitfalls and recommended practices." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/common_pitfalls.html

[9] scikit-learn developers. "scikit-learn: machine learning in Python." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/index.html

[10] PyQ. "データ分割." Pythonオンライン学習サービス PyQ ドキュメント. https://docs.pyq.jp/python/machine_learning/glossary/train_test_split

[11] scikit-learn developers. "confusion_matrix." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html

[12] ＠IT. "［評価指標］F値（F-measure、F-score）／F1スコア（F1-score）とは？" https://atmarkit.itmedia.co.jp/ait/articles/2210/24/news034.html

## 更新ログ

- 2026-04-30: 初版作成。scikit-learn公式資料、Random Forest原論文、日本語補助資料を確認し、分類実装の基本手順を整理した。
