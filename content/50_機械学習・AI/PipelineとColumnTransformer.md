---
title: "PipelineとColumnTransformer"
description: "scikit-learnで前処理とモデルを一体化し、データリークを避けながら再現性のある学習・評価・予測を行うための考え方を整理する。"
aliases:
  - "scikit-learn Pipeline"
  - "ColumnTransformer"
  - "前処理パイプライン"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/機械学習
research_question: "前処理とモデルを一体化し、リークを避けて再現性を上げるには、PipelineとColumnTransformerをどう使えばよいか。"
source_policy: "scikit-learn公式ドキュメントを一次情報として優先し、データリークの一般説明と日本語での理解補助にはIBM日本語ページなどを補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# PipelineとColumnTransformer

## このノートの問い

scikit-learnで機械学習モデルを作るとき、欠損値補完、標準化、カテゴリ変数のエンコード、特徴選択、モデル学習を別々の手作業として書くと、訓練データ以外の情報を前処理に混ぜてしまう危険がある。`Pipeline`と`ColumnTransformer`を使うと、前処理と推定器を1つの推定器として扱い、交差検証やハイパーパラメータ探索でも同じ手順を再実行しやすくなる[1][2][3]。

## 先に要点

- `Pipeline`は、複数の変換器と最後の推定器を順番につなぐ仕組みである。途中のステップは`fit`と`transform`を持つ変換器、最後のステップは分類器・回帰器などの推定器にできる[1]。
- `ColumnTransformer`は、数値列、カテゴリ列、テキスト列など列ごとに異なる前処理を適用し、結果を横方向に結合する仕組みである[2]。
- データリークとは、予測時には使えない情報をモデル構築時に使ってしまうことで、評価スコアを楽観的に見せ、本番や未知データでの性能を悪化させる原因になる[3][8]。
- 前処理を手作業で全データに`fit`してから分割・交差検証すると、平均、標準偏差、欠損補完値、カテゴリ一覧、特徴選択結果などに検証データの情報が混ざりうる[3]。
- `Pipeline`を`cross_val_score`や`GridSearchCV`に渡すと、各分割の訓練部分だけで前処理が`fit`され、検証部分には`transform`だけが適用されるため、典型的な前処理リークを避けやすい[1][3]。
- pandasの`DataFrame`を入力に使う場合、列名で数値列・カテゴリ列を指定できるため、`ColumnTransformer`は表形式データの前処理を明示的に管理しやすい[2][4]。
- 本番予測や保存を考えるなら、前処理済み配列だけでなく、前処理込みの`Pipeline`全体を学習済みオブジェクトとして扱うほうが再現性を保ちやすい[1][4]。

## 背景

機械学習では、モデル本体より前に多くの前処理が入る。たとえば数値列には`SimpleImputer`と`StandardScaler`、カテゴリ列には`SimpleImputer`と`OneHotEncoder`、テキスト列には`CountVectorizer`や`TfidfVectorizer`を使う。これらをpandasで先に加工してからscikit-learnに渡すこともできるが、scikit-learn公式ガイドは、テストデータ由来の統計量を前処理に取り込むと交差検証スコアが信頼できなくなると説明している[2][3]。

もう1つの問題は再現性である。ノートブック上で「このセルを先に実行した」「この変換だけ手作業でやった」という状態が残ると、訓練時と予測時で処理がずれやすい。`Pipeline`は、`fit`、`predict`、`score`の呼び出し口を1つにまとめ、前処理の順序とパラメータをオブジェクトとして保持する[1]。

## 基本概念

### Pipeline

`Pipeline`は、`[("step_name", estimator), ...]`の形で手順を並べる。最後以外のステップは変換器で、最後のステップは分類器・回帰器・変換器などにできる。最後のステップが`predict`を持つなら、`Pipeline`全体も`predict`を持ち、入力`X`を前段で順に変換してから最後の推定器に渡す[1]。

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("model", LogisticRegression(max_iter=1000, random_state=0)),
])

pipe.fit(X_train, y_train)
score = pipe.score(X_test, y_test)
```

この形にすると、`StandardScaler`は`X_train`だけで平均と標準偏差を学習し、`X_test`には同じスケーリングを`transform`として適用する。テストデータに`fit`しないことが重要である[3]。

### ColumnTransformer

`ColumnTransformer`は、列のまとまりごとに別々の変換器を割り当てる。表形式データでは、数値列とカテゴリ列で必要な前処理が違うため、`ColumnTransformer`を`Pipeline`の前処理ステップとして置くのが典型である[2][4]。

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression

numeric_features = ["age", "fare"]
categorical_features = ["sex", "embarked", "pclass"]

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

clf = Pipeline([
    ("preprocess", preprocess),
    ("model", LogisticRegression(max_iter=1000, random_state=0)),
])

clf.fit(X_train, y_train)
clf.score(X_test, y_test)
```

`OneHotEncoder(handle_unknown="ignore")`は、予測時に訓練時になかったカテゴリが来てもエラーにしないため、カテゴリ列を含む実務データでよく使う設定である。未知カテゴリをどう扱うかは評価指標や業務要件に影響するため、単なる定型句ではなくデータ設計として確認する[4]。

### fit、transform、fit_transform

前処理器は、訓練データから統計量や語彙やカテゴリ一覧を学ぶ段階が`fit`、学習済みルールをデータに適用する段階が`transform`である。`fit_transform`は訓練データに対してこの2つを続けて行う便利メソッドだが、検証・テストデータに対して使うとリークになりうる[3]。

### パラメータ探索

`Pipeline`内のパラメータは、`step__parameter`のように二重アンダースコアで指定できる。たとえば`model__C`や`preprocess__cat__encoder__min_frequency`のように指定すれば、前処理とモデルのパラメータを同じ`GridSearchCV`で探索できる[1][6]。

```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    "model__C": [0.1, 1.0, 10.0],
    "preprocess__cat__encoder__min_frequency": [None, 10],
}

search = GridSearchCV(clf, param_grid=param_grid, cv=5)
search.fit(X_train, y_train)
```

## 主要論点

### 1. リーク対策の基本は「分割してからfit」

scikit-learn公式のcommon pitfallsは、データリークを避ける基本として、前処理より先に訓練データとテストデータを分けること、テストデータを`fit`や`fit_transform`に含めないことを挙げている[3]。標準化なら平均と標準偏差、欠損補完なら中央値や最頻値、カテゴリエンコードならカテゴリ集合、特徴選択なら選ばれた特徴が「訓練データから学ばれた状態」でなければならない。

誤った例は次のような流れである。

```python
# 悪い例: 分割前に全データで前処理をfitしている
X_scaled = StandardScaler().fit_transform(X)
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, random_state=0)
```

よい例は、分割後に訓練データだけで`Pipeline`を`fit`する流れである。

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)
pipe.fit(X_train, y_train)
pipe.score(X_test, y_test)
```

### 2. 交差検証ではPipelineごと渡す

交差検証では、各foldで訓練部分と検証部分が入れ替わる。前処理を交差検証の外で先に実行すると、各foldの検証部分が前処理の学習に混ざる。`cross_val_score(pipe, X, y, cv=...)`のように`Pipeline`全体を渡すと、各foldの訓練部分だけで前処理とモデルが`fit`される[1][3]。

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(clf, X, y, cv=5, scoring="accuracy")
```

### 3. ColumnTransformer内の各枝は並列に適用される

`ColumnTransformer`の各変換器は、元の入力列の部分集合に対してそれぞれ適用され、出力が結合される[2]。同じ数値列に「欠損補完してから標準化」をしたいなら、`ColumnTransformer`の中に`Pipeline([("imputer", ...), ("scaler", ...)])`を入れる。`ColumnTransformer`に`SimpleImputer`と`StandardScaler`を別々の枝として並べると、標準化器は欠損補完後の列ではなく元の列を見るため、意図とずれる。

```python
numeric_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

preprocess = ColumnTransformer([
    ("num", numeric_pipe, numeric_features),
])
```

### 4. 列名、出力名、解釈可能性を残す

`ColumnTransformer`は`get_feature_names_out()`を通じて変換後の特徴量名を取得できる。`set_output(transform="pandas")`や`verbose_feature_names_out`を使うと、変換後の特徴量名を追いやすくなる場合がある[2][5]。ただし、疎行列を返す変換器や古いscikit-learnバージョンでは挙動が変わるため、実際のバージョンで確認する。

```python
clf.named_steps["preprocess"].get_feature_names_out()
```

特徴量名が追えると、係数、特徴重要度、エラー分析、モデルカード作成がやりやすい。特に`OneHotEncoder`後は列数が増えるため、元の列名とカテゴリ名が残るかを早い段階で確認する。

### 5. 再現性はPipelineだけでは完結しない

`Pipeline`は前処理手順を固定するが、乱数、データ分割、ライブラリバージョン、入力スキーマまでは自動では固定しない。`train_test_split`、モデル、特徴選択器など乱数を使う箇所では`random_state`を指定し、`requirements.txt`や`pyproject.toml`でバージョンを記録する必要がある。scikit-learn公式ドキュメントもAPIや機能がバージョンで変わるため、参照時は利用中のバージョンに対応するページを確認する[1][2][5]。

### 6. ターゲット由来・時系列由来のリークは別途設計する

`Pipeline`は典型的な前処理リークを防ぎやすくするが、すべてのリークを自動検出するわけではない。たとえば、目的変数から作った特徴量、未来の売上や退会後イベントを含む列、顧客単位で分割すべきデータを行単位でランダム分割した場合の漏れ、時系列データで未来を訓練に含める問題は、分割設計や特徴量設計の問題である[3][8]。

## 信頼できるソースの読み方

この分野では、一次情報としてscikit-learn公式ドキュメントを優先する。`Pipeline`、`ColumnTransformer`、`GridSearchCV`、`set_output`などはAPI仕様とバージョン差が重要なので、ブログ記事より公式のUser GuideとAPI referenceを確認するのが安全である[1][2][5][6]。

データリークについては、scikit-learnのcommon pitfallsが実装上の落とし穴を具体的に説明しているため、Python実装の根拠として強い[3]。IBM日本語ページのような企業解説は、用語理解や日本語での説明補助には使えるが、scikit-learnの細かい挙動やメソッド仕様の根拠には公式ドキュメントを使う[8]。

実例としては、scikit-learn公式の「mixed types」例が、数値列に補完と標準化、カテゴリ列にエンコードを適用し、それを分類器につなげる形を示している[4]。手元の表データに応用するときは、この例を出発点に、列の意味、欠損理由、未知カテゴリ、評価指標を自分のデータに合わせて見直す。

## 日本語ソースで確認した点

日本語では、2026-04-30時点でscikit-learn公式の安定した日本語ページを主要根拠として使える状況は確認できなかった。そのため、仕様の根拠は英語公式ドキュメントに置いた。

補助的には、IBMの日本語解説で、機械学習におけるデータ漏洩は「予測時には利用できない情報」を訓練中に使ってしまう問題であり、分割前のスケーリングや欠損値補完が漏洩例になることを確認した[8]。また、日本語の前処理解説記事では、欠損値処理、スケーリング、カテゴリ変数エンコードなどが機械学習前処理の代表例として説明されていることを確認したが、API仕様の引用根拠には採用しなかった[9]。

## 限界と未解決問題

このノートはscikit-learnの表形式データ向け前処理を中心にしている。時系列特徴量、グループ分割、ターゲットエンコーディング、テキスト処理、画像処理、深層学習のデータローダ、オンライン推論基盤までは詳しく扱っていない。

また、`Pipeline`は「同じ処理を同じ順序で実行する」仕組みであり、「その特徴量が業務上使ってよい情報か」「分割単位が妥当か」「本番入力スキーマが訓練時と一致するか」までは保証しない。リーク対策では、コード構造だけでなく、データがいつ・誰に・どの単位で観測されるかを確認する必要がある。

## 次に学ぶべき概念

- `train_test_split`と交差検証
- `KFold`、`StratifiedKFold`、`GroupKFold`、`TimeSeriesSplit`
- `SimpleImputer`と`MissingIndicator`
- `StandardScaler`、`MinMaxScaler`、`RobustScaler`
- `OneHotEncoder`と未知カテゴリ
- `FunctionTransformer`
- `GridSearchCV`と`RandomizedSearchCV`
- `set_output(transform="pandas")`
- `get_feature_names_out()`
- 特徴選択と次元削減
- ターゲットエンコーディングとリーク
- 学習済みモデルの保存とバージョン管理

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]
- [[scikit-learnで回帰する]]

今後の作成候補:

- 機械学習・AIサブMOC
- PipelineとColumnTransformerの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/PipelineとColumnTransformer.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] scikit-learn developers. "7.1. Pipelines and composite estimators." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/compose.html

[2] scikit-learn developers. "ColumnTransformer." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html

[3] scikit-learn developers. "10. Common pitfalls and recommended practices." scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html

[4] scikit-learn developers. "Column Transformer with Mixed Types." scikit-learn examples. https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html

[5] scikit-learn developers. "Introducing the set_output API." scikit-learn examples. https://scikit-learn.org/stable/auto_examples/miscellaneous/plot_set_output.html

[6] scikit-learn developers. "3.2. Tuning the hyper-parameters of an estimator." scikit-learn documentation. https://scikit-learn.org/stable/modules/grid_search.html

[7] scikit-learn developers. "Cross-validation: evaluating estimator performance." scikit-learn documentation. https://scikit-learn.org/stable/modules/cross_validation.html

[8] IBM. "機械学習におけるデータ漏洩とは." IBM Think. https://www.ibm.com/jp-ja/think/topics/data-leakage-machine-learning

[9] MathWorks. "データ前処理の手法と手順." MATLAB & Simulink. https://jp.mathworks.com/discovery/data-preprocessing.html

## 更新ログ

- 2026-04-30: 初版作成。scikit-learn公式ドキュメントを中心に、Pipeline、ColumnTransformer、データリーク対策、交差検証、MOC候補、既存ノートリンクを整理した。
