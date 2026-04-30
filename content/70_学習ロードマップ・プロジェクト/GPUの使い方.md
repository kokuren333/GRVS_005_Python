---
title: "GPUの使い方"
description: "PythonでGPUを使うときのCUDA、device、GPUメモリ、batch size、CPU/GPU転送、ColabとローカルGPUの基本を整理する。"
aliases:
  - "GPUの使い方"
  - "PythonでGPUを使う"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - GPU
  - CUDA
research_question: "CUDA、device、メモリ、batch size、CPU/GPU転送、ColabやローカルGPUの基本をどう整理すれば、Python初学者がGPU実行の失敗を切り分けられるか。"
source_policy: "CUDA、PyTorch、TensorFlow、Google Colab、NVIDIAの公式ドキュメントを中心に確認し、日本語ではTensorFlow公式日本語ページとColab公式FAQを確認した。実装詳細はバージョン差があるため公式ドキュメントを優先する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# GPUの使い方

## このノートの問い

Pythonで機械学習や数値計算をするとき、GPUは「速くなる魔法の装置」ではなく、CPUとは別の計算装置とメモリを持つ実行先である。CUDA、`device`、GPUメモリ、batch size、CPU/GPU転送、Colab、ローカルGPUの基本をどう押さえれば、エラーや遅さの原因を自分で切り分けられるかを整理する。

## 先に要点

- GPUを使うとは、計算とデータをGPU側のdeviceに置き、GPU向けに実装された演算を実行することを指す。NVIDIAのCUDAモデルでは、CPU側をhost、GPU側をdeviceとして扱い、両者はそれぞれのメモリを持つ[1]。
- PyTorchでは `torch.cuda.is_available()` でCUDA利用可否を確認し、テンソルやモデルを `cuda` deviceへ移す。CUDAテンソルはCPUテンソルと同じようなAPIを持つが、計算はGPUを使う[2]。
- TensorFlowではGPU実装がある演算は、明示的に別deviceを指定しない限りGPUが優先される。GPUが見えているかは `tf.config.list_physical_devices('GPU')` で確認できる[3]。
- `model.to(device)` だけでは足りない。入力テンソル、教師ラベル、モデル、損失計算に必要なテンソルが同じdevice上にある必要がある。CPUテンソルとGPUテンソルを混ぜると、フレームワーク側でエラーになるか、余計な転送が発生する[2]。
- GPUメモリはCPUメモリとは別枠で、モデルの重み、勾配、optimizer状態、中間活性、入力batchが載る。batch sizeを増やすほど一般にメモリ使用量とスループットは増えやすいが、OOMや精度・学習率調整の問題も起きる[4]。
- CPU/GPU転送はコストが高い。毎ステップで小さいテンソルを何度も `.cpu()`、`.numpy()`、`.item()` するより、転送回数を減らし、まとめて処理するほうが基本方針になる。CUDAではhost-device間コピーや非同期実行、pinned memoryが性能に関わる[1][5]。
- ColabはセットアップなしでGPU/TPU等の計算資源へアクセスできるホスト型Jupyter Notebookサービスだが、無料枠には利用制限があり、割り当てられるGPUも固定ではない[6]。
- ローカルGPUでは、GPU本体、NVIDIA driver、CUDA対応のPyTorch/TensorFlowビルド、Python環境の組み合わせを確認する。PyTorch公式は、ローカル導入後に `torch.cuda.is_available()` でGPU driverとCUDA/ROCmが有効か確認する手順を示している[7]。

## 背景

CPUは汎用的な逐次処理やOS全体の制御に向き、GPUは多数の似た計算を並列に走らせる用途に向く。ディープラーニングでGPUがよく使われるのは、行列積、畳み込み、テンソル演算のように大量の同型計算が多いからである。PyTorchやTensorFlowを使う場合、利用者がCUDA C++のkernelを直接書かなくても、フレームワークが内部でCUDAやcuDNNなどのGPU向け実装を呼び出す。

ただし、GPUは「Pythonコード全体を自動で速くする」ものではない。Pythonの通常の `for` ループ、文字列処理、ファイルI/O、前処理、CPU上のNumPy計算は、そのままではGPUで実行されない。GPUに載るのは、GPU対応ライブラリのテンソル演算であり、そこにデータを置く必要がある。この点は、[[NumPyの基礎]]で扱う配列計算の発想から一段進んで、「配列がどのdeviceにあるか」まで意識する段階だと考えるとよい。

## 基本概念

### CUDA

CUDAはNVIDIAのGPU向け並列計算プラットフォームである。NVIDIAの公式ガイドは、CUDAのプログラミングモデルをhostとdeviceに分け、kernelはdevice memory上のデータを扱うものとして説明している[1]。Python利用者にとってのCUDAは、多くの場合「NVIDIA GPUをPyTorchやTensorFlowから使うための基盤」として現れる。

注意したいのは、`pip install torch` で入るPyTorchのCUDA対応、PCに入っているNVIDIA driver、CUDA Toolkit、GPUの世代が別の層だという点である。通常の学習用途では、PyTorch公式のインストールコマンドに従い、使うOS・パッケージ管理・CUDAバージョンを選ぶのが安全である[7]。

### device

`device` は「計算とテンソルをどこに置くか」を表す名前である。典型的にはCPUなら `cpu`、NVIDIA GPUなら `cuda` または `cuda:0`、2枚目なら `cuda:1` のように指定する。

PyTorchの最小形は次のようになる。

```python
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

x = torch.randn(1024, 1024, device=device)
w = torch.randn(1024, 1024, device=device)
y = x @ w

print(device, y.device)
```

学習では、モデルとデータを同じdeviceにそろえる。

```python
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = model.to(device)

for xb, yb in loader:
    xb = xb.to(device)
    yb = yb.to(device)

    optimizer.zero_grad()
    pred = model(xb)
    loss = loss_fn(pred, yb)
    loss.backward()
    optimizer.step()
```

PyTorchのCUDA semanticsでは、CUDAテンソルは作成時のdeviceに置かれ、演算結果も基本的に同じdeviceに置かれる。複数GPUにまたがる演算は、明示的なコピーなどを除いて通常は許されない[2]。

### GPUメモリ

GPUメモリは、CPUのRAMとは別の資源として考える。学習時には少なくとも次がGPUメモリを消費する。

- モデルのパラメータ
- 勾配
- optimizer状態、たとえばAdamの1次・2次モーメント
- forward/backwardの中間活性
- 入力batchと教師ラベル
- フレームワークのキャッシュや一時バッファ

そのため、`nvidia-smi` で見える使用量が「今あるテンソルの総量」と一致しないことがある。PyTorchには `torch.cuda.memory_allocated()`、`memory_reserved()`、`memory_summary()` などのメモリ確認APIがあり、CUDA memory allocatorの状態を確認できる[8]。TensorFlowはデフォルトで見えているGPUメモリのほぼ全体をmapする設計を説明しており、必要に応じてmemory growthや論理GPUのメモリ上限を設定できる[3]。

### batch size

batch sizeは、1回のforward/backwardで処理するサンプル数である。GPUはまとまったテンソル演算で性能を出しやすいため、小さすぎるbatchではGPU使用率が上がらず、CPU/GPU転送やPython側の待ち時間が目立つことがある。一方でbatch sizeを大きくすると、中間活性や入力データのメモリが増え、OOMになりやすい。

TensorFlow Profilerの公式ガイドは、GPUをより活用してスループットを上げるために、一般にbatch sizeやモデル規模を増やす方針を示しつつ、batch sizeの増加は精度に影響しうるため学習率などのハイパーパラメータ調整が必要だと注意している[4]。実務では「OOMにならない最大」だけでなく、検証精度、学習の安定性、1 epoch時間、再現性を合わせて見る。

OOM時の典型的な調整は次の通り。

- batch sizeを下げる
- mixed precisionを使う
- 入力解像度や系列長を下げる
- 勾配累積で実効batch sizeを稼ぐ
- 不要なテンソル参照を残さない
- 評価時は `torch.no_grad()` や `model.eval()` を使う

PyTorchのAMP資料は、autocastが演算ごとに適した低精度型を選んで性能と精度のバランスを取る仕組み、GradScalerがfloat16勾配のunderflowを抑える仕組みを説明している[9]。

### CPU/GPU転送

GPUで計算するには、入力データをCPUメモリからGPUメモリへ送る必要がある。結果をPython、NumPy、ファイル保存、表示に使うときは、GPUからCPUへ戻す必要がある。この転送は計算そのものより遅くなることがあるため、次の癖を避ける。

```python
# 遅くなりやすい例: 毎ステップでGPU値をCPUへ戻す
for xb, yb in loader:
    xb = xb.to(device)
    pred = model(xb)
    print(pred[0].item())
```

`item()`、`cpu()`、`numpy()` はCPU側で値を必要とするため、GPU処理の待ち合わせを引き起こしやすい。ログは数stepごとにまとめる、評価結果はbatchごとにまとめてCPUへ戻す、学習中の不要な可視化を減らす、という方針が基本になる。

CUDA公式ガイドは、host memoryとdevice memoryのコピー、非同期実行、page-locked/pinned host memoryを説明している。pinned memoryを使うと、条件によってhost-device転送とkernel実行を重ねられる[1]。PyTorchのDataLoaderでは `pin_memory=True` がCUDAテンソルへの転送を速くしうる設定として用意されている[5]。

```python
loader = torch.utils.data.DataLoader(
    dataset,
    batch_size=64,
    shuffle=True,
    num_workers=4,
    pin_memory=True,
)

for xb, yb in loader:
    xb = xb.to(device, non_blocking=True)
    yb = yb.to(device, non_blocking=True)
```

ただし、`pin_memory=True` や `non_blocking=True` は常に劇的に速くなる設定ではない。データサイズ、前処理、ストレージ速度、worker数、GPUの待ち時間を測って判断する。

### Colab

Colabはホスト型Jupyter Notebookサービスで、セットアップなしでGPUやTPUなどの計算資源へアクセスできる[6]。学習用の一時環境として便利だが、次の点を前提にする。

- ランタイムは切断・再起動されることがある。
- 無料枠には利用制限があり、GPUを常に使えるとは限らない[6]。
- 割り当てGPUの種類やメモリ量は固定ではない。
- Driveマウントや外部データ読み込みがボトルネックになることがある。
- ローカル環境とPython/CUDA/ライブラリのバージョンが異なる。

Colabで確認する最小コードは次の通り。

```python
!nvidia-smi

import torch
print(torch.cuda.is_available())
print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else "CPU only")
```

### ローカルGPU

ローカルGPUでは、まず「GPUがあるか」ではなく「現在のPython環境からGPUが見えているか」を確認する。

```python
import torch

print(torch.__version__)
print(torch.cuda.is_available())
if torch.cuda.is_available():
    print(torch.version.cuda)
    print(torch.cuda.get_device_name(0))
```

PyTorch公式のローカル導入ページは、OS、パッケージ管理、言語、compute platformを選んでインストールコマンドを決める形式を取っている。また導入後に `torch.cuda.is_available()` でGPU driverとCUDA/ROCmが有効か確認する手順を示している[7]。Python環境の切り分けは [[virtual environment]] と [[pipと依存関係管理]] の範囲にも関係する。

ローカルでよくある失敗は次の通り。

- CPU版PyTorchを入れている。
- NVIDIA driverが古い、または入っていない。
- CUDA ToolkitとPyTorchのCUDA runtimeを混同している。
- Jupyterのkernelが想定と違う仮想環境を使っている。
- Windows/WSL/Conda/pipをまたいで環境が混ざっている。
- GPUメモリを別プロセスが使っている。

## 主要論点

### 1. GPUを使うコードは「deviceをそろえるコード」である

初学者が最初に覚えるべき実装規則は、モデル、入力、ラベル、補助テンソルを同じdeviceに置くことである。`model.to(device)` だけでは、DataLoaderから来る `xb` や `yb` はCPUのままなので、ループ内で `to(device)` する必要がある。`torch.tensor([1, 2, 3])` のように途中で新しいテンソルを作る場合も、必要なら `device=device` を付ける。

### 2. GPUが速いかどうかは、計算量と転送量で決まる

小さな行列、短いループ、頻繁なCPU/GPU転送では、GPUの並列性よりも転送や起動のオーバーヘッドが目立つことがある。逆に、大きな行列積、畳み込み、大きなbatchの推論ではGPUが効きやすい。速さを見るときは、CPU実行時間、GPU使用率、GPUメモリ、データ読み込み時間を分けて測る。

### 3. OOMはbatch sizeだけの問題ではない

OOMが出たとき、batch sizeを下げるのは第一手だが、原因はそれだけではない。validationで `torch.no_grad()` を忘れている、lossをリストにテンソルのまま溜めている、巨大な中間出力を保存している、DataLoaderや前処理が余計なコピーを作っている、といった問題もある。GPUメモリの確認APIと最小再現コードで切り分ける。

### 4. mixed precisionは有効だが、数値安定性を見る

AMPはメモリ使用量や計算時間の改善に役立つことが多いが、全ての演算を単純にfloat16へ落とせばよいわけではない。PyTorchのAMPは演算ごとに精度を選ぶ仕組みであり、学習ではGradScalerと組み合わせるのが標準的である[9]。損失がNaNになる、精度が落ちる、特定演算が不安定になる場合は、AMPを切って比較する。

### 5. Colabで動くこととローカルで動くことは別問題である

Colabは学習や検証の入口として便利だが、ランタイム、GPU種類、ファイル配置、Pythonパッケージがローカルと異なる。教材やノートブックを再利用するときは、バージョン表示、`nvidia-smi`、`torch.cuda.is_available()`、乱数seed、データパスを最初に記録する。

## 信頼できるソースの読み方

このテーマでは、一次情報はフレームワークとGPUベンダーの公式ドキュメントである。CUDAのhost/device、device memory、pinned memory、非同期実行はNVIDIA公式ガイドを優先する[1]。PyTorchのdevice、CUDA tensor、memory allocator、AMPはPyTorch公式を優先する[2][8][9]。TensorFlowのGPU配置やmemory growthはTensorFlow公式を優先する[3][4]。Colabの利用条件や制限はGoogleのColab公式FAQを見る[6]。

ブログ記事やQ&Aは、エラーの具体例を探すには役立つが、CUDAやPyTorchのバージョン差で古くなりやすい。インストールコマンド、対応CUDA、API名、推奨設定は、記事の日付ではなく公式ページの現在の記述に戻って確認する。

## 日本語ソースで確認した点

日本語では、TensorFlow公式日本語ページでGPU device名、GPU優先配置、`tf.config.list_physical_devices('GPU')` による確認、GPUメモリ増加制御の説明を確認した[3]。また、Google Colab公式日本語FAQで、Colabがホスト型Jupyter Notebookサービスであり、GPU/TPUなどのコンピューティングリソースにアクセスできること、無料利用と制限の考え方を確認した[6]。

PyTorchとCUDAについては、日本語の信頼できる解説も多数あるが、バージョン依存の記述が混ざりやすいため、本ノートでは英語の公式ドキュメントを主根拠にした。日本語で読む場合も、最終的な確認はPyTorch公式のインストールページとCUDA/PyTorch APIリファレンスへ戻すのが安全である。

## 限界と未解決問題

- 本ノートはPyTorchを中心に例示している。TensorFlow、JAX、CuPy、RAPIDSではAPIやメモリ管理の作法が異なる。
- CUDAはNVIDIA GPUの話であり、Apple SiliconのMPS、AMD ROCm、Intel GPUではdevice名や対応演算が変わる。
- GPU性能はハードウェア、driver、CUDA runtime、ライブラリバージョン、モデル構造、データパイプラインに依存する。一般論だけで最適batch sizeは決められない。
- ColabのGPU割り当てや制限は時期や利用状況で変わる。実行時に `nvidia-smi` と公式FAQを確認する必要がある。
- mixed precision、gradient checkpointing、multi-GPU、distributed trainingは重要だが、このノートでは入口だけに留めた。

## 次に学ぶべき概念

- テンソルとshape
- 行列積とbroadcasting
- CUDA kernel
- GPU memory allocator
- DataLoaderとデータパイプライン
- pinned memory
- mixed precision / AMP
- 勾配累積
- profiling
- distributed training

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]
- [[Python分析ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- GPUの使い方の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/GPUの使い方.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] NVIDIA. "CUDA Programming Guide." NVIDIA Documentation. https://docs.nvidia.com/cuda/cuda-programming-guide/index.html

[2] PyTorch Contributors. "CUDA semantics." PyTorch Documentation. https://docs.pytorch.org/docs/stable/notes/cuda.html

[3] TensorFlow. "GPU を使用する." TensorFlow Core. https://www.tensorflow.org/guide/gpu?hl=ja

[4] TensorFlow. "Optimize TensorFlow performance using the Profiler." TensorFlow Core. https://www.tensorflow.org/guide/profiler

[5] PyTorch Contributors. "torch.utils.data.DataLoader." PyTorch Documentation. https://docs.pytorch.org/docs/stable/data.html

[6] Google. "Google Colab よくある質問." Google Colaboratory. https://research.google.com/colaboratory/intl/ja/faq.html

[7] PyTorch Contributors. "Start Locally." PyTorch. https://pytorch.org/get-started/locally/

[8] PyTorch Contributors. "torch.cuda." PyTorch Documentation. https://docs.pytorch.org/docs/stable/cuda.html

[9] PyTorch Contributors. "Automatic Mixed Precision examples." PyTorch Documentation. https://docs.pytorch.org/docs/stable/notes/amp_examples.html

## 更新ログ

- 2026-04-30: 初版作成。CUDA、device、GPUメモリ、batch size、CPU/GPU転送、Colab、ローカルGPUの基本を公式資料ベースで整理した。
