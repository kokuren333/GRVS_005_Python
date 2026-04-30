---
title: "PyTorchの全体像"
description: "tensor、dataset、dataloader、model、loss、optimizer、training loopを、PyTorchで深層学習を実装するための一連の部品として体系化する。"
aliases:
  - "PyTorch入門"
  - "PyTorch学習ループ"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - PyTorch
research_question: "PyTorchのtensor、dataset、dataloader、model、loss、optimizer、training loopは、どの役割分担でつながっているのか。"
source_policy: "PyTorch公式チュートリアル/APIリファレンス、NeurIPS論文、最適化手法の原論文を主根拠とし、日本語ソースは用語確認と学習者向け説明の補助として扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# PyTorchの全体像

## このノートの問い

PyTorchで深層学習を始めると、`tensor`、`Dataset`、`DataLoader`、`nn.Module`、loss、optimizer、training loopが次々に出てくる。このノートでは、それぞれを個別のAPI暗記ではなく、「データを取り出し、テンソルにし、モデルで予測し、損失を測り、勾配を計算し、パラメータを更新する」流れとして整理する。

## 先に要点

- PyTorchは、Pythonらしい命令型の書き方とGPU等の高速計算を両立する深層学習ライブラリとして設計されており、ユーザーが通常のPythonコードとしてモデルや学習処理を制御できる点が中核にある[1]。
- `tensor`はPyTorchの数値計算の基本単位であり、多次元配列、データ型、device、勾配追跡の有無を持つ。NumPy配列に近いが、GPU実行と自動微分に直接つながる点が重要である[2][3]。
- `Dataset`は「1件のデータをどう取り出すか」を表し、`DataLoader`はそれをミニバッチ化、シャッフル、並列読み込みなどでtraining loopに渡す役割を持つ[4][5]。
- `model`は多くの場合 `torch.nn.Module` のサブクラスとして定義し、層やパラメータを保持し、`forward()`で入力テンソルから出力テンソルへの計算を記述する[6]。
- lossは予測と正解のずれをスカラーにまとめる関数であり、`loss.backward()`が自動微分により各パラメータの勾配を計算する[7]。
- optimizerは、計算済みの勾配を使ってモデルのパラメータを更新する。PyTorch公式ドキュメントでは、典型的な順序として `zero_grad()`、forward、loss計算、`backward()`、`step()` が示されている[8]。
- training loopはPyTorchの部品をつなぐ「制御コード」である。高水準フレームワークが隠す部分を自分で書くため、柔軟だが、勾配初期化、train/eval切替、device転送、検証時の `torch.no_grad()` を忘れやすい。

## 背景

PyTorchを学ぶときの混乱は、「数学」「データ処理」「Pythonオブジェクト指向」「GPU」「最適化」が同時に出てくることから生じる。実装上は、次の流れに分けると見通しがよい。

1. データを準備する: ファイル、配列、表、画像、テキストなどを読み、1件ずつ取り出せる形にする。
2. ミニバッチを作る: 複数サンプルをまとめてテンソルにし、モデルへ渡す。
3. モデルを定義する: 入力テンソルを出力テンソルへ変換する関数を作る。
4. 損失を計算する: 出力と正解のずれを1つの値にする。
5. 勾配を計算する: 自動微分でパラメータごとの改善方向を求める。
6. パラメータを更新する: optimizerが学習率やアルゴリズムに従って重みを変える。
7. これをepochとbatchの二重ループで繰り返す。

公式のLearn the Basicsでも、機械学習ワークフローはデータ、モデル作成、パラメータ最適化、保存という流れで説明されている[2]。したがって、PyTorchの全体像は「部品名の羅列」ではなく、「学習のパイプライン」として読むのがよい。

## 基本概念

### tensor

`torch.Tensor`はPyTorchの計算対象である。通常は数値の多次元配列として使い、`shape`、`dtype`、`device`を確認しながら処理する。`torch.tensor()`はPythonのリスト、NumPy配列、スカラーなどからテンソルを作れるが、既存テンソルから作るときはコピーや勾配履歴の扱いに注意が必要で、公式リファレンスは `clone()`、`detach()`、`requires_grad_()` などを使った明示的な処理を推奨している[3]。

初学者が最初に見るべき属性は次である。

```python
import torch

x = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

x.shape   # torch.Size([2, 2])
x.dtype   # torch.float32 など
x.device  # cpu または cuda など
```

NumPyの `ndarray` に慣れている場合は、[[NumPyの基礎]] の `shape` と `dtype` の考え方がそのまま役に立つ。ただしPyTorchでは、テンソルが「勾配計算グラフの節点」になりうる点が決定的に違う。

### Dataset

`Dataset`は「データ全体」ではなく、「指定されたindexに対して1件の入力と正解を返す規約」と考えるとよい。map-style datasetでは `__getitem__()` と `__len__()` を実装し、`dataset[i]`で1サンプルを返す[5]。

```python
from torch.utils.data import Dataset

class MyDataset(Dataset):
    def __init__(self, rows):
        self.rows = rows

    def __len__(self):
        return len(self.rows)

    def __getitem__(self, idx):
        x, y = self.rows[idx]
        return x, y
```

ここで重要なのは、`Dataset`はまだ「学習する単位のバッチ」を作らないことである。責務は1件のデータ取得、前処理、ラベルとの対応付けにある。

### DataLoader

`DataLoader`は`Dataset`からサンプルを取り出し、ミニバッチ化してtraining loopへ渡す反復可能オブジェクトである。公式チュートリアルは、`Dataset`がサンプルとラベルを1件ずつ取り出し、`DataLoader`がミニバッチ、シャッフル、並列読み込みなどを扱うと説明している[4]。APIリファレンスでも、`DataLoader`はmap-style/iterable-style dataset、読み込み順、automatic batching、multiprocessing、memory pinningを支援する中心的クラスとされる[5]。

```python
from torch.utils.data import DataLoader

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True,
)

for X, y in train_loader:
    # X, y は1件ではなくミニバッチ
    pass
```

`DataLoader`を理解すると、training loopの `for X, y in train_loader:` が「データセット全体から、学習用の小分けされた束を順番に受け取る場所」だと分かる。

### model

PyTorchのモデルは、多くの場合 `torch.nn.Module` を継承して作る。公式リファレンスは `Module` をすべてのニューラルネットワークモジュールの基底クラスとし、モデルもこのクラスを継承すべきだと説明している[6]。

```python
import torch.nn as nn

class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(784, 128),
            nn.ReLU(),
            nn.Linear(128, 10),
        )

    def forward(self, x):
        return self.layers(x)
```

`__init__()`では層を部品として登録し、`forward()`では入力から出力への計算を書く。`nn.Module`に登録されたサブモジュールやパラメータは、`model.parameters()`でoptimizerに渡せる。ここで[[classの基礎]]、[[functionの作り方]]、[[object-oriented programmingの入口]]の理解が効いてくる。

### loss

lossは、モデル出力と正解のずれを測る関数である。分類なら `nn.CrossEntropyLoss()`、回帰なら `nn.MSELoss()` などが典型例になる。深層学習の訓練では、最終的に「このlossを小さくするようにパラメータを変える」ことが目的になる。

数式で書けば、モデルを $f_\theta$、入力を $x$、正解を $y$、損失関数を $L$ として、訓練はおおむね次の最小化問題として見られる。

$$
\min_\theta \frac{1}{N}\sum_{i=1}^{N} L(f_\theta(x_i), y_i)
$$

PyTorchでは、lossがテンソルとして計算され、そのテンソルに対して `backward()` を呼ぶことで、計算グラフをたどって各パラメータの勾配が求まる[7]。

### autograd

`torch.autograd`はPyTorchの自動微分エンジンである。公式チュートリアルでは、ニューラルネットワーク訓練でよく使うbackpropagationにおいて、lossの各パラメータに関する勾配を計算するために使われると説明されている[7]。

```python
pred = model(X)
loss = loss_fn(pred, y)
loss.backward()
```

`loss.backward()`の後、各パラメータの `.grad` に勾配が蓄積される。蓄積されるという仕様のため、通常は次のバッチを処理する前に `optimizer.zero_grad()` で勾配を初期化する必要がある[8]。

### optimizer

optimizerは、勾配を使ってパラメータを更新するオブジェクトである。PyTorch公式リファレンスでは、`torch.optim`は各種最適化アルゴリズムを実装するパッケージであり、optimizerは現在の状態を保持し、計算済み勾配に基づいてパラメータを更新すると説明されている[8]。

```python
import torch.optim as optim

optimizer = optim.Adam(model.parameters(), lr=1e-3)
```

`SGD`は基本的な確率的勾配降下法で、`Adam`は勾配の一次・二次モーメントの推定を使う適応的な一次最適化手法である。Adamの原論文は、大規模データやノイズの多い勾配に向く、実装しやすい確率的最適化手法として提案している[9]。

### training loop

training loopは、これまでの部品を実際につなぐ場所である。

```python
for epoch in range(num_epochs):
    model.train()

    for X, y in train_loader:
        X, y = X.to(device), y.to(device)

        pred = model(X)
        loss = loss_fn(pred, y)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

この最小形では、1つのbatchごとに「データをdeviceへ移す、予測する、lossを計算する、勾配を消す、逆伝播する、更新する」という処理を行う。公式のoptimizerドキュメントでも、`optimizer.zero_grad()`、出力計算、loss計算、`loss.backward()`、`optimizer.step()`という順序が例示されている[8]。

検証では、パラメータ更新も勾配計算も行わない。

```python
model.eval()

with torch.no_grad():
    for X, y in val_loader:
        X, y = X.to(device), y.to(device)
        pred = model(X)
        val_loss = loss_fn(pred, y)
```

`model.train()`と`model.eval()`は、DropoutやBatchNormのように訓練時と評価時で挙動が変わる層に影響する[6]。そのため、単なる見た目の儀式ではなく、モデルの状態を切り替える操作として理解する。

## 主要論点

### 1. DatasetとDataLoaderを分けると、モデルがデータ形式に汚染されにくい

`Dataset`は1件のデータ取得、`DataLoader`はバッチ化と読み込み制御、`model`はテンソルからテンソルへの写像に集中する。この分離によって、CSV、画像フォルダ、データベース、生成データなど入力元が変わっても、モデル本体を大きく変えずに済む。公式チュートリアルも、データサンプル処理をモデル訓練コードから切り離すことで可読性とモジュール性を高める、という動機を明示している[4]。

### 2. modelは「重みを持つ関数」として見る

`nn.Module`はPythonのクラスだが、概念的には「パラメータ $\theta$ を持つ関数 $f_\theta(x)$」である。`forward()`は関数の中身、`model.parameters()`は更新対象の重み一覧、`model.to(device)`はその重みやbufferをCPU/GPUへ移す操作と見ると分かりやすい[6]。

### 3. loss.backward()は更新ではない

`loss.backward()`は勾配を計算するだけで、パラメータを更新しない。実際に重みを変えるのは `optimizer.step()` である[8]。この分離は、勾配累積、複数lossの合成、勾配クリッピング、mixed precision、分散学習などの応用で重要になる。

### 4. zero_grad()を忘れると勾配が蓄積する

PyTorchでは勾配が自動で上書きされず、蓄積される。これは意図的に勾配累積を行う場面では便利だが、通常のミニバッチ学習では各batchの前に `optimizer.zero_grad()` を呼ばないと、前のbatchの勾配が混ざる[8]。

### 5. training loopは柔軟性の源泉であり、事故の発生源でもある

PyTorchは命令型・Pythonicな設計により、訓練処理を通常のPythonコードとして書ける[1]。これはデバッグしやすく、研究や実験に向く。一方で、train/eval切替、device転送、勾配初期化、検証時の `torch.no_grad()`、乱数seed、DataLoaderのworker設定などを自分で管理する必要がある。

## 信頼できるソースの読み方

PyTorchの基礎では、まずPyTorch公式ドキュメントを一次情報として読む。特に、チュートリアルは概念の流れを確認するために、APIリファレンスは引数・返り値・注意点を確認するために使い分けるのがよい[2][3][4][5][6][8]。

設計思想や「なぜPyTorchはこの形なのか」は、NeurIPS 2019のPyTorch論文が強い根拠になる。この論文は、PyTorchが命令型・Pythonicなプログラミングスタイル、Pythonプログラムとしての制御、GPUなどの高速実行を両立する設計を説明している[1]。

optimizerについては、PyTorchのAPI説明だけでなく、代表的手法の原論文も読むとよい。たとえばAdamを使うなら、`torch.optim.Adam`の引数だけでなく、Adamが一次・二次モーメント推定に基づく適応的な確率的最適化手法であることを原論文で確認できる[9]。

ブログや日本語記事は、用語やコードの読み下しには有用だが、バージョン差や省略がある。API仕様、警告、推奨順序は公式ドキュメントで確認する。

## 日本語ソースで確認した点

日本語では、PyTorch公式チュートリアルの翻訳・解説記事や、日本語の学習者向けブログを確認した。ClassCatのPyTorchチュートリアル翻訳では、`train_loop`と`test_loop`の形、`CrossEntropyLoss`、`SGD`、`zero_grad()`、`backward()`、`step()`の並びが公式チュートリアルに沿って説明されている[10]。また、日本語のDataLoader解説では、Datasetからサンプルを取得してミニバッチを作る、という説明が確認できる[11]。

ただし、これらは公式仕様の代替ではなく、学習者が日本語で概念を確認するための補助資料として扱う。PyTorchはバージョン更新が速いため、実装時には英語の公式ドキュメントで対象バージョンのAPIを確認する。

## 限界と未解決問題

このノートは全体像を優先したため、次の詳細は扱っていない。

- `torch.compile`、TorchScript、ONNX exportなどの実行最適化・配布
- mixed precision、勾配クリッピング、scheduler、checkpoint、early stopping
- `IterableDataset`、custom `collate_fn`、distributed sampler
- CUDAメモリ管理、`pin_memory`、non-blocking transfer
- CNN、RNN、Transformerなど具体的なモデル構造
- 再現性、乱数seed、DataLoader workerの乱数制御
- 評価指標、データリーク、検証設計、実験管理

初学者にとって最初のゴールは、これらを一度に理解することではなく、まず小さなtraining loopを自分で読めるようにすることである。

## 次に学ぶべき概念

- Tensorの `shape`、`dtype`、`device`
- `requires_grad` と計算グラフ
- `Dataset` の `__len__()` と `__getitem__()`
- `DataLoader` の `batch_size`、`shuffle`、`num_workers`
- `nn.Module`、`forward()`、`model.parameters()`
- 分類の `CrossEntropyLoss`
- 回帰の `MSELoss`
- `SGD`、`Adam`、学習率
- `optimizer.zero_grad()`、`loss.backward()`、`optimizer.step()`
- `model.train()` と `model.eval()`
- `torch.no_grad()`
- train/validation/test分割
- epoch、batch、iteration
- checkpoint保存と読み込み
- GPUメモリとbatch size

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]
- [[scikit-learnで回帰する]]

今後の作成候補:

- 機械学習・AIサブMOC
- PyTorchの全体像の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/PyTorchの全体像.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] Paszke, A., Gross, S., Massa, F., et al. (2019). "PyTorch: An Imperative Style, High-Performance Deep Learning Library." Advances in Neural Information Processing Systems 32. https://papers.nips.cc/paper/9015-pytorch-an-imperative-style-high-performance-deep-learning-library ; DOI URL: https://doi.org/10.48550/arXiv.1912.01703

[2] PyTorch. "Learn the Basics." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/basics/intro.html

[3] PyTorch. "torch.tensor." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.tensor.html ; "torch." https://docs.pytorch.org/docs/stable/torch.html

[4] PyTorch. "Datasets & DataLoaders." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html

[5] PyTorch. "torch.utils.data." PyTorch documentation. https://docs.pytorch.org/docs/stable/data.html

[6] PyTorch. "torch.nn.Module." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html ; "torch.nn." https://docs.pytorch.org/docs/stable/nn.html

[7] PyTorch. "Automatic Differentiation with torch.autograd." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html

[8] PyTorch. "torch.optim." PyTorch documentation. https://docs.pytorch.org/docs/stable/optim.html

[9] Kingma, D. P., & Ba, J. (2014/2017). "Adam: A Method for Stochastic Optimization." arXiv:1412.6980. DOI URL: https://doi.org/10.48550/arXiv.1412.6980

[10] ClassCat. "PyTorch 1.8 : PyTorch の学習 : 基本 - モデル・パラメータを最適化する." ClassCat Blog. https://torch.classcat.com/2021/03/17/pytorch-1-8-tutorials-beginner-basics-optimization/

[11] pystyle. "Pytorch - DataLoader の使い方について解説." https://pystyle.info/pytorch-dataloader/

## 更新ログ

- 2026-04-30: 初稿作成。PyTorch公式チュートリアル/APIリファレンス、NeurIPS論文、Adam原論文、日本語解説ソースを確認し、tensor、Dataset、DataLoader、model、loss、optimizer、training loopの関係を整理した。既存ノートへのリンクとMOC更新候補を記事内に記載した。
