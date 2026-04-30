---
title: "Dockerの基礎"
description: "Pythonアプリをコンテナ化する理由、Dockerfile、image、container、環境再現性の関係を整理する。"
aliases:
  - "Docker入門"
  - "Pythonアプリのコンテナ化"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - Docker
  - コンテナ
research_question: "Pythonアプリをなぜコンテナ化するのか、Dockerfile、image、container、環境再現性をどう理解すればよいか。"
source_policy: "Docker公式ドキュメント、Docker Hub公式イメージ、OCI仕様、PyPA公式仕様を一次資料として優先し、日本語ではDockerドキュメント日本語化プロジェクトを補助的に確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Dockerの基礎

## このノートの問い

Pythonアプリを手元では動かせるのに、別のPC、CI、本番サーバーでは動かないことがある。原因は、Python本体のバージョン、OSパッケージ、環境変数、ライブラリ、起動コマンド、作業ディレクトリなどが少しずつ違うためである。このノートでは、Dockerを使うと何が固定され、何が固定されないのかを、Dockerfile、image、container、環境再現性の関係から整理する。

## 先に要点

- Dockerの基本単位は、設計図としての `Dockerfile`、実行可能なパッケージとしての image、imageから起動した実行中または停止中の container である。Docker公式ドキュメントは、imageをcontainer作成用の読み取り専用テンプレート、containerをimageの実行可能インスタンスとして説明している[1]。
- Pythonアプリをコンテナ化する主な理由は、Pythonランタイム、アプリコード、依存ライブラリ、OS側の依存物、起動コマンドをimageにまとめ、開発環境、CI、本番環境の差を小さくするためである[2][3]。
- containerは仮想マシンそのものではなく、必要なファイルを持つ隔離されたプロセスとして動く。複数のcontainerはホストのカーネルを共有するため、アプリごとに完全なOSを持つVMより軽量に扱いやすい[4]。
- Dockerfileは「アプリを動かすための手順書」であり、`FROM`、`WORKDIR`、`COPY`、`RUN`、`ENV`、`EXPOSE`、`CMD` などの命令でimageを構築する[5]。
- imageはレイヤーの積み重ねで構成される。Dockerfileの各命令がレイヤーやメタデータに反映され、変更されたレイヤーだけを再利用・再構築できるため、build cacheが効く[1][5]。
- 環境再現性を高めるには、Dockerfileだけでなく、依存パッケージのバージョン固定、base imageのタグやdigestの扱い、`.dockerignore`、ビルド手順、環境変数、外部サービスの設定も管理する必要がある[6][7]。
- Dockerは「完全な再現性」を自動で保証する道具ではない。`python:3` や `latest` のような可変タグ、未固定の `pip install`、外部APIやDBの状態、CPUアーキテクチャ差は、再現性を崩す要因になる[6][7]。

## 背景

Python入門では、最初は自分のPCにPythonを入れ、`pip install` でライブラリを追加し、`python app.py` のように実行する。この方法は学習には十分だが、チーム開発や本番運用では次のような問題が出やすい。

- ある人はPython 3.12、別の人はPython 3.10を使っている。
- Windowsでは動いたが、LinuxサーバーではOSパッケージやパスが違って失敗する。
- `requirements.txt` はあるが、システムライブラリ、環境変数、起動コマンドが共有されていない。
- CIでテストするとき、本番に近い状態を毎回作るのが面倒になる。
- アプリ、DB、キャッシュ、ワーカーなど複数プロセスを同時に扱いたい。

Dockerは、この「アプリが動く前提条件」をimageとしてまとめ、同じimageからcontainerを起動することで、環境差を小さくする道具である[2][4]。特にPythonでは、`pip`で入るPythonパッケージだけでなく、`libpq`、`curl`、画像処理ライブラリ、フォント、ロケールのようなOS側の依存物も問題になりやすいため、Dockerfileに手順を残す価値が高い。

## 基本概念

### Dockerfile

Dockerfileは、Docker imageを作るためのテキストファイルである。Docker公式ドキュメントは、Dockerfileを「ソースコードを構築するための命令を含むテキストファイル」と説明している[5]。Pythonアプリでは、典型的には次のような流れを書く。

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app:app", "--host=0.0.0.0", "--port=8000"]
```

この例では、`FROM` でPython入りのbase imageを選び、`WORKDIR` で作業ディレクトリを決め、`COPY` でファイルをimage内に入れ、`RUN` で依存ライブラリをインストールし、`CMD` でcontainer起動時のコマンドを指定している。Docker HubのPython Official Imageも、`FROM python:3`、`WORKDIR`、`COPY requirements.txt`、`RUN pip install`、`COPY . .`、`CMD` という基本形を示している[8]。

### Image

imageは、containerを起動するための標準化されたパッケージである。Docker公式ドキュメントは、container imageを「containerを実行するために必要なファイル、バイナリ、ライブラリ、設定を含む標準化されたパッケージ」と説明している[3]。Pythonアプリのimageには、たとえば次が含まれる。

- Pythonランタイム
- アプリの `.py` ファイル
- `pip install` した依存ライブラリ
- OS側の共有ライブラリやコマンド
- 環境変数の既定値
- 起動コマンドなどのメタデータ

imageは読み取り専用のテンプレートとして扱う。アプリを修正したり依存ライブラリを更新したりしたら、既存imageを書き換えるのではなく、新しいimageをbuildする[1][3]。

### Container

containerは、imageから作られた実行可能なインスタンスである[1]。同じimageから複数のcontainerを起動でき、それぞれはプロセス、ファイルシステム、ネットワーク、環境変数などの面で隔離される。Docker公式の入門説明では、containerはアプリの各部品を隔離された環境で動かすプロセスとして説明されている[4]。

たとえばWeb APIなら、次のような関係になる。

```text
Dockerfile -> docker build -> image -> docker run -> container
```

`docker build -t my-api .` はDockerfileから `my-api` というimageを作る。`docker run -p 8000:8000 my-api` は、そのimageからcontainerを起動し、ホストの8000番ポートをcontainer側に接続する。

### Registry

registryはimageを保存・配布する場所である。Docker Hubは代表的な公開registryであり、`docker pull python:3.12-slim` のようにimageを取得できる。Docker公式ドキュメントは、Docker Hubを既定で使われる公開registryとして説明している[1]。チームや企業では、private registryに自作imageをpushし、本番環境やCIからpullすることも多い。

### Compose

Docker Composeは、複数containerをまとめて起動するための設定である。Python API、PostgreSQL、Redisを一緒に動かすような場合、毎回 `docker run` を複数回打つより、`compose.yaml` にserviceとして書く方が管理しやすい。DockerのPython向けガイドでも、FastAPIのサンプルで `compose.yaml`、`Dockerfile`、`.dockerignore` を作り、`docker compose up --build` で起動する流れを示している[2]。

## 主要論点

### 1. Pythonアプリをコンテナ化する理由

Pythonアプリのコンテナ化は、「Pythonコードを箱に入れる」だけではない。実際には、アプリを動かすための前提を明文化する作業である。DockerのPython向けガイドは、Pythonアプリをcontainerizeして実行し、開発環境、lint、CI/CD、Kubernetesでのテストへ進む流れを公式に案内している[2]。

特に効果が大きいのは次の場面である。

- チーム全員に同じPython・同じ依存ライブラリ・同じ起動コマンドを使わせたい。
- CIで本番に近い環境を作り、テストを安定させたい。
- Web API、DB、ワーカー、キューなど複数サービスをまとめて起動したい。
- ローカルPCを汚さずに、プロジェクトごとの実行環境を分けたい。
- デプロイ先で「依存物を手作業で入れる」工程を減らしたい。

ただし、学習用の短いスクリプトや、ローカルだけで完結する小さな処理では、Dockerfileを書く手間の方が大きいこともある。Dockerは、環境差が問題になる段階で価値が大きくなる。

### 2. Dockerfileはレシピだが、レシピだけでは再現性は足りない

Dockerfileはimage構築のレシピである。しかし、`RUN pip install flask` のようにバージョンを固定しない手順は、実行する日によって違うバージョンを取得する可能性がある。Docker公式のベストプラクティスも、base imageのversion pinning、不要ファイルを除く `.dockerignore`、不要パッケージを入れないこと、build cacheの活用、CIでのbuild/testを推奨している[6]。

Python側でも、PyPAは再現可能環境の文脈で `pylock.toml` 仕様を扱っており、依存関係の再現性はPythonパッケージ管理側でも重要なテーマである[7]。DockerfileはOSと実行手順を固定するが、Python依存関係の解決結果は `requirements.txt`、lock file、constraints、パッケージindexの状態にも左右される。

### 3. Imageとcontainerを混同しない

imageは実行前のパッケージで、containerは起動した実体である[1][3]。この区別は、初心者がDockerを理解するうえで重要である。

| 観点 | Image | Container |
|---|---|---|
| 役割 | 実行環境のテンプレート | imageから起動した実行インスタンス |
| 状態 | 原則読み取り専用・不変 | 実行中、停止中、削除済みなどの状態を持つ |
| 作成 | `docker build`、`docker pull` | `docker run`、`docker compose up` |
| 共有 | registryにpush/pullできる | 通常は実行環境内で管理する |
| 例 | `python:3.12-slim`、`my-api:1.0` | `my-api` imageから起動したWeb APIプロセス |

container内で手作業でファイルを変更しても、それは原則として再現可能な手順にはならない。再現したい変更はDockerfile、依存ファイル、設定ファイルに戻す方がよい。

### 4. Base imageの選び方はPythonアプリの安定性に影響する

Python Official Imageには、Debian系の通常版、`slim`、`alpine`、Windows Server Core系など複数のvariantがある[8]。`slim` は小さいが、C拡張を含むPythonパッケージをbuildするためのOSパッケージが足りず、`pip install` に失敗する場合がある。`alpine` はさらに小さいが、glibcではなくmusl libcを使うため、依存ライブラリによっては互換性問題が起きることがある[8]。

Python初心者がWeb APIをcontainer化するなら、最初は `python:3.12-slim` のような明示的なバージョン付きtagから始め、足りないOSパッケージを必要最小限だけ追加するのが扱いやすい。運用では、可変tagだけでなくdigest pinningや定期rebuildも検討する。Docker公式ベストプラクティスは、base image tagは更新されうるため、version pinningを考えるよう説明している[6]。

### 5. Containerはステートレスに寄せる

Docker公式ベストプラクティスは、Dockerfileから生成されるcontainerをできるだけephemeral、つまり停止・破棄・再構築しやすくすることを推奨している[6]。Pythonアプリで言えば、container内のローカルファイルに重要データを直接保存し続けるのではなく、DB、object storage、volume、外部ログ基盤などに分ける設計が基本になる。

これは「containerを消しても、アプリの重要データは消えない」状態に近づけるためである。学習段階では、container内にファイルが残るように見えても、`docker compose down -v` やimage再buildで消えることがある点に注意する。

### 6. Dockerとvenvは競合ではなく役割が違う

Pythonの `venv` は、主にPythonパッケージの環境をプロジェクトごとに分ける仕組みである。一方、DockerはPythonだけでなく、OSパッケージ、プロセス、ネットワーク、ファイルシステム、起動方法まで含めて隔離する。したがって、Dockerを使うと `venv` が常に不要になるわけではない。

典型的には、container内では専用imageそのものが隔離単位になるため、シンプルなアプリではcontainer内にさらに `venv` を作らないことも多い。一方、開発ツールや複数Python環境を細かく分けたい場合は、container内で `venv` を使う設計もありうる。重要なのは、どの層で何を固定しているのかを混同しないことである。

## 信頼できるソースの読み方

Dockerの基礎は、個人ブログよりも公式ドキュメントと仕様を優先して読むのがよい。概念説明はDocker公式のOverview、What is an image、What is a containerを確認する[1][3][4]。Pythonアプリの具体例はDocker公式のPython guideとDocker HubのPython Official Imageを確認する[2][8]。Dockerfileの書き方と運用上の注意はDocker公式のDockerfile overviewとbuilding best practicesを見る[5][6]。

標準化の観点では、Docker固有の説明だけでなく、Open Container Initiativeを見ると、image specification、runtime specification、distribution specificationという形でcontainer ecosystemの標準化が進んでいることが分かる[9]。これは、Docker以外のcontainer runtimeやregistryを理解するときの土台になる。

Python依存関係の再現性はDockerだけで完結しないため、PyPAの再現可能環境やlock file関連の仕様も確認する[7]。Dockerfileは環境構築の外側、PyPA仕様やlock fileはPythonパッケージ解決の内側を扱うものとして読むと整理しやすい。

## 日本語ソースで確認した点

日本語では、Dockerドキュメント日本語化プロジェクトを確認した。このサイトはDocker公式ドキュメントの有志翻訳であり、サイト自身も「情報が古い可能性があるため、最新のドキュメントは公式docs.docker.comを見る」よう注意している[10]。そのため、このノートでは最新性が必要な仕様・コマンド・推奨事項は英語のDocker公式を優先し、日本語ソースは用語理解と導入説明の補助として扱う。

日本語版では、Dockerfileにはcontainerのprivate filesystemをどう構成するか、imageをもとにcontainerをどう実行するかのメタデータが含まれる、という説明を確認した[10]。また、Dockerfileの各命令をimage構築のレシピとして理解する説明も、日本語で初学者に伝えやすい表現として参考になる[10]。

## 限界と未解決問題

- このノートはDockerの入門整理であり、Kubernetes、containerd、runc、rootless container、image signing、SBOM、脆弱性スキャン、supply chain securityは詳しく扱わない。
- Dockerfileの最適解はアプリの種類によって変わる。FastAPI、Django、CLI、バッチ処理、機械学習、データ処理では、base image、起動コマンド、volume、GPU利用、依存パッケージが異なる。
- 再現性には段階がある。同じimageを使えばかなり近い環境を作れるが、外部API、DBデータ、時刻、CPUアーキテクチャ、OS kernel、network、secret、registry上のtag更新までは自動で固定されない。
- `latest` tagや広いversion指定は便利だが、長期運用では予期しない更新を招く。逆にdigestまで固定すると更新漏れや脆弱性対応の遅れが起きるため、定期的なrebuildと検証が必要になる。
- Windows/macOS上のDocker Desktopでは、内部的にLinux VMを介する場合がある。ファイル共有、改行、権限、パス、性能の差は学習時にも混乱しやすい。

## 次に学ぶべき概念

- Docker CLIの基本: `build`、`run`、`ps`、`logs`、`exec`、`stop`、`rm`
- `.dockerignore`
- Docker Compose
- port mapping
- volumeとbind mount
- environment variablesとsecret管理
- Docker network
- image tagとdigest
- multi-stage build
- build cache
- Pythonのlock fileと依存関係管理
- container logging
- image脆弱性スキャン
- OCI image/runtime/distribution specification

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]
- [[Python分析ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- Dockerの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/Dockerの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Docker Inc. "What is Docker?" Docker Docs. https://docs.docker.com/engine/docker-overview/

[2] Docker Inc. "Python language-specific guide." Docker Docs. https://docs.docker.com/guides/python/

[3] Docker Inc. "What is an image?" Docker Docs. https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/

[4] Docker Inc. "What is a container?" Docker Docs. https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/

[5] Docker Inc. "Dockerfile overview." Docker Docs. https://docs.docker.com/build/concepts/dockerfile/

[6] Docker Inc. "Building best practices." Docker Docs. https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

[7] Python Packaging Authority. "Reproducible Environments." Python Packaging User Guide. https://packaging.python.org/en/latest/specifications/section-reproducible-environments/

[8] Docker Community. "python - Official Image." Docker Hub. https://hub.docker.com/_/python/

[9] Open Container Initiative. "About the Open Container Initiative." https://opencontainers.org/about/overview

[10] Dockerドキュメント日本語化プロジェクト. "Docker ドキュメント日本語化プロジェクト" および "イメージの構築と実行." https://docker.jp/ , https://docs.docker.jp/get-started/part2.html

## 更新ログ

- 2026-04-30: 初版作成。Docker公式ドキュメント、Python Official Image、OCI、PyPA、日本語Dockerドキュメントを確認し、Pythonアプリのコンテナ化理由、Dockerfile、image、container、環境再現性を整理した。
