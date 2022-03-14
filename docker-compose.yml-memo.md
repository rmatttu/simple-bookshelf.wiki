# memo

## 参考

* [docker-composeでDBの起動完了を待ってからWebアプリを実行する - Qiita](https://qiita.com/shiena/items/47437f4f7874bf70d664)
* [Docker Compose の depends_on の使い方まとめ | gotohayato.com](https://gotohayato.com/content/533/)
* [第14回　MySQLのヘルスチェックをする［応用的な死活監視編］：MySQL道普請便り｜gihyo.jp … 技術評論社](https://gihyo.jp/dev/serial/01/mysql-road-construction-news/0014)

## old


```yml
version: "3"
services:
  app:
    build:
      context: ./
      dockerfile: Dockerfile
    image: openjdk:17-alpine
    ports:
      - 8080:8080
    depends_on:
      - db

  db:
    # image: mysql:8.0.28-debian
    image: mysql
    environment:
      MYSQL_DATABASE: simple_bookshelf
      MYSQL_USER: app
      MYSQL_PASSWORD: secret
      MYSQL_ROOT_PASSWORD: secret

  # using postgresql sample
  # db:
  #   # image: postgres:14.2-alpine
  #   image: postgres
  #   environment:
  #     POSTGRES_DB: simple_bookshelf
  #     POSTGRES_USER: app
  #     POSTGRES_PASSWORD: secret
```
