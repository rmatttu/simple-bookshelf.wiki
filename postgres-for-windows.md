## postgresql

windows x86-64 zipアーカイブからpostgresを起動させる。下記からzipアーカイブをダウンロード。

* [PostgreSQL: Downloads](https://www.postgresql.org/download/)
* [Download PostgreSQL Binaries](https://www.enterprisedb.com/download-postgresql-binaries)

zipを展開後

```dos
mkdir data log
bin\initdb -U postgres -A password -E utf8 -W -D .\data
```

下記が表示される。パスワードの新規作成を求められるので入力する。

```txt
データベースシステム内のファイルの所有者はユーザー"user"となります。
このユーザーをサーバープロセスの所有者とする必要があります。

データベースクラスタはロケール"Japanese_Japan.932"で初期化されます。
initdb: ロケール"Japanese_Japan.932"用の適切なテキスト検索設定が見つかりませんでした
デフォルトのテキスト検索構成は simple に設定されます。

データベージのチェックサムは無効です。

新しいスーパーユーザーのパスワードを入力してください:
もう一度入力してください:

ディレクトリ./dataの権限を設定しています ... ok
サブディレクトリを作成しています ... ok
動的共有メモリの実装を選択しています ... windows
デフォルトのmax_connectionsを選択しています ... 100
デフォルトのshared_buffersを選択しています ... 128MB
デフォルトの時間帯を選択しています ... Asia/Tokyo
設定ファイルを作成しています ... ok
ブートストラップスクリプトを実行しています ... ok
ブートストラップ後の初期化を実行しています ... ok
データをディスクに同期しています... ok

成功しました。以下のようにしてデータベースサーバーを起動することができます:

    ^"bin^\pg^_ctl^" -D ^"^.^\data^" -l ログファイル start
```

起動する

```dos
bin\pg_ctl -D .\data -l log.log start
```

下記、未確認

```dos
bin\pg_ctl status
bin\pg_ctl start
bin\pg_ctl stop
```

参考

* [zipファイルでPostgreSQL12をインストールする | エンジニアへの道](https://www.flyenginer.com/low/low_db/zip%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A7postgresql12%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B.html)
