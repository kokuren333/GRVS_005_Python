---
title: "exception処理"
description: "Pythonのtry/except/finally、raise、例外を握りつぶさない設計を整理する。"
aliases:
  - "例外処理"
  - "Python exception処理"
  - "try except finally"
tags:
  - vault/pythonの基礎から応用まで
  - 種類/リサーチノート
  - Python
  - 例外処理
research_question: "Pythonでtry/except/finally、raiseをどう使い、例外を握りつぶさない設計にするには何を守るべきか。"
source_policy: "Python公式ドキュメント、言語リファレンス、PEP、PEP 8、logging公式資料を一次資料として優先し、日本語公式ドキュメントで用語と入門説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# exception処理

## このノートの問い

Pythonの `try` / `except` / `else` / `finally`、`raise`、例外連鎖、ログ出力を、初学者が「エラーを隠さず、必要な場所でだけ処理する」ための設計として整理する。

## 先に要点

- 例外は「構文は正しいが実行時に失敗した」状況を表す仕組みで、処理されなければトレースバックとともに呼び出し元へ伝播する。[1]
- `except` は、処理できる例外型を具体的に指定する。`except Exception:` はほぼ全ての通常エラーを捕捉できるが、予期しない例外はログ出力後に `raise` で再送出するのが基本である。[1][5]
- `try` 節は最小限にする。広すぎる `try` は、本来保護したかった処理以外のバグまで同じ `except` で処理してしまう。[5]
- `finally` は、例外の有無にかかわらず実行したいクリーンアップに使う。ただし `finally` 内の `return`、`break`、`continue` は例外の再送出を妨げるため避けるべきである。[1][2]
- `raise` は新しい例外を送出し、引数なしの `raise` は現在処理中の例外を再送出する。例外を変換するときは `raise NewError(...) from exc` で原因を残す。[1][3][6]
- 例外を握りつぶさない設計とは、「処理できる例外だけ捕まえる」「処理した事実を戻り値・ログ・再送出で明示する」「原因情報を失わない」設計である。[5][6][8]

## 背景

Pythonでは、ファイルが存在しない、文字列を数値に変換できない、辞書にキーがない、ネットワーク接続に失敗する、といった実行時の失敗が例外として表現される。例外は単なるエラーメッセージではなく、例外型、メッセージ、トレースバック、必要に応じて原因例外を持つ情報である。[1][4]

問題は、`try: ... except: pass` のように書くと、失敗した事実も原因も消えてしまうことだ。これは短いスクリプトでは便利に見えるが、データ欠損、バグ、権限エラー、通信障害を同じ「何も起きなかった」に変えてしまう。例外処理は、エラーを消すためではなく、失敗を適切な抽象度で扱い、呼び出し元や運用者が判断できる形にするために使う。

## 基本概念

### `try` / `except`

`try` 節の中で例外が発生すると、残りの `try` 節はスキップされ、例外型に一致する `except` 節があれば実行される。一致しなければ外側の `try` へ伝わり、どこにも処理部がなければ未処理例外としてプログラムは停止する。[1]

```python
try:
    value = int(text)
except ValueError:
    value = None
```

この例では、`int(text)` が「数値に変換できない」場合だけ `ValueError` を処理する。`except Exception:` や裸の `except:` で広く捕まえるより、期待している失敗を型で示す方が読み手に意図が伝わる。[1][5]

### `else`

`else` 節は、`try` 節で例外が発生しなかったときだけ実行される。公式チュートリアルは、`try` 節へ追加コードを詰め込むより `else` を使う方が、保護対象ではない処理の例外まで誤って捕まえる事態を避けられると説明している。[1]

```python
try:
    value = collection[key]
except KeyError:
    return default
else:
    return normalize(value)
```

ここで `normalize(value)` が別の `KeyError` を出す可能性があるなら、`else` に分けることで「キー取得の失敗」と「後続処理のバグ」を混同しにくくなる。[5]

### `finally`

`finally` 節は、`try` 文が正常終了しても、例外が発生しても、最後に実行される。ファイル、ロック、接続など、成功・失敗に関係なく解放したい資源の後始末に使う。[1][2]

```python
resource = acquire()
try:
    use(resource)
finally:
    resource.close()
```

ただし、ファイルのようにコンテキストマネージャが用意されている資源は、通常は `with` を使う方が読みやすい。Python公式チュートリアルも、`with open(...) as f:` により、処理中に問題が起きてもファイルを確実に閉じられると説明している。[1]

### `raise`

`raise` は例外を送出する文である。引数には例外インスタンスまたは `BaseException` を継承した例外クラスを渡す。例外クラスを渡した場合は暗黙にインスタンス化される。[1][3]

```python
raise ValueError("age must be non-negative")
```

`except` 節の中で引数なしの `raise` を使うと、現在処理中の例外をそのまま再送出できる。[1][3]

```python
try:
    run_job()
except Exception:
    logger.exception("job failed")
    raise
```

この形は、失敗をログに残しつつ、呼び出し元にも失敗を伝えるための基本形である。`logging.exception()` は例外情報をログメッセージに追加し、例外ハンドラ内でだけ呼ぶべき関数として説明されている。[8]

### 例外連鎖

別の抽象度の例外へ変換するときは、`raise NewError(...) from exc` を使う。PEP 3134は、`__context__`、`__cause__`、`__traceback__` を導入し、ある例外を別の例外へ変換しても元の原因を追跡できるようにした。[6]

```python
try:
    load_config(path)
except OSError as exc:
    raise ConfigLoadError(f"cannot load config: {path}") from exc
```

`from None` は自動的な例外連鎖の表示を抑制する。PEP 409は `raise NewException from None` を、前の文脈を表示しないための構文として導入した。[7] ただし、デバッグに必要な情報を消す危険があるため、PEP 8は、内部例外を意図的に置き換える場合でも関連情報を新しい例外へ移すよう求めている。[5]

## 主要論点

### 確立している点

`except` には処理対象の例外をできるだけ具体的に書くべきである。Python公式チュートリアルは `Exception` がほぼ全てを捕まえるワイルドカードとして使える一方、よい例外処理では処理したい例外型をできるだけ具体的に書き、予期しない例外は伝播させると説明している。[1]

PEP 8も同じ方向で、裸の `except:` は `SystemExit` や `KeyboardInterrupt` まで捕まえ、プログラム中断を難しくし、問題を隠す可能性があるとする。通常のプログラムエラーを広く捕まえたいなら `except Exception:` を使い、裸の `except:` はログ出力やクリーンアップ後に再送出するような限定的場面に抑えるべきである。[5]

`try` 節は小さくする。PEP 8は、全ての `try` / `except` で `try` 節を必要最小限にすることを推奨し、広すぎる `try` がバグを隠す例を示している。[5]

### `finally` は後始末であり、失敗を消す場所ではない

`finally` は例外の有無にかかわらず実行されるため、資源解放には向く。しかし `finally` 内で `return` すると、`try` 節や `except` 節で発生した例外や戻り値を上書きする。Python 3.14の公式チュートリアルは、`finally` 内の `return`、`break`、`continue` が例外の再送出を妨げるため混乱を招き、避けるべきだと説明している。[1]

```python
def bad():
    try:
        raise RuntimeError("lost")
    finally:
        return "ok"  # RuntimeError が呼び出し元に伝わらない
```

資源解放には、可能なら `with` を優先する。`with` が使えない独自資源では `try` / `finally` を使い、`finally` では戻り値を作らず、解放だけに集中させる。

### 例外を握りつぶさない設計

例外を握りつぶさないための判断は、次の順で行う。

1. その場で本当に回復できるか。
2. 回復した結果を戻り値、状態、ログのどれで表すか。
3. 回復できないなら、ログを残して `raise` するか、ドメイン固有例外へ `raise ... from exc` で変換するか。
4. 予期しない例外まで捕まえていないか。

悪い例:

```python
try:
    send_email(user)
except Exception:
    pass
```

このコードは、メールアドレス不正、SMTP障害、テンプレートのバグ、設定漏れを全て消してしまう。

改善例:

```python
try:
    send_email(user)
except EmailAddressError as exc:
    logger.info("skip invalid email: user_id=%s", user.id)
except SmtpTemporaryError as exc:
    raise RetryableJobError(f"temporary mail failure: user_id={user.id}") from exc
```

ここでは、入力不正は処理済みとして記録し、一時的な外部障害はジョブ再試行用の例外へ変換している。変換時に `from exc` を使うことで、元のSMTPエラーも追跡できる。[6]

### 独自例外は呼び出し側の判断単位で設計する

PEP 8は、独自例外を `BaseException` ではなく `Exception` から派生させること、例外階層は「どこで発生したか」ではなく「捕捉する側がどの区別を必要とするか」に基づいて設計することを推奨している。[5]

```python
class ConfigError(Exception):
    pass

class ConfigLoadError(ConfigError):
    pass

class ConfigValidationError(ConfigError):
    pass
```

このように分けると、呼び出し側は「設定関連の失敗をまとめて処理する」ことも、「読み込み失敗と検証失敗を分ける」こともできる。

### 複数例外と `ExceptionGroup`

Python 3.11以降では、複数の無関係な例外をまとめて送出・処理する `ExceptionGroup` と `except*` が導入された。PEP 654は、並行処理などで複数タスクが同時に失敗した場合、単一の原因連鎖ではなく複数の独立した例外をまとめて伝える必要があると説明している。[9]

初学段階では、通常の `try` / `except` / `finally` と `raise ... from ...` を先に理解すればよい。`ExceptionGroup` は、`asyncio`、並行処理、複数入力の一括検証などに進んだ段階で学ぶ対象である。

## 信頼できるソースの読み方

このテーマでは、Python本体の挙動は公式チュートリアル、言語リファレンス、組み込み例外ドキュメントを最優先に読む。`try` 文と `raise` 文の構文上の正確な意味は言語リファレンス、初学者向けの意図と典型例は公式チュートリアル、例外クラス階層や `__cause__` / `__context__` などの属性は組み込み例外ドキュメントで確認するのがよい。[1][2][3][4]

設計方針は、PEP 8のプログラミング推奨事項が強い根拠になる。特に「具体的な例外を捕まえる」「裸の `except:` を避ける」「`try` 節を最小限にする」「例外連鎖を適切に使う」は、握りつぶさない設計の中核である。[5]

PEPは、構文や機能がなぜ導入されたかを読む資料として有用である。例外連鎖はPEP 3134、`from None` はPEP 409、複数例外はPEP 654を参照すると、公式ドキュメントだけでは見えにくい設計意図を確認できる。[6][7][9]

## 日本語ソースで確認した点

Python公式日本語ドキュメントで、構文エラーと例外の違い、`try` 文の動作、具体的な例外型を指定する考え方、`Exception` がほぼ全ての通常例外を捕捉できる一方で予期しない例外は伝播させるべきことを確認した。[10]

また、公式日本語ドキュメントで、`raise` に渡す値は例外インスタンスまたは `BaseException` 派生クラスであること、引数なし `raise` で再送出できること、`raise ... from ...` と `from None` による例外連鎖の説明、`finally` がどんな状況でも実行されることを確認した。[10][11]

日本語の非公式記事は、初学者向けの補助説明としては有用だが、このノートでは仕様・設計判断の根拠として公式日本語ドキュメントを優先した。

## 限界と未解決問題

このノートはPythonの基本的な例外処理に絞っている。`contextlib`、独自コンテキストマネージャ、`asyncio` のキャンセル、`ExceptionGroup` の実践的な扱い、Web APIでのエラーレスポンス設計、ライブラリ公開時の例外階層設計は別ノートに分けるべきである。

また、例外をどこでログに出すかはアプリケーション構造に依存する。低レベル関数で毎回ログを出すと同じ失敗が何度も記録されることがあるため、通常は「境界」に近い場所、たとえばCLI入口、ジョブワーカー、Webリクエストハンドラ、外部API境界でログ設計を決める。

## 次に学ぶべき概念

- 例外クラス階層
- `BaseException` と `Exception`
- `raise ... from ...` と例外連鎖
- `with` 文とコンテキストマネージャ
- `contextlib`
- `logging` とトレースバック
- 独自例外設計
- `ExceptionGroup` と `except*`
- `asyncio` のキャンセルと例外
- Web APIのエラーレスポンス設計

## 関連ノート

- [[MOC｜pythonの基礎から応用まで]]
- [[Dockerの基礎]]
- [[Excel処理]]
- [[GPUの使い方]]
- [[Python 1ヶ月学習ロードマップ]]
- [[Pythonアプリ化ミニプロジェクト]]

今後の作成候補:

- 学習ロードマップ・プロジェクトサブMOC
- exception処理の実例集

## MOC更新候補

- `MOC｜pythonの基礎から応用まで` の「学習ロードマップ・プロジェクト」にこのノートを配置済み。
- 保存先: `70_学習ロードマップ・プロジェクト/exception処理.md`
- 将来、同カテゴリのノートが増えた場合は 学習ロードマップ・プロジェクトサブMOC を作る。

## 参考文献

[1] Python Software Foundation. "8. Errors and Exceptions." Python 3.14 Documentation. https://docs.python.org/3/tutorial/errors.html

[2] Python Software Foundation. "8. Compound statements - The try statement." Python 3.14 Documentation. https://docs.python.org/3/reference/compound_stmts.html#the-try-statement

[3] Python Software Foundation. "7. Simple statements - The raise statement." Python 3.14 Documentation. https://docs.python.org/3/reference/simple_stmts.html#the-raise-statement

[4] Python Software Foundation. "Built-in Exceptions." Python 3.14 Documentation. https://docs.python.org/3/library/exceptions.html

[5] Guido van Rossum, Barry Warsaw, Alyssa Coghlan. "PEP 8 - Style Guide for Python Code." Python Enhancement Proposals. https://peps.python.org/pep-0008/

[6] Ka-Ping Yee. "PEP 3134 - Exception Chaining and Embedded Tracebacks." Python Enhancement Proposals. https://peps.python.org/pep-3134/

[7] Ethan Furman. "PEP 409 - Suppressing exception context." Python Enhancement Proposals. https://peps.python.org/pep-0409/

[8] Python Software Foundation. "logging - Logging facility for Python." Python 3.14 Documentation. https://docs.python.org/3/library/logging.html#logging.exception

[9] Irit Katriel, Yury Selivanov, Guido van Rossum. "PEP 654 - Exception Groups and except*." Python Enhancement Proposals. https://peps.python.org/pep-0654/

[10] Python Software Foundation. "8. エラーと例外." Python 3.14 公式日本語ドキュメント. https://docs.python.org/ja/3/tutorial/errors.html

[11] Python Software Foundation. "組み込み例外." Python 3.14 公式日本語ドキュメント. https://docs.python.org/ja/3/library/exceptions.html

## 更新ログ

- 2026-04-30: 初版作成。Python公式英語ドキュメント、PEP、PEP 8、logging公式資料、Python公式日本語ドキュメントを確認し、try/except/finally、raise、例外を握りつぶさない設計を整理した。
