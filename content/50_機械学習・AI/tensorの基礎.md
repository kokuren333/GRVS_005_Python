---
title: "tensorの基礎"
description: "shape、dtype、device、演算、自動微分の入口としてtensorを整理する。"
aliases:
  - "テンソルの基礎"
  - "tensor"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - PyTorch
  - tensor
research_question: "shape、dtype、device、演算、自動微分の入口としてtensorをどう整理すればよいか。"
source_policy: "PyTorch公式ドキュメントを一次情報として優先し、NumPy公式、Python Array API標準、TensorFlow公式日本語ページ、自動微分のサーベイ論文で補強した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# tensorの基礎

## このノートの問い

Pythonで機械学習や数値計算に入るとき、`tensor` を「多次元の数値データ」だけで済ませると、`shape`、`dtype`、`device`、演算、自動微分のつながりが見えにくい。このノートでは、PyTorchの `torch.Tensor` を主な入口にしつつ、NumPyやTensorFlowにも共通する考え方としてtensorを整理する。

## 先に要点

- tensorは、配列や行列に近いデータ構造で、PyTorchではモデルの入力、出力、パラメータを表すために使われる[1]。
- 最初に確認するべき属性は `shape`、`dtype`、`device` である。PyTorch公式チュートリアルも、tensor属性を「形状、データ型、保存先デバイス」として説明している[1]。
- `shape` は各軸の長さ、`dtype` は各要素をどういう型・精度で読むか、`device` はCPUやGPUなどどこに置かれているかを表す。
- tensor演算では、要素ごとの足し算・掛け算、行列積、集約、reshape、転置、スライスなどをまとめて扱う。PyTorchでは多数の演算がCPUやアクセラレータ上で動く[1]。
- broadcastingは、形の違うtensor同士を演算するとき、末尾側の次元から見て「同じ長さ」「片方が1」「片方に次元がない」場合に形をそろえて扱う規則である[4]。
- 自動微分では、勾配を計算したいtensorに `requires_grad=True` を付ける。PyTorchの `torch.autograd` は、主に浮動小数点・複素数tensorに対して勾配計算を提供する[3]。
- `tensor` は [[NumPyの基礎]] の `ndarray` と似ているが、PyTorchではGPUなどのデバイス移動と自動微分が学習ループに直結する点が重要である[1]。

## 背景

Pythonの通常の `list` は柔軟だが、数値計算では「同じ型の数値が規則的な形で並ぶ」ことを前提にしたほうが速く、演算の意味も明確になる。NumPyの `ndarray` は「固定サイズ項目からなる多次元・同質な配列」と説明され、要素の読み方は `dtype` が決める[5]。tensorもこの流れの上にあり、深層学習フレームワークではさらに「どのデバイスで計算するか」「この計算を微分対象にするか」が基本情報になる。

TensorFlow公式日本語ページも、テンソルを `dtype` と呼ばれる均一型の多次元配列として説明し、NumPy配列に近いものとして導入している[7]。ただし、PyTorchの学習では `torch.Tensor` が計算グラフのノードになり、`requires_grad=True` のtensorから派生した計算に対して勾配をたどれる、という理解が必要になる[3][8]。

## 基本概念

### tensor

tensorは、スカラー、ベクトル、行列を一般化した多次元配列として考えるとよい。

```python
import torch

x = torch.tensor([[1.0, 2.0, 3.0],
                  [4.0, 5.0, 6.0]])

x.shape   # torch.Size([2, 3])
x.dtype   # torch.float32 など
x.device  # device(type='cpu') など
```

数学的には、0階のtensorはスカラー、1階はベクトル、2階は行列、3階以上は複数の軸を持つ配列として扱える。ただし実装上は、数学の抽象的なtensorというより「shape、dtype、device、勾配追跡情報を持つ配列オブジェクト」と見るほうが実用的である。

### shape

`shape` は各軸に何個の要素があるかを表す。たとえば `(2, 3)` は「2行3列」と読めるが、より一般には「軸0の長さが2、軸1の長さが3」である。

```python
x = torch.zeros((2, 3, 4))

x.shape      # torch.Size([2, 3, 4])
x.ndim       # 3
x.numel()    # 24
```

`shape` は演算できるかどうかを決める。`(2, 3)` と `(2, 3)` は要素ごとの演算ができる。`(2, 3)` と `(3,)` もbroadcastingで演算できる。一方、`(2, 3)` と `(2,)` は末尾次元の `3` と `2` が合わないので、そのままでは足せない[4]。

### dtype

`dtype` は各要素のデータ型であり、精度、メモリ量、使える演算に関わる。PyTorch公式のTensor Attributesでは、各 `torch.Tensor` が `torch.dtype`、`torch.device`、`torch.layout` を持ち、`torch.dtype` はtensorのデータ型を表すと説明されている[2]。

```python
a = torch.tensor([1, 2, 3])
b = torch.tensor([1.0, 2.0, 3.0])
c = torch.tensor([1, 2, 3], dtype=torch.float64)

a.dtype  # torch.int64 など
b.dtype  # torch.float32 など
c.dtype  # torch.float64
```

初学者がよく見る `dtype` は、`torch.float32`、`torch.float64`、`torch.int64`、`torch.bool` である。機械学習では多くの場合、モデルの重みや入力特徴量は浮動小数点型で扱う。自動微分の対象も、PyTorch公式では浮動小数点型と複素数型が中心である[3]。

### device

`device` はtensorがどこに置かれているかを表す。典型例は `cpu` と `cuda` である。PyTorchのチュートリアルは、tensorがデフォルトではCPU上に作られ、利用可能なアクセラレータへ `.to()` で移すと説明している[1]。

```python
x = torch.rand(2, 3)

if torch.cuda.is_available():
    x = x.to("cuda")

x.device
```

注意点は、同じ演算に参加するtensorは基本的に同じdevice上にある必要があることだ。CPU上のtensorとGPU上のtensorをそのまま足そうとするとエラーになる。エラーを読んだら、まず `x.device`、`y.device` を見る。

### 演算

tensor演算には、要素ごとの演算、行列積、集約、形状変換がある。

```python
x = torch.tensor([[1.0, 2.0],
                  [3.0, 4.0]])
y = torch.ones((2, 2))

x + y       # 要素ごとの足し算
x * y       # 要素ごとの掛け算
x @ y       # 行列積
x.sum()     # 全要素の合計
x.mean(0)   # 軸0方向の平均
x.reshape(4)
```

`*` は要素ごとの掛け算、`@` は行列積であり、意味が違う。ニューラルネットワークの線形層や特徴量変換では、どちらの演算を使っているかを区別することが重要である。

### broadcasting

broadcastingは、形の違うtensor同士を演算できるように、概念上サイズをそろえる規則である。PyTorch公式は、多くの演算がNumPyのbroadcasting semanticsを支持し、broadcast可能なtensor引数はデータをコピーせずに等しいサイズへ拡張できると説明している[4]。

```python
x = torch.ones((2, 3))
bias = torch.tensor([10.0, 20.0, 30.0])

x + bias
# tensor([[11., 21., 31.],
#         [11., 21., 31.]])
```

この例では、`x.shape` は `(2, 3)`、`bias.shape` は `(3,)` である。末尾の次元がどちらも `3` なので、`bias` が各行に足されるように扱われる。実務では、ミニバッチの各サンプルに同じbiasを足す、画像の各チャンネルに同じ正規化係数を掛ける、といった場面で頻出する。

### 自動微分

自動微分は、プログラムで書いた計算から微分値を機械的に計算する仕組みである。機械学習では、損失関数をモデルパラメータで微分し、その勾配でパラメータを更新するために使う。Baydinらのサーベイは、自動微分を、プログラムとして表された数値関数の導関数を効率よく正確に評価する技術群として整理している[8]。

PyTorchでは、勾配を取りたいtensorに `requires_grad=True` を付ける。

```python
x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
y = (x ** 2).sum()

y.backward()
x.grad  # tensor([2., 4., 6.])
```

ここでは、$y = x_1^2 + x_2^2 + x_3^2$ なので、各成分の勾配は $\frac{\partial y}{\partial x_i} = 2x_i$ になる。`backward()` のあと、`x.grad` に勾配が入る。学習ループでは、この勾配を使って重みを更新し、次のstepの前に勾配をリセットする。

## 主要論点

### 1. tensorは「値」だけでなく「形・型・場所」を持つ

tensorを読むときは、まず `shape`、`dtype`、`device` を見る。値が合っていても、`shape` が違えば演算できない。`dtype` が違えば精度やメモリ使用量、微分可否が変わる。`device` が違えば同じ式に参加できない。PyTorch公式チュートリアルが属性としてこの3つを最初に表示しているのは、実務上のデバッグでも同じ順番が有効だからである[1]。

### 2. `shape` はバグの入口でもあり、設計情報でもある

`shape` は単なるサイズ表示ではない。たとえば `(batch, features)`、`(batch, channels, height, width)`、`(sequence, batch, hidden)` のように、各軸に意味がある。axisの意味を決めずに `reshape` や `transpose` を使うと、動くが意味の壊れたコードになる。

### 3. `dtype` は精度と速度のトレードオフを作る

`float64` は精度が高いが重く、深層学習では `float32` や混合精度がよく使われる。整数tensorはラベルやインデックスに向くが、通常は勾配計算の対象ではない。PyTorch autogradが勾配対象として浮動小数点型・複素数型を中心にしている点は、`dtype` と自動微分が切り離せないことを示している[3]。

### 4. `device` は性能だけでなくエラーの原因になる

GPUを使えば速くなる場合があるが、すべてをGPUへ移せばよいわけではない。小さいtensorでは転送コストのほうが目立つこともある。さらに、モデルはGPU、入力はCPUのまま、という状態は典型的なエラー原因である。`model.to(device)` と `batch.to(device)` の両方を見る必要がある。

### 5. 自動微分は「式を覚えているtensor」から始まる

`requires_grad=True` のtensorから計算した結果は、微分に必要な履歴を持つ。したがって、学習中に不用意なin-place操作や `detach()`、`.item()`、NumPy変換を挟むと、勾配の流れを切ってしまうことがある。自動微分を学ぶ最初の目標は、`requires_grad`、`grad`、`backward()`、`no_grad()`、`detach()` の役割を区別することである[3]。

## 信頼できるソースの読み方

- PyTorchで実装する場合は、PyTorch公式チュートリアルとAPIリファレンスを一次情報にする。特に `torch.Tensor`、Tensor Attributes、`torch.autograd`、Broadcasting semanticsを確認する。
- NumPyとの比較では、NumPy公式の `ndarray` とbroadcasting説明を読む。tensorの多くの直感は `ndarray` と共有されるが、PyTorchではdeviceとautogradが加わる。
- 複数ライブラリにまたがる用語は、Python Array API標準を見る。配列ライブラリ間で共通化されるAPIの考え方を確認できる[6]。
- 自動微分の概念的な背景は、BaydinらのJMLRサーベイのようなレビュー論文で補う。実装の細部は公式ドキュメント、概念の位置づけはレビュー論文、という使い分けがよい。

## 日本語ソースで確認した点

日本語では、TensorFlow公式日本語ページ「テンソルの基礎」で、テンソルが `dtype` を持つ均一型の多次元配列として説明され、形状、階数、軸、サイズなどの用語も確認できた[7]。PyTorchについては公式日本語版の同等ページを主要ソースとしては確認できなかったため、PyTorch固有の記述は英語公式ドキュメントを優先した。日本語説明は、用語の読み替えと初学者向けの導入確認に使い、PyTorchの仕様判断には使っていない。

## 限界と未解決問題

- このノートはPyTorchを主軸にしている。TensorFlowやJAXでは、tensor/arrayの不変性、実行モデル、device配置、自動微分APIが異なる。
- `stride`、contiguous、view、storage、memory formatは扱いを最小限にした。高速化やreshapeまわりのバグでは重要になる。
- GPU、CUDA、MPS、XPUなどのdevice差、混合精度、分散学習は別ノートで扱う必要がある。
- 自動微分も入口だけに留めた。計算グラフ、leaf tensor、勾配蓄積、`optimizer.zero_grad()`、`torch.no_grad()`、`detach()` は追加で学ぶ必要がある。

## 次に学ぶべき概念

- broadcasting
- `reshape`、`view`、`permute`、`transpose`
- strideとcontiguous
- `requires_grad` と `backward()`
- leaf tensorと計算グラフ
- `torch.no_grad()` と `detach()`
- 勾配降下法とoptimizer
- GPU/CUDA/MPSとdevice管理
- mixed precision
- DatasetとDataLoader

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[inferenceの基礎]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]

今後の作成候補:

- 機械学習・AIサブMOC
- tensorの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/tensorの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] PyTorch. "Tensors." PyTorch Tutorials. Created 2021-02-10, Last Updated 2025-01-24, Last Verified 2024-11-05. https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html

[2] PyTorch. "Tensor Attributes." PyTorch 2.11 documentation. Last Updated 2025-12-15. https://docs.pytorch.org/docs/stable/tensor_attributes

[3] PyTorch. "Automatic differentiation package - torch.autograd." PyTorch 2.11 documentation. https://docs.pytorch.org/docs/stable/autograd

[4] PyTorch. "Broadcasting semantics." PyTorch 2.11 documentation. Last Updated 2025-09-29. https://docs.pytorch.org/docs/2.11/notes/broadcasting.html

[5] NumPy Developers. "numpy.ndarray." NumPy Manual. https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html

[6] Consortium for Python Data API Standards. "Python array API standard: API specification." 2025.12 documentation. https://data-apis.org/array-api/latest/API_specification/index.html

[7] TensorFlow. "テンソルの基礎." TensorFlow Core. https://www.tensorflow.org/guide/tensor?hl=ja

[8] Baydin, A. G., Pearlmutter, B. A., Radul, A. A., & Siskind, J. M. (2018). "Automatic Differentiation in Machine Learning: a Survey." Journal of Machine Learning Research, 18(153), 1-43. https://www.jmlr.org/papers/v18/17-468.html

## 更新ログ

- 2026-04-30: 初版作成。PyTorch公式、NumPy公式、Python Array API標準、TensorFlow公式日本語ページ、自動微分サーベイを確認し、shape、dtype、device、演算、自動微分の入口として整理した。
