Pythonのlinter、文法チェッカー、コードスタイルチェッカーは、pylint, flake8、blackなど何種類か存在する。


flake8(pyflakes, pycodestyle, mccabe)
 - PyFlakes（pyflakes : コードのエラーチェック）
 - pycodestyle（pycodestyle : PEP8に準拠しているかチェック）
 - Ned Batchelder’s McCabe script（mccabe : 循環的複雑度のチェック）

pylint
コードのエラーチェックとPEP8に準拠しているかチェック
細かいコード規則をチェックしてくれるが、厳しいのと的外れ？なことが多いため、ちょっと使いにくい。

VS Codeで使う場合の問題点は、pygame、OpenCV, numpyなどのモジュールを使うとき、サブモジュールなどの追跡をしてくれないため（？）エラーが出まくること。ホワイトリストに入れて無視するようにすればよい。

Python › Linting: Pylint Args で、「項目の追加」で以下の項目を追加する。

```--extension-pkg-whitelist=pygame, opencv, numpy```


VS CodeのPylint設定、デフォルトでは、Minimal setとして以下のチェックのみするようになっている。
- すべての Error (E) と Fatal (F) メッセージを有効にする。
- Convention (C) と Refactor (R) メッセージをすべて無効にする。
- 以下を除くすべての Warning (W) メッセージを無効にする。
  - 到達不能（W0101）。到達不能コード
  - duplicate-key (W0109)。ディクショナリ内のキー %r が重複しています。
  - 不要なセミコロン（W0301）。不要なセミコロン
  - global-variable-not-assigned (W0602)。グローバル変数 %r を使用していますが、割り当ては行われていません。
  - 未使用変数 (W0612)。未使用の変数 %r
  - binary-op-exception (W0711)。キャッチする例外はバイナリ"%s"操作の結果です。
  - bad-format-string (W1302)。無効なフォーマット文字列です。
  - anomalous-backlash-in-string (W1401)。文字列中の異常なバックスラッシュ
  - bad-open-mode (W1501)。"%s" は有効なオープンモードではありません。

このおかげでエラーが抑えられているが、ホワイトリスト設定を行うと、上記Minimal Setオプションが**暗黙のうちに**（GUI上でチェックが外れないままで）無効となり、再びエラーの嵐に戻る。

Minimal setは、以下のオプションなので、これを明示的に「項目の追加」すればよい。
```
--disable=all --enable=F,E, unreachable, duplicate-key, unnecessary-semicolon, global-variable-not-assigned, unused-variable, binary-op-exception, bad-format-string, anomalous-backlash-in-string, bad-open-mode
```

以下のように行を分けたほうが後で見やすい＆編集しやすいので、オススメ。
```
--disable=all
--enable=F,E, unreachable, duplicate-key, unnecessary-semicolon
--enable=global-variable-not-assigned, unused-variable, binary-op-exception
--enable=bad-format-string, anomalous-backlash-in-string, bad-open-mode
--extension-pkg-whitelist=pygame, opencv, numpy
```

以下の設定オススメ。モジュール単位のdocstringを必須にしているとちょっとうざいので、関数、クラスのところだけ生かしておく。

```
--enable=missing-function-docstring, missing-class-docstring
```
