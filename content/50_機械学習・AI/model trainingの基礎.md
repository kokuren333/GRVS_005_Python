---
title: "model trainingの基礎"
description: "forward、loss、backward、optimizer.step、epoch、validationを、Pythonで深層学習モデルを訓練するときの1つの流れとして整理する。"
aliases:
  - "モデル訓練の基礎"
  - "training loopの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - machine-learning
research_question: "forward、loss、backward、optimizer.step、epoch、validationは、モデル訓練ループの中でそれぞれ何をしているのか。"
source_policy: "PyTorch、TensorFlow/Keras、scikit-learnなどの公式ドキュメントを実装上の一次資料として優先し、backpropagationとSGDは原論文・標準的教科書で補う。日本語ではTensorFlow公式日本語版、東京大学松尾・岩澤研究室、IBM日本語解説を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# model trainingの基礎

## このノートの問い

Pythonでニューラルネットワークを訓練するときによく出てくる `forward`、`loss`、`backward`、`optimizer.step()`、`epoch`、`validation` は、訓練ループの中でそれぞれ何を担当しているのかを整理する。

ここでは PyTorch 風の手書き training loop を主な例にする。ただし考え方は TensorFlow/Keras の `model.fit()` でもほぼ同じで、Keras では損失関数・optimizer・metricsを `compile()` で設定し、指定した `epochs` のあいだ訓練データを反復し、各epoch末に検証データで損失や指標を計算できる[8]。

## 先に要点

- model training は、入力をモデルに通す `forward`、予測と正解のズレを数値化する `loss`、損失から各パラメータへの勾配を計算する `backward`、勾配を使って重みを更新する `optimizer.step()` を、ミニバッチごとに繰り返す処理である[1][2][3]。
- `forward` は「今の重みなら何を予測するか」を計算する段階で、まだ重みは更新しない。PyTorch公式チュートリアルも、各iterationで予測、誤差計算、誤差の微分、パラメータ最適化を順に行うと説明している[1]。
- `loss` はモデル出力と教師ラベルの不一致を1つの数値にする関数で、訓練ではこの値を小さくするようにパラメータを調整する[1][6]。
- `backward` は連鎖律に基づき、損失を各重みで微分した勾配を計算する。誤差逆伝播法は、ニューラルネットワークの結合重みを、出力と目標の差を小さくする方向に繰り返し調整する手続きとして古典的に定式化された[4]。
- `optimizer.step()` は、`backward` で得た勾配を使ってパラメータを1回更新する命令である。PyTorchの `Optimizer.step` は「単一の最適化ステップを実行し、parameterを更新する」APIとして定義されている[3]。
- `epoch` は、訓練データセット全体を一通り使う単位である。PyTorch公式チュートリアルでは、epochを「optimization loopの各iteration」とし、train loopとvalidation/test loopから構成されると説明している[1]。
- `validation` は訓練には直接使わないデータで性能を確認する工程で、過学習やハイパーパラメータ選択の判断に使う。scikit-learnの分割・交差検証APIやKerasの `validation_data` は、この目的に対応する[7][8]。

## 背景

機械学習モデルは、入力 $x$ から出力 $\hat{y}$ を計算する関数と見なせる。ニューラルネットワークの場合、その関数は多数の重み $\theta$ を持ち、訓練とは「損失 $L(\hat{y}, y)$ が小さくなるように $\theta$ を更新する」ことである[6]。

典型的なミニバッチ訓練は、次のような形になる。

```python
for epoch in range(num_epochs):
    model.train()
    for X, y in train_loader:
        pred = model(X)              # forward
        loss = loss_fn(pred, y)      # loss

        optimizer.zero_grad()
        loss.backward()              # backward
        optimizer.step()             # update

    model.eval()
    with torch.no_grad():
        for X_val, y_val in val_loader:
            val_pred = model(X_val)  # validation forward only
            val_loss = loss_fn(val_pred, y_val)
```

PyTorch公式チュートリアルでは、訓練ループ内で `pred = model(X)`、`loss = loss_fn(pred, y)`、`loss.backward()`、`optimizer.step()`、`optimizer.zero_grad()` を用いる実装例を示している[1]。`zero_grad()` は、PyTorchでは勾配がデフォルトで蓄積されるため、次のミニバッチの勾配と混ざらないように消すための操作である[1][2]。

## 基本概念

### forward

`forward` は、入力データをモデルに通して予測値を得る計算である。分類ならlogitsや確率、回帰なら連続値の予測が出る。重要なのは、forwardだけでは「予測を作る」だけで、まだ重みは変わらない点である。

PyTorchでは多くの場合 `model(X)` と書くと、内部的にモデルの `forward` が呼ばれる。Kerasでは `model.fit()` の内部で同様の順伝播が行われ、手書きループでは `model(x_batch_train, training=True)` のように呼ぶ[8]。

### loss

`loss` は、予測 $\hat{y}$ と正解 $y$ のズレを数値化する関数である。回帰なら平均二乗誤差、分類なら交差エントロピーなどがよく使われる。PyTorch公式チュートリアルは、loss functionを「得られた結果と目標値の非類似度を測るもの」と説明し、訓練ではこのlossを最小化するとしている[1][6]。

数式で書くと、ミニバッチ $B$ に対する経験損失は例えば次のように表せる。

$$
J(\theta) = \frac{1}{|B|}\sum_{(x_i,y_i)\in B} L(f_\theta(x_i), y_i)
$$

ここで $f_\theta$ がモデル、$L$ が1サンプルごとの損失である。

### backward

`backward` は、損失をモデルの各パラメータで微分し、勾配を求める処理である。PyTorchの `Tensor.backward()` は、現在のtensorについて計算グラフのleafに対する勾配を計算し、その計算は連鎖律を使って行われると説明されている[2]。

ニューラルネットワークで `backward` が重要なのは、層が深くても、出力側の誤差から入力側へ勾配を伝えることで、各層の重みをどう動かせばlossが下がりやすいかを計算できるからである。Rumelhart, Hinton, Williamsの1986年論文は、back-propagationを、実際の出力と望ましい出力の差を小さくするように結合重みを繰り返し調整する学習手続きとして示した[4]。

### optimizer.step

`optimizer.step()` は、計算済みの勾配を使ってパラメータを更新する。最も単純な勾配降下法なら次の形である。

$$
\theta_{t+1} = \theta_t - \eta \nabla_\theta J(\theta_t)
$$

ここで $\eta$ はlearning rateである。PyTorch公式ドキュメントでは、`torch.optim` は各種最適化アルゴリズムを実装するpackageで、optimizer objectが現在状態を保持し、計算された勾配に基づいてparameterを更新すると説明している[3]。Bottouは、訓練集合が大きい場合に、全データ平均の勾配を毎回計算する代わりに、サンプルやミニバッチに基づく確率的勾配降下法が有効であることを整理している[5]。

### epoch

`epoch` は、訓練データセット全体を1回使う単位である。たとえば60,000件の訓練データをbatch size 64で処理するなら、1 epoch は約938回のミニバッチ更新になる。PyTorch公式チュートリアルは、epochごとにtrain loopで訓練データを反復し、validation/test loopで性能を確認する構成を示している[1]。

epoch数を増やすと、訓練データへの適合は進みやすい。しかし、validation lossが悪化し始めるなら、訓練データにだけ合わせすぎる過学習の疑いがある。

### validation

`validation` は、訓練データとは別に取っておいたデータで、学習中またはepoch末にモデル性能を確認する工程である。Keras公式ガイドは、`validation_data` を渡すと各epochの終わりに検証データセットを反復し、検証損失と検証メトリクスを計算すると説明している[8]。

validationでは原則として重みを更新しない。PyTorchなら `model.eval()` と `torch.no_grad()` を使うことが多い。これはdropoutやbatch normalizationの挙動を評価用に切り替え、不要な勾配計算を避けるためである[1]。

## 主要論点

### 確立している点

forward、loss、backward、stepの分担は、主要フレームワークで共通する訓練ループの骨格である[1][8]。PyTorchは手書きループとしてこの流れを明示し、Kerasは `compile()` と `fit()` の中に同じ構成を包み込む[1][8]。

`backward` と `optimizer.step()` は役割が違う。`backward` は勾配を計算するだけで、`step()` が実際にパラメータを更新する[2][3]。この違いを混同すると、「勾配はあるのに重みが変わらない」「過去ミニバッチの勾配が混ざる」といったバグを起こしやすい。

### 有力な実践知

初心者はまず、1ミニバッチ内の順番を固定して理解するとよい。

1. `pred = model(X)`
2. `loss = loss_fn(pred, y)`
3. `optimizer.zero_grad()`
4. `loss.backward()`
5. `optimizer.step()`

PyTorch公式チュートリアルでは `optimizer.zero_grad()` を `step()` 後に置く例もあるが、要点は次の `backward()` の前に古い勾配が残っていない状態にすることである[1]。

validation lossは「訓練データでどれだけ覚えたか」ではなく、「訓練に直接使っていないデータにどれだけ一般化しているか」を見るための信号である。scikit-learnの `train_test_split` は配列や行列をランダムなtrain/test subsetに分けるための公式APIであり、交差検証では各foldを一度ずつvalidationとして使う考え方も提供されている[7]。

### 議論中・注意が必要な点

`validation` と `test` は混ぜない方がよい。validationは、epoch数、learning rate、モデル構造、early stoppingなどの選択に使われるため、何度も見ているうちに間接的に調整対象になる。最終性能を報告するなら、最後まで温存したtest setを別に置くのが望ましい。

lossが下がらない原因は1つではない。learning rateが大きすぎる、小さすぎる、入力のscaleが悪い、ラベルがずれている、モデル容量が不足している、loss関数がタスクに合っていない、`model.train()` / `model.eval()` の切り替えを忘れている、などがあり得る。training lossとvalidation lossを分けて見ることが診断の入口になる。

## 信頼できるソースの読み方

この分野では、実装上の細部はフレームワーク公式ドキュメントを優先する。`backward()`、`Optimizer.step()`、`model.fit()`、`validation_data` のようなAPI挙動は、ブログではなくPyTorchやTensorFlow/Keras公式を確認するのが安全である[1][2][3][8]。

一方で、なぜbackwardやSGDで訓練できるのかという理論的背景は、原論文、標準教科書、査読済み章を読むのがよい。backpropagationの歴史的根拠にはRumelhartらのNature論文、深層学習全体の整理にはGoodfellowらのMIT Press教科書、SGDの実践的整理にはBottouの章が使える[4][5][6]。

日本語解説は理解の補助として有用だが、API名、引数、推奨実装は英語の公式ドキュメントと照合する。特にPyTorchやTensorFlowはバージョンにより推奨例やAPIの細部が変わるため、実装時点の公式ページを確認する。

## 日本語ソースで確認した点

TensorFlow公式日本語版では、Kerasの `model.fit()` が指定した `epochs` の間データセット全体を繰り返しイテレートし、`validation_data` を渡すと各epoch末に検証損失と検証メトリクスを計算することを確認した[8]。これは、PyTorchの手書きtraining loopにおけるepochとvalidationの説明と整合する。

東京大学松尾・岩澤研究室のDeep Learning基礎講座では、多層パーセプトロン、ニューラルネットワーク基礎、最適化と正則化などが深層学習の基礎カリキュラムに含まれることを確認した[9]。このノートで扱うforward、loss、backward、optimizer、validationは、深層学習の実装に入る前の必須語彙として位置づけられる。

IBM日本語ページでは、勾配降下法が損失関数を最小化するために重みやバイアスを反復的に調整する最適化アルゴリズムとして説明されていることを確認した[10]。ただし本文のAPI挙動や実装順序については、PyTorch・TensorFlow公式を優先した。

## 限界と未解決問題

このノートは、訓練ループの語彙整理に絞っている。loss関数の選び方、活性化関数、正則化、batch normalization、dropout、learning rate scheduler、mixed precision、分散学習、GPUメモリ管理までは扱わない。

また、validationの設計はデータの性質に強く依存する。時系列データ、ユーザー単位で相関があるデータ、医療・金融のようにリークが重大なデータでは、単純なランダム分割だけでは不十分なことがある。グループ分割、時系列分割、外部検証データの必要性は別ノートで扱うべきである。

## 次に学ぶべき概念

- tensorとshape
- 自動微分
- computational graph
- 勾配降下法と確率的勾配降下法
- learning rate
- batch sizeとmini-batch
- 交差エントロピー loss
- overfittingとunderfitting
- train/validation/test split
- early stopping
- regularization
- PyTorchの `Dataset` と `DataLoader`

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[scikit-learnで分類する]]
- [[scikit-learnで回帰する]]

今後の作成候補:

- 機械学習・AIサブMOC
- model trainingの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/model trainingの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] PyTorch. "Optimizing Model Parameters." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html

[2] PyTorch. "torch.Tensor.backward." PyTorch Documentation. https://docs.pytorch.org/docs/stable/generated/torch.Tensor.backward.html

[3] PyTorch. "torch.optim" and "torch.optim.Optimizer.step." PyTorch Documentation. https://docs.pytorch.org/docs/stable/optim.html / https://docs.pytorch.org/docs/stable/generated/torch.optim.Optimizer.step.html

[4] Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). "Learning representations by back-propagating errors." Nature, 323, 533-536. https://doi.org/10.1038/323533a0

[5] Bottou, L. (2012). "Stochastic Gradient Descent Tricks." Neural Networks: Tricks of the Trade, Reloaded. https://doi.org/10.1007/978-3-642-35289-8_25

[6] Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press. https://www.deeplearningbook.org/ / https://mitpress.mit.edu/9780262035613/deep-learning/

[7] scikit-learn. "train_test_split" and "Cross-validation: evaluating estimator performance." https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html / https://scikit-learn.org/stable/modules/cross_validation.html

[8] TensorFlow. 「組み込みメソッドを使用したトレーニングと評価」TensorFlow Core. https://www.tensorflow.org/guide/keras/train_and_evaluate/?hl=ja

[9] 東京大学 松尾・岩澤研究室. 「深層学習 Deep Learning 基礎講座」. https://weblab.t.u-tokyo.ac.jp/lecture/deep-learning/

[10] IBM. 「勾配降下法とは」. https://www.ibm.com/jp-ja/topics/gradient-descent

## 更新ログ

- 2026-04-30: 初版作成。forward、loss、backward、optimizer.step、epoch、validationの役割をPyTorch風training loopを中心に整理し、既存ノートへの内部リンクとMOC更新候補を追加。
