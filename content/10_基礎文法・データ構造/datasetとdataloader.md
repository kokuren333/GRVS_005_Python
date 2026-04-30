---
title: "datasetとdataloader"
description: "PyTorchでデータを読み、ミニバッチ化し、shuffleし、学習ループに渡す仕組みを整理する。"
aliases:
  - "DatasetとDataLoader"
  - "PyTorch Dataset DataLoader"
  - "dataset dataloader"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - PyTorch
  - 機械学習
research_question: "PyTorchでDatasetとDataLoaderをどう分担させると、データ読み込み、batch化、shuffle、学習ループへの受け渡しを安全に整理できるか。"
source_policy: "PyTorch公式チュートリアル、torch.utils.data公式API、再現性ノート、PyTorch論文を一次情報として優先し、日本語ではMicrosoft Learn日本語版と公式チュートリアル翻訳・実装解説を用語確認と学習補助として確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# datasetとdataloader

## このノートの問い

PyTorchでデータを読み、ミニバッチにまとめ、必要に応じてshuffleし、学習ループの `for` に渡す仕組みを、`Dataset` と `DataLoader` の役割分担として整理する。

## 先に要点

- PyTorchのデータ読み込みは、基本的に「1サンプルを返す `Dataset`」と「複数サンプルをバッチとして反復可能にする `DataLoader`」に分けて考えると理解しやすい。[1][2]
- map-style datasetでは、`__len__()` と `__getitem__(idx)` を実装し、`dataset[i]` で1件の `(入力, 正解)` を返せる形にするのが基本である。[1][2]
- `DataLoader(dataset, batch_size=..., shuffle=True)` は、`Dataset` からサンプルを取り出し、既定では `collate_fn` によってテンソルなどを先頭次元に積み、ミニバッチとして返す。[1][2]
- `shuffle=True` は、学習データの順序をエポックごとに変えるための指定であり、map-style datasetではインデックス順序をサンプラー側で変えると理解するとよい。[1][2]
- 学習ループでは `for x, y in train_loader:` の1周が1ミニバッチであり、全ミニバッチを1回処理すると通常は1エポックになる。[1]
- `num_workers` を増やすと複数プロセスでデータ取得できるが、WindowsやmacOSでは `spawn` の注意、乱数seed、重複読み込み、pickle可能性を確認する必要がある。[2][3]
- PyTorchは「Pythonicで命令的な」設計を重視したフレームワークであり、データ処理も通常のPythonコードとして書きやすいことが利点である。[4]

## 背景

深層学習では、画像ファイル、CSV、音声、テキスト、NumPy配列など、モデルに渡す前のデータ形式がばらばらになりやすい。すべてを最初にメモリへ読み込む方法は、小さい教材データでは簡単だが、大きいデータセットではメモリを圧迫し、前処理やデータ拡張も管理しにくい。

PyTorch公式チュートリアルは、データサンプル処理のコードをモデル訓練コードから切り離すために、`torch.utils.data.Dataset` と `torch.utils.data.DataLoader` という2つの基本部品を使うと説明している。[1] この分離により、「どこから1件を読むか」と「どの順序で、何件ずつ、どう束ねるか」を別々に調整できる。

## 基本概念

### Dataset

`Dataset` は「インデックスや反復によって、1件の学習サンプルを返すもの」と考える。典型的な教師あり学習では、1件は `(x, y)`、つまり入力データと正解ラベルの組になる。

map-style datasetを自作する場合は、次の3点を押さえる。

```python
from torch.utils.data import Dataset

class MyDataset(Dataset):
    def __init__(self, paths, labels, transform=None):
        self.paths = paths
        self.labels = labels
        self.transform = transform

    def __len__(self):
        return len(self.paths)

    def __getitem__(self, idx):
        x = load_one_sample(self.paths[idx])
        y = self.labels[idx]
        if self.transform is not None:
            x = self.transform(x)
        return x, y
```

- `__init__`: ファイルパス、ラベル表、前処理など、読み込みに必要な情報を保持する。
- `__len__`: データ件数を返す。
- `__getitem__`: `idx` 番目の1サンプルを読み、必要な前処理をして返す。

PyTorch公式チュートリアルも、カスタムDatasetでは `__init__`、`__len__`、`__getitem__` を実装する例を示している。[1]

### DataLoader

`DataLoader` は、`Dataset` を包んで「forで回せるミニバッチ列」にする。公式APIは、`DataLoader` がdataset上のPython iterableを表し、map-style / iterable-style dataset、読み込み順序のカスタマイズ、自動バッチ化、単一・複数プロセス読み込み、pin memoryなどをサポートすると説明している。[2]

```python
from torch.utils.data import DataLoader

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True,
    num_workers=0,
)

for x, y in train_loader:
    pred = model(x)
    loss = loss_fn(pred, y)
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```

この `for` ループで受け取る `x` と `y` は、1サンプルではなくミニバッチである。たとえば画像が1枚あたり `(1, 28, 28)` なら、`batch_size=64` のとき `x.shape` はおおむね `(64, 1, 28, 28)` になる。[1]

### batch化

batch化とは、複数サンプルを1つのテンソルやコンテナにまとめること。`Dataset` が1件ずつ返した値を、`DataLoader` が `batch_size` 件ごとに集める。既定の `collate_fn` は、同じ形のテンソルを先頭次元に積むので、学習ループ側は「1件ずつ」ではなく「まとめて」計算できる。[2]

ただし、サンプルごとに長さが違う文章、可変サイズ画像、辞書形式の複雑なデータでは、既定のまとめ方では足りないことがある。その場合は `collate_fn` を自作し、padding、リストのまま保持、辞書の整形などを明示する。

### shuffle

`shuffle=True` は、学習用データの取り出し順をランダム化する指定である。公式チュートリアルでは、学習時にはミニバッチで渡し、エポックごとにデータをreshuffleし、必要ならマルチプロセスで読み込みを高速化すると説明している。[1]

map-style datasetでは、実際には「データそのものを並べ替える」というより、「どのインデックスをどの順で取り出すか」を `Sampler` が決めると理解するとよい。PyTorch公式APIは、map-style datasetではmain processがsamplerでインデックスを生成してworkerへ送るため、shuffleのランダム性はmain process側で行われると説明している。[2]

### sampler

`sampler` は、データを取り出す順序を明示的に制御する部品である。`shuffle=True` はよく使う簡易指定だが、クラス不均衡への対応、分散学習、検証用の固定順、重み付きサンプリングなどでは `sampler` や `batch_sampler` を直接指定することがある。[2]

注意点として、`shuffle` と `sampler` は同じ「順序制御」に関わるため、通常は同時に指定しない。自分で `sampler` を渡すなら、順序の責任は `sampler` に寄せる。

### iterable-style dataset

すべてのデータが `dataset[i]` で取れるとは限らない。ストリーミング、巨大ログ、逐次生成データのように、インデックスではなく順番に流れてくるデータには `IterableDataset` が向く。[2]

ただし、複数workerでiterable-style datasetを使うと、各workerがdatasetのコピーを持つため、単純に実装すると同じデータを重複して読むことがある。公式APIは、`get_worker_info()` や `worker_init_fn` を使ってworkerごとに読み取り範囲を分ける例を示している。[2]

## 主要論点

### 1. Datasetは「読み方」、DataLoaderは「渡し方」

初学者が混乱しやすい点は、`Dataset` と `DataLoader` のどちらが「データを読む」のかである。実装上は `Dataset.__getitem__` がファイルを開いたり配列を作ったりすることが多い。一方、学習ループに渡す単位、順序、バッチ化、並列読み込みは `DataLoader` が担当する。[1][2]

したがって、設計の目安は次のようになる。

| 関心 | 主な置き場所 | 例 |
|---|---|---|
| 1件の場所を知る | `Dataset.__init__` | CSVからファイルパスとラベルを読む |
| 1件を取り出す | `Dataset.__getitem__` | 画像を開く、テンソル化する、ラベルを返す |
| 件数を返す | `Dataset.__len__` | `len(paths)` |
| 何件ずつ渡す | `DataLoader` | `batch_size=64` |
| 順序を変える | `DataLoader` / `Sampler` | `shuffle=True` |
| 並列で読む | `DataLoader` | `num_workers=4` |
| 複雑な束ね方 | `collate_fn` | 可変長系列のpadding |

### 2. 学習ループに見えるのは「batch」である

`for x, y in train_loader:` の1回の `x, y` は、1サンプルではなくミニバッチである。損失計算、誤差逆伝播、optimizer更新はこのミニバッチ単位で行う。つまり、`Dataset` の `__getitem__` が返す形と、`DataLoader` が返す形は1次元増えることが多い。

```python
x0, y0 = train_dataset[0]
print(x0.shape)  # 例: torch.Size([1, 28, 28])

xb, yb = next(iter(train_loader))
print(xb.shape)  # 例: torch.Size([64, 1, 28, 28])
```

この違いを意識すると、モデルに渡す直前のshapeエラーを追いやすくなる。

### 3. `shuffle=True` は訓練用、検証・テストでは固定順が基本

訓練データでは、順序に依存した学習の偏りを避けるため、`shuffle=True` を使うことが多い。[1] 一方、検証・テストでは評価値を比較しやすくするため、通常は `shuffle=False` にして順序を固定する。評価指標自体は順序に依存しないことが多いが、予測結果と元データの対応、エラー分析、再現性の面で固定順の方が扱いやすい。

### 4. `num_workers` は速くなるとは限らない

`num_workers > 0` にすると、データ読み込みをサブプロセスへ分散できる。しかし、データが小さい、前処理が軽い、ストレージが遅い、プロセス起動コストが大きい、Windowsで `spawn` の制約に引っかかる、といった場合は期待通り速くならない。

PyTorch公式APIは、WindowsやmacOSでは `spawn()` が既定のmultiprocessing start methodであり、main scriptを `if __name__ == "__main__":` で保護すること、`collate_fn` や `worker_init_fn`、dataset codeをトップレベル定義にすることを注意点として挙げている。[2]

### 5. 再現性にはDataLoaderの乱数も関係する

seedを固定しても、PyTorchはリリース、プラットフォーム、CPU/GPUの違いをまたいだ完全再現を保証しない。[3] ただし、同じ環境での揺れを減らすには、`torch.manual_seed()`、PythonやNumPyのseed、DataLoader workerのseed設定をそろえる。

PyTorchの再現性ノートは、DataLoader workerはマルチプロセス読み込み時の乱数再設定アルゴリズムに従ってreseedされるため、`worker_init_fn` と `generator` を使う例を示している。[3]

```python
import random
import numpy as np
import torch
from torch.utils.data import DataLoader

def seed_worker(worker_id):
    worker_seed = torch.initial_seed() % 2**32
    np.random.seed(worker_seed)
    random.seed(worker_seed)

g = torch.Generator()
g.manual_seed(0)

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True,
    num_workers=2,
    worker_init_fn=seed_worker,
    generator=g,
)
```

## 信頼できるソースの読み方

このテーマでは、最優先で読むべき資料はPyTorch公式の `torch.utils.data` APIリファレンスである。`DataLoader` の引数、map-style / iterable-style dataset、sampler、multiprocessing、workerの乱数、pin memoryなどの詳細は、バージョン差や実装上の注意があるため、ブログ記事より公式APIを優先する。[2]

初学者向けの全体像は、PyTorch公式チュートリアルの "Datasets & DataLoaders" が読みやすい。ここでは、`Dataset` がサンプルとラベルを保持し、`DataLoader` がdatasetの周囲にiterableを作ってアクセスしやすくする、という役割分担が簡潔に示されている。[1]

PyTorchというフレームワークの設計思想を確認するには、NeurIPS 2019のPyTorch論文が背景資料になる。論文は、PyTorchがPythonicで命令的なスタイル、デバッグしやすさ、GPUなどの高速化を両立する設計を述べている。[4] ただし、Dataset/DataLoaderの引数仕様そのものは論文ではなく公式ドキュメントで確認する。

`DataLoader2` やTorchDataの記事を読むときは注意が必要である。TorchData公式ドキュメントは、2024年6月のstatus updateとして、DataPipesとDataLoader V2を継続開発・保守しない方向に再集中し、torchdata 0.8.0で非推奨、0.9.0で削除すると説明している。[6] 入門段階では、まず `torch.utils.data.Dataset` と `torch.utils.data.DataLoader` を軸に学ぶのが安全である。

## 日本語ソースで確認した点

日本語では、Microsoft Learn日本語版のPyTorchチュートリアルで、`torch.utils.data.Dataset` をデータセット表現、`torch.utils.data.DataLoader` をデータアクセスとバッチ保持のためのラッパーとして説明していることを確認した。[7] これは公式PyTorchチュートリアルの役割分担と整合する。

また、ClassCatのPyTorchチュートリアル翻訳では、データセットコードを訓練コードから切り離す説明、`Dataset` と `DataLoader` の基本例、`batch_size` と `shuffle` の説明を日本語で確認できる。[8] ただし翻訳・解説記事なので、最新の引数仕様やmultiprocessingの細部はPyTorch公式APIで確認する。

日本語の実装解説として、ぶつりやAIの記事では、`Dataset` が1件を返し、`DataLoader` がバッチ単位で取得し、shuffleや並列処理を担当する、という初学者向けの整理を確認した。[9] 個人運営の解説であるため一次資料ではないが、公式説明と矛盾しない範囲で理解補助として扱う。

## 限界と未解決問題

- このノートはPyTorchの標準的な `Dataset` / `DataLoader` 入門に範囲を絞っており、分散学習の `DistributedSampler`、WebDataset、Hugging Face Datasets、torchdataの詳細は扱わない。
- 画像、テキスト、音声、表データでは、適切な `Dataset` 実装や `collate_fn` が異なる。特に自然言語処理ではpadding、mask、tokenizerとの接続が重要になる。
- `num_workers`、`pin_memory`、`prefetch_factor`、`persistent_workers` の最適値は、CPU、GPU、ストレージ、前処理の重さ、OSによって変わる。公式仕様だけでなく、実測が必要である。
- データ拡張を `Dataset.__getitem__` に入れるか、transformとして外に出すか、事前処理済みデータとして保存するかは、再現性、速度、保存容量のトレードオフになる。
- PyTorchの細かなAPIはバージョンで変わるため、実際に使う環境の公式ドキュメントを確認する必要がある。

## 次に学ぶべき概念

- PyTorchのTensorとshape
- `torchvision.transforms` とデータ拡張
- `collate_fn` と可変長データのpadding
- `Sampler`、`RandomSampler`、`WeightedRandomSampler`
- `DistributedSampler` と分散学習
- `pin_memory` とCPU/GPU間転送
- `num_workers` とmultiprocessing
- 再現性、random seed、deterministic algorithms
- train / validation / test split
- Hugging Face DatasetsやWebDatasetなど外部データパイプライン

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[dictの基礎]]
- [[for文の基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- datasetとdataloaderの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/datasetとdataloader.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] PyTorch Contributors. "Datasets & DataLoaders." PyTorch Tutorials. Last updated 2025-09-24. https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html

[2] PyTorch Contributors. "torch.utils.data." PyTorch documentation. https://docs.pytorch.org/docs/stable/data.html

[3] PyTorch Contributors. "Reproducibility." PyTorch documentation. Last updated 2025-10-03. https://docs.pytorch.org/docs/stable/notes/randomness.html

[4] Paszke, A., Gross, S., Massa, F., et al. (2019). "PyTorch: An Imperative Style, High-Performance Deep Learning Library." Advances in Neural Information Processing Systems 32. https://papers.nips.cc/paper/9015-pytorch-an-imperative-style-high-performance-deep-learning-library

[5] PyTorch Contributors. "Datasets." Torchvision documentation. https://docs.pytorch.org/vision/stable/datasets.html

[6] PyTorch Contributors. "DataLoader2." TorchData documentation. https://docs.pytorch.org/data/0.9/dataloader2.html

[7] Microsoft. "分類のために PyTorch ML モデルを準備する." Microsoft Learn 日本語版. https://learn.microsoft.com/ja-jp/windows/ai/windows-ml/tutorials/pytorch-data

[8] ClassCat. "PyTorch 2.0 チュートリアル : 入門 : Dataset と DataLoader." ClassCat Blog. https://torch.classcat.com/2023/03/17/pytorch-2-0-tutorials-beginner-basics-data/

[9] ぶつりやAI. "PyTorch の Dataset と DataLoader をわかりやすく解説." https://ai-physics-lab.com/ja/pytorch-dataset-dataloader-guide/

## 更新ログ

- 2026-04-30: 初版作成。PyTorchの `Dataset` と `DataLoader` の役割分担、batch化、shuffle、sampler、multiprocessing、再現性の注意点を整理した。
