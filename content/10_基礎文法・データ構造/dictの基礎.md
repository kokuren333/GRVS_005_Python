---
title: "dictの基礎"
description: "Pythonのdictを、キーと値、get、items、ネスト、JSONとの対応から整理する。"
aliases:
  - "辞書型の基礎"
  - "Python dict"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - 分野/Python
research_question: "キーと値でデータを扱うdict、get、items、ネスト、JSONとの対応をどう理解すればよいか。"
source_policy: "Python公式ドキュメント、Python日本語公式訳、JSON標準仕様を優先し、初学者向けの説明は公式チュートリアルで補う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# dictの基礎

## このノートの問い

Pythonの`dict`は、キーと値を対応づけてデータを扱う基本的な組み込み型である。ここでは、`dict`の作り方、`d[key]`と`get()`の違い、`items()`での反復、ネストした辞書、JSONとの対応を、実用上の注意点と一緒に整理する。

## 先に要点

- `dict`は「キー: 値」のペアを保持するマッピングで、1つの辞書の中でキーは一意である[1]。
- `d[key]`はキーがなければ`KeyError`を出す。存在しない可能性があるキーを読むときは、`d.get(key)`または`d.get(key, default)`を使うと、`None`または指定した既定値を返せる[1]。
- `for key, value in d.items():`は、キーと値を同時に取り出す定番の書き方である。`items()`などの辞書ビューは、キー・値・項目を挿入順で反復する[2]。
- Python 3.7以降、通常の`dict`は挿入順を保持することが言語仕様として保証されている。ただし、既存キーの値を更新しても順序は変わらず、削除後に同じキーを追加すると末尾に入る[2]。
- ネストした`dict`は、辞書の値としてさらに辞書やリストを入れる構造で、JSONの「object」「array」と対応しやすい[3][4]。
- JSONではオブジェクトの名前は文字列であり、Pythonの`json`モジュールはJSON objectを`dict`へ、JSON arrayを`list`へ変換する[3][5]。

## 背景

リストは「何番目か」でデータを取り出すのに向いている。一方、`dict`は「名前」「ID」「設定項目」「列名」など、意味のあるキーで値を取り出すときに向いている。Python公式チュートリアルでは、辞書は他言語でいう連想配列や連想記憶に相当し、シーケンスが数値範囲でインデックス化されるのと違って、キーでインデックス化されると説明されている[1]。

設定ファイル、APIレスポンス、ユーザー情報、集計結果などは、しばしば「名前つきの値の集まり」として扱う。たとえばユーザー1人分のデータなら、`{"name": "Aki", "age": 20}`のように、キーが項目名、値が実データになる。

## 基本概念

### キーと値

`dict`は波括弧`{}`で作る。

```python
user = {
    "name": "Aki",
    "age": 20,
    "is_member": True,
}
```

この例では、`"name"`、`"age"`、`"is_member"`がキーで、`"Aki"`、`20`、`True`が値である。値は文字列、数値、真偽値、リスト、別の辞書などを入れられる。キーにはハッシュ可能なオブジェクトを使う必要があり、文字列や数値はキーにできるが、リストや辞書のような変更可能なコンテナはキーにできない[1][6]。

```python
print(user["name"])  # Aki
user["age"] = 21     # 既存キーの値を更新
user["email"] = "aki@example.com"  # 新しいキーを追加
```

同じキーにもう一度代入すると、以前の値は新しい値で置き換わる[1]。

### `d[key]`と`get()`

キーが必ず存在すると分かっているなら、`d[key]`で読むのが明確である。

```python
name = user["name"]
```

存在しないキーに対して`d[key]`を使うと`KeyError`になる[1]。

```python
# KeyError: 'country'
country = user["country"]
```

キーがない可能性を普通の値として扱いたいときは、`get()`を使う。

```python
country = user.get("country")          # None
country = user.get("country", "未設定")  # 未設定
```

ただし、`get()`は「キーが存在しない」と「キーはあるが値が`None`」を区別しにくい。区別したい場合は、`"country" in user`で存在確認する。

```python
if "country" in user:
    print(user["country"])
else:
    print("countryキーはない")
```

### `items()`

辞書をそのまま反復するとキーが取り出される。

```python
for key in user:
    print(key, user[key])
```

キーと値を同時に使うなら、`items()`が読みやすい。

```python
for key, value in user.items():
    print(key, value)
```

`items()`は`(key, value)`の組を返すビューであり、辞書ビューは挿入順で反復される[2]。反復中に辞書へ項目を追加・削除すると、`RuntimeError`になったり、すべての項目を期待通りに回れなかったりすることがあるため、反復しながら構造を変える処理は避ける[2]。

### ネスト

辞書の値にさらに辞書やリストを入れると、階層構造を表せる。

```python
profile = {
    "user": {
        "name": "Aki",
        "age": 20,
    },
    "skills": ["Python", "Git"],
}

print(profile["user"]["name"])  # Aki
print(profile["skills"][0])     # Python
```

ネストは便利だが、深くしすぎると読み書きが難しくなる。存在しないキーを安全に読むなら、段階ごとに確認する。

```python
user_data = profile.get("user", {})
name = user_data.get("name", "未設定")
```

ただし、`profile.get("user", {})`は`"user"`が辞書であることまでは保証しない。外部入力を扱う場合は、`isinstance(user_data, dict)`のような型確認も必要になる。

### JSONとの対応

JSONは、構造化データを交換するための軽量なテキスト形式で、RFC 8259とECMA-404で定義されている[3][4]。Pythonの`json`モジュールは、JSON objectを`dict`、JSON arrayを`list`、JSON stringを`str`、JSON numberを`int`または`float`、`true`/`false`を`True`/`False`、`null`を`None`へ変換する[5]。

```python
import json

text = '{"name": "Aki", "age": 20, "skills": ["Python", "Git"]}'
data = json.loads(text)

print(type(data))       # <class 'dict'>
print(data["skills"])   # ['Python', 'Git']
```

逆に、Pythonの`dict`はJSON objectへ、`list`や`tuple`はJSON arrayへ、`None`はJSON `null`へ変換される[5]。

```python
text = json.dumps(data, ensure_ascii=False, indent=2)
print(text)
```

JSONのobjectは名前と値のペアの集合で、名前は文字列、値は文字列・数値・真偽値・null・object・arrayのいずれかである[3]。そのため、Pythonの`dict`と見た目は似ているが、完全に同じではない。たとえばPythonの`dict`では数値をキーにできるが、JSON objectの名前は文字列である[3][5]。

## 主要論点

### 1. `dict`は「表」ではなく「名前つきデータ」

`dict`は、キーで値を取り出す構造である。ユーザー情報や設定値のように、項目名が意味を持つデータでは自然に使える。一方、同じ形のデータが大量に並ぶ場合は、`list[dict]`として「辞書のリスト」にすることが多い。

```python
users = [
    {"name": "Aki", "age": 20},
    {"name": "Mio", "age": 22},
]
```

### 2. キーがないことをどう扱うかを先に決める

`d[key]`は「そのキーがないのは異常」という意図を表しやすい。`get()`は「なくてもよい項目」を扱いやすい。初学者はすべて`get()`に寄せがちだが、必須キーまで`get()`にすると、入力データの欠落に気づきにくくなる。

### 3. `items()`は読みやすい反復の基本形

`for key in d:`でキーだけを回すより、値も必要な場面では`for key, value in d.items():`のほうが意図が明確になる。特に、設定値の一覧表示、集計結果の出力、JSON由来データの探索でよく使う。

### 4. ネストはJSONと相性がよいが、深すぎると壊れやすい

JSONではobjectとarrayを入れ子にできるため、Pythonで読むと`dict`と`list`の入れ子になりやすい[3][5]。しかし、`data["a"]["b"]["c"]`のような長いアクセスは、途中のキー欠落や型違いで壊れやすい。外部APIやファイル由来のデータでは、キーの存在、値の型、既定値の扱いを明示する。

### 5. JSONの「object」とPythonの「object」は同じ意味ではない

Pythonではほぼすべての値がオブジェクトだが、JSONでいうobjectは波括弧で囲まれた名前・値ペアの構造を指す。Python公式の`json`ドキュメントも、この用語の違いが混乱しやすい点を注意している[5]。

## 信頼できるソースの読み方

Pythonの`dict`については、まずPython公式チュートリアルと標準ライブラリの「Mapping Types -- dict」を読むのがよい。チュートリアルは初学者向けに、キー・値・`get()`・`in`の基本を説明している[1]。標準ライブラリ文書は、挿入順、ビューオブジェクト、`items()`の反復時の注意など、仕様寄りの確認に向いている[2]。

JSONとの対応は、Pythonの`json`モジュールの変換表と、JSON標準であるRFC 8259またはECMA-404を合わせて読む。Python側の変換は実装上の仕様、RFC 8259やECMA-404はデータ形式そのものの仕様である[3][4][5]。

ブログや入門記事は、例が豊富で学びやすい反面、Pythonのバージョン差やJSON仕様の細部が省略されることがある。このノートでは、基本仕様の根拠としては公式ドキュメントと標準仕様を優先した。

## 日本語ソースで確認した点

日本語では、Python公式ドキュメントの日本語訳で、辞書がキーでインデックス化されること、キーが一意であること、`d[key]`で存在しないキーを読むと`KeyError`になること、`get()`が`None`または指定した既定値を返すことを確認した[7]。また、Python日本語版の`json`ドキュメントで、JSON objectとPython辞書の対応、信頼できないJSON入力を解析するときの注意、`json`モジュールの変換表を確認した[8]。

現時点では、Python標準ドキュメントの日本語訳がこのテーマの主要な日本語ソースとして十分に信頼できる。外部の日本語ブログや教材は多数あるが、この記事の範囲では公式訳で確認できる内容を中心にした。

## 限界と未解決問題

- このノートは`dict`の基礎に絞っているため、ハッシュテーブルの内部実装、計算量、メモリ効率は詳しく扱っていない。
- 型ヒントでは`dict[str, int]`、`Mapping`、`TypedDict`などを使い分けるが、ここでは深入りしていない。
- JSON Schema、Pydantic、dataclassesなど、外部データの検証や構造化に使う道具は別ノートで扱うほうがよい。
- Pythonの`json`モジュールは、デフォルトではJSON標準にない`NaN`や`Infinity`を扱えるなど、厳密なJSON仕様との差がある[5]。相互運用性が重要な場合は、JSON仕様とライブラリ設定を確認する必要がある。

## 次に学ぶべき概念

- `list`と`dict`の使い分け
- `for`文とアンパック
- `in`によるキー存在確認
- `setdefault()`と`defaultdict`
- 辞書内包表記
- `copy()`と浅いコピー・深いコピー
- `json.load()`と`json.loads()`の違い
- `TypedDict`と型ヒント
- JSON Schema
- APIレスポンスのバリデーション

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Pythonの型]]
- [[classの基礎]]
- [[dataclassの使い方]]
- [[datasetとdataloader]]
- [[for文の基礎]]

今後の作成候補:

- 基礎文法・データ構造サブMOC
- dictの基礎の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「基礎文法・データ構造」にこのノートを配置済み。
- 保存先: `10_基礎文法・データ構造/dictの基礎.md`
- 将来、同カテゴリのノートが増えた場合は 基礎文法・データ構造サブMOC を作る。

## 参考文献

[1] Python Software Foundation. "5. Data Structures - Dictionaries." Python 3.14.4 documentation. https://docs.python.org/3/tutorial/datastructures.html#dictionaries

[2] Python Software Foundation. "Built-in Types - Mapping Types - dict." Python 3.14.4 documentation. https://docs.python.org/3/library/stdtypes.html#mapping-types-dict

[3] Tim Bray, Ed. "The JavaScript Object Notation (JSON) Data Interchange Format." RFC 8259, Internet Engineering Task Force, 2017. DOI: https://doi.org/10.17487/RFC8259 Official URL: https://www.rfc-editor.org/rfc/rfc8259

[4] Ecma International. "ECMA-404: The JSON data interchange syntax, 2nd edition." 2017. https://ecma-international.org/publications-and-standards/standards/ecma-404/

[5] Python Software Foundation. "json - JSON encoder and decoder." Python 3.14.4 documentation. https://docs.python.org/3/library/json.html

[6] Python Software Foundation. "Glossary - hashable." Python 3.14.4 documentation. https://docs.python.org/3/glossary.html#term-hashable

[7] Python Software Foundation. "5. データ構造 - 辞書型." Python 3.14.4 ドキュメント日本語訳. https://docs.python.org/ja/3/tutorial/datastructures.html#dictionaries

[8] Python Software Foundation. "json --- JSON エンコーダーとデコーダー." Python 3.14.4 ドキュメント日本語訳. https://docs.python.org/ja/3/library/json.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式ドキュメント、Python日本語公式訳、RFC 8259、ECMA-404を確認し、dict、get、items、ネスト、JSON対応を整理した。
