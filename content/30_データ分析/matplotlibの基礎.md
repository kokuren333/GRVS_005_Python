---
title: "matplotlibの基礎"
description: "Matplotlibでfigure、axes、plot、scatter、hist、label、保存を使い、基本グラフを作るための入口を整理する。"
aliases:
  - "Matplotlibの基礎"
  - "matplotlib basics"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
  - 分野/データ可視化
research_question: "figure、axes、plot、scatter、hist、label、保存を使って基本グラフを作るには、どの考え方と最小コードを押さえればよいか。"
source_policy: "Matplotlib公式ドキュメントとAPIリファレンスを一次情報とし、背景にはHunter 2007の論文、用語確認には日本語公式ミラー系ドキュメントを補助的に使う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# matplotlibの基礎

## このノートの問い

Pythonでデータをグラフにするとき、`matplotlib.pyplot`、`figure`、`axes`、`plot`、`scatter`、`hist`、`label`、`savefig`をどう組み合わせれば、折れ線グラフ・散布図・ヒストグラムを作れるのかを整理する。特に、初心者が混乱しやすい「FigureとAxesの違い」と「`plt.plot()`で書く方法と`ax.plot()`で書く方法の違い」を中心に扱う。

## 先に要点

- MatplotlibはPythonで静的・アニメーション・インタラクティブな可視化を作るための代表的なライブラリで、研究・分析・教材用の2次元グラフ作成に広く使われてきた[1][2]。
- 初学者は、まず `import matplotlib.pyplot as plt` と `fig, ax = plt.subplots()` を定型として覚えるとよい。`fig`はグラフ全体の入れ物、`ax`は実際にデータを描く領域である[3][4][5]。
- `plot()`は主に線やマーカーで x-y データを描くメソッド、`scatter()`は点ごとにサイズや色を変えられる散布図、`hist()`は数値データを階級に分けて度数や密度を描くヒストグラムに向く[6][7][8]。
- 軸ラベルやタイトルは、オブジェクト指向インターフェースでは `ax.set_xlabel()`、`ax.set_ylabel()`、`ax.set_title()`、凡例は `ax.legend()` で付ける[5]。
- 保存は `fig.savefig("figure.png")` のようにFigure側で行う。拡張子から形式が推定され、PNG、PDF、SVGなどの出力形式は利用中のバックエンドに依存する[9]。
- 日本語資料では、Matplotlib公式日本語ミラー系の入門ページでも `plt.subplots()`、`ax.plot()`、`plt.show()` の最小例を確認できる。ただし表示バージョンが古い場合があるため、細かい仕様確認は英語版stable公式ドキュメントを優先する[10]。

## 背景

Matplotlibは、John D. Hunterによる2007年の論文で「Python向けの2Dグラフィックス環境」として紹介された。アプリケーション開発、対話的スクリプト、出版品質の画像生成を横断して使えることが当初から重要な目的だった[1]。現在の公式サイトでも、静的・アニメーション・インタラクティブな可視化、出版品質のプロット、多様なファイル形式への出力、JupyterLabやGUIへの埋め込みが主要な用途として説明されている[2]。

Python学習では、数値計算やCSV処理の結果を確認する段階でMatplotlibが必要になりやすい。たとえば、リストに入った数値を折れ線にする、CSVから読んだ列を散布図にする、測定値の分布をヒストグラムにする、といった用途である。このため、Matplotlibは「グラフの見た目を細かく作り込むライブラリ」である前に、「データの形を目で確認するための道具」として覚えると入りやすい。

## 基本概念

### Figure

`Figure`は、最終的に表示・保存される図全体の入れ物である。Matplotlib公式のFigure解説では、よく使う作成方法として `pyplot.subplots()` が示され、これはFigureと1個以上のAxesを同時に返す便利な入口になっている[4]。

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
```

`figsize=(幅, 高さ)`を渡すと、Figureの大きさをインチ単位で指定できる[4]。

```python
fig, ax = plt.subplots(figsize=(6, 4))
```

### Axes

`Axes`は、データを実際に描く1つの作図領域である。名前が複数形なので紛らわしいが、1つの`Axes`が「1枚のグラフ領域」に近い。Matplotlib公式は、Axesを可視化作成の入口と説明し、データ追加、x軸・y軸ラベル、タイトル、凡例などの多くをAxesメソッドで扱うと説明している[5]。

```python
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [10, 20, 15])
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.set_title("sample")
```

複数のグラフ領域が必要な場合は、`plt.subplots(行数, 列数)`を使う。

```python
fig, axs = plt.subplots(1, 2, figsize=(8, 3))
axs[0].plot([1, 2, 3], [1, 4, 9])
axs[1].scatter([1, 2, 3], [3, 2, 5])
```

### pyplotインターフェースとAxesインターフェース

Matplotlibには大きく分けて、明示的に`Figure`や`Axes`を扱うインターフェースと、`pyplot`が「現在のFigure/Axes」を追跡する暗黙的インターフェースがある[3]。

```python
# pyplotインターフェース
plt.plot([1, 2, 3], [10, 20, 15])
```

```python
# Axesインターフェース
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [10, 20, 15])
```

短い対話作業では`plt.plot()`でもよいが、学習ノートやスクリプトでは `fig, ax = plt.subplots()` から始めるほうが、後でラベル、凡例、複数グラフ、保存を追加しやすい。公式ドキュメントも、複雑な図では明示的なAxesインターフェースを理解することが有用だと説明している[3]。

## 主要論点

### 1. 折れ線グラフは`ax.plot(x, y)`から始める

`Axes.plot()`は、xとyの点列を線またはマーカーで描く基本メソッドである[6]。xを省略してyだけを渡すと、xは `0, 1, 2, ...` のインデックスとして扱われる[6]。

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 15, 13, 20]

fig, ax = plt.subplots()
ax.plot(x, y, marker="o", label="sales")
ax.set_xlabel("month")
ax.set_ylabel("sales")
ax.set_title("Monthly sales")
ax.legend()

plt.show()
```

`marker="o"`は各点に丸印を付ける指定で、`label="sales"`は凡例用の名前である。`label`を付けただけでは凡例は表示されず、`ax.legend()`を呼ぶ必要がある[5]。

### 2. 散布図は`ax.scatter(x, y)`で点の関係を見る

`Axes.scatter()`は、xとyの位置に点を描く散布図メソッドで、点ごとのサイズや色を変える指定もできる[7]。2つの数値変数の関係、外れ値、まとまりを見たいときに使いやすい。

```python
import matplotlib.pyplot as plt

height = [150, 160, 170, 180]
weight = [45, 55, 65, 80]

fig, ax = plt.subplots()
ax.scatter(height, weight)
ax.set_xlabel("height cm")
ax.set_ylabel("weight kg")
ax.set_title("Height and weight")

plt.show()
```

色やサイズを変える例は次のように書ける。

```python
fig, ax = plt.subplots()
ax.scatter(height, weight, s=[30, 50, 70, 90], c=["red", "blue", "blue", "green"])
```

ただし、色やサイズの指定はデータ解釈に影響する。学習段階では、まず単純な散布図で関係を見る。その後、カテゴリや重要度を表す必要があるときだけ色・サイズを追加すると混乱しにくい。

### 3. ヒストグラムは`ax.hist(data, bins=...)`で分布を見る

`Axes.hist()`は、数値データを階級に分けて度数を描くメソッドである。`bins`に整数を渡すと、指定した個数の等幅階級に分ける[8]。

```python
import matplotlib.pyplot as plt

scores = [55, 60, 62, 70, 70, 75, 80, 83, 90, 95]

fig, ax = plt.subplots()
ax.hist(scores, bins=5)
ax.set_xlabel("score")
ax.set_ylabel("count")
ax.set_title("Score distribution")

plt.show()
```

`bins`の値を変えると見え方が変わる。少なすぎると分布が粗くなり、多すぎると偶然の揺れが目立つ。公式APIでは、`bins`に整数、階級境界の列、またはNumPyのビン分割戦略名を渡せることが説明されている[8]。

### 4. label、xlabel、ylabel、titleを区別する

Matplotlibで「ラベル」と呼ばれるものは複数ある。

| 用語 | 例 | 役割 |
|---|---|---|
| 系列ラベル | `label="sales"` | 凡例に表示する名前 |
| x軸ラベル | `ax.set_xlabel("month")` | x軸が何を表すか |
| y軸ラベル | `ax.set_ylabel("sales")` | y軸が何を表すか |
| タイトル | `ax.set_title("Monthly sales")` | グラフ全体の説明 |

公式のAxes解説では、通常はxlabel、ylabel、titleを付け、複数要素を区別したい場合にlegendを使うと説明されている[5]。つまり、`label`は「軸の名前」ではなく「描いた線や点の名前」である。

```python
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [10, 20, 15], label="A")
ax.plot([1, 2, 3], [8, 18, 22], label="B")

ax.set_xlabel("month")
ax.set_ylabel("sales")
ax.set_title("Sales comparison")
ax.legend()
```

### 5. 保存は`fig.savefig()`を使う

グラフをファイルに保存するときは、表示用の`plt.show()`とは別に、`fig.savefig()`を使う。公式APIでは、`Figure.savefig()`は現在のFigureを画像またはベクターグラフィックとして保存するメソッドであり、形式を指定しない場合はファイル名の拡張子から推定されると説明されている[9]。

```python
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [10, 20, 15])
ax.set_xlabel("x")
ax.set_ylabel("y")

fig.savefig("line_plot.png", dpi=300, bbox_inches="tight")
```

よく使う指定は次の通り。

| 指定 | 例 | 役割 |
|---|---|---|
| ファイル名 | `"plot.png"` | 保存先 |
| dpi | `dpi=300` | ラスター画像の解像度 |
| bbox_inches | `bbox_inches="tight"` | ラベルやタイトルの切れを減らす |
| 形式 | `"plot.svg"`, `"plot.pdf"` | 拡張子で形式を選ぶ |

### 6. 最小パターンを固定すると学習しやすい

初学者向けには、次の型をまず固定するとよい。

```python
import matplotlib.pyplot as plt

# 1. データを用意する
x = [1, 2, 3, 4]
y = [10, 15, 13, 20]

# 2. FigureとAxesを作る
fig, ax = plt.subplots()

# 3. データを描く
ax.plot(x, y, marker="o", label="data")

# 4. 説明を付ける
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.set_title("Basic plot")
ax.legend()

# 5. 保存または表示する
fig.savefig("basic_plot.png", dpi=300, bbox_inches="tight")
plt.show()
```

この形を覚えると、`ax.plot()`を`ax.scatter()`や`ax.hist()`に置き換えるだけで、基本グラフを横展開できる。

## 信頼できるソースの読み方

Matplotlibはライブラリなので、仕様確認ではブログ記事より公式ドキュメントとAPIリファレンスを優先する。特に、`plot()`、`scatter()`、`hist()`、`savefig()`の引数はバージョンによって追加・変更される可能性があるため、使っているMatplotlibのバージョンに対応する公式APIリファレンスを確認するのが安全である[6][7][8][9]。

設計思想や「なぜFigureとAxesを分けて考えるのか」は、公式ユーザーガイドのApplication Interfaces、Introduction to Figures、Introduction to Axesが読みやすい[3][4][5]。`plt.plot()`で短く書ける例と、`fig, ax = plt.subplots()`から書く例の対応も説明されているため、既存コードを読むときにも役立つ[3]。

背景情報としては、Hunter 2007の論文がMatplotlibの初期設計と用途を知る一次文献になる[1]。ただし、日常的な書き方や最新APIの確認には論文ではなく公式ドキュメントを使う。

## 日本語ソースで確認した点

日本語では、Matplotlib公式日本語ミラー系サイトの入門ページで、`import matplotlib.pyplot as plt`、`fig, ax = plt.subplots()`、`ax.plot(x, y)`、`plt.show()`を使った最小例を確認した[10]。日本語で用語を確認する入口としては有用だが、表示されているドキュメントがMatplotlib 3.6系など古い場合がある。そのため、このノートでは日本語資料を「学習用の補助」とし、具体的なAPI仕様は英語版stable公式ドキュメントで確認した。

また、検索結果には個人ブログや学習サービスの記事も見つかるが、Matplotlibの基礎APIについては公式ドキュメントだけで主要な確認が足りる。日本語記事は、Windowsや日本語フォントなど環境固有のつまずきを調べる段階で別途評価するとよい。

## 限界と未解決問題

- このノートは基本グラフの作成に絞っており、seaborn、pandasの`.plot()`、Plotlyなど他の可視化ライブラリとの比較は扱っていない。
- 日本語フォント設定は環境依存が大きいため、ここでは本格的に扱っていない。日本語タイトルが文字化けする場合は、フォント設定を別ノートで整理する必要がある。
- ヒストグラムの`bins`選択は統計的な判断を含む。ここではAPIの使い方を扱い、階級幅の決め方や分布推定の理論は深掘りしていない。
- Jupyter Notebook、VS Code、通常の`.py`スクリプトでは表示挙動が少し異なることがある。`plt.show()`が必要か、画像がインライン表示されるかは実行環境で確認する。

## 次に学ぶべき概念

- NumPy配列と`np.linspace()`
- pandasの`DataFrame`
- pandasからMatplotlibへ渡す流れ
- 複数Axesとサブプロット
- `subplot_mosaic`
- 凡例の細かい調整
- 色、マーカー、線種
- `rcParams`とスタイルシート
- 日本語フォント設定
- 対数軸
- エラーバー
- 箱ひげ図
- グラフを読みやすくするデザイン原則

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[DataFrameの基本操作]]
- [[NumPyの基礎]]
- [[Seriesの基本操作]]
- [[mergeとjoin]]
- [[pandasの全体像]]

今後の作成候補:

- データ分析サブMOC
- matplotlibの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「データ分析」にこのノートを配置済み。
- 保存先: `30_データ分析/matplotlibの基礎.md`
- 将来、同カテゴリのノートが増えた場合は データ分析サブMOC を作る。

## 参考文献

[1] John D. Hunter. "Matplotlib: A 2D Graphics Environment." Computing in Science & Engineering, 9(3), 90-95, 2007. DOI: https://doi.org/10.1109/MCSE.2007.55

[2] The Matplotlib Development Team. "Matplotlib: Visualization with Python." Matplotlib official site. https://matplotlib.org/

[3] The Matplotlib Development Team. "Matplotlib Application Interfaces (APIs)." Matplotlib stable documentation. https://matplotlib.org/stable/users/explain/figure/api_interfaces.html

[4] The Matplotlib Development Team. "Introduction to Figures." Matplotlib stable documentation. https://matplotlib.org/stable/users/explain/figure/figure_intro.html

[5] The Matplotlib Development Team. "Introduction to Axes (or Subplots)." Matplotlib stable documentation. https://matplotlib.org/stable/users/explain/axes/axes_intro.html

[6] The Matplotlib Development Team. "matplotlib.axes.Axes.plot." Matplotlib stable API reference. https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.plot.html

[7] The Matplotlib Development Team. "matplotlib.axes.Axes.scatter." Matplotlib stable API reference. https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.scatter.html

[8] The Matplotlib Development Team. "matplotlib.axes.Axes.hist." Matplotlib stable API reference. https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.hist.html

[9] The Matplotlib Development Team. "matplotlib.figure.Figure.savefig." Matplotlib stable API reference. https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.savefig.html

[10] The Matplotlib Development Team. "入門 / 最初のプロットを描く." Matplotlib 日本語ミラー系ドキュメント. https://jp.matplotlib.net/stable/users/getting_started/index.html

## 更新ログ

- 2026-04-30: 初稿作成。Matplotlib公式stableドキュメント、APIリファレンス、Hunter 2007論文、日本語ミラー系入門ページを確認し、figure、axes、plot、scatter、hist、label、保存の最小パターンを整理した。
