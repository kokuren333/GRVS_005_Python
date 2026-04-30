---
title: "inferenceの基礎"
description: "学習済みモデルで予測するときのeval、no_grad/inference_mode、前処理、後処理、保存読み込みをPyTorch中心に整理する。"
aliases:
  - "推論の基礎"
  - "PyTorch inferenceの基礎"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - Python
  - PyTorch
  - machine-learning
research_question: "学習済みモデルで予測するときのeval、no_grad、前処理、後処理、保存読み込みをどう整理すればよいか。"
source_policy: "PyTorch公式ドキュメントとチュートリアルを一次資料として優先し、保存形式とpickleの安全性はscikit-learn公式・Python公式で補強する。日本語ソースは公式日本語ドキュメントと大学公開教材を補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# inferenceの基礎

## このノートの問い

学習済みモデルを使って新しいデータを予測するとき、`model.eval()`、`torch.no_grad()`、前処理、後処理、モデルの保存・読み込みをどの順番で考えればよいかを整理する。ここではPyTorchを中心に扱い、scikit-learn系の保存形式やPythonの`pickle`に関する注意も補足する。

## 先に要点

- 推論は「入力を学習時と同じ形式に整える → モデルを評価モードにする → 勾配を記録せずにforwardする → 出力をタスクに合う形へ戻す → 結果と環境を記録する」という流れで考える。
- `model.eval()`は、DropoutやBatchNormなど、学習時と評価時で挙動が変わる層を評価モードにする操作であり、勾配計算の無効化とは別物である[1]。
- `torch.no_grad()`は勾配計算を無効にし、推論時のメモリ使用量を減らすために使う。より制約が強くて高速化余地がある場面では`torch.inference_mode()`も候補になる[2][3]。
- 前処理は「学習時の前処理を再現する」ことが最重要である。画像ならリサイズ、クロップ、テンソル化、値域変換、平均・標準偏差による正規化などが、学習済み重みごとに指定される場合がある[5][6]。
- 分類モデルの出力は多くの場合logitsであり、ラベル決定には`argmax`、確率らしい値が必要なら`softmax`を使う。ただしsoftmax値は常に校正済み確率とは限らない[7]。
- PyTorchでは推論用保存として`state_dict`を保存し、同じモデル定義を作ってから`load_state_dict()`で読み込む方法が推奨される。読み込み後は`model.eval()`を呼ぶ[4]。
- `torch.save`やscikit-learnの`pickle`/`joblib`系保存は、内部的にpickleのリスクを持つ。信頼できないモデルファイルを読み込まないことが基本である[4][8][9]。

## 背景

機械学習では、学習済みモデルを作る工程と、そのモデルを使って予測する工程を分けて考える。学習では損失を計算し、勾配を求め、重みを更新する。一方、推論では通常、重みを更新せず、同じ入力に対して安定した出力を得ることが目的になる。

そのため、推論コードでは学習コードから次の要素を切り離して確認する必要がある。

1. モデルの構造と重みが正しく復元されているか。
2. 入力データが学習時と同じスケール、形、型、チャンネル順、欠損処理になっているか。
3. DropoutやBatchNormが評価時の挙動になっているか。
4. 勾配計算を不要にして、余計なメモリ消費を避けているか。
5. 出力テンソルを、人間や後続システムが使えるラベル、スコア、座標、文字列などに戻しているか。

## 基本概念

### eval

`model.eval()`は、`nn.Module`を評価モードに切り替えるメソッドである。PyTorch公式は、`eval()`の効果は一部のモジュールに限られ、たとえば`Dropout`や`BatchNorm`のように学習・評価モードで挙動が変わる層に影響すると説明している[1]。

重要なのは、`eval()`は勾配計算を止めないという点である。したがって、推論時の定番形は次のように、`eval()`と`no_grad()`または`inference_mode()`を組み合わせる。

```python
model.eval()

with torch.no_grad():
    output = model(x)
```

### no_grad

`torch.no_grad()`は、勾配計算を無効にするコンテキストマネージャーである。PyTorch公式は、推論のように`Tensor.backward()`を呼ばないことが確実な場面で有用で、通常なら`requires_grad=True`になる計算のメモリ消費を減らせると説明している[2]。

ただし、`no_grad()`はモデルの学習・評価モードを切り替えない。つまり、`with torch.no_grad():`だけではDropoutやBatchNormは評価モードにならない。

### inference_mode

`torch.inference_mode()`は`no_grad()`に似た推論向けの仕組みで、autogradと相互作用しないことが確実な処理で使う。PyTorch公式は、`no_grad`より追加のオーバーヘッドを減らせる一方、作成されたテンソルの扱いに制約があるため、迷う場合は`no_grad()`を使えると説明している[3]。

実務上は次の判断でよい。

- 学習コードと混在する、途中で勾配計算に戻す可能性がある: `torch.no_grad()`
- 完全に推論専用で、ベンチマークして問題がない: `torch.inference_mode()`

### 前処理

前処理は、モデルが学習時に見た入力分布へ新しいデータを近づける工程である。画像分類なら、リサイズ、中央クロップ、値域を`[0, 1]`へ変換、平均・標準偏差による正規化などが典型である。TorchVisionのResNet-50重みでは、重みごとに推論用transformが用意され、リサイズ、クロップ、値域変換、ImageNet平均・標準偏差による正規化が説明されている[6]。

自作モデルでは、前処理もモデルの一部に近い「契約」として保存するのが安全である。たとえば、数値特徴量なら標準化の平均・標準偏差、カテゴリ変数の語彙、欠損値処理、列順、入力shapeを保存する。

### 後処理

後処理は、モデル出力を使える形に戻す工程である。分類では、モデルが返すlogitsに対して`argmax`で最も大きいクラスを選ぶことが多い。スコアを`[0, 1]`にそろえ、合計が1になる値として見たいときは`softmax`を使う。PyTorch公式はsoftmaxを、指定次元に沿って値を`[0, 1]`へ再スケールし、合計が1になる関数として定義している[7]。

ただし、softmax出力をそのまま「現実の確率」と読めるとは限らない。しきい値判断、確率校正、クラス不均衡、未知データへの外挿は別に検討する。

### 保存と読み込み

PyTorch公式チュートリアルは、推論用には学習済みパラメータだけを`state_dict`として保存する方法を推奨している。読み込み時はモデルクラスのインスタンスを作り、`torch.load(..., weights_only=True)`で読み込んだ辞書を`load_state_dict()`に渡し、最後に`model.eval()`を呼ぶ[4]。

```python
# save
torch.save(model.state_dict(), "model_weights.pth")

# load
model = MyModel()
state = torch.load("model_weights.pth", map_location="cpu", weights_only=True)
model.load_state_dict(state)
model.eval()
```

モデル全体を`torch.save(model, path)`で保存する方法もあるが、pickleによりクラス定義の場所やディレクトリ構造に依存しやすい。PyTorch公式も、柔軟性の観点では`state_dict`保存を推奨している[4]。

## 主要論点

### 1. `eval()`と`no_grad()`は役割が違う

初心者が混同しやすいが、`eval()`はモジュールの挙動を評価用に変える操作であり、`no_grad()`はautogradの記録を止める操作である。推論では通常、両方を使う[1][2]。

```python
def predict(model, x, device):
    model.to(device)
    model.eval()
    x = x.to(device)

    with torch.no_grad():
        logits = model(x)

    return logits
```

この形にすると、モデルと入力のdeviceをそろえ、評価モードにし、勾配を記録せずforwardする、という最低限の手順が明示される。

### 2. 前処理は「学習時と同じ」が最優先

画像なら`RGB`か`BGR`か、`HWC`か`CHW`か、`uint8`か`float32`か、値域が`0-255`か`0-1`かで出力が大きく変わる。テーブルデータなら列順、欠損処理、カテゴリエンコーディング、標準化の統計量がずれると、モデルは学習時と違う意味の入力を受け取る。

前処理はコードだけでなく、メタデータとして保存する。

```text
model_weights.pth
preprocess.json
labels.json
requirements.txt or pyproject.toml
```

このvault内では、配列の形や型は[[NumPyの基礎]]、依存関係の固定は[[pipと依存関係管理]]と合わせて読むと理解しやすい。

### 3. 後処理はタスクごとに違う

分類では`argmax`や`softmax`、二値分類では`sigmoid`としきい値、物体検出では座標変換とNMS、系列モデルではトークン列のデコード、回帰では標準化を戻す処理が必要になる。したがって「modelの出力がそのまま答え」と考えず、出力テンソルの意味を確認する。

分類の基本形は次のようになる。

```python
import torch
import torch.nn.functional as F

with torch.no_grad():
    logits = model(x)
    probabilities = F.softmax(logits, dim=1)
    predicted_index = probabilities.argmax(dim=1)
```

`softmax(dim=1)`の`dim`は、バッチ次元ではなくクラス次元に合わせる。テンソルのshape確認は推論バグを減らす基本である。

### 4. 保存ファイルは「重み」だけでなく「再現条件」も必要

推論を再現するには、モデル重みだけでは足りない。少なくとも次を残す。

- モデル定義のソースコードまたはコミットID
- 重みファイル
- 前処理設定
- ラベル対応表
- ライブラリとPythonのバージョン
- 学習時の評価指標と検証データの説明

scikit-learn公式も、pickle/joblib/cloudpickle/skops/ONNXなどの保存方法を比較し、pickle系は信頼できるファイルに限ること、学習時と同じ依存関係・バージョンが必要になることを明記している[8]。

### 5. 信頼できないモデルファイルを読み込まない

Python公式ドキュメントは、`pickle`は安全ではなく、信頼できるデータだけをunpickleするよう警告している[9]。PyTorchの`torch.save`/`torch.load`やscikit-learnの`joblib`運用でも、pickle由来のリスクは実務上の注意点になる[4][8][9]。

外部から受け取ったモデルを動かす場合は、少なくとも次を確認する。

- 入手元が信頼できるか。
- ハッシュや署名で改ざん確認できるか。
- サンドボックスやコンテナ内で読み込めるか。
- 可能ならONNXや安全性を考慮した形式に変換できるか。

## 信頼できるソースの読み方

この分野では、APIの正確な挙動はPyTorch公式ドキュメントを最優先する。`eval()`、`no_grad()`、`inference_mode()`、`state_dict`保存、TorchVisionの重み別transformは、バージョン差があり得るため、ブログより公式ドキュメントで確認するのが安全である[1][2][3][4][6]。

保存形式やシリアライズの安全性は、フレームワーク別の公式資料とPython標準ライブラリ資料を合わせて読む。scikit-learn公式はモデル永続化の選択肢とリスクを整理しており、Python公式はpickleそのものの安全性警告を出している[8][9]。

個人ブログや日本語解説は、用語の理解やコード例の補助には有用だが、最新APIやセキュリティ上の推奨を決める一次資料にはしない。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語版で`pickle`が安全ではなく、信頼できるデータのみを非pickle化すべきという警告を確認した[10]。この点は英語版Python公式およびscikit-learn公式の注意と一致する[8][9]。

また、和歌山大学の公開PyTorchクイックスタート教材では、`state_dict`を保存し、モデル構造を再作成して読み込み、`model.eval()`と`torch.no_grad()`で予測する流れが紹介されている[11]。これはPyTorch公式チュートリアルの基本手順と整合する[4]。

日本語の個人ブログにもPyTorch保存・読み込みの解説は多いが、今回は仕様確認の根拠としては公式資料と大学公開教材を優先した。

## 限界と未解決問題

- このノートはPyTorch中心であり、TensorFlow/Keras、JAX、ONNX Runtime、Hugging Face Transformersの推論最適化までは詳しく扱っていない。
- 確率校正、モデル監視、ドリフト検知、A/Bテスト、バッチ推論、ストリーミング推論、GPU最適化、量子化、TorchScript/torch.export/ONNXへの変換は別ノートで扱うべき範囲である。
- `torch.inference_mode()`は便利だが、テンソルを後でautograd付き計算に混ぜるようなコードでは制約が問題になることがある。性能差は実際のモデル・入力サイズ・デバイスで測る必要がある[3]。
- softmax値を意思決定に使う場合、校正済み確率かどうか、しきい値をどう決めるか、誤分類コストが非対称かを別途検討する必要がある。

## 次に学ぶべき概念

- logits
- softmaxとsigmoid
- calibration
- BatchNorm
- Dropout
- `state_dict`
- `map_location`
- ONNX
- TorchScript / `torch.export`
- 前処理パイプライン
- ラベルエンコーディング
- モデルカード
- データドリフト
- バッチ推論
- 推論API

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[PipelineとColumnTransformer]]
- [[PyTorchの全体像]]
- [[model trainingの基礎]]
- [[scikit-learnで分類する]]
- [[scikit-learnで回帰する]]

今後の作成候補:

- 機械学習・AIサブMOC
- inferenceの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「機械学習・AI」にこのノートを配置済み。
- 保存先: `50_機械学習・AI/inferenceの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 機械学習・AIサブMOC を作る。

## 参考文献

[1] PyTorch Contributors. "Module." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html

[2] PyTorch Contributors. "torch.no_grad." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.no_grad

[3] PyTorch Contributors. "inference_mode." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.autograd.grad_mode.inference_mode.html

[4] Matthew Inkawhich / PyTorch Contributors. "Saving and Loading Models." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html

[5] TorchVision Contributors. "Normalize." TorchVision documentation. https://docs.pytorch.org/vision/2.0/generated/torchvision.transforms.Normalize.html

[6] TorchVision Contributors. "resnet50." TorchVision documentation. https://docs.pytorch.org/vision/0.13/models/generated/torchvision.models.resnet50.html

[7] PyTorch Contributors. "torch.nn.functional.softmax." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.nn.functional.softmax.html

[8] scikit-learn Developers. "Model persistence." scikit-learn documentation. https://scikit-learn.org/stable/model_persistence.html

[9] Python Software Foundation. "pickle - Python object serialization." Python documentation. https://docs.python.org/3/library/pickle.html

[10] Python Software Foundation. "pickle --- Python オブジェクトの直列化." Python 公式日本語ドキュメント. https://docs.python.org/ja/dev/library/pickle.html

[11] 和歌山大学 システム工学部 VRL. "0_8_quickstart_tutorial_jp." PyTorch tutorial Japanese material. https://vrl.sys.wakayama-u.ac.jp/class/pytorch_tutorial/0_8_quickstart_tutorial_jp.html

## 更新ログ

- 2026-04-30: 初稿作成。PyTorch公式、TorchVision公式、scikit-learn公式、Python公式、日本語版Python公式ドキュメント、和歌山大学公開教材を確認し、推論時の`eval()`、`no_grad()`、前処理、後処理、保存読み込みを整理した。
