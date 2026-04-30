---
title: "小さなAIツールを作る"
description: "scikit-learnやPyTorchの推論処理をCLIやFastAPIに組み込み、手元や小規模サービスで実用できる形にする流れを整理する。"
aliases:
  - "AI推論ツールを作る"
  - "小さな推論API"
tags:
  - vault/pythonの基礎から応用まで
  - 種別/リサーチノート
  - 分野/Python
  - 分野/機械学習
  - 分野/API
research_question: "scikit-learnやPyTorchの推論をCLIやFastAPIに組み込み、実用できる形にするには、どの順番で設計・保存・入力検証・提供・運用確認をすればよいか。"
source_policy: "機械学習モデルの保存と推論実行はscikit-learn、PyTorch、skopsの公式ドキュメントを優先し、CLIはPython argparseとTyper公式、API化はFastAPI、Pydantic、Uvicorn公式を優先する。日本語確認はFastAPI公式日本語ページとPython公式日本語ページを補助資料として使う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 小さなAIツールを作る

## このノートの問い

scikit-learnやPyTorchで作った推論処理を、研究用ノートブックの中だけで終わらせず、CLIやFastAPIから呼べる小さな実用ツールにするには何を決めればよいか。ここでは大規模なMLOps基盤ではなく、手元のバッチ処理、社内向け小規模API、プロトタイプの推論サービスを想定し、モデル保存、前処理、入力検証、推論関数、CLI、HTTP API、最低限の運用確認までを一つの流れとして整理する。

## 先に要点

- 小さなAIツールは、まず「モデルを直接呼ぶコード」ではなく、`predict(input) -> output` のような薄い推論関数を中心に置くと、CLIとFastAPIの両方から再利用しやすい。
- scikit-learnでは前処理とモデルを `Pipeline` としてまとめ、保存時はONNX、skops、joblib/pickleの違いを理解して選ぶ。pickle系は信頼できないファイルを読み込むと任意コード実行につながり得るため、配布元と実行環境を管理する必要がある[1]。
- PyTorchでは推論用に `state_dict` を保存し、読み込み後に `model.eval()` を呼ぶのが基本である。推論時は勾配計算を止めるために `torch.inference_mode()` を使うと、推論専用の実行として扱いやすい[2][3]。
- CLI化では、標準ライブラリだけなら `argparse`、型ヒントから短く作りたいならTyperが使いやすい。いずれも「引数を読む層」と「推論する層」を分ける[4][5]。
- FastAPI化では、Pydanticモデルで入力と出力の形を宣言し、エンドポイント内では推論関数を呼ぶだけにする。FastAPIはリクエストボディをPydanticモデルとして受け取り、型変換、検証、OpenAPI生成を行う[6][7]。
- 実用化で一番壊れやすいのはモデル本体よりも、前処理の不一致、依存バージョンの不一致、入力スキーマの曖昧さ、例外時の返し方、ログ不足である。
- 最初の完成形は「学習スクリプト」「保存済みモデル」「推論モジュール」「CLI」「FastAPI」「テスト用サンプル入力」を分けた小さな構成でよい。

## 背景

機械学習の学習コードは、ノートブックや単発スクリプトでは動いても、そのままでは他人や別プロセスから使いにくい。実用ツールにするには、学習済みモデルを読み込み、入力を検証し、前処理を再現し、推論結果を安定した形式で返す入口が必要になる。

入口には大きく二つある。ひとつは `python predict.py input.csv --model model.joblib` のようなCLIで、バッチ処理、ローカル検証、cron、シェルスクリプトとの連携に向く。もうひとつは `POST /predict` のようなHTTP APIで、別アプリ、Web UI、他言語クライアントから呼びやすい。どちらも中核は同じで、「入力を受け取る」「モデルに渡せる形へ変換する」「推論する」「結果を返す」という流れである。

## 基本概念

### 推論関数

推論関数は、CLIやAPIの都合から独立した中核処理である。たとえば次のように、辞書やPydanticモデルから受け取った値を内部表現に変換し、モデルを呼び、返却用の辞書を返す。

```python
def predict_one(features: dict[str, float]) -> dict[str, float | str]:
    x = [[features["age"], features["income"]]]
    label = model.predict(x)[0]
    score = model.predict_proba(x).max()
    return {"label": str(label), "score": float(score)}
```

ここに `argparse` や `FastAPI` のオブジェクトを混ぜない。入口を分けるほど、テスト、CLI、APIで同じ推論を使い回せる。

### モデル保存

scikit-learnでは、推論だけを別環境で行いたいならONNX、Pythonオブジェクトとして復元したいがpickle系より安全寄りにしたいならskops、信頼済み環境で手軽に扱うならjoblib/pickleという選択になる[1][8]。ただし、joblib、pickle、cloudpickleはpickleプロトコル系であり、信頼できないファイルを読み込む用途には向かない[1]。

PyTorchでは、推論用途ならモデル全体をpickle的に保存するより、モデルクラス定義と `state_dict` を分けて保存・読み込みする方法が推奨されている[2]。読み込み後は `model.eval()` を呼び、dropoutやbatch normalizationを評価モードにする必要がある[2]。

### 前処理の固定

AIツールの推論結果は、モデルだけでは決まらない。欠損値補完、標準化、カテゴリ変数処理、トークナイズ、画像リサイズなど、学習時と同じ前処理が必要である。scikit-learnなら `Pipeline` や `ColumnTransformer` に前処理を含めて保存すると、推論時のズレを減らせる[1]。PyTorchなら、前処理関数やtransformの設定値をコードと設定ファイルで明示しておく。

### 入力スキーマ

実用ツールでは、モデルに渡す前に入力の形を決める。CLIならCSV列名、JSONファイル形式、必須オプションを決める。FastAPIならPydanticモデルでリクエストボディを宣言する。Pydanticは型ヒント付きフィールドを持つ `BaseModel` によって、入力データを指定した型・制約に合う形へ検証する[7]。

## 主要論点

### 1. 最小構成は「学習」と「推論」を分ける

小さく始める場合でも、学習コードと推論コードは分ける。学習スクリプトはモデルを作って保存する責務、推論モジュールは保存済みモデルを読み込んで予測する責務、CLI/APIは入力と出力の責務を持つ。

```text
project/
  train.py
  app/
    model.py        # load_model(), predict_one()
    cli.py          # argparse or Typer
    api.py          # FastAPI
  models/
    model.skops
  examples/
    sample.json
```

この分け方にしておくと、`app/model.py` のテストだけで推論ロジックを確認できる。CLIやAPIの変更がモデル推論に影響しにくい。

### 2. scikit-learnはPipelineごと保存する

表形式データでよくある失敗は、学習時には標準化やカテゴリ変数処理をしたのに、推論時にモデルだけを保存して前処理を忘れることだ。scikit-learnでは前処理とモデルを `Pipeline` に入れ、同じオブジェクトで `fit` と `predict` を行う設計が取りやすい。

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
import skops.io as sio

pipe = Pipeline([
    ("scale", StandardScaler()),
    ("clf", LogisticRegression(max_iter=1000)),
])
pipe.fit(X_train, y_train)
sio.dump(pipe, "models/model.skops")
```

保存形式は用途で選ぶ。自分の閉じた環境で高速に読みたいだけならjoblibも現実的だが、外部から受け取ったモデルを読み込む設計にはしない。scikit-learn公式は、pickle系の読み込みが任意コード実行につながり得ること、また学習時と同じ依存バージョンの環境が必要であることを明記している[1]。

### 3. PyTorchはモデル定義、重み、推論モードを分けて考える

PyTorchでは、モデルクラスの定義と重みファイルを分ける。推論時は同じモデル構造を作り、`state_dict` を読み込み、評価モードに切り替える[2]。

```python
import torch

model = MyModel()
state = torch.load("models/model.pth", weights_only=True, map_location="cpu")
model.load_state_dict(state)
model.eval()

@torch.inference_mode()
def predict_tensor(x: torch.Tensor) -> torch.Tensor:
    return model(x)
```

`model.eval()` は推論結果の一貫性に関わる。`torch.inference_mode()` は勾配計算や関連する追跡を無効化する推論向けの仕組みで、学習ではなく推論であることをコード上で明確にできる[2][3]。

### 4. CLIはバッチ処理と検証の入口にする

最初に作る入口としてはCLIが扱いやすい。標準ライブラリの `argparse` は、位置引数、オプション、フラグ、ヘルプ、引数エラーをまとめて扱える[4]。Typerは型ヒントからCLIを作る設計で、少ない記述量でヘルプや型変換を得やすい[5]。

```python
import argparse
import json
from app.model import load_model, predict_one

def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("input_json")
    parser.add_argument("--model", default="models/model.skops")
    args = parser.parse_args()

    model = load_model(args.model)
    with open(args.input_json, encoding="utf-8") as f:
        payload = json.load(f)

    result = predict_one(model, payload)
    print(json.dumps(result, ensure_ascii=False))
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

CLIでは、標準出力に機械可読なJSONを返し、エラーやログは標準エラーへ出す設計にすると、他のコマンドと組み合わせやすい。詳しい入口設計は [[CLIツールを作る]] と合わせて読む。

### 5. FastAPIは入力検証と公開インターフェースを担当する

HTTP APIにする場合、FastAPIのエンドポイントではモデルを直接組み立てず、起動時または依存関係として読み込んだ推論関数を呼ぶ。リクエストボディはPydanticモデルとして宣言する。FastAPIは、Pydanticモデルで宣言されたリクエストボディを読み、型変換、検証、エラー応答、OpenAPIスキーマ生成を行う[6]。

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field
from app.model import load_model, predict_one

app = FastAPI()
model = load_model("models/model.skops")

class PredictIn(BaseModel):
    age: float = Field(ge=0)
    income: float = Field(ge=0)

class PredictOut(BaseModel):
    label: str
    score: float = Field(ge=0, le=1)

@app.post("/predict", response_model=PredictOut)
def predict(payload: PredictIn) -> PredictOut:
    result = predict_one(model, payload.model_dump())
    return PredictOut(**result)
```

この形では、モデル推論の中核は `predict_one` に閉じ、FastAPIは「外部から安全に受け取る形」と「外部へ返す形」を担当する。FastAPIの基礎は [[FastAPIの基礎]]、JSONやAPI利用側は [[JSONの扱い]]、[[APIを使う]]、[[requestsの基礎]] とつなげて読むとよい。

### 6. 起動方法とワーカー数はモデルの性質で決める

ローカル開発では `uvicorn app.api:app --reload` のように自動リロード付きでよい。本番寄りに動かす場合は、UvicornやFastAPIのデプロイ資料が説明するように、複数ワーカー、プロセスマネージャ、リバースプロキシなどを検討する[9][10]。ただしAI推論では、ワーカーを増やすほどモデルもプロセスごとに読み込まれ、メモリ使用量が増えることがある。

小さなCPU推論なら複数ワーカーでよい場合もある。大きなPyTorchモデルやGPU推論では、単純にワーカーを増やすとGPUメモリ、キュー制御、同時実行数が問題になりやすい。最初は単一プロセスでレイテンシ、メモリ、同時リクエスト時の挙動を測る。

### 7. 最低限のテストはサンプル入力で固定する

実用化の最小テストは、精度評価だけでは足りない。次の観点を固定サンプルで確認する。

- モデルファイルを読み込める。
- サンプル入力JSONまたはCSVから推論できる。
- CLIの終了コードが成功時 `0`、失敗時は非ゼロになる。
- FastAPIの `/predict` が正常入力で期待するJSONを返す。
- 不正入力で検証エラーになる。
- 依存バージョンを変えた環境で不用意にモデルを読まない。

pytestで `predict_one` を直接テストし、必要に応じてFastAPIのテストクライアントでAPIの入出力を確認する。テストの入口は [[pytestの基礎]] と合わせるとよい。

## 信頼できるソースの読み方

このテーマでは、最新の実装方法とセキュリティ上の注意がライブラリのバージョンに依存するため、公式ドキュメントを最優先にする。scikit-learnのモデル永続化ページは、ONNX、skops、pickle、joblib、cloudpickleの利点とリスクを比較しており、保存形式の判断に直接使える[1]。skops公式は、pickleを避ける意図と対応範囲を説明しており、scikit-learnモデルをより安全寄りに扱いたいときの補助資料になる[8]。

PyTorchでは、保存・読み込みチュートリアルと `torch.inference_mode` のAPI説明を読む。特に `state_dict`、`model.eval()`、`weights_only=True`、推論モードは、推論コードの土台になる[2][3]。

CLIについてはPython公式の `argparse` が一次資料である。Typerを使う場合はTyper公式を読む。FastAPIについては、リクエストボディ、Pydantic連携、レスポンスモデル、デプロイ関連ページを確認する。PydanticはFastAPIの説明だけでなく、Pydantic自身のモデル検証ドキュメントも参照すると、入力検証の責務が明確になる[6][7]。

ブログ記事やサンプルリポジトリは実装例として役立つが、モデル読み込みの安全性、依存バージョン、推論モード、ワーカー運用の根拠としては公式資料を優先する。

## 日本語ソースで確認した点

日本語では、FastAPI公式サイトの日本語ページで、リクエストボディをPydanticモデルで宣言し、FastAPIがJSON読み取り、型変換、検証、OpenAPIスキーマ生成を行うという流れを確認できる[6]。ただし翻訳ページは原文との差分や翻訳遅れがあり得るため、仕様判断は英語版の同ページと照合するのがよい。

Python公式ドキュメントの日本語版では、`argparse` がユーザーフレンドリーなCLI作成、ヘルプ生成、不正引数時のエラー処理を担う標準ライブラリであることを確認できる[4]。CLIの基本語彙を日本語で確認する補助資料として有用である。

scikit-learnやPyTorchの日本語情報は、解説記事や翻訳が多い一方で、保存形式やセキュリティ注意はバージョン差が重要である。そのため本ノートでは、日本語資料を用語確認と学習補助に留め、根拠は公式英語ドキュメントへ寄せた。

## 限界と未解決問題

このノートは「小さなAIツール」を対象にしており、継続学習、モデルレジストリ、A/Bテスト、カナリアリリース、特徴量ストア、監視基盤、データドリフト検知、GPUキュー制御、認証認可、多テナント運用までは扱っていない。

また、モデルの精度や公平性は、CLI化やAPI化だけでは保証されない。推論ツールにする前に、学習データ、評価指標、テストデータ、想定外入力、使ってはいけない場面を別途確認する必要がある。特に外部からモデルファイルや入力ファイルを受け取る設計では、pickle系の読み込み、巨大入力、リクエスト過多、秘密情報のログ出力に注意する。

## 次に学ぶべき概念

- `Pipeline` と `ColumnTransformer`
- scikit-learnのモデル永続化
- ONNXとONNX Runtime
- skops
- PyTorchの `state_dict`
- `model.eval()` と `torch.inference_mode()`
- Pydanticの `BaseModel` と `Field`
- FastAPIの `response_model`
- UvicornとASGI
- CLIの終了コードと標準入出力
- モデル入力スキーマ
- 推論APIのテスト
- 依存関係固定とコンテナ化
- ログ、メトリクス、エラーハンドリング

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[APIを使う]]
- [[BeautifulSoupの基礎]]
- [[CLIツールを作る]]
- [[FastAPIの基礎]]
- [[SeleniumとPlaywright]]

今後の作成候補:

- Web・API・アプリ開発サブMOC
- 小さなAIツールを作るの実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「Web・API・アプリ開発」にこのノートを配置済み。
- 保存先: `40_Web・API・アプリ開発/小さなAIツールを作る.md`
- 将来、同カテゴリのノートが増えた場合は Web・API・アプリ開発サブMOC を作る。

## 参考文献

[1] scikit-learn developers. "10. Model persistence." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/model_persistence.html

[2] PyTorch. "Saving and Loading Models." PyTorch Tutorials. https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html

[3] PyTorch. "`torch.inference_mode`." PyTorch documentation. https://docs.pytorch.org/docs/stable/generated/torch.inference_mode.html

[4] Python Software Foundation. "`argparse` -- Parser for command-line options, arguments and subcommands." Python documentation / 日本語版. https://docs.python.org/3/library/argparse.html / https://docs.python.org/ja/3/library/argparse.html

[5] Sebastián Ramírez and Typer contributors. "Typer." Typer documentation. https://typer.tiangolo.com/

[6] FastAPI. "Request Body / リクエストボディ." Official documentation. https://fastapi.tiangolo.com/tutorial/body/ / https://fastapi.tiangolo.com/ja/tutorial/body/

[7] Pydantic. "Models." Pydantic documentation. https://docs.pydantic.dev/latest/concepts/models/

[8] skops developers. "Secure persistence with skops." skops documentation. https://skops.readthedocs.io/en/v0.13.0/persistence.html

[9] Uvicorn. "Deployment." Uvicorn documentation. https://www.uvicorn.org/deployment/

[10] FastAPI. "Server Workers - Uvicorn with Workers." Official documentation. https://fastapi.tiangolo.com/deployment/server-workers/

## 更新ログ

- 2026-04-30: 初稿作成。scikit-learn/PyTorchのモデル保存と推論、CLI化、FastAPI化、入力検証、起動・テスト方針、既存ノートリンク、MOC更新候補を整理した。
