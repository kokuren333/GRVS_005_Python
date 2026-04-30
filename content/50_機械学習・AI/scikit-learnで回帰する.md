---
title: "scikit-learnで回帰する"
description: "LinearRegression、RandomForestRegressor、MAE/RMSE、前処理を使ったscikit-learnの回帰実装を整理する。"
aliases:
  - "sklearnで回帰する"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 機械学習
research_question: "scikit-learnで回帰モデルを作るとき、LinearRegression、RandomForestRegressor、MAE/RMSE、前処理をどう組み合わせればよいか。"
source_policy: "scikit-learn公式ドキュメントと代表的論文を一次・準一次資料として優先し、日本語資料は用語確認と学習導線の補助に使う。"
created: "2026-04-30"
updated: "2026-04-30"
---

# scikit-learnで回帰する

## このノートの問い

`scikit-learn`で連続値を予測する回帰モデルを実装するとき、`LinearRegression`、`RandomForestRegressor`、`mean_absolute_error`、`root_mean_squared_error`、`Pipeline`、`ColumnTransformer`、前処理をどう組み合わせればよいかを整理する。

## 先に要点

- 回帰は、価格、売上、温度、所要時間のような連続値を予測する教師あり学習であり、scikit-learnは統一されたAPIで多くの回帰器、前処理、評価指標を提供する[1]。
- `LinearRegression`は通常最小二乗法の線形回帰で、観測値と線形予測値の残差平方和を最小にする係数を推定する[2]。
- `RandomForestRegressor`は複数の決定木回帰器をサブサンプル上で学習し、予測を平均して精度向上と過学習抑制を狙うアンサンブルである[3][4]。
- 評価では、MAEは絶対誤差の平均、RMSEは二乗誤差平均の平方根で、どちらも小さいほどよい。RMSEは大きな誤差をより強く反映し、目的変数と同じ単位で読める[5]。
- 前処理は学習データにだけ`fit`し、テストデータには`transform`だけを適用する。`Pipeline`を使うとこの手順を保ちやすく、データリークを避けやすい[6][7]。

## 背景

scikit-learnは、中規模の教師あり・教師なし機械学習問題に向けたPythonライブラリとして設計され、使いやすさ、ドキュメント、APIの一貫性を重視している[1]。回帰実装では、モデルだけでなく、`train_test_split`による評価用分割、欠損値補完、標準化、カテゴリ変数の符号化、評価指標までを一つの手順として考える必要がある。

このvault内では、表形式データの準備は[[pandasの全体像]]、[[DataFrameの基本操作]]、[[CSVの扱い]]、欠損値の考え方は[[欠損値処理 in pandas]]、配列の基礎は[[NumPyの基礎]]とつなげて読むとよい。

## 基本概念

### 回帰の入出力

scikit-learnの典型的な教師あり学習は、特徴量行列`X`と目的変数`y`を用意し、`model.fit(X_train, y_train)`で学習し、`model.predict(X_test)`で予測する形になる。`train_test_split`は、同じ長さの配列、NumPy配列、疎行列、pandas DataFrameなどをランダムに学習用とテスト用へ分割でき、`random_state`に整数を渡すと再現しやすい分割になる[8]。

### LinearRegression

`LinearRegression`は、次のような線形モデルを仮定する。

$$
\hat{y} = w_1x_1 + w_2x_2 + \cdots + w_px_p + b
$$

scikit-learn公式ドキュメントでは、`LinearRegression`は観測された目的変数と線形近似による予測値の残差平方和を最小化する係数を推定すると説明されている[2]。係数を読みたい、ベースラインを作りたい、説明変数と目的変数の関係がある程度線形だと見込める、という場面で最初に試しやすい。

### RandomForestRegressor

`RandomForestRegressor`は、多数の決定木回帰器をデータのサブサンプル上で学習し、予測を平均するモデルである[3]。BreimanのRandom Forest論文では、ランダムな要素を持つ木の組み合わせとして森林を構成し、木の強さと木同士の相関が汎化誤差に関わること、考え方が回帰にも適用できることが示されている[4]。

線形回帰より非線形な関係を拾いやすく、特徴量のスケーリングに比較的鈍感だが、既定値のままだと木が深くなりメモリ使用量が大きくなることがある。scikit-learn公式ドキュメントも、`max_depth`や`min_samples_leaf`などで木の複雑さを制御する必要を指摘している[3]。

### MAEとRMSE

MAEは次のように定義される[5]。

$$
\mathrm{MAE}(y, \hat{y}) =
\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

RMSEはMSEの平方根である[5]。

$$
\mathrm{RMSE}(y, \hat{y}) =
\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
$$

MAEは「平均して何単位ずれているか」を素直に読むのに向く。RMSEは大きな誤差を二乗で強く罰するため、外れた予測を重く見たいときに向く。どちらも目的変数と同じ単位で読めるため、`R^2`だけを見るより実務上の誤差感を説明しやすい。

## 主要論点

### 最小構成の回帰実装

数値特徴量だけで欠損がないなら、最小構成は次のようになる。

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, root_mean_squared_error

feature_cols = ["area", "age", "rooms"]
target_col = "price"

X = df[feature_cols]
y = df[target_col]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

models = {
    "linear": LinearRegression(),
    "random_forest": RandomForestRegressor(
        n_estimators=300,
        random_state=42,
        min_samples_leaf=3,
        n_jobs=-1,
    ),
}

for name, model in models.items():
    model.fit(X_train, y_train)
    pred = model.predict(X_test)
    mae = mean_absolute_error(y_test, pred)
    rmse = root_mean_squared_error(y_test, pred)
    print(name, {"MAE": mae, "RMSE": rmse})
```

`RandomForestRegressor`は分割候補に乱数が関わるため、再現性を持たせるには`random_state`を固定する[3]。ただし、`random_state`を固定しても、データの時点、特徴量定義、scikit-learnのバージョン、並列化条件まで完全に同じとは限らないため、分析ノートには実行環境も残す。

### 前処理を含む実務寄りの実装

現実の表形式データでは、数値列、カテゴリ列、欠損値が混在する。`ColumnTransformer`は列ごとに別々の変換器を適用し、変換後の特徴量を結合できる[7]。`Pipeline`は複数の変換器を順番に適用し、最後に予測器を置ける[7]。

```python
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestRegressor
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, root_mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

numeric_features = ["area", "age", "rooms"]
categorical_features = ["station", "building_type"]
target_col = "price"

X = df[numeric_features + categorical_features]
y = df[target_col]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

numeric_preprocess = Pipeline(
    steps=[
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
    ]
)

categorical_preprocess = Pipeline(
    steps=[
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", OneHotEncoder(handle_unknown="ignore")),
    ]
)

preprocess = ColumnTransformer(
    transformers=[
        ("num", numeric_preprocess, numeric_features),
        ("cat", categorical_preprocess, categorical_features),
    ]
)

linear_model = Pipeline(
    steps=[
        ("preprocess", preprocess),
        ("model", LinearRegression()),
    ]
)

forest_model = Pipeline(
    steps=[
        ("preprocess", preprocess),
        (
            "model",
            RandomForestRegressor(
                n_estimators=300,
                min_samples_leaf=3,
                random_state=42,
                n_jobs=-1,
            ),
        ),
    ]
)

for name, model in {"linear": linear_model, "forest": forest_model}.items():
    model.fit(X_train, y_train)
    pred = model.predict(X_test)
    print(
        name,
        {
            "MAE": mean_absolute_error(y_test, pred),
            "RMSE": root_mean_squared_error(y_test, pred),
        },
    )
```

ここで重要なのは、`fit`をテストデータに対して呼ばないことである。scikit-learn公式のcommon pitfallsは、テスト時点では使えない情報をモデル構築に使うことをデータリークと呼び、前処理は学習データから学習し、テストデータには同じ変換だけを適用すべきだと説明している[6]。

### モデル比較の読み方

`LinearRegression`と`RandomForestRegressor`を比べるときは、単にRMSEが低い方を選ぶだけでなく、次を見る。

- ベースラインとの差: まず平均値だけを返すモデルや単純な線形回帰より改善しているか。
- 誤差の単位: MAEが業務上許容できる大きさか。
- 大外れの扱い: RMSEがMAEよりかなり大きいなら、大きな外れ予測が混じっている可能性がある。
- 解釈性: 線形回帰の係数は読みやすいが、前処理後のカテゴリ展開や多重共線性で読み違えやすい。
- 汎化: テストデータ、交差検証、時系列なら時間順分割など、利用場面に近い評価設計になっているか。

## 信頼できるソースの読み方

この分野では、実装の正確さはscikit-learn公式ドキュメントを最優先にする。特に、クラスや関数の引数、既定値、バージョン差、注意点は公式APIリファレンスで確認するのがよい[2][3][5][7][8]。アルゴリズムの背景は原論文や査読済み論文を参照する。Random ForestについてはBreimanの原論文が一次資料に近い[4]。

個人ブログや日本語の入門記事は、学習導線や用語の確認には役立つが、APIの最新仕様や評価手順の根拠にするには弱い。コード例を借りる場合も、現在のscikit-learnで非推奨になっていないか、公式ドキュメントで照合する。

## 日本語ソースで確認した点

日本語では、IBMの日本語解説でscikit-learnが分類・回帰・クラスタリング・次元削減を含むPython向け機械学習ライブラリとして説明され、回帰モデルが連続的な結果を推定する予測モデルであること、MAEやRMSEが回帰評価指標として扱われることを確認した[9]。ただし、同ページには訳語や表記に不自然な箇所もあるため、関数名や定義は公式英語ドキュメントで確認する。

また、日本語の体系的な学習資料として、O'Reilly Japanの『Pythonではじめる機械学習』がscikit-learn、NumPy、matplotlib、pandasを一緒に扱う構成であることを確認した[10]。このノートでは、実装仕様の根拠としては公式ドキュメントを優先し、日本語資料は学習順序と用語確認の補助として使った。

## 限界と未解決問題

- このノートは基本実装に絞っており、交差検証、ハイパーパラメータ探索、特徴量重要度、モデル解釈、時系列分割は詳述していない。
- `LinearRegression`の係数解釈は、標準化、カテゴリ変数のone-hot化、多重共線性、外れ値に左右される。
- `RandomForestRegressor`は強力なベースラインになりやすいが、外挿は苦手で、学習範囲外の値を線形モデルのように自然に延長するとは限らない。
- MAE/RMSEは平均的な誤差を見る指標であり、特定の価格帯、地域、カテゴリでの偏りまでは直接示さない。
- 欠損値を`SimpleImputer`で埋めるだけでは、欠損そのものが意味を持つ場合を表現しきれないことがある。

## 次に学ぶべき概念

- 交差検証
- `GridSearchCV`と`RandomizedSearchCV`
- `DummyRegressor`
- Ridge回帰、Lasso回帰、ElasticNet
- 決定木回帰
- 勾配ブースティング回帰
- 特徴量重要度とPermutation Importance
- 残差分析
- データリーク
- 時系列データの分割

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]

今後の作成候補:

- 機械学習・AIサブMOC
- scikit-learnで回帰するの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/scikit-learnで回帰する.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] Fabian Pedregosa et al. (2011). "Scikit-learn: Machine Learning in Python." Journal of Machine Learning Research, 12(85):2825-2830. https://jmlr.org/papers/v12/pedregosa11a.html

[2] scikit-learn developers. "LinearRegression." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html

[3] scikit-learn developers. "RandomForestRegressor." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html

[4] Leo Breiman (2001). "Random Forests." Machine Learning, 45, 5-32. https://doi.org/10.1023/A:1010933404324

[5] scikit-learn developers. "Metrics and scoring: quantifying the quality of predictions." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/model_evaluation.html

[6] scikit-learn developers. "Common pitfalls and recommended practices." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/common_pitfalls.html

[7] scikit-learn developers. "Pipeline" and "ColumnTransformer." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html / https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html

[8] scikit-learn developers. "train_test_split." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html

[9] IBM. "Scikit-Learn（Sklearn）とは何か." IBM Think Japan. https://www.ibm.com/jp-ja/think/topics/scikit-learn

[10] Andreas C. Muller, Sarah Guido 著、中田秀基 訳 (2017). 『Pythonではじめる機械学習 -- scikit-learnで学ぶ特徴量エンジニアリングと機械学習の基礎』O'Reilly Japan. https://www.oreilly.co.jp/books/9784873117980/

## 更新ログ

- 2026-04-30: 初版作成。LinearRegression、RandomForestRegressor、MAE/RMSE、Pipeline/ColumnTransformerを使った前処理つき回帰実装を整理。
