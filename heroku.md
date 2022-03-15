# Java バージョンを指定

プロジェクトルートに`system.properties`を作成

```
java.runtime.version=17
```

# 起動オプションを編集

プロジェクトルートに`Procfile`を作成

```txt
web: java -Dspring.profiles.active=heroku -Dserver.port=$PORT $JAVA_OPTS -jar build/libs/*.jar
```

```txt
-Dspring.profiles.active=heroku
```

設定ファイルを切り替えることができた

# postgres を接続

[Heroku に Spring Boot アプリケーションをデプロイする | Heroku Dev Center](https://devcenter.heroku.com/ja/articles/deploying-spring-boot-apps-to-heroku)

? データベースアドオンが作成されると、環境変数 SPRING_DATASOURCE_URL​、SPRING_DATASOURCE_USERNAME​、SPRING_DATASOURCE_PASSWORD​ が自動的に設定されます。次のようにして PostgreSQL JDBC ドライバを依存関係に追加すれば、ほかの設定を行わなくても、これらの環境変数により Spring Boot アプリケーションからデータベースに接続できます。

うまく行かなかった

Run consoleして環境変数を確かめると、たしかにセットされていた

```bash
echo $SPRING_DATASOURCE_URL
echo $SPRING_DATASOURCE_USERNAME
echo SPRING_DATASOURCE_PASSWORD
```

`application.properties`に追記した


https://github.com/rmatttu/simple-bookshelf/commit/72892b4dcba1a82ce81728306e68c1522096b2ed

