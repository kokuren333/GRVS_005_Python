---
title: "scikit-learnの全体像"
description: "Estimator、fit、predict、Pipeline、前処理、評価、cross validationを、scikit-learnの統一APIとして整理する。"
aliases:
  - "sklearnの全体像"
  - "scikit-learn入門"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/機械学習
research_question: "Estimator、fit、predict、Pipeline、前処理、評価、cross validationを、scikit-learnではどのような一連の作業として理解すればよいか。"
source_policy: "scikit-learn公式ドキュメント、JMLR掲載論文、API設計論文を一次情報として優先し、日本語では文科省系MatDaCsとO'Reilly Japan書籍情報を用語確認と学習導線の補助として確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# scikit-learnの全体像

## このノートの問い

Estimator、`fit`、`predict`、`Pipeline`、前処理、評価、cross validationを、scikit-learnではどのような順番と概念で理解すればよいか。個別アルゴリズムの暗記ではなく、「同じAPIで、前処理から評価までを組み立てる道具」として整理する。

## 先に要点

- scikit-learnは、分類・回帰・クラスタリング・次元削減・前処理・モデル選択・評価を、統一されたEstimator APIで扱うPython機械学習ライブラリである[1][2]。
- Estimatorは、学習データから何かを推定するオブジェクトで、基本操作は `estimator.fit(X, y)` または `estimator.fit(X)` である[3]。
- 予測器は `predict(X)`、変換器は `transform(X)`、評価可能なモデルは `score(X, y)` のように、役割ごとに共通メソッドを持つ[3][4]。
- `fit` は訓練データからパラメータを学習する段階で、`predict` は学習済みEstimatorを新しいデータへ適用する段階である[3]。
- 前処理もEstimatorの一種として扱われる。たとえば `StandardScaler` は `fit` で平均・分散などを学習し、`transform` でデータを変換する[5]。
- `Pipeline` は、前処理と予測器を1つのEstimatorのようにまとめ、`fit` と `predict` を一度ずつ呼べるようにする仕組みである[6]。
- `Pipeline` はcross validation時に、各分割の訓練部分だけで前処理を `fit` できるため、テスト側の統計量が訓練へ漏れるdata leakageを避けやすい[6][7]。
- 評価では、訓練データでの性能ではなく未知データでの汎化性能を見たい。scikit-learn公式ドキュメントは、学習と評価を同じデータで行うことを方法論上の誤りとして説明している[8]。
- cross validationはデータを複数の訓練・検証分割に分け、複数回のスコアから性能を推定する方法である。分類、回帰、時系列、グループ付きデータでは適切な分割器を選ぶ必要がある[8]。

## 背景

scikit-learnの強みは、「ロジスティック回帰」「ランダムフォレスト」「標準化」「欠損値補完」「交差検証」などを、ばらばらの道具ではなく、同じ設計思想の部品として扱える点にある。JMLR掲載論文では、scikit-learnは中規模の教師あり・教師なし問題向けに、多くの機械学習アルゴリズムを統合し、使いやすさ、性能、ドキュメント、API一貫性を重視したライブラリとして説明されている[1]。

この一貫性を理解する入口がEstimator APIである。BuitinckらのAPI設計論文は、scikit-learnの中核を、モデルを作って学習するEstimator、予測するPredictor、データを変換するTransformerという少数のインターフェースとして整理している[4]。初学者にとって重要なのは、最初からアルゴリズムの数式をすべて覚えることではなく、`fit`、`transform`、`predict`、`score` がワークフロー上のどの段階に対応するかを押さえることである。

## 基本概念

### Estimator

Estimatorは、scikit-learnの基本オブジェクトである。分類器、回帰器、クラスタリング、次元削減、前処理器、メタEstimatorである `Pipeline` や `GridSearchCV` も、広い意味ではEstimatorとして扱われる[3]。学習する処理は原則として `fit` に集約される。

```python
model.fit(X_train, y_train)
```

教師あり学習では `X` が特徴量、`y` が正解ラベルまたは目的変数である。教師なし学習や前処理では `y` を渡さない場合もある[3]。

### fit

`fit` は、訓練データから内部状態を学習するメソッドである。線形モデルなら係数、木モデルなら分割規則、標準化なら平均と標準偏差、欠損値補完なら中央値などを学習する。重要なのは、前処理の `fit` も「データから何かを学習している」という点である[5][7]。

### predict

`predict` は、学習済みのEstimatorを新しい `X` に適用して予測値を返すメソッドである。分類ではクラス、回帰では連続値を返すことが多い。分類器によっては、確信度や確率を得る `decision_function` や `predict_proba` も用意される[3]。

```python
y_pred = model.predict(X_test)
```

### Transformerと前処理

Transformerは、データを変換するEstimatorである。代表例は `StandardScaler`、`OneHotEncoder`、`SimpleImputer`、`PolynomialFeatures` などである。Transformerは `fit` で変換に必要な情報を学習し、`transform` で新しい行列を返す[3][5]。

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

ここで `X_test` に `fit_transform` してはいけない。テストデータの平均や分散を使ってしまうと、評価時点で本来知らない情報が訓練済み処理に混ざるためである[7]。

### Pipeline

`Pipeline` は、複数の前処理ステップと最後の予測器を連結し、全体を1つのEstimatorのように扱う仕組みである。scikit-learn公式ドキュメントは、Pipelineの目的として、利便性、全ステップのパラメータ探索、data leakage回避を挙げている[6]。

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("clf", LogisticRegression(max_iter=1000)),
])

pipe.fit(X_train, y_train)
y_pred = pipe.predict(X_test)
```

最後以外のステップは原則として `transform` を持つTransformerであり、最後のステップは分類器・回帰器・Transformerなどになり得る[6]。最後のEstimatorが `predict` を持てば、Pipeline全体も `predict` を持つ。

### ColumnTransformer

表形式データでは、数値列には標準化、カテゴリ列にはOne-Hot Encoding、テキスト列にはベクトル化、というように列ごとに前処理が異なる。`ColumnTransformer` は、列の部分集合ごとに異なるTransformerを適用して、結果を1つの特徴量行列に結合するための仕組みである[9]。

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder, StandardScaler

preprocess = ColumnTransformer([
    ("num", StandardScaler(), ["age", "income"]),
    ("cat", OneHotEncoder(handle_unknown="ignore"), ["city"]),
])
```

`ColumnTransformer` もPipelineに入れられるため、表形式データでは「列ごとの前処理 `ColumnTransformer` → 予測器」という形が基本形になりやすい[6][9]。

### 評価とscore

評価は、モデルが未知データでどれだけ役に立つかを測る段階である。scikit-learnには `accuracy_score`、`f1_score`、`roc_auc_score`、`mean_absolute_error`、`root_mean_squared_error`、`r2_score` など、多くの評価指標が用意されている[10]。分類と回帰では指標が異なり、分類でも不均衡データならaccuracyだけでは誤解しやすい。

Estimatorの `score` は便利だが、既定の指標がタスクに合うとは限らない。実務では、まず「何を良い予測とみなすか」を決め、その後で `scoring=` や明示的なmetrics関数を選ぶ必要がある[10]。

### Cross validation

cross validationは、データを複数の訓練・検証分割に分け、各分割で学習と評価を繰り返す方法である。1回のtrain/test splitだけに比べ、分割の偶然に左右されにくい性能推定ができる[8]。

```python
from sklearn.model_selection import cross_validate

scores = cross_validate(
    pipe,
    X,
    y,
    cv=5,
    scoring=["accuracy", "f1_macro"],
)
```

Pipelineを `cross_validate` に渡すと、各foldごとにPipeline全体が訓練データで `fit` され、検証データで評価される。これにより、標準化や欠損値補完などの前処理も各foldの訓練部分だけから学習される[6][8]。

## 主要論点

### 1. scikit-learnは「モデル集」ではなく「ワークフローAPI」として見る

scikit-learnには多くのアルゴリズムがあるが、学習時の見取り図はほぼ共通である。

1. データを `X` と `y` に分ける。
2. 前処理を決める。
3. Estimatorを作る。
4. `fit` で訓練する。
5. `predict` または `transform` で適用する。
6. metricsまたは `score` で評価する。
7. cross validationやGridSearchで評価と選択を安定させる。

この順番を理解すると、個別モデルを入れ替えても作業の骨格が崩れにくい。API設計論文が述べる一貫性は、まさにこの「部品を差し替えやすい」設計にある[4]。

### 2. 前処理は「学習対象」である

前処理は単なる加工ではない。標準化は平均と分散を学習し、欠損値補完は平均・中央値・最頻値などを学習し、カテゴリエンコードはカテゴリ集合を学習する。したがって、評価前に全データへ前処理を `fit` すると、検証データやテストデータの情報が混ざる可能性がある[7]。

この問題は、[[欠損値処理 in pandas]]で扱う「補完前に何を仮定しているか」という話ともつながる。pandasで手作業の前処理を行う場合も、機械学習評価では「訓練データで決めた処理を、検証・テストへ適用する」という分離を守る必要がある。

### 3. Pipelineは可読性だけでなく評価設計の道具である

Pipelineはコードを短くする道具でもあるが、本質的には「前処理とモデルを同じ評価単位にする」道具である。公式ドキュメントは、Pipelineがcross validation中のdata leakageを避ける助けになると説明している[6]。つまり、Pipelineを使うと「前処理済みデータのスコア」ではなく、「前処理手順を含めた学習手順全体のスコア」を測りやすくなる。

### 4. cross validationは万能ではなく、分割設計が重要

通常のK-fold cross validationは、サンプルが独立同分布に近いという前提を暗黙に置きやすい。時系列データでは未来情報を過去の訓練に混ぜないために `TimeSeriesSplit`、同一人物・同一店舗・同一実験単位が複数行に出る場合はgroup-awareな分割が必要になる[8]。分割方法を誤ると、スコアは高く見えても実運用の性能を表さない。

### 5. 評価指標はタスクから逆算する

分類だからaccuracy、回帰だからR2、という選び方は危うい。陽性が少ない分類ではrecall、precision、F1、ROC AUC、PR AUCなどを検討する必要がある。回帰でも、外れ値に敏感な二乗誤差と、誤差の絶対量を見るMAEでは意味が異なる[10]。評価指標は、業務上どの誤りが高コストかから逆算して選ぶ。

## 信頼できるソースの読み方

scikit-learnの仕様確認では、公式ドキュメントを一次情報として読むのが最も安全である。特に、Getting Startedは全体像、User Guideは考え方、API Referenceは引数と戻り値、Common pitfallsはdata leakageなどの失敗例、Model selection and evaluationは評価とcross validationの確認に向く[2][5][7][8][10]。

設計思想や歴史的な位置づけは、JMLR掲載のPedregosaらの論文と、BuitinckらのAPI設計論文が強い根拠になる[1][4]。ただし、細かなAPIはバージョンで変わるため、実装時には現在使っているscikit-learnのバージョンと公式ドキュメントを確認する。

ブログやQiita/Zenn系の記事は実例理解に役立つが、古いAPI、廃止済みデータセット、評価上の簡略化が残っていることがある。特に `load_boston` のような古い例、`OneHotEncoder` の引数名、`root_mean_squared_error` 周辺のmetrics APIなどは、利用バージョンで差が出やすい。

## 日本語ソースで確認した点

日本語では、文部科学省系の数理・データサイエンス・AI教育向けポータルMatDaCsに、scikit-learnがPythonの代表的な機械学習ライブラリであり、統一API、豊富なアルゴリズム、前処理、ハイパーパラメータチューニングなどを支えるライブラリとして紹介されていることを確認した[11]。これは本ノートの「モデル単体ではなく、機械学習プロセス全体を支えるライブラリ」とする整理と整合する。

また、O'Reilly Japanの『Pythonではじめる機械学習』書籍情報では、scikit-learn、特徴量エンジニアリング、最初のアプリケーション、訓練データとテストデータ、予測、評価といった学習導線が確認できる[12]。日本語で体系的に学ぶ場合の入口として有用だが、APIの最新仕様確認は公式英語ドキュメントを優先する。

## 限界と未解決問題

このノートはscikit-learnの全体像に絞っているため、各アルゴリズムの数理、特徴量エンジニアリング、ハイパーパラメータ探索、モデル解釈、モデル保存、本番運用、データドリフト監視までは詳しく扱っていない。

また、scikit-learnは主に中規模の表形式データや古典的機械学習に強い。一方で、深層学習、大規模分散学習、オンライン学習、特徴量ストア、MLOps基盤まで含む場合は、PyTorch、XGBoost、LightGBM、Dask、MLflowなど別の道具との役割分担を考える必要がある。

## 次に学ぶべき概念

- 教師あり学習と教師なし学習
- 分類、回帰、クラスタリング
- 訓練データ、検証データ、テストデータ
- data leakage
- `train_test_split`
- `Pipeline`
- `ColumnTransformer`
- `SimpleImputer`
- `OneHotEncoder`
- `StandardScaler`
- `cross_validate` と `cross_val_score`
- `GridSearchCV` と `RandomizedSearchCV`
- 評価指標: accuracy、precision、recall、F1、ROC AUC、MAE、RMSE、R2
- ハイパーパラメータとモデル選択

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]

今後の作成候補:

- 機械学習・AIサブMOC
- scikit-learnの全体像の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/scikit-learnの全体像.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, E. (2011). "Scikit-learn: Machine Learning in Python." Journal of Machine Learning Research, 12(85), 2825-2830. https://www.jmlr.org/papers/v12/pedregosa11a.html

[2] scikit-learn developers. "scikit-learn: machine learning in Python." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/index.html

[3] scikit-learn developers. "Developing scikit-learn estimators: APIs of scikit-learn objects." scikit-learn documentation. https://scikit-learn.org/stable/developers/develop.html

[4] Buitinck, L., Louppe, G., Blondel, M., Pedregosa, F., Mueller, A., Grisel, O., et al. (2013). "API design for machine learning software: experiences from the scikit-learn project." ECML PKDD Workshop: Languages for Data Mining and Machine Learning. https://mblondel.org/publications/lbuitinck-ecmlpkdd2013.pdf

[5] scikit-learn developers. "Getting Started: Fitting and predicting, transformers and pre-processors." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/getting_started.html

[6] scikit-learn developers. "Pipelines and composite estimators." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/compose.html

[7] scikit-learn developers. "Common pitfalls and recommended practices: Data leakage." scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html

[8] scikit-learn developers. "Cross-validation: evaluating estimator performance." scikit-learn documentation. https://scikit-learn.org/stable/modules/cross_validation.html

[9] scikit-learn developers. "ColumnTransformer." scikit-learn documentation. https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html

[10] scikit-learn developers. "Metrics and scoring: quantifying the quality of predictions." scikit-learn documentation. https://scikit-learn.org/stable/modules/model_evaluation.html

[11] 文部科学省 数理・データサイエンス・AI教育強化拠点コンソーシアム / MatDaCs. "scikit-learn." https://mat-dacs.dxmt.nims.go.jp/list/1248

[12] Andreas C. Muller, Sarah Guido, 中田秀基訳. 『Pythonではじめる機械学習 -- scikit-learnで学ぶ特徴量エンジニアリングと機械学習の基礎』O'Reilly Japan, 2017. https://www.oreilly.co.jp/books/9784873117980/

## 更新ログ

- 2026-04-30: 初稿作成。Estimator、`fit`、`predict`、Transformer、Pipeline、ColumnTransformer、前処理、評価、cross validation、data leakage、既存ノートリンク、MOC更新候補を整理した。
