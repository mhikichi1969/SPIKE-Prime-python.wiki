# SPIKE PRIMEに複数ファイルで構成したPythonプログラムを動かす方法

## 環境構築

操作に何かと必要な ampy をインストールします。

> [[便利な環境(ampy)]]

## スロットの作成

最も簡単な方法は、純正ソフトウェアでダミープロジェクトを作って、SPIKE PRIME HUB へダウンロードすることです。

これで、スロット管理ファイル(.slots)の更新とフォルダの作成が行われます。

スロット管理ファイルの構造はこちら

> [[スロット管理ファイルの構造]]

転送先のフォルダ名を把握するために、idの値をampy を使って取得します。

例) WSL環境で COM4 を使っている場合。 

` ampy -p /dev/ttyS4 get /project/.slots `

以下の例では id の値 41475 が以下の操作に必要となります。

```
0: {
     'name': '44OX44Ot44K444Kn44Kv44OIIDY=', 
     'type': 'python', 
     'modified': 1619853616450, 
     'id': 41475,
     'project_id': 'Tt6uqnH7skVy', 
     'created': 1619763176180 }
```
## コードの転送

ampy で /projetcs フォルダへ転送します。スタートファイルは `__init__.py` でなければいけません。

SPIKE PRIME HUBのディレクトリ構成はこちら

> [[SPIKE PRIME HUB のディレクトリ構成]]

例) WSL環境で COM4 を使っている。スロットのIDが41475であった場合。 

` ampy -p /dev/ttyS4 put __init__.py /project/41475/__init__.py `

  送り先はファイル名まで必要です。

 複数ファイルの場合は合わせて転送します。また、フォルダを転送することも可能です。

 例) app フォルダを転送する場合

 ` ampy -p /dev/ttyS4 put app /project/41475/app `


## 実行

SPIKE PRIME HUB の左右のボタンで、スロット番号を選択して決定ボタンで通常のアプリと同様に起動します。

### エラーの場合

エラーの場合はボタンのライトが赤く高速点滅しています。

エラーログは /runtime.log に保存されているので、ampy 等で取り出して確認します。

例）エラーログを取り出してコンソール上に表示する

` ampy -p /dev/ttyS4 get runtime.log `

