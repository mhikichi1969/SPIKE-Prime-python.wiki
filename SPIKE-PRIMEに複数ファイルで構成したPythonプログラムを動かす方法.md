* 環境構築

* スロットの作成

* コードの転送

ampy で転送します。スタートファイルは `__init__.py` でなければいけません。

例) WSL環境で COM4 を使っている。スロットのIDが4412であった場合。 

` ampy -p /dev/ttyS4 put __init__.py /project/4412/__init__.py `

  送り先はファイル名まで必要です。

 複数ファイルの場合は合わせて転送します。また、フォルダを転送することも可能です。

 例) app フォルダを転送する場合

 ` ampy -p /dev/ttyS4 put app /project/4412/app `


* 実行

SPIKE PRIME HUB の左右のボタンで、スロット番号を選択して決定ボタンで通常のアプリと同様に起動します。

### エラーの場合

エラーの場合はボタンのライトが赤く高速点滅しています。

エラーログは /runtime.log に保存されているので、ampy 等で取り出して確認します。

` ampy -p /dev/ttyS4 get runtime.log `

